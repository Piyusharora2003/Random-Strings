# 22/25: Rate limiting

Module: Scale

## In one minute

A rate limiter decides whether work can start now under a quota. A token bucket lets idle capacity accumulate up to a burst limit, then refills at a steady rate. **Rate, burst, and in-flight concurrency are separate controls.** Before choosing an algorithm, decide who gets a quota, what counts as work, and what happens if the limiter itself is unavailable.

## 1. What it is

A **rate limit** bounds how much work an identity or resource may admit over time. An identity can be a tenant, account, or API credential; a resource can be a route or shared dependency. An expensive operation can cost multiple units, so a quota need not mean raw requests per second.

**Admission** means permission to start, not successful completion. **Throttling** may mean rejecting or delaying work; define which your API actually does. Queuing every excess request merely moves the overload if deadlines and queue length are unbounded.

## 2. Why it is needed

Suppose a Spring Boot order service shares a database across 50 tenants. One bulk import sends 800 requests/s and consumes connections needed by other tenants. A global quota alone can protect the database but still let that one tenant monopolize it. A per-tenant quota protects fairness but cannot prevent 50 tenants from hitting their limits simultaneously.

Use both scopes when needed, and protect the connection pool with a separate in-flight limit. For example, 100 admitted requests/s implies about 10 concurrent calls at an average 100 ms service time, but about 200 at 2 seconds in steady state. The same rate can be safe when healthy and overwhelm the system when it slows down.

## 3. First principles: rate is not burst

With a token bucket, capacity `B` is maximum saved credit and refill rate `r` is credit per second. For a request of cost `c`:

```text
available = min(B, previous + elapsedSeconds * r)
if available >= c:
    admit; store available - c
else:
    reject; keep available
```

Take the time reading and make the state transition atomically for a bucket. For `B=20` and `r=10/s`, a full bucket accepts 20 simultaneous unit requests. Request 21 is rejected; at 100 ms one unit is available again. Over an interval of length `T`, the accepted cost cannot exceed `B + r*T` in the ideal model. That is **not** an exact “no more than 10 in any rolling second” guarantee. A request with cost above capacity cannot ever succeed under that policy.

## 4. Internal working

```text
request
   |
   +--> cheap edge protection
   |
   +--> authenticate and choose tenant + route + cost
   |
   +--> quota decision: tenant and shared route budget
            |
            +--> denied: 429; optional Retry-After
            |
            +--> admitted: bounded in-flight work -> handler
```

1. Derive the tenant from trusted authentication rather than a user-supplied header. Consider a cheap unauthenticated edge policy to protect authentication itself.
2. Classify the route and assign a cost derived by the server.
3. Refill and debit the applicable bucket or buckets. If policy promises all-or-nothing charging across scopes, check and debit them together; separate operations need an explicit policy for partial charging.
4. Reject before expensive work when quota is exhausted. If a short queue is intentional, bound both its size and wait time.
5. Track quota rejection separately from generic overload. Document the limit scope and what clients should do next.

## 5. Real-world examples

- [Amazon API Gateway's HTTP API throttling documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html) describes token-bucket throttling and treats limits as best-effort targets, not guaranteed ceilings. Do not assume a managed gateway quota meets a strict contractual cap.
- [RFC 6585, §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) defines HTTP 429 for too many requests and permits `Retry-After`. It does not choose the identity, counting method, or quota for you.
- **Illustrative order service:** Give `GET /orders/{id}` a tenant bucket with cost 1 and charge 5 units for an export that consumes more database work. Use a separate concurrency cap for exports so long requests cannot occupy every worker.

## 6. Implementation and concurrency

Here is a single-process Java-style bucket. `nowNanos` represents an injected monotonic clock, which can be driven deterministically in tests. This is pseudocode; validate configuration and request cost before calling.

```java
synchronized Decision tryAcquire(int cost) {
    if (cost > capacity) return Decision.impossible();
    long now = clock.nowNanos();
    double seconds = (now - lastNanos) / 1_000_000_000.0;
    tokens = Math.min(capacity, tokens + seconds * refillPerSec);
    lastNanos = now;
    if (tokens < cost) {
        return Decision.retryIn((cost - tokens) / refillPerSec);
    }
    tokens -= cost;
    return Decision.allow();
}
```

Initialize `lastNanos` from the clock and choose whether a new bucket starts full. Require positive costs and refill rates in this example. For an HTTP delta-seconds `Retry-After`, round an applicable delay up; it is guidance, not a reservation. Other callers can use the available credit first. Use fixed-point units if exact rounding at quota boundaries matters. Guard the per-key state, not the entire handler, and keep key cardinality bounded. Evicting a partially depleted bucket and recreating it full effectively grants more quota; idle expiry should not reset credit sooner than natural refill from empty unless you accept that approximation.

**Across instances:** A local 100/s policy on 10 replicas could allow 1,000/s under balanced traffic. For a shared bucket, route decisions to one authoritative owner per key. A compact [Redis Lua script](https://redis.io/docs/latest/develop/programmability/eval-intro/) can read, refill, check, debit, and set expiry atomically on one server. Use time from the owner rather than comparing monotonic clocks from different JVMs; guard backward clock movement and decide how to handle forward jumps. Atomic execution is not durable agreement across failover. In Redis Cluster, related keys used in one multi-key script must be colocated; combining every tenant with the same global key can create a hot shard. Reserve an external concurrency permit only for the duration of the actual downstream work and release it on all completion paths.

## 7. Trade-offs and alternatives

| Algorithm | Good fit | Main trade-off |
| --- | --- | --- |
| Fixed-window counter | Low-cost approximate quotas | Allows close to twice the window limit across a boundary |
| Sliding-window log | Exact rolling count on one authoritative timeline | Stores admitted timestamps; expiry and memory cost grow with traffic |
| Sliding-window counter | Smaller footprint with smoother boundaries | Approximates the previous window's contribution |
| Token bucket | Steady rate with explicitly allowed bursts | Not an exact rolling-window cap |
| Paced queue | Jobs that can wait and need smoother downstream arrivals | Needs bounded waiting, deadlines, and capacity controls |

Use local limits when the goal is cheap best-effort protection. A contractual cap may require a single authority or conservatively partitioned credit. Regional budgets reduce latency and can bound aggregate use if allocations never exceed the cap, but unused credit may be stranded. Returning and reallocating credit needs ownership rules that prevent simultaneous spending.

A rate limiter controls admissions over time. A bulkhead caps work already in flight (Lesson 13); load shedding rejects or degrades work based on available capacity (Lesson 14); backpressure tells upstream to slow down (Lesson 18). Use them together when the failure modes differ.

## 8. Edge cases, recovery, and scale

**Boundary burst:** A 100/minute fixed counter admits 100 requests at 12:00:59.990 and another 100 at 12:01:00.000. Both windows obey policy; the downstream sees 200 requests in 10 ms. If that's unsafe, use a deliberately smaller burst or an exact rolling constraint.

**Limiter outage or ambiguous debit:** At T0 an API calls the quota store. At T1 the store may debit, but the reply times out. Blind retrial could charge twice. If repeated accounting matters, deduplicate quota decisions with bounded, scoped decision IDs; that does not make the business operation idempotent (Lesson 12). Choose policy per route: fail closed for a cap you must not exceed, or use a conservative local fallback for availability-sensitive routes. A store outage is not a confirmed tenant violation; a generic temporary failure such as 503 may better describe it. Test failover and possible state loss.

**Hot key and fan-out:** A global bucket may be one serial decision point. Measure limiter p99, top rejected traffic classes, allowed rate, quota-store timeouts, fallback usage, and origin in-flight counts. Cap metric label cardinality. Do not retry every rejection at the same instant; combine server guidance with jitter and caller deadlines.

## 9. Senior interview questions and exercise

**How do you set the limits?** Start with measured downstream capacity and the burst it can absorb without missing latency targets. Allocate quotas by priority and tenant needs; test at peak mix, including slow dependencies, and tune against goodput.

**Can a distributed limiter always admit traffic with spare global quota while never overspending during a partition?** Not when disconnected regions can independently spend the same remaining credit. Allocate disjoint budgets ahead of time or coordinate decisions; otherwise choose which guarantee to relax.

**Follow-up: What if the number of application replicas doubles?** Per-replica limits double fleet-wide credit unless you deliberately redistribute it. Shared state or preallocated local credit avoids that multiplication, with different latency and failure costs.

**Exercise:** Write a Java test with a fake monotonic clock for a capacity-20 bucket refilling at 10/s. At virtual time zero, start 100 callers of cost 1 and assert exactly 20 admissions. At 99 ms assert rejection; at 100 ms assert exactly one admission. Then jump ahead a minute and confirm the available credit never exceeds 20. Add a second simulation with two independent replicas to demonstrate why a local limit is not a fleet quota. Assert counts, not elapsed wall time.

## 10. Key takeaways and revision notes

- Define subject, cost, rate, burst, and timeout/failure policy before picking an algorithm.
- Preserve atomicity at the correct scope; one JVM's lock cannot protect fleet-wide credit.
- Protect concurrency and queue length separately from incoming rate.
- Measure useful completions and limiter latency as well as rejections.

**Self-check:** After the initial full bucket of 20 is drained, how many unit requests can be admitted at 350 ms with a 10/s refill, assuming no intervening requests? Can a 100/s limit prevent 200 requests from being in flight?

**Answers:** Three; 0.5 unit remains after those three. No, slow requests can accumulate in flight unless a separate control bounds them.

**Next:** Lesson 23, Tail latency: why p99 matters, and how to measure it without hiding the queues that callers actually experience.
