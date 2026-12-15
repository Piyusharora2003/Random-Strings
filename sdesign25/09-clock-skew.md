# 09/25: Clock skew

Module: Consistency

**In one minute:** Use wall time to label *when*, a monotonic clock to measure *how long*, and an ordered version or log position to decide *which happened first* within the system that issued it. Two healthy servers can disagree about the current time. Synchronizing their clocks reduces the error; it does not make a client timestamp safe for ordering updates or proving a lease is still valid.

## 1. What it is

At the same actual instant, machine A might report 12:00:00.080 and B 11:59:59.960. Their clocks differ by 120 ms. In this lesson, **offset** is the signed difference relative to a reference, **skew** is the difference between clock readings (some literature uses this word for rate difference), and **drift** is the rate error that causes the difference to grow. A clock running 20 ppm fast gains about 72 ms over an hour without correction: 20 microseconds per second × 3,600 seconds.

Different clocks answer different questions:

- **Wall clock:** Calendar time and cross-system timestamps, e.g. Java's `Instant.now()`. It can jump or change rate.
- **Monotonic clock:** Elapsed time within a process or clock domain, e.g. Java's `System.nanoTime()` within the same JVM. Its origin is arbitrary and must not be compared across hosts or persisted as a deadline for a later JVM.
- **Logical order:** Versions, sequence numbers, or consensus log indices. These order events in their defined scope, not by calendar time.

## 2. Why it is needed

An order service records CREATED on A and then, after the customer pays, PAID on B. B's clock happens to lag. A timestamp-based last-write-wins merge could prefer CREATED and hide the completed payment. Both timestamps may look valid and both nodes may be healthy.

The design question is not just “How accurate is the clock?” It is “What mistake can an inaccurate clock cause?” An audit entry with the wrong display time and a stale worker overwriting a payment are different classes of failure. Separate timestamps used for humans from ordering information used for correctness.

## 3. First principles: What can you prove?

~~~text
Actual time       Event            Host clock says
12:00:00.000      A: CREATED       12:00:00.080
12:00:00.030      B: PAID          11:59:59.990

Time sort: PAID, CREATED  (wrong causal order)
Order stream: v41 CREATED -> v42 PAID
~~~

The events occurred 30 ms apart, less than the difference between the clocks. Synchronizing both hosts is useful, but shrinking the gap to 5 ms would still leave the same issue for operations 1 ms apart.

If two events have honest uncertainty bounds, say A is in [100,120] ms and B in [125,145] ms on the same reference, A definitely came first. If the intervals overlap, these readings alone cannot decide. A database-issued version for one order can define its update order even when clocks disagree. A per-order version does not establish order across orders; a per-partition offset applies only within that partition. A Lamport clock can preserve causal precedence by updating to max(local, received) + 1 on receipt, but seeing two different values does not prove one event caused the other.

## 4. Internal working: How clock sync estimates an offset

NTP uses a timestamp exchange. In the diagram, t1 and t4 use the client's clock; t2 and t3 use the server's clock.

~~~text
Client                           Time server
t1  -------- request --------->  t2
t4  <------- response ----------  t3
~~~

1. Estimate round-trip network delay as (t4 − t1) − (t3 − t2), removing server processing time.
2. Estimate server minus client offset as ((t2 − t1) + (t3 − t4)) / 2.
3. With t1=0, t2=55, t3=57, t4=22 ms, estimated network round trip is 20 ms; estimated offset is +45 ms. If the real one-way delays were 15 ms out and 5 ms back, the real offset in this example would be +40 ms. The 5 ms estimate error arises from asymmetry.
4. Repeat samples, filter noise, and discipline the local clock. Correcting the clock may adjust its rate or, depending on the implementation and magnitude, step it. Application correctness should not rely on every sample being precise.

Source: [RFC 5905, NTPv4](https://www.rfc-editor.org/rfc/rfc5905.html#section-8). The simple exchange above illustrates the math, not the full NTP discipline algorithm.

## 5. Real-world examples

- **Verified: Google Cloud Spanner.** TrueTime represents time with uncertainty. Spanner's commit wait ensures a transaction's assigned timestamp is already in the past according to the uncertainty bound before that commit becomes visible. Together with its transaction protocol, this supports external consistency: if one transaction finishes before another starts, the ordering respects that. A local NTP-synchronized clock is not a substitute for the same bound and protocol. [Google Cloud: TrueTime and external consistency](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency)
- **Verified: Java 21.** The JDK documents `nanoTime()` as an elapsed-time source with an arbitrary origin and recommends subtraction for timeout comparisons. The nanosecond unit does not promise nanosecond measurement resolution. [Java 21 System.nanoTime](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/System.html#nanoTime())
- **Illustrative: Order system.** Persist a UTC timestamp for display and investigation. Apply changes using an expected version or an authoritative transaction; track processing order using the relevant log positions.

## 6. Implementation: Three different Java/Spring problems

**Local timeout.** Budget retries against one monotonic start, not a reset wall-clock deadline on each retry.

~~~java
long start = System.nanoTime();
long budget = Duration.ofMillis(250).toNanos();

// On every attempt, including after backoff:
long remaining = budget - (System.nanoTime() - start);
if (remaining <= 0) throw new TimeoutException();
// Pass remaining (or a smaller cap) to the next I/O call.
~~~

Do not send the `nanoTime()` value over the network. If propagating a timeout, use a framework's deadline propagation with its documented semantics. A raw duration re-started at the receiver does not account for transit time; an absolute wall timestamp needs an explicit skew policy. Inject `Clock` for tests of business timestamps and inject a separate monotonic ticker for elapsed-time tests.

**Order updates.** Let the database perform the version check and write together.

~~~sql
UPDATE orders
SET status = 'PAID', version = version + 1
WHERE id = :id AND version = :expected
  AND status = 'CREATED';
~~~

Zero updated rows means the expected state was not present; inspect the resulting state or return conflict as the contract requires. Repeat requests still need their own idempotency strategy. Set a display timestamp separately, never use it as the replacement for the version check.

**Business expiry.** A persisted reservation expiry is an absolute instant. Make competing workers transition the reservation atomically against one authoritative clock and a defined boundary rule, e.g. equality counts as expired. If the decision must use the time after acquiring the row lock, take the lock before sampling the authority. A shared database clock eliminates application-host disagreement on that decision; it does not guarantee the database clock cannot jump or that failover cannot change its offset.

## 7. Trade-offs and alternatives

- **NTP or more precise time distribution:** Use synchronization and monitor it. Better physical time helps audit, incident correlation and cross-system expiry, but a given error margin still permits close events to be reversed. If a protocol *needs* a maximum error, define and enforce the bound; don’t guess it from a quiet dashboard.
- **Database/stream ordering:** Choose a version for one entity, a stream offset for one partition, or a replicated log if you need a group to agree on its history. A single global sequencer can simplify ordering but becomes a coordination and scaling constraint.
- **Logical or hybrid clocks:** Logical clocks avoid requiring physical-clock accuracy for causally related messages. Hybrid logical clocks keep a physical component for approximate time and a logical component to preserve causal ordering; they still don’t prove that two independent events have a particular real-time order.
- **Leases and fencing:** A lease can bound how long ownership should last under its clock assumptions. A downstream store that rejects stale fencing tokens can prevent a former leader's delayed writes. A token only helps if the resource checks it atomically with the mutation. See Topic 15.

## 8. Failure scenarios and recovery

**Wall clock goes backward.** Request starts at wall time 10:00:00.900. After 100 ms of elapsed time, a −400 ms correction puts the end timestamp at 10:00:00.600. The naive wall-time duration is −300 ms. Use monotonic elapsed time in timers and latency metrics, and keep wall timestamps for correlation.

**Worker pauses past its lease.** W1 obtains token 17, pauses during a long GC, and resumes after W2 obtains token 18 and writes. W1's old write must be rejected by the resource after it has accepted 18. Checking the lease on W1 just before making a network call is insufficient: it can pause after the check. Resource-side fencing, not a faster clock, closes that race.

**Time source becomes unreliable.** A VM resumes or loses sync; apparent timestamp order and log-derived latency look wrong. Track estimated offset, synchronization state, age since good sync and uncertainty where available. Use trace context, sequence numbers and machine-local span durations to reconstruct the incident. For features that depend on bounded uncertainty, explicitly choose a degraded mode or fail closed when the bound cannot be justified.

## 9. Senior interview questions and practice

**“Can I order requests by UTC timestamps if NTP is enabled?”** Only as an approximate display order unless the error bounds and separation prove it. Choose an authoritative log or version for business invariants. **Follow-up:** Converting to UTC solves time-zone ambiguity, not clock offset.

**“How do you implement a 250 ms retry budget across services?”** Use a monotonic clock locally to measure elapsed time. Propagate an approved deadline/timeout representation and respect each hop's documented behavior. Cap backoff and attempts by remaining time and avoid silently resetting the full budget downstream.

**“Why does consensus still work when physical clocks disagree?”** In ordinary Raft, terms, votes and log rules protect safety. Timers support elections and progress, not proof of ownership. A time-based read-lease optimization adds assumptions beyond the core safety rules.

**Exercise:** Write a unit test with an injected wall clock that steps backward 400 ms and a ticker that advances 100 ms. Assert that a 250 ms operation still has 150 ms left. Separately feed the CREATED and PAID records from Section 3 to timestamp-based and version-based reducers. Show which returns PAID and explain why. Add an out-of-order arrival to check that the reducer doesn’t regress an existing version.

## 10. Revision notes

- Wall time labels; monotonic time measures durations; logical order decides order within a defined scope.
- Two uncertainty intervals that overlap cannot establish order by themselves.
- Use the same authority for competing expiry decisions, and use versions/fencing when stale writers can still reach the resource.
- **Self-check:** Can two JVMs compare `nanoTime()` values directly? No. If worker 18 writes first, what prevents worker 17 from overwriting it? The resource must enforce a monotonic fence.
- **Next: Sagas vs 2PC.** Compare compensating actions with coordinated atomic commit across multiple services.

[Course index](./README.md)
