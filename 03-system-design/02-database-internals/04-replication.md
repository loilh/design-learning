# Database Replication

> **Track:** System Design → Database Internals  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

A single database instance is:
- A **single point of failure** — if it crashes, the system is down
- A **read bottleneck** — all reads and writes contend on one machine
- A **latency problem** for global users — one DC far from most users

Replication copies data to multiple nodes to provide **fault tolerance**, **read scaling**, and **geographic distribution**.

---

## 📖 Replication Architectures

### 1. Single-Leader (Leader-Follower / Master-Replica)

```
         Writes
           │
    ┌──────▼──────┐
    │   Leader    │  ← All writes go here
    │  (Primary)  │
    └──────┬──────┘
           │ replication stream (WAL / binlog)
    ┌──────┼──────────────┐
    ▼      ▼              ▼
┌───────┐ ┌───────┐ ┌───────┐
│Replica│ │Replica│ │Replica│  ← All reads can go here
│  (A)  │ │  (B)  │ │  (C)  │
└───────┘ └───────┘ └───────┘
```

**Writes:** Leader only  
**Reads:** Leader or any replica  
**Used by:** PostgreSQL streaming replication, MySQL binlog replication, MongoDB replica sets

**How it works (WAL-based):**
1. Leader writes change to WAL
2. Follower connects to leader and streams WAL
3. Follower replays WAL → stays in sync

### 2. Multi-Leader (Multi-Master)

Multiple nodes accept writes; they replicate to each other.

```
DC East (Leader A) ←──── replicate ────→ DC West (Leader B)
    ↓ writes                                   ↓ writes
Local users                               Local users
```

**Pros:** Write availability even if one DC goes down; lower write latency for each region  
**Cons:** **Write conflicts** — what if two leaders update the same row simultaneously?

**Conflict resolution strategies:**
- Last-write-wins (LWW) — use timestamp; risk data loss
- Merge — application-specific logic
- CRDT — data structures that merge automatically
- Custom conflict handler — user resolves on next read

### 3. Leaderless (Dynamo-style)

All replicas accept writes. Client writes to multiple replicas using quorum:

```
Client writes (user:42, name=Loi):
  Sends to Replica 1 ✅
  Sends to Replica 2 ✅
  Sends to Replica 3 ✅

Write success if W replicas acknowledge (W = write quorum)
Read success if R replicas respond and reconcile (R = read quorum)

With N=3, W=2, R=2:
  W + R = 4 > N = 3 → strong consistency guaranteed
```

**Used by:** Cassandra, DynamoDB, Riak, Voldemort  
**Read repair:** On read, if a replica has stale data, update it from the most recent response

---

## 🔑 Replication Lag

Asynchronous replication (most common) means followers are slightly behind the leader:

```
t=0:  Leader writes row (user email = new@test.com)
t=0:  Leader responds "OK" to client
t=50ms: Follower receives and applies the WAL change

In those 50ms: READ from follower returns old email!
```

### Replication Lag Problems

**Read-after-write inconsistency:**
```
User updates profile photo.
Client immediately reads profile from replica → sees old photo!

Solutions:
  1. Read own writes from leader for 1 minute after any write
  2. Store write timestamp in cookie; read from leader until replica catches up
  3. Sticky sessions — same user always reads from same replica
```

**Monotonic Reads:**
```
User reads from Replica A (offset 1000) → sees message
User reads from Replica B (offset 950)  → message gone! (time moving backward)

Solution: Route user to same replica (session-based routing)
```

---

## 💡 Failover

When the leader fails:

```
1. Detecting failure:
   Timeout-based: if no heartbeat from leader for 30s → suspect failure
   Quorum-based: majority of replicas must agree leader is dead

2. Electing new leader:
   Most up-to-date replica becomes leader (highest replication offset)
   Requires consensus among replicas → Raft or Paxos

3. Reconfiguring clients:
   Update DNS / load balancer / ZooKeeper to point to new leader
   Old leader, if it comes back, must become a follower

Risks:
  - Split-brain: old leader doesn't know it was replaced → two leaders writing
  - Data loss: if async replication, newly elected leader may not have latest writes
```

---

## 🌍 Real-World Cases

| System | Replication Model |
|---|---|
| **PostgreSQL** | Streaming replication (WAL shipping); synchronous or async per-standby setting |
| **MySQL** | Binary log (binlog) replication; semi-synchronous available |
| **Cassandra** | Leaderless; tunable consistency (W+R>N or not) |
| **MongoDB** | Replica sets (single-leader) with Raft-based election |
| **DynamoDB** | Multi-leader across AZs; eventual consistency default, strongly consistent option |

### Case Study: GitHub's MySQL Replication

GitHub runs MySQL with single-leader replication:
- **Orchestrator** monitors all MySQL instances and handles failover automatically
- Uses **semi-synchronous replication** for critical data: leader waits for at least one follower to acknowledge before committing
- **pt-heartbeat** measures replication lag continuously
- Acceptable lag threshold: < 10 seconds; alert if > 30s
- During failover: ~30-60 seconds of downtime (automation handles promotion)

---

## ❓ Interview Questions

1. What is the difference between single-leader and leaderless replication?
2. What is replication lag and what problems does it cause?
3. How do you implement "read your own writes" with replication?
4. What is split-brain in a database cluster and how do you prevent it?
5. What is the difference between synchronous and asynchronous replication? Trade-offs?
6. How does Cassandra achieve availability with leaderless replication?
7. If a replica falls behind by 5 minutes, what queries should you NOT run against it?

---

## 🔗 Related Topics

- [CAP Theorem](../01-fundamentals/05-cap-theorem.md) — replication is where CP vs AP matters most
- [Consensus (Raft/Paxos)](../03-distributed-systems/02-replication-consensus.md) — leader election after failover
- [Consistency Models](../03-distributed-systems/01-consistency-models.md) — replication lag = eventual consistency

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 5: Replication (**must read**)
- 🎥 [Arpit Bhayani — Database Replication](https://www.youtube.com/watch?v=yIG3-V6_SbE)
- 🌐 [PostgreSQL replication docs](https://www.postgresql.org/docs/current/warm-standby.html)
- 📄 [Dynamo paper — Amazon's leaderless DB](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
