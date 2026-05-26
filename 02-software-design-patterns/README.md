# 🧩 Software Design Patterns

> Design patterns are reusable solutions to commonly occurring problems in software design. They are not finished code — they are blueprints you adapt.

*"Each pattern describes a problem that occurs over and over again in our environment, and then describes the core of the solution to that problem."*  
— Christopher Alexander (adapted for software by GoF)

---

## 📑 The 23 Gang of Four (GoF) Patterns

### 🏗️ Creational — How objects are created

| # | Pattern | Core Idea | Difficulty |
|---|---|---|---|
| [01](./creational/01-singleton.md) | Singleton | One instance only | ⭐ |
| [02](./creational/02-factory-method.md) | Factory Method | Subclass decides which object to create | ⭐⭐ |
| [03](./creational/03-abstract-factory.md) | Abstract Factory | Family of related objects | ⭐⭐ |
| [04](./creational/04-builder.md) | Builder | Step-by-step complex object construction | ⭐⭐ |
| [05](./creational/05-prototype.md) | Prototype | Clone existing objects | ⭐ |

### 🔧 Structural — How objects are composed

| # | Pattern | Core Idea | Difficulty |
|---|---|---|---|
| [06](./structural/01-adapter.md) | Adapter | Bridge incompatible interfaces | ⭐ |
| [07](./structural/02-bridge.md) | Bridge | Separate abstraction from implementation | ⭐⭐⭐ |
| [08](./structural/03-composite.md) | Composite | Tree structures of objects | ⭐⭐ |
| [09](./structural/04-decorator.md) | Decorator | Add behavior without subclassing | ⭐⭐ |
| [10](./structural/05-facade.md) | Facade | Simplified interface to complex subsystem | ⭐ |
| [11](./structural/06-flyweight.md) | Flyweight | Share fine-grained objects efficiently | ⭐⭐⭐ |
| [12](./structural/07-proxy.md) | Proxy | Placeholder that controls access | ⭐⭐ |

### 🎭 Behavioral — How objects communicate

| # | Pattern | Core Idea | Difficulty |
|---|---|---|---|
| [13](./behavioral/01-chain-of-responsibility.md) | Chain of Responsibility | Pass request along a chain | ⭐⭐ |
| [14](./behavioral/02-command.md) | Command | Encapsulate requests as objects | ⭐⭐ |
| [15](./behavioral/03-iterator.md) | Iterator | Traverse collections uniformly | ⭐ |
| [16](./behavioral/04-mediator.md) | Mediator | Centralize object communication | ⭐⭐ |
| [17](./behavioral/05-memento.md) | Memento | Capture and restore state | ⭐⭐ |
| [18](./behavioral/06-observer.md) | Observer | Notify dependents of changes | ⭐⭐ |
| [19](./behavioral/07-state.md) | State | Change behavior based on state | ⭐⭐ |
| [20](./behavioral/08-strategy.md) | Strategy | Swap algorithms at runtime | ⭐ |
| [21](./behavioral/09-template-method.md) | Template Method | Define algorithm skeleton, subclass fills steps | ⭐ |
| [22](./behavioral/10-visitor.md) | Visitor | Add operations without changing classes | ⭐⭐⭐ |
| [23](./behavioral/11-interpreter.md) | Interpreter | Language grammar as objects | ⭐⭐⭐ |

---

## 🧠 Mental Model for Patterns

Ask three questions when you encounter a problem:

1. **What varies?** (put it behind an interface)
2. **What stays the same?** (put it in the base class/function)
3. **Who needs to know about whom?** (reduce coupling)

---

## 📚 Resources

- 📖 *Design Patterns: Elements of Reusable OO Software* — GoF (the bible)
- 📖 *Head First Design Patterns* — Freeman & Robson (visual, beginner-friendly)
- 📖 *Dive Into Design Patterns* — Alexander Shvets (free: refactoring.guru)
- 🌐 [refactoring.guru/design-patterns](https://refactoring.guru/design-patterns) — best visual explanations
- 🎥 [Christopher Okhravi — Design Patterns](https://www.youtube.com/playlist?list=PLrhzvIcii0T9S2X5n1GIKAZ1UjMTgsBT1) — excellent deep dives
- 🎥 [Fireship — Design Patterns in 10 min](https://www.youtube.com/watch?v=tv-_1er1mWI)
