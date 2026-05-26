# 🔌 API & Database Design

> The interface between services and the contract with your data. Getting API and database design right prevents years of painful migrations.

---

## 📑 Topics

### API Design

| # | Topic | What You'll Learn |
|---|---|---|
| [01](./api/01-rest-principles.md) | REST Principles | Resources, verbs, status codes, HATEOAS |
| [02](./api/02-graphql.md) | GraphQL | Queries, mutations, subscriptions, N+1 problem |
| [03](./api/03-grpc.md) | gRPC | Protocol Buffers, streaming, service mesh |
| [04](./api/04-api-versioning.md) | API Versioning | URL versioning, headers, backward compatibility |
| [05](./api/05-api-security.md) | API Security | Auth (JWT, OAuth), rate limiting, CORS |

### Database Design

| # | Topic | What You'll Learn |
|---|---|---|
| [06](./database/01-sql-modeling.md) | SQL Data Modeling | Normalization, relationships, schema design |
| [07](./database/02-nosql-patterns.md) | NoSQL Patterns | Document, key-value, column, graph DBs |
| [08](./database/03-indexing.md) | Indexing | B-trees, composite indexes, query optimization |
| [09](./database/04-normalization.md) | Normalization | 1NF → 3NF → BCNF, when to denormalize |
| [10](./database/05-transactions-acid.md) | Transactions & ACID | Atomicity, isolation levels, deadlocks |

---

## 🗺️ When to Use What

```
REST        → Public APIs, CRUD apps, mobile backends
GraphQL     → Complex data graphs, flexible client queries, BFF pattern
gRPC        → Internal microservices, streaming, low-latency

PostgreSQL  → Complex queries, strong consistency, ACID needed
MongoDB     → Flexible schema, document data, fast iteration
Redis       → Cache, sessions, pub-sub, leaderboards
Cassandra   → Time-series, write-heavy, wide column
Elasticsearch → Full-text search, log analytics
```

---

## 📚 Resources

- 📖 *Designing Data-Intensive Applications* — Martin Kleppmann
- 📖 *Database Design for Mere Mortals* — Michael Hernandez
- 📖 *The Pragmatic Programmer* — Hunt & Thomas (API design principles)
- 🎥 [Arpit Bhayani — Database Engineering](https://www.youtube.com/@AsliEngineering)
- 🎥 [Hussein Nasser — Fundamentals of DB Engineering](https://www.youtube.com/@hnasr)
- 🌐 [JSONApi.org](https://jsonapi.org) — REST API spec
- 🌐 [GraphQL.org](https://graphql.org)
- 🌐 [grpc.io](https://grpc.io)
