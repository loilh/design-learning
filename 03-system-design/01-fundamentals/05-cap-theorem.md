# CAP Theorem

> **Category:** System Design — Fundamentals  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

When you distribute a database across multiple nodes, you get **network partitions** — nodes can't always talk to each other. CAP theorem tells you the fundamental trade-off you must make: you can't have perfect consistency AND perfect availability when a partition happens. You must choose which to sacrifice.

This is essential knowledge for every system design interview.

---

## 📖 Theory & Purpose

**CAP Theorem** (Brewer's Theorem, 2000): A distributed system can guarantee at most **2 of 3** properties simultaneously:

```
C — Consistency
    Every read returns the most recent write (or an error).
    All nodes see the same data at the same time.

A — Availability
    Every request gets a (non-error) response.
    No guarantee it's the most recent data.

P — Partition Tolerance
    The system continues operating even if network
    messages are dropped between nodes.
```

### The Practical Reality
**P is not optional.** Networks fail. You will have partitions. So the real choice is:

```
During a partition, do you choose:
  CP → Consistency + Partition Tolerance
       (sacrifice availability — return errors until partition heals)
  AP → Availability + Partition Tolerance
       (sacrifice consistency — return possibly stale data)
```

### Beyond CAP — PACELC

CAP only covers behavior during partitions. PACELC extends it:

```
If Partition:   choose A or C
Else (normal):  choose L (Latency) or C (Consistency)
```

Most real systems care more about the Else branch — the everyday trade-off between fast (eventual consistency) and consistent (synchronous replication).

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Strong consistency** | Read always returns latest write |
| **Eventual consistency** | All replicas converge to same value *eventually* |
| **Causal consistency** | Reads respect cause-effect relationships |
| **Read-your-writes** | A client always sees its own writes immediately |
| **Quorum** | Majority of nodes must agree (N/2 + 1) |
| **CRDT** | Conflict-free Replicated Data Type — data structures designed for eventual consistency |

---

## 💡 Examples

### CP System Example — Banking Transfer

```
You transfer $100 from Account A to Account B.

Node 1 (Account A) debits $100.
Network partition happens.
Node 2 (Account B) never gets the credit.

CP system behavior:
  → Block all reads of Account B until partition heals
  → Return "service unavailable" rather than show wrong balance
  → No one sees $100 disappear

AP system behavior:
  → Node 2 still responds with old balance (stale)
  → User sees $100 still in Account A AND Account B temporarily
  → Inconsistency until partition heals
```

### Quorum Reads/Writes (Cassandra)

```
3 replica nodes: N1, N2, N3
Write quorum (W=2): write must succeed on 2 nodes before returning
Read quorum  (R=2): read must query 2 nodes before returning

If W + R > N (replicas), you get strong consistency:
  W=2 + R=2 > N=3 → consistent ✅

If W + R ≤ N, you trade consistency for speed:
  W=1 + R=1 ≤ N=3 → eventually consistent, faster ⚡
```

---

## 🌍 Real-World Cases

| System | CAP Choice | Reason |
|---|---|---|
| **ZooKeeper** | CP | Distributed coordination — must be consistent |
| **HBase** | CP | Financial/transactional data |
| **Cassandra** | AP (tunable) | Social, IoT data — availability more important |
| **DynamoDB** | AP (default), CP (optional) | Eventually consistent reads by default; strongly consistent available |
| **Couchbase** | AP | Content, user sessions |
| **PostgreSQL** (single) | CA | Not distributed by default |
| **MongoDB** | CP (default) | Replica set — primary is source of truth |

### Case Study: Amazon DynamoDB
DynamoDB defaults to **eventually consistent reads** (AP):
- Response in ~1ms
- Might return data up to a few seconds old
- 99.99% availability SLA

You can opt into **strongly consistent reads** (CP):
- Slightly higher latency
- Always returns the latest committed data
- Costs 2x read capacity units

Amazon's shopping cart uses eventual consistency — if two devices add items simultaneously, both items show up (last-write-wins or merge). Acceptable trade-off for availability.

---

## ❓ Interview Questions

### Conceptual
1. Explain CAP theorem in plain language with an example
2. Why is P (partition tolerance) not really optional?
3. What is the difference between eventual consistency and strong consistency?
4. How does PACELC improve on CAP theorem?
5. How does a quorum-based system achieve consistency?

### Practical
1. You're designing a banking system — which CAP trade-off do you make and why?
2. You're designing a social media likes counter — which trade-off do you make?
3. Cassandra vs MongoDB — compare their consistency models

---

## 🔗 Related Topics

- [Database Sharding](./04-database-sharding.md) — partitioning affects CAP choices
- [Message Queues](./06-message-queues.md) — async patterns for eventual consistency
- [Caching](./03-caching.md) — caches are AP by nature

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapters 5, 9 (deep dive)
- 🎥 [Martin Kleppmann — CAP theorem talk](https://www.youtube.com/watch?v=gr9pBxNKSrM)
- 🎥 [Gaurav Sen — CAP Theorem](https://www.youtube.com/watch?v=k-Yaq8AHlFA)
- 📄 [Brewer's original paper (2000)](https://dl.acm.org/doi/10.1145/343477.343502)
- 🌐 [jepsen.io](https://jepsen.io) — real-world consistency testing of databases
