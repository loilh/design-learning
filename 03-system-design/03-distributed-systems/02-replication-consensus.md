# Consensus: Raft & Paxos

> **Track:** System Design → Distributed Systems  
> **Difficulty:** Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

In a distributed system, multiple nodes need to **agree on a single value** (e.g. who is the leader, what was the last committed log entry) even when some nodes crash or messages are lost.

Without consensus:
```
Node A thinks the leader is Node 1
Node B thinks the leader is Node 2
Both leaders accept writes → two diverged histories → data corruption (split-brain)
```

Consensus algorithms solve this: they guarantee all non-faulty nodes agree on the same value, even in the presence of failures.

---

## 📖 Theory: What Consensus Guarantees

A consensus algorithm must satisfy:
```
1. Agreement:     All non-faulty nodes decide the same value
2. Validity:      The decided value was proposed by some node (not invented)
3. Termination:   All non-faulty nodes eventually decide (liveness)
4. Fault tolerance: Works as long as a majority (quorum) of nodes is alive
```

With N nodes, a consensus algorithm tolerates **⌊(N-1)/2⌋ failures**:
- 3 nodes → tolerate 1 failure
- 5 nodes → tolerate 2 failures
- 7 nodes → tolerate 3 failures

---

## 📖 Raft (The Understandable One)

Raft is designed to be easier to understand than Paxos while providing the same guarantees. Used by: **etcd, CockroachDB, TiKV, Consul, InfluxDB**.

### Raft Roles

```
Every node is one of:
  Leader    — handles all client requests; sends heartbeats; replicates log
  Follower  — passive; responds to leader; votes in elections
  Candidate — running for election after suspecting leader failed
```

### The 3 Problems Raft Solves

#### 1. Leader Election

```
Start: all nodes are Followers
Each Follower has an election timeout (150-300ms, random)

Node A's timer fires first:
  → A becomes Candidate
  → A increments its term (term = epoch, monotonically increasing)
  → A votes for itself
  → A sends RequestVote to all other nodes

Nodes B, C receive RequestVote:
  → If they haven't voted this term AND A's log is at least as up-to-date:
     → Vote YES
  → If A gets majority of votes → A becomes Leader

A (Leader) sends heartbeats every 50ms → resets followers' election timers
If followers don't receive heartbeat → start new election
```

#### 2. Log Replication

```
Client request: "SET x=5"

Leader A:
  1. Appends entry to own log: [index=42, term=3, cmd="SET x=5"]
  2. Sends AppendEntries to all followers
  3. Followers append to their logs
  4. Once majority ACK → Leader marks entry COMMITTED
  5. Leader responds to client: "OK"
  6. Leader notifies followers: "entry 42 is committed"
  7. Followers apply to state machine

Raft guarantee: A log entry is safe once it's committed
  = majority of nodes have it = can survive minority failure
```

#### 3. Safety: Why Only Up-to-Date Leaders Win

```
Scenario: Node A has entries 1-100. Node B has entries 1-95 (missed 95-100).

If B becomes leader, entries 96-100 are LOST.

Raft prevents this: A node only votes for a candidate if the candidate's log
is AT LEAST as up-to-date (by term, then by index).
→ Only nodes with all committed entries can become leader ✅
```

### Raft Quorum Example

```
Cluster: A (leader), B, C, D, E  (5 nodes, majority = 3)

Client writes "x=1":
  A writes to log
  A → B: AppendEntries (B ACKs)
  A → C: AppendEntries (C ACKs)
  A → D: AppendEntries (D crashes)
  A → E: AppendEntries (E is partitioned)

A has 3 ACKs (A + B + C) → majority ✅ → COMMIT → respond to client

D and E will catch up when they reconnect.
```

---

## 📖 Paxos (The Original)

Paxos was the first practical consensus algorithm (Leslie Lamport, 1989). It's harder to understand and implement, but more flexible.

### Paxos Roles
- **Proposer** — proposes values
- **Acceptor** — votes on proposals  
- **Learner** — learns the chosen value

### Two-Phase Protocol

```
Phase 1 — Prepare:
  Proposer sends Prepare(n) to majority of Acceptors
  Acceptors: "I promise not to accept proposals with ID < n"
             "Here is the highest proposal I've accepted so far"

Phase 2 — Accept:
  If Proposer gets majority responses:
    Proposer sends Accept(n, value) to majority
    Value = highest-numbered previously accepted value (or proposer's own)
  Acceptors accept if ID ≥ their promise

Value is chosen when majority of Acceptors accept the same (n, value)
```

### Paxos vs Raft

| | Raft | Paxos |
|---|---|---|
| **Understandability** | Designed to be simple | Notoriously hard to implement correctly |
| **Leader** | Strong leader — all through leader | No required leader (Multi-Paxos adds it) |
| **Log** | Structured as ordered log | More general value agreement |
| **Production use** | etcd, CockroachDB, Consul | Google Chubby, Zookeeper (inspired) |
| **Variants** | Raft (single paper) | Basic, Multi-Paxos, Fast Paxos, Flexible Paxos |

---

## 🌍 Real-World Cases

| System | Consensus Algorithm | Used For |
|---|---|---|
| **etcd** | Raft | Kubernetes cluster state, service discovery |
| **CockroachDB** | Raft (per range) | Distributed SQL; each shard has its own Raft group |
| **TiKV / TiDB** | Raft | Distributed key-value store (TiDB's storage layer) |
| **Consul** | Raft | Service mesh, leader election, K/V store |
| **ZooKeeper** | ZAB (Zookeeper Atomic Broadcast, inspired by Paxos) | Distributed coordination, Kafka metadata |
| **Google Chubby** | Paxos | Distributed lock service; used by Bigtable, Spanner |
| **Kafka (KRaft)** | Raft | Replaced ZooKeeper for Kafka metadata management |

### Case Study: etcd and Kubernetes

Kubernetes stores all cluster state in **etcd** (cluster config, pod specs, service endpoints, etc.):

```
Kubernetes API Server ──writes──→ etcd cluster (3 or 5 nodes)
                      ←reads───  All reads/writes through leader

etcd uses Raft:
  3 nodes → 1 failure tolerated
  5 nodes → 2 failures tolerated (recommended for production)

If etcd leader fails:
  1. Followers detect missing heartbeat (200-1000ms)
  2. Election starts → new leader in ~500ms
  3. Kubernetes API briefly unavailable during election
  4. Normal operation resumes
```

---

## ❓ Interview Questions

1. What problem does consensus solve? Why can't you just use a database for this?
2. Explain Raft's leader election process
3. What is a "split-brain" scenario and how does Raft prevent it?
4. Why does Raft require a majority (quorum) rather than all nodes to commit?
5. What is the difference between Raft and Paxos?
6. How many node failures can a 5-node Raft cluster tolerate?
7. How does etcd use Raft in Kubernetes?

---

## 🔗 Related Topics

- [Database Replication](../02-database-internals/04-replication.md) — consensus powers leader election
- [Leader Election](./06-leader-election.md) — practical patterns built on consensus
- [Distributed Transactions](./03-distributed-transactions.md) — 2PC also requires agreement
- [CAP Theorem](../01-fundamentals/05-cap-theorem.md) — consensus achieves CP

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 9: Consistency and Consensus (**critical**)
- 🎥 [Martin Kleppmann — Raft lecture (Cambridge)](https://www.youtube.com/watch?v=IPnesACkl_Q)
- 📄 [Raft paper: In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)
- 🌐 [Raft visualization](https://raft.github.io) — interactive demo
- 📄 [Paxos Made Simple — Lamport](https://www.microsoft.com/en-us/research/publication/paxos-made-simple/)
