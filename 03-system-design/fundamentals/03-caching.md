# Caching

> **Category:** System Design — Fundamentals  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without caching:
- Every request hits the database → high latency (10–50ms per query)
- Database becomes the bottleneck under load
- Same expensive computation runs thousands of times
- Cost scales linearly with traffic

With caching, 95%+ of reads can be served in < 1ms from memory, the database stays healthy, and costs drop dramatically.

---

## 📖 Theory & Purpose

A cache is a **faster storage layer** that stores copies of frequently accessed data. The bet: **the same data is requested many times** (temporal locality).

### Cache Hierarchy in a Web System

```
Client
  └─ Browser cache (fastest, free)
       └─ CDN cache (edge, ~10ms globally)
            └─ API server in-memory (e.g. local dict)
                 └─ Distributed cache (Redis, ~1ms)
                      └─ Database (slowest, ground truth)
```

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Cache hit** | Requested data IS in cache — fast path |
| **Cache miss** | Requested data NOT in cache — fall back to DB |
| **Hit rate** | `hits / (hits + misses)` — goal: > 90% |
| **TTL** | Time-to-live — how long before a cache entry expires |
| **Eviction policy** | What to remove when cache is full (LRU, LFU, FIFO) |
| **Cache aside** | App reads cache; on miss, loads from DB and writes to cache |
| **Write-through** | Write to cache AND DB synchronously |
| **Write-behind** | Write to cache, async flush to DB later |
| **Cache stampede** | Many requests miss at once, overwhelming DB |

---

## 💡 Examples

### Cache-Aside Pattern (most common)

```python
def get_user(user_id):
    # 1. Try cache first
    cached = redis.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)          # cache hit ✅

    # 2. Cache miss — load from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # 3. Populate cache for next time (TTL = 1 hour)
    redis.setex(f"user:{user_id}", 3600, json.dumps(user))

    return user                             # cache miss ❌ (first time)
```

### LRU Cache Implementation

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()  # maintains insertion order

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)  # mark as recently used
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict least recently used
```

---

## 🌍 Real-World Cases

| Company | What They Cache | Tool |
|---|---|---|
| **Twitter** | User timelines, tweets, follow graphs | Redis |
| **Facebook** | Social graph edges, profile data | Memcached (TAO) |
| **Netflix** | Video metadata, personalization data | EVCache (Redis-based) |
| **Shopify** | Product/variant data, cart sessions | Redis |
| **Stack Overflow** | Question content, vote counts | Redis |

### Case Study: Twitter Timeline
Twitter generates your home timeline by:
1. For celebrities (10M+ followers): **Don't fan-out on write** (too expensive). Compute at read time.
2. For normal users: **Fan-out on write** — when you tweet, push tweet ID to all followers' timeline caches in Redis
3. Timeline fetch = Redis list lookup, O(1), < 1ms

Without caching timelines in Redis, they'd need to query, sort, and merge data from millions of rows on every page load.

---

## ❓ Interview Questions

### Conceptual
1. What is the difference between cache-aside, write-through, and write-behind?
2. How do you handle cache invalidation? What strategies exist?
3. What is a cache stampede and how do you prevent it? (mutex lock, probabilistic early expiration)
4. Why is cache invalidation called "one of the two hard problems in CS"?
5. Redis vs Memcached — when would you choose each?

### Practical
1. Design a caching layer for an e-commerce product page
2. Implement LRU cache from scratch (classic interview question!)
3. How would you cache a user's social feed that updates frequently?

---

## 🔗 Related Topics

- [Load Balancing](./02-load-balancing.md) — distribute load across cache nodes
- [Database Sharding](./04-database-sharding.md) — complementary strategy
- [CAP Theorem](./05-cap-theorem.md) — caches trade consistency for availability
- [Twitter Feed Case Study](../case-studies/02-twitter-feed.md)

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 5: Replication (covers consistency)
- 📖 *System Design Interview* — Chapter 6: Design a Key-Value Store
- 🎥 [Gaurav Sen — Caching](https://www.youtube.com/watch?v=U3RkDLtS7uY)
- 🌐 [Redis documentation](https://redis.io/docs)
- 🌐 [AWS ElastiCache best practices](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/BestPractices.html)
