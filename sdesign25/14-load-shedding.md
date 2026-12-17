# 14/25: Load shedding

Module: Failure Handling

**In one minute:** When more work arrives than a service can finish on time, reject or degrade some of it **before** it consumes scarce resources. Protect useful completions, not the number of requests you accept. In a Spring Boot checkout service, keep a small, measured concurrency limit in front of the bottleneck, reserve room for critical writes, and tell callers clearly what was not accepted.

## 1. What it is

**Load shedding** is deliberate refusal or reduction of incoming work during overload. It can mean returning a quick 503, skipping optional enrichment, or deferring work to a durable queue when the contract permits it. The goal is to preserve **goodput**: useful work completed successfully within its deadline.

A **rate limiter** limits arrivals over time, even while the system is healthy. **Backpressure** asks a producer to slow down before or instead of discarding work. **Load shedding** is the decision not to process particular work now. The mechanisms can coexist.

## 2. Why it is needed

Imagine a healthy inventory service finishes 200 reservation attempts per second. A flash sale drives 300 requests per second for five seconds. If capacity stays fixed and nothing is rejected or cancelled, the backlog grows by 500 requests. For a newly arriving request behind those 500 in a FIFO queue, clearing that backlog takes roughly 2.5 seconds at 200 completions/s, even before its own work. A client with a 300 ms deadline won't wait that long.

If those timed-out requests stay queued and callers retry, the service can spend most of its time on requests whose clients no longer care. Shedding early protects work that still has time to complete, prevents runaway queues, and makes recovery possible.

## 3. First principles: Protect the limiting resource

Find what runs out first: CPU, database connections, an internal executor, memory, or a downstream quota. Reject before consuming that resource, not after reading a huge body, opening a transaction, or calling three other services. Use a cheap global guard early and make class-specific decisions once the caller and request class can be trusted.

A useful first bound comes from **Little's Law**, which relates average concurrency to throughput × average time in a stable system. At 200 req/s and 50 ms average service time, the average is 10 active requests. That is a starting measurement, not a prescription to set a limit of 10. Service-time variation, fan-out, bursts and shared resources can change the safe limit. Increase offered load in a controlled test and look for the point where useful throughput flattens and latency starts rising sharply.

## 4. Internal working: Decide what enters

~~~text
request
  -> cheap safety guard (connection/body limit)
  -> authenticate and classify
  -> admission gate for the scarce resource
       | no capacity -> 503, or safe degraded response
       | admitted
       v
     bounded work -> release capacity when work ends
~~~

1. **Observe:** Measure in-flight work, queue wait, CPU or pool saturation, timeouts and useful completions. Fast local rejects are not downstream failures.
2. **Admit:** Start with a hard cap and little or no waiting. If a queue is necessary, cap both its size and wait time, and expire work before it starts if its deadline is gone.
3. **Prioritize:** Protect reservation completion and other critical work, not necessarily every checkout request. Use trusted classes, separate caps or weighted permits if request cost varies. A periodic report should not occupy capacity needed to finish an already started reservation.
4. **Recover:** Ramp admissions back up after pressure falls. If adapting automatically, use separate enter/exit thresholds or sustained windows to avoid oscillation. Maintain a hard safety cap even if telemetry is delayed.

## 5. Real-world examples

- **Verified design guidance: Google SRE.** [Handling Overload](https://sre.google/sre-book/handling-overload/) describes using request criticality and cheaper degraded responses, along with client-side throttling. Helping clients send less matters because even rejecting a request costs resources.
- **Verified HTTP contract.** [RFC 9110 §15.6.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.4) defines 503 for temporary unavailability including overload; a server may supply Retry-After. [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) defines 429 for too many requests, a fit for a caller-specific quota. Document your mapping; neither code makes retrying a write automatically safe.
- **Illustrative: checkout.** Serve a cached product catalog or omit recommendations, but never invent available stock or silently drop an accepted payment. Reject a new reservation before its transaction starts, or durably accept it and give the client a status handle.

## 6. Implementation sketch: Bound active work in Spring Boot

This example shows the boundary around a blocking local reservation operation. Apply a separately configured cap to optional work; don't put critical and optional traffic behind a single first-come first-served pool unless that is the intended policy.

~~~java
final Semaphore checkoutSlots = new Semaphore(24);

ResponseEntity<?> reserve(ReserveCommand command) {
    if (!checkoutSlots.tryAcquire()) {
        return ResponseEntity.status(503)
            .body(Map.of("code", "CHECKOUT_BUSY"));
    }
    try {
        // Separate Spring-managed service; transaction ends before return.
        return orderService.reserveWithIdempotency(command);
    } finally {
        checkoutSlots.release();
    }
}
~~~

The value 24 is illustrative. Acquire before opening the database transaction or borrowing a connection. Bound earlier costs such as HTTP body parsing at ingress if they matter. In an async handler, tie permit release to actual work completion, not future creation or a caller timeout that leaves work running. Reserve capacity for cleanup, status reads and essential background tasks, or assign them separate budgets. Repeated writes must stick to their original idempotency key; use bounded retries and jitter only where safe.

## 7. Trade-offs and alternatives

- **Concurrency cap vs rate cap:** Concurrency grows when a dependency slows even if arrivals stay fixed. A cap automatically admits fewer requests in that case. A rate cap is still useful for limiting individual tenants and controlling arrival bursts.
- **Queue vs reject:** A short queue absorbs brief bursts; a long one stores delay and can hide failure. A durable queue is appropriate for async jobs with realistic backlog limits, not a reason to claim work was accepted if it wasn't persisted.
- **Brownout vs refusal:** Disabling optional features can preserve more requests, but degraded responses must be honest and tested. Do not degrade away authorization, payment correctness or inventory guarantees.
- **Autoscaling vs shedding:** Scaling can supply capacity over time, but instance startup takes time and scaling clients may overload the same database. A 24-per-instance cap on ten instances can admit 240 calls; enforce a safe aggregate strategy if the bottleneck is shared. Circuit breakers help when a dependency is unhealthy; bulkheads isolate competing paths. Shedding combines such signals with a choice of what not to do.

## 8. Failure scenarios and recovery

**Short overload becomes a retry storm.** At t0 capacity is 200/s and arrivals grow to 300/s. At t1 callers see late timeouts and retry, raising offered traffic further. Shed before queueing, cap client retries, and retain one deadline per operation. If sending Retry-After, use a credible delay; clients should respect it and avoid synchronized retry bursts.

**Fast rejections hide slow successes.** At t0 the service starts returning 503 in 2 ms; aggregate p95 may fall even while admitted checkout requests take longer. Separate latency for admitted work from rejection latency, and track offered, admitted, rejected, degraded and on-time completion rates. Include rejected requests in availability reporting under the applicable SLO.

**A priority lane never drains.** Reports are indefinitely starved while critical traffic stays high. If fairness matters, set a small guaranteed quota or pause the job schedule explicitly. If a degraded feature starts leaning on a saturated cache or database, ensure fallback has its own budget and fails safely.

## 9. Senior interview questions and practice

**“Why not just keep a bigger queue?”** A queue buys time only if excess arrivals are brief and clients can still wait. Persistent excess accumulates delay. Poll queue age and expire work whose deadline has passed; use a small buffer or reject promptly.

**“Where would you shed load?”** At the earliest cheap point with enough information to reject safely, and again at a scarce internal boundary if ingress cannot see its health. **Follow-up:** If authorization is expensive, use cheap anonymous limits at ingress and classify verified priority after authentication.

**“How do you choose a limit?”** Run a representative, authorized load test at increasing offered rates. Compare successful on-time throughput, p99 for admitted requests, shed counts, and bottleneck occupancy. Pick a conservative setting near but below the point where latency grows without buying useful throughput; retest with slower dependencies and partial capacity.

**Exercise:** In a local test, hold all checkout permits with a latch. Assert that the next reservation returns promptly without entering a transaction and that status reads can still complete via protected capacity. Release some permits and verify recovery. Then run a ramp above capacity and compare against a bounded-queue baseline, using scheduled arrivals independent of completions so the driver doesn't silently slow itself as latency rises. Track permit leaks on exceptions and cancellations.

## 10. Revision notes

- Shed before spending the resource you need to protect.
- Keep enough room for useful work and recovery; distinguish admitted latency from quick failures.
- A rejected admission is not the same as a failed operation that may already have committed.
- **Self-check:** Arrivals 330/s, service 250/s, and no sheds or cancellations for two seconds: roughly 160 more queued requests. Will adding instances fix a saturated shared database? Not necessarily; it can increase pressure.
- **Next: Fencing tokens.** Learn how a shared resource rejects work from an old owner after a newer owner takes over.

[Course index](./README.md)
