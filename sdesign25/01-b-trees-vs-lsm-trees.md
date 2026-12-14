# SDesign25 · Topic 01/25 · B-trees vs LSM trees

**Module 1 — Data and Storage**  

**In one minute:** B+ trees organize records into pages for efficient lookups and ordered scans. LSM trees batch writes and merge sorted runs, trading some read and compaction cost for a different write path.

## 1. What it is

Order `1042` changes from `CREATED` to `PAID`. A customer immediately refreshes the order page. Where should the database put the update so the next read finds `PAID`, even if the service restarts?

A **B-tree** organizes keys into a shallow, balanced tree of storage pages. Database discussions commonly use “B-tree” to include the **B+ tree** variant, which we’ll use here. Its internal pages direct searches, and its leaf pages hold the indexed entries in key order. In a typical page-oriented implementation, updating an existing order means finding its leaf and changing the buffered page.

A **log-structured merge tree**, or **LSM tree**, accepts changes into an in-memory structure and periodically writes sorted files. An update can live in a newer file while an older file still contains the previous value. Reads resolve the versions, and a background process called **compaction** merges files and removes obsolete entries when safe.

Both support exact lookups and ordered scans. The design choice is **when to pay for keeping data easy to read**. A B+ tree maintains one navigable page structure as writes arrive. An LSM keeps each batch sorted and pays additional costs to reconcile batches during reads and compaction.

## 2. Why it is needed

Consider three requests to a Spring order service.

| Request | What storage must do |
|---|---|
| `GET /orders/1042` | Find one order among millions. |
| `GET /customers/7/orders?limit=50` | Seek to one customer and return the newest 50 orders in a stable order. |
| `POST /orders/1042/pay` | Persist a legal state transition and prevent two callers from applying it twice. |

The first two requests need different key orders. An index on `order_id` serves the first. An index on `(customer_id, created_at, order_id)` groups a customer’s orders by time and breaks timestamp ties. Either storage design can maintain both indexes. Each additional index consumes space and adds work to mutations affecting it.

The third request adds two independent requirements. **Durability** determines which failures an acknowledged write survives. **Concurrency control** determines which competing writers may succeed. Choosing a tree alone settles neither question.

## 3. First-principles understanding

Start with a file containing one record per order. Appending `1042,PAID` is cheap. To retrieve the current state, a reader can search backward until it finds `1042`. A missing order forces a scan of the entire file. Sorting the file solves lookup and range-scan problems, but inserting a key near the beginning of one packed file can require moving almost everything after it.

Two observations lead to the two designs.

1. **Storage transfers blocks.** A **page** is a fixed-size unit the engine can cache and read or write together. Put many routing keys in a page and one read can choose among hundreds of children. Leave room in leaf pages and most inserts disturb only one leaf. This leads to the B+ tree.
2. **A batch can be sorted once and written sequentially.** Accept updates in memory, log them for recovery, then write a sorted batch as a new file. Merging two sorted files takes a forward pass over their entries. This leads to the LSM tree. The difficulty moves to bounding how many files accumulate.

**Why a B+ tree stays shallow.** Assume 100 million orders, 100 records per leaf, and an average **fanout** of 200 children per internal page. That gives approximately one million leaves, 5,000 parent pages, 25 pages above them, and one root. A lookup visits four pages. If the upper three levels are cached, only the leaf may need a device read. At an illustrative 16 KiB per page, caching those 5,026 internal pages costs about 79 MiB. Actual occupancy, key width, row size, and cache pressure determine the result.

**Why LSM batching helps.** Suppose 100,000 updates arrive for scattered keys, all represented in one memory batch. The flush can write those entries in key order without seeking to 100,000 existing leaf locations. The eventual cost depends on how many bytes compaction rewrites and whether the device can sustain that work alongside foreground reads.

## 4. Internal working and request flow

### B+ tree

This example uses the first key of the right child as its separator. Leaf arrows show logical scan order. Adjacent leaves may occupy different places on the device.

```text
                        root [1040 | 1080]
                       /         |         \
                    <1040    1040..1079    >=1080
                      |          |            |
                    leaf A --> leaf B ----> leaf C
                               1040 CREATED
                               1042 CREATED
                               1075 SHIPPED
```

1. **Read.** For `GET /orders/1042`, compare `1042` with the root separators, follow the middle pointer, then search leaf B. A clustered primary index stores the row at the leaf. A secondary index may instead yield a key used for a second lookup.
2. **Update.** For a conditional payment transition, the database coordinates competing writers, locates `1042`, checks the condition, and updates the buffered row. A modified page waiting to reach storage is a **dirty page**.
3. **Make the commit durable.** In a write-ahead logging design, recovery information must reach durable storage before the corresponding dirty data page is persisted. Under synchronous durable commit, the required commit log records are durable before success is returned. The engine can flush the leaf later and combine several modifications in one page write.
4. **Insert into a full leaf.** Suppose `1050` arrives and leaf B is full. The engine allocates a second leaf, redistributes entries, repairs the leaf links, and installs a separator in the parent. A full parent can split too. A root split adds a level while preserving equal leaf depth.
5. **Scan.** Seek once to the first matching key and walk the leaves until the range ends. For the customer endpoint, do this in the customer-time index. Walking the primary index sorted by `order_id` would visit unrelated customers.

### LSM tree

```text
payment update
      |
      +--> write-ahead log (WAL)       recovery after a crash
      |
      +--> active sorted memtable      1042 @82 PAID
                  |
             freeze and flush
                  v
           new sorted file             1042 @82 PAID
                  |
             compaction merges         1042 @57 CREATED   (older file)
                  v
           replacement sorted file     1042 @82 PAID      (if @57 can be dropped)
```

1. **Write.** The engine assigns an ordering identifier such as sequence `82`, records the update in the WAL, and installs it in the **memtable**, its searchable in-memory write buffer. Publication to readers and acknowledgement follow the engine’s visibility and durability rules. Synchronous writes can share a log sync through **group commit**.
2. **Flush.** When the memtable fills, the engine freezes it, directs new writes to another memtable, and writes the frozen one as an immutable **sorted string table** or **SSTable**. Readers can still consult the frozen memtable during this handoff.
3. **Find one order.** Search visible memory and candidate files for the newest version visible to this read. File key ranges skip irrelevant files. A **Bloom filter** can rule out a key’s presence in a file. A positive answer means “possibly present,” so the engine still checks the file’s index and data block. A snapshot taken at sequence `70` must see `CREATED@57` even if `PAID@82` exists.
4. **Scan a range.** Open iterators over the relevant sorted sources and merge them in key order. When several sources contain the same key, emit the newest visible value once. A visible deletion marker suppresses the key. A range scan can therefore inspect substantially more entries than it returns.
5. **Compact.** Merge selected files, write complete replacement files, then durably publish the new live-file set through engine metadata, often called a **manifest**. Retire old files after readers release them. A flushed WAL segment can be retired once every update depending on it has another durable recovery path.

## 5. Real-world examples

**Verified — MySQL InnoDB.** InnoDB documents B-tree indexes for ordinary indexes, with index records stored in leaf pages. Its default index page size is 16 KiB. Its documentation also describes how ordered and random insertions affect page occupancy. This makes insert-key distribution a concrete benchmark variable for an order table. [MySQL 8.4 — The Physical Structure of an InnoDB Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html)

**Verified — RocksDB.** RocksDB is an embedded key-value engine that supports point lookups and range scans. Its architecture includes memtables, a WAL, sorted files, and configurable compaction. An application embedding it must decide how requests reach the process that owns the data and how that deployment recovers from loss of a machine. [RocksDB architecture overview](https://github.com/meta/rocksdb/wiki/RocksDB-Overview)

**Illustrative design choice.** For our order service, I would start with InnoDB for the authoritative order record. The service needs conditional updates, transactional index maintenance, and a customer-facing listing. For a separate, rebuildable order-search projection receiving a sustained stream of updates, I would benchmark an LSM engine. These are proposed designs. The workload figures below are teaching assumptions, not measurements from either product.

## 6. Implementation and pseudocode

The customer listing needs a deterministic tie-breaker, and the payment operation needs a condition the database can evaluate atomically.

```sql
CREATE TABLE orders (
    order_id     BIGINT PRIMARY KEY,
    customer_id  BIGINT NOT NULL,
    created_at   DATETIME(6) NOT NULL,
    status       VARCHAR(16) NOT NULL,
    version      BIGINT NOT NULL DEFAULT 0,
    INDEX orders_by_customer (customer_id, created_at, order_id)
) ENGINE=InnoDB;

SELECT order_id, created_at, status
FROM orders
WHERE customer_id = ?
ORDER BY created_at DESC, order_id DESC
LIMIT 50;
```

The engine can search the customer index from the newest matching end. Because `status` is absent from that index, returning it can require primary-key lookups. Adding `status` to cover the query could avoid those lookups, but then every status change would update that index too. Measure the listing and payment traffic before widening it. For subsequent pages, pass the last `(created_at, order_id)` as a cursor and request tuples strictly below it for the same customer.

```java
@Service
class OrderService {
    private final JdbcTemplate jdbc;

    OrderService(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Transactional
    public void markPaid(long orderId, long expectedVersion) {
        int changed = jdbc.update("""
            UPDATE orders
               SET status = 'PAID', version = version + 1
             WHERE order_id = ?
               AND status = 'CREATED'
               AND version = ?
            """, orderId, expectedVersion);

        if (changed != 1) {
            throw new OrderTransitionRejected(orderId); // application exception
        }
    }
}
```

If two service instances submit version `7`, the first successful update advances it to `8`. A competing update cannot also commit the `7 → 8` transition. Depending on concurrency and isolation, the loser may see zero affected rows or a database concurrency error. The service should distinguish a rejected business transition from a retryable transaction error. Zero rows alone cannot distinguish a missing order from a stale version or the wrong status.

This method records a local change. If the endpoint also calls a payment provider, a database transaction cannot undo a remote charge. A stable payment-operation ID lets the provider recognize a retry after a lost response. Keeping that identity is a separate requirement from locating the row efficiently.

**Equivalent LSM-backed repository pseudocode.** Assume the engine exposes transactions with conflict detection, bytewise key ordering, and synchronous durable commits. These are explicit API requirements for this sketch.

```text
createOrder(order):
    begin transaction
    primary = encode("order", order.id)
    require readForUpdate(primary) is absent
    put(primary, serialize(order))
    put(encode("customerOrder", order.customerId,
               order.createdAtMicros, order.id), emptyValue)
    commitDurably()

markPaid(id, expectedVersion):
    begin transaction
    key = encode("order", id)
    order = readForUpdate(key)
    require order exists and order.status == CREATED
    require order.version == expectedVersion
    put(key, serialize(order with status PAID and version expectedVersion + 1))
    commitDurably()
```

`readForUpdate` must lock the key or register a conflict that is validated at commit, including for an absent key during creation. An atomic write batch alone cannot validate an earlier read. Store both creation entries in one transaction so a crash cannot leave an order missing from its customer listing. Because the listing key excludes status, `markPaid` touches only the primary entry. A reader needing one consistent view across the index scan and primary lookups should use the same snapshot for both.

For the composite key, encode nonnegative IDs and timestamps as fixed-width big-endian integers with unambiguous field boundaries. That preserves numeric order under bytewise comparison. Plain decimal strings would sort `"10"` before `"2"`. A reverse scan over the customer prefix can then serve the same newest-first query as the SQL index.

## 7. Trade-offs and alternatives

| Decision factor | Page-oriented B+ tree | LSM tree |
|---|---|---|
| Cold point lookup | One root-to-leaf path per index traversal. | May consult several sorted sources. Filters and cached index blocks reduce device reads. |
| Ordered scan | Seek, then traverse leaves. Fetching rows through a secondary index can add scattered reads. | Merge overlapping iterators and suppress old versions. A well-compacted range can scan efficiently. |
| Scattered writes | Many dirty leaves can stress the cache. Repeated changes to cached leaves can coalesce. | Sorted flushes batch scattered keys. Later compaction consumes bandwidth. |
| Space | Partly filled pages, splits, and retained transaction history consume space. | Old versions, deletion markers, and temporary compaction output consume space. |
| Latency spikes | Splits, contention on hot leaves, dirty-page flushing, or log sync. | Log sync, flush queues, compaction contention, or write stalls. |

Three measurements make the comparison concrete. **Read amplification** is the extra work to serve a logical read, such as blocks examined per lookup. **Write amplification** is physical bytes written per logical byte accepted. **Space amplification** is storage occupied divided by live logical data. State whether your measurements include WAL, secondary indexes, compression, and temporary files. Otherwise two accurate numbers can describe different costs.

**When to choose something else.** For equality-only access, a hash index may suffice, although it cannot directly produce customer orders in chronological order. For an immutable archive read mostly by wide analytical scans, partitioned columnar files may fit better than either transactional layout. Within LSM designs, **leveled compaction** generally spends more rewrite work to bound overlap. **Tiered compaction** generally allows more sorted runs to coexist, trading additional read and space costs for fewer merges during ingestion.

**Curriculum connections.** A shard key chooses the machine that owns an order. The local index then finds the order on that machine. Isolation determines which concurrent versions a transaction may observe. Replication determines where else the committed history exists. Each decision answers a different part of the original `GET /orders/1042` question.

## 8. Edge cases and failure scenarios

| Timeline | Consequence and recovery |
|---|---|
| **Crash after acknowledgement.** At `t0`, the transaction commits durably. At `t1`, the service replies. At `t2`, power fails before the dirty leaf or memtable is flushed. | With correctly implemented synchronous logging and storage that honors flushes, recovery uses durable log records to restore committed state. An LSM can reconstruct unflushed memory updates, and a page engine can redo needed changes. With asynchronous logging, an acknowledged update can fall inside the loss window. |
| **Delete meets an old file.** At sequence `57`, an SSTable contains order `1042`. At `90`, a newer file contains a deletion marker, or **tombstone**. At `100`, compaction processes only the newer file. | Dropping the marker while an older value remains reachable can resurrect the order. Keep it until the engine can prove no older value can reappear and no permitted snapshot needs the old history. Long-lived snapshots can delay reclamation. |
| **Crash during compaction.** Replacement file C is complete, but the manifest still names A and B. | Recovery follows the durable manifest and uses A and B. Once the new file set is durably published, recovery can use C. The engine must retain the inputs through publication and clean up orphan files safely. Budget disk space for inputs and outputs to coexist. |
| **One leaf gets hot.** A burst of increasing order IDs targets the rightmost B+ tree leaf. | Ordered inserts give good locality, yet concurrent writers may contend on that leaf. Measure page-latch waits separately from transaction lock waits. A latch protects an in-memory structure briefly. A transaction lock protects logical data across an operation. Randomizing IDs may spread latch traffic while increasing cache misses and splits. |
| **Commit succeeds, reply disappears.** Caller A commits `PAID@8`, times out, then retries with expected version `7`. | The version guard rejects the stale attempt. To tell “my first request succeeded” from “someone else paid,” atomically retain the operation ID and its outcome and return that outcome for a matching retry. |

**A sustained-load calculation.** Suppose the service accepts 20,000 logical updates/s at 500 bytes each, or **10 MB/s** in decimal units. A measured LSM writes 8 bytes of SSTable data per logical byte across flush and compaction, plus 1 byte of WAL. Required device write throughput averages **90 MB/s**. If only 70 MB/s is available after other traffic, the system accumulates roughly **20 MB/s of unfinished physical write work**, or **36 GB over 30 minutes**, assuming steady amplification. That is a work estimate. Pending input-file bytes can differ because a pending byte may need multiple rewrites.

A short benchmark can look excellent while debt grows. Run through several compaction cycles on a dataset larger than cache. Track pending compaction work, file counts, disk headroom, stall time, and p99 read and commit latency. Recovery requires enough spare bandwidth to drain accumulated work. For the B+ tree candidate, run the same workload and track dirty pages, page reads, splits, log-sync latency, and the same endpoint percentiles.

## 9. Senior interview questions and practical exercise

**Q1. “We are 90% writes. Which engine do you choose?”**  
**Model answer.** Ask where the writes land, how large they are, what durability is required, and which reads have latency targets. Ten million updates to a small cached set of orders behave differently from ten million inserts across a cold keyspace. An LSM is a candidate for sustained scattered writes if compaction can keep up. Benchmark the actual secondary indexes and replay the customer listing concurrently.  
**Follow-up — What result would reverse your choice?** If the LSM meets mean throughput while pending compaction grows or customer-listing p99 misses its target at steady state, the throughput figure does not establish feasibility.

**Q2. “An LSM has eight candidate files. Does a missing-key lookup require eight data-block reads?”**  
**Model answer.** Suppose every file excludes the key, all filters are cached, and each filter has a 1% false-positive probability. The expected number of false-positive files is `8 × 0.01 = 0.08` per lookup. That estimates candidate file probes after filtering. Actual device reads depend on block caching and index layout.  
**Follow-up — What if an old version actually exists in four files?** Those files can be genuine filter positives. The engine still needs sequence visibility and tombstone rules. A Bloom filter knows membership, not which version the reader should see.

**Q3. “Order-by-ID is fast, but listing a customer’s latest 50 orders is slow. Should we switch engines?”**  
**Model answer.** Inspect the access path first. If storage is ordered only by order ID, either engine may inspect unrelated records. Add the customer-time index, use a stable tie-breaker, and measure how many entries and primary rows are read to produce 50 results.  
**Follow-up — Would you copy the order status into the index?** If listing reads dominate, covering the query may save enough primary lookups to justify it. If status changes frequently, measure the added write work and maintain both copies atomically.

**Practical exercise.** Size and test a single-node order projection. Assume 30,000 updates/s, 400 logical bytes per update, measured SSTable write amplification of 6×, WAL writes of 1×, and an 80 MB/s device write budget. The endpoint target is p99 below 30 ms for the latest 50 orders. Decide whether the proposed setup has enough capacity and specify a test that could invalidate your assumptions.

**Worked answer.** Logical input is `30,000 × 400 = 12 MB/s`. Estimated writes are `12 × (6 + 1) = 84 MB/s`, already 4 MB/s above budget. The modeled ceiling is about `80,000,000 / (400 × 7) ≈ 28,600 updates/s` before reserving headroom. To test the model, preload realistic data, include the customer index, mix hot and cold customers, request listings during ingestion, and measure actual device bytes per committed logical byte. Run through compaction and a restart. A passing result requires bounded backlog, correct recovered orders, and listing p99 below 30 ms under sustained load. Write-bandwidth arithmetic alone cannot establish the latency target.

## 10. Key takeaways and revision notes

- **B+ tree lookup:** follow separator keys to a leaf. A high fanout and cached upper levels explain why a large index can need only one cold page read.
- **LSM lookup:** find the newest visible version across memory and sorted files. Filters prune candidates, while compaction bounds future search work.
- **Both support ordered reads.** The key layout determines whether the engine can seek directly to one customer’s newest orders.
- **Both can acknowledge before final data placement.** A durable recovery path makes that safe. Transactions and conditional updates protect the order-state invariant.
- **Choose with steady-state evidence.** Measure amplification, background backlog, recovery behavior, and foreground tail latency using the same workload and durability settings.

**Quick self-check**

1. A snapshot at sequence `70` encounters `PAID@82` and `CREATED@57`. What should it return? **`CREATED@57`, the newest version visible at 70.**
2. A four-level B+ tree has all internal pages cached. How many device reads might a cold primary lookup need? **One leaf read, assuming the row fits there.**
3. Why is `(created_at, customer_id, order_id)` a poor fit for one customer’s newest orders? **Time is the leading field, so one customer’s entries can be interleaved with every other customer’s entries.**
4. Which metric exposes an LSM that accepts today’s traffic by deferring too much work? **A sustained rise in pending compaction work under steady input, even while foreground writes remain fast.**

**Next topic — 02/25 · Replication.** The order is now durable on one machine. The next design question is when another machine receives it, when that copy may serve reads, and what an acknowledgement means if the first machine fails.
