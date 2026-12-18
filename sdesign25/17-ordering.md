# 17/25: Ordering

Module: Messaging

**In one minute:** Order messages only where the business needs it. For an order service, route events for the same order to one partition and assign each order a monotonically increasing version in the database. The broker orders its records, not your business operations across producers, and worker threads can finish out of order even when messages arrive in order. A consumer should detect duplicates and gaps explicitly.

## 1. What it is

**Ordering** defines which event comes before another and within which scope. A total order compares every pair in that scope. A per-order sequence compares updates to one order without imposing an order between unrelated orders. A **partition offset** is a location in a broker log; an **aggregate version** is a business sequence for an entity such as an order. They solve different problems.

Also distinguish append order, delivery order and application order. A broker can preserve the first two for its stream, while a consumer delegates processing to a pool and commits the later result first.

## 2. Why it is needed

A Spring Boot shipping projection receives OrderPaid and OrderCancelled for O42. If it applies cancellation and then a delayed payment event, a naive update can make a cancelled order look ready to ship. Meanwhile, there is usually no reason for O99 to wait for O42. The design should prevent invalid transitions without making the entire checkout fleet run on one queue.

Ordering can also affect correct decisions, not just display state. Applying a shipping action too early cannot necessarily be fixed by overwriting a dashboard later. State the invariant upfront: “No event may reopen a cancelled order,” or “Each ledger delta must be applied exactly once in sequence.”

## 3. First principles: Decide whose order wins

Two workers can have different clocks and send updates through different network paths. Sorting by timestamp or arrival time does not prove that one action caused the other. If two producers publish concurrently, a broker can order the resulting appends, but it doesn't know which database transaction should come first.

Use an authoritative source for business order. For a single order row, a conditional update can increment its version atomically with each state change. Write an event with the resulting version to the outbox in that transaction. If a subscription receives only a subset of those versions, don't treat every skipped number as message loss: use a dedicated contiguous sequence for that stream or explicitly allow sparse versions.

## 4. Internal working: From commits to application

~~~text
Order database: O42 v7 PAID -> O42 v8 CANCELLED
                O99 v3 PAID (independent)

Broker partition 2: ... O42/v7, O99/v3, O42/v8 ...
Broker partition 4: ... O21/v2 ...
Consumer: parallel across partitions; in order within each
~~~

1. Serialize updates for a given order and assign the new version at the source.
2. Route all events for an order by a stable key, typically orderId, using a partitioning contract shared across producers. If relay workers publish v8 before v7, putting both on the same partition preserves that **wrong append order**, so preserve per-key publication order or design the consumer to repair gaps.
3. Keep processing sequential per partition initially, or use bounded per-key queues with explicit completion tracking. On a broker with cumulative offsets, advance only over a completed prefix; an unfinished earlier record must not be skipped.
4. Gate state updates on the business version. For deltas, require the next contiguous version. For self-contained snapshots, an older update can be ignored if the contract explicitly allows replacing earlier state and no individual event effect is required.

## 5. Real-world examples

- **Verified: Kafka.** The [Kafka documentation](https://kafka.apache.org/documentation/) describes ordering within a topic partition, not a total order across a topic's partitions. Stable key routing supports per-entity order when the producer's partitioning contract and partition mapping stay consistent. Verify producer retry and ordering settings before assuming append order from the application's send order.
- **Verified: Amazon SQS FIFO.** [FIFO delivery logic](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html) scopes order to a message group and allows multiple messages in a receive batch. A handler that runs same-group messages from the batch in parallel can still apply effects out of order.
- **Illustrative: checkout.** Order lifecycle events can use orderId. Competition for the last unit of a SKU is a different invariant and needs an inventory-side guard. Per-order order does not serialize writes to inventory across different orders.

## 6. Implementation sketch: Detect a gap in Spring Boot

Assume each order emits every version for this projection, starting at 1, and a projection row (possibly a sentinel at version 0) exists or is safely initialized. Store the projection update and any required local effect together.

~~~java
@Transactional
ApplyResult onOrderEvent(OrderEvent event) {
    var row = projections.findForUpdate(event.orderId());
    long current = row.version();

    if (event.version() <= current) return ALREADY_APPLIED;
    if (event.version() != current + 1) return GAP;

    row.applyValidatedTransition(event);
    row.setVersion(event.version());
    return APPLIED;
}
~~~

This version guard assumes exactly one logical event per version and an authoritative, immutable source. If equal versions with different content are possible, detect them as a data integrity conflict, not an ordinary repeat. Preserve event IDs for auditing or additional deduplication where needed. For APPLIED or a known duplicate, acknowledge only after the database transaction commits.

For GAP, either durably park the event and recover the missing versions, or pause processing with a defined recovery path. A durable parked event needs identity, retention, monitoring and a drain protocol; acknowledge it only after responsibility has transferred to that store. Don't simply block the partition forever if v7 could be sitting **behind** v8 on the same log. In that case, fetch from an authoritative history or park v8 and allow v7 to be reached. A full snapshot is a recovery option only if the missing deltas do not have required individual effects.

## 7. Trade-offs and alternatives

- **One partition:** A simple total append order; limits parallelism and lets one slow item hold up unrelated items. Use only when the whole stream truly needs one order.
- **Per-key partitions:** Parallel processing across routing groups. A hot key still has one logical ordering lane. For example, if one account requires sequential 10 ms operations, adding consumers does not raise that lane's idealized 100 ops/s unless you change the work or batch it.
- **Versioned snapshots vs deltas:** A latest-state cache can often jump from v6 to v8. A ledger applying deltas must see missing v7 or reconstruct its effect from authoritative history.
- **Commutative operations:** Some operation designs make final state independent of order. They may still require deduplication, and the business must tolerate intermediate states. Prefer the weakest ordering guarantee that protects the invariant.

## 8. Failure scenarios and recovery

**Asynchronous handlers reorder completion.** A worker starts v7, takes a slow path, and v8 finishes first. Use per-key sequencing or a version-gated sink; never commit Kafka offset 13 solely because record 12 finished if record 11 is still incomplete. Track oldest outstanding record, gap age and commit lag.

**Partition layout changes.** A hash-based partitioner can send the same key to a new partition after the partition count increases, while earlier events still sit in the old partition. Use a coordinated cutover, for example pause producers, flush and drain through recorded offsets, then switch routing, or use stable routing buckets and migrate ownership explicitly. Test before resizing a stream with strict ordering requirements.

**Dead-lettering skips a prerequisite.** If v7 is poisoned, continuing to apply v8 may break the projection. Park the affected key, repair or replay v7 using its original identity, then drain in sequence. A state-only projection might instead rebuild from an authoritative snapshot. Monitor parked-key age and per-partition skew so one incident is not buried inside average lag.

## 9. Senior interview questions and practice

**“Kafka gives me ordered reads. Why is the database wrong?”** Look for publication racing across producers, routing to different partitions, async completion and offset commits that skip pending records. Test each boundary independently. The database needs its own conditional version check even if delivery is normally ordered.

**“Can I sort by UTC timestamp?”** Not for a strict business invariant; clock skew and network delays can reorder nearby events. Use an authoritative version in the needed scope. **Follow-up:** Two orders with v8 each are unrelated unless a separate authority defines a cross-order sequence.

**“How do I scale an ordered hot key?”** First reduce its serialized work or batch operations. Splitting the key across independent workers can violate its invariant. Split only if you can identify sub-operations that commute or can be reconciled under a different contract.

**Exercise:** Seed O42 at v6, then deliver v8, v7, v7 again and finally repeat v8. Build the delta-mode handler with a durable fake parking store. Assert that v8 is not initially applied, v7 changes state once, and v8 then advances to the final state. Separately check that a complete v8 snapshot can replace v6 for a read-only projection, and explain why the same shortcut would be unsafe for ledger deltas.

## 10. Revision notes

- Choose ordering scope from the invariant, not from broker defaults.
- Key routing controls placement; an authoritative version expresses business order; processing and offset commits must preserve the intended effects.
- Deduplication handles repeats, not missing prerequisites.
- **Self-check:** Does putting v7 and v8 on the same partition repair v8 being published first? No. Can two different partitions use their offsets to compare event order? No.
- **Next: Consumer lag and backpressure.** Measure the distance between production and processing and respond before queues get out of hand.

[Course index](./README.md)
