# SDesign25 · Topic 04/25 · Shard keys

**Module 1 · Data and Storage**  

**In one minute:** A shard key determines where data lives and which requests can target one shard. Choose it using access patterns, load skew, and migration cost.

A Spring Boot order service has two endpoints. Support agents call `GET /orders/{orderId}` to resolve a single order. Customers call `GET /customers/{customerId}/orders` to see their most recent purchases. Both queries can have excellent database indexes and still have very different costs. The deciding question comes *before* the index lookup: **Which database should receive the query?**

## 1. What it is

A **shard key** is a column or tuple of columns whose value determines where a row belongs in a horizontally distributed database. Horizontal distribution divides the *rows* of a dataset among independently served databases, called **shards**. The placement rule is part of the design. Hashing `created_at` and assigning monthly ranges of `created_at` have very different consequences.

Four terms matter for this lesson:

| Term | Meaning in the order service |
|---|---|
| Primary key | Identifies a row, such as `order_id`. It can differ from the shard key. |
| Local index | Lets one database find or sort rows efficiently once the query reaches it. |
| Virtual bucket | A stable logical group of key values. Thousands of buckets can be placed on a small number of physical shards. |
| Shard map | Metadata recording which shard owns each bucket. Routers use it to choose a destination. |

**Table partitioning** divides a logical table into physical pieces. One PostgreSQL server can hold twelve monthly partitions, prune eleven for a single-month query, and still handle every write on the same primary. **Distributing shards across servers** adds independent serving capacity and introduces network routing, partial failures, and ownership changes. The techniques compose. Each customer shard could hold its own monthly order partitions. [PostgreSQL table partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)

## 2. Why it is needed

Suppose one primary can sustainably commit **4,000 order creates/s** at the service’s latency target, with the actual indexes and durability settings enabled. A sale brings **12,000 creates/s**. A customer-history index saves read work. Read replicas can absorb eligible reads. Every order still passes through the primary’s write path in this single-primary design.

Four equally capable shards would average `12,000 / 4 = 3,000` creates/s each **if traffic distributes evenly**. That leaves room for ordinary variation. But a shard receiving 40% of traffic would face `4,800/s`, already beyond its limit. A fleet-wide CPU average can look healthy while customers on that shard see timeouts.

The key therefore has two jobs. It must distribute the *work* that limits capacity, and it should keep rows needed by common requests close together. The two jobs can favor different keys.

## 3. First-principles understanding

Start with four independent databases and no placement rule. A new order arrives. Writing it to the emptiest database seems sensible until a support agent provides the order ID the next morning. Yesterday’s load gives today’s router no way to locate that row. It must ask every database or consult a directory maintained at write time.

A deterministic key lets the router derive placement from information already in the request. Choosing the key amounts to deciding **which requests carry enough information to find their data**.

Assume orders have immutable `order_id`, `customer_id`, and `created_at`. Compare three designs:

| Placement rule | Lookup given only `order_id` | Recent orders given only `customer_id` | Concentration risk |
|---|---|---|---|
| Hash `order_id` | Compute one bucket | Query all candidate shards and merge, or maintain a customer-history index | Independent new order IDs spread well. Repeated reads of one order still target one bucket. |
| Hash `customer_id` | Obtain the customer from a directory, a routing-aware ID, or request context. Otherwise query all shards. | Compute one bucket. All of that customer’s rows are together. | A very active customer, or a shared placeholder customer ID, can saturate one shard. |
| Range on `created_at`, one owner per month | An opaque ID requires a directory or search. An ID encoding creation time can identify the month. | A supplied date window narrows the months. An unbounded history may need every month. | All current-month creates hit the current owner, even when customers and order IDs are diverse. |

A good key has enough distinct values (**cardinality**), a tolerable busiest value under real traffic (**skew**), and a value available on the requests that matter. A billion distinct customer IDs tell you little about how many checkouts use the same guest account.

## 4. Internal working and request flow

For the worked example, choose **hashed `customer_id`**, 4,096 virtual buckets, four physical shards, and an order directory. Assume the directory is a separately scalable store keyed by `order_id`. It stores the immutable *customer ID*. Storing a physical server address there would turn a shard move into a directory rewrite for every moved order.

```text
                         versioned map
                              |
Client -> Spring Boot router -+---> shard A primary ---> A replica
             |                +---> shard B primary ---> B replica
             |                +---> shard C primary ---> C replica
             |                +---> shard D primary ---> D replica
             |
             +---> order directory keyed by order_id
                   used on the ID-only path
```

**One lookup.** A support agent requests `GET /orders/O991`.

1. The directory returns `O991 → customer 42`.
2. The router hashes customer 42. Suppose the result is bucket 731 and the current map says `731 → B`.
3. The service sends B a parameterized lookup for `customer_id = 42 AND order_id = 'O991'`. B uses a local index. The service applies its normal authorization checks.
4. For a lookup immediately after checkout, the service reads the primary. A replica can serve a read whose contract permits replication lag.

**One customer-history query.** Customer 42 requests their newest 20 orders.

1. Customer 42 is already known, so the router goes directly to B.
2. B uses an index on `(customer_id, created_at DESC, order_id DESC)`. It seeks to that customer and reads up to 20 entries in display order.
3. The last `(created_at, order_id)` pair becomes the next-page cursor. The ID breaks ties between orders created at the same timestamp. A strict “older than this pair” predicate keeps a new order at the top from shifting the next page.

**Routing chooses a shard. Replication supplies copies of that shard.** Promoting B’s replica after a primary failure changes B’s serving endpoint. Moving bucket 731 from B to D changes which rows B and D own. Those operations need different metadata and recovery procedures.

## 5. Real-world examples

**Verified product behavior.** MongoDB’s `mongos` caches placement metadata from config servers and uses it to route requests. A query with suitable shard-key predicates can target an individual shard or a subset. A query lacking usable routing information may require a broadcast. This is a production example of the distinction between locating a shard and locating a row within it. [MongoDB query routing](https://www.mongodb.com/docs/manual/core/sharded-cluster-query-router/)

**Verified product behavior.** PostgreSQL supports range, list, and hash table partitioning. Its documentation illustrates monthly range partitions and partition pruning. This explains why a time key can be excellent for retention and bounded scans even when the current month would be a poor unit for distributing writes across servers. [PostgreSQL partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)

**Illustrative flash sale.** The following numbers are design assumptions, not production benchmarks. Suppose 6,000 of the 12,000 creates/s use a shared `GUEST` customer ID. The other 6,000 distribute evenly across four shards. Under customer sharding, the guest shard receives approximately `6,000 + 6,000/4 = 7,500/s`. Its backlog grows by roughly **3,500 requests each second** at a capacity of 4,000/s. Moving the guest bucket to an empty shard still leaves that shard facing 6,000/s.

If guests genuinely have separate carts or buyer identities, assigning a stable identity to each can both distribute the writes and give guest history a meaningful owner. If those 6,000 writes belong to one genuine enterprise customer, changing the label conceals the design problem. That customer needs subdivision or more single-owner capacity. A popular *product* alone would cause neither customer-key hotspot when independent customers purchase it. Its inventory row is a separate potential bottleneck.

## 6. Implementation and pseudocode

This Java sketch assumes positive numeric customer IDs. The routing contract is SHA-256 over the eight-byte big-endian ID, take the first big-endian 32 bits, then select the low 12 bits. Fix the encoding, hash, and bucket count across languages and deployments. Publish test vectors before adding a second router implementation.

```java
record Owner(String shard, long epoch) {}
record Route(int bucket, String shard, long epoch, long mapVersion) {}

record ShardMap(long version, List<Owner> owners) {
    ShardMap {
        owners = List.copyOf(owners);
        if (owners.size() != 4096) {
            throw new IllegalArgumentException("Expected 4096 bucket owners");
        }
    }
}

final class OrderRouter {
    private final AtomicReference<ShardMap> current;

    OrderRouter(ShardMap initial) {
        current = new AtomicReference<>(initial);
    }

    void install(ShardMap next) {
        // The control plane supplies complete, validated snapshots.
        current.updateAndGet(old -> next.version() > old.version() ? next : old);
    }

    Route forCustomer(long customerId) {
        if (customerId <= 0) {
            throw new IllegalArgumentException("Expected a positive customer ID");
        }
        byte[] key = ByteBuffer.allocate(Long.BYTES).putLong(customerId).array();
        byte[] hash;
        try {
            hash = MessageDigest.getInstance("SHA-256").digest(key);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
        int bucket = ByteBuffer.wrap(hash).getInt() & 4095;
        ShardMap map = current.get();
        Owner owner = map.owners().get(bucket);
        return new Route(bucket, owner.shard(), owner.epoch(), map.version());
    }
}
```

An immutable snapshot lets concurrent requests each see one complete map. The **map version** orders configuration updates. The **bucket epoch** is a monotonically increasing ownership generation enforced by storage. Moving bucket 731 need not invalidate writes to the other 4,095 buckets.

In Spring Boot, choose the shard’s connection pool **before** opening the transaction. A transaction already bound to B’s connection cannot safely switch to D halfway through a retry. The write path can be implemented with a per-shard `TransactionTemplate`:

```text
route = router.forCustomer(authenticatedCustomerId)
begin transaction on route.shard's primary
    read the local guard row for route.bucket with a shared lock
    require state == ACTIVE and epoch == route.epoch
    insert order using a stable order ID and request idempotency key
    on duplicate request key, verify the payload and return the stored result
    on first insert, record an order-directory publication event in this transaction
commit
```

Ordinary writers can share the guard lock. The migration controller takes a conflicting exclusive lock to fence the bucket. Holding the shared lock through commit closes the race between “epoch checked” and “order written.” All mutation paths, including batch jobs, need the guard. On a stale-owner rejection, end the transaction, refresh the map and retry within the request deadline using the same idempotency key.

The directory event makes publication recoverable after an application crash. Its consumer should upsert the same `order_id → customer_id` mapping on replay. **This design has a visibility gap:** the order can commit before the directory entry appears. A checkout response can return a customer-qualified lookup for immediate use. If the ID-only endpoint must also work immediately, design for that contract up front, for example by issuing an opaque, authenticated identifier containing a stable routing bucket. A directory miss during publication lag is insufficient evidence for a definitive “order does not exist.”

## 7. Trade-offs and alternatives

| Design choice | What it buys | What it costs or when to avoid it |
|---|---|---|
| Customer-key sharding | Local histories, customer-scoped uniqueness, and transactions on orders belonging to one customer | ID-only lookup needs another route. A single customer can exceed shard capacity. |
| Order-key sharding | Direct support lookups and broadly distributed creates using a suitable hash | Customer history needs a maintained projection or scatter/gather. The projection adds writes and can lag. |
| Time ranges | Simple retention, archival, and time-window scans | One active range limits ingest. Hash subpartitions within each month distribute writes but make some reads touch multiple owners. |
| Split selected customers into stripes | A hot customer’s orders can use several owners. A stable rule such as `hash(order_id) mod 8` makes assignment repeatable. | History must merge up to eight ordered streams. Stripes need distinct physical placements to deliver extra capacity. |
| Keep one database with indexes and local partitions | Simple joins, transactions, and operational recovery | One primary still bounds write capacity. Prefer this while measured headroom and growth allow it. |

A local unique constraint protects the rows one database sees. With customer placement, `(customer_id, request_key)` can be enforced locally. Global uniqueness of a business reference supplied independently by two customers needs a different design, such as a dedicated ownership directory for that reference.

The earlier replication topics explain replica selection and stale reads. Shard keys determine which rows can share a local transaction, which becomes important for later topics on isolation and cross-shard transactions. A reporting query that needs every shard also inherits the latency of its slowest participating shard.

## 8. Edge cases, failure scenarios, and recovery

**Move one shard’s data from B to replacement D′.** D′ is a fresh shard group with its own primary and replica. Move B’s buckets as a set in this example. Keeping the virtual bucket IDs stable lets existing order IDs and directory entries survive the move.

| Time | Action | Correctness or recovery condition |
|---|---|---|
| 22:00 | Create D′ in staging mode. Take a consistent snapshot of B paired with change-log position `L0`. Start retaining changes from that boundary. | B serves traffic. The snapshot plus the subsequent committed changes must cover every row change exactly as a logical sequence. |
| 22:01–22:20 | Backfill snapshot rows into D′. Buffer change data capture (CDC), the stream of committed inserts, updates and deletes. | Copy orders, idempotency records, and required transactional metadata. Rate-limit copying to leave I/O for live requests. Keep staging side effects such as event publishing disabled. |
| 22:20 | Replay changes after `L0` in commit order. Persist the applied position atomically with each applied transaction. | Recover from that position on restart. Apply deletes as well as inserts. Finishing the snapshot before replay prevents an old copied row from overwriting a newer update. |
| 22:24 | Validate bucket counts and content checksums at matched positions. Compare representative lookup and history results. | A count alone misses a wrong price or status. Prevalidate the bulk of the data and track subsequent changes for the final check. |
| 22:25:00 | Fence B. Acquire exclusive ownership guards in a fixed order, wait for admitted writes to finish, then durably close admission on B. Record final committed boundary `Lf`. | A stale router reaching B now receives a retryable rejection. No customer write can commit on B after the boundary. |
| 22:25:01 onward | Wait for D′ to apply through `Lf`. Validate the final changes. Durably authorize D′ at the next epoch, enable it, then publish the new map. | Permit exactly one active owner. A short write pause is acceptable for this design. Keep B fenced across restart or failover. |
| After cutover | Refresh stale routers, verify errors and latency, enable the designated event publisher with its replay protection, and retain B temporarily for investigation. | Strict reads must honor ownership as well. An old B replica could otherwise return frozen history after D′ accepts new orders. |

The controller needs a durable, single-authority migration record so a restarted or competing controller can determine which transition committed. If validation fails **before D′ accepts writes**, keep D′ closed and resume B under an appropriately published fresh epoch. If it fails **after D′ accepts writes**, B is stale. Recover on D′ or reverse-capture D′’s changes and perform another validated, fenced cutover.

Three failure calculations help size this procedure:

- **Old request in flight.** At `22:24:59.990`, a writer holds B’s guard. The fence waits. If that writer commits, its change is included through `Lf`. A writer arriving after closure fails the guard. Checking an epoch only in Spring memory would leave an unchecked database commit in this timeline.
- **Change retention runs out.** At 20 MB/s of retained log, a 30-minute copy needs roughly **36 GB**, before overhead and safety margin. Losing part of the required log invalidates the migration boundary. Restart from a fresh consistent snapshot.
- **The destination cannot catch up.** With a backlog of 6 million changes, arrival rate of 10,000/s and apply rate of 15,000/s, catch-up takes about **20 minutes**. At 9,000/s apply capacity the backlog grows. Increase apply throughput or reduce incoming load before planning a brief cutover.

## 9. Senior system design interview questions

**Q1. “Ninety percent of requests fetch by order ID. Which shard key would you choose?”**  
Start with hashed `order_id` as the candidate. Then quantify the other 10%. If history runs at 2,000 queries/s and broadcasts to 32 shards, it generates 64,000 shard requests/s before retries. Compare that cost with maintaining a customer projection, or placing by customer and adding a directory lookup to each ID read.

**Follow-up — “How would you paginate a distributed history?”**  
Order every participating stream by `(created_at, order_id)` descending. Request up to one page per stream beyond the last global cursor, merge in that same order, and return the top page. Define separately whether pagination needs a stable snapshot across requests. A cursor alone does not freeze concurrent changes.

**Q2. “Why didn’t doubling the shard count fix the flash sale?”**  
Measure per-key write rate and actual ownership. With 6,000 writes/s for one customer key and 4,000/s capacity per shard, no placement of that indivisible key can meet demand. Splitting independent guest identities or striping a genuine hot customer changes the unit of placement.

**Follow-up — “Would adding a replica help?”**  
It can spread eligible reads. All 6,000 creates still require the single primary responsible for that customer in this design.

**Q3. “Your CDC dashboard says lag is zero. Can you cut over?”**  
Zero lag is an observation. Another write can commit immediately afterward. Fence the source, identify the final committed position, verify the destination has applied through that position, validate data, and only then transfer write ownership.

**Follow-up — “What if the controller dies after activating D′ and before publishing the map?”**  
Old routers may temporarily reach fenced B and fail. The recovering controller reads the durable transfer state, confirms D′ owns the new epoch, and finishes map publication. Reopening B could create two writers.

**Practical exercise.** Eight shards each sustain 3,000 writes/s. One customer generates 8,000 writes/s and other customers generate 8,000/s spread evenly. How many independently placed stripes does the hot customer need? What happens to history reads?

**Worked answer.** Background traffic consumes about 1,000/s per shard. Four equal hot stripes add 2,000/s each on four different shards, bringing each to its limit. **Four is the arithmetic minimum and gives zero headroom.** Eight well-balanced stripes on different shards bring each to roughly 2,000/s total. Customer history must merge eight streams. Check actual stripe balance and placement, then load-test the merged read path and the busiest shard.

## 10. Key takeaways and revision notes

- Write down the fields present at each API entry point. An index can accelerate a query only after the service locates the databases that could answer it.
- Evaluate the busiest key, busiest bucket, and busiest physical shard using peak traffic. Row counts and average requests per second obscure different kinds of skew.
- Virtual buckets make placement movable. A single hot key remains indivisible until its placement rule changes.
- A safe move needs a snapshot boundary, complete change capture, validation at a common position, and storage-enforced ownership during cutover.

**Self-check**

1. With customer sharding, which request can skip the order directory? **Customer history**, because the request already carries the shard key.
2. Why keep bucket 731 stable when replacing B? **Only its owner mapping needs to change.** Routers can still derive the same bucket from the same customer.
3. Which fact makes it safe to activate D′ for writes? **B is durably fenced and D′ has applied and validated all committed changes through B’s final boundary.**

**Next · Topic 05/25 — Consistent hashing.** This lesson used fixed virtual buckets and an explicit ownership map. The next topic examines how key placement changes when servers join or leave, and how much data must move.
