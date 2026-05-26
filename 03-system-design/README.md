# ⚙️ System Design & Architecture

> Everything you need to go from zero to senior-level system design — distributed systems, databases, scaling, architecture patterns, and real-world case studies.

---

## 🗺️ Track Overview

```
03-system-design/
├── 01-fundamentals/          Core building blocks every system uses
├── 02-database-internals/    How databases actually work under the hood
├── 03-distributed-systems/   Theory behind distributed & fault-tolerant systems
├── 04-architecture-patterns/ Macro-level patterns for building production systems
└── 05-case-studies/          Full end-to-end design of real systems
```

---

## 📑 01 · Fundamentals

| # | Topic | Key Concepts |
|---|---|---|
| [01](./01-fundamentals/01-scalability.md) | Scalability | Vertical vs horizontal, stateless design, bottleneck analysis |
| [02](./01-fundamentals/02-load-balancing.md) | Load Balancing | Algorithms (round-robin, least-conn, IP hash), L4 vs L7, health checks |
| [03](./01-fundamentals/03-caching.md) | Caching | Cache-aside, write-through, write-behind, LRU, Redis |
| [04](./01-fundamentals/04-database-sharding.md) | Sharding & Partitioning | Hash/range sharding, consistent hashing, hot spots |
| [05](./01-fundamentals/05-cap-theorem.md) | CAP Theorem | CP vs AP, PACELC, consistency models |
| [06](./01-fundamentals/06-message-queues.md) | Message Queues | Kafka vs RabbitMQ, pub-sub, consumer groups, backpressure |
| [07](./01-fundamentals/07-cdn-and-storage.md) | CDN & Object Storage | Edge caching, S3, push vs pull CDN |
| [08](./01-fundamentals/08-consistent-hashing.md) | Consistent Hashing | Virtual nodes, ring topology, minimal remapping |
| [09](./01-fundamentals/09-rate-limiting.md) | Rate Limiting | Token bucket, sliding window, leaky bucket |
| [10](./01-fundamentals/10-proxies-and-gateways.md) | Proxies & API Gateways | Forward/reverse proxy, API gateway responsibilities |

---

## 📑 02 · Database Internals

| # | Topic | Key Concepts |
|---|---|---|
| [01](./02-database-internals/01-storage-engines.md) | Storage Engines | B-tree vs LSM-tree, InnoDB, RocksDB, write/read amplification |
| [02](./02-database-internals/02-indexing.md) | Indexing Deep Dive | B-tree index, composite, covering, partial, hash, GIN/GiST |
| [03](./02-database-internals/03-query-optimization.md) | Query Optimization | EXPLAIN, join strategies, index selection, statistics |
| [04](./02-database-internals/04-replication.md) | Database Replication | Single-leader, multi-leader, leaderless, replication lag |
| [05](./02-database-internals/05-transactions-isolation.md) | Transactions & Isolation | ACID, isolation levels, dirty read, phantom read, MVCC |
| [06](./02-database-internals/06-nosql-internals.md) | NoSQL Internals | Document, wide-column, key-value, graph — how each stores data |
| [07](./02-database-internals/07-connection-pooling.md) | Connection Pooling | Why pools, pool sizing formula, PgBouncer |

---

## 📑 03 · Distributed Systems

| # | Topic | Key Concepts |
|---|---|---|
| [01](./03-distributed-systems/01-consistency-models.md) | Consistency Models | Strong, causal, eventual, read-your-writes, monotonic reads |
| [02](./03-distributed-systems/02-replication-consensus.md) | Consensus (Raft & Paxos) | Leader election, log replication, quorum, split-brain |
| [03](./03-distributed-systems/03-distributed-transactions.md) | Distributed Transactions | 2PC, 3PC, saga pattern, TCC |
| [04](./03-distributed-systems/04-time-and-ordering.md) | Time & Ordering | Lamport clocks, vector clocks, TrueTime |
| [05](./03-distributed-systems/05-gossip-protocol.md) | Gossip Protocol | Epidemic dissemination, membership, failure detection |
| [06](./03-distributed-systems/06-leader-election.md) | Leader Election | Bully algorithm, Zookeeper, etcd |
| [07](./03-distributed-systems/07-failure-modes.md) | Failure Modes | Network partitions, Byzantine faults, cascading failures |

---

## 📑 04 · Architecture Patterns

| # | Topic | Key Concepts |
|---|---|---|
| [01](./04-architecture-patterns/01-microservices.md) | Microservices | Decomposition, service communication, data ownership |
| [02](./04-architecture-patterns/02-event-driven.md) | Event-Driven Architecture | Events vs commands, event bus, eventual consistency |
| [03](./04-architecture-patterns/03-cqrs.md) | CQRS | Command/query separation, read models, projections |
| [04](./04-architecture-patterns/04-event-sourcing.md) | Event Sourcing | Append-only log, replaying events, snapshots |
| [05](./04-architecture-patterns/05-saga-pattern.md) | Saga Pattern | Choreography vs orchestration, compensating transactions |
| [06](./04-architecture-patterns/06-circuit-breaker.md) | Circuit Breaker | States (closed/open/half-open), Hystrix, Resilience4j |
| [07](./04-architecture-patterns/07-api-gateway.md) | API Gateway | Routing, auth, rate limiting, aggregation |
| [08](./04-architecture-patterns/08-service-mesh.md) | Service Mesh | Sidecar proxy, mTLS, observability, Istio |
| [09](./04-architecture-patterns/09-strangler-fig.md) | Strangler Fig | Migrating monolith to microservices incrementally |

---

## 📑 05 · Case Studies

| # | System | Key Challenges |
|---|---|---|
| [01](./05-case-studies/01-url-shortener.md) | URL Shortener | Encoding, redirect, analytics |
| [02](./05-case-studies/02-twitter-feed.md) | Twitter / News Feed | Fan-out on write/read, celebrity problem |
| [03](./05-case-studies/03-youtube.md) | YouTube / Video Platform | Upload pipeline, encoding, CDN, recommendations |
| [04](./05-case-studies/04-uber.md) | Uber / Ride Sharing | Real-time location, geohash, driver matching |
| [05](./05-case-studies/05-whatsapp.md) | WhatsApp / Chat | WebSockets, message delivery guarantees, E2E encryption |
| [06](./05-case-studies/06-rate-limiter.md) | Distributed Rate Limiter | Token bucket, Redis, sliding window counter |
| [07](./05-case-studies/07-search-autocomplete.md) | Search Autocomplete | Trie, top-k, distributed prefix cache |
| [08](./05-case-studies/08-notification-system.md) | Notification System | Push, SMS, email, fan-out, deduplication |

---

## 🎯 Interview Framework

```
1. CLARIFY (5 min)
   ✓ Functional requirements: what MUST it do?
   ✓ Non-functional: scale? latency? availability? consistency?
   ✓ Constraints: what tech, what budget?

2. ESTIMATE (3 min)
   ✓ Users: DAU / MAU
   ✓ QPS: reads vs writes
   ✓ Storage: how much data per day/year
   ✓ Bandwidth

3. HIGH-LEVEL DESIGN (10 min)
   ✓ Draw: client → LB → services → DB
   ✓ Identify main data flows

4. DEEP DIVE (15 min)
   ✓ Pick 2-3 hardest components
   ✓ Schema design, key algorithms, bottlenecks

5. TRADE-OFFS (5 min)
   ✓ CAP: what did you sacrifice?
   ✓ Single points of failure
   ✓ What breaks at 10x scale?
```

---

## 📚 Core Resources

- 📖 ⭐ *Designing Data-Intensive Applications* — Martin Kleppmann
- 📖 ⭐ *System Design Interview* Vol 1 & 2 — Alex Xu
- 📖 *Building Microservices* — Sam Newman
- 📖 *Release It!* — Michael Nygard (stability patterns)
- 🎥 [ByteByteGo](https://www.youtube.com/@ByteByteGo) — Alex Xu's channel
- 🎥 [Gaurav Sen](https://www.youtube.com/@gkcs)
- 🎥 [Hussein Nasser](https://www.youtube.com/@hnasr) — DB internals, protocols
- 🎥 [Arpit Bhayani](https://www.youtube.com/@AsliEngineering) — deep technical dives
- 🌐 [highscalability.com](http://highscalability.com)
- 🌐 [Martin Fowler's blog](https://martinfowler.com)
