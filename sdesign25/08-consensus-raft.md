# 08/25: Consensus (Raft)

Module: Consistency

**In one minute:** Raft gives several servers one durable, ordered history. A leader proposes commands, a voting majority stores the entries, and replicas apply committed commands in the same order. The subtle rule: a leader may advance commitment by counting replicas only at an index from its own term. A partitioned old leader may still think it leads, but it cannot commit new work without a majority or safely serve fresh reads from local memory alone.

## 1. What it is

**Consensus** is how independent nodes agree on a value despite some failures. Raft repeats that agreement across an ordered log. A **replicated state machine** starts with equivalent state on every node and runs the same deterministic commands in the same order. If those commands are “reserve one item” and “release one item,” every replica reaches the same inventory state once it applies both.

Each log entry has an **index** (position), a **term** (the election epoch in which it was created), and a command. The commit index tracks the prefix known to be committed. The applied index tracks what a given node has executed. Committed is not the same as applied, and neither is the same as “present on disk somewhere.”

## 2. Why it is needed

Consider two Spring Boot front ends handling the final unit of a SKU. If A and B each confirm a reservation against their own copy after a network split, both customers get promises the business cannot keep. If they share a single asynchronous primary and promote a replica missing a previously acknowledged reservation, the same problem can happen after failover.

Raft orders commands before applying the business rule. First in the committed log gets the last unit. The next command gets “sold out.” When the group cannot reach a majority, availability for writes gives way to that guarantee. The Spring service itself need not run Raft if a storage system already supplies the required correctness.

## 3. First principles: Why a majority is more than an ACK count

With five fixed voting members, three form a majority; with three, two do. Two majorities must share at least one voter. That means a new election cannot completely avoid all members of a previous commit majority, but overlap alone is not enough. The shared voter must persist its vote and enforce log freshness, or it could vote for a stale candidate.

- Each voter grants at most one vote per term. This prevents two leaders from winning in the **same** term.
- Voters compare candidates by **last log term first, then last log index**. A longer log is not necessarily fresher.
- Matching entries at the same index and term imply matching prefixes. Later leaders preserve committed entries; they may repair conflicting, uncommitted suffixes.
- A timeout is evidence that communication may be slow or broken, not proof that a leader died. Timing helps the cluster make progress; the voting and commit rules protect safety. Progress requires a reachable majority and enough network stability to elect and communicate.

## 4. How it works: Election, append, commit, apply

1. **Elect.** Followers use randomized election timeouts. A follower whose timeout expires increments its term, votes for itself, and asks peers for votes. A candidate with a majority becomes leader. If votes split, a later election can resolve it. A node that learns of a higher term updates its term and steps down if needed.
2. **Append.** The leader persists a client command and sends AppendEntries in parallel. It includes the preceding index and term. A follower rejects a mismatched prefix, so the leader backs up to find a common point and then repairs a conflicting suffix. Successful replies reflect durable storage.
3. **Commit.** The leader tracks the last confirmed matching index per follower. It advances its commit index to a higher index in its **current term** once a majority, including itself if applicable, durably stores through that index. This commits the preceding prefix too. An old-term entry already known committed stays committed; merely replicating an old-term entry to a majority is not enough to newly declare it committed.
4. **Apply.** The leader executes committed entries in index order and returns the command result after application. Later AppendEntries conveys the commit position to followers; their state machines may still be behind.

~~~text
Client -> A (leader, term 7): Reserve(order-42, SKU-X, 1)

index 41: already committed
index 42: term 7 / Reserve(order-42, SKU-X, 1)

A: durable 42     B: durable 42     C: lagging
        A + B = 2 of 3 -> commit through 42
A: apply 42 -> return RESERVED
B and C: learn the commit position and apply in order
~~~

**Read path:** To answer a current linearizable read without appending it, a new leader first establishes commitment in its own term, typically with a no-op. For this read it then confirms its authority with a quorum in that term, obtains a safe read index, and waits until the local applied index reaches that boundary. An old leader’s status flag or a follower’s local snapshot alone is not proof of freshness. See sections 5 and 8 of the [Raft paper](https://web.stanford.edu/~ouster/cgi-bin/papers/raft-extended.pdf).

## 5. Real-world examples

- **Verified: etcd.** The [etcd v3.6 API](https://etcd.io/docs/v3.6/dev-guide/api_reference_v3/#rangerequest) makes ordinary Range reads linearizable by default. The member-local option is named `serializable` in that API and may read stale data. That name does not mean the same thing as SQL’s Serializable transaction isolation level.
- **Illustrative: Spring Boot order service.** An order service could send reservation commands to a replicated inventory service while serving catalog pages from a cache. Use coordination for promising the last unit, not for loading the product description. Raft within one inventory group does not make an inventory update and a separate payments call atomic.

## 6. Java implementation sketch

Use a maintained consensus implementation or a database that already offers the required guarantee. The following shows the application boundary, not a replacement for a Raft implementation.

~~~java
record Reserve(String requestId, String sku, int quantity) {}

CompletionStage<Outcome> reserve(Reserve command) {
    // Validate quantity and request identity at the API boundary.
    // The proposal completes only after commit and ordered application.
    return raftClient.proposeAndAwaitApply(command);
}

// Runs serially on the state machine, for committed commands only.
Outcome apply(Reserve command) {
    var previous = state.requestResult(command.requestId());
    if (previous != null) return previous.forSamePayloadOrConflict(command);

    var available = state.stock(command.sku());
    var outcome = available >= command.quantity()
        ? Outcome.RESERVED : Outcome.SOLD_OUT;
    if (outcome == Outcome.RESERVED) {
        state.setStock(command.sku(), available - command.quantity());
    }
    state.recordResult(command, outcome);
    return outcome;
}
~~~

The inventory change and deduplication record belong to the **same** durable state transition. Snapshots and recovery must preserve both along with the applied position, or replay can double-decrement. Scope request IDs to the caller and reject reused IDs with a different payload. Define how long deduplication is guaranteed and don’t retry beyond that window without reconciliation.

Serialize consensus state changes; send peer RPCs concurrently but bring responses back into the serialized loop. Discard replies from an obsolete term or leadership session and don’t let old replies regress confirmed replication progress. Persist term, vote, and accepted log changes before sending an RPC success that relies on them. Keep the apply function deterministic: no local clock decisions, random IDs or payment calls inline. If an external effect is needed, record an intent and dispatch it separately with its own idempotency key.

## 7. Trade-offs and alternatives

- **Three vs five voters:** Three tolerate one unavailable voter; five tolerate two, assuming the remaining voters can communicate. Four still tolerate only one. Put voters in independent failure domains. Extra nodes add operational work and don’t automatically increase write throughput.
- **Latency:** After parallel replication starts, a three-node leader with its own copy durable needs the first durable follower ACK; a five-node leader needs two follower ACKs. Illustrative five-node ACK times of 3, 5, 25 and 60 ms give a 5 ms replication quorum wait from dispatch, not a 5 ms end-to-end request. Disk, batching, apply queues, routing and response time still matter.
- **Throughput:** A leader orders writes for its group. Batch where the latency budget allows; shard into separate groups only when there are genuinely independent keys or partitions. A single hot key still has one ordering path. Membership changes require a supported reconfiguration protocol, not editing live voter lists independently.
- **When not to use it:** Prefer ordinary database transactions for invariants already inside one dependable database, or asynchronous replication and stale reads for data that tolerates lag. Raft is for crash/recovery faults, not arbitrary dishonest nodes. Cross-system atomic work needs a separate design; Topic 10 compares sagas and two-phase commit.

## 8. Failure timelines and recovery

**Leader disappears after a durable majority, before the client sees a response.** A and B store entry 42 from term 7; C has only 41. A crashes. C alone cannot take leadership from B with its stale log. An eligible new leader preserves 42 and can establish its committed prefix by committing an entry in its own term. The caller cannot infer the result from the timeout. Retry with the same request ID and return the original result if it was already applied.

**Old leader becomes a minority.** A is isolated while B and C elect a term-8 leader and commit new requests. A may still believe it leads term 7. It cannot newly commit a write, and a linearizable read must wait or fail rather than return its old inventory. On reconnect it learns the newer term, steps down, and its conflicting uncommitted suffix can be repaired. Bound client waits and request queues so partitions don’t also exhaust application threads or memory.

**Follower misses data that has been compacted.** A and B advance far ahead; C reconnects after those entries have been replaced by a snapshot. Install a consistent snapshot tagged with its last included index and term, then replay the suffix. Keep sufficient disk/network headroom: snapshot work and slow fsync can contend with live traffic and trigger election churn. Watch election frequency, fsync latency, replica match lag and commit-to-apply lag separately.

## 9. Senior interview questions and practice

**“If every two majorities overlap, why is that not enough for Raft safety?”** Overlap supplies a witness, not the rule the witness follows. Persisted, once-per-term voting and the log-freshness check protect elections; prefix matching and the current-term commit rule protect the log. For the counterexample to counting old-term replicas, walk through Figure 8 in the Raft paper.

**“Can I read from any leader?”** Not based on its local role flag. It could have been deposed during a partition. Choose a read protocol that establishes current authority and waits for local application, or explicitly accept a stale read. **Follow-up:** If commitIndex is 80 and appliedIndex is 76, a read with safe index 80 must wait, move to a suitable replica through a supported read protocol, or fail on its deadline.

**“Does Raft give exactly-once checkout?”** It gives an agreed command order, not exactly-once external effects. A timed-out command may already have applied; deduplicate in the replicated state and give downstream side effects their own idempotency guarantees.

**Exercise:** On paper or in a small event-loop simulator, track A/B/C with stock = 1. Let A and B durably append reservation X, then crash A before replying. Elect B; commit a term-2 no-op with C; retry X with the same ID, then try reservation Y with a new ID. Assert that X returns RESERVED without consuming twice, Y returns SOLD_OUT, and an isolated A cannot serve a linearizable read. Then repeat with only A holding the original X before it crashes. This time that particular log entry can be discarded; a later retry may still succeed as a new proposal.

## 10. Revision notes

- **Term** is a logical election epoch. **Index** orders commands within the log.
- **Stored → committed → applied** separates three stages with different guarantees.
- A majority is necessary for ordinary Raft progress, but safe elections and commits also require log and term rules.
- **Self-check:** Can a leader newly commit by replica counting an old-term entry at index 12? No. If it commits a current-term entry at index 13, the matching prefix through 12 is committed as well. Is five voters with two offline sufficient? Yes, if all three remaining voters can communicate and form a functioning majority.
- **Next: Clock skew.** Compare wall time, monotonic elapsed time and logical order, then see why time-based leases need assumptions Raft election safety does not.

[Course index](./README.md)
