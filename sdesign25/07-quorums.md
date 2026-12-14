# SDesign25 · Topic 07/25 · Quorums

**Module:** Consistency

**In one minute:** When the read and write groups come from the same fixed set of replicas, `R + W > N` guarantees they share at least one replica. It does not tell you which version wins, whether acknowledgements survive a restart, or whether two clients can safely claim the last item. Those guarantees come from the rest of the protocol.

## 1. What it is

A quorum is a set of participants large enough for a protocol to make a decision. The decision could be “acknowledge this write,” “return this read,” or “elect this leader.” The rules differ by protocol.

For a replicated key, let **N** be its number of assigned replicas, **W** the number of qualifying write acknowledgements, and **R** the number of qualifying read responses. These counts refer to distinct replicas for the same key, not application instances or all the servers in the cluster. A simple majority is `floor(N/2) + 1`, but read and write thresholds need not both be majorities.

## 2. Why it is needed

An order service changes an order status from `CREATED` to `PAID`. If it returns as soon as one replica updates, the order page can reach a different, stale replica. If it waits for every replica, one down server can stop all progress.

A quorum lets you choose how many replies to wait for and still reason about what information two operations have in common. Before choosing a number, decide which guarantee the endpoint needs: read freshness, durable acknowledgment, or mutually exclusive decisions. They are not interchangeable.

## 3. First principles: prove the overlap

Suppose there are five eligible replicas. A successful write reaches three. Only two replicas are outside that set, so a read of three cannot entirely avoid the write group.

More generally:

```text
Minimum intersection = max(0, R + W - N)
```

With `N=5, W=3, R=3`, the minimum is one. With `W=3, R=2`, a write to A/B/C and read from D/E are disjoint. The inequality is strict for a reason.

`2W > N` separately ensures two successful write groups overlap. That still does not make their writes mutually exclusive: an overlapping replica can accept both unless the protocol requires it to reject or order one. And a read that intersects a completed write only has access to its evidence; the read algorithm still must interpret that evidence correctly.

## 4. Internal working: follow one order

Assume a fixed three-replica set, comparable versions assigned by a trusted ordering mechanism, and full-value reads in this teaching model. A qualifying write ACK means the version is durably stored **and available to this read path**.

```text
Initially:  A: v17 CREATED  B: v17 CREATED  C: v17 CREATED

Write v18 PAID, W=2:
  A stores v18 -> ACK
  B stores v18 -> ACK      coordinator returns success
  C is delayed

Read after success, R=2:
  C returns v17, B returns v18
  choose v18 according to the version rule
```

Do not vote on which value occurs most frequently. In a five-replica system, a read of three can receive two old values and one newer value; majority-by-value would discard the evidence that intersection was meant to provide. Fetch enough qualifying responses, apply the protocol's version rule, and reconcile when it requires reconciliation. A tombstone is a versioned deletion, not an empty response that can be silently ignored.

The distinction from Lesson 03 matters: a durable log receipt is not necessarily read visibility. If replicas ACK at flush but answer reads from a lagging applied state, this diagram's read assumption is false. Enforce a visibility barrier or use a different read path.

## 5. Real systems and an illustrative design

- **Apache Cassandra:** Consistency levels let the client choose how many replicas must participate. At replication factor three, `QUORUM` means two. `LOCAL_QUORUM` counts within the local data center, not across all replicas. Cassandra resolves conflicting mutations using timestamps; do not mistake the winning timestamp for an unqualified real-time guarantee. [Apache Cassandra architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html#tunable-consistency)
- **Original Amazon Dynamo:** Its sloppy quorum could use healthy fallback nodes outside the normal replica group, with hinted handoff to return data later. This improves availability during some failures, but the fixed-set overlap proof no longer applies by itself. This is the original design paper, not a claim about modern DynamoDB internals. [Dynamo paper, sections 4.5–4.6](https://web.stanford.edu/class/cs244/papers/amazon-dynamo-sosp2007.pdf)
- **Illustrative Spring Boot order service:** Use a replicated status view where appropriate, but perform inventory allocation using a database constraint or atomic conditional update at the authority that owns stock. A read of the status view does not reserve inventory.

## 6. Implementation sketch: thresholds are not the whole protocol

In a production Java service, let the database and its driver implement the quorum protocol. Set the required consistency for the operation and propagate a deadline without silently downgrading. To understand what the coordinator is doing, here is a deliberately incomplete algorithm:

```text
read(key, deadline):
    placement = trustedPlacementFor(key)
    send read requests in parallel to placement.replicas
    collect R distinct eligible responses before the deadline
    reject a stale placement epoch using the membership protocol
    if fewer than R qualify: return unavailable or timeout
    resolve values using the configured version/conflict rule
    perform required repair or read-back before returning, if
      the consistency contract requires it
```

For a write, accept only distinct ACKs that refer to the same mutation and placement epoch and meet the durability policy. In Java, coordinating completions via one event loop or a thread-safe accumulator avoids races between a timeout and the final ACK. Pending requests need bounded resource usage; cancelling a local future does not undo a remote write.

Use a stable mutation ID if a timeout may lead to retry. Avoid automatic retries for non-idempotent operations such as an increment unless the protocol deduplicates them. This sketch is not a linearizable register implementation and does not implement membership changes, recovery, or version assignment.

## 7. Trade-offs and alternatives

| Fixed set with N=3 | Read can succeed with | Write can succeed with | Guaranteed overlap? |
|---|---:|---:|---|
| R=1, W=1 | 1 reachable replica | 1 reachable replica | No |
| R=2, W=2 | 2 reachable replicas | 2 reachable replicas | Yes |
| R=1, W=3 | 1 reachable replica | 3 reachable replicas | Yes |
| R=3, W=1 | 3 reachable replicas | 1 reachable replica | Yes |

Counts assume each reachable replica can actually respond under the protocol. An ACK at one replica has different durability implications from three durable copies; wide geographic placement may also make quorum latency depend on a remote round trip.

With parallel fan-out, the threshold selects the kth qualifying response, not the average. If three qualifying replies arrive at 3, 7, and 80 ms, waiting for two costs about 7 ms in this example, before coordinator overhead; with the fastest replica down, the same setting may wait 80 ms. Track latency under degraded conditions as well as healthy ones.

Quorums are a building block, not a replacement for a leader, database isolation, or consensus. A single authority can simplify write ordering; Raft adds rules to agree on a durable history across leadership changes. For a stale-tolerant cache, waiting for a quorum on every request may not be worth the latency or fan-out.

## 8. Failure scenarios and recovery

- **Network split:** A/B can see each other; C is isolated. For `R=W=2`, A/B can complete operations while C cannot. Changing C to `W=1` changes the promise; it does not restore the old guarantee.
- **Timeout after delivery:** A and B store the mutation but their replies do not reach the coordinator before its deadline. The client sees a timeout, yet a later read can observe the mutation. Reconcile or retry with the same mutation ID; do not translate timeout into “definitely rolled back.”
- **A failed write appears, then disappears from reads:** With `N=3, R=W=2`, only A stores v18 before the writer times out. A read from A/B can return v18; a later read from B/C can return v17 if there is no repair or other coordination. Intersection covers acknowledged writes, not v18 in this trace. A linearizable protocol needs additional rules so an observed value does not go backward in this way.
- **Membership change:** A write succeeds in the old set A/B/C, then a read uses D/E/F. Each met its local threshold, but there is no shared replica. Use a protocol that validates epochs and transfers data safely or coordinates old and new configurations before permitting operations in the new set.
- **Clock skew and correlated failure:** Timestamp-based conflict resolution may prefer a write from a fast clock even if it occurred earlier. Separately, two ACKs in the same failure domain do not protect against losing that domain. Choose ordering and replica placement according to the actual guarantee.

## 9. Senior interview questions and practical exercise

**“Does R + W > N imply linearizability?”** No. Prove fixed-set overlap first, then ask how versions are ordered, partial writes are handled, reads are reconciled, and ownership changes are coordinated. Linearizability also cares about real-time ordering of operations.

**“Can I lower the read quorum during an incident?”** Only if the endpoint is designed to expose weaker data. A status dashboard may label data stale; an authorization or inventory decision must not silently reinterpret an unavailable read as a safe answer.

**“How does local quorum affect a customer who changes regions?”** The read quorum in region B need not overlap the write quorum in region A. To promise read-your-writes across regions, route back to the write authority or use a protocol that can prove the destination has caught up. **Follow-up:** If waiting is bounded, define the fallback when the new region is behind.

**Exercise:** Build a deterministic Java test with three in-memory replica stubs and controllable completion order. Set A/B to v18 and C to v17; assert every legal two-response read can find v18. Change the test so only A has v18 and assert B/C can miss it. Then allow one replica to ACK twice and assert it is counted once, and simulate a read deadline with only one response. Finally, simulate the partial-write read sequence in Section 8 and explain what additional property the mock protocol lacks. This tests the reasoning, not a production driver or storage system.

## 10. Key takeaways and revision notes

1. Start with the replica universe and define what counts as an ACK or read response.
2. Prove intersection; then prove that an intersecting response reveals the required version.
3. Separate successful acknowledgement from observed visibility, durability, and transaction correctness.
4. Test partitions, timeouts, and membership changes rather than only the happy path.

**Self-check:** With `N=5` and `W=4`, what is the smallest read size that guarantees overlap? **Two**, because a read of one could select the only replica outside the write set. Do two local quorums in separate regions necessarily overlap? **No.**

**Next · Topic 08/25 — Consensus (Raft).** A quorum gives votes a shared participant. Raft adds terms, an election rule, and a log commitment rule so replicas agree on the same ordered history.
