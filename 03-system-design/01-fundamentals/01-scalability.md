# Scalability

> **Track:** System Design → Fundamentals  
> **Difficulty:** Beginner → Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

A system that works for 100 users often collapses at 100,000. Without intentional scalability design:
- Response times spike under load
- The database becomes the single bottleneck
- Servers run out of memory/CPU
- Deployments require downtime
- Adding more servers doesn't automatically help

---

## 📖 Theory & Purpose

**Scalability** = a system's ability to handle growing amounts of work by adding resources.

### Vertical Scaling (Scale Up)
Add more power to a single machine: more RAM, faster CPU, bigger SSD.

```
Before:  [Server: 4 CPU, 16GB RAM]
After:   [Server: 32 CPU, 256GB RAM]
```

**Pros:** Simple, no code changes, no distributed system complexity  
**Cons:** Hard limit (biggest machine available), expensive, single point of failure, requires downtime

### Horizontal Scaling (Scale Out)
Add more machines. Distribute the load.

```
Before:  [Server A]
After:   [Server A] [Server B] [Server C] [Server D]
             ↑           ↑           ↑           ↑
                   [Load Balancer]
```

**Pros:** Theoretically unlimited, fault-tolerant, cheap commodity hardware  
**Cons:** Complexity — sessions, state, distributed coordination

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Stateless server** | Server holds no client session data — any server can handle any request |
| **Stateful server** | Server remembers client state — requests must go to same server (sticky session) |
| **Bottleneck** | The slowest component that limits overall throughput |
| **Throughput** | Requests processed per second (QPS / RPS) |
| **Latency** | Time to process a single request (ms) |
| **Elasticity** | Auto-scale up/down based on current load |
| **Idempotency** | Same operation applied multiple times = same result (needed for retries in distributed systems) |

---

## 💡 The Stateless Design Principle

The key to horizontal scaling is making servers **stateless**. Move all state out of the server:

```
❌ Stateful — hard to scale:
   User logs in → session stored on Server A → next request MUST go to Server A

✅ Stateless — easy to scale:
   User logs in → JWT token issued → client sends token with every request
                                   → any server can verify the JWT
```

Where state goes instead:
- **Sessions** → Redis (shared session store)
- **Files/uploads** → S3 / Object Storage
- **User data** → Database
- **Caches** → Redis/Memcached cluster

---

## 📐 How to Find Your Bottleneck

Use the **USE Method** (Utilization, Saturation, Errors) for each resource:

```
CPU:     Is it near 100%? Check for CPU-bound tasks (encoding, compression, crypto)
Memory:  Is the process swapping to disk? Check for memory leaks
I/O:     Is disk read/write maxed? Check slow queries, missing indexes
Network: Is bandwidth saturated? Large payloads? Too many connections?
DB:      Is query latency > 10ms? Missing indexes? Lock contention?
```

### Typical Bottleneck Progression at Scale

```
Stage 1 (1K users):    Single server + single DB — fine
Stage 2 (10K users):   DB reads saturate → add read replicas + caching
Stage 3 (100K users):  Web tier saturates → horizontal scaling + load balancer
Stage 4 (1M users):    DB writes saturate → sharding; CDN for static assets
Stage 5 (10M+ users):  Geography → multi-region; microservices decomposition
```

---

## 🌍 Real-World Cases

| Company | Scaling Story |
|---|---|
| **Twitter** | Started as a Ruby on Rails monolith on a single server. Rewrote core services in Scala/Java, decomposed into microservices, adopted Kafka for fan-out |
| **Instagram** | Handled 1M users with 3 engineers and minimal servers — PostgreSQL, Redis, Django. Horizontal scaling + Postgres sharding |
| **Stack Overflow** | Serves 1.3B pageviews/month with ~9 web servers + SQL Server. Contrary to microservices trend: aggressive caching + vertical scaling |
| **Slack** | Scaled WebSocket connections by moving from Node.js to a dedicated connection service; sharded channels across data centers |

### Case Study: How Instagram Scaled

Instagram's key decisions:
1. **PostgreSQL** sharded by `user_id` — each shard on its own server
2. **Redis** for follower graph, activity feed
3. **Cassandra** for ephemeral data
4. **Amazon S3 + CloudFront** for all media
5. **Stateless Django servers** — any server handles any request
6. **pgBouncer** for connection pooling (PostgreSQL can't handle 1000s of direct connections)

---

## ❓ Interview Questions

1. What is the difference between vertical and horizontal scaling? When would you choose each?
2. Why do stateless servers scale better than stateful ones?
3. How would you scale a system from 10K to 10M users? Walk through each stage.
4. What is the USE Method and how do you use it to find bottlenecks?
5. How do you handle user sessions when scaling horizontally?
6. When does horizontal scaling NOT solve the problem? (DB write bottleneck, single shard hot spot)

---

## 🔗 Related Topics

- [Load Balancing](./02-load-balancing.md) — distributes traffic across horizontal servers
- [Caching](./03-caching.md) — reduces load on bottleneck components
- [Database Sharding](./04-database-sharding.md) — scales the database horizontally

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 1: Reliable, Scalable, Maintainable
- 🎥 [Gaurav Sen — How to scale a web app](https://www.youtube.com/watch?v=hnpzNAPiC0E)
- 🌐 [highscalability.com/instagram](http://highscalability.com/blog/2012/4/16/instagram-architecture-update-whats-new-with-instagram.html)
- 📄 [The USE Method — Brendan Gregg](https://www.brendangregg.com/usemethod.html)
