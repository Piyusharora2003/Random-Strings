# SDesign25 · Topic 05/25 · Consistent hashing

**Module:** Data and Storage  

**In one minute:** Consistent hashing limits how many keys move when nodes join or leave. It does not move durable records or fix a single hot key by itself.

## 1. What it is

Consistent hashing is a placement rule that lets a service change its set of servers while keeping most keys on their existing owners. In the classic **hash ring**, keys and server positions share the same circular number line. A key belongs to the first server position at or clockwise after the key’s hash. That position is called a **token**.

Start with the Spring Boot order service’s **fixed virtual-bucket map**. It already solves a version of this problem:

```text
Fixed buckets    order ID → hash → stable bucket number → owner from a table
Token ring       order ID → hash → next clockwise token → owner of that token
```

In both designs, the **shard key** is the value used to place a record, here the order ID. The **owner** is the server designated to handle it. We’ll start with one primary owner per key. Replica placement and failover require additional rules.

The word *consistent* describes how placement changes as membership changes. It gives no guarantee about which version of an order a read will return.

## 2. Why it is needed

Imagine adding a fourth cache server before a sale. The new server is empty, but the three existing servers hold millions of useful entries. If changing the routing formula sends a request to a different server, the request can miss even while the old server still has a perfectly good copy. Enough misses at once can overload the order database just as the sale begins.

With durable order shards, the consequence is more serious. If Monday’s router sends `GET /orders/152` to a new owner before the record arrives, the customer could see “order not found.” If old and new owners both accept writes, the customer and the fulfillment worker could update different copies.

So the design has two jobs. **Placement** determines which keys should change owners. **Handoff** gets those keys to the new owner while preserving the service’s read and write guarantees. A ring helps with the first job. Section 8 works through the second.

## 3. First-principles understanding

Start with the simplest possible router. Number the servers `A=0`, `B=1`, `C=2`. Compute `hash(orderId) % 3`. Append `D=3`, then compute `% 4`. Keep the original servers in exactly the same order.

The table shows one full repeating cycle of remainders. Read down a column to follow a single hash.

```text
Hash         0  1  2  3  4  5  6  7  8  9  10 11
3 servers    A  B  C  A  B  C  A  B  C  A  B  C
4 servers    A  B  C  D  A  B  C  D  A  B  C  D
Same owner?  ✓  ✓  ✓  ·  ·  ·  ·  ·  ·  ·  ·  ·
```

With uniformly distributed hashes, **75% of keys change owners, although D receives only 25%**. The rest of the movement comes from existing servers exchanging keys. For example, hash `4` goes from B to A. The divisor changed for everyone.

Now ask what must change to give D some work. D needs to take keys from current owners. A key that D does not take has no inherent reason to change owners. A ring implements that observation by keeping all existing tokens in place and inserting D between two of them. Only keys that encounter D before their former owner get a new destination.

The order service’s fixed buckets exploit the same observation differently. With 1,024 fixed buckets, `hash % 1024` stays the same when D joins. Assign 256 selected buckets to D, and the other 768 table entries keep routing as before. **Applying modulo to a stable bucket count is very different from applying it to a changing server count.**

## 4. Internal working and request flow

Use a toy hash space of `0…99`. Give A token `10`, B token `40`, and C token `80`. Numbers increase clockwise and wrap from `99` to `0`. A token owns the interval **after the previous token, up to and including itself**.

```text
Before join       A@10 ───────── B@40 ────────────────── C@80 ─── wrap to A@10
After D joins     A@10 ───────── B@40 ───── D@60 ─────── C@80 ─── wrap to A@10
After B leaves    A@10 ──────────────────── D@60 ─────── C@80 ─── wrap to A@10
```

For this walkthrough only, give the example order IDs hash positions equal to their last two digits.

| Order | Hash | Initially | D joins at 60 | B then leaves |
|---|---:|---|---|---|
| 105 | 5 | A | A | A |
| 110 | 10 | A | A | A |
| 125 | 25 | B | B | **D** |
| 140 | 40 | B | B | **D** |
| 152 | 52 | C | **D** | D |
| 160 | 60 | C | **D** | D |
| 175 | 75 | C | C | C |
| 193 | 93 | A | A | A |

**Follow one request.** After D joins, `GET /orders/152` reaches a Spring Boot instance. The router hashes the canonical order ID to `52`, reads one membership snapshot, and searches the sorted tokens `[10, 40, 60, 80]`. The first token greater than or equal to `52` is `60`, so it sends the request to D. For order `193`, there is no token at or above `93`, so the search wraps to `10` and selects A.

**Join.** D splits C’s old interval `(40,80]`. Only `(40,60]` changes owner, from C to D. That is exactly 20 of the 100 positions. Four servers do not automatically mean four equal shares.

**Leave.** Removing B transfers its former interval `(10,40]` to the next clockwise token, D at `60`. D now owns `(10,60]`, half the ring. Orders `152` and `160`, moved during the join, stay put during the leave. For a planned departure, these diagrams describe the placement *after* safe handoff. An unexpected crash cannot perform that handoff.

## 5. Real-world examples

**Verified production-system design — OpenStack Swift.** Swift calls its placement structure a ring. It uses bits from a hash of an object path to select a partition, then uses a published mapping to find the devices assigned to that partition. Device weights and failure domains enter the assignment. This is a real example of the fixed-partition approach from the order service. The name “ring” alone does not tell you whether the request path uses a successor-token search or a partition-table lookup. [OpenStack Swift ring documentation](https://docs.openstack.org/swift/latest/overview_ring.html)

**Illustrative application — an order-summary cache.** Suppose Spring Boot uses the worked ring to find cached order summaries. After D joins, summary `152` may miss on D and be rebuilt from the database. Summary `175` still hits C if its entry remains valid. A durable shard running the same placement calculation needs a different response to missing data. The authoritative copy of order `152` must survive the transition.

## 6. Implementation and pseudocode

Here is the ring lookup a Spring Boot router could keep in a singleton. It accepts a precomputed 64-bit hash so the placement rule is easy to test. `Long.compareUnsigned` places all 64-bit patterns in one agreed order, including values that Java displays as negative.

```java
import java.util.Collections;
import java.util.List;
import java.util.NavigableMap;
import java.util.TreeMap;

record Token(long position, String serverId) {}

final class Ring {
    private final NavigableMap<Long, String> owners;

    Ring(List<Token> tokens) {
        var sorted = new TreeMap<Long, String>(Long::compareUnsigned);
        for (Token t : tokens) {
            if (t.serverId() == null || t.serverId().isBlank()) {
                throw new IllegalArgumentException("Missing server ID");
            }
            if (sorted.putIfAbsent(t.position(), t.serverId()) != null) {
                throw new IllegalArgumentException("Duplicate token");
            }
        }
        if (sorted.isEmpty()) {
            throw new IllegalArgumentException("Empty ring");
        }
        owners = Collections.unmodifiableNavigableMap(sorted);
    }

    String owner(long keyHash) {
        var entry = owners.ceilingEntry(keyHash);
        return (entry != null ? entry : owners.firstEntry()).getValue();
    }
}
```

`ceilingEntry` implements the inclusive endpoint. Using `higherEntry` would send order `160`, whose hash is exactly D’s token, to C. Lookup takes `O(log T)` comparisons for `T` tokens and the snapshot uses `O(T)` memory.

Four details matter beyond that method:

- **Hash contract.** Every router needs the same key bytes, hash algorithm, seed and interpretation of the result. Specify, for example, UTF-8 bytes of the canonical decimal order ID with no leading zeros. Publish test vectors for every client language. Use a well-distributed hash in production. The last-two-digits rule above is for hand calculation.
- **Membership contract.** Give each accepted configuration a monotonically increasing version, called an **epoch**. Build the whole ring before publication. Keep `(epoch, ring)` together in an `AtomicReference` and install a candidate with compare-and-set only while its epoch is newer. One request reads that reference once. Rebuilding a shared mutable map in place could expose a partially updated ring.
- **Stable identities.** Persist token assignments and stable server IDs. A process restart or IP change should not silently regenerate the ring. Reject duplicate token positions when building a configuration. Different order IDs may share a key hash safely because the storage engine still indexes them by their full IDs.
- **Write authority.** Atomic publication protects threads within one JVM. Other Spring Boot instances may still route with an earlier epoch. For durable writes, the storage side must enforce which owner may commit. Putting an epoch in a request is helpful only if the receiving system validates it.

## 7. Trade-offs, alternatives and nearby concepts

| Method | Lookup | What changes on a join? | When it fits |
|---|---|---|---|
| Modulo physical server count | `O(1)` | Changing the divisor remaps many keys | Stable membership or cheap, disposable state |
| Fixed virtual buckets | `O(1)` table lookup | Explicitly selected buckets change owners | Durable shards needing predictable copy, throttle and rollback units |
| Ring with virtual nodes | `O(log T)` for `T` tokens | The new tokens take intervals from their clockwise neighbors | Clients can share a token map and need local routing decisions |
| Rendezvous hashing | `O(N)` scores for `N` servers in its direct form | The joining server takes keys for which it earns the highest score | Modest server counts where simple membership and lookup logic matter |

**Virtual nodes versus fixed virtual buckets.** A virtual node, or *vnode*, is a token owned by a physical server. Giving D 64 tokens spreads its ownership across 64 intervals. Inserting each token changes an interval boundary. A fixed bucket has a permanent identity and boundary while its table entry names an owner. Moving bucket `317` changes that entry. The bucket still contains the same set of possible hashes. For the existing order service, retaining fixed buckets is a sound choice if the team already migrates, verifies and recovers data one bucket at a time.

**Rendezvous hashing.** Compute a deterministic score for each `(order ID, stable server ID)` pair and choose the highest score, with a deterministic tie-break. Suppose order `152` scores A=`.41`, B=`.22`, C=`.73`. C wins. Add D with `.81` and only D can displace C, because the first three scores stay the same. If D scores `.65`, C keeps the order. Unequal capacities require a suitable weighted scoring scheme.

**Skew has several causes.** Randomly spaced tokens give unequal ranges. Multiple well-distributed tokens per server reduce that variation and let larger servers take a greater expected share. Equal hash-space shares still need not yield equal bytes, request rates or write costs. A single hot order receiving 20,000 reads/s hashes to one primary owner however many vnodes it has. Read replicas or caching can spread those reads if the freshness requirement permits. Splitting writes to that same order requires an application-level design that preserves its invariants.

**Connection to shard keys and replication.** Hashing an order ID makes point lookups convenient. A query for all orders placed yesterday may have to visit every shard without a separate index. Choose the shard key around access patterns first. For replicas, walking clockwise must skip tokens belonging to the same physical server and honor required failure domains. Three adjacent vnodes can all disappear in one machine failure.

## 8. Edge cases, failure scenarios and scale

**Worked durable migration.** Move `(40,60]` from C to D. Assume the service can take a consistent snapshot tied to an ordered change log, and storage can enforce a write fence that survives restart. A fence prevents the former owner from committing writes after authority transfers.

| Time | Action | Correctness condition |
|---|---|---|
| 07:00 | Publish a migration plan. Keep C authoritative. Start D’s copy at snapshot log position `900`. | Retain all subsequent changes until D has replayed them. D serves no authoritative reads or writes yet. |
| 07:02 | D copies order `152` as `PAID`. A customer cancellation commits on C at position `917`. | Replay after the snapshot applies `CANCELLED` on D. Include deletes as well as updates. Persist replay progress with the applied changes so recovery can resume safely. |
| 07:08 | Briefly pause new writes for the interval, drain in-flight commits on C, and record final position `944`. | D must apply through `944`. Verify the copy at that boundary. If D falls behind, keep C authoritative and delay cutover. |
| 07:09 | Fence C, grant D authority for the new epoch, then publish the new route. | Stale clients reaching C receive a refresh-and-retry response. Retry writes with a stable operation ID so a lost response cannot cause a second business action. |
| Later | Retire C’s old copy after the recovery window. | Once D accepts writes, switching the map back to C requires bringing C up to date first. |

**What if a server fails mid-copy?** If D fails before cutover, C continues serving and D can resume from a verified checkpoint. If C fails at 07:02, D’s partial copy cannot be promoted merely because its token is next. Recover from a sufficiently current replica or durable log according to the service’s acknowledged-write guarantee. If no complete copy survives, the ring cannot recover the missing data. Likewise, a router’s brief timeout is poor evidence for independently deleting C from membership. Different routers could then assign the same write to different owners.

**How long does the copy take?** Suppose the ring holds 500 GB of primary data and bytes are uniform over hash positions. D’s 20% interval contains about 100 GB. At 100 MB/s of available copy bandwidth, the baseline is `100,000 MB / 100 MB/s = 1,000 s`, or **16 minutes 40 seconds**, using decimal units. The timeline above illustrates ordering. These capacity assumptions would require a later cutover. Budget separately for log replay, verification, source-disk load and foreground traffic. If changes accumulate at 30 MB/s and D can replay only 20 MB/s, the backlog grows by 10 MB/s. Waiting longer alone cannot finish the migration.

**Cache-warming variant.** At 50,000 reads/s with uniform request traffic, the moved interval gets about 10,000 reads/s. If each initially misses, that can add up to 10,000 origin reads/s before reuse or request coalescing. If the database has only 2,000 reads/s of spare capacity, the transition needs to absorb at least 8,000 reads/s by other means at that peak. Prewarm frequently requested entries on D, coalesce concurrent misses for the same order, and ramp traffic while measuring origin load. With hot keys, use measured traffic for the affected interval. Its 20% share of positions is a poor capacity forecast.

## 9. Senior interview questions and practical exercise

**Q1. “We have 20 equal cache servers. If we add one, what fraction of keys moves?”**  
With uniform independent key hashes and symmetric, well-balanced placement, the expected share is `1/21 ≈ 4.76%`. Existing keys move only when the new server wins them. A particular ring can differ substantially, especially with one token per server.  
**Follow-up — “What number would you give operations?”** Compute the actual interval lengths from the proposed token map. Then sample existing keys and weight the result separately by bytes and requests. Those estimates size the copy and cold-cache load.

**Q2. “Can we switch the ring as soon as D finishes its snapshot?”**  
Only if the system can also account for everything committed after the snapshot. In the example, a snapshot-only cutover resurrects `PAID` after the customer cancelled. Catch up the log, establish a final write boundary and fence C before D accepts writes.  
**Follow-up — “A client times out across the cutover. Who retries?”** The client can refresh routing and retry with the same operation ID. The new owner must have access to the committed operation or its deduplication record, including records created before handoff.

**Q3. “One shard is overloaded. Should we double its vnodes?”**  
First identify whether the cause is uneven interval ownership, large records, or one hot order. Assigning *more* tokens to an already overloaded server can increase its load. Move selected ranges away for broad skew. Address a hot order according to its read/write pattern.  
**Follow-up — “How would you tell?”** Compare per-range bytes, requests and latency, then inspect the most active keys inside the busy ranges. One order dominating a range points to a different remedy from uniformly high traffic across many ranges.

**Practical exercise.** Start immediately after D joins, with `A@10, B@40, D@60, C@80`. Give a new server E two vnodes at `20` and `90`. Identify both donor servers, the total fraction of hash space that moves, and the new owners of orders `110`, `118`, `185` and `193`.

**Worked answer.** E takes `(10,20]` from B and `(80,90]` from A. A was the owner above 80 because its interval wraps through zero. The two ranges cover `10 + 10 = 20` of 100 positions. The four orders route to **A, E, E, A** respectively. Order `110` checks the inclusive endpoint and `193` checks wraparound. Both are good regression tests for the Java lookup.

## 10. Key takeaways and revision notes

- **Lookup:** hash the key, find the first token at or above it, and wrap to the first token if necessary.
- **Movement:** inserting token `t` after predecessor `p` changes ownership of `(p,t]`. Removing `t` transfers that interval to its successor.
- **Granularity:** vnodes distribute one server across multiple token intervals. Fixed buckets give the operator stable units to move explicitly.
- **Capacity:** calculate moved hash space, stored bytes and request traffic separately. A hot key can dominate a tiny interval.
- **Correctness:** a new route tells a client where to send a request. A durable handoff also needs a complete copy, all intervening writes and one enforced write authority.

**Short self-check.** Why does order `193` go to A? Why does adding D leave order `175` on C? What prevents a stale Spring Boot instance from committing a cancellation on C after cutover?  
**Answers:** lookup wraps from `93` to token `10`; D’s new interval ends at `60`; the storage-side write fence rejects the stale write.

**Next — Topic 06/25, Isolation levels · Consistency.** Once two requests reach the right order shard, what may each transaction observe while the other is updating it?
