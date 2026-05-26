# Storage Engines: B-Tree vs LSM-Tree

> **Track:** System Design → Database Internals  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Every database must answer: **how do we store data on disk and read it back efficiently?**

The storage engine is the core of a database. Different workloads have radically different needs:
- OLTP (many small reads/writes): need fast random access
- Analytics (large sequential scans): need high throughput
- Write-heavy IoT: need fast writes more than fast reads

The storage engine choice determines: write speed, read speed, disk usage, compaction overhead, and query types supported.

---

## 📖 B-Tree (The Classic)

### How B-Tree Works

A **B-Tree** (Balanced Tree) is a self-balancing tree where each node stores **sorted key-value pairs** and pointers to child nodes.

```
              ┌──────────────┐
              │  20  |  60   │     ← root node (page)
              └──┬───┴───┬───┘
         ┌───────┘       └───────┐
    ┌────┴────┐           ┌──────┴────┐
    │ 5 | 10  │           │ 40 | 50   │    ← internal nodes
    └────┬────┘           └──────┬────┘
         │                       │
   ┌─────┴──┐             ┌──────┴──┐
   │leaf    │             │leaf     │      ← leaf nodes (actual data)
   │ 5,7,10 │             │40,45,50 │
   └────────┘             └─────────┘
```

**Every leaf node stores the full row** (clustered index in InnoDB) or a pointer to it.

### B-Tree Read: O(log N)

```
Find key = 45:
  1. Read root → "45 is between 20 and 60" → go right child
  2. Read node → "45 is between 40 and 50" → go right child
  3. Read leaf → found 45 ✅

Typically 3-4 page reads for a 1TB database (B-tree height is shallow)
```

### B-Tree Write: In-Place Update

```
Update key = 45:
  1. Find the leaf page containing 45
  2. Modify the value in that page (in memory)
  3. Write the modified page back to disk

Problem: Random I/O — writing to any random page location
  → HDD: ~10ms per random seek  → bottleneck at high write rates
  → SSD: better, but still has write amplification
```

### Write-Ahead Log (WAL)

Before modifying any page, B-tree databases write the change to an append-only WAL:

```
WAL (sequential append):
  LSN 1001: UPDATE users SET name='Loi' WHERE id=42
  LSN 1002: INSERT INTO orders VALUES (...)
  LSN 1003: ...

Then the actual B-tree page is updated (possibly later, in batches).

On crash: replay WAL from last checkpoint → database recovers to consistent state
```

---

## 📖 LSM-Tree (Log-Structured Merge Tree)

### The Key Insight

**All writes are sequential appends.** No random writes to disk. This makes LSM-trees extremely fast for write-heavy workloads.

### How LSM-Tree Works

```
Write path:
  1. Incoming write → append to WAL (disk, sequential)
  2. Write to MemTable (in-memory sorted tree, e.g. red-black tree)
  3. When MemTable is full → flush to disk as immutable SSTable (Sorted String Table)
  4. Background: merge SSTables (compaction) to remove duplicates/deletes

SSTables: sorted, immutable files on disk
  sstable-L0-001.sst:  user:1=v1, user:5=v2, user:9=v3
  sstable-L0-002.sst:  user:3=v2, user:5=v3 (update to user:5)
  sstable-L0-003.sst:  user:1=v2 (update to user:1)
```

### Compaction

```
Before compaction (3 SSTables, user:5 exists in 2):
  L0: [user:1=v1, user:5=v2], [user:3=v2, user:5=v3], [user:1=v2]

After compaction (1 merged SSTable, latest values win):
  L1: [user:1=v2, user:3=v2, user:5=v3]
```

### Read Path (slower than B-tree)

```
Read key = user:5:
  1. Check MemTable first (in memory, fast)
  2. Check SSTable L0 from newest to oldest
  3. Check SSTable L1...
  
Could check many SSTables → Use Bloom Filter to skip files that don't contain the key
Bloom filter: "Is user:5 in this file?" — false positives possible, never false negatives
```

---

## 🔑 B-Tree vs LSM-Tree Comparison

| Aspect | B-Tree | LSM-Tree |
|---|---|---|
| **Write performance** | Moderate (random I/O) | Excellent (sequential, append-only) |
| **Read performance** | Excellent (O(log N)) | Good (check Bloom filter first) |
| **Space amplification** | Low (no duplicates) | High (duplicates until compaction) |
| **Write amplification** | Moderate | High (data written multiple times during compaction) |
| **Compaction** | None (in-place updates) | Background process (CPU + I/O overhead) |
| **Range queries** | Fast (sequential leaf scan) | Moderate (merge across SSTables) |
| **Used by** | MySQL/InnoDB, PostgreSQL, SQLite | RocksDB, Cassandra, LevelDB, HBase |
| **Best for** | Read-heavy, mixed OLTP | Write-heavy, time-series, log data |

---

## 🌍 Real-World Cases

| System | Storage Engine | Why |
|---|---|---|
| **MySQL** | InnoDB (B-tree) | ACID transactions, general OLTP |
| **PostgreSQL** | B-tree (heap + indexes) | Reliability, full SQL |
| **RocksDB** | LSM-tree | Used by MyRocks (MySQL), TiKV, CockroachDB — write-heavy embedded DB |
| **Cassandra** | LSM-tree (based on Bigtable) | Massive write throughput, time-series |
| **HBase** | LSM-tree | Bigtable clone, column-oriented |
| **LevelDB / RocksDB** | LSM-tree | Embedded DB in Chrome, Facebook |
| **Elasticsearch** | Lucene (inverted index on top of LSM) | Full-text search |

### Case Study: Facebook's RocksDB
Facebook's MyRocks (RocksDB as MySQL storage engine):
- **10x better write performance** than InnoDB on flash storage
- **2x compression** → halved storage costs
- **Same SQL interface** — developers didn't need to change queries
- Trade-off: occasional compaction spikes; reads slightly slower for point lookups
- Used for UDB (user database), Graph DB, Messenger

---

## ❓ Interview Questions

1. What is a B-tree and how does it support range queries efficiently?
2. What is an LSM-tree? Why is it better for write-heavy workloads?
3. What is write amplification and where does it occur in B-trees vs LSM-trees?
4. What is compaction in LSM-trees? What are its costs?
5. What is a Bloom filter and how does it speed up LSM-tree reads?
6. What is a WAL (Write-Ahead Log) and why do all databases need it?
7. When would you choose Cassandra (LSM) over PostgreSQL (B-tree)?

---

## 🔗 Related Topics

- [Indexing](./02-indexing.md) — B-tree is also the foundation of database indexes
- [Database Replication](./04-replication.md) — storage engine affects replication strategy
- [NoSQL Internals](./06-nosql-internals.md) — Cassandra/HBase use LSM-tree

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 3: Storage and Retrieval (**critical chapter**)
- 🎥 [Hussein Nasser — B-trees vs LSM trees](https://www.youtube.com/watch?v=5NMvvCSK6oY)
- 🎥 [Arpit Bhayani — How databases store data](https://www.youtube.com/watch?v=E7sWbBjVoHA)
- 📄 [The Log-Structured Merge-Tree (original paper) — O'Neil et al.](https://www.cs.umb.edu/~poneil/lsmtree.pdf)
- 🌐 [RocksDB documentation](https://rocksdb.org/docs/)
