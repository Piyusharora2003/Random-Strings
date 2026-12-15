# 10/25: Sagas vs 2PC

Module: Consistency

**In one minute:** Two-phase commit (2PC) coordinates one durable commit-or-abort decision across participating transaction managers. A saga commits each local step separately and uses new business actions to compensate if a later step fails. For checkout involving an ordinary payment API, use a durable saga with idempotent commands and reconciliation. If everything can be done inside one database transaction, start there instead.

## 1. What they are

**Atomic commit** means that all participating transactions ultimately commit, or all abort. In **2PC**, participants first prepare (durably promise they can commit), then carry out the coordinator's decision. It is a protocol for atomic commitment, not a promise of simultaneous visibility or a substitute for a suitable isolation model.

A **saga** is a workflow made of local transactions. Each step commits independently. A **compensation** is another transaction with a business meaning, such as releasing a reservation or refunding a capture. It can fail, run later, or leave an audit trail. It is not a rewind of the database. The original [Sagas paper](https://doi.org/10.1145/38713.38742) motivates this approach for long-lived transactions.

## 2. Why they are needed

A Spring Boot checkout uses three authorities: Orders in PostgreSQL, Inventory in another service, and a payment provider. If the order database commits but the provider rejects the payment, a Spring `@Transactional` rollback cannot release the remotely held stock. If money was captured but the HTTP reply vanished, blindly retrying with a different key risks a second charge. A crash can occur between *any* two actions, including between a successful remote action and recording its result.

First define the business invariants: available inventory never becomes negative; a checkout never has two live captures; and the API reports CONFIRMED only once inventory and payment are durably known to have succeeded. These are more useful than a vague requirement that the operation “be transactional.”

## 3. First principles: Who can promise what?

When everyone supports a prepare contract, participants can reserve the resources needed to carry out a later commit and the coordinator can make one decision. If a participant can only perform an immediate irreversible HTTP action, the coordinator cannot turn that call into a prepared transaction.

With a saga, the question is instead: **Which states can be visible, and what action is still safe after each failure?** A visible PENDING order is fine if the shipping system only acts on a confirmed one. A stock hold can be released, but an email cannot be unsent. Place irreversible actions after the business outcome is durable or plan a distinct remedy. “Refunded” is not the same state as “never charged”; fees, settlement delays and audit records may remain.

## 4. Internal working: Two checkout timelines

**2PC with compatible resource managers, not an arbitrary HTTP provider:**

~~~text
Phase 1: coordinator -> A and B: PREPARE
         A and B persist prepared state -> YES
Phase 2: coordinator durably records COMMIT
         coordinator -> A and B: COMMIT
         missing ACK? replay the same decision
~~~

1. Each participant performs local work without committing it. It votes yes only after durably preparing.
2. If all vote yes, the coordinator logs COMMIT before telling anyone. On a no vote or failure to obtain all yes votes, it can decide ABORT if it has not decided COMMIT.
3. A prepared participant cannot unilaterally abort simply because its reply timed out. The coordinator may already have told another participant to commit. Recovery completes the recorded decision, and participants treat repeat decisions idempotently.

**Saga with independently owned services:**

~~~text
Order PENDING -> hold stock -> authorize payment -> confirm
                     |                |
                     |         declined, known final
                     +---------- release hold -> CANCELLED

Unknown payment outcome -> check/retry with same identity
                         -> resume or compensate based on result
~~~

Real checkout has more edges: if the authorization succeeded but confirmation is permanently rejected, void it and release stock under the business rules. An authorization is not a capture; if the contract requires money captured before confirmation, model capture as a separate step and define refund and reconciliation explicitly.

## 5. Real-world examples

- **Verified: PostgreSQL.** It supports `PREPARE TRANSACTION`, `COMMIT PREPARED` and `ROLLBACK PREPARED` for an external transaction manager. A prepared transaction can retain locks after its session ends. The manual advises against leaving prepared work open for long. [PostgreSQL two-phase transactions](https://www.postgresql.org/docs/18/two-phase.html) · [PREPARE TRANSACTION](https://www.postgresql.org/docs/18/sql-prepare-transaction.html)
- **Verified design guidance: AWS.** Its saga orchestration guidance calls out participant idempotency and semantic locking because concurrent sagas can observe intermediate states. [AWS saga orchestration](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)
- **Illustrative: store checkout.** A reservation is owned by a particular saga and has its own lifecycle. Release that reservation once; don't increment a global stock count on every duplicate compensation message.

## 6. Implementation sketch: Durable Spring orchestration

A durable orchestrator owns the workflow state, not the participants' databases. The first local transaction writes the PENDING order, saga state and a command to an outbox table. An asynchronous relay publishes committed outbox records. Subsequent handlers update saga state and create the next outbox record in the same local transaction.

~~~java
@Transactional
void onPaymentResult(PaymentResult result) {
    var saga = sagas.findForUpdate(result.sagaId());
    if (!saga.awaiting(result.stepId())) return;

    if (result.status() == UNKNOWN) {
        outbox.scheduleStatusCheck(saga.id(), saga.paymentKey());
        return;
    }
    if (result.status() == AUTHORIZED) {
        saga.moveTo(FINALIZING);
        outbox.add(FinalizeOrder.forSaga(saga.id()));
    } else if (result.status() == DECLINED_FINAL) {
        saga.moveTo(RELEASING_STOCK);
        outbox.add(ReleaseHold.forReservation(saga.holdId()));
    }
}
~~~

This is pseudocode; authenticate and validate results, persist the managed state change, and enforce unique message/step IDs as appropriate. Use a row lock or compare-and-set state version, plus guards for late or out-of-order replies. Status checks must be coalesced and bounded; unresolved results may go to a durable reconciliation queue, not to CANCELLED by default. Don't hold the saga row lock while making remote calls.

For local effects, record the deduplication entry and effect in one transaction. For a remote provider, use a stable operation key scoped to that specific action, verify the provider's retention and repeat semantics, and reconcile by provider reference or merchant operation ID. An outbox alone cannot make an arbitrary external API exactly-once. Track saga age, pending compensations, unknown payment outcomes, retries and manual interventions.

## 7. Trade-offs and alternatives

- **One local transaction:** Best when ownership and consistency really belong in one database. Don't split an invariant across services solely to use a distributed pattern.
- **2PC:** Appropriate when all participants support the protocol and you need one atomic commit outcome. Costs include coordination round trips, durable writes and lock retention; a slow participant matters even if everyone else is fast. A replicated coordinator can make its decision more available, but it does not make a missing participant respond or an arbitrary HTTP API preparable.
- **Orchestrated saga:** Easier to trace for a multi-step checkout, and the coordinator can be restarted from durable state. The price is an explicit state machine, compensations, monitoring, and business isolation rules. Expose PENDING or accept an asynchronous completion model rather than hiding it behind a long-held request.
- **Choreographed saga:** Participants react to one another's events. Reasonable for a short workflow with clear ownership; as branches grow, global retries, tracing and compensation are harder to reason about. Both forms need delivery and recovery rules.

## 8. Failure scenarios and recovery

**Payment succeeded; reply lost.** At t0 the provider authorizes payment. At t1 the client times out. At t2 the worker restarts. Resume with the same authorization key or query the provider, then record the known result. A timeout is not a decline. If the hold expires before authorization is confirmed, don't ship; verify whether the payment needs voiding or refunding and reconcile.

**Crash after database commit, before publish.** The order and outbox row survive together. The relay can send later. A crash after publishing but before marking the row sent can cause a duplicate, so a consumer must guard the local operation with a durable ID. Use a pending state with a measurable age, alert on stuck work, and avoid retry storms.

**2PC coordinator fails after some commit messages.** A commits; B is still prepared. B must await recovery of the original decision through the transaction manager rather than guessing from elapsed time. Monitor prepared transaction age and recovery health. Blindly forcing a rollback can violate the all-or-nothing outcome.

**Compensation fails repeatedly.** Keep the saga in COMPENSATING or a distinct NEEDS_REVIEW state, retry safely within a budget, and reconcile the open hold or payment. Do not mark the order CANCELLED as if the remedy had succeeded. Persist the evidence and the remaining action so an operator can resume without double-applying it.

## 9. Senior interview questions and practice

**“Why not put the entire checkout in one Spring transaction?”** It controls resources enrolled in its transaction manager; it cannot reverse independent HTTP side effects. Keep local transactions short. Pair them with a workflow and durable messaging when authorities are separate.

**“Is 2PC the same thing as Raft?”** No. 2PC coordinates a commit decision among participants whose work must all succeed. Raft gets a voting group to agree on a log despite a minority of failures. Raft may replicate a coordinator's state, but a quorum vote cannot replace a required prepare vote from a resource manager.

**“Can a saga guarantee that inventory never goes negative?”** Yes, if inventory enforces that invariant atomically in its own store, for example via a conditional decrement or hold. The saga does not provide cross-service isolation by itself. **Follow-up:** To avoid a reservation-expiry race, define who wins at the boundary and have the inventory authority check the hold and transition its status atomically.

**Exercise:** Sketch a checkout state machine with PENDING, HELD, PAYMENT_UNKNOWN, FINALIZING, CONFIRMED, COMPENSATING and CANCELLED. Inject (1) a provider timeout after successful authorization, (2) duplicate delivery of the release command, and (3) a late authorization result after the hold expires. For each, write the next legal transition and assert that there is at most one live authorization for the operation and stock is never released twice. Identify where a test double is insufficient and you need to verify real provider behavior in a permitted test environment.

## 10. Revision notes

- 2PC: prepare, record one durable decision, replay that decision. Prepared resources may wait.
- Saga: local commits, visible intermediate states, compensations with their own failures and semantics.
- Keep state durable, design for uncertain outcomes, and make forward and compensating actions repeatable without duplicate effects.
- **Self-check:** Can 2PC work with a normal REST API that has no prepare operation? No. Should you compensate immediately after a payment timeout? No; find the outcome first or hold the workflow for reconciliation.
- **Next: Retries.** Decide what is safe to repeat, how long to keep trying, and how to avoid multiplying load across layers.

[Course index](./README.md)
