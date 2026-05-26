# Case Study: URL Shortener (like bit.ly / TinyURL)

> **Category:** System Design — Case Study  
> **Difficulty:** Beginner → Intermediate (great first system design)  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Long URLs are:
- Hard to share (Twitter character limits)
- Ugly in emails and print
- Hard to track (no analytics)

A URL shortener maps `https://www.example.com/very/long/path?q=123` → `bit.ly/a3Fg9`

---

## 📖 Requirements Clarification

### Functional Requirements
1. Given a long URL, generate a short URL (alias)
2. When user visits short URL, redirect to long URL
3. (Optional) Custom alias, expiration, analytics

### Non-Functional Requirements
- **High availability** — downtime = broken links everywhere
- **Low latency** — redirect must be fast (< 10ms)
- **Scale** — assume 100M URLs created/day, 10:1 read/write ratio

### Scale Estimation

```
Writes: 100M URLs/day = ~1,160 writes/second
Reads:  1B redirects/day = ~11,600 reads/second

Storage per URL: ~500 bytes (URL + metadata)
Total storage: 100M × 365 × 500B = ~18 TB/year

Bandwidth:
  Write: 1,160 × 500B = ~580 KB/s
  Read:  11,600 × 500B = ~5.8 MB/s
```

---

## 🔑 Core Design Decisions

### 1. Short URL Encoding

**Option A: MD5/SHA hash**
```
hash("https://example.com") → "5d41402abc4b2..."
take first 7 chars           → "5d41402"
```
Problem: collision risk at scale.

**Option B: Base62 Encoding of auto-increment ID**
```
Characters: [0-9][A-Z][a-z] = 62 chars
7 characters = 62^7 = 3.5 trillion combinations ✅

ID 1000 → base62 → "g8" → short URL: bit.ly/g8
```
This is the most common approach.

**Option C: Twitter Snowflake ID** (distributed, no collision)

### 2. Database Schema

```sql
CREATE TABLE urls (
  id          BIGINT PRIMARY KEY AUTO_INCREMENT,
  short_code  CHAR(7)      UNIQUE NOT NULL,
  long_url    TEXT         NOT NULL,
  user_id     BIGINT,
  created_at  TIMESTAMP    DEFAULT NOW(),
  expires_at  TIMESTAMP,
  click_count BIGINT       DEFAULT 0
);

CREATE INDEX idx_short_code ON urls(short_code);
```

### 3. Redirect HTTP Status

- **301 Moved Permanently** — browser caches redirect, fewer server hits (good for cost, bad for analytics)
- **302 Found** — every request hits server (good for analytics, more load)

Use **302** if you need click tracking.

---

## 🏗️ High-Level Architecture

```
User
  │
  ├─[POST /shorten]──→ Load Balancer
  │                        │
  │                    API Servers (stateless, horizontal scale)
  │                        │
  │              ┌─────────┼─────────┐
  │          SQL DB      Cache     ID Generator
  │         (writes)    (Redis)    (snowflake)
  │
  └─[GET /{code}]──→ Load Balancer
                          │
                      API Servers
                          │
                      Redis Cache ──(miss)──→ SQL DB
                          │
                      HTTP 302 → long URL
```

### Cache Strategy for Redirects

```python
def redirect(short_code):
    # Check cache first (hot URLs served in <1ms)
    long_url = redis.get(f"url:{short_code}")
    if long_url:
        return redirect_302(long_url)

    # Cache miss — check DB
    url = db.query("SELECT long_url FROM urls WHERE short_code = ?", short_code)
    if not url:
        return 404

    # Cache for 24h (cache-aside)
    redis.setex(f"url:{short_code}", 86400, url.long_url)
    return redirect_302(url.long_url)
```

---

## 🌍 Real-World Systems

| System | Key Design Choice |
|---|---|
| **bit.ly** | Analytics-first; 302 redirects; custom domains |
| **TinyURL** | Simplicity; 301 redirects; no login required |
| **Twitter t.co** | Rewraps all URLs for safety scanning + analytics |
| **Google goo.gl** | Now deprecated; had strong analytics |

---

## 📈 Scaling to Billions

| Problem | Solution |
|---|---|
| Single DB write bottleneck | Master-replica, then sharding by short_code hash |
| Cache miss storms | Pre-warm cache on creation; use Redis Cluster |
| ID generation conflicts | Twitter Snowflake or database auto-increment with multiple ranges |
| Analytics at scale | Stream clicks to Kafka → batch process → data warehouse |

---

## ❓ Interview Questions

1. How do you generate unique short codes at scale without collisions?
2. 301 vs 302 redirect — what's the trade-off?
3. How do you handle custom aliases (user-chosen short codes)?
4. How would you add click analytics without slowing down redirects?
5. How do you handle URL expiration?
6. How do you prevent malicious URLs from being shortened?

---

## 🔗 Related Topics

- [Caching](../fundamentals/03-caching.md) — Redis for redirect lookups
- [Database Sharding](../fundamentals/04-database-sharding.md) — when you outgrow one DB
- [Load Balancing](../fundamentals/02-load-balancing.md) — stateless API servers

---

## 📚 Further Reading

- 📖 *System Design Interview* Vol 1 — Chapter 8: Design a URL Shortener
- 🎥 [ByteByteGo — URL Shortener](https://www.youtube.com/watch?v=fMZMm_0ZhK4)
- 🎥 [Gaurav Sen — TinyURL Design](https://www.youtube.com/watch?v=JQDHz72OA3c)
