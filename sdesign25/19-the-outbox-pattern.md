# 19/25: The outbox pattern

Module: Messaging

## In one minute

When an order changes, write the order update and an **outbox row** in the same database transaction. A separate worker publishes the committed event and records the broker acknowledgement. If the worker crashes after publishing but before recording the acknowledgement, it may publish again. Keep the event ID stable and make consumers idempotent. The outbox makes **business state and the intent to publish atomic**, not the database and broker.

## 1. What it is

An outbox is a durable record of messages your service intends to send. It lives inside the same transaction boundary as the business data. A **relay** is the worker that forwards those messages to the broker; it can poll the outbox table or use change data capture (CDC) to read committed changes from the database log.

Prerequisites: a local transaction commits all its writes or none, a broker acknowledgement means only what your broker configuration promises, and idempotency means applying the same event again does not repeat its effect.

## 2. Why it is needed

Imagine an order service accepts order A42 and a fulfillment service only learns about it through messages:

- **Commit first:** The database saves A42, then the process dies before sending. The order exists, but fulfillment never hears about it.
- **Publish first:** Fulfillment receives the event, then the database rolls back. Fulfillment sees an order that never existed.
- **Publish inside the database transaction:** A successful broker write still can't be undone by a database rollback. You also hold database resources while waiting on the network.

A timeout is worse than an explicit rejection: the broker might have accepted the message even though the worker didn't see the reply.

## 3. First principles: what must be atomic?

Make the fact and its event intent share a single commit. For this command, either the state transition exists *with* its event record, or neither exists. Once committed, the relay can be restarted without relying on anything left in the API process's memory.

Separate the guarantees:

| Question | Who answers it? |
| --- | --- |
| Did the order change? | Business transaction |
| Is there durable intent to publish? | Same transaction, via the outbox |
| Did the broker accept a copy? | Relay and broker acknowledgement |
| Was the fulfillment job created? | Consumer transaction |

Eventual delivery is conditional on recovery, retries, and retaining unsent records. A commit does not tell you when the downstream effect will occur.

## 4. Internal working

```text
POST /orders
    |
    v
DB transaction: save A42 + insert E1 -> COMMIT
                                         |
                                  return A42 to client
                                         |
                              relay observes committed E1
                                         |
                             broker <- E1 (key: A42)
                                |             |
                                | ACK         +--> fulfillment
                                v
                          mark E1 published
```

1. The order service chooses event ID E1 once and stores its payload and order version.
2. The API responds after the database commit. It can say “order accepted,” not “fulfillment completed.”
3. The relay claims a bounded batch, commits those claims, and sends outside the database transaction.
4. It records publication only after the broker confirms acceptance at the configured durability level.
5. Fulfillment applies the event in its own transaction and acknowledges consumption after that transaction commits. These steps can finish before the relay records publication.

## 5. Real-world examples

- **Illustrative Spring Boot flow:** Orders emits `OrderPlaced`. Fulfillment stores one job per event. The customer sees “awaiting fulfillment” until a later update. The API stays independent of temporary broker latency, subject to the outbox's storage limits.
- **Documented implementation:** The [Debezium Outbox Event Router](https://debezium.io/documentation/reference/transformations/outbox-event-router.html) maps a row's event ID to a message header and its aggregate ID to the message key by default. Those fields serve different jobs: event identity for deduplication, order identity for partition routing.
- **Documented design:** [AWS's transactional outbox guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) describes relaying from an outbox table and using CDC, and calls out duplicate processing as a consumer concern.

## 6. Implementation and pseudocode

**Write side:** Use the same transaction manager and database for both inserts. This is Java-style pseudocode; repository methods are illustrative.

```java
@Transactional
public OrderId placeOrder(PlaceOrder cmd) {
    var order = orders.insert(cmd); // starts at version 1
    outbox.insert(new Event(
        UUID.randomUUID(), order.id(), order.version(),
        "OrderPlaced", 1, orderPlacedPayload(order)));
    return order.id();
}
```

Here the second number is the payload schema version. Keep event IDs unique and payloads stable on relay retries. For an HTTP retry after a lost response, use a **separate** request idempotency key to return the prior order ID without inserting a fresh order and event (Lesson 12). For updates, generate the order version with a serialized update or a successful optimistic version check, not a wall-clock timestamp.

**Polling relay:** Store `event_id`, `order_id`, `order_version`, `payload`, `created_at`, `available_at`, `lease_token`, `attempts`, and `published_at`. Use `available_at` as the next retry time or the current claim's expiry. Claiming and assigning a fresh token must happen in the same short transaction:

```sql
WITH batch AS (
  SELECT event_id
  FROM outbox
  WHERE published_at IS NULL AND available_at <= now()
  ORDER BY available_at, event_id
  LIMIT :batch_size
  FOR UPDATE SKIP LOCKED
)
UPDATE outbox o
SET lease_token = :fresh_token,
    available_at = now() + :lease_duration,
    attempts = attempts + 1
FROM batch
WHERE o.event_id = batch.event_id
RETURNING o.*;
```

[PostgreSQL documents](https://www.postgresql.org/docs/16/sql-select.html#SQL-FOR-UPDATE-SHARE) this lock-skipping option for queue-like work. Commit, then send each event with a bounded timeout. To mark success, update only where both `event_id` and the original `lease_token` match and `published_at IS NULL`. On failure, use the same guarded update to set a jittered retry time. If a new worker has reclaimed the row, the old worker cannot update its state. **That token guards the database update, not a send already in flight.** Keep batches small enough that work usually finishes before leases expire.

**Consumer:** In one transaction, insert `(consumer_name, event_id)` into an inbox table with a unique constraint, using `ON CONFLICT DO NOTHING`. Create the fulfillment job only if the insert affected one row. Commit, then acknowledge. If the transaction rolls back, both writes roll back and redelivery can try again. Do not call an irreversible external API inside that logic and assume the inbox makes it atomic: use the external service's idempotency key or add a durable handoff and reconciliation.

## 7. Trade-offs and alternatives

| Choice | Good fit | What you pay for |
| --- | --- | --- |
| Poll a table | First implementation, modest traffic, operational simplicity | Poll delay, index maintenance, claim and cleanup writes |
| Capture outbox inserts with CDC | Existing CDC infrastructure or need to avoid frequent polling | Connector recovery, offset and database log retention, schema coordination |
| Use one event store as the source of truth | Domain already modeled as events | Projections, event evolution and a larger architecture change |
| Keep the whole operation in one local transaction | Data and effect are already in one database | No need for a broker handoff |

Use a partial index such as `(available_at, event_id) WHERE published_at IS NULL` and measure scan cost. Batch cleanup of acknowledged rows under a defined retention policy. An outbox is not a saga (Lesson 10): a saga can use an outbox to dispatch a next step, but the outbox doesn't coordinate compensation. It is not a substitute for consumer deduplication (Lesson 16) or an ordering policy (Lesson 17).

## 8. Edge cases, failure recovery, and scale

**Duplicate timeline:** T0 commits A42 and E1. T1 broker accepts E1. T2 worker dies before saving `published_at`. T3 lease expires and another worker resends E1. T4 fulfillment sees two deliveries but only one inbox insert and one job. Marking it published *before* the send would trade the duplicate for possible permanent loss.

**Out-of-order timeline:** Relay A claims version 7, stalls; relay B publishes version 8. A shared order key sends both to the same partition, but the broker can still append 8 before 7. For strict per-order deltas, serialize relay sends per order or use durable consumer-side gap handling with a replay/reconciliation path. If version 8 arrives first, do not mark it processed and just drop it. Applying only the latest version is valid for a replaceable full snapshot, not arbitrary deltas.

**Prolonged outage:** At 400 events/s, 15 minutes without forwarding creates 360,000 pending rows. At 1 KB payload each, that is about 360 MB before row, index, and log overhead. After recovery, 600 sends/s against 400 new events/s leaves 200/s for catch-up: about 30 minutes to drain. Track oldest unpublished age, backlog size, attempts, and publish latency; monitor downstream consumption separately (Lesson 18). Limit worker concurrency, and define what to reject if disk headroom becomes unsafe. Never silently delete pending rows to make room.

For CDC, watch replication slot lag and retained WAL (the write-ahead log). [PostgreSQL's logical decoding docs](https://www.postgresql.org/docs/16/logicaldecoding-explanation.html) describe both retention and possible replay after a crash. For a permanently invalid payload, surface the error and quarantine it durably for repair and replay; if later versions require it, stop that order's stream rather than skipping the gap.

## 9. Senior interview questions and exercise

**Why can't my producer simply retry?** Retries help when the worker knows a send is outstanding. They cannot recover intent lost in a crash after the database commit. The outbox gives retries a durable starting point.

**Can you guarantee exactly once?** Not from the outbox alone. You can get one database effect per event per consumer by writing the inbox key and effect in one transaction. A remote payment or email call needs its own guarantees.

**Follow-up: Should I add five pollers to fix lag?** First find the bottleneck. More pollers may help if claiming or sending is under-parallelized, but won't repair a saturated broker or downstream database and can make per-order sequencing harder. Check pending age, claim throughput, broker latency and downstream lag before changing concurrency.

**Exercise:** Write a Spring Boot integration test against PostgreSQL and use a fake broker that records event IDs. Force a rollback after both inserts: assert no committed order and no outbox row. Then commit once, inject a failure after the fake broker records the ID, and make the claimed row eligible with a controlled fixture rather than sleeping. Restart the relay and run the consumer on both records. Assert two deliveries with the same event ID and exactly one committed fulfillment job. Finally, redeliver after the consumer commits but before acknowledgement and assert the job count stays one.

## 10. Key takeaways and revision notes

- Atomically store **state + publish intent** in one database.
- Acknowledgement gaps create duplicates; reuse the event ID and deduplicate at the effect.
- Event ID, order key and order version are for identity, routing and business order, respectively.
- Monitor how long the oldest event has waited, not only how fast the relay usually sends.

**Self-check:** If the relay dies after the broker accepts E1, is it safe to resend? Why doesn't an order partition key solve every ordering problem?

**Answers:** Yes, retain E1 and retry it under an idempotent consumer contract. The partition orders arrivals, not versions that competing publishers may submit in a different order.

**Next:** Lesson 20, Dead letter queues: how to isolate messages that cannot be processed, and how to replay them without repeating completed effects.
