# SDesign25 · Topic 03/25 · Replication lag

**Module 1 · Data and Storage**  

**In one minute:** A follower can have a write on disk without being able to show it yet. Measure transport and replay separately; use a bounded wait or primary read when freshness matters.

## 1. What it is

Replication lag is the gap between a change reaching one stage on the primary database and reaching a specified stage on a replica. For the customer who just placed an order, the relevant question is **“Can the server handling my next request show the transaction that checkout acknowledged?”**

Three prerequisites explain the distinction:

- The **primary**, or leader, accepts the checkout write. **F1** is a follower that can serve reads.
- The **write-ahead log** (WAL) records changes in an ordered stream. PostgreSQL identifies a location in that stream with a **log sequence number** (LSN), which represents a byte position. For the walkthrough, `116` and `120` are simplified position labels.
- A **snapshot** determines which committed changes a query can see. Flushing WAL makes it durable on F1. Replaying WAL applies the changes. For a new query to see the order, F1 must have replayed through its **commit**, and the query must acquire a sufficiently recent snapshot. [PostgreSQL administration functions](https://www.postgresql.org/docs/current/functions-admin.html)

## 2. Why it is needed

Consider two reads immediately after checkout. A shopper browsing the catalog might tolerate seeing yesterday’s product description for another second. The same shopper opening the confirmation link expects to see the order they placed a moment ago. Both reads could go to F1, but only one has a dependency on a particular commit.

Suppose `POST /orders` returns `201 Created` for order `A42`, then `GET /orders/A42` returns `404` because F1 is behind. Each database operation can have behaved as configured while the API has given the customer contradictory answers. A customer who interprets the `404` as a failed checkout may submit a second purchase.

The useful contract here is **read-your-writes**. After the API acknowledges a successful write, a dependent read must use a database snapshot that includes at least that commit. This is narrower than promising every customer the latest value on every read. It also leaves the application free to serve unrelated reads from followers.

## 3. First-principles understanding

Start with the problem before choosing a routing policy. A commit and the response acknowledging it travel along different paths:

```text
                   ┌── HTTP response ──> customer ──> GET /orders/A42
Primary commits ───┤
                   └── WAL stream ─────> F1 receives ──> flushes ──> replays
```

Receiving the HTTP response puts the customer after the commit in one chain of events. It establishes no ordering between the customer’s GET and F1’s replay. Even a fast network leaves room for F1 to be busy applying earlier changes.

Let `C` be the end position of the order’s commit record, and `R` the replay position on the follower that will serve the query. Within the same uninterrupted database history:

| At query time | What the application can infer |
|---|---|
| `R < C` | F1 has not replayed this commit. An absence result cannot establish that checkout failed. |
| `R >= C`, then the query takes a fresh snapshot | The snapshot includes the commit. Subsequent committed changes, such as a deletion, can also be visible. |
| `R >= C`, but the query reuses an older snapshot | The position check alone is insufficient. The snapshot can still predate the order. |

The design follows directly. Carry evidence of the write, check it on the proposed reader, and acquire the snapshot in the right order. Alternatively, route the dependent read directly to a primary that contains the commit.

## 4. Internal working and request flow

Here is one possible instant in the checkout. F1 has received the order’s whole commit record. Its recovery process still has earlier work to apply.

```text
Primary                                    Follower F1, same history

local WAL flushed  120
WAL sent           120 ──stream──────────> received through    120
                                           written through     120
                                           flushed through     120
                                           replayed through    116
                                                                   ▲
                                              fresh reads see applied commits
```

1. Spring commits the transaction inserting `A42`. Its commit ends at `120`. The API returns `201` after the primary confirms commit. In this example checkout uses local durable commit.
2. F1 writes and flushes WAL through `120`. It has a durable local copy of the log containing the commit.
3. The customer follows the confirmation link. An unguarded GET on F1 acquires a snapshot while replay is at `116`. Its lookup returns no row.
4. F1 replays through `120`. A **new** snapshot on F1 now sees `A42`, assuming nothing subsequently removed it.
5. A guarded GET has two ways to return the correct order at step 3. It can wait briefly for step 4, or it can read from the primary immediately. It should not turn “reader is behind” into `404`.

**Diagnosing the stage matters.** PostgreSQL’s primary exposes `sent_lsn`, `write_lsn`, `flush_lsn`, and `replay_lsn` for a directly connected standby in `pg_stat_replication`. `sent_lsn` describes sender progress. The next three are standby progress reported back to the primary, so a monitoring sample can trail the standby’s actual state. [PostgreSQL replication statistics](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)

| Gap to inspect | Interpretation |
|---|---|
| Primary local flush minus sent | Durable primary WAL still awaiting shipment, when the sender is behind that position. |
| Sent minus reported write | A combined signal covering transit, receiver writing, and feedback delay. It cannot isolate network latency. |
| Reported write minus flush | WAL written on the standby that it has yet to report as durable. |
| Reported flush minus replay | Durable WAL awaiting application. This is the visible gap in the checkout example. |

For finer transport diagnosis, inspect the receiver on F1 as well as the sender. An idle or disconnected receiver and an advancing receiver with stationary replay imply different investigations. For request routing, check replay **on the actual reader**. [PostgreSQL WAL receiver statistics](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-WAL-RECEIVER-VIEW)

## 5. Real-world examples

**Verified PostgreSQL behavior.** With a synchronous standby configured, `synchronous_commit = on` can wait for the required standby to flush WAL. `remote_apply` waits for the required standby to replay the commit. This distinction matters when an architecture expects an acknowledged write to be immediately queryable on a standby. If F2 provided the required acknowledgement, that tells the application nothing about an arbitrary read routed to F1. [PostgreSQL synchronous replication settings](https://www.postgresql.org/docs/current/runtime-config-replication.html#RUNTIME-CONFIG-REPLICATION-PRIMARY)

**Illustrative checkout design.** Return the order ID and confirmed amount in the POST response so the confirmation page can render immediately. A refresh, a deep link, or a second request for line items still needs a consistency policy. Pinning those requests to the primary is often the simplest choice.

**Illustrative support dashboard.** A minute-old aggregate count may satisfy a support dashboard’s product contract. A support agent searching for the specific order number a customer just read aloud has a different need. An order lookup can warrant a primary read even though the aggregate and the lookup appear on the same screen.

## 6. Implementation and pseudocode

**Option A — route the dependent read directly to the primary.** Give the Spring service explicit primary and follower data sources. Run the confirmation endpoint’s lookup in a fresh primary transaction. A `readOnly = true` annotation is a transaction hint. The application’s data-source configuration determines where the connection goes. This policy is easy to verify and often appropriate when immediate confirmation traffic is small.

**Option B — return a position token and wait within a budget.** The following Java-style pseudocode assumes PostgreSQL physical streaming replication, local durable checkout commits, and a fixed database history for the duration of a request. `primaryTx.execute` owns the outermost transaction, so its return means commit succeeded.

```java
CreatedOrder checkout(Cart cart) {
    Order order = primaryTx.execute(status -> orders.insert(cart));

    // After commit, against the same primary and database history.
    // This is a conservative upper bound on our commit's end position.
    Lsn target = primaryJdbc.scalar("select pg_current_wal_flush_lsn()");

    Token token = tokens.sign(order.id(), currentHistory(), target);
    return new CreatedOrder(order, token);
}
```

Concurrent checkouts can move the sampled LSN beyond this order’s commit. That costs extra waiting, but crossing the later position also covers the earlier commit. Sampling *inside* the transaction could produce a position before its commit record. In production, bind the primary identity and history to both operations and handle a leadership change between them. If token creation fails after commit, the order already exists. An idempotent checkout retry should recover the recorded order.

```java
Order getOrder(OrderId id, Token supplied, Deadline requestDeadline) {
    Token t = tokens.verifyForOrder(supplied, id);
    Deadline waitUntil = requestDeadline.reserveForPrimary()
                                        .capFromNow(Duration.ofMillis(40));

    // A lease pins one physical standby. Every statement gets a fresh
    // READ COMMITTED snapshot, including the lookup after the probe.
    try (ReplicaLease f1 = replicas.tryLease(t.history(), waitUntil)) {
        while (f1 != null && waitUntil.hasTime()) {
            boolean ready = f1.scalarBoolean("""
                select coalesce(pg_last_wal_replay_lsn() >= cast(? as pg_lsn),
                                false)
                """, t.lsn(), waitUntil);

            if (ready) {
                return f1.findAuthorizedOrder(id, requestDeadline);
            }
            pauseAtMost(Duration.ofMillis(5), waitUntil);
        }
    } catch (ReplicaUnavailable | ReplicaDeadlineExceeded ignored) {
        // Continue to the primary with the remaining request budget.
    }

    return primary.findAuthorizedOrderInHistory(id, t, requestDeadline);
}
```

The 40 ms wait and 5 ms interval are illustrative. Include pool acquisition, probe execution, and sleep in the same monotonic deadline. Release the follower connection before fallback. Avoid sleeping while holding scarce connections at high concurrency. A per-replica replay sampler can wake many waiting requests, provided its observations are bound to the same replica and history. The actual lookup still needs a fresh snapshot on that replica.

For tokens, bind the authenticated scope, order, cluster history, position, and expiry. A token is evidence of a dependency, never authorization to view an order. Define a route for links without tokens, such as reading order details from the primary. During failover, a topology-aware primary lookup must verify that the active history contains the acknowledged write or use an authoritative recovery record. If it cannot establish that, return a temporary unavailable or pending response according to the API contract. [PostgreSQL WAL and recovery functions](https://www.postgresql.org/docs/current/functions-admin.html)

## 7. Trade-offs and alternatives

| Policy | Good fit | Cost or limitation |
|---|---|---|
| Primary read after checkout | Low volume, strict confirmation requirement | Adds primary traffic. Requires continuity across failover. |
| Position token, bounded wait, primary fallback | Most replicas usually catch up inside the latency budget | More routing complexity. Widespread lag can push many reads onto the primary together. |
| Serve a confirmation from the write response | Immediate rendering of fields already committed | Refreshes and later GETs need their own policy. |
| Pin the session to the primary for a fixed interval | Simple mitigation when occasional stale reads are acceptable afterward | A five-second interval cannot guarantee correctness if lag lasts six seconds. |
| Wait for synchronous apply at write time | Many dependent reads target a known acknowledging standby | Moves delay to checkout. Standby trouble can delay commits. |
| Unguarded follower read | Catalogs or summaries whose contract permits stale data | Unsuitable when an empty result triggers cancellation, retry, or another irreversible business action. |

**Connections to nearby topics.** Replication defines the copies and acknowledgement policy. Lag describes their progress. Isolation levels determine what a transaction snapshot sees after replay advances. Retries and idempotency keys protect a checkout whose result was lost on the way back to the customer. Once orders are sharded, each shard can have its own replication stream, so a position token also needs a shard identity.

## 8. Edge cases, failures, and scale

**Replay stalls while transport looks healthy.** At `t=0`, F1 flushes `120` and remains at replay `116`. At `t=10 ms`, the GET starts. At `t=50 ms`, its 40 ms wait expires and it reads from the primary. At `t=2 s`, F1 resumes replay. Inspect standby recovery state, resource saturation, and recovery conflicts. Remove a persistently lagging replica from freshness-sensitive routing. Shorten or bypass the wait while it is known to be behind.

**An idle system appears hours behind.** The primary’s last transaction committed at 09:00. F1 replayed it immediately. At noon, `now() - pg_last_xact_replay_timestamp()` can show three hours even though no later commit exists. That timestamp reflects the primary timestamp associated with the last replayed transaction. Subtraction mixes inactivity and clock differences with replication delay. PostgreSQL’s `write_lag`, `flush_lag`, and `replay_lag` report recent elapsed acknowledgement delays and can become `NULL` on an idle, caught-up system. Track positions, connectivity, and time since the last observation separately. If a wall-clock freshness objective needs continuous measurement, use a periodic committed heartbeat and account for its cadence. [Recovery functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-INFO-TABLE) · [Replication lag statistics](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)

**A byte gap needs a rate to become a time estimate.** Use `pg_wal_lsn_diff` to compute bytes. If F1 is 240 MiB behind, replays 80 MiB/s, and the primary generates 60 MiB/s, then under steady rates it reaches the **current moving head** in about `240 / (80 − 60) = 12 seconds`. A request waiting for a **fixed token** already 240 MiB ahead of replay can reach it in about `240 / 80 = 3 seconds`. New WAL arrives after that token. Both estimates vary with workload and replay capacity. A four-byte difference does not mean four milliseconds or four orders. [PostgreSQL WAL administration functions](https://www.postgresql.org/docs/current/functions-admin.html)

**A primary fails after acknowledgement.** At `t=0`, the primary commits `A42`. At `t=5 ms`, the customer receives `201`. At `t=8 ms`, the primary fails. If the promoted replica never received that commit, routing to the new primary cannot recover it. Numeric LSN comparisons across divergent histories can also falsely suggest success. Recovery must establish the authoritative history, reconcile acknowledged orders if needed, and preserve idempotency across retries. Read routing addresses visibility lag. Acknowledgement and promotion policy determine which writes survive.

**Fallback overload.** At 10,000 dependent GETs/s, a 1% fallback rate adds 100 primary reads/s. A standby outage can raise that to 10,000/s. If each request also holds a follower connection for 40 ms, steady traffic would require about `10,000 × 0.040 = 400` concurrent leases just for waiting. Cap waiting concurrency, skip unhealthy replicas, reserve primary capacity for critical reads, and shed lower-priority traffic. Track fallback rate and customer-visible latency alongside database metrics.

## 9. Senior interview questions and practical exercise

**Q1. Checkout used synchronous replication. Why did the customer get a `404`?**  
A flush acknowledgement can arrive before replay. I would identify the exact acknowledgement mode and standby, check the actual read destination, and verify when its query snapshot began. For a narrow confirmation requirement, I would start with primary reads and introduce token-based routing if primary load justifies it.  
**Follow-up — Would `remote_apply` fix it?** It can establish visibility on an acknowledging standby for a fresh snapshot. The router must select a standby covered by that acknowledgement.

**Q2. Could we check F1’s progress on the primary and send the query through the normal reader endpoint?**  
Only if we can establish that the actual reader is the same sufficiently advanced replica on the same history. A load balancer might send the query to F2. I would pin the destination, verify its replay position, then acquire a fresh query snapshot.  
**Follow-up — What if a repeatable-read transaction began earlier?** End it and open a fresh transaction for the lookup. Waiting cannot advance an existing fixed snapshot.

**Q3. An alert says “replica lag 90 seconds.” Would you remove F1?**  
I would ask what the alert measures. An old last-replayed transaction timestamp during inactivity, a growing byte backlog under load, and a disconnected receiver call for different actions. I would inspect the sender and receiver, write/flush/replay positions, and fresh-read fallback rates.  
**Follow-up — What if replay throughput equals WAL generation?** A fixed token can still be reached, but the replica will not close an existing gap to the moving head while those rates persist.

**Practical exercise.** Checkout’s target is `120`. F1 reports flush `128` and replay `116`. At 10 ms, F1 reaches `119`. At 24 ms, it reaches `124`. F2 remains at `115`. Sketch the result with a 30 ms wait budget, then with a 15 ms budget.

**Worked answer.** With a 30 ms budget, a probe on F1 at 25 ms succeeds. The subsequent fresh lookup on F1 can show the order. With a 15 ms budget, the service releases F1 and falls back to the primary. F1’s flush `128` qualifies neither read. Routing the first query to F2 after checking F1 would invalidate the guarantee.

## 10. Key takeaways and revision notes

- For a confirmation read, compare the acknowledged transaction’s commit position with **replay on the reader that will serve the query**.
- Flushed WAL answers a durability question. Replay progress plus a fresh snapshot answers the visibility question.
- Use byte gaps to locate backlog and elapsed metrics to study delay. Keep fixed-token waiting distinct from catching the moving head.
- Budget the wait and the fallback together. A fallback policy is credible only if the primary can handle its expected failure load.
- Carry replica, shard, and history identity wherever a position comparison depends on them.

**Self-check.** F1 has flushed `120` and replayed `116`. Can a fresh F1 query show an order whose commit ends at `120`? **No.** Replay later reaches `120`. Can a repeatable-read snapshot taken at `116` now see it? **No.** What must change? **Acquire a fresh snapshot on a reader whose history includes the commit.**

**Next · Topic 04/25 — Shard keys.** Replication lag asks which copy is fresh enough to answer. Shard keys determine which partition owns the order and how the application finds it before choosing a copy.
