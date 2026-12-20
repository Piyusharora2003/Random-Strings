# 23/25: Tail latency

Module: Scale

## In one minute

The mean tells you what a request costs on average. **The tail tells you how bad a slow request gets.** A p99 of 250 ms means about 99% of observations completed within 250 ms, for the population and window being measured. Measure caller-visible time, count failures separately, and test at realistic arrivals. A service can look fast if your benchmark stops sending traffic whenever the service slows down.

## 1. What it is

**Tail latency** is the slow end of a latency distribution, commonly described by p95, p99, or p99.9. One precise sample convention is **nearest rank**: sort the observations and pick index `ceil(p * n) - 1` in a zero-based array. Monitoring tools may estimate quantiles from buckets instead.

Always say what was measured: endpoint, time window, start and end boundaries, and whether errors and timeouts were included. A p99 is not the maximum, and a p99.9 estimated from a handful of calls is weak evidence.

## 2. Why it is needed

If 9,900 requests take 10 ms and 100 take 1,000 ms, the mean is 19.9 ms. Under nearest rank, p99 is still 10 ms; p99.9 is 1,000 ms. The slowest 1% are real even though the mean and this particular p99 conceal their severity. Use a threshold count and more than one percentile where the distinction matters.

For a Spring Boot order-details endpoint, a few requests may wait on a database connection, a cold cache, or one inventory shard. Customers experience that whole wait, not just the time a Java handler spent executing.

## 3. First principles: latency includes waiting

For a simple single-worker path, end-to-end time includes queue wait plus service time. In a real system it may also include connection acquisition, network time, retries and response transfer. Do not add durations that overlap, such as two parallel downstream calls.

Parallel fan-out creates a different problem: if a request waits for **all** 20 leaves, it finishes no earlier than the slowest. If each leaf independently has a 1% chance to exceed 100 ms, the probability at least one exceeds it is `1 - 0.99^20`, about **18.2%**. This is a toy model, not a forecast: shared dependencies make timings correlated, and the caller adds overhead. Measure fan-out and correlation rather than treating independence as a guarantee.

## 4. Internal working: where the time goes

```text
arrival -> admission/queue -> handler -> response -> caller
                                |
                                +--> DB pool wait -> SQL
                                |
                                +--> parallel inventory RPCs
```

1. Record latency at the relevant boundary, ideally from the caller or edge, and separately record outcome counts.
2. Split server timing into phases, for example executor queue, connection wait, query time and response write. Use monotonic durations within a process, not wall-clock differences between hosts.
3. Inspect slow traces for the **critical path**, the chain of work determining completion. Compare them against ordinary traces and look at saturation, retries, GC pauses, hot keys and pool waits.
4. Use a histogram per meaningful low-cardinality dimension. Combine compatible bucket counts over replicas before estimating a fleet quantile; don't average p99 values.

## 5. Real-world examples

- Dean and Barroso's [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) discusses why unpredictable component delays matter for interactive fan-out and describes ways to reduce their effect, including hedged requests.
- [Prometheus histogram guidance](https://prometheus.io/docs/practices/histograms/) distinguishes aggregatable histogram distributions from precomputed summary quantiles. Bucket placement affects numerical accuracy; include a boundary at important thresholds if using classic buckets.
- **Illustrative example:** On an order service, p99 rises from 80 ms to 400 ms while SQL execution stays stable. Slow traces show connection-pool wait growing. Start by measuring pool occupancy and arrival rate rather than rewriting the repository method.

## 6. Implementation: instrument and test the caller path

Record one observation per finished request at a known boundary. In a Spring Boot request filter or framework instrumentation, time completion, not merely return of a future. Include deadline and rejection outcomes in the overall ledger; use separate distributions if success-only latency is useful.

```java
// Pseudocode: wrap both normal and exceptional completion.
long start = System.nanoTime();
return invokeAsync(request).whenComplete((reply, error) -> {
    long elapsedNanos = System.nanoTime() - start;
    var result = classify(reply, error);
    record(routeTemplate, result, elapsedNanos);
});
```

The wrapper must handle a synchronous throw too, if the invocation API permits it. Keep labels bounded (route template, not order ID). Record elapsed time at actual caller timeout for timed-out attempts, not an invented successful completion time. Bound histogram storage and attach trace context to selected slow observations. A Java microbenchmark can explain isolated compute cost; it won't measure real queuing or network tail.

### A deterministic workload test

Simulate one FIFO worker and 100 requests. Each request needs 1 ms of service, except request 10, which takes 11 ms. Start at virtual time zero.

```text
finish = max(arrival, previousFinish) + serviceTime
latency = finish - arrival

open loop:   arrival[i] = i milliseconds (zero-based)
closed loop: nextArrival = max(arrival + 1, finish)
```

| Driver | Completed | End of drain | p99 end-to-end | Above 5 ms |
| --- | ---: | ---: | ---: | ---: |
| Wait for reply before next arrival | 100 | 110 ms | 1 ms | 1 |
| Keep arrivals fixed | 100 | 110 ms | 11 ms | 91 |

These are simulated values, not production or JVM results. Both runs execute the same service work; the second continues to send requests during the stall and exposes the backlog. If real arrivals are independent, a waiting client can omit the slow observations that would have occurred during the stall, a form of **coordinated omission**. If the real workload is a fixed number of users who wait for responses, the closed model can be appropriate. See [Gatling's workload models](https://docs.gatling.io/testing-concepts/workload-models/).

## 7. Trade-offs and alternatives

- **Bound the queue and shed load** (Lessons 13–14). Lower tail for admitted requests is not a win if you hide a surge in rejections. Report goodput and deadline success beside p99.
- **Reduce fan-out or use a partial response** where the contract permits. This can remove slow dependencies from the critical path, but changes what the response promises.
- **Cache expensive reads** when freshness allows (Lesson 21). Look at hit and miss distributions separately; cache expiry can create a new tail.
- **Hedge a slow read:** send a second attempt after a delay to a suitable replica, use the first valid response, and cancel the loser when possible. Use only with spare capacity, bounded extra work, and a safe operation; cancellation may not stop work already in flight. During saturation a hedge can worsen the tail. Don't blindly duplicate writes.
- **Prefer threshold counts** when the question is an SLO, such as “what fraction finished within 200 ms?” Percentiles are useful for diagnosis; a threshold histogram count directly supports that objective.

## 8. Edge cases, recovery, and scale

**Retry masks the first failure:** At T0 the caller sends; it waits 180 ms before timing out; a second attempt takes 30 ms. The dependency sees a 30 ms successful attempt, but the caller waited at least 210 ms. Time logical operations and individual attempts separately, and share an overall deadline (Lesson 11).

**A healthy p99 with worse outcomes:** At T0 an executor saturates; at T1 admission starts rejecting slow-path work. At T2 success-only p99 improves, but timeouts and rejections rise. Track admitted, completed, timely successful, rejected and timed-out counts, then investigate in-flight work and queue age. Never compare windows with different outcome definitions without saying so.

**The load generator falls behind:** An open-loop driver can accidentally throttle itself if its send threads are saturated. Track intended arrival vs actual dispatch and count missed arrivals and deadline outcomes separately. Ramp and hold traffic long enough for steady-state comparisons; inspect burst periods and resharding separately.

**Sparse or mixed samples:** A large route can hide a small customer's slow path; a short window can make high quantiles unstable. Report sample counts and meaningful traffic classes without unbounded dimensions. Plot histogram deltas over comparable windows and verify bucket units before acting.

## 9. Senior interview questions and exercise

**Can I average each pod's p99?** No. Request counts and distribution shapes differ. Sum compatible histogram buckets (or aggregate observations), then estimate the percentile for the pooled population.

**How do you diagnose a p99 regression with flat p50?** Compare slow vs normal traces for a representative route, then inspect queue time, database pool wait, fan-out, cache misses and GC. Check load mix and errors before attributing it to CPU. Change one likely cause and repeat at the same offered load.

**Follow-up: When would you hedge?** On a safe operation with independent alternatives and demonstrated headroom. Use a delay and hedge budget, measure added work as well as deadline success, and disable or reduce hedging when the backend is overloaded.

**Exercise:** Implement the virtual FIFO test in Java without threads or sleeps. Assert 100 completions and a 110 ms drain in both runs, then assert each p99 and count above 5 ms. Add a separate run with a bounded queue. Record rejected counts next to the percentile of completed requests, and explain why the completed-only result is not comparable by itself.

## 10. Key takeaways and revision notes

- State the measurement boundary, window, outcomes and sample count.
- Waiting and fan-out amplify rare pauses; find the critical path before tuning.
- Keep workload arrival assumptions explicit and report overload as an outcome.
- Pool distributions, not percentiles. Validate improvements with the same offered load and goodput.

**Self-check:** Two out of 100 requests take 50 ms; the rest take 2 ms. What's nearest-rank p99? Would a replica-level p99 average answer the same question?

**Answers:** 50 ms, because the 99th value lies among the two slow requests. No; replica-level percentiles do not give the pooled distribution.

**Next:** Lesson 24, Back-of-the-envelope math: turn request rates, latency, fan-out and data sizes into a defensible capacity estimate.
