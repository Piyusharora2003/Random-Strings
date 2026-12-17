# 15/25: Fencing tokens

Module: Failure Handling

**In one minute:** A lease helps choose an owner, but it cannot stop an old owner from sending a late write. Give each ownership grant an increasing token and make the **resource that applies the write** check that token atomically. Once a newer epoch is installed at that resource, older commands must fail even if they look otherwise valid.

## 1. What it is

A **fencing token** represents an ownership generation, or epoch. For an exclusively owned resource, successive owners might receive 41, 42 and 43. The storage system remembers which generation it accepts and rejects operations from older generations.

A lease answers who is supposed to act. A fence answers whose actions the resource will accept. A random lock ID can identify a holder, but random IDs by themselves cannot tell a resource which grant is newer. A fence is also not an authentication credential: legitimate worker identity and the right to install a grant still need to be checked.

## 2. Why it is needed

A Spring Boot worker processes a shipping manifest for an order batch. Worker A obtains a lease, builds a manifest, and pauses before publishing it. Its lease expires and B takes over. B publishes the correct manifest. If A wakes and uploads its outdated copy using the same destination, the most recent HTTP request could overwrite good data with stale data.

Even checking the lease immediately before sending doesn't solve this. A pause can happen between check and send, or the network can delay a request that already left. This is a race between checking a condition and using it. A check at the point of mutation closes that race.

## 3. First principles: Who can enforce an invariant?

Assume a paused process may resume after any delay, packets can arrive out of order, and the resource persists state across restarts. Don't base correctness on Java threads waking on time. Instead, reason about the **order of accepted operations at the resource**:

- Each grant has a newer number than the previous one in the same scope; ordering is tied to authoritative grant creation, not a client timestamp.
- A resource records its accepted epoch durably and updates it monotonically.
- Installing a fence and applying a protected mutation must serialize against each other. If installation wins, the old mutation fails; if an old write wins first, the new owner must account for that state.
- Every relevant writer must pass through the gate. One unguarded update path invalidates the guarantee.

Tokens are usually scoped by resource or partition. Token 42 for one batch need not mean anything for another.

## 4. Internal working: Grant, install, write

~~~text
Grant authority            Manifest store
 A gets epoch 41   ------> install 41
 A stalls

 B gets epoch 42   ------> install 42
 B writes with 42 ------> accepted

 A resumes with 41 -----> rejected (active epoch = 42)
~~~

1. Allocate the epoch **as part of the ownership grant**, using a durable, consistently ordered authority. Don't let an old worker mint a higher token on demand.
2. Install the granted epoch at the protected resource with a monotonic update. Only an authorized, validly scoped grant can do this. A new worker starts protected work only after successful installation.
3. Include the epoch in every protected write. The resource uses an atomic compare-and-mutate operation, not a read followed by an independent write.
4. Treat rejection as loss of ownership, not as a retriable network error. Stop publishing work for that epoch.

Two common designs are **explicit activation** (install an epoch, then require equality on writes) and **high-water marking** (each authenticated write may advance the highest accepted token as part of its mutation). High-water marking rejects older writes after the first newer one is accepted, not merely after a new lease is granted. Explicit activation provides a clear barrier at the resource before starting the new owner's work. Neither magically couples a separate lock service and storage into one atomic transaction.

## 5. Real-world examples

- **Verified: Google's Chubby paper.** Section 2.4 describes a lock sequencer carrying information including the lock generation. A client can pass it to a server expected to validate it. This is the real-world lesson: lock ownership and the receiving server's enforcement are separate. [Chubby, OSDI 2006](https://research.google.com/archive/chubby-osdi06.pdf)
- **Illustrative: manifest publication.** If object storage cannot enforce your epoch directly, upload to immutable per-operation locations and update a single authoritative manifest pointer in a fenced database transaction. Readers must follow the pointer, not access an unguarded mutable object name. Clean up unreferenced uploads separately.

## 6. Java/Spring and PostgreSQL implementation sketch

Assume a durable row already exists for each batch. An authorized activation path validates the grant and then advances the resource row. Do not activate using arbitrary numbers from HTTP callers.

~~~sql
-- Activation; treat an already-active matching valid grant as a replay.
UPDATE order_batch
SET active_epoch = :epoch
WHERE batch_id = :batchId AND active_epoch < :epoch;
~~~

~~~sql
-- Same protected row. Include version if valid same-owner writes can race.
UPDATE order_batch
SET manifest_uri = :uri, version = version + 1
WHERE batch_id = :batchId
  AND active_epoch = :epoch
  AND version = :expectedVersion;
~~~

~~~java
@Transactional
void publish(Grant grant, long expectedVersion, URI uri) {
    verifyGrantScopeAndCaller(grant);
    int changed = batches.replaceManifest(
        grant.batchId(), grant.epoch(), expectedVersion, uri);
    if (changed != 1) throw new StaleGrantOrVersion();
}
~~~

Here the database serializes competing updates to the same row. In PostgreSQL Read Committed, a concurrent UPDATE waits and re-evaluates its condition against the updated row. For writes to child rows, use a shared guard row locked and checked in the **same** transaction, and require every writer and epoch activation to use it. Avoid holding that transaction open during object upload. If zero rows changed, distinguish a missing batch, stale epoch, and version conflict where the API needs it. A version check also prevents conflicting updates within the same epoch; it does not by itself deduplicate a timed-out request. [PostgreSQL Read Committed](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED)

## 7. Trade-offs and alternatives

- **One database can arbitrate:** For short local work, a row lock or conditional UPDATE may be enough. For expiring ownership spanning multiple processes and external work, use an epoch checked at publication. Avoid long database lock holds around I/O.
- **Fencing vs optimistic versioning:** Fencing orders ownership epochs. Optimistic versions order updates to a particular resource state. Several updates in one epoch may need their own versions. A worker with a fresh version but stale epoch still has no right to publish.
- **Fencing vs idempotency:** Fencing rejects an obsolete owner. An idempotency key stops a repeated command by the current owner from creating another effect. For some workflows you need both.
- **Granularity and cost:** A single global counter can add contention or coordination, while a per-batch generation is often sufficient. Gaps in numbers are fine; regression or reuse inside the same scope is not. For an irreversible external action without a compatible conditional protocol, a database fence cannot stop a stale request already sent to the provider. Use supported provider deduplication and reconcile; don't claim end-to-end fencing you can't enforce.

## 8. Failure scenarios and recovery

**Handoff races an old write.** At t0 B gets epoch 42, but B has not installed it. At t1 the database still accepts 41 and an old write arrives. At t2 B installs 42. With a separate grant authority this is possible. After the barrier, B should read current state before computing dependent changes. If the contract demands that grant and storage authority change at the same instant, use a shared atomic authority or redesign the contract.

**Allocator or store rolls back on restore.** If a restore brings back epoch 41 after 42 existed, commands previously rejected could become valid again. Ensure failover preserves the committed generation and do not reuse a restored namespace with outstanding old workers. A recovery protocol may need a new generation/namespace whose ordering is enforced at every sink, before writes resume. Alert on epoch regressions and unexpected stale-write rejection spikes.

**Takeover leaves work unfinished.** B installs 42 then crashes before publishing. Do not reactivate 41 as a fallback. A later owner with 43 can resume from durable state. Track handoff time, guard contention, stuck pending work, and the rate of rejected obsolete operations so legitimate recovery and runaway workers are visible.

## 9. Senior interview questions and practice

**“If I extend the lease, do I still need fencing?”** A longer lease reduces some expiry frequency, but cannot rule out long pauses or delayed requests. It also slows failover. Enforce ordering where the effect happens.

**“Is SELECT then UPDATE good enough?”** Not unless activation and mutation serialize against the check, for example through a lock held in the same transaction. Otherwise B can install 42 after A reads 41, and A's unconditional UPDATE can still overwrite B.

**“Can the newest token be used more than once?”** Yes, in the equality-based design the epoch identifies an owner generation, not an individual operation. Use versions and idempotency for concurrent or duplicated operations within that generation. **Follow-up:** Token equality is not authorization; prevent callers from copying or guessing grants by checking identity, scope and issuance.

**Exercise:** Use two independent database sessions. Install epoch 41, then hold A just before publication using a barrier. Have B install 42 and publish; release A and assert its mutation affects zero rows. Reverse the lock acquisition order and explain why an A write that commits before activation can legitimately appear. Test same-epoch duplicate handling, restart with the fence persisted, and rejection of epochs from another batch. Avoid relying on sleeps to create the order.

## 10. Revision notes

- A lease does not revoke a packet in flight. The resource must atomically enforce the ownership generation.
- New grants are durably ordered; old epochs cannot become valid again after failover or restore.
- **Self-check:** Does granting epoch 42 automatically stop 41 at a separate store? No, not until the store enforces the new epoch. Does a fence deduplicate two attempts by owner 42? No.
- **Next: At-least-once delivery and deduplication.** Handle a message that can be delivered again even if the first consumer finished its work.

[Course index](./README.md)
