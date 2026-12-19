# 20/25: Dead letter queues

Module: Messaging

## In one minute

A **dead letter queue (DLQ)** isolates messages the normal consumer cannot finish. Retry transient failures within a budget; quarantine messages that need a fix. A DLQ is not a successful business outcome or a permanent archive. Give it an owner, alert, retention window, and a replay procedure that preserves business event IDs and protects live traffic.

## 1. What it is

A DLQ is a separate queue, topic, or durable store for deliveries that cannot be processed automatically under the current policy. An **acknowledgement** tells a transport it can stop delivering a message to this consumer; **redrive** moves quarantined messages back to a processing destination. A *poison message* repeatedly fails under the current handler, such as an event with an unsupported schema.

A message sent to the DLQ remains unresolved. Whether the related order, payment, or shipment is safe to advance is a separate business decision.

## 2. Why it is needed

Imagine a fulfillment worker receives `OrderPlaced` with a status its parser doesn't support. Immediate retries waste CPU and fill logs. In a sequential stream, that same record can block healthy events. Acknowledging and discarding it keeps throughput up but loses the only work item that could trigger fulfillment.

Quarantine preserves useful evidence and lets unrelated work continue when the business ordering rules allow it. It also gives the owner a place to recover events after the parser is fixed.

## 3. First principles: separate three outcomes

| Outcome | Example | Action |
| --- | --- | --- |
| Success, including already applied | Fulfillment job exists for the event ID | Acknowledge after durable success |
| Likely transient | One database lock timeout | Retry with a bounded delay and jitter |
| Needs intervention | Unsupported schema or exhausted retry budget | Quarantine durably, then acknowledge if the app owns the handoff |

Classify failures by whether another attempt can plausibly succeed, not just by exception class. Malformed data usually needs inspection; widespread connection failures suggest a dependency outage, so pause or slow consumption instead of turning every valid message into a dead letter. A valid domain rejection may instead be a normal business outcome, such as an order rejected for insufficient stock.

## 4. Internal working

```text
Source -> Fulfillment worker -> local commit -> ACK
                 |
                 +--> transient -> bounded delayed retry
                 |
                 +--> terminal -> durable quarantine
                                       |
                              inspect, fix, replay
```

1. Receive the message and preserve its stable event ID and source identity.
2. Validate the envelope, then attempt the business operation.
3. Acknowledge only once success or the relevant durable handoff is confirmed.
4. Give the quarantine record a reason, first/last failure times, observed attempts, consumer version, source reference, and a protected payload or a retained pointer.
5. Fix the cause. Replay at a controlled rate and verify the business effect, not just that the DLQ depth went down.

Some brokers handle the move. In an application-managed design, the app must handle the crash window between recording quarantine and acknowledging the original.

## 5. Real-world examples

- **Amazon SQS:** A source queue's redrive policy uses `maxReceiveCount` to move repeatedly received, unprocessed messages to a DLQ. That's a count of receives, not a count of thrown Java exceptions. A crash or a visibility timeout can therefore contribute. [SQS DLQ policies](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- **Amazon SQS redrive:** The destination can receive redriven messages alongside new traffic. SQS assigns a new transport message ID on redrive, so use the producer's event ID for application deduplication. Managed redrive does not filter or edit messages in transit; for a controlled subset, use a separate replay tool or an isolated staging workflow. [SQS redrive documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html)
- **Illustrative Java system:** An order service uses an outbox (Lesson 19). Its fulfillment consumer quarantines unsupported order events without undoing the already committed orders. Operations reconciles those orders against successful fulfillment after replay.

## 6. Implementation and concurrency

In a Spring Boot service, start with a broker-managed DLQ when it fits your needs. For explicit classification and searchable failure context, this alternative stores quarantine records in PostgreSQL. Java-style pseudocode:

```java
void onDelivery(Delivery d) {
    try {
        fulfillment.applyOnceInTransaction(d.body());
    } catch (KnownProcessingException e) {
        if (policy.shouldRetry(e, d.deliveryCount())) {
            transport.defer(d, policy.delay(d.deliveryCount()));
            return;
        }
        quarantine.saveOnceAndCommit(d.sourceKey(), d, e);
        transport.ack(d);
        return;
    }
    transport.ack(d);
}
```

- `applyOnceInTransaction` inserts an inbox key `(consumer, eventId)` and applies the local effect atomically (Lesson 16). A failure rolls back both. Treat ambiguous commit outcomes as retriable and let a repeat discover any prior committed success.
- The quarantine insert has a unique key scoped to the consumer and source record, such as topic/partition/offset, or a stable original delivery identity. This works even when a bad payload cannot be decoded. Two workers can race after a visibility timeout; the uniqueness constraint collapses duplicate quarantine writes.
- If a quarantine insert fails, do **not** acknowledge. If it commits and the worker crashes before ACK, redelivery can find the same row. If using a separate broker for the DLQ, confirm the publish before ACK and assume duplicate DLQ copies are possible, or use a durable DB handoff plus an outbox relay.
- The example assumes a transport with an explicit per-delivery acknowledgement and defer operation. For a partitioned log, a committed offset can cover a whole prefix. Only advance past durably handled or quarantined records, and never commit across an unresolved earlier offset (Lesson 18).
- Replay tooling should keep the same business event ID, add a separate replay attempt ID for tracing, and restrict access to payloads. If a semantic correction changes the meaning, model it as an explicit correction with its own ID and an audit link, rather than silently modifying an already-applied event.

## 7. Trade-offs and alternatives

- **Broker-managed DLQ:** Less code and fewer handoff states. Verify the broker's move guarantees, retention, ordering, and metadata. Use application telemetry for details that the broker doesn't capture.
- **Retry queue or scheduled retries:** Use for short expected outages, with capped exponential delay and jitter (Lesson 11). This is automated retry, not a terminal destination.
- **Pause consumption or block one business key:** Prefer this for a broad outage or an exact-order workflow where skipping a record would make future transitions unsafe. A partition pause may also delay unrelated keys on that partition.
- **Durable application quarantine:** Useful for searchable reasons, selective replay and audit. It adds writes, lifecycle management, permissions, and a recovery workflow to own.

## 8. Edge cases, recovery, and scale

**Crash after quarantine:** T0 a worker receives E7; T1 the quarantine transaction commits; T2 it dies before acknowledging. At T3 another worker repeats the quarantine insert using the same source key, sees it already exists, and acknowledges. No new business effect is implied by either ACK.

**Ordering gap:** Order A42's version 7 fails and is quarantined; version 8 arrives next. If 8 is a delta that depends on 7, park 8 durably and recover the missing version or rebuild the order projection from an authoritative source. If 8 is a complete replacement and the business contract allows skipping older versions, apply 8 with a version guard. Don't assume a FIFO transport restores the original order after redrive (Lesson 17).

**Replay overload:** Consumers sustain 500 events/s and live traffic averages 350/s. The theoretical headroom is 150/s, before variance and retries. Replay 60,000 events at an initial 50/s and allow about 20 minutes at that rate. Pause if live lag, downstream latency, or re-quarantine rate rises. A falling DLQ count alone might only mean failures moved back to the source.

**Retention expiry:** Monitor oldest quarantined age against the recovery deadline and alert on unexpected growth. For SQS standard queues, original enqueue age counts toward expiration in the DLQ; AWS recommends longer DLQ retention than source retention. Restrict access, redact logs, and keep payload references readable for the entire recovery window. [SQS retention behavior](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html#understanding-message-retention-periods-for-dead-letter-queues)

## 9. Senior interview questions and exercise

**Does redriving a message mean its business effect will happen twice?** Not if the effect and dedup key commit together, the original event ID survives redrive, and you retain dedup records for the supported replay horizon. A remote payment still needs its own idempotency or reconciliation.

**Would you send all errors to a DLQ immediately?** No. Distinguish record-specific failures from dependency health, spend a bounded retry budget, and quarantine only when automated recovery is no longer appropriate.

**Follow-up: What if the first retry appears to succeed, but the process loses the ACK?** Deliver again and verify the inbox key before applying the effect. Transport acknowledgement and business commit are separate steps.

**Exercise:** In a Java integration test, send E1 with an unsupported schema and E2 with a valid one for a different order. Inject failure after E1's quarantine commit but before ACK and redeliver it. Assert one quarantine row and one fulfillment job for E2. Then deploy a handler that can decode E1, replay E1 twice under new transport IDs, and assert exactly one fulfillment job for E1. Add a second test that parks version 8 when version 7 of the same order is missing. Use deterministic fault hooks rather than sleeps.

## 10. Key takeaways and revision notes

- A DLQ separates failing work from normal traffic; it doesn't repair the business state.
- Acknowledge after durable success or durable handoff. Plan for duplicate delivery on both paths.
- Preserve event IDs and choose a per-key ordering policy before enabling replay.
- Start replay slowly and measure successful effects alongside live lag and re-quarantine rate.

**Self-check:** Why deduplicate by business event ID instead of the broker's message ID? What would you do if a new deployment suddenly sends most orders to the DLQ?

**Answers:** Redrive can change transport identity. For a widespread regression, pause or slow the affected consumers, roll back or fix the handler, and validate a small replay before increasing the rate.

**Next:** Lesson 21, Cache stampedes: what happens when many requests hit the same missing key at once.
