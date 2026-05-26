# Indexing Deep Dive

> **Track:** System Design → Database Internals  
> **Difficulty:** Intermediate → Advanced  
> **Last updated:** 2026-05-26

---

## 🔴 Problem it Solves

Without indexes, every query scans the entire table (Full Table Scan):

```sql
-- No index on email column
SELECT * FROM users WHERE email = 'loi@herond.org';
-- Database reads ALL 100M rows and checks each one → O(N) → ~30 seconds ❌

-- With index on email
-- Database uses B-tree to find the row directly → O(log N) → ~1ms ✅
```

Indexes are the most impactful single change you can make to query performance. A missing index can make a query 10,000x slower.

---

## 📖 Theory: How B-Tree Indexes Work

A database index is a **separate data structure** that stores a sorted copy of one or more columns, with pointers back to the original row.

```
Table: users (100M rows)
  id    email                  name       created_at
  1     alice@example.com      Alice      2020-01-01
  2     bob@example.com        Bob        2020-01-02
  42    loi@herond.org         Loi        2026-05-01
  ...

Index on email (B-tree):
  alice@example.com  → row pointer (page 4, slot 1)
  bob@example.com    → row pointer (page 4, slot 2)
  loi@herond.org     → row pointer (page 7801, slot 5)
  ...sorted alphabetically...
```

Query `WHERE email = 'loi@herond.org'`:
1. Binary search in B-tree index → find pointer → 3-4 disk reads
2. Follow pointer to actual row → 1 disk read
3. Total: ~4 disk reads vs 100M rows scanned

---

## 🔑 Index Types

### 1. Primary Index (Clustered Index)

In InnoDB/MySQL: **the table IS stored sorted by the primary key**. The leaf nodes of the primary B-tree contain the actual row data.

```
Clustered index on id:
  Leaf pages: [id=1, email=alice, ...] [id=2, email=bob, ...]
                                         ↑ actual data, sorted by id

Benefit: Range queries by primary key are fast (sequential reads)
Cost:    Inserts must maintain sorted order → potential page splits
```

### 2. Secondary Index (Non-Clustered)

All non-primary indexes store: **(indexed column value → primary key value → actual row)**

```
Secondary index on email:
  B-tree leaf: [email=alice@..., pk=1] [email=bob@..., pk=2] [email=loi@..., pk=42]

Query by email:
  1. Search secondary B-tree → find pk=42
  2. Search primary B-tree with pk=42 → find actual row  ← "double lookup"

This double lookup is called INDEX LOOKUP or "bookmark lookup"
```

### 3. Composite Index

Index on multiple columns together:

```sql
CREATE INDEX idx_user_status ON orders (user_id, status, created_at);
```

**Left-prefix rule**: Composite index can be used for queries that filter by the LEFTMOST columns:

```sql
-- ✅ Uses index (filters by user_id)
WHERE user_id = 42

-- ✅ Uses index (filters by user_id AND status)
WHERE user_id = 42 AND status = 'pending'

-- ✅ Uses index fully (all 3 columns)
WHERE user_id = 42 AND status = 'pending' ORDER BY created_at

-- ❌ Does NOT use index (skips user_id)
WHERE status = 'pending'
```

**Column order in composite index matters:**
```
High selectivity (many distinct values) → place first
Low selectivity (few distinct values like boolean) → place last

Index on (is_active, user_id): bad — 50% of rows are active
Index on (user_id, is_active): good — filters to one user first
```

### 4. Covering Index

An index that **contains all columns a query needs** — the database never needs to touch the actual table.

```sql
-- Query:
SELECT user_id, status, created_at FROM orders WHERE user_id = 42;

-- Covering index:
CREATE INDEX idx_covering ON orders (user_id, status, created_at);
-- All needed columns (user_id, status, created_at) are in the index leaf
-- → Zero trips to the actual table row ✅ Very fast!
```

### 5. Partial Index

Index only a subset of rows — saves space and makes index smaller/faster:

```sql
-- Index only active users (not the 90% who are inactive)
CREATE INDEX idx_active_users ON users (email) WHERE is_active = true;

-- Index only recent orders
CREATE INDEX idx_recent_orders ON orders (user_id, created_at)
  WHERE created_at > '2026-01-01';
```

### 6. Hash Index

Stores hash of key → pointer. O(1) exact lookups, but **no range queries**:

```
Hash("loi@herond.org") = 8f3a... → page 7801

Queries:
  WHERE email = 'loi@herond.org'  ✅ O(1)
  WHERE email LIKE 'loi%'          ❌ Can't use hash index
  WHERE created_at > '2026-01-01'  ❌ No ordering
```

Used by: PostgreSQL (explicitly), InnoDB adaptive hash index (automatic)

### 7. Full-Text Index (Inverted Index)

For text search — maps each word to the documents containing it:

```
Documents:
  doc1: "system design interview"
  doc2: "distributed system architecture"
  doc3: "design patterns in Java"

Inverted index:
  "system"      → [doc1, doc2]
  "design"      → [doc1, doc3]
  "interview"   → [doc1]
  "distributed" → [doc2]

Query: "system design"
  → intersect [doc1, doc2] ∩ [doc1, doc3] = [doc1] ✅
```

Used by: PostgreSQL GIN index, Elasticsearch (Lucene), MySQL FULLTEXT

---

## 💡 Index Selection: EXPLAIN

Always use `EXPLAIN` / `EXPLAIN ANALYZE` to understand query plans:

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 AND status = 'pending';

-- Output:
Index Scan using idx_user_status on orders
  (cost=0.43..8.45 rows=3 width=180)
  (actual time=0.021..0.025 rows=3 loops=1)
  Index Cond: ((user_id = 42) AND (status = 'pending'))

-- Key things to check:
--   "Seq Scan" → full table scan → need an index!
--   "Index Scan" → using index → good
--   "Index Only Scan" → covering index → best!
--   rows= estimate vs actual → large mismatch = stale statistics
```

---

## 🚧 Index Trade-offs

| Benefit | Cost |
|---|---|
| Faster SELECT queries | Slower INSERT / UPDATE / DELETE (must update index too) |
| Faster ORDER BY, GROUP BY | Disk space (index can be larger than table) |
| Faster JOINs | Memory usage (index pages in buffer pool) |

**Rule:** Don't over-index. A table with 20 indexes will have very slow writes.

---

## 🌍 Real-World Cases

| Company | Index Strategy |
|---|---|
| **Instagram** | Covered all hot query patterns with composite indexes; avoided N+1 via denormalization |
| **Shopify** | Composite indexes on (shop_id, created_at) for all per-shop range queries |
| **GitHub** | Partial indexes on active repositories; full-text search via Elasticsearch |
| **Stack Overflow** | SQL Server with carefully tuned clustered/nonclustered indexes; aggressive caching on top |

### The N+1 Problem (Index-Related)

```python
# N+1 problem: 1 query for posts, then N queries for each post's author
posts = db.query("SELECT * FROM posts LIMIT 100")
for post in posts:
    author = db.query("SELECT * FROM users WHERE id = ?", post.user_id)  # N queries!

# Fix 1: JOIN
SELECT p.*, u.name FROM posts p JOIN users u ON p.user_id = u.id LIMIT 100

# Fix 2: Eager loading
user_ids = [p.user_id for p in posts]
users = db.query("SELECT * FROM users WHERE id IN (?)", user_ids)  # 1 query

# Ensure index on users.id (primary key — already indexed)
# And index on posts.user_id for the JOIN condition
```

---

## ❓ Interview Questions

1. What is an index and how does a B-tree index work internally?
2. What is the left-prefix rule for composite indexes?
3. What is a covering index? Give an example where it helps.
4. What are the trade-offs of adding many indexes?
5. What is the difference between a clustered and non-clustered index?
6. How would you optimize this slow query? (Show EXPLAIN output with full table scan)
7. What is a partial index and when would you use it?
8. How does a full-text / inverted index work?

---

## 🔗 Related Topics

- [Storage Engines](./01-storage-engines.md) — B-tree is both storage engine and index structure
- [Query Optimization](./03-query-optimization.md) — indexes are the main lever
- [Database Sharding](../01-fundamentals/04-database-sharding.md) — shard key should align with index strategy

---

## 📚 Further Reading

- 📖 *Designing Data-Intensive Applications* — Chapter 3 (Storage & Retrieval)
- 📖 *Use the Index, Luke* — free online at use-the-index-luke.com (**best resource on indexing**)
- 🎥 [Arpit Bhayani — Database Indexing](https://www.youtube.com/watch?v=fsG1XaZEa78)
- 🎥 [Hussein Nasser — Postgres Indexing](https://www.youtube.com/watch?v=-qNSXK7s7_w)
- 🌐 [PostgreSQL documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
