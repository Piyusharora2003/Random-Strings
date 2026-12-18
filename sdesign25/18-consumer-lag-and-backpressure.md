# 18/25: Consumer lag and backpressure

Module: Messaging

**In one minute:** Lag tells you how far processing has fallen behind. Backpressure prevents that backlog from turning into an unbounded queue inside your application or overwhelming the next dependency. Measure lag and event age per partition, cap outstanding work, and commit progress only after durable processing. A pause moves the backlog upstream; it does not create capacity.

## 1. What they are

**Consumer lag** is distance between what a stream can offer and the progress made by a consumer or group. With Kafka, a common measure is the difference between the partition end position used by the monitor and the group's committed next offset. Be explicit about those definitions: a client fetch-position metric can look healthy while the application's worker queue is full. Offsets measure positions, not always a count of deliverable events; compaction, transactions and control records can introduce gaps.

**Backpressure** is a mechanism for slowing intake when the receiver cannot keep up. It might be a consumer pausing fetches, a subscriber requesting a limited number of items, or a producer limiting admission in response to downstream pressure. It is different from **load shedding**, which rejects or drops eligible work. For durable order events, pause or defer rather than silently drop.

## 2. Why they are needed

A Spring Boot fulfillment service consumes OrderPaid events and writes shipping jobs to PostgreSQL. When the database slows, the polling loop can still pull events quickly. If it submits them to an unbounded executor, broker fetch lag may fall while the JVM burns memory holding unprocessed records. If offsets advance on receipt, restart may skip those records entirely.

Design for two goals: keep accepted events durable until they are processed, and bound the local work-in-progress so a slow dependency doesn't turn into a JVM outage.

## 3. First principles: Rate, backlog and age

For a sustained interval, backlog growth is approximately arrival rate minus completion rate. At 500 records/s in and 350/s processed for two minutes, backlog grows by about 18,000 records. If later throughput reaches 650/s while arrivals remain 500/s, it takes about 120 seconds to catch up, not 18,000 divided by 650: new records still arrive. This calculation assumes stable rates and an even distribution of work; compute it per partition if traffic is skewed.

Track both **distance** (offset lag) and **time** (how long pending work has waited). A small lag can hide an old event stuck behind repeated failures. A large lag can be harmless for a batch consumer with loose freshness requirements. When computing age from producer timestamps, consider clock skew and validate the timestamp source; use a trustworthy ingestion timestamp where appropriate. Monitor both oldest unfinished age and end-to-end processing latency for completed work.

## 4. Internal working: Find where the queue grew

~~~text
Producer -> durable log -> bounded local intake -> workers -> SQL commit
                 ^                  |                |
                 |           pause / resume         v
                 +-------- commit completed prefix only
~~~

1. Compare arrival and durable completion rates. Look at maximum lag and age across partitions, not just fleet averages.
2. Cap queued plus in-flight work by count **and** by bytes or measured cost. Stop admitting more at a high-water mark; resume below a lower mark to avoid toggling on every completion.
3. With Kafka, pause the pressured partitions but keep polling often enough to maintain participation in the group. Leave healthy partitions running where capacity is genuinely available.
4. Commit only the next offset after the processed prefix of records already delivered, respecting the consumer's position and partition boundaries. Example: after offset 120, if 121 is pending and 122 is completed, the next offset you may commit is 121; once 121 completes, you may commit 123 in this example. Completion should mean durable effects, not enqueueing.
5. If consumer throttling only moves backlog to the broker, check retention, broker storage and the recovery estimate. If sustained throughput falls short, reduce upstream arrival rates, add usable capacity, or redesign the hot lane.

## 5. Real-world examples

- **Verified: Apache Kafka.** [KafkaConsumer Javadoc](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) distinguishes current position from committed position and describes pause/resume and polling when processing runs on separate threads. A pause does not replace polling, and the consumer API is generally not thread-safe.
- **Verified: Reactive Streams.** The [Reactive Streams specification](https://github.com/reactive-streams/reactive-streams-jvm#specification) defines demand signaling: a subscriber requests items and a compliant publisher respects outstanding demand. This only bounds the parts of the pipeline that actually honor demand; adapters, prefetch and other buffers still need accounting.
- **Illustrative: fulfillment.** Limit concurrent database work to a measured number of connections and spare write capacity. Give independent payment or order-status traffic protected capacity rather than sharing one overloaded worker queue.

## 6. Java/Spring implementation sketch

Start with listeners that process sequentially per partition and commit only after successful database processing. If you need an asynchronous path, use the following ownership model or a framework feature with equivalent guarantees. The example is pseudocode, not drop-in Spring configuration.

~~~java
// Poll thread owns the KafkaConsumer and assignment state.
while (running) {
    for (Completion c : drainWorkerCompletions()) {
        if (stillOwns(c.partition(), c.assignmentEpoch())) {
            tracker.recordOutcome(c); // only durable success advances prefix
        }
    }
    commitSafeProgress();
    applyPauseResumeFromWatermarks();

    for (var record : consumer.poll(pollWait)) {
        stageWithinReservedCapacity(record);
    }
    dispatchAvailableWorkInPartitionOrder();
}
~~~

Workers perform idempotent SQL work and report outcomes to the poll thread. Disable auto-commit when managing offsets this way. Reserve capacity for records that the next poll can return: pausing cannot un-return an existing batch. Cap poll batch size and account for client prefetch, payload size and per-partition buffering; a record-count cap alone does not bound bytes. Keep completion/control messages bounded without dropping acknowledgments needed for progress.

On revocation, stop dispatch for affected partitions, commit only safely completed progress where the group protocol allows it, and disregard late completions for obsolete assignments. An old worker can still finish a DB operation after revocation, so use durable deduplication and any necessary business-version guard. Test handling of rebalance, cancellation and commits that fail. Do not advance on transient failure unless a durable, explicitly approved parking path takes responsibility.

## 7. Trade-offs and alternatives

- **Scale consumers:** Helps when several partitions have work and the sink can handle more parallelism. If four partitions are already assigned to four workers in one group, a fifth consumer cannot give the same group a fifth partition. For one hot key, changing concurrency can violate ordering without speeding up its serialized work.
- **Batch writes:** Amortizes database round trips but increases per-batch latency, replay work and possibly lock duration. Keep batches bounded by size and time.
- **Pause vs queue:** A broker backlog is durable within retention and visible to operators. A large application heap buffer is neither. A short local buffer may smooth bursts; do not substitute it for a sustained capacity plan.
- **Slow producers or defer optional work:** When the sink is the bottleneck, more consumers may add lock or connection contention. Use quotas, scheduling or reduced enrichment if allowed. Critical durable events keep their own contract and must not be silently discarded.

## 8. Failure scenarios and recovery

**Lag grows after the sink slows.** At t0 database writes take longer and pool waits climb; at t1 fewer commits finish and age rises. Pause admission to stay within the memory and connection budget, investigate the sink, and ramp up after recovery. Don't blindly raise concurrency on a saturated database.

**Lag looks low but the service is behind.** Fetch position is near the end while thousands of records wait in an executor. Compare end position, fetch position, committed progress and actual completion. Inspect local queue age and memory. If commits already got ahead of durable processing, audit from the durable sink and replay a known safe range with deduplication.

**Pause and resume flap or a rebalance repeats work.** Use separate thresholds and poll regularly. A stalled offset can make a healthy partition look slow; check blocked events and oldest age. Stop old assignments from advancing progress, reconcile uncertain effects and monitor replay pressure. Alert before age approaches retention, not just after lag exceeds a fixed count.

## 9. Senior interview questions and practice

**“Lag doubled. Would you add consumers?”** Check per-partition skew, input rate, durable completion rate and sink headroom first. Add parallelism if there are independent partitions and resources. A hot partition, exhausted database or poison event usually needs a different fix.

**“What happens if I stop polling to slow down?”** You may exceed the configured poll interval, lose group ownership and cause repeat work. In Kafka, pause the pressured partitions and keep servicing the consumer loop. **Follow-up:** The usual fix for missed polls is bounded processing and decoupled workers where needed, not an arbitrarily large poll interval.

**“How would you test backpressure?”** Simulate two partitions and delay one worker on a latch. With watermarks 100 and 50 outstanding records, assert that the pressured partition pauses at the high mark, polling continues, local capacity is never exceeded including returned records, and intake resumes below 50. Hold offset 121 while 122 completes and verify progress does not skip 121. Then revoke the partition while work is in flight; verify the old completion cannot advance offsets and a redelivery doesn't repeat the effect.

## 10. Revision notes

- Measure accepted, fetched, durably applied and committed progress separately.
- Bound work in progress and watch age, not only offset distance or CPU.
- Backpressure prevents overload propagation; catch-up still requires processing capacity above arrivals.
- **Self-check:** Arrivals 400/s, completions 450/s, backlog 10,000: about 200 seconds at steady rates. Does pausing delete pending records? No; it stops intake and leaves backlog upstream subject to retention.
- **Next: The outbox pattern.** Make a local commit and the intent to publish an event durable together.

[Course index](./README.md)
