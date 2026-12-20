# 25/25: Service level objectives (SLOs)

**Module: Scale**

## In one minute

An SLO is a target for what users experience, measured over a stated window. For checkout, “99.9% of eligible attempts return a successful result within 300 ms over 30 days” tells you what to count, where to measure, and how much failure you can tolerate. Use the resulting error budget to choose between shipping and fixing reliability. A green dashboard is not useful if the measurement excludes the requests that hurt.

## 1. What it is

| Term | Meaning | Checkout example |
| --- | --- | --- |
| **SLI** | Service level indicator: what you actually measure | Good eligible attempts divided by all eligible attempts |
| **SLO** | Service level objective: the target and window for that indicator | At least 99.9% good over a rolling 30 days |
| **SLA** | Service level agreement: an external commitment, sometimes with remedies | A customer contract that defines covered failures and credits |
| **Error budget** | How much bad experience is compatible with the SLO | At most 0.1% bad eligible attempts over the window |

An SLO is not necessarily stricter than an SLA, though a team may set a stricter internal target to leave room for recovery. The two may also count different events, so compare definitions before comparing percentages. The [Google SRE Workbook chapter on implementing SLOs](https://sre.google/workbook/implementing-slos/) explains how to choose indicators and evolve the policy around them.

## 2. Why it is needed

The database can report healthy and Spring Boot can return HTTP 200 while the caller waits too long or receives a response that cannot be used. Conversely, a CPU spike that nobody notices need not wake somebody up. Start with the product promise, then use internal signals to diagnose why it is or is not being kept.

An explicit budget also settles a recurring argument. If a deploy burns most of the monthly allowance, the team has a concrete reason to roll it back and prioritize reliability. If consumption stays low, that can support ordinary release risk, subject to safety and other policy constraints.

## 3. First principles: define good and eligible

For this **illustrative** checkout SLO, the event is an eligible external checkout attempt, observed at the public gateway. Include valid attempts that time out, fail server-side, or are rejected due to capacity. Exclude known malformed requests and requests over a documented customer quota, but not blanket HTTP 4xx: a 429 due to system overload counts as bad here. Define expected business declines as valid responses if the product contract says so. Do not exclude events solely because the service failed before identifying them; document how the gateway classifies them and track ambiguous cases separately.

A good attempt returns a valid contract-defined response within 300 ms inclusive, including time in queues and any retries performed *inside* that attempt. A later separate client attempt with the same idempotency key is another attempt at this boundary; if the product instead wants a checkout-journey SLI, define that population separately. Track confirmed missing or duplicate orders with a separate correctness indicator; response status and time alone do not prove side effects are correct.

```text
good fraction = good eligible / all eligible
allowed bad fraction = 1 - target
observed bad fraction = (eligible - good) / eligible
burn rate = observed bad fraction / allowed bad fraction
```

For 100,000 eligible events at 99.9%, the window allows 100 bad events. If 130 were bad, the result is 99.87% good; the snapshot has used 130% of its budget. In a rolling window the counts and the allowance both change as traffic enters and leaves. A request-based budget is not downtime in minutes.

## 4. How measurement and alerting work

```text
caller -> gateway starts timer -> Spring Boot -> DB
               |
               +-- first terminal result: response / timeout / failure
                            |
                         counters
                            |
          rolling report + fast and slow burn-rate rules
                            |
                    page or reliability ticket
```

1. Instrument the boundary that can observe what callers receive. Measure elapsed time with a monotonic timer. If the gateway cannot see a client-side deadline or some network failures, document that blind spot and add synthetic or client-side measurements as appropriate.
2. Assign one outcome per eligible attempt, even if a timeout and a late successful completion race. A later success cannot undo the caller's failed attempt.
3. Sum good and eligible counts over compatible replicas, then divide. If replica A gets 990/1,000 good and B gets 10/10, the pooled result is 1,000/1,010 ≈ 99.01%, not the equal-weight average of 99% and 100%.
4. Compute burn for multiple windows. Example policy: page if both 1 hour and 5 minutes exceed 14.4× burn; add a slower tier for sustained issues (for example, both 6 hours and 30 minutes above 6×). Tune windows and actions to traffic, response times and budget policy. See [Google SRE's alerting on SLOs](https://sre.google/workbook/alerting-on-slos/).
5. Inspect the long-window budget and label the cause separately. Do not automatically retry everything because a user-facing SLI is deteriorating.

At a 99.9% target, 14.4× is a 1.44% bad-event rate. At uniform traffic, one hour at that rate consumes roughly 2% of a 30-day event budget: 14.4 × 1/720. This time conversion assumes a uniform traffic mix and rate; for a flash sale use actual event volume.

## 5. Real-world application

The Google SRE Workbook describes multiwindow, multi-burn-rate alerts as a way to catch both fast incidents and slower issues without keeping alerts firing after recovery. The checkout numbers above are examples, not Google production thresholds for a checkout service.

Different products need different indicators. A GET order-status endpoint can measure correct, timely status; its freshness promise might also constrain replica lag. An asynchronous order-event pipeline can measure the share of eligible events whose downstream state becomes visible within 60 seconds. For that pipeline, evaluate each source cohort after its deadline and count missing completions as bad; measuring latency only among completed events hides dropped work.

## 6. Java/Spring instrumentation sketch

Place this logic at the ingress or in the layer that actually observes the caller-facing outcome. For a write, do not mistake the handler's return for publication to the caller, or publication for a durable business result.

```java
enum Outcome { VALID_RESPONSE, SERVER_ERROR, TIMEOUT, OVERLOADED }

final class CheckoutAttempt {
    private final long started = System.nanoTime();
    private final AtomicBoolean finished = new AtomicBoolean();
    private final Counter eligible;
    private final Counter bad;

    CheckoutAttempt(Counter eligible, Counter bad) {
        this.eligible = eligible;
        this.bad = bad;
    }

    void finish(Outcome outcome) {
        if (!finished.compareAndSet(false, true)) return;
        long elapsed = System.nanoTime() - started;
        eligible.increment();
        if (outcome != Outcome.VALID_RESPONSE ||
            elapsed > TimeUnit.MILLISECONDS.toNanos(300)) {
            bad.increment();
        }
    }
}
```

The sketch assumes the caller has already classified eligibility and that the callback observes the terminal event promptly. In production, serialize the same terminal outcome the gateway commits, or pass its monotonic elapsed time into the recorder. A CAS deduplicates callbacks but cannot reconstruct which result actually reached the caller when notifications arrive out of order. Prefer one event classified as good or bad (for example a counter partitioned by outcome), then derive total from its partitions to avoid a scrape seeing half of a two-counter update. Where scrapes can miss short-lived replicas, choose a more durable observation path and monitor coverage.

For cumulative metrics, calculate reset-aware increases/rates per series before aggregating; evaluate bad ÷ total with explicit treatment for missing metrics and zero events. Use bounded labels such as operation and region, not order ID. Test 299/300/301 ms, timeout followed by late completion, overload, quota exclusion, and two concurrent callbacks; use a fake clock or preset elapsed time, not thread sleeps. Verify scrape gaps and resets as separate integration cases.

## 7. Trade-offs and alternatives

- **Event-based vs time-based:** one bad attempt affects an event SLO once. A time-window SLO can capture downtime when no users are active, but a quiet minute then matters as much as a busy one under equal-window weighting. Add a synthetic probe if silent availability matters.
- **Latency target vs percentile:** p99 is useful for investigation, but can't replace a success-and-latency indicator if failed requests disappear from the latency histogram. Keep separate diagnostic latency/availability metrics; do not treat separate 99.9% targets as a guaranteed 99.9% joint target.
- **Aggregate vs segmented:** fleet-level counts support a single budget. Add critical region or journey views when aggregate traffic could hide meaningful harm, but avoid thousands of low-volume alerts. A low-traffic route may need synthetic checks and an absolute count threshold alongside burn alerts.
- **100% vs finite target:** zero failures can be the right invariant for certain data correctness hazards, but it leaves no ordinary request error budget. Use hard safety/correctness constraints where required and choose operational reliability targets deliberately. Never use spare budget as permission to violate those constraints.

## 8. Failure scenarios and recovery

**Bad deploy at 12:00.** Errors rise to 4% and stay there for 15 minutes. That's 40× burn at a 99.9% target. At uniform traffic and a previously clean hour, the one-hour burn at 12:15 is 10×; the five-minute burn is 40×. The example 14.4× rule does not page yet. After 22 minutes at 4% with the earlier part of the hour clean, the hour is about 14.7× and both thresholds pass. Shorten detection for especially severe incidents with a separate rule; don't assume one rule catches every failure. Roll back, confirm user-facing recovery, and keep tracking the budget already consumed.

**Gateway goes silent.** A scrape outage or DNS failure may produce zero visible attempts and superficially green charts. Show no data as unknown, not 100%; alert separately on telemetry loss, and use external probes. A ratio with a zero denominator is undefined. Do not zero-fill missing telemetry into success.

**Recovered system, exhausted budget.** After rollback, the short windows improve. The 30-day budget may still be exhausted. The agreed policy might restrict nonessential rollout risk until the budget recovers, while permitting reviewed security or reliability fixes. Revisit the root cause and verify a mitigation with a canary before restoring normal pace.

## 9. Senior interview questions and exercise

**The app has a 99.99% success rate but customers report checkout outages. Why?** The metric might omit gateway errors, timeouts, particular regions or invalid 200 responses. Start with the public acceptance boundary and compare caller results with app metrics. **Follow-up:** For requests that never reach the gateway, use an independent probe or client-side telemetry, and document what still cannot be observed.

**Should one 500 at night page the on-call?** Not automatically. If the volume is one request, burn is huge but evidence about a widespread incident is weak. A critical journey still deserves coverage: use probes, larger windows or minimum-event thresholds as appropriate. **Follow-up:** A hard correctness violation may deserve an immediate page even with one event.

**Exercise.** The SLO is 99.9% good over 30 days. In the latest full window, 200,000 attempts were eligible and 160 were bad. In the last five minutes, 2,000 were eligible and 30 were bad. In the last hour, 20,000 were eligible and 200 were bad. Treat the five-minute and one-hour figures as separate alert inputs; compute each burn rate, whether the 14.4× both-window rule pages, and the full-window budget remaining. Then spot the inconsistency if these are supposed to be nested counts from the same data.

<details>
<summary>Answer key</summary>

- Full snapshot: 200 allowed, 160 used, 40 remaining (99.92% good). Short windows: 30/2,000 = 1.5% bad or 15×; 200/20,000 = 1% or 10×. The stated rule would not page on those two ratios because the hour is below threshold.
- Nested windows covering the same population cannot contain 200 bad events in an hour but only 160 in the encompassing 30 days. Check timestamps, filtering, retention and counter resets; don't trust the full-window budget until reconciled.

</details>

## 10. Revision and course synthesis

**Remember:** state the user promise, boundary, eligible population, definition of good, target, and window. Use a budget policy with an owner and actions. Design alerts that reflect speed of budget consumption, and verify you can distinguish missing data from success.

**Self-check:** Why can't you average replica success ratios? What counts when the caller times out but the write commits? Why can a service recover before its budget does? Answers: unequal volumes; a bad attempt plus a separate correctness/idempotency question; past bad events remain inside the rolling window.

**Course-wide synthesis.** Data and Storage determines work per access and what recovery costs. Consistency defines which outcomes may be called correct. Failure Handling bounds demand and ambiguous effects. Messaging preserves intent through retries, ordering and replay. Scale tests the design under load and failure; SLOs close the loop by measuring whether users got what was promised.

**Next practice, not another scheduled lesson:** build one Spring Boot checkout path, define an SLO, then trace one database timeout through retries, idempotency, load shedding, and the budget report. Document which invariants still hold and what the caller sees. This is the final scheduled SDesign25 lesson; use the exercise to test understanding rather than treating publication as mastery.
