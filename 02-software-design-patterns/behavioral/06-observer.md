# Observer Pattern

> **Category:** Software Design Patterns — Behavioral  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

You have an object (say, a stock price feed) whose state changes, and multiple other objects (UI widget, alert system, logger) need to react when it changes.

**Naive approach:** the stock feed directly calls all dependents:
```js
stockFeed.updatePrice = (price) => {
  uiWidget.refresh(price);     // tightly coupled!
  alertSystem.check(price);    // adding more dependents means modifying this method
  logger.log(price);           // violation of Open/Closed principle
}
```

Every new subscriber requires modifying the publisher. The publisher must know about all subscribers. This is a maintenance nightmare.

---

## 📖 Theory & Purpose

Observer defines a **one-to-many dependency** so that when one object (the **Subject/Publisher**) changes state, all its dependents (**Observers/Subscribers**) are notified and updated automatically.

The key insight: the Subject doesn't need to know *who* is observing — just that *someone* can be notified via a standard interface.

### Structure
```
Subject (Publisher)
  - observers: List<Observer>
  - subscribe(observer)
  - unsubscribe(observer)
  - notify()       ← calls observer.update() on each

Observer (Subscriber) — interface
  - update(data)

ConcreteObserver implements Observer
  - update(data) { do something with data }
```

---

## 🔑 Core Concepts

| Term | Definition |
|---|---|
| **Subject / Publisher** | The object that holds state and notifies observers |
| **Observer / Subscriber** | Object that wants to be notified of changes |
| **Push model** | Subject sends data to observers in the `notify()` call |
| **Pull model** | Subject notifies, observers pull what they need from the subject |
| **Event bus** | Decoupled variant where a broker holds the subject/observer mapping |

---

## 💡 Examples

### TypeScript Example

```typescript
interface Observer {
  update(price: number): void;
}

class StockFeed {
  private observers: Observer[] = [];
  private price: number = 0;

  subscribe(observer: Observer) {
    this.observers.push(observer);
  }

  unsubscribe(observer: Observer) {
    this.observers = this.observers.filter(o => o !== observer);
  }

  setPrice(price: number) {
    this.price = price;
    this.notify();
  }

  private notify() {
    this.observers.forEach(o => o.update(this.price));
  }
}

class PriceDisplay implements Observer {
  update(price: number) {
    console.log(`Display: $${price}`);
  }
}

class AlertSystem implements Observer {
  update(price: number) {
    if (price > 200) console.log(`ALERT: Price over $200!`);
  }
}

// Usage
const feed = new StockFeed();
const display = new PriceDisplay();
const alert = new AlertSystem();

feed.subscribe(display);
feed.subscribe(alert);

feed.setPrice(150); // Display: $150
feed.setPrice(210); // Display: $210, ALERT: Price over $200!

feed.unsubscribe(alert);
feed.setPrice(250); // Display: $250 (alert is gone)
```

### JavaScript Native Events (built-in Observer)

```js
// The DOM event system IS the Observer pattern
button.addEventListener('click', () => console.log('clicked'));
button.addEventListener('click', () => analytics.track('btn-click'));

// EventEmitter in Node.js
const EventEmitter = require('events');
const emitter = new EventEmitter();

emitter.on('data', (payload) => console.log('received:', payload));
emitter.emit('data', { user: 'loi' }); // notifies all listeners
```

---

## 🌍 Real-World Cases

| System | How Observer is Used |
|---|---|
| **React / Vue / Angular** | State change → component re-render (reactivity system) |
| **Redux** | `store.subscribe()` — UI subscribes to store state changes |
| **RxJS / ReactiveX** | Observables are the formal, functional evolution of this pattern |
| **WebSockets** | Server pushes updates to all subscribed clients |
| **Git hooks** | Pre-commit, post-merge hooks are observers on repository events |
| **Kafka / message queues** | Consumer groups subscribe to topics; producer is the subject |

### Case Study: Vue.js Reactivity
Vue 3's reactivity system uses a Proxy-based Observer:
1. You declare `const count = ref(0)` — this creates a reactive Subject
2. Any component that *reads* `count` in its render function is automatically registered as an Observer
3. When `count.value++` runs, Vue's scheduler notifies all dependent components to re-render
4. You never manually subscribe or unsubscribe — Vue tracks dependencies automatically

---

## ❓ Interview Questions

### Conceptual
1. What is the difference between Observer and Pub/Sub? (Pub/Sub uses a message broker; Observer is direct)
2. What are the risks of not calling `unsubscribe`? (Memory leaks — "lapsed listener" problem)
3. Push vs. pull model — when would you choose each?
4. How does Observer relate to the Open/Closed principle?

### Practical
1. Implement a simple event emitter from scratch
2. How would you use Observer to implement an undo system?
3. What's wrong with this code? (Show circular dependency between observer and subject)

---

## 🔗 Related Topics

- [Mediator](./04-mediator.md) — reduces coupling further via a central broker
- [Command](./02-command.md) — often used together for event-driven architectures
- [Strategy](./08-strategy.md) — observers are essentially pluggable strategies for reaction

---

## 📚 Further Reading

- 📖 *Design Patterns* (GoF) — p. 293
- 📖 *Head First Design Patterns* — Chapter 2 (Observer gets its own chapter)
- 🌐 [refactoring.guru/observer](https://refactoring.guru/design-patterns/observer)
- 🎥 [Christopher Okhravi — Observer](https://www.youtube.com/watch?v=_BpmfnqjgzQ)
- 🌐 [RxJS — the reactive evolution](https://rxjs.dev)
