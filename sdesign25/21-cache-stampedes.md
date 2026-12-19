# 21/25: Cache stampedes

Module: Scale

## In one minute

A cache protects an origin only while it hits. If a hot key expires, hundreds of requests can miss together and all try to reload the same data. **Coalesce reloads by key**, serve bounded stale values where the product allows it, and cap total origin work even when many different keys are missing. These are three different protections.

## 1. What it is

A **cache stampede** is a burst of redundant work when concurrent requests discover that an entry is missing or expired. The **origin** is the system that computes the answer, such as a database or another service. **TTL** is the time an entry remains eligible under an expiration policy. A **hot key** is one requested frequently enough that many callers may overlap during a single reload.

The broader **thundering herd** problem includes many callers reacting to the same trigger, even when no cache is involved.

## 2. Why it is needed

Consider a Spring Boot product catalog. A featured item P42 gets 2,000 reads/s. Its origin load takes 150 ms. If the cached value disappears and each miss queries PostgreSQL, about **300 requests** arrive before the first successful refill, assuming a steady arrival rate and no slowdown. If those requests fill the connection pool, retrieval takes longer and the next miss window gets even larger.

Coalescing on one JVM turns those requests into one origin call and many waiters. Across 12 JVMs, local-only coalescing could still produce 12 origin calls. Decide whether that is acceptable for this origin before adding distributed coordination.

## 3. First principles: model the miss window

A naive cache-aside read is: read cache, read origin on miss, write cache. The cache lookup and refill are not atomic. Many callers can make the same decision before any writes a replacement.

Think about three separate questions:

| Question | Protection |
| --- | --- |
| How many loads for the **same key** can run? | Per-key request coalescing |
| How long must callers **wait** for a reload? | Bounded stale response or caller deadline |
| How many **different keys** can put work on the origin? | Global concurrency limits and admission control |

Jitter spreads expirations across keys, but it does not merge requests for one hot key. Coalescing merges requests for one hot key, but it does not protect against every key missing at once.

## 4. Internal working

```text
GET product P42
    |
    +-- fresh ------------------> return value
    |
    +-- soft expired ------------> return stale if allowed
    |                               +--> one refresh per key
    |
    +-- missing or hard expired --> join one shared reload
                                    +--> bounded origin pool
                                    +--> fill cache; wake waiters
```

1. Store the value and its freshness bounds together. A soft expiry allows a refresh; the hard expiry is the last moment this value can be served under the chosen policy.
2. On soft expiry, return stale where permitted and let one worker refresh. Pass the refresh through the same origin budget as cold misses.
3. On a hard miss, elect one local loader for the key. Followers wait on its future up to their own deadlines; one caller timing out must not cancel the shared work.
4. On success, publish an eligible result before releasing waiters. On failure, complete them with an error, release the in-flight entry, and use a short retry cooldown or an origin breaker.
5. If the origin budget is exhausted, serve allowed stale values or fail fast. Avoid an unbounded backlog of requests waiting just to start loading.

## 5. Real-world examples

- **Java library:** [Caffeine's refresh documentation](https://github.com/ben-manes/caffeine/wiki/Refresh) distinguishes refreshing an eligible entry from evicting it: the existing value can be returned while its replacement loads. The refresh-after-write interval makes an entry eligible; it does not schedule a refresh in the absence of a query. Choose an executor and hard expiry consistent with your workload.
- **HTTP design:** [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861) defines optional `stale-while-revalidate` and `stale-if-error` directives. The first allows stale use while revalidating; the second allows stale use in certain error cases. They are separate from origin request coalescing.
- **Illustrative Spring design:** Serve a briefly stale product description. Keep checkout price, authorization, and reservation decisions on a path that verifies authoritative state. A cache that prevents overload but approves the wrong purchase is not correct.

## 6. Implementation and concurrency

Use a proven async loading cache when its guarantees fit. This Java-style pseudocode shows a **local hard-miss path** so the ownership and deadlines are explicit. `origin.submitBounded` uses bounded workers and admission, and may throw if saturated. The detached stage returned to callers is not used to mutate the shared future.

```java
CompletionStage<Product> get(ProductKey key) {
    Product hit = cache.getFresh(key);
    if (hit != null) return completedFuture(hit);

    var mine = new CompletableFuture<Product>();
    var active = inFlight.putIfAbsent(key, mine);
    if (active != null) return active.thenApply(p -> p);

    try {
        Product newerHit = cache.getFresh(key); // close refill race
        if (newerHit != null) {
            finish(key, mine, newerHit, null);
        } else {
            origin.submitBounded(() -> {
                try {
                    Product p = db.readWithDeadline(key);
                    cache.putIfVersionAllowed(key, p);
                    finish(key, mine, p, null);
                } catch (Exception e) {
                    finish(key, mine, null, e);
                }
            });
        }
    } catch (RuntimeException e) {
        finish(key, mine, null, e);
    }
    return mine.thenApply(p -> p);
}
```

`finish` completes the shared future and removes it with `inFlight.remove(key, mine)`. This identity check prevents an old completion from deleting a different holder if ownership changes. Never run the blocking database call while holding a shared map lock. Bound the number of in-flight keys and caller waiters, and enforce the actual JDBC/query deadline; timing out a future alone doesn't stop a database call.

**Version caveat:** The returned product above is illustrative for a staleness-tolerant read. If an invalidation or newer write raced the load, guard the fill using a generation or data version stored even across eviction as needed. If strict freshness is required, also reject or re-read a disallowed result before returning it, or use the authoritative path. A conditional cache write alone cannot provide a fresh response. Include tenant, locale, and other value-defining inputs in the key; do not coalesce across access scopes.

## 7. Trade-offs and alternatives

- **Per-JVM coalescing:** Start here when the database can tolerate roughly one simultaneous refill per replica for one key. It is simple, but it has no cluster-wide exclusion.
- **Shared lease or designated shard owner:** Useful when even one load per replica is too expensive. Recheck the shared cache after acquiring a lease, bound how long followers wait, and use a version or fencing check where older loaders could publish after expiry (Lesson 15). A lease alone does not stop an in-flight load.
- **Soft TTL plus hard TTL:** Improves latency when staleness is acceptable, but can keep returning an old value until your explicit limit. Use jitter to spread mass expirations without violating a product freshness cap.
- **Proactive refresh:** Useful for a small known hot set, but wastes work on inactive keys and can itself overload the origin. Give refreshes a separate bounded budget or reserve space for user-facing misses.
- **No cache:** Reasonable for low reuse, high invalidation cost, or strict correctness when the primary store already handles the traffic. Fix origin limits separately (Lessons 13–14).

## 8. Edge cases, failure recovery, and scale

**Lease expires mid-read:** At T0 worker A starts a slow refresh of version 7. At T1 its lease expires; B loads and publishes version 8. At T2 A returns. An unconditional write regresses the cache to 7. Guard the write against the version or generation; don't assume the lease was still valid when the read finished.

**Cold deployment or cache outage:** With 10 JVMs and no warm local entries, many different keys can flood the origin even if every JVM coalesces each key perfectly. Cap origin concurrency, ramp traffic, warm only the important keys, and leave connection headroom for writes. Do not treat a failed shared cache as permission for unlimited bypass.

**Repeated failure after wake-up:** One origin timeout wakes 300 waiters. If all retry immediately, they create another surge. Use end-to-end deadlines, jittered client retries, short error cooldowns, and bounded stale serving where appropriate. Cache legitimate “not found” responses briefly when safe, but don't cache a timeout as a 404.

Measure **origin load rate and concurrency**, miss rate, joined requests per reload, pending-key count, stale response rate and age, plus p99 by cache state. High overall hit rate can hide the rare misses dominating tail latency. Avoid user IDs or arbitrary keys as metric labels; identify hot keys using bounded sampling.

## 9. Senior interview questions and exercise

**Does adding TTL jitter fix it?** It reduces simultaneous expiration across independent keys. One hot key can still attract many concurrent misses during its own refill, so coalesce that key too.

**Can I serve stale on all endpoints?** No. Decide the maximum accepted age per use case. Product copy may accept it; payment, stock reservation, or current permissions generally need authoritative validation.

**Follow-up: What if the first waiting request times out?** Return that caller's error without canceling the shared load. Give the load its own deadline and prevent a stalled worker from retaining in-flight state indefinitely.

**Exercise:** Start 100 Java callers on the same cold key. With a latch-controlled fake repository, hold the loader until all calls have obtained their result stages. Assert exactly one origin call and 100 matching results. Next time out one detached waiter and verify the other 99 still complete. Add a failure case followed by a fresh successful load and a separate different-key test that shows the origin cap triggering. Avoid sleeps and don't present these correctness tests as throughput results.

## 10. Key takeaways and revision notes

- Estimate redundant load as hot-key arrival rate times refill duration.
- Coalesce by key; separately cap work across keys.
- Define stale bounds and guard against late writes, invalidation races, and retry amplification.
- Evaluate origin health and p99, not just cache hit rate.

**Self-check:** At 800 requests/s and a 200 ms refill, how many requests enter the miss window without coalescing? Why does one local loader not mean one cluster-wide loader?

**Answers:** About 160, before queueing effects. Each replica has its own in-flight map and can elect a loader independently.

**Next:** Lesson 22, Rate limiting: how to control admissions by client, tenant, or global budget before overload spreads.
