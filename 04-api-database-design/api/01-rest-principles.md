# REST Principles

> **Category:** API & Database Design — API  
> **Difficulty:** Beginner → Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Before REST, APIs were chaotic:
- Inconsistent endpoints: `getUser`, `fetchUser`, `user/get`, `/api?action=getUser`
- No standard for what HTTP verbs mean
- State embedded in every request URL (sessions stored server-side)
- Tightly coupled client and server

REST (Representational State Transfer) provides a **uniform interface contract** that any client can understand without custom knowledge.

---

## 📖 Theory & Purpose

REST is an **architectural style** (not a protocol) defined by Roy Fielding in his 2000 dissertation. It describes how web systems should be structured for scalability.

### The 6 REST Constraints

```
1. Client-Server        Separate UI concerns from data concerns
2. Stateless            Every request contains all info needed (no sessions)
3. Cacheable            Responses labeled as cacheable or not
4. Uniform Interface    Consistent resource-based URLs + HTTP verbs
5. Layered System       Client doesn't know if it hits cache, LB, or server
6. Code on Demand       (Optional) Server can send executable code
```

### Resources, not Actions

```
❌ NOT REST (RPC style):
  GET  /getUser?id=1
  POST /createUser
  POST /deleteUser?id=1

✅ REST style:
  GET    /users/1       → get user 1
  POST   /users         → create user
  PUT    /users/1       → replace user 1
  PATCH  /users/1       → update fields of user 1
  DELETE /users/1       → delete user 1
```

### HTTP Status Codes

```
2xx Success
  200 OK                  → general success
  201 Created             → POST created a resource
  204 No Content          → DELETE success (no body)

3xx Redirection
  301 Moved Permanently
  304 Not Modified        → cached response is valid

4xx Client Error
  400 Bad Request         → invalid input
  401 Unauthorized        → not authenticated
  403 Forbidden           → authenticated but no permission
  404 Not Found
  409 Conflict            → e.g. duplicate email
  422 Unprocessable       → validation error
  429 Too Many Requests   → rate limited

5xx Server Error
  500 Internal Server Error
  502 Bad Gateway
  503 Service Unavailable
```

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Resource** | A noun: user, post, order, product |
| **Representation** | How the resource is serialized (JSON, XML) |
| **Idempotent** | Same request can be made multiple times with same result |
| **Safe** | Request doesn't change server state (GET, HEAD) |
| **HATEOAS** | Hypermedia: responses include links to related actions |
| **Content negotiation** | Client requests format via `Accept` header |

### Idempotency Table

```
GET     — safe + idempotent    (read only)
POST    — neither              (creates new each time)
PUT     — idempotent           (replace, same result on repeat)
PATCH   — NOT guaranteed       (partial update, depends on impl)
DELETE  — idempotent           (delete once, gone, repeat = 404 or 200)
```

---

## 💡 Examples

### RESTful User API Design

```
GET    /users              → list users (with ?page=1&limit=20)
POST   /users              → create user
GET    /users/{id}         → get user by ID
PUT    /users/{id}         → full replace
PATCH  /users/{id}         → partial update
DELETE /users/{id}         → delete

GET    /users/{id}/posts   → get posts by user (nested resource)
POST   /users/{id}/posts   → create post for user
```

### Request/Response Example

```http
POST /users HTTP/1.1
Content-Type: application/json
Authorization: Bearer eyJhb...

{
  "name": "Loi Le",
  "email": "loi.le@herond.org"
}

---

HTTP/1.1 201 Created
Location: /users/42
Content-Type: application/json

{
  "id": 42,
  "name": "Loi Le",
  "email": "loi.le@herond.org",
  "created_at": "2026-05-26T10:00:00Z",
  "_links": {
    "self": "/users/42",
    "posts": "/users/42/posts"
  }
}
```

---

## 🌍 Real-World Cases

| Company | API Design Note |
|---|---|
| **GitHub API** | Textbook REST; uses `Link` headers for pagination; good versioning |
| **Stripe** | Excellent REST design; idempotency keys for POST; versioned via date in header |
| **Twilio** | Sub-resources (`/accounts/{id}/messages`); consistent error format |
| **Twitter API v2** | Moved from messy v1 to clean REST v2 with includes/expansions |

### Case Study: Stripe's Idempotency Keys
Network errors cause a common problem: did my `POST /charges` succeed or not? If you retry, you might charge the customer twice.

Stripe solves this with idempotency keys:

```http
POST /v1/charges
Idempotency-Key: a8d4f2c1-8b3e-4f2a-9d1c-2e3f4a5b6c7d

{"amount": 2000, "currency": "usd", "source": "tok_visa"}
```

Stripe caches the response for 24h. If you retry with the same key, you get the original response — no duplicate charge. This is REST statelessness + idempotency in practice.

---

## ❓ Interview Questions

### Conceptual
1. What does "stateless" mean in REST? Why is it important for scalability?
2. What's the difference between PUT and PATCH?
3. When would you use 400 vs 422 vs 409?
4. What is HATEOAS? Do you need it in practice?
5. REST vs GraphQL vs gRPC — when to use each?

### Practical
1. Design a RESTful API for an e-commerce system (products, orders, users)
2. How would you version a REST API that needs backward-incompatible changes?
3. Design the error response format for a REST API

---

## 🔗 Related Topics

- [GraphQL](./02-graphql.md) — alternative, more flexible query language
- [API Versioning](./04-api-versioning.md)
- [API Security](./05-api-security.md)

---

## 📚 Further Reading

- 📖 *RESTful Web APIs* — Leonard Richardson & Mike Amundsen
- 🌐 [Roy Fielding's dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
- 🌐 [Best practices for REST API design — StackOverflow blog](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- 🎥 [Arpit Bhayani — REST vs GraphQL vs gRPC](https://www.youtube.com/watch?v=hkXzsB8D_mo)
