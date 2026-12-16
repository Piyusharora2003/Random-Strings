# 11/25: Retries

Module: Failure Handling

**In one minute:** Retry only when the failure might clear, repeating the operation is safe, and enough time and capacity remain. A timeout says you stopped waiting, not that the server stopped working. Pick one retry owner per call path, use a bounded deadline and jitter, and measure the work your retries add.

## 1. What a retry is

A retry is another attempt at the **same logical operation**. An attempt is a single execution or network call. Three total attempts means the original plus at most two retries. A per-attempt timeout limits an individual wait, while the operation deadline limits the combined time spent on attempts, backoffs and overhead. **Idempotency** means that repeating the same logical operation does not repeat its intended effect; the response itself need not be identical.

## 2. Why it is needed

A Spring Boot order service calls Inventory to look up a SKU. One transient connection error should not necessarily fail checkout if a second attempt can complete quickly. But if Inventory is saturated and every order call immediately tries again, retries consume the capacity Inventory needs to recover. Retries improve availability mainly when failures clear quickly or a different healthy destination can serve the request. They are not a remedy for persistent overload.

## 3. First principles: Safety, usefulness, cost

Separate three decisions:

1. **Can it be repeated safely?** A read generally has no business mutation. A reservation call requires a stable operation key supported by the receiving service, or proof that the first execution never took effect.
2. **Might the next attempt succeed?** A reset or short-lived unavailable response can be transient. A validation failure will not be fixed by sending the same input. Treat response classes as signals; consult the operation's documented semantics rather than retrying all 5xx or all exceptions.
3. **Can you afford it?** Check the remaining deadline, caller cancellation, retry allowance and downstream capacity. A new attempt may add work even while the previous attempt is still executing.

For intuition, if each attempt independently fails 10% of the time, two attempts reduce the chance of both failing to 1%. A real outage correlates failures, so that arithmetic is not a production forecast.

## 4. How it works: One deadline, one retry owner

~~~text
Order endpoint: deadline 250 ms
  Attempt 1: timeout after 80 ms
  Backoff:    random delay, e.g. 25 ms
  Attempt 2: succeeds in 45 ms
Total:       150 ms, plus overhead
~~~

- Start a monotonic timer before starting the first call. Clamp each transport timeout to the remaining operation budget. The timeout configuration must cover the relevant phases, including connection and response reading, or a caller may wait longer than expected.
- After a retryable failure, calculate a capped exponential delay window: with base 40 ms and cap 160 ms, the first three retry windows are 0–40, 0–80, and 0–160 ms. **Full jitter** picks a random delay within the window, spreading clients out instead of waking them at the same moment.
- Treat a valid server `Retry-After` as a lower bound where the contract calls for it. Convert HTTP dates to a delay defensively, and do not retry sooner if the hint exceeds the caller's remaining budget. Delay only if there is also time left for useful execution.
- Enforce a shared retry budget or token bucket per dependency and consume it only for extra attempts. A cap per request does not cap aggregate retry traffic.

## 5. Real-world examples

- **Verified: HTTP.** [RFC 9110 §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) distinguishes idempotent methods and cautions against automatic retries of non-idempotent requests without additional guarantees. An application can make a POST repeatable through an explicit deduplication contract; the verb alone does not establish that contract. [Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3) can represent either an HTTP date or seconds.
- **Verified: Amazon's engineering guidance.** Its [write-up on timeouts, retries and jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) illustrates that five layers making up to three attempts each can turn one call into 243 bottom-layer attempts. This is the worst case for that nested call chain, not a steady-state prediction.
- **Illustrative: checkout.** Retry a read-only stock lookup on a transient connection failure. For payment after a timeout, reuse the original provider-supported operation key or reconcile the result; do not create a fresh charge.

## 6. Java/Spring implementation sketch

The following synchronous pseudocode illustrates a read-only Inventory call. In a reactive client, use scheduled, cancellable delays rather than sleeping on an event-loop thread.

~~~java
long start = monotonicNanos();
for (int attempt = 1; ; attempt++) {
    long left = remainingNanos(start, operationBudget);
    if (cancelled() || left < minimumUsefulAttempt) {
        throw deadlineOrCancellation();
    }
    try {
        return inventory.lookup(sku, min(perAttemptLimit, left));
    } catch (TransientInventoryFailure e) {
        if (attempt == maxAttempts) throw e;

        long delay = max(fullJitter(attempt), serverDelayOrZero(e));
        left = remainingNanos(start, operationBudget);
        if (cancelled() || left < minimumUsefulAttempt
                || delay > left - minimumUsefulAttempt
                || !inventoryRetryBudget.tryAcquire()) {
            throw e;
        }
        waitCancellably(delay);
    }
}
~~~

Use the same unit for all durations and compute remaining time from elapsed monotonic time rather than the wall clock. Keep interruption/cancellation out of the transient category; transport cancellation is best effort, not a rollback guarantee. Limit in-flight calls with a dependency-specific bulkhead, and release an attempt's permit before sleeping. Inspect SDK, gateway and service-mesh defaults before adding an application retry: only one layer should normally own retries for the same failed call.

For database serialization failures under PostgreSQL, retry the **whole transaction** in a fresh transaction, including decisions based on earlier reads, not a statement in the already failed transaction. In Spring, put the retry loop outside the transaction boundary; keep external side effects out of the retried body unless their own semantics make repeats safe. [PostgreSQL serialization failure handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html)

## 7. Trade-offs and alternatives

- **Immediate retry** is cheap for a rare isolated connection error if the operation is safe. Under a widespread failure it gives the dependency no breathing room.
- **Backoff and jitter** reduce bursts at the cost of waiting. It is often better to fail fast, serve a suitable cached response, or queue durable work than to use all of a short interactive deadline retrying.
- **Circuit breakers and load shedding** reduce calls when the dependency is persistently unhealthy or the service has no capacity. A retry budget limits extra attempts; it does not limit incoming first attempts.
- **Avoid hedging by default.** Hedging launches a duplicate before the first attempt finishes. It can improve tail latency for safe reads, but it immediately increases concurrency and requires cancellation or a cheap loser path.

## 8. Failure scenarios and recovery

**The server committed, but the client timed out.** At t0 the order service sends reservation key K. At t1 Inventory commits and the response is lost. At t2 the order service retries. Inventory must look up K and return the stored result without reserving again. If no such guarantee exists, treat the outcome as unknown and reconcile rather than issuing a second mutation.

**All callers retry together.** At t0 a rate limiter or overload causes widespread errors. At t0 + 100 ms every client wakes from fixed backoff. Randomize delays, enforce a per-dependency retry budget, and open a circuit or shed load if the dependency keeps failing. Observe attempts per logical operation, fraction of requests recovered by retry, downstream saturation, and p95/p99 of the whole operation. Do not count raw successful attempts as successful customer operations.

**The deadline is gone or the client left.** With 30 ms left, an 80 ms server delay cannot fit. Return or hand off to a durable workflow if the API contract permits it. Propagate cancellation to avoid needless queueing and work; late responses must not initiate new retries.

## 9. Senior interview questions and practice

**“A POST timed out. What do you do?”** First ask whether the side effect may already have happened. Retry with the same supported key or query by operation identity; absent those guarantees, reconcile rather than blindly repeat. **Follow-up:** Check the deduplication retention window and reject a reused key with a different payload.

**“Why did adding retries make p99 worse?”** Repeated calls and delays consume the deadline and increase queueing, especially across stacked retry policies. Compare operation latency and total downstream attempts before and after, at the same incoming workload. Give retry ownership to one layer and enforce a retry budget.

**“Should every 429 be retried?”** No. Respect the documented throttling response and any valid hint; retry only if it is safe and can fit in budget. Locally throttling repeated attempts is often better than immediately rejoining the same queue.

**Exercise:** With a fake clock and scripted Inventory client, set a 250 ms budget, 80 ms per-attempt cap, and at most three attempts. Script an 80 ms timeout, a 25 ms delay and a 45 ms success; assert two calls and 150 ms elapsed. Then return a 300 ms retry hint and assert no second call. Add two tests: validation failure gets one call, and cancellation during backoff gets no further call. For a write-path exercise, simulate success followed by a lost response and assert one durable effect across duplicate calls with the same key.

## 10. Revision notes

- Retrying is conditional on safety, likelihood of recovery, time, and capacity.
- Count attempts, not just retries; use a shared deadline, bounded backoff and jitter.
- Treat timed-out writes as potentially successful. One operation ID ties attempts together.
- **Self-check:** Five layers, two attempts each: worst case 32 downstream attempts. Can you reset a deadline after each failure? No, not if it is the deadline of the original operation.
- **Next: Idempotency keys.** Design the server-side record and concurrent-duplicate behavior that make repeating a mutation safe.

[Course index](./README.md)
