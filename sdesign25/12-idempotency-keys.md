# 12/25: Idempotency keys

Module: Failure Handling

**In one minute:** Generate one key per intended mutation and reuse it when retrying. Scope the key to the authenticated caller and operation; store the request fingerprint and outcome with the business change in one transaction. Two service replicas can then return the same reservation after a lost reply without decrementing stock twice. This protects one effect within a defined scope and retention window, not exactly-once network delivery.

## 1. What it is

An **idempotency key** identifies one logical operation across multiple attempts. A **request fingerprint** represents the effective inputs after normalization, such as SKU and quantity. The key says “this is the same intent”; the fingerprint checks whether the client is actually repeating that intent. Identical payloads can represent two legitimate purchases, so a payload hash is not a substitute for an operation key.

An operation can be idempotent without returning an identical response. For example, a repeated deletion may return a different status while leaving the resource deleted. A write endpoint with keys should explicitly document whether it replays the original response, returns the original resource identifier, or returns a current operation status.

## 2. Why it is needed

Consider a Spring Boot inventory endpoint with two stateless instances. Start with two of SKU-A. Instance A reserves one unit and commits, but its response is lost. The client retries through a load balancer and reaches B. If B cannot recognize the first operation, it may reserve the second unit. Starting with stock of two is important: if stock were one, the inventory check alone would hide this particular duplicate effect.

An in-memory map or Java lock on A cannot protect B or survive a restart. Both instances need a shared authority for the operation's identity.

## 3. First principles: Name the intent and protect the effect

Define the uniqueness scope, e.g. authenticated account + operation name + client key. For this endpoint the invariant is: while an operation identity is retained, it maps to one fingerprint and one durable business outcome. Validate authorization on each call, including replay. Generate a random key before the first call and persist it on the client or job if it must survive a restart. A new intended reservation gets a different key.

The database must arbitrate who can apply the effect. A separate “look up key, do work, then save key” sequence lets two workers both see absence. A unique constraint is the guard; a transaction joining the key, reservation and stock mutation gives them one atomic outcome. Idempotency does not enforce stock limits across **different** keys: that needs a separate atomic inventory rule.

## 4. Internal working: Follow the lost response

~~~text
Client -> replica A: reserve SKU-A, qty=1, key=K
A -> PostgreSQL: claim K; stock 2 -> 1; create R42
A -> PostgreSQL: save result R42 and commit
A -X-> Client: reply lost

Client -> replica B: same key K, same input
B -> PostgreSQL: claim lost; read stored outcome
B -> Client: reservation R42, no further decrement
~~~

1. Validate key format, identity and request shape before claiming. Normalize inputs consistently; check key reuse with materially different inputs and reject it, for example with 409 under your API contract.
2. Insert the operation identity under a unique constraint. One transaction wins; a competing insert on that key may wait for the winner. If the first transaction rolls back, a waiting attempt can become the winner.
3. The winner applies the stock condition and records either the reservation or a terminal business rejection, then commits before sending a response.
4. The loser uses a **new SQL statement** to read the winning row in PostgreSQL Read Committed. Do not assume a SELECT in the same statement or CTE can see it: the unique conflict can be decided against a row invisible to that statement's snapshot. Use the primary or a system that guarantees visibility, not a lagging read replica. [PostgreSQL Read Committed](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED)

## 5. Real-world examples

- **Verified: Stripe API v1.** After endpoint execution begins, Stripe stores the status and body for a key and can replay even a saved 500. Its docs distinguish validation and certain concurrent conflicts that occur before execution begins, and document when keys may be pruned. Don't assume those rules apply to another provider, or even to Stripe API v2. [Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- **Illustrative: inventory service.** Replaying a successful reservation returns its original identifier, not a new hold or a longer expiry. If a caller needs the hold's current state, expose a separate read endpoint.

## 6. Implementation sketch: Java and PostgreSQL

Use a table with a composite primary key on `(caller_id, operation, request_key)` plus fingerprint, stored result and retention metadata. Bind parameters, cap key size, and avoid storing sensitive payloads unnecessarily. Choose a deterministic canonical representation (include defaults and contract version where relevant).

~~~sql
INSERT INTO request_ops
    (caller_id, operation, request_key, fingerprint)
VALUES (:caller, 'reserve', :key, :fingerprint)
ON CONFLICT (caller_id, operation, request_key)
DO NOTHING
RETURNING request_key;
~~~

~~~java
@Transactional(isolation = Isolation.READ_COMMITTED)
Outcome reserve(Caller caller, String key, Reserve request) {
    // Input validation includes quantity > 0.
    var fp = fingerprint(request);
    if (!ops.claim(caller.id(), "reserve", key, fp)) {
        // Separate SQL statement, on the same primary.
        return ops.read(caller.id(), "reserve", key)
                  .replayIfMatching(fp);
    }

    var outcome = stock.tryDecrement(request.sku(), request.quantity())
        ? Outcome.created(reservations.insert(request))
        : Outcome.soldOut();

    ops.saveOutcome(caller.id(), "reserve", key, outcome);
    return outcome;
}
~~~

This is pseudocode for a Spring-managed transaction entered through the transactional boundary, not a self-invoked method. Use one database and transaction manager for all three changes; send the HTTP result only after commit. Make the stock update conditional on available >= quantity as part of the **same** SQL UPDATE, and use the affected row count. Unexpected failures roll back the entire transaction. Bound how long duplicate calls can wait; on a timeout give the caller documented retry or status guidance, not a new identity. Pruning must not race with a retry inside the supported window; handle a missing row defensively rather than assuming this attempt owns the key.

## 7. Trade-offs and alternatives

- **Local transaction vs workflow:** The one-transaction design suits short local writes, not work involving remote payment or a long job. For long work, durably create one job and return its operation ID, then use explicit execution and recovery states. Persist an outbox record with the local change if an event must follow; consumers still need deduplication.
- **Natural identifiers:** If an immutable client-generated reservation ID already identifies the intended operation, an appropriately scoped unique constraint can do much of the same work. It does not replace a policy for different payloads or response behavior.
- **Retention and storage:** One million unique operations/day × seven days = seven million records before overhead, indexes and replicas. Keep entries at least as long as the supported retry window, and distinguish replay expiry from business resource expiry. If an old key is reused after pruning, it may execute again; where that is unacceptable, use longer-lived domain-level identity or reconciliation.
- **Hashing and authorization:** Different callers must not replay each other's results. Use the fingerprint to compare inputs, not as proof of identity. Avoid indiscriminate logging of raw keys or stored response bodies.

## 8. Failure scenarios and recovery

**Crash before local commit.** A claims K and updates stock, then dies before commit. The transaction rolls back; B can claim K and apply the change once. A crash after commit instead produces a replay. An ambiguous database commit reply is handled by trying the same operation identity again, not by inventing a new one.

**Concurrent duplicate and a conflicting payload.** B submits K while A is open. B may wait; when A commits, B sees a conflicting key and reads its result in a new statement. If B used a different quantity, return a key conflict without touching stock. Monitor conflict rates and unique-index wait times as well as replays.

**Remote provider succeeds, then worker crashes.** A local transaction cannot undo the remote effect. Use a durable workflow, a stable provider operation identity, and reconciliation across timeouts. Verify the provider's retention and query behavior. A permanent UNKNOWN can require operator review; do not roll forward with a different key just to get an answer.

## 9. Senior interview questions and practice

**“Why not keep keys in Redis?”** A separate key cache can help serve replays, but independently updating it and PostgreSQL creates a crash window. Use PostgreSQL as authority for an atomic local effect, or explain the protocol that closes the gap. Eviction is not evidence an operation did not happen.

**“Is it exactly once?”** Requests can arrive many times, and the caller can see no success reply. The design permits one durable local effect for the retained identity, under the stated transaction and ownership assumptions. It says nothing by itself about an email, downstream API or message consumer.

**“How do I test the race?”** Use two independent DB transactions standing in for two replicas. Control the interleaving with a barrier or two sessions, not sleeps. Reset stock to two for each case:
1. A commits; drop its reply. B gets A's reservation ID. Assert one reservation and stock of one.
2. B attempts before A commits. After A commits, B's fresh statement reads the saved result.
3. A rolls back while B competes. B wins and commits the single reservation.
4. Reuse the key with a different quantity. Assert conflict and no additional stock change.

**Follow-up:** Start with stock of one and two different keys. Exactly one can reserve; this tests the inventory invariant, not deduplication.

## 10. Revision notes

- One intent, one key; always reuse it on retry. Scope it and bind it to the effective request.
- A unique constraint decides the winner; store the effect and outcome in one transaction where possible.
- After an invisible conflict in PostgreSQL Read Committed, read with a fresh statement. Delivery can repeat even when the effect does not.
- **Self-check:** Should two intentional purchases of the same SKU share a key? No. If a network timeout occurs after commit, should you switch keys? No; replay or reconcile the original.
- **Next: Circuit breakers and bulkheads.** Limit damage from unhealthy dependencies and keep their queues from consuming unrelated capacity.

[Course index](./README.md)
