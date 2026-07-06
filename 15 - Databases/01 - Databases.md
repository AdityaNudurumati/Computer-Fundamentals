# Databases — Storing and Querying Data Reliably

> **Module 15 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [File Systems](../10%20-%20File%20Systems/) (blocks, fsync, durability), [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) (locality), [Processes and Threads](../09%20-%20Processes%20and%20Threads/) (concurrency), [Networking](../14%20-%20Networking/) (client-server). This module explains how data outlives programs and stays correct under concurrent access at scale.

---

# 1. Definition

### What is a database?

A **database** is an organized collection of data managed by a **DBMS (Database Management System)** — software that lets you store, query, update, and protect data efficiently and reliably. Examples: PostgreSQL, MySQL, SQLite (relational); MongoDB, Redis, Cassandra (NoSQL).

> **New word — "DBMS":** the program (like PostgreSQL) that manages the actual data files, executes queries, enforces rules, handles concurrency, and guarantees durability. "Database" loosely means both the data and the DBMS.

### Why do databases exist? Why not just use files (Module 10)?

You *could* store data in files, but you'd have to reinvent — badly — everything a DBMS gives you:
1. **Efficient querying:** "find all orders over $100 from last week" is instant with an **index**; scanning a file is O(n) and slow.
2. **Concurrency:** many users reading/writing at once without corrupting data (recall race conditions, Module 9). The DBMS handles locking/isolation for you.
3. **Reliability (ACID):** guarantees that a half-finished operation (transfer money) doesn't leave data corrupt, even if the power fails mid-write (builds on Module 10's `fsync`/journaling).
4. **Integrity:** enforce rules ("every order must reference a real customer") so bad data can't get in.
5. **Structure & relationships:** model connected data (users ↔ orders ↔ products) and query across it.

> **Why a Software Engineer needs this:** data outlives code — almost every backend role involves modeling data, writing efficient queries, and reasoning about transactions and consistency. Poor database decisions (missing indexes, N+1 queries, wrong isolation) are among the most common real-world performance and correctness bugs.

---

# 2. Real-world Analogy

### The "library with a super-librarian" analogy

A plain file is like a warehouse where you dumped every book in arrival order. Finding "all sci-fi books by Asimov" means checking *every* book (a full scan).

A database is that warehouse plus a brilliant librarian and catalog system:
- **The index (card catalog)** lets the librarian jump straight to the right shelf without scanning everything — that's a database **index** (a B-tree).
- **The check-out rules** ensure two people can't corrupt the same record simultaneously — that's **concurrency control / transactions**.
- **The "all-or-nothing" reshelving** ensures a multi-step task (move a series to a new section) either fully completes or fully reverts if interrupted — that's a **transaction (ACID)**.
- **Membership rules** (only real members can borrow) — that's **integrity constraints**.

The librarian turns a chaotic warehouse into a fast, safe, rule-enforcing system. That's the leap from files to a DBMS.

---

# 3. Internal Working

### The relational model — data as tables

> **New word — "relational database":** stores data in **tables** (rows and columns), where rows are records and columns are fields. Tables relate to each other via **keys**.
```
   users                          orders
   ┌────┬─────────┬──────────┐    ┌────┬─────────┬────────┬────────┐
   │ id │ name    │ email    │    │ id │ user_id │ amount │ status │
   ├────┼─────────┼──────────┤    ├────┼─────────┼────────┼────────┤
   │ 1  │ Aditya  │ a@x.com  │    │ 10 │ 1       │ 250    │ paid   │
   │ 2  │ Riya    │ r@x.com  │    │ 11 │ 1       │ 90     │ paid   │
   └────┴─────────┴──────────┘    │ 12 │ 2       │ 400    │ pending│
                                   └────┴─────────┴────────┴────────┘
   PRIMARY KEY: uniquely identifies a row (users.id, orders.id).
   FOREIGN KEY: orders.user_id references users.id → links the tables.
```

### SQL — the declarative query language

> **New word — "SQL (Structured Query Language)":** a **declarative** language (Module 13) — you state *what* data you want, and the DBMS figures out *how* to get it efficiently (via the query planner).
```sql
   SELECT u.name, SUM(o.amount) AS total
   FROM users u
   JOIN orders o ON o.user_id = u.id      -- combine related rows across tables
   WHERE o.status = 'paid'
   GROUP BY u.name                         -- aggregate per user
   HAVING SUM(o.amount) > 100
   ORDER BY total DESC;
```

### How indexes work (the B-tree) — building on Modules 7 & 10

Without an index, `WHERE email = 'a@x.com'` requires a **full table scan** (read every row — O(n)). An **index** is a separate sorted data structure that lets the DBMS find matching rows in **O(log n)**.

> **New word — "index":** an auxiliary data structure (usually a **B-tree**) that maps column values → row locations, kept sorted for fast lookup, range queries, and ordering.

```
   B-tree index on email (simplified):
                    [ m ... ]
                   /         \
          [ d, h ]           [ r, w ]
          /   |   \          /   |   \
       a@x  e@x  j@x      p@x  s@x  z@x   → leaves point to the actual rows
   Lookup 'a@x.com': follow d→a  (a few steps, not a full scan)
```
> **Why a B-tree specifically?** It's **shallow and wide** — each node holds many keys and maps to a **disk block/page** (Module 10). So finding a row takes only a few block reads (each a potential slow disk access — Module 7's memory wall), instead of reading the whole table. B-trees are optimized for block-based storage. This is the direct payoff of the storage + locality modules.

> **The tradeoff:** indexes speed up **reads** but slow down **writes** (every insert/update must also update the index) and use extra space. You index the columns you filter/sort/join on — not everything.

### Transactions and ACID — building on Module 10's durability

> **New word — "transaction":** a group of operations treated as a single **all-or-nothing** unit. Classic example: transferring money = debit A *and* credit B; both happen or neither does.

A DBMS guarantees **ACID**:
```
   ATOMICITY:   all steps happen or none do. A crash mid-transfer won't lose money.
                (Implemented via a WRITE-AHEAD LOG — see below.)
   CONSISTENCY: the DB moves from one valid state to another (constraints hold).
   ISOLATION:   concurrent transactions don't corrupt each other (Module 9 races!).
                Controlled by ISOLATION LEVELS (below).
   DURABILITY:  once committed, data survives crashes/power loss.
                (Requires fsync to disk — Module 10.)
```

### The Write-Ahead Log (WAL) — how atomicity + durability are achieved

This is the *same idea* as file-system journaling (Module 10):
```
   Before modifying the actual data pages, the DBMS WRITES the intended changes
   to a sequential LOG and fsyncs it (durable). Only then applies them.
   • Crash mid-transaction? On restart, REPLAY the log to finish committed txns
     and ROLL BACK incomplete ones → data is always consistent + durable.
   • Sequential log writes are fast (Module 10: sequential > random I/O).
```

### Isolation levels and MVCC — concurrency without chaos

Running transactions concurrently can cause anomalies (dirty reads, lost updates — recall Module 9). **Isolation levels** trade correctness for speed:
```
   READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE
   (weaker/faster, more anomalies)      (stronger/slower, fewer anomalies)
```
> **New word — "MVCC (Multi-Version Concurrency Control)":** instead of locking rows for readers, the DB keeps **multiple versions** of a row so readers see a consistent snapshot while writers create new versions. This lets **readers not block writers** (and vice versa) — a key reason PostgreSQL/others scale well under mixed load.

### NoSQL — when the relational model isn't the best fit

> **New word — "NoSQL":** a family of non-relational databases, each optimized for a specific need:
```
   Key-Value (Redis, DynamoDB): a giant fast dictionary. Great for caching, sessions.
   Document (MongoDB):          stores JSON-like documents. Flexible schema.
   Column-family (Cassandra):   huge write throughput, wide rows. Time-series/logs.
   Graph (Neo4j):               nodes + edges. Social networks, recommendations.
```
Tradeoff: NoSQL often relaxes ACID/joins for **scale and flexibility** (bridges to CAP, Module 19). Relational is still the default for structured, related data needing strong guarantees.

---

# 4. Step-by-Step Explanation

### Step 1 — Modeling data (schema + normalization)

> **New word — "normalization":** organizing tables to eliminate redundant data, so each fact is stored once. E.g., don't repeat a customer's name in every order row — store it once in `users` and reference it via `user_id`.
```
   Denormalized (bad — redundant, update anomalies):
     orders(id, customer_name, customer_email, amount)   ← name repeated per order
   Normalized (good):
     users(id, name, email)
     orders(id, user_id → users.id, amount)               ← name stored once
```
> **Tradeoff:** normalization avoids redundancy/anomalies but requires **joins** to reassemble data. Sometimes you **denormalize** deliberately for read speed (a System Design decision — Module 18).

### Step 2 — The lifecycle of a query

```
   SQL text
     → PARSE (like Module 11: syntax → tree)
     → PLAN: the QUERY PLANNER estimates costs and picks a strategy
             (use an index? which join order? scan or seek?)
     → EXECUTE: read pages (from cache/disk — Modules 7/10), apply filters/joins
     → RETURN rows
   Use EXPLAIN to see the chosen plan — the #1 tool for diagnosing slow queries.
```

### Step 3 — Why an index turns a slow query fast (concrete)

```
   Table: 10,000,000 users. Query: WHERE email = 'a@x.com'
   No index:  full scan → read ~10M rows → slow (seconds).
   B-tree index on email: ~log₂(10M) ≈ 23 comparisons → a few page reads → milliseconds.
   → Adding one index can be a 1000× speedup. This is the most common real DB fix.
```

### Step 4 — A transaction protecting money transfer

```sql
   BEGIN;                                             -- start transaction
     UPDATE accounts SET balance = balance - 100 WHERE id = 1;
     UPDATE accounts SET balance = balance + 100 WHERE id = 2;
   COMMIT;                                            -- both apply, durably
   -- If anything fails between BEGIN and COMMIT → ROLLBACK → neither change persists.
   -- Isolation prevents another transaction from seeing a half-done transfer.
```
This is the database solution to the bank-race-condition from Module 9 — the DBMS enforces atomicity + isolation for you.

### Step 5 — SQL vs NoSQL decision

```
   Choose RELATIONAL (SQL) when: structured data, clear relationships, strong
        consistency needed (finance, orders), complex queries/joins.
   Choose NoSQL when: massive scale/throughput, flexible/changing schema, simple
        access patterns (key lookups), or a specific shape (graph, time-series).
   Reality: large systems use BOTH (polyglot persistence) — e.g., Postgres for core
        data + Redis for caching + Elasticsearch for search.
```

### Step 6 — Scaling databases (bridge to Modules 18–19)

```
   Vertical scaling: a bigger machine (more CPU/RAM). Simple, but has a ceiling.
   Read REPLICAS:    copy data to extra servers to serve reads (spread load).
   SHARDING:         split data across servers by key (users A–M here, N–Z there)
                     → handle more data/writes than one machine can. Adds complexity
                     (cross-shard queries, rebalancing) → leads into distributed systems.
```

---

# 5. Visual Diagrams

### Tables + relationship (foreign key)

```
   users                    orders
   id ─────┐                id   user_id ──┐
   name    └── referenced ─ amount          │
   email        by         status           │
                └──────────────◀────────────┘  orders.user_id → users.id
```

### Index vs full scan

```
   WHERE email = 'a@x.com'

   FULL SCAN:   [row][row][row]...[row]   → check all 10M rows (slow)
   INDEX SEEK:  B-tree root → node → leaf → row   → ~a few block reads (fast)
```

### Transaction + WAL (atomicity/durability)

```
   BEGIN → [write intended changes to WAL, fsync] → apply to data pages → COMMIT
                     │
              crash here? → on restart, replay WAL: finish committed, roll back rest
   (same journaling idea as Module 10's file system)
```

---

# 6. Examples

**Real-world:** an e-commerce checkout runs a transaction: decrement inventory, create an order, charge payment — all atomic, so a crash never sells stock without recording the order. Reads (product pages) hit read replicas or a Redis cache; the core order data lives in PostgreSQL.

**Index example:** a login query `WHERE email = ?` on a 50M-user table is instant with a B-tree index on `email`, but takes seconds without one — the single most common production DB fix.

**JOIN example:** "show each user's total paid orders" joins `users` and `orders` on `user_id`, groups by user, and sums amounts — one query does what would be nested loops in application code.

**Isolation example:** two people buy the last concert ticket simultaneously; proper isolation (or a row lock/transaction) ensures only one succeeds — otherwise both "succeed" and the venue oversells (a lost-update race, Module 9).

---

# 7. Programming Connection

### Python — SQLite (built in), parameterized queries
```python
import sqlite3
conn = sqlite3.connect("app.db")
cur = conn.cursor()
cur.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)")
# PARAMETERIZED query — prevents SQL injection (Module 20)! Never string-format SQL.
cur.execute("INSERT INTO users (name, email) VALUES (?, ?)", ("Aditya", "a@x.com"))
conn.commit()                                   # commit the transaction (durable)
cur.execute("SELECT name FROM users WHERE email = ?", ("a@x.com",))
print(cur.fetchall())                            # [('Aditya',)]
conn.close()
```

### Transactions in code
```python
try:
    conn.execute("BEGIN")
    conn.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
    conn.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")
    conn.commit()          # both or neither (atomicity)
except Exception:
    conn.rollback()        # undo on any failure
```

### ORMs (any language) — convenience with a catch
```python
# An ORM (e.g., SQLAlchemy/Django) maps objects ↔ rows so you write less SQL.
user = User.objects.get(email="a@x.com")   # generates SELECT ... WHERE email=...
# ⚠ Watch the N+1 problem: iterating users and lazily loading each user's orders
#   fires 1 + N queries. Fix: eager-load (JOIN) in one query.
```

### JavaScript / Dart
```javascript
// Node with parameterized query (prevents injection)
const rows = await db.query("SELECT * FROM users WHERE id = $1", [userId]);
```

> **Unifying idea:** the DBMS runs as a server you reach over the network (Module 14); your code sends SQL, and the engine handles indexing (Modules 7/10), concurrency (Module 9), and durability (Module 10) — a perfect capstone that uses every prior layer.

---

# 8. Memory/Disk Representation

How a table + index physically live (building on Module 10's blocks):
```
   DATA PAGES on disk (~8 KB each, like FS blocks — Module 10):
   Page 42: [ row id=1 "Aditya" a@x.com ][ row id=2 "Riya" r@x.com ]...
   Page 43: [ more rows... ]

   B-TREE INDEX on email (its own pages):
   Internal page: [ keys + pointers to child pages ]
   Leaf page:     [ 'a@x.com' → (page 42, slot 0) ][ 'r@x.com' → (page 42, slot 1) ]

   WRITE-AHEAD LOG (sequential file):
   [txn 5: begin][txn 5: set balance...][txn 5: commit]  ← fsync'd for durability
```
> The DBMS caches hot pages in a **buffer pool** in RAM (its own page cache — exactly Module 7's caching idea) so frequent rows/index nodes avoid slow disk reads. Everything here is the storage + memory-hierarchy + locality knowledge applied.

---

# 9. Common Misconceptions

**❌ "Databases are just files with a fancy API."**
✅ A DBMS adds indexing, concurrency control, transactions/ACID, integrity constraints, and query planning — a huge amount you'd otherwise reimplement (badly). (Contrast Module 10.)

**❌ "Add indexes to every column for speed."**
✅ Indexes speed **reads** but slow **writes** and use space. Over-indexing hurts write-heavy workloads. Index the columns you actually filter/join/sort on.

**❌ "A successful INSERT means the data is safely stored forever."**
✅ Only after **COMMIT** (with durability via WAL/fsync). Uncommitted or unsynced data can be lost on crash — the durability lesson from Module 10 applies.

**❌ "SQL is procedural — I control how it runs."**
✅ SQL is **declarative**: you state *what*; the **query planner** decides *how*. Use `EXPLAIN` to see and influence (via indexes) the plan.

**❌ "NoSQL is newer and therefore better/faster than SQL."**
✅ NoSQL trades relational features (joins, strong ACID) for scale/flexibility in specific cases. Relational DBs are still the best default for structured, related, consistency-critical data.

**❌ "The ORM will make my queries efficient automatically."**
✅ ORMs hide SQL and easily create the **N+1 problem** and inefficient queries. Know the SQL your ORM generates; add eager-loading and indexes.

**❌ "Higher isolation is always better."**
✅ SERIALIZABLE is safest but slowest (more locking/conflicts). Pick the level that prevents the anomalies *your* app actually cares about.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a relational database? Primary key vs foreign key?
2. What is SQL? Write a query with a WHERE and an ORDER BY.
3. What is an index and why does it speed up queries?

**Intermediate**
4. What is a JOIN? Explain with two tables.
5. What does ACID stand for? Explain each property.
6. What is normalization and why do it? When would you denormalize?

**Advanced**
7. How does a B-tree index work, and why is it suited to disk storage? (Modules 7/10.)
8. What are isolation levels and what anomalies do they prevent? What is MVCC?
9. SQL vs NoSQL — when to choose each; what do the NoSQL types optimize for?
10. How do you scale a database (replicas, sharding)? What complexity does sharding add?
11. What is the N+1 query problem and how do you fix it?

---

# 11. Practice Questions

**Conceptual**
1. Give three things a DBMS provides that raw files don't.
2. Explain the read-speed vs write-speed tradeoff of indexes.

**SQL**
3. Write SQL: total revenue per product for paid orders, highest first.
4. Write a transaction that transfers stock between two warehouses atomically.

**Reasoning**
5. A query on a 20M-row table takes 8 seconds filtering on `status`. What's the likely fix and expected impact?
6. Your app fires 1 query to list 50 posts, then 50 more to get each author. Name the anti-pattern and the fix.

**Design**
7. Choose SQL or NoSQL (and which type) for: (a) bank ledger, (b) session cache, (c) social graph, (d) IoT time-series.

**Prediction**
8. Two concurrent transactions both read balance=100 and each subtract 100 without proper isolation. Final balance? Why is that wrong?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Design normalized tables for a blog: users, posts, comments (show keys).
2. Write the SQL to fetch all comments on a given user's posts (2 joins).
3. Draw a small B-tree index and trace a lookup for one key.
4. List which columns you'd index for a query filtering by `email` and sorting by `created_at`.

---

# 13. Programming Exercises (Python, using built-in sqlite3)

**1 — Create, insert, query with parameters:**
```python
import sqlite3
db = sqlite3.connect(":memory:")           # in-memory DB for practice
db.executescript("""
   CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT, email TEXT);
   CREATE TABLE orders(id INTEGER PRIMARY KEY, user_id INTEGER, amount REAL, status TEXT);
""")
db.execute("INSERT INTO users VALUES (1,'Aditya','a@x.com')")
db.execute("INSERT INTO orders VALUES (10,1,250,'paid'),(11,1,90,'paid')")
# JOIN + aggregate:
for row in db.execute("""
    SELECT u.name, SUM(o.amount) FROM users u
    JOIN orders o ON o.user_id=u.id WHERE o.status='paid' GROUP BY u.name"""):
    print(row)     # ('Aditya', 340.0)
```

**2 — See an index speed things up (EXPLAIN QUERY PLAN):**
```python
db.execute("CREATE INDEX idx_email ON users(email)")
print(list(db.execute("EXPLAIN QUERY PLAN SELECT * FROM users WHERE email='a@x.com'")))
# Look for "USING INDEX idx_email" instead of "SCAN users".
```

**3 — Atomic transaction with rollback:**
```python
db.execute("CREATE TABLE acct(id INTEGER, bal INTEGER)")
db.execute("INSERT INTO acct VALUES (1,500),(2,0)")
try:
    db.execute("BEGIN")
    db.execute("UPDATE acct SET bal=bal-100 WHERE id=1")
    db.execute("UPDATE acct SET bal=bal+100 WHERE id=2")
    db.commit()
except Exception:
    db.rollback()
print(list(db.execute("SELECT * FROM acct")))   # [(1,400),(2,100)]
```

---

# 14. Debugging Exercises

**1 — SQL injection (critical security bug — Module 20):**
```python
# ❌ string-building SQL with user input → injection! (input "'; DROP TABLE users;--")
cur.execute(f"SELECT * FROM users WHERE name = '{name}'")
# ✅ parameterized query — the driver safely escapes the value
cur.execute("SELECT * FROM users WHERE name = ?", (name,))
```

**2 — Missing index (slow query):**
```sql
-- ❌ filtering a big table on an unindexed column → full scan
SELECT * FROM orders WHERE status = 'pending';
-- ✅ CREATE INDEX idx_status ON orders(status);  (then it's a fast index seek)
```

**3 — N+1 queries via ORM:**
```python
# ❌ 1 query for posts + 1 per post for its author = N+1 round trips (Module 14 latency!)
for post in Post.objects.all():
    print(post.author.name)      # lazy load each author separately
# ✅ eager-load in one query: Post.objects.select_related('author')
```

**4 — Forgetting to commit:**
```python
cur.execute("INSERT INTO users ...")
# ❌ program exits without conn.commit() → the insert is rolled back / lost
conn.commit()                      # ✅ durably persist the transaction
```

---

# 15. Summary

- A **DBMS** manages data with capabilities files lack: **efficient querying (indexes)**, **concurrency control**, **transactions/ACID**, **integrity**, and **relationships**.
- **Relational** databases use **tables** linked by **keys**; **SQL** is the **declarative** query language (the planner decides *how*). **Normalization** removes redundancy (at the cost of **joins**).
- **Indexes (B-trees)** turn O(n) scans into O(log n) seeks by matching disk **blocks/pages** (Modules 7/10); they speed reads but slow writes.
- **ACID** (Atomicity, Consistency, Isolation, Durability) keeps data correct under failures and concurrency; implemented via a **Write-Ahead Log** (same idea as FS journaling) and **isolation levels/MVCC** (solving Module 9's races).
- **NoSQL** (key-value, document, column, graph) trades relational guarantees for scale/flexibility; large systems mix both. **Scaling** uses replicas and **sharding** (bridge to distributed systems).
- The DBMS is a **capstone** using every prior layer: storage/durability (10), locality/caching (7), concurrency (9), and client-server networking (14).

---

# 16. Key Takeaways

1. **Databases give you correctness + speed for shared, persistent data** — don't reinvent them with files.
2. **The right index is usually the biggest performance win**; understand `EXPLAIN` and index what you filter/join/sort on.
3. **Transactions + ACID are how concurrent, crash-prone systems stay correct** — the database answer to Module 9's races and Module 10's durability.
4. **Always use parameterized queries** (never string-build SQL) — the #1 defense against SQL injection (Module 20).
5. **SQL vs NoSQL is a tradeoff, not a fashion** — choose by data shape, consistency needs, and scale.

---

# 17. Next Topic Connection

You can now store and query data reliably. But *writing efficient code and choosing the right data organization* — inside your programs and inside the database — depends on understanding **algorithmic complexity** and **data structures**. Why is a B-tree index O(log n)? Why is a hash lookup O(1)? Those answers live in the next two modules.

Next: **Module 16 — Algorithms** and **Module 17 — Data Structures** (studied together) — Big-O analysis, sorting/searching, graphs, and the structures (arrays, hash tables, trees, heaps, B-trees) that power everything, including the database indexes you just met. These are also the heart of technical interviews.

> **The through-line:** networking connects machines → databases persist/query data → **now: the algorithms & data structures that make all of it efficient** → then System Design, Distributed Systems, Security, and Cloud combine everything into large-scale software. 🗄️

---

## Answers to Section 11
- **Q3:** `SELECT product_id, SUM(amount) AS revenue FROM orders WHERE status='paid' GROUP BY product_id ORDER BY revenue DESC;`
- **Q5:** Likely missing an index on `status`; adding `CREATE INDEX ... ON orders(status)` turns the full scan into an index seek — often seconds → milliseconds.
- **Q6:** The **N+1 query problem**; fix by eager-loading authors in one query (JOIN / `select_related`).
- **Q7:** (a) relational/SQL (strong ACID); (b) key-value (Redis); (c) graph (Neo4j); (d) column-family/time-series (Cassandra/Timescale).
- **Q8:** Both read 100, both write 0 → final **0**, but two $100 withdrawals occurred (should be −100/rejected). It's a **lost update** — proper isolation (or row locking/transaction) prevents it (Module 9).
