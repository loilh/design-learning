# Case Study: Distributed Rate Limiter

> **Track:** System Design → Case Studies  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Requirements

### Functional
1. Limit the number of requests a client can make in a time window
2. Configurable: different limits per user, per endpoint, per API key
3. Return HTTP 429 (Too Many Requests) when limit exceeded
4. Include headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

### Non-Functional
- **Low latency:** Rate limit check must add < 1ms overhead
- **Accurate:** Limits must be enforced correctly, even with multiple servers
- **Available:** Rate limiter failure should not block legitimate traffic
- **Distributed:** Works correctly with 100s of API servers

---

## 📖 Algorithms

### 1. Token Bucket (Most Common)

```
Concept: A bucket holds tokens (capacity = limit). Tokens refill at a fixed rate.
         Each request consumes 1 token. If no tokens → reject.

Bucket:  [● ● ● ● ●]  capacity=5, tokens=5
Request 1: take 1 → [● ● ● ●] → ALLOW
Request 2: take 1 → [● ● ●]   → ALLOW
...
Request 5: take 1 → []        → ALLOW
Request 6: no tokens → 429    → REJECT

Refill: 1 token/second. After 3s → [● ● ●]

Properties:
  ✅ Allows bursts (use all tokens instantly)
  ✅ Simple to implement
  ✅ Works well for rate limits that allow brief bursts
```

### 2. Leaky Bucket

```
Concept: Requests go into a queue (the "bucket"). Requests leak out at a fixed rate.
         If bucket full → reject new requests.

FIFO Queue (capacity=5):
  [req1][req2][req3][req4][req5] ← full!
  New request → REJECT (bucket full)
  
  Every 100ms: one request leaks out and is processed.

Properties:
  ✅ Smooth output (fixed processing rate)
  ❌ Does not allow bursts — always processes at constant rate
  Use case: Payment processing, database writes where you want smooth load
```

### 3. Fixed Window Counter

```
Divide time into fixed windows (e.g. 1-minute windows).
Count requests per window per client.

Window 12:00:00 - 12:00:59:  user_A → 98 requests
Window 12:01:00 - 12:01:59:  user_A → starts fresh at 0

Problem: "Boundary burst attack"
  user_A sends 100 requests at 12:00:58-12:00:59  (limit: 100/min → just under)
  user_A sends 100 requests at 12:01:00-12:01:01  (new window → fresh count)
  = 200 requests in 2 seconds! ❌
```

### 4. Sliding Window Log

```
Keep a sorted log of all request timestamps.
On each request:
  1. Remove all timestamps older than (now - window_size)
  2. Count remaining timestamps
  3. If count < limit → add timestamp and allow
  4. If count ≥ limit → reject

Precise but: Memory intensive (stores all timestamps)
Used for: High-value API endpoints where accuracy matters
```

### 5. Sliding Window Counter (Best Trade-off)

```
Combine fixed windows with weighted interpolation:

current_window_count  = 45
previous_window_count = 80
elapsed = 0.7 (70% through current window)

weighted_count = (1 - 0.7) × 80 + 0.7 × 45 = 24 + 31.5 = 55.5

If weighted_count < limit → allow
If weighted_count ≥ limit → reject

✅ Accurate without storing all timestamps
✅ Handles boundary bursts
✅ Constant memory (2 counters per client)
```

---

## 🏗️ Distributed Rate Limiter Architecture

```
Client ──→ API Gateway / Load Balancer
                │
           ┌────┴────────────────────────────────┐
           │  API Server 1   API Server 2   ...  │
           └────┬────────────────────────────────┘
                │
           ┌────▼────────────┐
           │  Redis Cluster  │  ← Rate limit state
           │  (token counts) │
           └─────────────────┘
```

### Redis Lua Script for Token Bucket (Atomic)

```lua
-- Rate limit check: Token Bucket
-- Keys: [1] = bucket key (e.g. "rate:user:42")
-- Args: [1] = capacity, [2] = refill_rate, [3] = current_time, [4] = tokens_requested

local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])  -- tokens per second
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

-- Get current state
local bucket = redis.call("HMGET", key, "tokens", "last_refill")
local tokens = tonumber(bucket[1]) or capacity
local last_refill = tonumber(bucket[2]) or now

-- Refill tokens based on elapsed time
local elapsed = now - last_refill
local refill = math.floor(elapsed * refill_rate)
tokens = math.min(capacity, tokens + refill)

-- Check if enough tokens
if tokens >= requested then
    tokens = tokens - requested
    redis.call("HMSET", key, "tokens", tokens, "last_refill", now)
    redis.call("EXPIRE", key, 3600)  -- cleanup after 1h inactivity
    return {1, tokens}  -- allowed, remaining
else
    redis.call("HMSET", key, "tokens", tokens, "last_refill", now)
    return {0, tokens}  -- rejected, remaining
end
```

```python
class DistributedRateLimiter:
    def __init__(self, redis_client, capacity=100, refill_rate=10):
        self.redis = redis_client
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.script = self.redis.register_script(LUA_SCRIPT)

    def is_allowed(self, user_id: str) -> tuple[bool, int]:
        key = f"rate:{user_id}"
        result = self.script(
            keys=[key],
            args=[self.capacity, self.refill_rate, time.time(), 1]
        )
        allowed = result[0] == 1
        remaining = int(result[1])
        return allowed, remaining

# Middleware usage
def rate_limit_middleware(request):
    user_id = get_user_id(request)
    allowed, remaining = limiter.is_allowed(user_id)
    
    if not allowed:
        return Response(
            status=429,
            headers={
                "X-RateLimit-Limit": 100,
                "X-RateLimit-Remaining": 0,
                "X-RateLimit-Reset": int(time.time()) + 60,
                "Retry-After": 60
            }
        )
    
    response = next_handler(request)
    response.headers["X-RateLimit-Remaining"] = remaining
    return response
```

---

## 📐 Multi-Level Rate Limiting

```
Level 1: Per-IP          100 requests/minute  (DDoS protection)
Level 2: Per-User        1000 requests/hour   (abuse prevention)
Level 3: Per-API-Key     10,000 requests/day  (business tier limit)
Level 4: Per-Endpoint    POST /login → 10/minute (brute force protection)

Check in order: most restrictive first
```

---

## 🌍 Real-World Cases

| Company | Approach |
|---|---|
| **Stripe** | Token bucket per API key; strict enforcement; clear retry-after headers |
| **GitHub** | 5,000 requests/hour authenticated; 60/hour unauthenticated; sliding window |
| **Twitter** | Per-app + per-user limits; 15-min windows; resource-specific limits |
| **AWS** | Per-service, per-region, per-account limits; burst + sustained rate |
| **Cloudflare** | Edge rate limiting at CDN level — stops traffic before it hits origin |

---

## ❓ Interview Questions

1. What is the difference between token bucket and leaky bucket?
2. What is the boundary burst problem with fixed window counter?
3. How do you implement a rate limiter across 100 API servers?
4. Why use Redis Lua scripts for rate limiting? (atomicity)
5. How would you implement rate limiting without Redis (if Redis is down)?
6. Design rate limiting for: free tier = 100/day, paid = 10,000/day, enterprise = unlimited
7. What headers should a rate limiter return and why?

---

## 🔗 Related Topics

- [Caching](../01-fundamentals/03-caching.md) — Redis is the rate limiter's storage
- [Load Balancing](../01-fundamentals/02-load-balancing.md) — rate limiting often done at LB/gateway
- [API Gateway](../04-architecture-patterns/07-api-gateway.md) — rate limiting is a core gateway feature
- [Consistent Hashing](../01-fundamentals/08-consistent-hashing.md) — distribute rate limit keys across Redis nodes

---

## 📚 Further Reading

- 📖 *System Design Interview Vol 1* — Chapter 4: Design a Rate Limiter
- 🎥 [ByteByteGo — Rate Limiting](https://www.youtube.com/watch?v=FU4WlwfS3G0)
- 🎥 [Gaurav Sen — Rate Limiter Design](https://www.youtube.com/watch?v=mhUQe4BKZXs)
- 📄 [Cloudflare sliding window rate limiting blog](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
