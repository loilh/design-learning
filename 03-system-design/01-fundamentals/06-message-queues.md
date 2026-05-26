# Message Queues & Event Streaming

> **Track:** System Design → Fundamentals  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without message queues, services call each other **synchronously** (HTTP/gRPC):

```
User places order
   → Service A calls Inventory Service (waits 50ms)
   → Service A calls Payment Service (waits 200ms)
   → Service A calls Email Service (waits 100ms)
   → Service A calls Analytics Service (waits 80ms)
   → Response: 430ms total

Problems:
  - Slow (sequential)
  - If Email Service is down, entire order fails
  - Traffic spike hits all downstream services simultaneously
  - Tight coupling between services
```

With a message queue:
```
User places order
   → Service A publishes "order.placed" event to queue → responds in 10ms ✅
   → Inventory, Payment, Email, Analytics each consume asynchronously
   → Each service works at its own pace
   → If Email Service is down, messages queue up — no data loss
```

---

## 📖 Theory & Purpose

A **message queue** is a durable buffer that decouples message producers from consumers. The producer sends a message and moves on. The consumer picks it up when ready.

### Queue vs Stream

| | Message Queue | Event Stream |
|---|---|---|
| **Model** | Work queue (task distribution) | Log / stream (event history) |
| **Message fate** | Deleted after consumption | Retained for configurable period |
| **Consumers** | One consumer gets each message | Many consumers each read the same message |
| **Replay** | ❌ Cannot replay past messages | ✅ Can replay from any offset |
| **Order** | FIFO within queue | Ordered per partition |
| **Example** | RabbitMQ, SQS, ActiveMQ | Apache Kafka, AWS Kinesis, Pulsar |
| **Use case** | Task processing, job queues | Event sourcing, audit log, real-time analytics |

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Producer** | Publishes messages to the queue/topic |
| **Consumer** | Reads and processes messages |
| **Topic** | Named channel (Kafka); messages are published to topics |
| **Partition** | A topic is split into partitions for parallelism; one consumer per partition |
| **Consumer group** | Group of consumers that share the work of consuming a topic |
| **Offset** | Position of a message within a partition; consumers track their offset |
| **Broker** | The server that stores and routes messages |
| **Backpressure** | Producer slows down when consumers can't keep up |
| **Dead letter queue** | Messages that repeatedly fail processing go here for inspection |
| **At-least-once** | Message guaranteed delivered, but may duplicate on retry |
| **At-most-once** | Message may be lost, but no duplicates |
| **Exactly-once** | Message delivered exactly once (hardest to achieve) |

---

## 💡 Kafka Deep Dive

### Kafka Architecture

```
Producer A ─┐
Producer B ─┤──→ [Topic: orders] ──→ Consumer Group 1 (order-processor)
Producer C ─┘        │                Consumer Group 2 (analytics)
                      │                Consumer Group 3 (audit-log)
              ┌───────┴────────┐
           Partition 0   Partition 1
              (offset 0..N)   (offset 0..N)
```

### Key Design Decisions in Kafka

```
Partitions → parallelism (more partitions = more consumers in parallel)
Replication factor → fault tolerance (3 replicas = tolerate 2 broker failures)
Retention period → how long to keep messages (7 days default)
Compaction → keep only latest message per key (good for CDC)
```

### Consumer Group Mechanics

```
Topic: user-events (4 partitions: P0, P1, P2, P3)

Consumer Group A (3 consumers):
  Consumer 1 → P0, P1  (two partitions)
  Consumer 2 → P2      (one partition)
  Consumer 3 → P3      (one partition)

Consumer Group B (4 consumers):
  Consumer 1 → P0
  Consumer 2 → P1
  Consumer 3 → P2
  Consumer 4 → P3

Rule: One consumer per partition per group.
      If consumers > partitions, some consumers idle.
```

### Delivery Guarantees Example

```python
# At-least-once (default Kafka consumer)
while True:
    messages = consumer.poll()
    for msg in messages:
        process(msg)          # if this crashes after process()
        consumer.commit()     # but before commit → re-processes on restart → duplicate ⚠️

# Idempotent processing (handles duplicates safely)
def process(msg):
    if db.exists(f"processed:{msg.id}"):
        return  # already processed, skip
    db.insert_with_id(msg.id, msg.data)
```

---

## 🌍 Real-World Cases

| Company | Usage |
|---|---|
| **LinkedIn** | Invented Kafka — 7 trillion messages/day for activity tracking, metrics, log aggregation |
| **Uber** | Kafka for real-time location updates, trip events; separate clusters per region |
| **Netflix** | Kafka for all inter-service events; Keystone pipeline processes 2 trillion events/day |
| **Airbnb** | RabbitMQ for task queues (email, notifications); Kafka for data pipelines |
| **Shopify** | Kafka for order events, inventory updates — decouples checkout from downstream systems |

### Case Study: Order Processing with Kafka

```
1. Customer places order
   Producer → "order.created" → Kafka Topic: orders
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
   inventory-service      payment-service        email-service
   (Consumer Group A)    (Consumer Group B)   (Consumer Group C)
        │                       │                     │
   Reserves stock          Charges card         Sends receipt
        │                       │
   "inventory.reserved"   "payment.completed"
        │                       │
        └───────→ Kafka ←────────┘
                     │
              order-fulfillment-service
              (waits for both events before shipping)
```

---

## ❓ Interview Questions

1. What is the difference between a message queue and an event stream?
2. When would you use RabbitMQ over Kafka?
3. What does "at-least-once" delivery mean? How do you handle duplicates?
4. How does Kafka achieve high throughput? (Sequential disk I/O, zero-copy, batching, compression)
5. What is a consumer group and how does partition assignment work?
6. What is backpressure and how do queues help with it?
7. How do you ensure message ordering in Kafka?
8. What is a dead letter queue and when do you use it?

---

## 🔗 Related Topics

- [Event-Driven Architecture](../04-architecture-patterns/02-event-driven.md) — queues are the backbone of EDA
- [CQRS](../04-architecture-patterns/03-cqrs.md) — commands and events via queues
- [Saga Pattern](../04-architecture-patterns/05-saga-pattern.md) — distributed transactions via events
- [Scalability](./01-scalability.md) — queues decouple and buffer spikes

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 11: Stream Processing (**excellent**)
- 📖 *Kafka: The Definitive Guide* — Gwen Shapira (free PDF from Confluent)
- 🎥 [ByteByteGo — Kafka explained](https://www.youtube.com/watch?v=Ch5VhJzaoaI)
- 🎥 [Hussein Nasser — Kafka internals](https://www.youtube.com/watch?v=R873BlNVUqQ)
- 🌐 [Confluent Kafka documentation](https://docs.confluent.io)
