# Distributed Transactions: 2PC, Saga, TCC

> **Track:** System Design → Distributed Systems  
> **Difficulty:** Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

In a microservices or sharded database system, a business operation often spans **multiple services or databases**:

```
Place Order:
  1. Reserve inventory in Inventory Service
  2. Charge payment in Payment Service
  3. Create shipment in Shipping Service

All three must succeed or fail TOGETHER (atomicity).
But they live in different databases — you can't use a single SQL transaction.

What if Payment succeeds but Shipping fails?
→ Customer charged but order not shipped → data corruption
```

Distributed transaction patterns solve how to maintain atomicity across multiple services/databases.

---

## 📖 Two-Phase Commit (2PC)

### How 2PC Works

```
Participants: Service A (Inventory), Service B (Payment), Service C (Shipping)
Coordinator: Order Service

Phase 1 — PREPARE:
  Coordinator → "Prepare to commit" → A, B, C
  A: reserves inventory, locks row, responds "READY"
  B: pre-authorizes payment, responds "READY"
  C: schedules shipment, responds "READY"
  (All participants have prepared but NOT committed — hold locks)

Phase 2 — COMMIT:
  All said READY → Coordinator → "COMMIT" → A, B, C
  A: commits reservation, releases locks
  B: commits charge
  C: commits shipment
  Each ACKs → done ✅

Phase 2 — ABORT (if any participant said NO or timeout):
  Coordinator → "ABORT" → A, B, C
  All roll back their prepared changes
```

### 2PC Problems

| Problem | Description |
|---|---|
| **Blocking protocol** | If coordinator crashes after Phase 1, participants hold locks indefinitely |
| **Single point of failure** | Coordinator is critical — if it crashes during Phase 2, some commit, some don't |
| **Performance** | 2 round trips + lock holding → high latency |
| **Not highly available** | Coordinator failure = system halt until recovery |

**2PC is used in:** XA transactions (Java EE), some SQL databases for distributed queries, Google Spanner (uses it internally with Paxos for reliability)

---

## 📖 Saga Pattern (The Modern Microservices Approach)

### Core Idea

Instead of a distributed lock, a **Saga** is a sequence of local transactions, each with a **compensating transaction** (undo) if something fails:

```
Saga: Place Order

Step 1: Inventory.reserve()     ←→ compensate: Inventory.release()
Step 2: Payment.charge()        ←→ compensate: Payment.refund()
Step 3: Shipping.schedule()     ←→ compensate: Shipping.cancel()

Happy path:    reserve → charge → schedule ✅

Step 3 fails:  reserve → charge → FAIL
Compensation:  refund → release  (backward rollback)
```

**Key difference from 2PC:** No locks held between steps. Each step commits immediately. Compensation undoes committed work.

### Choreography-based Saga

Services react to events — no central coordinator:

```
Order Service publishes "OrderCreated" event
  ↓
Inventory Service listens → reserves stock → publishes "StockReserved"
  ↓
Payment Service listens → charges card → publishes "PaymentCompleted"
  ↓
Shipping Service listens → schedules shipment → publishes "ShipmentScheduled"

On failure:
Payment Service fails → publishes "PaymentFailed"
  ↓
Inventory Service listens to "PaymentFailed" → releases stock → publishes "StockReleased"
```

**Pros:** No central coordinator; loose coupling  
**Cons:** Hard to track overall state; complex failure flows

### Orchestration-based Saga

A central Saga Orchestrator directs each step:

```
Saga Orchestrator (Order Service):
  → calls Inventory.reserve()    → waits for response
  → calls Payment.charge()       → waits for response
  → calls Shipping.schedule()    → waits for response

On failure at step N:
  → calls compensating transactions for steps 1..N-1 in reverse
```

**Pros:** Clear control flow; easy to reason about; central state  
**Cons:** Orchestrator is the coordinator (SPoF risk); tight coupling

---

## 📖 TCC (Try-Confirm-Cancel)

TCC is a more structured variant of Saga for fine-grained resource control:

```
Step 1: TRY
  Reserve resources (optimistic, not yet committed)
  Inventory: mark 5 units as "pending reservation"
  Payment: authorize $50 (hold funds, not charged)

Step 2: CONFIRM (if all TRY succeeded)
  Finalize all reservations
  Inventory: deduct 5 units from available stock
  Payment: capture the $50 charge

Step 2: CANCEL (if any TRY failed)
  Release all reservations
  Inventory: release the 5 pending units
  Payment: void the authorization
```

**Used by:** Alibaba (Seata), payment systems, hotel/airline booking

---

## 🔑 Comparison

| | 2PC | Saga (Choreography) | Saga (Orchestration) | TCC |
|---|---|---|---|---|
| **Locks** | Long-held across all services | No locks | No locks | Short-lived TRY locks |
| **Atomicity** | True atomic (all or nothing) | Eventual (compensations may lag) | Eventual | Quasi-atomic |
| **Consistency** | Strong | Eventual | Eventual | Near-strong |
| **Availability** | Low (coordinator SPoF) | High | Medium | Medium |
| **Complexity** | Medium | High (event routing) | Medium | High (3 operations per step) |
| **Use case** | Single DB, legacy systems | Event-driven microservices | Complex workflows | Payment, booking |

---

## 🌍 Real-World Cases

| Company | Pattern | Use Case |
|---|---|---|
| **Uber Cadence / Temporal** | Orchestrated Saga | Workflow engine for distributed long-running transactions |
| **Netflix Conductor** | Orchestrated Saga | Media encoding workflows spanning many services |
| **Airbnb** | Saga | Booking: inventory hold + payment + messaging |
| **Alibaba Seata** | TCC + Saga | E-commerce transactions across sharded DBs |
| **Amazon** | Choreography Saga | Order fulfillment pipeline via SQS/SNS events |

### Case Study: Uber Cadence / Temporal

The problem: Uber's ride-sharing involves many steps (match driver, driver accepts, rider picked up, trip ends, payment, rating). Each step can fail; business rules are complex.

Solution: **Temporal** (open-source Cadence successor):
- Write the business logic as a normal **workflow function** (looks sequential)
- Temporal persists the entire execution state
- On any failure, Temporal **replays** from the last checkpoint
- No manual compensation logic — the framework handles retries
- Workflow can pause for hours (waiting for driver to accept) without holding any resources

```python
@workflow.defn
class RideWorkflow:
    @workflow.run
    async def run(self, rider_id: str):
        driver_id = await workflow.execute_activity(match_driver, rider_id)
        await workflow.execute_activity(notify_driver, driver_id)
        trip = await workflow.execute_activity(wait_for_pickup, driver_id)
        payment = await workflow.execute_activity(charge_rider, rider_id, trip.amount)
        await workflow.execute_activity(rate_driver, driver_id)
```

---

## ❓ Interview Questions

1. Why can't you use a regular database transaction across microservices?
2. Explain 2PC. What are its limitations?
3. What is a compensating transaction? Give an example.
4. What is the difference between choreography and orchestration in Saga?
5. What is "eventual consistency" in the context of Saga?
6. How does TCC differ from Saga?
7. How would you design the order placement flow for an e-commerce system using Saga?

---

## 🔗 Related Topics

- [Message Queues](../01-fundamentals/06-message-queues.md) — choreography saga uses events/queues
- [Event-Driven Architecture](../04-architecture-patterns/02-event-driven.md) — Saga fits naturally
- [Saga Pattern (Architecture)](../04-architecture-patterns/05-saga-pattern.md) — more implementation details
- [Consensus (Raft/Paxos)](./02-replication-consensus.md) — 2PC uses consensus for coordinator reliability

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 9: Consistency and Consensus (2PC section)
- 📖 *Building Microservices* — Sam Newman — Chapter on transactions
- 🎥 [Gaurav Sen — Distributed Transactions](https://www.youtube.com/watch?v=S4FnmSeRpAY)
- 🌐 [Temporal.io documentation](https://docs.temporal.io)
- 📄 [SAGAS paper — Hector Garcia-Molina (1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
