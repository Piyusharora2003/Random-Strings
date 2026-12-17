# 16/25: At-least-once delivery and deduplication

Module: Messaging

**In one minute:** A broker may redeliver a message even after your handler has done its work. Commit the deduplication marker and business effect in the same database transaction, then acknowledge the message. If the process dies between commit and acknowledgment, the next delivery becomes a no-op. That is one local business effect under defined conditions, not one network delivery or a guarantee for external APIs.

## 1. What it is

**At-least-once delivery** means a message can be delivered more than once. Under the broker's durability, retention and retry conditions, an unacknowledged message can be tried again. It does not mean the handler will eventually succeed regardless of permanent faults, retention expiry, or dead-letter policy.

**Deduplication** recognizes repeats by stable identity. An **inbox table** is a consumer-side database table recording which events a particular logical consumer has applied. An **acknowledgment** tells the broker it may stop delivering a message to that consumer. A Kafka offset commit has a similar purpose but advances a position in a partition, not an individual message receipt.

## 2. Why it is needed

An order service publishes OrderPaid. A fulfillment worker receives it, creates a shipment record, and crashes after the PostgreSQL transaction commits but before acknowledging delivery. A second worker receives the event. Without deduplication, a single paid order could get two shipments.

Acknowledging before the commit reverses the failure: if the process dies after acknowledgment, the broker may never deliver the event again and the order can have zero shipments. Neither ordering alone solves both failure windows. The durable inbox makes repeat delivery safe.

## 3. First principles: Three kinds of identity

1. **Business intent:** What the caller wanted to do. Lesson 12 used an idempotency key for a reservation request.
2. **Event identity:** One published fact. Assign it once, and keep it across relay retries and redrives. A broker receipt handle changes across receives and isn't a good application event ID. A broker message ID or Kafka offset can identify a particular stored record but won't generally identify a republished copy of the same event.
3. **Business invariant:** What must never happen twice, such as creating more than one initial shipment for one order. An independent unique constraint can guard against two distinct event IDs describing the same intended effect.

Scope an inbox marker to the logical handler, not an individual process or replica. Two independent handlers, Fulfillment and Analytics, should each be able to apply the same event once.

## 4. Internal working: Write, then acknowledge

~~~text
Broker -> worker A: OrderPaid E7

PostgreSQL transaction:
  claim (fulfillment, E7)
  create shipment for order O42
  COMMIT marker + shipment
Worker A crashes before ACK

Broker -> worker B: same OrderPaid E7
  claim conflicts -> no new shipment
  transaction completes -> ACK
~~~

The primary key serializes concurrent claims. If A rolls back, the other worker can win and apply the effect. If A commits, the other worker skips it. A separate “check, then act, then mark” allows two workers through. An inbox marked processed in a separate transaction *before* the business update can lose the update.

## 5. Real-world examples

- **Verified: Amazon SQS standard queues.** AWS documents possible duplicate delivery and occasional out-of-order delivery. The [visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) hides a received message temporarily but is not an exclusive lock. [SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- **Verified: Apache Kafka.** Kafka's [delivery semantics design](https://kafka.apache.org/20/design/design/#semantics) describes coordinating consumed offsets and produced Kafka records in one Kafka transaction. A separate SQL commit or shipping HTTP call isn't automatically in that transaction. For external sinks, design for cooperation, such as an inbox and transactional local effect.
- **Illustrative: fulfillment.** The consumer creates one local shipment record per intended shipment, then a separate dispatcher makes the external carrier call using a stable operation identity if supported.

## 6. Implementation sketch: Spring Boot and PostgreSQL

Use a composite primary key on `(handler, event_id)`. Validate the envelope, event type and schema before beginning the transaction, and use an appropriate poison-message policy for permanent malformed input.

~~~sql
INSERT INTO consumer_inbox (handler, event_id, processed_at)
VALUES ('fulfillment', :eventId, CURRENT_TIMESTAMP)
ON CONFLICT (handler, event_id) DO NOTHING
RETURNING event_id;
~~~

~~~java
void onDelivery(Delivery<OrderPaid> delivery) {
    OrderPaid event = validate(delivery.event());
    txTemplate.executeWithoutResult(status -> {
        if (inbox.tryClaim("fulfillment", event.id())) {
            shipments.createOnceForPaidOrder(event.orderId());
            // If publishing a follow-up, insert its outbox row
            // in this same transaction with a stable event ID.
        }
    });
    delivery.ack(); // Only after the transaction really committed.
}
~~~

This is pseudocode; use the listener/container's actual manual acknowledgment mechanism and make sure the listener isn't already inside a larger database transaction that still has to commit. Disable acknowledgment modes that can advance on receipt or on a caught exception. If a business failure should trigger retry, let the transaction roll back and leave the message unacknowledged. If an input is terminal, acknowledge only after durable handling under your policy, such as routing it to a dead-letter queue.

For Kafka with asynchronous processing, commit only the next offset after the **contiguous** sequence of successfully processed records for that partition. If offset 12 succeeded but 11 is pending, committing 13 skips 11 on recovery. Start with sequential processing per partition unless you need and can test ordered completion tracking.

## 7. Trade-offs and alternatives

- **Inbox storage:** One million unique messages/day × seven days = seven million markers before indexes and overhead. Set retention from maximum redrive and replay horizons, not just normal delivery delays. Late replay after deletion may apply again; a domain uniqueness rule can outlast the inbox.
- **Natural idempotency:** A versioned full-state update can accept only newer versions and avoid an inbox for some projections. A delta such as “increase quantity by one” is not safe to replay without identity. Also, ignoring old versions does not repair missing deltas.
- **Offsets as state:** A sink can persist progress atomically with its data for a strictly ordered input stream. This can bound metadata but couples processing to partition identity and replay semantics. Offsets do not deduplicate semantic copies at different positions.
- **External side effects:** An inbox cannot atomically enroll an arbitrary carrier API. Use a durable dispatch intent, provider-supported idempotency, and reconciliation for unknown outcomes; otherwise state the limitations.

## 8. Failure scenarios and recovery

**Concurrent duplicates after visibility expires.** A stalls before its DB commit; B receives the event and attempts the same insert. With reasonable lock-wait bounds, B either observes A's committed claim or can apply the effect after A rolls back. Extending visibility reduces extra work but does not replace correctness at the sink.

**Broker acknowledgment fails.** The database is already committed, so don't undo the shipment. Allow redelivery and acknowledge the duplicate after checking the committed marker. Track unique effects separately from total deliveries and acknowledgments.

**A poison event never succeeds.** A permanently invalid event can block an ordered stream or generate a retry storm. Bound retries and preserve the event identity, failure reason and relevant context in a dead-letter path. Decide explicitly whether parking it permits progress or whether ordering requires pausing that key or partition. Re-drive only when safe; don't assign a new ID just to bypass deduplication.

**A retry publishes the same fact with a new event ID.** The inbox sees two events. Keep stable IDs in the producer/outbox and enforce a business uniqueness constraint for effects that must not repeat. Monitor dedup hits, processing latency, retries, age of unprocessed work and inbox eviction.

## 9. Senior interview questions and practice

**“Why not acknowledge before writing?”** A crash then loses the effect. Write first and add atomic deduplication so the opposite crash window leads to a harmless replay.

**“Is this exactly-once?”** It is one local business effect for a retained event identity, assuming an atomic durable database transaction, all writers using the same guard, and successful eventual handling. It isn't one delivery or automatically one external action. **Follow-up:** A second logical consumer needs a different namespace, not a different incoming event ID.

**“Does deduplication fix out-of-order events?”** No. It tells you whether you've seen this ID, not whether a prerequisite event was applied. Choose an ordering scope and state-transition strategy separately.

**Exercise:** With a test database and fake acknowledgment, deliver E7 and throw after commit, before ACK. Deliver E7 to another handler instance. Assert one inbox row, one shipment, and ACK only after durable completion. Then throw before commit and verify replay does create the shipment. Add two concurrent deliveries using a barrier, and two distinct event IDs for the same order to test the separate domain constraint.

## 10. Revision notes

- Assume acknowledgment may be lost after the effect commits.
- A unique inbox claim plus the local effect must commit together; ACK afterward.
- Stable IDs, retention and downstream capabilities define the limits of the guarantee.
- **Self-check:** Do two replicas use different handler names? No, not if they share one logical effect. Will a marker prevent a duplicate after it is pruned? No, unless another invariant catches it.
- **Next: Ordering.** Choose where order matters and what to do when a later event arrives before an earlier one.

[Course index](./README.md)
