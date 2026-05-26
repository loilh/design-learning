# Microservices Architecture

> **Track:** System Design → Architecture Patterns  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

As a monolith grows:
- **Deployment coupling:** Changing one feature requires redeploying the entire app
- **Scaling rigidity:** Must scale everything together even if only one component is hot
- **Technology lock-in:** Whole app must use same language, framework, DB
- **Team friction:** 30 engineers all committing to one repo → merge conflicts, slow CI
- **Single point of failure:** One bug can crash the entire system

Microservices decompose the monolith into independent services, each owning its domain.

---

## 📖 Theory & Purpose

A **microservice** is a small, independently deployable service that:
- Owns a single **bounded context** (a coherent business capability)
- Has its own **database** (data isolation)
- Communicates over **network APIs** (HTTP/gRPC/events)
- Can be deployed, scaled, and updated **independently**

```
Monolith:                    Microservices:
┌────────────────────────┐   ┌──────────┐  ┌──────────┐  ┌──────────┐
│  User Module           │   │  User    │  │  Order   │  │ Inventory│
│  Order Module          │   │ Service  │  │ Service  │  │ Service  │
│  Inventory Module      │   │  (PG)   │  │  (PG)   │  │  (Mongo) │
│  Payment Module        │   └──────────┘  └──────────┘  └──────────┘
│  Notification Module   │        ↑              ↑              ↑
│                        │   ┌────┴──────────────┴──────────────┴────┐
│  [Single PostgreSQL DB]│   │              API Gateway               │
└────────────────────────┘   └───────────────────────────────────────┘
```

---

## 🔑 Core Concepts

### Service Decomposition Strategies

**By Business Capability:**
```
User Management Service  — registration, auth, profile
Order Service           — create, track, cancel orders
Inventory Service       — stock levels, reservations
Payment Service         — charge, refund, billing
Notification Service    — email, SMS, push
```

**By Subdomain (DDD — Domain-Driven Design):**
```
Core domain:      Order Management (highest business value)
Supporting:       Inventory, Payment
Generic:          Notification, Auth (can buy off the shelf)
```

**Strangler Fig Pattern:** Incrementally extract services from monolith:
```
Phase 1: Route /orders/* to new Order Service; rest stays in monolith
Phase 2: Route /inventory/* to new Inventory Service
Phase 3: Monolith shrinks to near nothing
```

### Service Communication

| Type | Protocol | When to Use |
|---|---|---|
| **Sync REST** | HTTP/JSON | Simple request-response; external-facing |
| **Sync gRPC** | HTTP/2 + Protobuf | Internal services; low latency; streaming |
| **Async events** | Kafka/RabbitMQ | Fire-and-forget; fan-out; decoupling |
| **GraphQL** | HTTP/JSON | Flexible queries; BFF pattern |

### Data Ownership (Database per Service)

```
✅ Each service owns its data:
  Order Service → PostgreSQL (orders, line_items)
  User Service  → PostgreSQL (users, auth)
  Search Service → Elasticsearch (product index)
  Session Service → Redis (sessions)

❌ Avoid shared database:
  Multiple services writing same DB = coupling
  One service's schema change breaks another
  Can't scale or use different DB tech per service
```

---

## 💡 Microservices Patterns

### API Gateway

```
Client → API Gateway → User Service
                     → Order Service
                     → Product Service

API Gateway responsibilities:
  - Request routing
  - Authentication (JWT verification)
  - Rate limiting
  - SSL termination
  - Request/response transformation
  - Aggregation (fan-out multiple services, merge response)
```

### Service Discovery

Services find each other dynamically (IP/port changes on each deployment):

```
Client-side discovery (Eureka):
  Service registers: "Order Service → 10.0.0.4:8080"
  Caller fetches registry → calls directly

Server-side discovery (Consul + LB):
  Caller → Load Balancer → Consul → picks instance → routes
```

### Circuit Breaker

```
Order Service calls Payment Service.
Payment Service is slow/down.

Without circuit breaker:
  → Order Service threads pile up waiting → Order Service crashes too (cascade failure)

With circuit breaker (see dedicated file):
  → After N failures → circuit OPENS → fail fast → return cached/fallback
  → Protect Order Service from Payment Service's failure
```

---

## 🌍 Real-World Cases

| Company | Migration Story |
|---|---|
| **Netflix** | Moved from monolith to 700+ microservices starting 2009; pioneered many patterns (Hystrix, Eureka, Ribbon) |
| **Amazon** | "Two-pizza teams" — each team owns a service small enough to be fed by two pizzas |
| **Uber** | ~2000 microservices; introduced problems with service-to-service latency; now consolidating some back |
| **Shopify** | Started as monolith; using "pods" — sharded modular monolith before full microservices |
| **Airbnb** | SOA → microservices → found too many services; now using service ownership model |

### When NOT to Use Microservices

```
❌ Small team (< 5 engineers) — distributed complexity > benefit
❌ Simple domain — over-engineering a simple CRUD app
❌ Early stage startup — need to iterate fast; monolith is fine
❌ If you can't handle: service discovery, distributed tracing, contract testing
```

---

## ❓ Interview Questions

1. What is a microservice? How is it different from an SOA?
2. How do you decompose a monolith into services? (Bounded context, business capability)
3. What is "database per service" and why is it important?
4. How do microservices communicate? Sync vs async — when to use which?
5. What are the main operational challenges of microservices vs monolith?
6. How do you handle a transaction that spans multiple microservices?
7. What is the strangler fig pattern?
8. Netflix uses 700+ microservices — what problems does this create?

---

## 🔗 Related Topics

- [Event-Driven Architecture](./02-event-driven.md) — async communication backbone
- [API Gateway](./07-api-gateway.md) — entry point for microservices
- [Circuit Breaker](./06-circuit-breaker.md) — resilience between services
- [Saga Pattern](./05-saga-pattern.md) — distributed transactions across services
- [Service Mesh](./08-service-mesh.md) — infrastructure for service-to-service communication

---

## 📚 Further Reading

- 📖 *Building Microservices* — Sam Newman (the definitive book)
- 📖 *Monolith to Microservices* — Sam Newman (migration strategies)
- 🎥 [ByteByteGo — Microservices explained](https://www.youtube.com/watch?v=lTAcCNbJ7KE)
- 🌐 [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- 🌐 [microservices.io patterns](https://microservices.io/patterns/)
