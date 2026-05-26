# Consistency Models

> **Track:** System Design → Distributed Systems  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

In a distributed system with multiple replicas, when you write to one node and immediately read from another, what do you see? The answer depends on the **consistency model** — the contract the system makes with the application about what reads are guaranteed to return.

Different use cases need different guarantees:
- Banking: must see the absolute latest balance → strong consistency
- Social likes counter: a few seconds of staleness is fine → eventual consistency
- User's own settings: "I just saved this, I must see it" → read-your-writes

---

## 📖 Consistency Models (Strongest to Weakest)

### 1. Linearizability (Strongest)

**The illusion of a single copy of data.** Every operation appears to take effect instantly at some point between its invocation and response.

```
Time:   ──────────────────────────────────────────────→
Write x=1 starts      Write completes
    [────────────────────────]
                         Read starts    Read returns
                              [──────────────────]
                              → Must return 1 (or later value)

After write completes, ANY read from ANY node must return 1 (or newer value).
```

**Used by:** Single-node databases, etcd, ZooKeeper, Google Spanner  
**Cost:** High — requires coordination (every write must go to quorum before responding)

### 2. Sequential Consistency

All operations appear to execute in the same sequential order — but not necessarily in real time.

```
Process A writes: x=1, then x=2
Process B reads:  x=2, then x=1   ← ILLEGAL in sequential consistency (out of A's order)
Process B reads:  x=1, then x=2   ← legal (A's order preserved, just delayed)

Does NOT require: reads to reflect the most recent write in wall-clock time
```

### 3. Causal Consistency

Operations that are causally related (A caused B) must be seen in order by all processes. Unrelated operations may be seen in different orders.

```
A writes: post "Hello" → causes → A writes: post "I changed my mind, ignore that"

B must see "Hello" BEFORE "I changed my mind"
C must see "Hello" BEFORE "I changed my mind"

But unrelated writes (by different users) can appear in any order.
```

**Used by:** MongoDB with causal sessions, some distributed databases

### 4. Read-Your-Writes (Session Consistency)

After you write a value, you will always see that value (or a newer one) in subsequent reads — from YOUR perspective.

```
User updates avatar:
  Write → Replica A
  Immediately loads profile → reads from Replica B (which hasn't synced yet)
  → Sees OLD avatar ❌ (violates read-your-writes)

With read-your-writes:
  After writing to A, route this user's reads to A (or wait for B to sync)
  → Always sees own latest write ✅
```

**Used by:** Most user-facing systems (session-based routing or sticky reads)

### 5. Monotonic Reads

If you read a value, you will never see an older value in a subsequent read.

```
Alice reads from Replica A: post count = 100
Alice reads from Replica B (behind): post count = 95  ← VIOLATION

With monotonic reads:
  If you've seen value at timestamp T, never show values older than T
  → Route user to consistent replica or track minimum seen offset
```

### 6. Eventual Consistency (Weakest, most available)

Given no new updates, all replicas will **eventually** converge to the same value. No guarantee about when.

```
Write x=1 to Replica A.
Read from Replica B might return:
  x=0 (old value)    ← possible
  x=1 (latest value) ← possible
Both are valid under eventual consistency.

Eventually: Replica B syncs → returns x=1
```

**Used by:** Cassandra (default), DynamoDB (default), DNS, CDN caches

---

## 🔑 The Hierarchy

```
Linearizability  ←  strongest, most expensive
Sequential
Causal
Monotonic Reads + Read-Your-Writes  }  often combined into "session guarantees"
Eventual         ←  weakest, most available
```

---

## 💡 Examples

### Eventual Consistency: DNS

```
You update your domain's A record from 1.2.3.4 → 5.6.7.8.

DNS propagation is eventually consistent:
  Some users resolve → 5.6.7.8 (new) ✅
  Other users (cached TTL) → 1.2.3.4 (old) 
  
After TTL expires everywhere → all users see 5.6.7.8
This is by design — DNS prioritizes availability and performance over consistency.
```

### Linearizability: Bank Balance

```
Alice has $100. Tries to buy item A ($80) and item B ($60) simultaneously:

Request A: read balance → $100, check $100 ≥ $80 → OK, deduct $80 → balance $20
Request B: read balance → $100, check $100 ≥ $60 → OK, deduct $60 → balance $40

Result: Alice spent $140 but only had $100!

With linearizability:
  One request executes atomically before the other.
  Request A wins: balance → $20
  Request B: read $20, check $20 ≥ $60 → FAIL ✅
```

---

## 🌍 Real-World Cases

| System | Consistency Model | Reason |
|---|---|---|
| **Spanner** | Linearizable (external consistency) | Financial data, global consistency |
| **DynamoDB** (default) | Eventual consistency | Shopping cart, profile data |
| **DynamoDB** (strongly consistent) | Linearizable (for extra cost) | Order-critical data |
| **Cassandra** | Tunable (eventual → strong with W+R>N) | Flexibility by use case |
| **Redis** (single) | Linearizable (single node) | Cache operations |
| **Redis** (Cluster) | Eventually consistent (async replication) | Performance priority |
| **MongoDB** | Causal consistency via sessions | Social graph, user timelines |

---

## ❓ Interview Questions

1. What is linearizability? How is it different from serializability?
2. What is eventual consistency? Give a real-world example.
3. What is "read-your-writes" and why do users care about it?
4. How does CAP theorem relate to consistency models?
5. Cassandra uses eventual consistency — how does it still handle quorum reads?
6. If a user updates their password and immediately logs in, what consistency model is needed?

---

## 🔗 Related Topics

- [CAP Theorem](../01-fundamentals/05-cap-theorem.md) — consistency vs availability trade-off
- [Transactions & Isolation](../02-database-internals/05-transactions-isolation.md) — database-level consistency
- [Consensus (Raft/Paxos)](./02-replication-consensus.md) — how to achieve strong consistency
- [Database Replication](../02-database-internals/04-replication.md) — where consistency models are applied

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 9: Consistency and Consensus
- 📄 [Jepsen — consistency models](https://jepsen.io/consistency) — best visual taxonomy
- 🎥 [Martin Kleppmann — Distributed Systems Lecture 7](https://www.youtube.com/watch?v=UEAMfLPZZhE)
- 📄 [Consistency models — Herlihy & Wing 1990](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
