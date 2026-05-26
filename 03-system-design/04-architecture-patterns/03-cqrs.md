# CQRS — Command Query Responsibility Segregation

> **Track:** System Design → Architecture Patterns  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

A traditional service uses the **same model** for reading and writing:

```
❌ Problem scenario:
  Write: Insert order → simple, normalized, relational

  Read: "Show user's dashboard with order history, totals, item details, shipping status"
    → Requires JOINing 8 tables
    → Heavy query on the write database
    → The write model (normalized) is terrible for complex reads
    → Adding indexes for reads hurts write performance

  Scale mismatch: System gets 100 reads per 1 write
    → Read workload dominates, but you're adding write capacity too
```

CQRS separates the **write model** (Commands) from the **read model** (Queries), optimizing each independently.

---

## 📖 Theory & Purpose

```
Traditional (CRUD):
  Client → [Single Model / Single DB] ← read + write everything here

CQRS:
  Write path: Client → Command → Command Handler → Write Model (DB)
                                                     ↓ (event published)
  Read path:  Client → Query  → Query Handler  → Read Model (DB)
                                                  (optimized for queries)
```

### Commands vs Queries

```
Command: Changes state, returns nothing (or just success/failure)
  Examples:
    PlaceOrder(user_id, items)
    UpdateProfile(user_id, name, avatar)
    PublishPost(author_id, content)

Query: Reads state, changes nothing
  Examples:
    GetUserDashboard(user_id)
    SearchProducts(keyword, filters)
    GetOrderHistory(user_id, page)
```

### The Read Model

The read model is a **denormalized, pre-computed view** optimized for specific queries:

```
Write Model (normalized):
  orders: id, user_id, status, created_at
  order_items: id, order_id, product_id, quantity, price
  products: id, name, description, category
  users: id, name, email, address

Read Model (denormalized view for "my orders" page):
  user_orders_view: {
    order_id: 42,
    user_id: 7,
    status: "shipped",
    created_at: "2026-05-01",
    total: 149.99,
    items: [
      { name: "Laptop Stand", qty: 1, price: 49.99 },
      { name: "USB Hub", qty: 2, price: 24.99 }
    ],
    user_name: "Loi Le"
  }

→ Single document, no JOINs, instant read ✅
```

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Command** | Intent to change state (verb: Place, Cancel, Update) |
| **Command Handler** | Processes command, validates, applies business rules, saves |
| **Event** | Record of something that happened ("OrderPlaced", "PaymentFailed") |
| **Projection / View** | Read-optimized data built by consuming events |
| **Sync read model** | Read DB updated immediately in same transaction |
| **Async read model** | Read DB updated via event stream (eventual consistency) |

---

## 💡 Examples

### Basic CQRS Implementation

```python
# === WRITE SIDE ===

class PlaceOrderCommand:
    user_id: int
    items: list[OrderItem]
    payment_method: str

class OrderCommandHandler:
    def handle_place_order(self, cmd: PlaceOrderCommand):
        # Business logic / validation
        order = Order.create(cmd.user_id, cmd.items)
        if not order.is_valid():
            raise ValidationError("Invalid order")
        
        # Persist to write DB (normalized)
        self.write_db.save(order)
        
        # Publish event for read model update
        self.event_bus.publish(OrderPlacedEvent(
            order_id=order.id,
            user_id=cmd.user_id,
            items=cmd.items,
            total=order.total,
            timestamp=now()
        ))

# === READ SIDE ===

class OrderProjection:
    """Listens to events and maintains the read model"""
    
    def on_order_placed(self, event: OrderPlacedEvent):
        # Upsert into denormalized read collection (MongoDB)
        self.read_db.upsert(
            filter={"order_id": event.order_id},
            update={
                "order_id": event.order_id,
                "user_id": event.user_id,
                "status": "pending",
                "items": event.items,
                "total": event.total,
                "created_at": event.timestamp
            }
        )
    
    def on_order_shipped(self, event: OrderShippedEvent):
        self.read_db.update(
            filter={"order_id": event.order_id},
            update={"status": "shipped", "tracking_code": event.tracking_code}
        )

class OrderQueryHandler:
    def get_user_orders(self, user_id: int, page: int) -> list[OrderView]:
        # Single collection, no JOINs, super fast
        return self.read_db.find(
            {"user_id": user_id},
            sort=[("created_at", -1)],
            skip=page * 20,
            limit=20
        )
```

### Multiple Read Models for Different Use Cases

```
Same write events → different projections:

OrderPlacedEvent → 
  Projection 1: "My Orders" view (for customer dashboard) → MongoDB
  Projection 2: "Fulfillment Queue" view (for warehouse) → PostgreSQL
  Projection 3: "Revenue Analytics" (for finance) → Redshift
  Projection 4: "Inventory Updates" (for stock management) → Elasticsearch

One write, many optimized reads ✅
```

---

## 🌍 Real-World Cases

| Company | CQRS Usage |
|---|---|
| **Microsoft** | CQRS recommended in their Azure architecture guidelines; used in Teams |
| **Netflix** | Separate read/write paths for content catalog; multiple projections for different devices |
| **Airbnb** | Search is a separate read model (Elasticsearch) from listing management (PostgreSQL) |
| **Shopify** | Orders written to transactional DB; multiple read projections for storefront, reporting |
| **Event-driven SaaS** | Virtually all event-sourced systems use CQRS as the query side |

---

## ❓ Interview Questions

1. What does CQRS stand for and what problem does it solve?
2. What is the difference between a Command and a Query in CQRS?
3. How does CQRS help with read/write scaling asymmetry?
4. What is a projection and how is it built?
5. What are the consistency trade-offs of an async read model?
6. When would you NOT use CQRS? (Simple CRUD, small team, no complex queries)
7. How does CQRS relate to Event Sourcing?

---

## 🔗 Related Topics

- [Event Sourcing](./04-event-sourcing.md) — CQRS's natural partner
- [Event-Driven Architecture](./02-event-driven.md) — events power the read model update
- [Microservices](./01-microservices.md) — CQRS per service is common

---

## 📚 Further Reading

- 🌐 [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
- 📖 *Implementing Domain-Driven Design* — Vaughn Vernon (CQRS + Event Sourcing chapters)
- 🎥 [Greg Young — CQRS and Event Sourcing (YouTube)](https://www.youtube.com/watch?v=JHGkaShoyNs)
- 🎥 [Arpit Bhayani — CQRS explained](https://www.youtube.com/watch?v=3nBBiGe4GkE)
