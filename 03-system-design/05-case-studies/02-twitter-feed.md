# Case Study: Twitter / News Feed

> **Track:** System Design → Case Studies  
> **Difficulty:** Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Requirements

### Functional
1. Users can post tweets (280 chars + media)
2. Users can follow other users
3. User sees a home timeline (tweets from people they follow, ranked by recency)
4. User sees their own profile timeline
5. Search for tweets by keyword or hashtag

### Non-Functional
- **Scale:** 300M DAU; 500M tweets/day; read-heavy (tweets read 1000x more than written)
- **Latency:** Home timeline < 200ms
- **Availability:** 99.99% — Twitter going down is news
- **Eventual consistency:** 2-3 second delay in timeline is acceptable

### Capacity Estimates
```
Tweets/day:   500M → ~5,800 tweets/sec
Reads:        ~500K req/sec (read:write ≈ 100:1)
Storage:      500M × 140 bytes (text) ≈ 70GB/day text
Media:        30% tweets have images → ~1PB/day (use CDN/S3)
Timeline:     Each user sees ~20 tweets/load → read-heavy
```

---

## 🔑 Core Design Challenge: Fan-Out

When user A (1M followers) posts a tweet, how do 1M followers see it on their timeline?

### Approach 1: Fan-Out on Read (Pull Model)

```
Home timeline request:
  1. Get list of people user follows (followees)
  2. For each followee, get their recent tweets
  3. Merge all tweets sorted by time → show top N

Pro: Write is cheap (just insert tweet)
Con: Read is expensive — must query N timelines + merge
     If following 1000 people → 1000 DB queries per load → too slow
```

### Approach 2: Fan-Out on Write (Push Model)

```
When celebrity posts:
  1. Insert tweet in tweets table
  2. For every follower (1M of them):
     → Push tweet_id to their timeline cache in Redis

Home timeline request:
  1. Read from user's pre-computed timeline cache (Redis list)
  2. Fast! One Redis read → done

Pro: Read is O(1), instant
Con: Write is O(followers) — celebrity with 100M followers = 100M Redis writes
```

### Twitter's Hybrid Approach

```
Regular users (< 1M followers) → Fan-out on write
  Their tweets are pushed to all followers' timeline caches on post.

Celebrities (1M+ followers) → Fan-out on read
  Their tweets are NOT pushed (too expensive).
  At read time: merge pre-computed timeline + celebrity tweets
  
Timeline = Redis cached timeline (from followed regular users)
         + Recent tweets from followed celebrities (fetched at read time)
         + Ranked by time → serve to user
```

---

## 🏗️ Architecture

```
                           ┌──────────────────┐
                           │   CDN (media)    │
                           └──────────────────┘
                                    ↑
Mobile/Web ──→ Load Balancer ──→ API Servers
                                    │
               ┌────────────────────┼──────────────────────┐
               │                    │                      │
          Tweet Writer         Timeline Service       Search Service
               │                    │                      │
       ┌───────┴───┐     ┌──────────┴──────┐        ┌─────┴────┐
       │Tweets DB  │     │ Timeline Cache  │        │Elastic   │
       │(Cassandra)│     │ (Redis Cluster) │        │search    │
       └───────────┘     └─────────────────┘        └──────────┘
               │                    ↑
               └──→ Fan-Out Service ─┘
                    (Kafka consumer)
                    │
               ┌────┴─────┐
               │  Kafka   │  ← tweet events
               └──────────┘
               
Follow Graph: stored in Graph DB or Redis Sets
```

---

## 🗄️ Data Schema

### Tweet Table (Cassandra — write-heavy, time-series)

```sql
CREATE TABLE tweets (
    tweet_id    BIGINT PRIMARY KEY,   -- Snowflake ID (time-sortable)
    user_id     BIGINT,
    content     TEXT,
    media_urls  LIST<TEXT>,
    created_at  TIMESTAMP,
    reply_to    BIGINT,              -- NULL if original tweet
    retweet_of  BIGINT,             -- NULL if original tweet
    like_count  COUNTER,
    retweet_count COUNTER
);
```

### Follow Graph (Redis + Graph DB)

```
Redis Sets for fast fanout:
  "followers:userA" → SET{userB, userC, userD, ...}
  "following:userA" → SET{userX, userY, ...}

Neo4j/Graph DB for complex graph traversal:
  (A)-[:FOLLOWS]->(B) relationships
  Used for: "who else you might know", mutual followers
```

### Timeline Cache (Redis)

```
Key: "timeline:{user_id}"
Value: ZSET (sorted set by tweet timestamp)
  tweet_id_1: score=1748000000
  tweet_id_2: score=1748000100
  tweet_id_3: score=1748000200
  ... (capped at 800 entries)

Read: ZREVRANGE timeline:{user_id} 0 19 → last 20 tweets (O(log N))
Fan-out write: ZADD timeline:{follower_id} {timestamp} {tweet_id}
```

---

## 📐 Tweet ID: Snowflake

Twitter uses Snowflake IDs — 64-bit integers that are time-sortable:

```
64-bit Snowflake:
  1  bit:  sign (always 0)
  41 bits: timestamp (ms since epoch) → ~69 years of unique IDs
  10 bits: machine/datacenter ID      → 1024 machines
  12 bits: sequence number            → 4096 IDs per ms per machine

Benefits:
  Time-sortable → ORDER BY tweet_id ≈ ORDER BY created_at
  Globally unique with no central coordinator
  Predictable size
```

---

## 📈 Scaling Points

| Problem | Solution |
|---|---|
| Timeline read too slow | Pre-compute timelines in Redis, top 800 entries |
| Celebrity fan-out (100M followers) | Skip fan-out; inject at read time |
| Follow graph too large | Redis Sets + paginated via Cassandra for full list |
| Search at scale | Elasticsearch cluster with real-time tweet indexing via Kafka |
| Media storage | S3 + CloudFront CDN; user's browser fetches media from CDN |
| Write spikes (breaking news) | Kafka buffers the fan-out workload; horizontal fan-out workers |

---

## ❓ Interview Questions

1. What is fan-out on read vs fan-out on write? What are the trade-offs?
2. How does Twitter handle celebrity users (100M followers) differently?
3. Why use Snowflake IDs instead of auto-increment?
4. How is the home timeline stored in Redis? What data structure?
5. How would you add a "trending topics" feature?
6. How do you handle a user with 0 followers vs 100M followers on posting?

---

## 🔗 Related Topics

- [Caching](../01-fundamentals/03-caching.md) — Redis timeline caching
- [Message Queues](../01-fundamentals/06-message-queues.md) — Kafka for fan-out pipeline
- [Database Sharding](../01-fundamentals/04-database-sharding.md) — tweets table sharding

---

## 📚 Further Reading

- 📖 *System Design Interview Vol 1* — Chapter 11: Design a News Feed System
- 🎥 [Gaurav Sen — Twitter system design](https://www.youtube.com/watch?v=wYk0xPP_P_8)
- 🎥 [ByteByteGo — Design Twitter](https://www.youtube.com/watch?v=o5n85GRKuzk)
- 🌐 [Twitter engineering blog](https://blog.twitter.com/engineering)
