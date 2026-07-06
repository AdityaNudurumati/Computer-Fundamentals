# Indexing & B-Trees in Depth — How Databases Find Data Fast

> **Deep-dive 02 of Module 15 ([Databases](./01%20-%20Databases.md)).** Lesson 01 introduced indexes as B-trees; here we go deep on *why* B-trees are the right structure for disk-backed data, how indexes turn slow scans into fast seeks, and how to use them well. Prerequisites: Module 15 lesson 01, Module 10 (blocks/storage), Module 7 (locality), Module 17 (trees).

---

# 1. Definition

### What is a database index?

A **database index** is an auxiliary data structure that lets the database find rows matching a query **without scanning the entire table** — turning an O(n) full scan into an O(log n) lookup. It's a sorted structure mapping **column values → row locations**, usually implemented as a **B-tree** (technically a **B+tree**).

> **Recall (lesson 01):** without an index, `WHERE email = ?` requires a **full table scan** (read every row, O(n)); an index makes it a fast **seek** (O(log n)). Indexes speed reads but slow writes (each write must update the index too). This lesson opens *how*.

> **New words:**
> - **Full table scan:** reading every row to find matches — O(n), slow on large tables.
> - **Index seek:** using an index to jump near the answer — O(log n).
> - **B-tree / B+tree:** a balanced, shallow, wide tree designed for block-based storage (Module 10) — the standard index structure.
> - **Query planner:** the DB component that decides whether/how to use indexes for a query (lesson 01).

### Why do indexes exist? Why B-trees specifically?

Data lives on disk in **blocks/pages** (Module 10), and each disk/SSD access is expensive relative to computation (Module 7's memory wall). Finding one row among millions by scanning is unacceptably slow. An **index** provides a pre-sorted structure so the DB reads only a *few* pages to locate the answer.

Why a **B-tree** and not a binary search tree (Module 17) or a hash table?
```
   • A binary tree is TALL (log₂ n levels) → each level = a separate disk page read → many slow I/Os.
   • A B-tree is SHALLOW and WIDE: each node holds MANY keys and fits in ONE disk page (Module 10),
     so the whole tree is only 3-4 levels deep even for billions of rows → only 3-4 page reads.
   • B-trees keep keys SORTED → support RANGE queries and ordering (a hash index can't).
   → B-trees are purpose-built for the disk-block reality (Modules 7, 10). That's why databases and
     file systems (Module 10 lesson 02's inodes) both use B-tree-family structures.
```

> **Why a Software Engineer needs this:** the single most common database performance fix is *"add the right index."* Understanding indexes explains why a query is slow (full scan), how to make it fast, the read-vs-write tradeoff, composite/covering indexes, and how to read `EXPLAIN` output. It's essential backend engineering.

---

# 2. Real-world Analogy

### The "book index vs reading every page" analogy

You want every mention of "photosynthesis" in a 1000-page biology textbook:
- **No index (full table scan):** read all 1000 pages looking for the word — O(n), exhausting.
- **The index at the back of the book (a database index):** flip to the alphabetical index, find "photosynthesis → pages 340, 512, 788," jump straight there — O(log n) to find the entry, then go directly to the referenced pages.

The book's index is *sorted* (alphabetical) and *compact* (just words → page numbers), exactly like a database index (values → row locations). And note the tradeoff: the index takes extra pages (space), and if you *edit* the book, you must *update the index too* (writes cost more) — precisely the database read-vs-write tradeoff.

### Why "wide and shallow" (B-tree) beats "tall" (binary tree)

Imagine the index is organized as nested dividers. A **binary** organization asks one yes/no question per divider — you'd flip through ~30 dividers for a billion entries. A **B-tree** divider lists *hundreds* of ranges at once ("A–D here, E–H there…"), so you narrow down in just 3–4 steps. Since each "flip" to a new divider is a slow disk read (Module 10), fewer, wider steps win enormously.

---

# 3. Internal Working

### The B+tree structure (the standard database index)

```
                 [ 50 | 100 | 150 ]              ← INTERNAL node: keys + pointers to children
                /      |      |     \                (fits in one disk PAGE, Module 10; holds MANY keys)
        [..<50..] [50-99] [100-149] [150+..]
        LEAF      LEAF     LEAF      LEAF         ← LEAF nodes: hold the actual keys + row pointers
        [10→row][30→row]...                         and are LINKED left-to-right (for range scans)

   Properties:
   • BALANCED: all leaves at the same depth → guaranteed O(log n) for every lookup.
   • WIDE: each node holds hundreds of keys (a page's worth) → shallow tree (3-4 levels for billions).
   • SORTED: keys in order → range queries and ORDER BY are efficient.
   • B+tree specifically: all data in LEAVES, leaves LINKED → scan a range by walking linked leaves.
```

### How a lookup works (few page reads)

```
   Query: WHERE id = 137, on a B+tree index of ~1 billion rows.
   1. Read the ROOT page (1 disk read) → 137 falls in the "100-150" child → follow pointer.
   2. Read that internal page (1 read) → narrow to the "130-140" leaf → follow pointer.
   3. Read the LEAF page (1 read) → find 137 → get the row pointer → read the row.
   → ~3-4 page reads total for a BILLION rows (log with a wide branching factor), vs scanning 1B rows.
   This is the O(log n) win, grounded in disk-block reality (Modules 7, 10).
```

### Clustered vs secondary indexes

```
   CLUSTERED index: the table's ROWS are physically stored IN the index's leaf order (the table
        IS the B+tree, keyed by the primary key). One per table. Lookups by that key are fastest
        (the row is right there in the leaf). (InnoDB/MySQL, SQL Server default.)
   SECONDARY (non-clustered) index: a separate B+tree whose leaves hold the indexed column +
        a POINTER to the row (or the primary key). A lookup finds the pointer, then fetches the
        row separately (an extra step / possible extra I/O).
   → This is why primary-key lookups are often fastest, and why secondary-index queries may do a
     second fetch to get the full row (unless it's a COVERING index — below).
```

### Composite and covering indexes

```
   COMPOSITE index on (last_name, first_name): sorted by last_name, then first_name.
        Speeds `WHERE last_name = 'Rao'` and `WHERE last_name='Rao' AND first_name='A'`, AND
        `ORDER BY last_name, first_name` — but NOT `WHERE first_name='A'` alone (leftmost-prefix rule).
   COVERING index: an index that CONTAINS all columns a query needs → the DB answers entirely from
        the index without touching the table (no row fetch) → very fast. (e.g., index (email, name)
        covers `SELECT name WHERE email=?`.)
   → Index DESIGN (which columns, what order) is a core skill — match indexes to your query patterns.
```

### The read-vs-write tradeoff (why not index everything)

```
   Every index SPEEDS matching reads but SLOWS writes: each INSERT/UPDATE/DELETE must also update
   EVERY affected index (rebalancing B+trees, writing more pages — Module 10). Indexes also use disk space.
   → Index the columns you FILTER/JOIN/ORDER BY; avoid indexing rarely-queried or write-heavy columns.
     Too many indexes = slow writes + wasted space; too few = slow reads. It's a deliberate balance.
```

---

# 4. Step-by-Step Explanation

### Step 1 — The problem: full table scan

```
   SELECT * FROM users WHERE email = 'a@x.com';   -- 50,000,000 rows, no index on email
   → The DB reads EVERY row (all pages, Module 10), checking email → O(n) → seconds.
   This is the #1 cause of slow queries in real systems.
```

### Step 2 — Add an index → index seek

```
   CREATE INDEX idx_email ON users(email);
   → Builds a B+tree of email → row pointers (sorted). Now the same query:
   SELECT * FROM users WHERE email = 'a@x.com';
   → root → internal → leaf → row pointer → fetch row: ~3-4 page reads → O(log n) → milliseconds.
   → 50M-row lookup: ~26 comparisons (log₂) or ~3-4 page reads (wide B+tree) vs 50M row reads.
```

### Step 3 — Read the query plan (the essential diagnostic tool)

```
   EXPLAIN SELECT * FROM users WHERE email = 'a@x.com';
   • Before index: "Seq Scan" / "Full Table Scan" → reads everything (slow).
   • After index:  "Index Seek" / "Using index idx_email" → uses the B+tree (fast).
   → Always EXPLAIN slow queries: it tells you if an index is used and where the cost is (lesson 01).
```

### Step 4 — When indexes help (and when they don't)

```
   HELPS:  equality (WHERE col = ?), ranges (WHERE col BETWEEN / < / >), sorting (ORDER BY col),
           joins (WHERE a.id = b.a_id), and covering queries.
   DOESN'T help (or index unused):
     • WHERE UPPER(email) = ...  → a FUNCTION on the column defeats the index (unless a functional index).
     • WHERE email LIKE '%x'     → leading wildcard can't use the sorted order.
     • Low SELECTIVITY columns (e.g., a boolean 'active') → matches half the table → scan is as good.
     • Very small tables → a scan is fine; the planner may skip the index.
   → The planner chooses based on SELECTIVITY (how few rows match) and cost estimates (statistics).
```

### Step 5 — Composite index design (leftmost-prefix rule)

```
   Index on (a, b, c) can serve queries filtering on: a ; a,b ; a,b,c (a LEFTMOST PREFIX).
   It does NOT efficiently serve: b alone ; c alone ; b,c (no leading 'a').
   → Order composite index columns by how you query (most-used/most-selective equality columns first,
     range columns last). Design indexes for your ACTUAL query patterns.
```

### Step 6 — Other index types (beyond B+tree)

```
   HASH index: O(1) equality lookups, but NO range/order support → niche (some in-memory/engines).
   FULL-TEXT index: for searching words within text (search engines / LIKE-heavy text).
   SPATIAL (R-tree): geographic/2D range queries (maps).
   BITMAP index: low-cardinality columns in analytics/warehouses.
   → B+tree is the general-purpose default (ordered, range-capable); others fit specific needs.
```

---

# 5. Visual Diagrams

### Full scan vs index seek

```
   WHERE email = 'a@x.com'
   NO INDEX:  [row][row][row]...[row]   → check ALL 50M rows (Seq Scan) — SLOW
   B+TREE:    root → internal → leaf → row pointer → row   → ~3-4 page reads — FAST
```

### B+tree shape (wide & shallow — Module 10 pages)

```
   Level 0 (root):       [ one page, hundreds of keys ]
   Level 1 (internal):   [ page ][ page ][ page ] ...        each = 1 disk page (Module 10)
   Level 2 (leaves):     [k→row][k→row]...  ←linked→  [k→row]...   (range scans walk the links)
   → 3-4 levels covers BILLIONS of rows → 3-4 page reads per lookup (vs binary tree's ~30).
```

### The read/write tradeoff

```
   READS (matching):  INDEX → fast seek (O(log n))       ✔ big win
   WRITES (ins/upd/del): must also update EVERY index → B+tree rebalance + extra page writes ✘ cost
   → Index what you query; don't index everything (Step 4 / Section 3).
```

---

# 6. Examples

**The 1000× fix:** a login query `WHERE email = ?` on a 50M-user table takes seconds (full scan) → add `CREATE INDEX ON users(email)` → milliseconds (index seek). This is the most common real-world DB performance win (lesson 01, Step 2).

**Range query:** `WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31'` uses a B+tree's sorted leaves to scan just that range (walking linked leaves) — impossible with a hash index (Section 3/Step 6).

**Composite index in action:** an index on `(user_id, created_at)` efficiently serves `WHERE user_id = 5 ORDER BY created_at` — filtering and sorting in one index (Step 5). An index on `(created_at, user_id)` would *not* serve `WHERE user_id = 5` well (leftmost-prefix rule).

**Function defeats the index:** `WHERE LOWER(email) = 'a@x.com'` won't use `idx_email` (the function transforms the column) → full scan; fix with a functional index or by storing normalized data (Step 4).

---

# 7. Programming Connection

### Create indexes and see the plan (SQLite / Postgres)
```sql
-- Slow: no index → full scan
SELECT * FROM users WHERE email = 'a@x.com';
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = 'a@x.com';  -- SQLite: "SCAN users"

CREATE INDEX idx_email ON users(email);                          -- build the B+tree
EXPLAIN QUERY PLAN SELECT * FROM users WHERE email = 'a@x.com';  -- now "SEARCH using idx_email"
```

### Measure the speedup in Python (sqlite3)
```python
import sqlite3, time, random
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users(id INTEGER PRIMARY KEY, email TEXT)")
db.executemany("INSERT INTO users(email) VALUES (?)",
               [(f"user{i}@x.com",) for i in range(200_000)])
target = "user199999@x.com"
t=time.time(); db.execute("SELECT * FROM users WHERE email=?", (target,)).fetchone()
print("no index:", round(time.time()-t, 4))
db.execute("CREATE INDEX idx_email ON users(email)")             # build index
t=time.time(); db.execute("SELECT * FROM users WHERE email=?", (target,)).fetchone()
print("with index:", round(time.time()-t, 5))                     # dramatically faster
```

### Composite + covering index (design for your queries)
```sql
-- Serves WHERE user_id=? [AND created_at ...] and ORDER BY created_at (leftmost-prefix, Step 5)
CREATE INDEX idx_user_created ON orders(user_id, created_at);

-- COVERING index: query answered entirely from the index (no table fetch)
CREATE INDEX idx_email_name ON users(email, name);
-- SELECT name FROM users WHERE email = ?  → uses only the index (fast)
```

### ORMs generate the queries — you still design indexes
```python
# An ORM query like User.objects.filter(email=x) generates SELECT ... WHERE email=x.
# ⚠ The ORM won't create the index for you — you must add it (migration) or it's a full scan (lesson 01).
```

> **Unifying idea:** an index is a **B+tree** (sorted, wide, shallow) purpose-built for **disk blocks** (Modules 7, 10) so the DB reads a few pages instead of scanning millions of rows. Design indexes to match your query patterns (equality/range/sort/join, composite/covering), and use `EXPLAIN` to verify they're used — the top backend performance skill.

---

# 8. Storage Representation

An index B+tree over table pages (building on Module 10's blocks):
```
   TABLE DATA PAGES (heap, ~8 KB each — Module 10):
   page 42: [id=1 "a@x"][id=2 "b@x"]...   page 43: [id=3 ...]...

   B+TREE INDEX on email (its own pages):
   ROOT page:      [ "d@x" | "m@x" | "s@x" ]  → pointers to internal pages
   INTERNAL page:  [ "a@x" | "b@x" | "c@x" ]  → pointers to leaf pages
   LEAF pages (linked): [ "a@x" → (page 42, slot 0) ][ "b@x" → (page 42, slot 1) ] ⇄ next leaf ⇄ ...

   Lookup 'a@x': root → internal → leaf → (page 42, slot 0) → fetch the row. ~3-4 page reads.
```
The DB caches hot index pages in its **buffer pool** (RAM) — exactly Module 7's caching idea — so upper B+tree levels (root/internal) usually stay in memory, making lookups even cheaper.

---

# 9. Common Misconceptions

**❌ "Add an index to every column for speed."**
✅ Each index **slows writes** (must update on every insert/update/delete) and uses space (Section 3). Index the columns you **filter/join/sort** on; over-indexing hurts write-heavy workloads (Step 4).

**❌ "Databases use binary search trees for indexes."**
✅ They use **B+trees** — wide and shallow so each node is a disk page and lookups take only 3–4 **page reads** (Section 1). A binary tree would be ~30 levels = 30 slow I/Os for a billion rows.

**❌ "An index makes every query on that column fast."**
✅ Not if the query defeats it: a **function on the column** (`LOWER(email)`), a **leading-wildcard LIKE** (`'%x'`), or a **low-selectivity** filter can force a scan anyway (Step 4). The planner decides based on selectivity/statistics.

**❌ "A composite index on (a,b) helps queries on b alone."**
✅ Only a **leftmost prefix** is usable: `(a,b)` serves `a` and `a,b`, but *not* `b` alone (Step 5). Column order in composite indexes is a deliberate design choice.

**❌ "Hash indexes are always better (O(1) beats O(log n))."**
✅ Hash indexes do only **equality** — no ranges, no ordering, no prefix. B+trees (O(log n)) are the general default precisely because they support range/sort queries (Step 6, lesson 01).

**❌ "The index stores the whole row."**
✅ A **secondary** index stores the indexed column(s) + a pointer to the row (an extra fetch); only a **covering** index has all needed columns, and a **clustered** index *is* the row storage (Section 3).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a database index and what problem does it solve? (Full scan vs seek.)
2. Why does an index speed reads but slow writes?
3. What does `EXPLAIN` tell you?

**Intermediate**
4. Why do databases use B-trees/B+trees instead of binary trees or hash tables? (Modules 7, 10.)
5. Clustered vs secondary (non-clustered) index — the difference.
6. What is a composite index, and what is the leftmost-prefix rule?

**Advanced**
7. Walk a B+tree lookup and explain why it's only 3–4 page reads for billions of rows.
8. What is a covering index and when does it help?
9. When will the planner NOT use an index (functions, leading wildcards, low selectivity)?
10. Compare B+tree, hash, full-text, and spatial indexes — when to use each.

---

# 11. Practice Questions

**Conceptual**
1. Explain why a B+tree beats a binary search tree for disk-backed data. (Page reads.)
2. Why shouldn't you index every column?

**Reasoning**
3. A query filtering `status` on a 20M-row table takes 8s. What's the likely fix and expected impact?
4. `WHERE LOWER(name) = 'rao'` ignores your index on `name`. Why, and two fixes?

**Design**
5. For `WHERE user_id=? ORDER BY created_at DESC`, which composite index and column order?
6. Which index type for: (a) email equality, (b) date-range reports, (c) full-text search, (d) map/geo queries?

**Numerical**
7. A B+tree with branching factor 100 covers how many entries in 3 levels? *(~100³ = 1,000,000)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a small B+tree (root + 2 internal + leaves) and trace a lookup for one key.
2. Given an index on `(a, b)`, list which of these can use it: `WHERE a=1`, `WHERE b=2`, `WHERE a=1 AND b=2`, `ORDER BY a`.
3. Explain, with page reads, why an index turns a 50M-row lookup from seconds to milliseconds.
4. Decide which columns to index for a query set (equality on email, range on created_at, sort by created_at).

---

# 13. Programming Exercises (Python, sqlite3)

**1 — Build a table, measure scan vs index:**
```python
import sqlite3, time
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE t(id INTEGER PRIMARY KEY, v INTEGER)")
db.executemany("INSERT INTO t(v) VALUES (?)", [(i,) for i in range(500_000)])
def timed(q, p):
    t=time.time(); db.execute(q, p).fetchall(); return round(time.time()-t, 4)
print("scan:", timed("SELECT * FROM t WHERE v=?", (499999,)))
db.execute("CREATE INDEX idx_v ON t(v)")
print("index:", timed("SELECT * FROM t WHERE v=?", (499999,)))
print(list(db.execute("EXPLAIN QUERY PLAN SELECT * FROM t WHERE v=?", (1,))))  # confirms index use
```

**2 — Show a composite index serving filter + sort:**
```python
db.execute("CREATE TABLE orders(user_id INT, created_at INT, amt REAL)")
db.executemany("INSERT INTO orders VALUES (?,?,?)",
               [(i % 100, i, i*1.0) for i in range(200_000)])
db.execute("CREATE INDEX idx_uc ON orders(user_id, created_at)")   # (leftmost prefix: user_id)
print(list(db.execute(
    "EXPLAIN QUERY PLAN SELECT * FROM orders WHERE user_id=5 ORDER BY created_at")))
```

**3 — Simulate a B+tree lookup depth (why shallow wins):**
```python
import math
def levels(rows, branching):     # how many page reads for a lookup
    return math.ceil(math.log(rows, branching))
print("binary tree levels for 1e9:", levels(10**9, 2))     # ~30 (30 disk reads!)
print("B+tree levels for 1e9 (b=200):", levels(10**9, 200)) # ~4 (4 disk reads)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Missing index (full scan):**
```sql
-- ❌ filtering a big table on an unindexed column → Seq Scan → slow
SELECT * FROM orders WHERE status = 'pending';
-- ✅ CREATE INDEX idx_status ON orders(status);  (if selective) → index seek
```

**2 — Function defeats the index:**
```sql
-- ❌ index on email unused because of the function wrapping the column
SELECT * FROM users WHERE LOWER(email) = 'a@x.com';
-- ✅ store normalized (lowercase) email, or create a FUNCTIONAL index on LOWER(email)
```

**3 — Over-indexing a write-heavy table:**
```sql
-- ❌ 10 indexes on a high-insert table → every INSERT updates all 10 B+trees → slow writes
-- ✅ keep only indexes that serve real queries; drop unused ones (Section 3)
```

**4 — Wrong composite order:**
```sql
-- ❌ INDEX(created_at, user_id) but querying WHERE user_id=? → leftmost-prefix miss → scan
-- ✅ INDEX(user_id, created_at) to match the query (Step 5)
```

---

# 15. Summary

- A **database index** turns a full table **scan** (O(n)) into a fast **seek** (O(log n)) by keeping a sorted, auxiliary structure mapping **column values → row locations**.
- Indexes are **B+trees**: **balanced, wide, and shallow** so each node is one **disk page** (Module 10) and a lookup takes only ~3–4 **page reads** even for billions of rows — purpose-built for the disk-block/memory-wall reality (Modules 7, 10). They keep keys **sorted**, enabling **range and ORDER BY** queries (unlike hash indexes).
- **Clustered** indexes store rows in index order (fastest for that key); **secondary** indexes point to rows (possible extra fetch); **covering** indexes answer a query entirely from the index. **Composite** indexes follow the **leftmost-prefix rule**.
- Indexes **speed reads but slow writes** (every write updates every affected index) and use space — index the columns you **filter/join/sort**, not everything. Use `EXPLAIN` to verify usage; watch for **functions/leading wildcards/low selectivity** that defeat indexes.

---

# 16. Key Takeaways

1. **The right index is usually the biggest DB performance win** — it converts O(n) scans into O(log n) seeks (lesson 01).
2. **B+trees win because they're shallow and page-sized** — 3–4 disk reads vs a binary tree's ~30, matching the storage reality (Modules 7, 10).
3. **Indexes trade write speed and space for read speed** — index what you query, not everything.
4. **Design composite/covering indexes for your query patterns** (leftmost-prefix, cover needed columns).
5. **`EXPLAIN` is your diagnostic** — confirm the index is used; beware functions, leading wildcards, and low selectivity that force scans.

---

# 17. Next Deep-Dive Connection

Indexes make *finding* data fast — but databases must also keep data **correct** when many clients read and write concurrently (Module 9) and crashes happen (Module 10). That's the job of **transactions**: all-or-nothing operations with isolation and durability guarantees.

Next: **[03 - Transactions, ACID, Isolation & MVCC](./03%20-%20Transactions%20ACID%20Isolation%20and%20MVCC.md)** — how ACID is implemented (the write-ahead log — Module 10 lesson 02), isolation levels and the anomalies they prevent (Module 9's races at the DB level), and MVCC (readers not blocking writers).

> **Indexing (here) makes reads fast; transactions (next) keep data correct under concurrency and failure.** Together they are what makes a database more than a file (lesson 01). The Application layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** Likely missing an index on `status` (if selective) → the query does a full scan. `CREATE INDEX idx_status ON orders(status)` turns it into an index seek — often seconds → milliseconds. (If `status` matches half the rows, an index may not help — low selectivity, Step 4.)
- **Q4:** `LOWER(name)` applies a function to the column, so the plain `name` B+tree (sorted by raw value) can't be used → full scan. Fixes: store a normalized lowercase column and index it, or create a **functional index** on `LOWER(name)`.
- **Q5:** `INDEX(user_id, created_at)` — `user_id` first (equality/leftmost prefix), `created_at` second so the sort is served by the index order (Step 5).
- **Q6:** (a) B+tree, (b) B+tree (range), (c) full-text index, (d) spatial/R-tree.
- **Q7:** 100³ = **1,000,000** entries in 3 levels (branching factor 100) — illustrating why wide B+trees stay shallow.
