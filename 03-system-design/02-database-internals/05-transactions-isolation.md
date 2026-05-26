# Transactions & Isolation Levels

> **Track:** System Design → Database Internals  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without transactions, concurrent database operations create dangerous anomalies:

```
Account A: $1000, Account B: $0

Thread 1 (transfer $500):           Thread 2 (read balance):
  READ A → 1000                        READ A → 1000  ← sees money not yet moved
  WRITE A → 500
                                       READ B → 0     ← sees money not yet arrived
  WRITE B → 500

Result: Thread 2 saw total = $1000 but A=1000, B=0 (intermediate state)
```

Without transactions, partial failures leave the database in inconsistent state. Transactions guarantee **all-or-nothing** execution with predictable concurrent behavior.

---

## 📖 ACID Properties

```
A — Atomicity
    A transaction is all-or-nothing.
    If step 3 of 5 fails, steps 1 and 2 are rolled back.
    Implementation: Write-Ahead Log (WAL) — undo on failure.

C — Consistency
    A transaction moves the database from one valid state to another.
    Constraints (FK, UNIQUE, NOT NULL) are enforced.
    Note: This is mostly a *application-level* guarantee — you define what consistent means.

I — Isolation
    Concurrent transactions don't interfere with each other.
    As-if they ran serially (though they may not).
    Implementation: MVCC or locking. Has 4 levels (see below).

D — Durability
    Once committed, a transaction survives crashes.
    Implementation: WAL flushed to disk before commit acknowledgment.
```

---

## 🔑 Isolation Levels & Anomalies

### The Anomalies

```
Dirty Read:
  Transaction A writes but hasn't committed.
  Transaction B reads A's uncommitted data.
  A rolls back → B read data that never existed.

Non-Repeatable Read:
  Transaction A reads a row.
  Transaction B updates that row and commits.
  Transaction A reads the same row again → different value!

Phantom Read:
  Transaction A queries "rows WHERE age > 30" → 5 rows.
  Transaction B inserts a new row with age=35 and commits.
  Transaction A runs same query again → 6 rows! A "phantom" appeared.

Lost Update:
  Two transactions both read value=100, both increment → both write 101.
  One increment is lost. Result: 101 instead of 102.
```

### The 4 Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|---|---|---|---|---|
| **Read Uncommitted** | ❌ Possible | ❌ Possible | ❌ Possible | Fastest |
| **Read Committed** | ✅ Prevented | ❌ Possible | ❌ Possible | Fast |
| **Repeatable Read** | ✅ Prevented | ✅ Prevented | ❌ Possible* | Moderate |
| **Serializable** | ✅ Prevented | ✅ Prevented | ✅ Prevented | Slowest |

*InnoDB's Repeatable Read also prevents phantom reads via gap locks (beyond SQL standard)

**Default isolation levels:**
- PostgreSQL: **Read Committed** (default)
- MySQL/InnoDB: **Repeatable Read** (default)
- Oracle: Read Committed
- SQL Server: Read Committed

---

## 💡 MVCC — Multi-Version Concurrency Control

Most modern databases implement isolation without locking reads, using **MVCC**:

```
Every row has hidden version columns:
  created_at_txn_id  — which transaction created this version
  deleted_at_txn_id  — which transaction deleted/updated this version (NULL if current)

Table: users
  id | email       | created_xid | deleted_xid
  42 | old@test.com|    100      |    205        ← version by txn 100, replaced at txn 205
  42 | new@test.com|    205      |    NULL        ← current version

Transaction 210 reads users:
  → Sees all versions where created_xid ≤ 210 AND deleted_xid > 210
  → Gets: new@test.com ✅

Transaction 200 (started before 205) reads users:
  → Sees all versions where created_xid ≤ 200 AND deleted_xid > 200
  → Gets: old@test.com ✅ (snapshot from when txn 200 started)
```

**Key insight:** Readers don't block writers; writers don't block readers. MVCC achieves isolation without read locks.

---

## 💡 Examples

### Repeatable Read in Action

```sql
-- Session A (transaction starts)
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- Returns: 1000

-- Session B (concurrent transaction)
BEGIN;
UPDATE accounts SET balance = 500 WHERE id = 1;
COMMIT;

-- Session A (still in same transaction)
SELECT balance FROM accounts WHERE id = 1;
-- Returns: 1000 (same snapshot! Repeatable Read) ✅

COMMIT;

-- New transaction in Session A
BEGIN;
SELECT balance FROM accounts WHERE id = 1;
-- Returns: 500 (now sees Session B's committed change) ✅
```

### Lost Update — How to Prevent

```sql
-- Bad: Read-Modify-Write without lock (lost update possible)
SELECT balance FROM accounts WHERE id = 1;  -- returns 1000
-- Application code: new_balance = 1000 - 200 = 800
UPDATE accounts SET balance = 800 WHERE id = 1;  -- concurrent txn may do same!

-- Fix 1: SELECT FOR UPDATE (pessimistic locking)
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;  -- acquires row lock
-- Other transactions block on this row until COMMIT
UPDATE accounts SET balance = balance - 200 WHERE id = 1;
COMMIT;

-- Fix 2: Optimistic locking (compare-and-swap)
SELECT balance, version FROM accounts WHERE id = 1;
-- Returns: balance=1000, version=5
UPDATE accounts SET balance = 800, version = 6
  WHERE id = 1 AND version = 5;  -- fails if concurrent update changed version
-- If 0 rows updated → retry
```

### Deadlock

```sql
-- Transaction A:
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- locks row 1
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- waits for row 2

-- Transaction B (concurrent):
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;   -- locks row 2
UPDATE accounts SET balance = balance + 50 WHERE id = 1;   -- waits for row 1

-- DEADLOCK: A waits for B, B waits for A
-- Database detects cycle and aborts one transaction (usually the newer one)
-- Application must retry the aborted transaction
```

---

## 🌍 Real-World Cases

| System | Isolation Strategy |
|---|---|
| **PostgreSQL** | MVCC; Read Committed default; Serializable via SSI (Serializable Snapshot Isolation) |
| **MySQL/InnoDB** | MVCC + gap locks for Repeatable Read; prevents phantom reads without full serializable |
| **Google Spanner** | Serializable by default, globally distributed; uses TrueTime for external consistency |
| **CockroachDB** | Serializable isolation using MVCC + distributed consensus |
| **MongoDB** | MVCC introduced in v4.0; default Read Committed for distributed txns |

### Case Study: Google Spanner's External Consistency

Spanner achieves **linearizability** (stronger than serializable) across globally distributed data centers:
- Uses **TrueTime API** (GPS + atomic clocks in each datacenter)
- Every transaction gets a globally unique timestamp with bounded uncertainty
- Reads see all transactions that committed before the read's timestamp
- "External consistency" = if Txn B starts after Txn A commits, B sees A's writes — globally, across DCs

---

## ❓ Interview Questions

1. Explain ACID. What does each letter mean in practice?
2. What is the difference between Read Committed and Repeatable Read?
3. What is MVCC and how does it allow reads to not block writes?
4. What is a phantom read and which isolation level prevents it?
5. What is optimistic vs pessimistic locking? When would you use each?
6. What is a deadlock? How do databases detect and resolve them?
7. What is 2-Phase Locking (2PL)?

---

## 🔗 Related Topics

- [Storage Engines](./01-storage-engines.md) — WAL implements durability
- [Distributed Transactions](../03-distributed-systems/03-distributed-transactions.md) — ACID across multiple DBs
- [Consistency Models](../03-distributed-systems/01-consistency-models.md) — distributed analogue of isolation levels

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 7: Transactions (**essential reading**)
- 🎥 [Hussein Nasser — Database Transactions](https://www.youtube.com/watch?v=AcqtAEzuoj0)
- 🎥 [Arpit Bhayani — MVCC](https://www.youtube.com/watch?v=xmiT7-bS6tM)
- 🌐 [PostgreSQL MVCC docs](https://www.postgresql.org/docs/current/mvcc.html)
