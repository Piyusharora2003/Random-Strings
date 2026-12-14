# SDesign25 · Topic 06/25 · Isolation levels

**Module:** Consistency

**In one minute:** Isolation decides what concurrent database transactions can observe and which combinations of changes can commit. Use a conditional SQL update for a rule confined to one row. For a rule spanning multiple rows or a predicate, consider a constraint, a shared guard lock, or Serializable with bounded whole-transaction retries.

## 1. What it is

A transaction groups database operations into one unit of work. **Atomicity** asks whether a transaction's changes commit together. **Isolation** asks what happens when transactions overlap. You can have two perfectly atomic transactions whose combined effect violates a business rule.

**Serializable** means that successfully committed transactions behave as if they ran one at a time in some order. They need not actually run sequentially. A database may reject one transaction to prevent an impossible result.

## 2. Why it is needed

Picture a Spring Boot checkout service with four application instances and one database primary. Two requests arrive for the last unit of stock. Each reads `available = 1`, decides to accept, then writes a value calculated in Java. Both can save `available = 0` and create an order. The final counter looks valid; the two orders are not.

Neither adding application instances nor putting a Java `synchronized` block around one instance fixes a shared database invariant. Put the rule where all writers must honor it.

## 3. First principles: start with the rule

Write down the invariant before choosing an isolation level:

- **One row:** An inventory row must never sell more units than it has.
- **A set of rows:** A dispatch region must keep at least one active fulfillment worker. Two transactions can update different workers and still violate that rule together.
- **A predicate:** No two reservations for the same loading bay may have overlapping time ranges. Checking only currently existing rows misses a competing insert.

Four terms help describe the failure:

| Phenomenon | What changes during the transaction? |
|---|---|
| Dirty read | You read a change that the writer has not committed and could roll back. |
| Nonrepeatable read | Reading the same row twice reveals a concurrent committed change. |
| Phantom read | Running the same predicate twice returns a different set of rows after a concurrent commit. |
| Serialization anomaly | The combined committed outcome cannot be explained by any serial order. Write skew is an example. |

A stable view is useful, but it is not the same as coordinated decision-making. Two stable views can both show that a decision is safe in isolation.

## 4. How PostgreSQL makes visibility and writes work

PostgreSQL uses **multiversion concurrency control (MVCC)**: it can keep old and new row versions, and a snapshot determines which versions a query can see. Plain snapshot reads and row-changing statements do not behave identically.

```text
Read Committed, two plain SELECTs in T1:

T1  SELECT status -> CREATED                 SELECT status -> PAID
T2                        UPDATE -> PAID; COMMIT
    snapshot A                              snapshot B
```

| PostgreSQL level | View for ordinary reads | What to watch for |
|---|---|---|
| Read Uncommitted | Same behavior as Read Committed | PostgreSQL does not expose dirty reads at this setting. |
| Read Committed (default) | New snapshot per statement | A read/check/write sequence across statements can race. |
| Repeatable Read | Stable snapshot from the first non-transaction-control statement; own writes remain visible | PostgreSQL prevents phantom reads here, but write skew across different rows is possible. A concurrent update of a target row can also cause a serialization failure. |
| Serializable | Stable snapshot plus checks for dependency patterns that could make the committed outcome nonserializable | Must be ready to retry a transaction rejected with SQLSTATE `40001`. |

For a Read Committed `UPDATE` that finds a row already being changed, PostgreSQL can wait for the writer. If that writer commits, the second updater rechecks its `WHERE` condition against the updated row version. That detail is why a conditional decrement differs from saving a stale Java-calculated value. These are PostgreSQL behaviors, not promises about every SQL engine. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

## 5. Worked examples: inventory and dispatch

**Illustrative checkout scenario.** Both requests try the same conditional decrement. One acquires the inventory row and takes the stock from 1 to 0. The other waits; after the first commit, its condition no longer matches. Exactly one request gets a successful decrement.

**Illustrative dispatch scenario.** A and B are both active. Each wishes to go inactive, but only if another worker remains active.

```text
               T1                        T2
Read           active A and B            active A and B
Decision       B can cover for A         A can cover for B
Write          set A inactive            set B inactive
Outcome        both can commit at PostgreSQL Repeatable Read
               if both snapshots preceded the writes
```

That is **write skew**. The writes touch different rows, so a same-row conflict does not save the invariant. Under Serializable, with all transactions that affect this invariant following the same protocol, this pair cannot both commit from those observations. After a retry, the losing transaction sees the new count and keeps its worker active. [PostgreSQL Serializable behavior](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-SERIALIZABLE)

## 6. Implementation in a Java/Spring Boot order service

For inventory, start with one atomic statement, then insert the order in the **same transaction**. Assume `sku` is unique, inventory is non-null, and quantity has been validated as positive.

```sql
UPDATE inventory
SET available = available - :qty
WHERE sku = :sku AND available >= :qty;
```

```java
// JdbcClient and repository use the same transaction-managed database.
@Transactional
public OrderId placeOrder(String sku, int qty) {
    if (qty <= 0) throw new IllegalArgumentException("Positive quantity required");
    int changed = jdbc.sql("""
        UPDATE inventory SET available = available - :qty
        WHERE sku = :sku AND available >= :qty
        """)
        .param("qty", qty)
        .param("sku", sku)
        .update();

    if (changed == 0) throw new StockUnavailable(); // unchecked
    return orders.insert(sku, qty);
}
```

If the insert fails and the transaction rolls back, the decrement rolls back too. Zero updated rows means the SKU did not meet the predicate; distinguish absent SKU from insufficient stock only if your API needs to. A database check such as `CHECK (available >= 0)` is useful defense in depth, but it cannot count orders stored elsewhere.

For the dispatch invariant, a Serializable implementation can take this shape:

```text
retry outside the transaction, within a request deadline:
  open NEW physical transaction at SERIALIZABLE
  read active workers for the region
  if this worker is active and count > 1:
      set this worker inactive
  commit
  return result
on SQLSTATE 40001 (including at commit):
  roll back; back off briefly with jitter; retry the entire decision
```

In Spring, put the transactional method on a separate bean invoked through its proxy, or manage each attempt with a transaction template. Keep the retry loop outside it. The default `REQUIRED` propagation joins an existing physical transaction, so an inner annotation normally cannot upgrade an outer Read Committed transaction. Start the attempt at a real transaction boundary; do not reach for `REQUIRES_NEW` without understanding its independent commit and extra connection usage. Catch the translated exception and inspect the underlying SQLSTATE rather than retrying every exception. [Spring transaction propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)

Keep payments and emails outside a retriable transaction. If the service needs to publish an event, insert an outbox record with the data and dispatch it separately with deduplication. Protect client retries with a stable idempotency key and a database uniqueness constraint.

## 7. Trade-offs and alternatives

| Option | Prefer it when | What you pay |
|---|---|---|
| Conditional SQL or a database constraint | A single statement or a native constraint can express the invariant | Limited to what the statement or constraint actually guards |
| Optimistic version check | Concurrent edits to the same entity are infrequent | Conflicts cause retries; checking versions on separate rows does not prevent write skew |
| Common guard row with `FOR UPDATE` | You have a stable, shared guard such as one row per region | Contention per guard; all writers must lock it before checking, including inserts that affect the rule |
| Serializable | Decisions depend on multiple rows or searches and a simple constraint or guard is impractical | Some work is discarded; retries and tail latency require a budget |

Do not lock only the rows currently returned by a query and assume that prevents a new matching row from appearing. For the loading bay example, a PostgreSQL exclusion constraint can express nonoverlap directly when the data model supports it. [PostgreSQL exclusion constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION)

A transaction's isolation on one database does not make a read replica current, protect a cross-shard write, or roll back a payment sent to another service. Those are separate architectural boundaries.

## 8. Edge cases, failure timelines, and scaling

- **Commit-time retry:** T1 completes its last SQL statement; T2 commits; T1's commit reports `40001`. Nothing in T1 survived. A retry that starts at the failed update skips the read and can reuse the wrong decision. Start again with a fresh snapshot.
- **Deadlock:** T1 locks SKU A then requests B; T2 locks B then requests A. PostgreSQL can abort a participant (`40P01`). Acquire related locks in a stable order, keep transactions short, and apply bounded whole-transaction retries when the operation safely supports them. [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)
- **Unknown commit outcome:** A connection drops just after commit is sent. A lost response does not prove rollback. A repeated request with the same idempotency key must reconcile against the persisted result instead of blindly decrementing stock again.
- **Hot row:** If a single SKU lock is held for 20 ms on average, that serialized row has an illustrative ceiling near 50 lock-holding operations per second before additional overhead. Four app replicas still share that ceiling. Measure lock waits, retries, connection pool queueing, successful operations per second, and p99 response time. Redesign ownership or partition the invariant only if you can show that the new design remains correct.

## 9. Senior interview questions and practical exercise

1. **Why not make every endpoint Serializable?** First express simple invariants with atomic SQL and constraints. Use the stronger isolation where decisions depend on an interleaving you cannot otherwise guard. Measure conflicts and ensure callers can retry.
2. **Will Repeatable Read fix the dispatch problem?** Not in PostgreSQL. It stabilizes each worker's view, but the disjoint row updates can still commit. Use Serializable, a shared lock protocol, or a data model that puts the invariant behind one atomic write.
3. **Can I avoid stale reads by using Serializable on a replica?** No. Isolation governs visibility within the database handling your transaction; it does not guarantee that the database already contains the required write. Use the read-after-write techniques from Lesson 03.
4. **What if two independent services update this rule?** Enforce the invariant in a shared transactional boundary or build a coordination protocol. An annotation in one service is not a contract the other service automatically follows.

**Exercise:** Open two PostgreSQL sessions against a disposable database. Create an inventory row with `available = 1`. Begin Read Committed in both, run the conditional decrement in session A, then submit it in B before committing A. Expect B to wait, then return `UPDATE 0` when A commits. Repeat with A rolling back; this time B should succeed. Next, create two active worker rows, take the count in both sessions **before** either writes, and update different workers. Run once at Repeatable Read, then reset both rows and run at Serializable. Assert the final invariant and allow a Serializable error during a statement or at commit. In a Java integration test, use two real database connections and barriers around the reads, not sleeps or a mock JDBC repository.

## 10. Revising the decision

- Atomic commit is not the same as safe concurrency.
- Write down the invariant and identify every code path that can affect it.
- A single-row condition, an explicit shared guard, and Serializable solve different shapes of problem.
- Retry the decision, not a fragment of the SQL, and make external effects safe against replay.

**Self-check:** Can both transactions see a consistent snapshot and still break a rule? **Yes: write skew.** Does Serializable eliminate the need for idempotency after an unknown commit result? **No.** What does a one-row conditional decrement returning zero tell you? **No row satisfied the update at execution time; it does not distinguish every possible cause.**

**Next · Topic 07/25 — Quorums.** Isolation decides which overlapping transactions can commit. Quorums ask how many replicas need to participate in a read or write, and what that can actually guarantee.
