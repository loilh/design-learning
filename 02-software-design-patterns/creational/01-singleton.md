# Singleton Pattern

> **Category:** Software Design Patterns — Creational  
> **Difficulty:** Beginner  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Some resources should exist **exactly once** in an application:
- A database connection pool (you don't want 100 pools)
- A logging service (all logs should go to one place)
- A configuration manager (one source of truth for settings)
- An event bus (all events through one broker)

Without Singleton, you risk creating multiple instances that each hold separate state — causing data inconsistency, resource waste, and subtle bugs.

---

## 📖 Theory & Purpose

Singleton ensures a class has **only one instance** and provides a **global access point** to it.

### Two responsibilities:
1. **Control instantiation** — prevent anyone calling `new MyClass()` from getting a second instance
2. **Global access** — provide a well-known entry point (usually a static `getInstance()` method)

### How it works:
- Constructor is **private** (can't call `new` from outside)
- A static variable holds the **single instance**
- A static method **returns** the single instance, creating it if needed (lazy initialization)

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Lazy initialization** | Instance is created only when first requested, not at startup |
| **Eager initialization** | Instance is created when the class loads |
| **Thread safety** | Multiple threads requesting the instance simultaneously can create duplicates without proper locking |
| **Double-checked locking** | Optimization for thread-safe lazy initialization |

---

## 💡 Examples

### JavaScript Example

```js
class DatabaseConnection {
  static #instance = null;
  #connectionString;

  // Private constructor
  constructor(connectionString) {
    this.#connectionString = connectionString;
    console.log('DB connection created');
  }

  static getInstance(connectionString) {
    if (!DatabaseConnection.#instance) {
      DatabaseConnection.#instance = new DatabaseConnection(connectionString);
    }
    return DatabaseConnection.#instance;
  }

  query(sql) {
    console.log(`Running on ${this.#connectionString}: ${sql}`);
  }
}

// Usage
const db1 = DatabaseConnection.getInstance('postgres://localhost/mydb');
const db2 = DatabaseConnection.getInstance('postgres://localhost/otherdb');

console.log(db1 === db2); // true — same instance, second arg ignored!
db1.query('SELECT * FROM users');
```

### Python Example (Thread-safe)

```python
import threading

class Logger:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        with cls._lock:
            if cls._instance is None:
                cls._instance = super().__new__(cls)
                cls._instance._logs = []
        return cls._instance

    def log(self, message):
        self._logs.append(message)
        print(f"[LOG] {message}")

# Usage
log1 = Logger()
log2 = Logger()
print(log1 is log2)  # True
log1.log("App started")
log2.log("User logged in")
print(log1._logs)   # Both logs are here
```

---

## 🌍 Real-World Cases

| Company / System | How They Use It |
|---|---|
| **Java Runtime** | `Runtime.getRuntime()` — one JVM runtime per process |
| **Android** | `Application` class — one app instance with global context |
| **Spring Framework** | Beans are Singletons by default in the IoC container |
| **Node.js module system** | `require()` caches modules — effectively a singleton per module |
| **Redux store** | Single store per app — one source of truth for state |

### Case Study: Node.js require() Cache
When you `require('./db')` in Node.js, the module is executed once and cached. Every subsequent `require('./db')` returns the same exported object. This is Singleton behavior built into the module system — no manual implementation needed:

```js
// db.js
const pool = createConnectionPool(); // runs ONCE
module.exports = pool;

// anywhere.js
const db = require('./db'); // always the same pool
```

---

## ❓ Interview Questions

### Conceptual
1. What problem does Singleton solve? When is it overkill?
2. Why is Singleton often called an anti-pattern? (Hint: global state, testability)
3. How do you make a Singleton thread-safe? What are the trade-offs?
4. What's the difference between Singleton and a static class?

### Practical
1. Implement a thread-safe Singleton in your language of choice
2. How would you mock/test code that depends on a Singleton?
3. Refactor a Singleton-heavy design to be more testable

### Gotchas to Know
- **Testing is hard**: Singletons carry state between tests — reset it or use dependency injection instead
- **Distributed systems**: Singleton is per-process; in microservices, you need external coordination (Redis, ZooKeeper)
- **Subclassing is hard**: Subclassing a Singleton breaks the guarantee

---

## 🔗 Related Topics

- [Factory Method](./02-factory-method.md) — often used to create the singleton
- [Dependency Injection](../behavioral/04-mediator.md) — the modern alternative to global singletons

---

## 📚 Further Reading

- 📖 *Design Patterns* (GoF) — p. 127
- 📖 *Head First Design Patterns* — Chapter 5
- 🌐 [refactoring.guru/singleton](https://refactoring.guru/design-patterns/singleton)
- 🎥 [Christopher Okhravi — Singleton](https://www.youtube.com/watch?v=hUE_j6q0LTQ)
