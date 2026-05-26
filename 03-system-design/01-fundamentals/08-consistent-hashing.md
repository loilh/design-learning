# Consistent Hashing

> **Track:** System Design → Fundamentals  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

When you have a distributed cache or database cluster with N nodes and use simple modulo hashing:

```
key → hash(key) % N → node
```

Adding or removing a node changes N, which remaps **almost every key** to a different node:

```
4 nodes: hash("user:42") % 4 = 2  → Node 2
5 nodes: hash("user:42") % 5 = 3  → Node 3  ← DIFFERENT!

With 4→5 nodes: ~80% of keys remap to new nodes
This means a massive cache miss storm, huge DB load spike
```

Consistent hashing solves this: when a node is added/removed, only `1/N` fraction of keys need to move.

---

## 📖 Theory & Purpose

### The Ring (Hash Space)

Imagine all possible hash values arranged in a circle (ring) from 0 to 2³²−1:

```
         0
    330  |  30
  300    |    60
270  ────●────  90     ← "Ring" of hash values
  240    |   120
    210  |  150
        180

Each node gets a position on the ring based on hash(node_id)
```

### Placing Nodes

```
hash("node-A") = 90   → Node A at position 90
hash("node-B") = 180  → Node B at position 180
hash("node-C") = 270  → Node C at position 270
hash("node-D") = 360  → Node D at position 360/0

Ring: 0 ──[90:A]──[180:B]──[270:C]──[360/0:D]── back to 0
```

### Finding a Key's Node

Walk clockwise from the key's hash position until you hit a node:

```
hash("user:42") = 140
Walk clockwise from 140 → hit Node B at 180
→ Key belongs to Node B

hash("user:99") = 320
Walk clockwise from 320 → hit Node D at 360
→ Key belongs to Node D
```

### Adding a Node

```
Add Node E at position 210:
Ring: 0 ──[90:A]──[180:B]──[210:E]──[270:C]──[360:D]──

Keys that were between 180-210 (belonged to C) now belong to E
Only those keys need to move. ~1/5 of B's keys → minimal disruption ✅
```

### Virtual Nodes (VNodes)

A problem with basic consistent hashing: random node placement creates uneven load. One node might own 40% of the ring.

**Solution:** Each physical node gets multiple virtual positions on the ring.

```
Node A → hashed at positions: 30, 110, 200, 310   (4 virtual nodes)
Node B → hashed at positions: 70, 150, 250, 350
Node C → hashed at positions: 20, 140, 230, 320

With 150 vnodes per physical node:
  - Load is very evenly distributed
  - When a node fails, its 150 vnodes are each picked up by different neighbors
    → Load spreads across all remaining nodes (not concentrated on one neighbor)
```

---

## 💡 Python Implementation

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes=None, virtual_nodes=150):
        self.virtual_nodes = virtual_nodes
        self.ring = {}         # hash position → node name
        self.sorted_keys = []  # sorted list of hash positions

        for node in (nodes or []):
            self.add_node(node)

    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

    def add_node(self, node: str):
        for i in range(self.virtual_nodes):
            virtual_key = f"{node}:vnode:{i}"
            hash_pos = self._hash(virtual_key)
            self.ring[hash_pos] = node
            bisect.insort(self.sorted_keys, hash_pos)

    def remove_node(self, node: str):
        for i in range(self.virtual_nodes):
            virtual_key = f"{node}:vnode:{i}"
            hash_pos = self._hash(virtual_key)
            del self.ring[hash_pos]
            idx = bisect.bisect_left(self.sorted_keys, hash_pos)
            self.sorted_keys.pop(idx)

    def get_node(self, key: str) -> str:
        if not self.ring:
            return None
        hash_pos = self._hash(key)
        # Find first node clockwise from hash_pos
        idx = bisect.bisect(self.sorted_keys, hash_pos)
        if idx == len(self.sorted_keys):
            idx = 0  # wrap around the ring
        return self.ring[self.sorted_keys[idx]]

# Usage
ring = ConsistentHashRing(nodes=["cache-1", "cache-2", "cache-3"])
print(ring.get_node("user:42"))    # → cache-2
print(ring.get_node("user:99"))    # → cache-1

# Add new node — only ~25% of keys remap
ring.add_node("cache-4")
print(ring.get_node("user:42"))    # might still be cache-2
```

---

## 🌍 Real-World Cases

| System | Usage |
|---|---|
| **Amazon DynamoDB** | Consistent hashing to distribute partitions across nodes |
| **Apache Cassandra** | Each node owns a range of the token ring; vnodes (256 per node by default) |
| **Amazon S3** | Distributes objects across storage nodes using consistent hashing |
| **Redis Cluster** | 16,384 hash slots assigned to nodes; slots moved on rebalance |
| **Memcached (libketama)** | Industry standard client-side consistent hashing library |
| **Nginx** | Consistent hashing upstream for cache proxy backends |

### Redis Cluster vs Pure Consistent Hashing

Redis Cluster uses a slot-based approach:
```
16,384 hash slots total
hash_slot = CRC16(key) % 16384

3 nodes → each gets ~5,461 slots
  Node A: slots 0-5460
  Node B: slots 5461-10922
  Node C: slots 10923-16383

Adding Node D: move ~4K slots from each existing node to D
→ Similar effect to consistent hashing, but simpler coordination
```

---

## ❓ Interview Questions

1. What is the problem with simple modulo hashing (`hash(key) % N`) in distributed systems?
2. How does consistent hashing solve the resharding problem?
3. What are virtual nodes and why are they important?
4. How does Cassandra use consistent hashing with virtual nodes?
5. If a node fails in a consistent hash ring, where does its traffic go?
6. How do you implement consistent hashing in code? (Walk through the sorted array approach)

---

## 🔗 Related Topics

- [Database Sharding](./04-database-sharding.md) — consistent hashing is the solution to resharding
- [Caching](./03-caching.md) — distributed cache nodes use consistent hashing
- [Load Balancing](./02-load-balancing.md) — consistent hashing for sticky routing

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 6 (Partitioning)
- 🎥 [Gaurav Sen — Consistent Hashing](https://www.youtube.com/watch?v=zaRkONvyGr8)
- 🎥 [ByteByteGo — Consistent Hashing](https://www.youtube.com/watch?v=UF9Iqmg94tk)
- 📄 [Original consistent hashing paper — Karger et al. 1997](https://dl.acm.org/doi/10.1145/258533.258660)
