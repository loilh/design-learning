# Load Balancing

> **Track:** System Design → Fundamentals  
> **Difficulty:** Beginner → Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

When you horizontally scale to multiple servers, traffic must be distributed across them. Without a load balancer:
- Users must know server IP addresses directly
- If one server dies, those users get errors
- One server gets overloaded while others are idle
- No way to take a server offline for maintenance without user impact

---

## 📖 Theory & Purpose

A **load balancer** sits between clients and backend servers. It receives incoming requests and routes each one to an appropriate backend server, based on a **distribution algorithm** and **health checks**.

```
             ┌─────────────────────────────┐
Client ──→  │      Load Balancer           │
             │  (health check + routing)   │
             └──────┬─────────┬────────────┘
                    │         │         │
              Server A    Server B    Server C
```

---

## 🔑 Core Concepts

### L4 vs L7 Load Balancing

| | L4 (Transport Layer) | L7 (Application Layer) |
|---|---|---|
| **Operates on** | IP + TCP/UDP | HTTP headers, URLs, cookies |
| **Speed** | Very fast (no packet inspection) | Slower (inspects content) |
| **Routing by** | IP address + port | URL path, hostname, cookie, header |
| **SSL termination** | No (passes through) | Yes |
| **Use case** | Raw throughput, gaming, VoIP | Web apps, APIs, microservices |
| **Example** | AWS NLB, HAProxy TCP mode | AWS ALB, Nginx, Traefik |

### Distribution Algorithms

| Algorithm | How It Works | Best For |
|---|---|---|
| **Round Robin** | Requests go to each server in turn: A, B, C, A, B, C | Servers with equal capacity |
| **Weighted Round Robin** | Server A gets 3x more traffic than B | Mixed server capacities |
| **Least Connections** | Route to server with fewest active connections | Long-lived connections (WebSockets) |
| **Least Response Time** | Route to server that is fastest right now | When servers have variable performance |
| **IP Hash** | Hash client IP → always same server | Stateful apps needing sticky sessions |
| **URL Hash** | Hash request URL → always same server | Cache locality (same URL = same cached response) |
| **Random** | Pick randomly | Simple, uniform servers |

### Health Checks

The load balancer periodically pings backends to detect failures:

```
Active health check:
  Every 5s → GET /health → expect HTTP 200 within 2s
  If 3 consecutive failures → mark server DOWN → stop routing to it
  When server recovers → gradually add back (connection draining first)

Passive health check:
  Monitor real traffic errors
  If error rate > threshold → remove from pool
```

---

## 💡 Examples

### Nginx Load Balancer Config

```nginx
# nginx.conf

upstream backend_servers {
    # Weighted round-robin
    server 10.0.0.1:8080 weight=3;
    server 10.0.0.2:8080 weight=1;
    server 10.0.0.3:8080 weight=1;

    # Health check
    keepalive 32;
}

upstream ws_servers {
    # Least connections for WebSockets
    least_conn;
    server 10.0.1.1:8080;
    server 10.0.1.2:8080;
    server 10.0.1.3:8080;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /ws/ {
        proxy_pass http://ws_servers;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Session Stickiness — The Problem

```
User logs in → Server A handles request → session created on Server A
Next request → Load balancer routes to Server B → session NOT found → logged out! ❌

Solutions:
1. Sticky sessions (IP hash) → always route to same server (bad: uneven load if one user is heavy)
2. Session in Redis → any server can read session → stateless ✅
3. JWT tokens → session in the token → no server-side state ✅
```

---

## 🌍 Real-World Cases

| Company | Load Balancing Approach |
|---|---|
| **Netflix** | AWS Elastic Load Balancer + Zuul (L7) for routing to microservices; client-side load balancing with Ribbon for internal services |
| **Google** | Maglev — software-based L4 LB using consistent hashing; Andromeda for GCP VPC load balancing |
| **Cloudflare** | Anycast routing: same IP announced from every data center; BGP routes client to nearest DC |
| **Facebook** | Katran — eBPF-based L4 LB running directly in kernel; replaced hardware LBs for efficiency |

### Case Study: Client-Side vs Server-Side Load Balancing

Most systems use **server-side LB** (client talks to LB, LB talks to servers).

Netflix uses **client-side LB** for internal microservice calls:
- Each service instance registers with **Eureka** (service registry)
- Client service fetches list of healthy instances from Eureka
- Client uses **Ribbon** to pick which instance to call (round-robin or weighted)
- **Advantage:** no single LB bottleneck; each service client is its own LB
- **Disadvantage:** logic in every client; harder to update routing rules

---

## ❓ Interview Questions

1. What is the difference between L4 and L7 load balancing? When do you use each?
2. How do you handle sticky sessions when scaling horizontally? What are the trade-offs?
3. What is "connection draining" and why is it important during deployments?
4. How does Anycast routing work and why does Cloudflare use it?
5. What happens when the load balancer itself is the single point of failure? (Active-passive LB pair; floating IP; DNS-based failover)
6. How does consistent hashing help with load balancing in distributed caches?

---

## 🔗 Related Topics

- [Scalability](./01-scalability.md) — LB is the entry point to horizontal scaling
- [Consistent Hashing](./08-consistent-hashing.md) — used in distributed LB strategies
- [Rate Limiting](./09-rate-limiting.md) — LBs often perform rate limiting
- [API Gateway](../04-architecture-patterns/07-api-gateway.md) — L7 LB with extra features

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 5 (Replication touches on leader election, similar concepts)
- 🎥 [ByteByteGo — Load Balancing explained](https://www.youtube.com/watch?v=sCR3SAVdyCc)
- 🎥 [Hussein Nasser — L4 vs L7](https://www.youtube.com/watch?v=aKMLgFVxZYk)
- 📄 [Google Maglev paper](https://research.google/pubs/pub44824/)
- 🌐 [Nginx load balancing docs](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
