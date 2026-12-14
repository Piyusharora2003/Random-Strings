# SDesign25 · Topic 02/25 · Replication

**Module 1 · Data and Storage**  

**In one minute:** A replica can receive, flush, and replay the same write at different times. Know which stage a write acknowledgement promises and which stage a read needs.

A customer places order `O-731`. Your Spring Boot service returns `201 Created`. A moment later, the order page says “order not found,” and the database leader fails. Can both the `201` and the missing order page be correct? Which server can safely take over? We’ll follow that one write far enough to answer both questions.

## 1. What it is

**Replication** keeps copies of the same data on multiple database nodes by propagating changes. In **single-leader replication**, one node accepts changes for a dataset. Followers receive the leader’s change history and apply it locally. A follower that permits queries can serve reads. An eligible follower can become the new leader during **failover**, the transfer of write authority after a failure.

Three terms will matter throughout the lesson.

| Term | What it means for `O-731` |
|---|---|
| Transaction | A unit of work. The order header and its line items commit together, so a reader using a single database snapshot sees the whole order or none of it. |
| Write-ahead log (WAL) | An ordered record of database changes. The database can recover a committed order from durable log records even if it has yet to write the changed table pages to disk. |
| Log sequence number (LSN) | A position in the log. Positions let nodes describe how far they have progressed along a shared history. We’ll use small, illustrative positions such as `120`. |

A replica is a copy of a dataset. A **shard** owns a subset of a dataset. An order service can split orders across ten shards and give each shard three replicas. Choosing the shard determines *where the order belongs*. Choosing the replica determines *which copy handles the request*.

## 2. Why it is needed

Start with one database and reliable local storage. A process crash may only require a restart and log recovery. Losing the machine and its storage leaves the service dependent on a restore. A second live copy gives the service a shorter recovery path. Placing it in a separate failure domain, such as another availability zone, also helps if the first zone becomes unreachable.

Different product requirements put different demands on that copy.

| Requirement | Design consequence |
|---|---|
| An acknowledged order must survive permanent loss of the leader | Before acknowledging, ensure a copy eligible for recovery has durably stored the commit in an independent failure domain. |
| A buyer must see an order immediately after checkout | Route the confirmation read to an authoritative leader, or to a replica known to have applied that order. |
| Support staff need to browse yesterday’s orders without slowing checkout | A read replica can absorb those queries if the workload tolerates stale results and the replica has capacity for both queries and replay. |

Adding a follower alone specifies none of these guarantees. The design must say **when success is returned, where reads go, and which node may take over**.

## 3. First-principles understanding

Suppose the application writes the order to database A, then writes it to database B. A commits. Before B gets the request, the application crashes. Now only A has the order. Sending both requests concurrently still permits one to succeed while the other fails. Concurrent application instances introduce a second problem. A cancellation and an address change could reach the two databases in different orders.

Single-leader replication gives one database authority over competing changes. It enforces constraints and produces a recoverable history. Followers start from a consistent copy and consume the history from the corresponding log position. If a connection drops, a follower resumes from a known point while the required history remains available.

This turns “did both independent writes work?” into three more precise questions.

- **Lag:** How far behind is a particular follower, and at which stage? A follower can have the bytes on disk while its query engine still shows yesterday’s address.
- **Durability:** After a specified failure, does enough persistent history survive to reconstruct the acknowledged order?
- **Consistency:** What is a particular read allowed to observe? *Read-your-writes* means that after the buyer sees success, a subsequent read by that buyer reflects the write or a later change.

These properties are independent enough to produce surprising results. An order can be durable on two disks while a read returns `404`. A leader read can return the order immediately even though permanent loss of that leader would erase its only durable copy.

## 4. Internal working and request flow

Assume three nodes in separate zones. `L` is the leader. `F1` is the designated synchronous follower. `F2` follows asynchronously. Checkout waits for a durable flush on `L` and `F1`. The system is configured to retain that requirement when `F1` is unavailable.

```text
Buyer ── POST /orders ──► Spring Boot ── transaction ──► L
                                                        │
                                     ┌──────────────────┴──────────────────┐
                                     ▼                                     ▼
                               F1 synchronous                        F2 asynchronous
                               receive WAL                           receive WAL
                               flush WAL ─── acknowledgement to L    flush WAL
                               replay WAL                            replay WAL

Buyer ◄── 201 Created ── Spring Boot ◄── COMMIT succeeds ── L
```

1. Spring opens a transaction on `L`. It inserts the order header and two line items. Database constraints run on the leader.
2. The leader generates WAL for the changes and a commit record. Call the position through the end of that commit `120`. The leader flushes its log through `120`. Streaming and local disk work can overlap.
3. `F1` receives WAL through `120`, flushes it to durable storage and acknowledges that position. An acknowledgement through `120` covers the preceding log records on the same history.
4. Once both required flushes have completed, `L` reports commit success. Spring returns `201` with the order ID. `F2` has no vote in this acknowledgement.
5. Each follower replays the log. Once it replays the commit, a **new** read snapshot there can see the order. A transaction already holding an older snapshot may keep seeing its earlier view.

Here is one possible state at the exact instant the buyer receives `201`.

| Node | Durable through | Replayed through on follower | Can a fresh read see `O-731`? |
|---|---:|---:|---|
| `L` | 120 | — | Yes |
| `F1` | 120 | 116 | No |
| `F2` | 112 | 112 | No |

`F1` can recover the transaction from disk. A query on `F1` cannot yet see it. That four-position gap is where durability and visibility part company.

## 5. Real-world examples

**Verified PostgreSQL behavior.** With synchronous standbys configured, PostgreSQL’s `synchronous_commit = on` waits for the required standbys to flush the commit record. `remote_apply` also waits for replay, making the transaction visible to new queries on those acknowledging standbys. With an empty `synchronous_standby_names`, setting `on` provides a local flush guarantee. A reviewer evaluating a checkout durability claim therefore needs both settings. [PostgreSQL commit settings](https://www.postgresql.org/docs/current/runtime-config-wal.html#GUC-SYNCHRONOUS-COMMIT)

**Verified recovery mechanism.** A PostgreSQL physical standby can stream WAL from its primary and can also recover WAL from an archive. A hot standby can serve read-only queries during recovery. These capabilities supply the mechanics for the order-service example. The application still needs a read-routing policy and the deployment needs a promotion policy. [PostgreSQL standby operation](https://www.postgresql.org/docs/current/warm-standby.html)

**Illustrative product choice.** A shop routes `GET /orders/O-731` from its checkout confirmation page to the current leader. It serves a warehouse dashboard from `F2` and displays the dashboard’s last refresh time. Both screens read the same order table. A brief omission on the dashboard delays a count. The same omission on a confirmation page may prompt the buyer to place another order.

## 6. Implementation and pseudocode

For the running example, configure PostgreSQL with `synchronous_standby_names = 'FIRST 1 (f1)'` and use `synchronous_commit = on` for checkout. The standby connects under the name `f1`. The deployment must also provide durable storage and a writer endpoint that follows the authorized leader. Spring sends **one transaction** to that endpoint. The database owns replication. [PostgreSQL synchronous replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)

The following Java-style pseudocode uses a `TransactionTemplate` bound to the writer datasource. The `orders` table has a unique constraint on `(customer_id, request_key)`. The authenticated customer supplies a stable request key so a retry after an uncertain commit can recover the original order.

```java
@PostMapping("/orders")
ResponseEntity<OrderReceipt> create(OrderRequest request, Customer customer) {
    ValidatedOrder order = validateAndNormalize(request);
    String fingerprint = hashCanonicalOrder(order);

    // execute() returns to this controller after transaction commit succeeds.
    CreateResult result = writerTransaction.execute(tx -> {
        UUID proposedId = UUID.randomUUID();

        // INSERT ... ON CONFLICT (customer_id, request_key)
        // DO NOTHING RETURNING id
        Optional<UUID> inserted = orders.tryInsertHeader(
            proposedId, customer.id(), request.key(), fingerprint);

        if (inserted.isPresent()) {
            lines.insertAll(proposedId, order.lines());
            return CreateResult.created(proposedId);
        }

        // Separate SELECT on the writer, using READ COMMITTED isolation.
        StoredOrder prior = orders.byRequestKey(customer.id(), request.key());
        if (!prior.fingerprint().equals(fingerprint)) {
            throw new RequestKeyConflict();  // Map to HTTP 409.
        }
        return CreateResult.existing(prior.id());
    });

    URI location = URI.create("/orders/" + result.id());
    return ResponseEntity.status(result.created() ? 201 : 200)
                         .location(location)
                         .body(new OrderReceipt(result.id()));
}
```

**Why it handles concurrency.** Two Spring instances can receive the same request simultaneously. The database unique constraint arbitrates between their inserts. If the first transaction commits, the competing insert takes the conflict path and its subsequent `READ COMMITTED` query gets a fresh snapshot. If the first rolls back, its header and lines disappear together and the competing insert can succeed. Keep the request-key record for the promised retry window, including after cancellation. Hash immutable request fields such as SKU and quantity using a stable representation.

**Where to read.** For confirmation, use the current writer and a fresh transaction. For a high-volume alternative, carry a token identifying the write history and a log position known to cover the commit. Admit a follower read only after that follower has replayed through the token, then open the read snapshot. Give the wait a deadline and fall back to the authorized writer. A position sampled *before* commit can be too early. After failover, a numerically larger position on a divergent history proves nothing about this order.

**Where success can become ambiguous.** The connection may break while Spring waits for `COMMIT`. The application then has insufficient evidence to report success or definitive rejection. Treat the outcome as unknown and let the client retry with the same key. A retry with a newly generated key describes a second order as far as the database is concerned.

## 7. Trade-offs and alternatives

| Design | What it buys | Price or limitation |
|---|---|---|
| Leader-local flush, asynchronous followers | Checkout can succeed while followers are disconnected | Losing the leader can erase acknowledged writes that never reached a surviving copy. |
| Leader plus one remote flush | A committed order survives loss of the leader if the acknowledging follower and its storage survive | Commit includes remote latency. With a fixed required follower, its outage can stall acknowledgements. |
| Wait for remote apply | Fresh queries on the acknowledging follower can see the commit immediately after success | Slow replay enters the checkout latency budget. Other followers can still be stale. |
| Multiple writable leaders | Regions can accept local writes during disconnection | Conflicts need domain-specific resolution. Two regions independently selling the last unit cannot repair the customer promise by merging rows later. |
| Single node with tested backups | Low operational cost for a small, recoverable service | Recovery takes time and recent writes may be lost according to the backup policy. Reasonable when those costs meet the product requirements. |

**Scaling boundary.** Every full follower ingests the leader’s write stream. Followers can spread eligible reads across machines. If the leader is saturated by order inserts, another follower adds a destination for the same writes. Partitioning by a suitable **shard key** can distribute write ownership.

**Correctness boundary.** Transaction **isolation** governs competing operations, such as two buyers reserving the last unit. Replication distributes their committed effects. **Quorums and consensus** address the separate question of which history and leader may continue after failures. Counting two durable copies is only part of that problem. Promotion must preserve the acknowledged history and stop the old leader from accepting writes.

## 8. Edge cases and failure scenarios

Return to the `201` for `O-731`. Times and positions below are illustrative. Assume `L` and its storage fail permanently, `F1` survives, and no later transaction deletes the order.

| Time | Event | Customer or operator consequence |
|---|---|---|
| `+0 ms` | `L` and `F1` have flushed `120`. Spring returns `201`. | The order has two durable copies. |
| `+2 ms` | A misrouted confirmation read hits `F2` at `112`. | The buyer gets `404`. This violates the intended read-your-writes contract. It tells us nothing conclusive about loss. |
| `+5 ms` | `L` fails. `F1` has flushed `120` and replayed `116`. | Checkout pauses. `F1` has enough history to reconstruct the order. `F2` alone currently does not. |
| `+800 ms` | Failover control establishes that the old writer cannot accept writes and selects `F1`. | There is one authorized successor with the required history. |
| `+950 ms` | `F1` replays through `120`, completes promotion, and the writer endpoint moves. | A fresh read on the new leader returns `O-731`. |
| `+1,300 ms` | `F2` catches up and becomes a verified synchronous standby for the new leader. | Checkout can again acknowledge new orders under the original two-copy rule. Reads could resume earlier. |

**Change one assumption.** If `L` had acknowledged after local flush and failed before either follower received `120`, promotion could restore service while losing `O-731`. Waiting longer for replay would accomplish nothing because the survivors lack the bytes. Conversely, promoting `F2` while the only surviving copy of `120` sits on `F1` can omit the order from the new authoritative history. The synchronous acknowledgement was real. The promotion decision discarded its benefit.

**Partition instead of crash.** A missed heartbeat cannot distinguish a dead leader from a live leader behind a broken link. If the old leader still serves clients while another node is promoted, their histories can diverge. Use a failover controller with exclusive write authority and a reliable way to **fence** the old writer, meaning revoke its ability to accept writes. Route connections after that authority is established. Before rejoining an old leader, reconcile or rebuild it from the authoritative history.

**A follower runs out of headroom.** Suppose the leader produces `12 MB/s` of WAL and a follower replays `9 MB/s` for ten minutes. Its replay backlog grows by approximately `(12 − 9) × 600 = 1,800 MB`. If replay later reaches `18 MB/s` while new WAL continues at `12 MB/s`, draining the backlog takes about `1,800 / (18 − 12) = 300 seconds`. Measure both flush and replay. A slow replay stage can leave reads stale while remote flush acknowledgements remain fast. A disconnected follower that requires retained WAL can instead create disk pressure on the leader. Bound retention, alert on free space, and plan to reseed a follower that falls outside the retained history. [PostgreSQL replication slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)

**Logical mistake.** An accidental committed deletion also replicates. To recover the pre-deletion order, keep independent backups and sufficient archived history for point-in-time recovery. Test the restore path. A healthy follower may already have faithfully applied the mistake.

## 9. Senior system design interview questions

**Q1. “Checkout needs zero acknowledged-order loss if one zone disappears. What must be true when you return `201`?”**  
The commit must be durable on the leader and an eligible recovery copy outside the leader’s zone. The failure procedure must preserve that copy’s history and enforce a single writer. Name the failure model explicitly. This promise covers one zone’s loss.

*Follow-up — What if the second zone becomes unreachable?* Under the fixed two-copy policy, checkout cannot issue new success acknowledgements until it establishes another qualifying copy. Put deadlines on requests, surface ambiguous commit outcomes correctly, and expose degraded write availability operationally. Quietly switching to local-only acknowledgement changes the contract.

**Q2. “A customer got `201`, then `404`. How would you investigate?”**  
Correlate the order ID and request key with the responding write node, commit outcome, read node, read snapshot and any promotion. Check the authoritative leader with a fresh read. If it has the order and the follower later shows it, stale routing explains the symptom. If the new leader lacks the order, inspect which histories survived and which node was promoted.

*Follow-up — Would waiting 500 ms before reading fix it?* A fixed delay works only while actual lag stays below the guess. During overload or disconnection, that assumption fails. A leader read or a verified replay position gives the application an enforceable condition.

**Q3. “What would you measure in a failover drill?”**  
Measure the **recovery point objective** (RPO), the tolerated amount of data loss, against actual acknowledged orders missing after promotion. Measure the **recovery time objective** (RTO), the target time to restore service, against elapsed time until clients can complete the promised operation. In this example, track successful fresh reads and successful two-copy checkouts separately.

*Follow-up — Is a successful health check enough?* Exercise the customer path. Persist the IDs of observed `201` responses in the test client, interrupt the leader, reconnect through the production-style endpoint and verify every ID. Then place a new order and verify its required remote acknowledgement.

**Practical exercise.** At failure, the checkout commit ends at `520`. The leader returned `201` under a one-remote-flush rule. Follower A has flushed `525` and replayed `515`. Follower B has flushed and replayed `518`. Both are on the leader’s history. Pick a promotion candidate, decide where an immediate confirmation read can succeed, and identify the extra evidence needed to resume protected writes.

**Model answer.** Choose A after fencing the previous leader. A has the full commit on durable storage. At the stated instant neither follower can show the order in a fresh snapshot. Once A replays through `520`, a fresh read there can show it. Before resuming protected acknowledgements, verify an eligible independent standby follows A’s authoritative history and that the new leader actually waits for its durable flush.

## 10. Key takeaways and revision notes

| At the whiteboard, ask… | A precise answer names… |
|---|---|
| What happened before the client saw success? | The commit position, which nodes acknowledged it, and whether each received, flushed or applied it. |
| Which failure can the order survive? | The failure domains, surviving durable history, eligible successor and fencing procedure. |
| Which read must see the order? | The user’s consistency requirement, the selected node and when its read snapshot begins. |
| When is recovery complete? | The first moment the service can again fulfill its promised operation, including its durability policy. |

**Self-check**

1. A follower has flushed the order and replayed only the preceding transaction. Can it recover the order after restart? Can it show it in a fresh read right now? **Yes, assuming its durable storage survives. It can show the order after replay reaches the commit.**
2. Two followers report positions `700` and `710` after a split-brain incident. Is `710` enough evidence to promote the second? **No. Establish history ancestry, acknowledged commits and exclusive authority.**
3. The service restores reads in one second and protected writes in seven. What was checkout’s recovery time? **Seven seconds, if checkout requires the protected write.**

**Next topic · 03/25 · Replication lag.** We’ll use the gap between `F1` flushing `120` and replaying `116` to distinguish transport delay from replay delay and decide which measurement predicts a stale customer read.
