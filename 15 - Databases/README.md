# Databases (Module 15)

How data outlives programs and stays correct under concurrent access at scale — a capstone that uses every prior layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Databases](./01%20-%20Databases.md) | The relational model & SQL, indexes (B-trees, tied to disk blocks & locality), ACID transactions & the write-ahead log, isolation levels & MVCC, normalization, SQL vs NoSQL, and scaling (replicas/sharding) |
| 02 | [Indexing & B-Trees](./02%20-%20Indexing%20and%20B-Trees.md) | Full scan vs index seek, why B+trees fit disk pages (shallow/wide), clustered vs secondary vs covering & composite indexes (leftmost-prefix), the read/write tradeoff, and reading EXPLAIN |
| 03 | [Transactions, ACID, Isolation & MVCC](./03%20-%20Transactions%20ACID%20Isolation%20and%20MVCC.md) | The write-ahead log (atomicity/durability), concurrency anomalies, isolation levels, locking vs MVCC, deadlocks & retries, and distributed transactions (2PC/sagas) |
| 04 | 🛠️ [Project — Mini Database (B-Tree Index + WAL Transactions)](./04%20-%20Project%20-%20Mini%20Database.md) | **Build it:** a key-value DB with a B-tree index (O(log n) lookups + range queries), BEGIN/COMMIT/ROLLBACK via a write-ahead log, and crash recovery proving atomicity + durability |

## Where this sits in the roadmap

```
   Networking (done)
   →  MODULE 15: Databases   ← you are here
      MODULE 16: Algorithms ...
```

> **The one idea to carry forward:** *Databases give you correctness + speed for shared, persistent data — don't reinvent them with files.* The right index is usually the biggest performance win; transactions/ACID (via the write-ahead log) answer Module 9's races and Module 10's durability; always use parameterized queries (Module 20).
