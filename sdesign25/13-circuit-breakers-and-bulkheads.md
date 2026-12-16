# 13/25: Circuit breakers and bulkheads

Module: Failure Handling

**In one minute:** A circuit breaker asks, “Does calling this dependency look useful right now?” A bulkhead asks, “How much of our capacity can this dependency occupy?” Use both around a slow Spring Boot downstream call. A breaker may need many completed calls to detect a problem; a bulkhead limits in-flight work immediately. Neither replaces a timeout.

## 1. What they are

- **Circuit breaker:** A state machine that observes recent failures or slow calls and temporarily refuses new calls when a dependency looks unhealthy.
- **Bulkhead:** A capacity boundary that limits how much work one dependency, tenant, or request class can consume. Examples include a semaphore with 20 permits, a dedicated bounded executor, or a separate connection pool.
- **Timeout:** A limit on how long the caller waits for an individual operation. It is not an assurance that server-side work stopped.

The patterns complement one another. A healthy dependency can still be overwhelmed by a burst, and limiting calls to a broken dependency does not make those calls useful.

## 2. Why they are needed

An order service uses the same worker pool for reads and calls to a shipping quote provider. Shipping slows from 50 ms to 2 seconds. At an illustrative steady arrival rate of 60 requests per second, that shift increases average concurrent shipping calls from about 3 to about 120 if all calls are admitted (rate × average time). Requests unrelated to shipping now wait behind them.

A 20-call bulkhead bounds the shipping calls occupying that boundary; at 2 seconds per call, its illustrative steady completion capacity is around 10 calls per second, ignoring overhead. Excess requests need explicit rejection or degradation, not an invisible unbounded queue. Meanwhile, the breaker can stop sending most calls if evidence of failure persists.

## 3. First principles: Two control loops

The breaker reacts to **outcomes**. A call arriving before timeouts surface may still pass. The bulkhead reacts to **occupancy**, including calls that have not finished. Monitor slow successes as well as exceptions so rising latency is not invisible.

An isolation boundary works only where the scarce resource actually is. Separate executors won't prevent starvation if every executor still holds connections from the same tiny shared pool. Don't hold a database connection or row lock while waiting on a remote quote. For business flows, decide which fallback preserves correctness: “quote unavailable” can be honest; calling a shipment confirmed when it isn't is not.

## 4. Internal working: States and request flow

~~~text
CLOSED: allow calls and record results
   | enough samples + failure/slow threshold reached
   v
OPEN: reject new calls without contacting dependency
   | cooldown elapsed; allow only bounded probes
   v
HALF_OPEN: probe with real, small requests
   | healthy sample -> CLOSED
   | unsuccessful sample -> OPEN
~~~

1. In CLOSED, compare the failure or slow-call rate against configured thresholds after a minimum sample size. Illustrative values: minimum 20 calls; threshold 50%; 10 failures out of 20 can trip it. A count window retains the last N outcomes; a time window retains recent time buckets. Pick for traffic rate and the detection delay you can tolerate.
2. In OPEN, do not spend downstream connection or worker capacity on a rejected call. Return a defined fallback or typed unavailable response.
3. Allow only a small number of HALF_OPEN probes after cooldown. Configure a finite half-open wait where supported, and bound each probe's duration, so stuck probes don't block recovery.
4. For calls that pass admission, acquire a bulkhead permit with no or tightly bounded waiting, run the call with a timeout, then release the permit. Record downstream outcomes separately from local rejections. Parallel calls admitted just before OPEN are not automatically cancelled.

## 5. Real-world examples

- **Verified: Resilience4j.** Its [CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker) supports count- and time-based windows and failure as well as slow-call rates. Its breaker does not limit concurrent executions; it explicitly recommends adding a bulkhead for that purpose. Its [Bulkhead](https://resilience4j.readme.io/docs/bulkhead) offers semaphore and fixed-thread-pool variants; the latter has a bounded queue.
- **Verified design guidance: Azure Architecture Center.** The [Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) describes isolating dependencies with separate connection pools and isolating tenants into groups. These are alternatives at different resource boundaries, not instructions to create a pool per tenant.
- **Illustrative: checkout.** Put live quotes behind their own capacity limit. Show “live quote unavailable” when the provider is slow. Use a cached estimate only where allowed, label its age, and don't silently substitute it for a price the customer has accepted.

## 6. Implementation sketch: A narrow Spring dependency adapter

~~~java
Quote getQuote(Order order) {
    // Circuit breaker is outermost; local rejection is ignored by its stats.
    var boundedCall = Bulkhead.decorateSupplier(
        shippingBulkhead,
        () -> shippingClient.quote(order, transportTimeout)
    );
    var guardedCall = CircuitBreaker.decorateSupplier(
        shippingBreaker, boundedCall
    );
    try {
        return guardedCall.get();
    } catch (BulkheadFullException | CallNotPermittedException e) {
        return Quote.unavailable(); // Explicit domain result
    }
}
~~~

This is a Resilience4j sketch, not a complete adapter. Configure the breaker to ignore local bulkhead-full exceptions and classify business/validation responses separately from dependency failures. Map actual transport failures to the endpoint's documented error contract. Honor the upstream remaining deadline and configure transport phase timeouts; a single read timeout may not cover connection acquisition or the entire request.

With synchronous calls, a permit wraps the transport invocation. With asynchronous calls, acquire before dispatch and release when the underlying work really finishes or is cancelled, not immediately when a future is returned. If a caller timeout only stops waiting, account for orphaned work in the transport or downstream. Bound the dedicated connection pool too. If retries are permitted, they need their own budget and each attempt must respect admission; do not retry OPEN or bulkhead-full responses immediately.

## 7. Trade-offs and alternatives

- **Semaphore or thread pool?** A semaphore caps concurrency with little overhead but does not move blocking calls off the caller's thread. Use a bounded dedicated executor for blocking work that must not occupy shared workers, or use a properly nonblocking client on event-loop threads. Virtual threads reduce the cost of blocked Java threads, not scarce database or provider capacity.
- **Per instance vs fleet-wide:** Ten instances with 20 permits each can send as many as 200 concurrent calls. Budget from downstream capacity and account for scaling, or add a shared admission mechanism where necessary. Per-instance breakers avoid coordination overhead but may disagree and probe simultaneously.
- **Choose the scope:** Split breakers by meaningful failure domain and criticality, not by every individual request key. Too broad punishes healthy paths; too narrow gives low sample counts and high metric cardinality.
- **When not to add a breaker:** If there is no meaningful temporary failure to recover from or no safe fallback, start with a clear deadline, bounded admission, and a truthful error. A rate limiter caps arrivals per interval; a bulkhead caps concurrent occupancy. Either can help without automatically detecting failure.

## 8. Failure scenarios and recovery

**Slow success dominates.** Shipping returns 200 at 1.8 seconds but the order budget is 250 ms. If failures are counted only as HTTP 5xx, the breaker may stay closed. Record transport timeouts and a slow-call threshold aligned with the real budget. Track upstream p95/p99 and fallback outcomes as well as breaker state.

**One failure causes churn on low traffic.** A tiny window triggers on one error, then the breaker flips repeatedly on sparse traffic. Set a meaningful minimum sample and choose a bounded probe policy. On a fleet, stagger recovery by supported jitter or progressively ramp traffic so probes don't hit the same dependency all at once.

**Bulkhead looks healthy while unrelated calls stall.** A separate 20-permit semaphore wraps shipping, but both shipping and order reads share a pool of 10 connections. Verify where threads are waiting; separate or reserve connection capacity if the shared pool is the bottleneck. Distinguish bulkhead rejects from circuit-open rejects, and record queue wait and actual in-flight counts.

## 9. Senior interview questions and practice

**“Why doesn't a breaker protect my threads on the first wave?”** It detects patterns after outcomes. Many calls can already be running before those outcomes arrive. Bound concurrency immediately with a bulkhead and bound each wait with a timeout.

**“Would you count a bulkhead rejection as a breaker failure?”** Usually not: no outbound attempt was observed. Track it separately. **Follow-up:** If local saturation hides downstream behavior completely, inspect occupancy and queue waits rather than tuning the breaker as if the downstream had returned an error.

**“How would you test isolation?”** Use fake shipping and order-read services. Block admitted shipping calls on a latch, then try more shipping calls and independent reads. Verify extra shipping calls reject promptly, reads still complete through independent capacity, and releasing the latch frees every permit. Separately feed a breaker 20 controlled results with 10 failures, verify the next call doesn't hit the provider, advance a fake clock, and confirm only the configured probes are admitted. Script a good and a bad recovery. Verify exception and cancellation paths too.

## 10. Revision notes

- Breaker limits calls when recent results indicate trouble; bulkhead limits how much resource one path occupies.
- A timeout is still needed, and fail-fast decisions must preserve the business contract.
- **Self-check:** Can a bulkhead of 20 calls ensure at most 20 calls across 10 instances? No. Does opening a breaker stop calls already in flight? Not normally.
- **Next: Load shedding.** Decide which incoming work to reject early when the service itself is running out of capacity.

[Course index](./README.md)
