# 24/25: Back-of-the-envelope math

**Module: Scale**

## In one minute

Turn a product requirement into a few rates, sizes, and limits. Draw the request path, estimate demand at each hop, then test the assumption that could change the design. Use peak traffic to size serving capacity, daily volume for retention, and mean time at a specific boundary to estimate average concurrency. Show your units. A range with a named uncertainty beats a precise guess.

## 1. What it is

An order-of-magnitude estimate is a quick model for a decision, not a prediction to three decimal places. Start with a question: “Can this Spring Boot order service handle a flash sale if one availability zone is down?” Then estimate request throughput, CPU demand, database work, bandwidth, and stored bytes separately. **RPS** means requests per second; **headroom** is unused capacity available to absorb variation or failures.

Use decimal units below: 1 KB = 1,000 bytes, 1 GB = 1 billion bytes. One day is 86,400 seconds. Label binary units (KiB, GiB) explicitly when a real limit uses them.

## 2. Why it is needed

An API can have plenty of CPU while its database connection pool is full. Conversely, adding connections can make a saturated database slower. Estimation tells you where to look and which experiment to run, before you buy more machines or introduce a shard.

Suppose the average is 100 RPS and a sale drives 800 RPS. Planning for the average misses the sale. Multiplying the sale peak by 24 hours to size daily storage is also wrong unless the peak actually lasts 24 hours. The same service needs different time windows for different decisions.

## 3. First principles: cancel the units

- **Average RPS** = requests/day ÷ seconds/day.
- **CPU cores of demand** = requests/s × CPU seconds/request. CPU time excludes waiting on a database or network. 800 RPS × 2 ms CPU = 1.6 core-equivalents, not 1.6 pods.
- **Network** = requests/s × bytes/request or response. If comparing with a link rated in bits/s, multiply bytes/s by eight; account separately for headers, TLS, retries, both directions, and replica traffic.
- **Stored bytes** = records/day × bytes/record × days retained. Model indexes, replicas, backups and logs explicitly rather than silently confusing logical data with disk provision.
- **In-flight work** ≈ throughput × mean time in that same system, under stable conditions. At 800 admitted RPS and 100 ms mean time inside the service, about 80 requests are inside it on average. This is [Little’s Law](https://fisherp.scripts.mit.edu/wordpress/wp-content/uploads/2015/11/ContentServer.pdf#page=1); it does not give p99 concurrency or a safe queue limit. Use compatible boundaries and populations, and do not substitute p99 latency for mean time.

A five-minute backlog growing without bound is not steady state. Use arrivals minus completions to estimate its growth instead.

## 4. Walk the request path

Illustrative workload, not a production measurement:

```text
800 requests/s at peak
  -> Spring Boot
      720 GET/s -> cache -> 36 misses/s -> DB
       80 POST/s -> DB: 2 statements, 1 transaction per POST
  <- responses: assume 4 KB average for the peak mix
```

1. **Demand.** 8.64 million requests/day ÷ 86,400 s/day = 100 RPS average. Start with a sustained sale scenario of 800 RPS, 90% reads and 10% writes; model shorter bursts separately.
2. **Database.** With a 95% read cache hit rate, 720 × 0.05 = 36 read statements/s. The writes use 80 × 2 = 160 statements/s, so ~196 total. This counts the stated application SQL operations, not transaction-control commands, index mutations, or replica writes. Statement count is not a measure of equivalent cost.
3. **Connections.** If a miss occupies one connection for 10 ms and a write transaction for 25 ms, average occupancy is 36 × 0.010 + 80 × 0.025 = 2.36 connections across the fleet at that peak operating point. This is a cross-check, never a recommendation to set the pool to three. Measure burst concurrency, blocking and pool wait; divide a safe database-wide connection budget among pods and other clients.
4. **Network.** 800 × 4 KB ≈ 3.2 MB/s or 25.6 Mb/s in application response payload. Measure request ingress separately, especially if POST bodies are large.
5. **Retention.** At a 10% daily write share and one stored order per POST, 864,000 orders/day × 2 KB × 90 days ≈ 156 GB logical rows. An illustrative 1.5× for table/index overhead and three copies gives ~700 GB across copies, excluding WAL, backups, temporary space and reserve. Verify the multipliers from actual disk growth. Cache hit rate does not lower canonical write storage.

## 5. From numbers to a real choice

Say a representative load test with the same mix finds a pod can serve 200 RPS **while meeting the latency objective**. Four available pods meet the point estimate of 800 RPS exactly. If you need to survive loss of one of three equal zones, six pods (two per zone) leave four survivors, still with zero tested headroom. Nine pods (three per zone) leave six survivors, or 1,200 RPS under the assumptions. Check that the surviving database, cache, and network scale too, and that traffic redistributes evenly.

These pod counts are illustrative. [Google’s SRE chapter on handling overload](https://sre.google/sre-book/handling-overload/) describes production approaches including resource-aware overload limits and graceful degradation. The relevant lesson: moving traffic or adding app capacity does not create downstream capacity.

## 6. Implementation and pseudocode

Keep the model next to a load-test plan. Store inputs with their source and timestamp. A tiny Java calculation makes a sensitivity sweep easier to reproduce:

```java
record Peak(double rps, double readShare, double hitRate) {
    double readsAtDb() { return rps * readShare * (1 - hitRate); }
    double writesAtDb() { return rps * (1 - readShare); }
    double dbStatementsPerSecond() { return readsAtDb() + 2 * writesAtDb(); }
    double meanBusyConnections() {
        return readsAtDb() * 0.010 + writesAtDb() * 0.025;
    }
}

for (double hitRate : new double[] {0.95, 0.80, 0.0}) {
    var peak = new Peak(800, 0.90, hitRate);
    System.out.printf("hit=%.2f sql/s=%.0f busy=%.2f%n",
        hitRate, peak.dbStatementsPerSecond(), peak.meanBusyConnections());
}
// expected: (196, 2.36), (304, 3.44), (880, 9.20)
```

For a Spring Boot service, measure offered and admitted traffic at ingress; successful and timed-out requests at the caller boundary; app CPU, GC, connection acquisition wait and held connections inside; and CPU, I/O, lock waits and replication delay at the database. Group by route or workload class, not order ID. Use a load generator that can schedule arrivals independently of request completions, and record dropped or delayed arrivals, so latency spikes don't quietly throttle the test. Include realistic key skew, bytes, cache state and write ratios. Test pool and queue bounds with concurrency, not sequential calls. Use a stable window for averages and look at bursts separately.

## 7. Trade-offs and alternatives

- **Top-down** estimates (users × actions) are useful before launch, but need a real traffic shape. **Bottom-up** estimates (CPU time/request, row bytes) can identify limits, but a microbenchmark misses deployment overhead and waits. Reconcile the two with a pilot.
- Estimate normal, adverse, and recovery cases. A single safety multiplier can hide a cache dependency or hot shard. Prioritize the assumption with the largest downstream effect rather than polishing the last digit of the average.
- Autoscaling helps with gradual load changes. Admission control and bounded queues are faster protection against sudden overload (lessons 14 and 22). More replicas may reduce app CPU pressure without changing database capacity.
- Don't use envelope math to certify latency, cost, or N-1 availability. Measure saturation under a realistic mix, including a failed-zone and cold-cache run, and use the observed latency/error target to set operational limits.

## 8. Edge cases and failure scenarios

**Cold cache at sale start.** At 17:00 the cache restarts. A drop from 95% to 80% hits quadruples read misses from 36 to 144/s, while total statements rise from 196 to 304/s. At zero hits, the illustrative total reaches 880/s. Coalesce loads for one key, cap total origin concurrency across keys, and serve stale only where the product permits it. Capping misses per JVM alone doesn't cap the fleet.

**Backlog and recovery.** For 30 seconds offered work is 1,700/s while sustainable completion is 1,200/s. If all are admitted, the queue grows by 15,000 requests. When input drops to 800/s, net drain is 400/s and recovery takes at least 37.5 seconds in this model, even at unchanged completion capacity. Many callers will have timed out already. Cap queue age/size, stop admitting nonessential work, account for retries, and measure timely successful completions rather than total work drained.

**Hot keys and unequal costs.** One popular tenant can saturate a partition while fleet-average utilization looks fine. One expensive query can dominate cheap queries. Examine hottest-partition traffic and cost per operation; don't multiply one cheap request benchmark across the whole fleet.

## 9. Senior interview questions and exercise

**Why not use the average request count to size the fleet?** Averages erase bursts and correlated fan-in. I'd ask for sustained peak, short spikes, and traffic during failover, then compare them with per-instance throughput at the target latency. **Follow-up:** If no history exists, model at least a normal and adverse scenario and make the first production measurement explicit.

**Does 2.36 average busy connections mean a pool of three is enough?** No. It's an average across the defined system and mix, not a bound; bursts, lock waits and uneven routing affect the tail. **Follow-up:** If wait rises, compare DB saturation and held time before changing the pool. More concurrent requests can worsen DB latency.

**Exercise.** A sale reaches 1,000 RPS, 80% reads, 90% cache hits. Each write causes three SQL operations. Responses average 6 KB. Pods sustain 250 RPS at target latency and are evenly placed across three zones. Find SQL ops/s and payload Mb/s, then the smallest evenly split fleet whose survivors have **strictly more** capacity than peak after one zone is lost. If hits fall to 75%, recalculate SQL ops/s and name the first metric you'd watch.

<details>
<summary>Answer key</summary>

- Reads: 800 × 0.10 = 80 misses/s. Writes: 200 × 3 = 600 ops/s. Total 680 ops/s.
- Payload: 1,000 × 6,000 × 8 = 48,000,000 bits/s, or 48 Mb/s.
- Six pods leave four at 250 each, exactly peak. Nine leave six and can sustain 1,500 RPS under the assumptions.
- At 75% hits, 200 misses/s + 600 write ops/s = 800 ops/s. A good first metric is connection acquisition latency by route, checked against database CPU or lock waits to distinguish symptoms from causes.

</details>

## 10. Key takeaways and revision notes

Start with a decision. Write your assumptions and time windows. Trace one request and count how much downstream work it creates. Keep mean concurrency separate from tail or burst capacity. Design for what survives the failure, not what you bought. Then measure the assumption most likely to change your decision.

**Self-check:** Which rate belongs in a storage forecast? Why does 95% to 80% cache hits quadruple misses? What would you measure before claiming 200 RPS per pod? Answers: average daily committed write volume across retention; the miss fraction goes from 5% to 20%; caller latency and errors under the representative mix, plus downstream and resource saturation.

**Next: Lesson 25, SLOs.** Turn “fast enough” and “reliable enough” into measured targets with a defined window and an error budget.
