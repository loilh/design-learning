# Circuit Breaker Pattern

> **Track:** System Design → Architecture Patterns  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

In microservices, services call each other. When a downstream service fails or gets slow:

```
Without circuit breaker:

User Request → Order Service → Payment Service (down, timeout 30s)
                                    ↑ waiting...
Order Service threads: [waiting] [waiting] [waiting] [waiting] [waiting]...

New requests keep coming in → all threads occupied waiting → Order Service crashes too!
This is CASCADE FAILURE — one service takes down everything that depends on it.

With circuit breaker:
After N failures → Order Service stops calling Payment Service immediately
→ Returns fallback response ("payment service unavailable, retry later")
→ Order Service stays healthy ✅
→ System degrades gracefully instead of crashing completely
```

---

## 📖 Theory: The 3 States

Named after electrical circuit breakers that protect your home from overload.

```
          ┌──────────────────────────────────────────────┐
          │                                              │
    CLOSED → (normal, calls pass through)         HALF-OPEN
       │    failure threshold exceeded               │   │
       │         ↓                              success  failure
       └──→  OPEN → (fail fast, no calls)          │     │
                  │                                 └─────┘
                  │ reset timeout (e.g. 60s)
                  └──→ HALF-OPEN → (let a few test calls through)
```

### CLOSED State (Normal)
- All calls to downstream service pass through
- Track recent failures (rolling window, e.g. last 10 seconds or last 20 calls)
- If failure rate exceeds threshold (e.g. > 50%) → trip to OPEN

### OPEN State (Fail Fast)
- All calls IMMEDIATELY return error or fallback — no actual call made
- Protects caller from waiting; protects downstream from overload
- After a reset timeout (e.g. 60 seconds) → move to HALF-OPEN

### HALF-OPEN State (Testing Recovery)
- Allow a small number of trial calls through
- If they succeed → move to CLOSED (service recovered)
- If they fail → move back to OPEN (still broken)

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Failure threshold** | How many failures before circuit opens (e.g. 50% failure rate in 10s window) |
| **Reset timeout** | How long circuit stays open before trying again |
| **Fallback** | What to return when circuit is open (cached data, default, error message) |
| **Rolling window** | Count failures over last N seconds or last N requests |
| **Bulkhead** | Companion pattern: isolate resources per service to prevent cascade failure |
| **Timeout** | Don't wait forever — set explicit timeout for each call |

---

## 💡 Examples

### Simple Circuit Breaker Implementation

```python
import time
from enum import Enum

class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, reset_timeout=60):
        self.state = State.CLOSED
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.last_failure_time = None
        self.success_count = 0

    def call(self, func, *args, fallback=None, **kwargs):
        if self.state == State.OPEN:
            if time.time() - self.last_failure_time >= self.reset_timeout:
                self.state = State.HALF_OPEN
                self.success_count = 0
            else:
                # Fail fast — don't call the service
                return fallback() if fallback else None

        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            if fallback:
                return fallback()
            raise

    def _on_success(self):
        if self.state == State.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= 2:   # 2 successes → close
                self.state = State.CLOSED
                self.failure_count = 0
        else:
            self.failure_count = max(0, self.failure_count - 1)

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = State.OPEN

# Usage
payment_cb = CircuitBreaker(failure_threshold=5, reset_timeout=60)

def charge_customer(user_id, amount):
    def fallback():
        return {"status": "queued", "message": "Payment service unavailable, will retry"}
    
    return payment_cb.call(
        payment_service.charge,  # the actual call
        user_id, amount,
        fallback=fallback
    )
```

### Production: Resilience4j (Java) Configuration

```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .slidingWindowType(SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(20)                    // last 20 calls
    .failureRateThreshold(50)                 // 50% failure → open
    .waitDurationInOpenState(Duration.ofSeconds(60))
    .permittedNumberOfCallsInHalfOpenState(3) // 3 trial calls
    .slowCallDurationThreshold(Duration.ofSeconds(2))  // slow = failure
    .slowCallRateThreshold(80)                // 80% slow → open
    .build();

CircuitBreaker cb = CircuitBreaker.of("paymentService", config);

// Decorate the call
Supplier<Payment> decorated = CircuitBreaker.decorateSupplier(cb,
    () -> paymentService.charge(userId, amount));

// Execute with fallback
Payment result = Try.ofSupplier(decorated)
    .recover(CircuitBreakerOpenException.class, e -> queueForRetry())
    .getOrElseThrow();
```

---

## 🌍 Real-World Cases

| Company | Tool | Usage |
|---|---|---|
| **Netflix** | Hystrix (now Resilience4j) | Pioneered circuit breakers in microservices; "Chaos Engineering" tests CB behavior |
| **Spring** | Spring Cloud Circuit Breaker | Framework-level CB for all Spring microservices |
| **Istio** | Service mesh CB | Configures CB at infrastructure level — no code changes needed |
| **AWS** | SDK with retries + CB | AWS SDK has built-in retry with exponential backoff |
| **Cloudflare** | Edge circuit breaking | Stops routing to unhealthy origin servers |

### Companion Pattern: Bulkhead

Prevent one type of request from consuming all resources:

```
Without bulkhead:
  Thread pool (20 threads) shared by all services:
    18 threads waiting for slow Payment Service
    → Only 2 threads for User Service → User Service also degrades!

With bulkhead:
  Payment Service thread pool: 5 threads (isolated)
  User Service thread pool: 10 threads (isolated)
  Order Service thread pool: 5 threads (isolated)

  Payment Service can only consume its 5 threads → others unaffected ✅
```

---

## ❓ Interview Questions

1. What problem does the circuit breaker pattern solve?
2. Describe the three states of a circuit breaker and transitions between them.
3. What is "fail fast" and why is it better than waiting for timeouts?
4. What is the difference between a circuit breaker and a retry?
5. What is the bulkhead pattern and how does it complement circuit breakers?
6. When would you NOT use a circuit breaker? (Idempotent operations with cheap retries)
7. How does Istio implement circuit breakers without application code changes?

---

## 🔗 Related Topics

- [Microservices](./01-microservices.md) — circuit breaker is essential for inter-service resilience
- [API Gateway](./07-api-gateway.md) — gateways implement CBs centrally
- [Service Mesh](./08-service-mesh.md) — Istio handles CBs at infrastructure level
- [Message Queues](../01-fundamentals/06-message-queues.md) — async messaging avoids the need for CBs

---

## 📚 Further Reading

- 📖 *Release It!* — Michael Nygard — Chapter on Stability Patterns (**circuit breaker origin**)
- 🌐 [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- 🎥 [ByteByteGo — Circuit Breaker](https://www.youtube.com/watch?v=9A4tC_MNRKc)
- 🌐 [Resilience4j documentation](https://resilience4j.readme.io/docs/circuitbreaker)
- 🌐 [Netflix Hystrix wiki](https://github.com/Netflix/Hystrix/wiki)
