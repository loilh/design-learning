# ⚡ Design Interview Cheatsheet

> Print this. Read before every interview.

---

## 🧩 Software Design Patterns — Quick Reference

| Pattern | Category | One-liner | Real-world |
|---|---|---|---|
| **Singleton** | Creational | One instance globally | Logger, DB pool, Config |
| **Factory Method** | Creational | Subclass decides which object | UI widgets, plugins |
| **Abstract Factory** | Creational | Family of related objects | Cross-platform UI kits |
| **Builder** | Creational | Build complex object step-by-step | Query builder, HTTP request builder |
| **Prototype** | Creational | Clone existing object | Game entities, document templates |
| **Adapter** | Structural | Translate incompatible interfaces | Payment gateway wrappers |
| **Bridge** | Structural | Decouple abstraction from implementation | Device + remote control |
| **Composite** | Structural | Tree of same-type objects | File system, UI component tree |
| **Decorator** | Structural | Add behavior without subclassing | Middleware, logging wrappers |
| **Facade** | Structural | Simple interface to complex subsystem | SDK client, `urllib` wrapping requests |
| **Flyweight** | Structural | Share fine-grained objects | Font glyphs, game particles |
| **Proxy** | Structural | Controlled access placeholder | Auth proxy, lazy loading, caching |
| **Chain of Responsibility** | Behavioral | Pass request down a chain | Middleware pipeline, event bubbling |
| **Command** | Behavioral | Encapsulate request as object | Undo/redo, task queues |
| **Iterator** | Behavioral | Traverse collection uniformly | `for...of`, database cursors |
| **Mediator** | Behavioral | Centralize communication | Chat room, air traffic control |
| **Memento** | Behavioral | Capture and restore state | Undo history, game save |
| **Observer** | Behavioral | Notify dependents of changes | Event bus, React state, pub-sub |
| **State** | Behavioral | Change behavior based on state | Order status, traffic light |
| **Strategy** | Behavioral | Swap algorithms at runtime | Sort algorithms, payment methods |
| **Template Method** | Behavioral | Algorithm skeleton, fill in steps | Data parsers, report generators |
| **Visitor** | Behavioral | Add ops without modifying classes | AST traversal, tax calculation |

---

## ⚙️ System Design — Key Concepts

| Concept | When It Matters | Quick Answer |
|---|---|---|
| **Horizontal scaling** | Traffic exceeds single server | Add more servers behind LB |
| **Vertical scaling** | Simple early-stage growth | Bigger machine, limit: single machine max |
| **Load balancing algos** | Traffic distribution | Round-robin, least connections, IP hash |
| **Cache-aside** | Read-heavy, tolerate stale | Read cache → miss → read DB → write cache |
| **Write-through** | Need fresh cache always | Write cache + DB together |
| **CAP: CP** | Banking, coordination | Block until consistent (ZooKeeper, HBase) |
| **CAP: AP** | Social, IoT, availability | Serve stale data (Cassandra, DynamoDB) |
| **Sharding key** | DB at scale | Choose key with even distribution |
| **Consistent hashing** | Adding/removing nodes | Minimize cache/shard remapping |
| **Message queue** | Async, decouple | Kafka (stream), RabbitMQ (task queue) |
| **CDN** | Static assets, global users | Edge cache near users |
| **Rate limiting** | Abuse prevention | Token bucket / sliding window |

### Numbers to Know
```
L1 cache:    1 ns
L2 cache:    10 ns  
RAM:         100 ns
SSD:         100 µs
HDD:         10 ms
Network (DC): 0.5 ms
Network (WAN): 150 ms

1M requests/day ≈ 12 req/sec
1B requests/day ≈ 12,000 req/sec
1 char = 1 byte, 1 KB = 1,000 bytes, 1 MB = 10^6 bytes
```

---

## 🔌 API Design — Quick Reference

| Decision | Best Practice |
|---|---|
| **Naming** | Nouns, plural: `/users`, `/orders/{id}` |
| **GET** | Safe + idempotent. Never causes side effects |
| **POST** | Creates resource. NOT idempotent |
| **PUT** | Full replace. Idempotent |
| **PATCH** | Partial update |
| **DELETE** | Remove. Idempotent |
| **201** | POST created resource. Include `Location` header |
| **400** | Bad syntax / invalid input |
| **401** | Not authenticated |
| **403** | Authenticated but forbidden |
| **409** | Conflict (e.g. duplicate) |
| **422** | Validation failed |
| **429** | Rate limited |
| **Versioning** | `/v1/users` or `Accept: application/vnd.api.v1+json` |
| **Auth** | JWT for stateless; OAuth2 for third-party |
| **Pagination** | Cursor-based for large/sorted data; offset for small |

---

## 🗄️ Database — Quick Reference

| Situation | Use |
|---|---|
| Complex queries, joins, ACID | PostgreSQL / MySQL |
| Flexible schema, document data | MongoDB |
| Cache, sessions, pub-sub | Redis |
| Write-heavy, time-series, huge scale | Cassandra |
| Full-text search, analytics | Elasticsearch |
| Graph relationships | Neo4j |
| Blob/file storage | S3 / GCS |

### Indexing Rules
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`
- Composite index: order matters — put high-cardinality column first
- Too many indexes → slow writes
- Covering index: index contains all columns a query needs

### Normalization Summary
```
1NF: Atomic values, no repeating groups
2NF: No partial dependency on composite key
3NF: No transitive dependency (A→B→C, remove B→C)
BCNF: Every determinant is a candidate key
Denormalize when: read performance > write simplicity
```
