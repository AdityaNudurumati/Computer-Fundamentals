# Project — Build a Mini Database (B-Tree Index + WAL Transactions)

> **Hands-on project for Module 15 ([Databases](./01%20-%20Databases.md)).** You'll build a key-value database with a **B-tree index** (O(log n) lookups + range queries), **ACID-ish transactions** via a **write-ahead log** (atomic + durable), and see crash recovery — the machinery that makes a database more than a file. Prerequisites: Databases lessons 01–03, Module 10 project (file system/journaling), Module 17 (trees).

---

# 1. Project Overview

You'll build **minidb** — a persistent key-value store with: a **B-tree index** (fast, ordered lookups and range scans — lesson 02); **transactions** (BEGIN/COMMIT/ROLLBACK) made atomic and durable by a **write-ahead log** (lesson 03); and **crash recovery** (replay the WAL). You'll *see* why an index turns O(n) scans into O(log n) seeks, and how the WAL makes multi-step writes all-or-nothing.

**Why this cements Module 15:** the lessons explained indexes/B-trees (02) and ACID/WAL/isolation (03) — the core of what a DBMS provides over files. Here you *build the B-tree* (and compare it to a full scan) and *build the WAL* (and crash mid-transaction to prove atomicity + durability) — the same ideas as your Module 10 file-system journal, applied to a database.

> **The payoff:** a working database *you built* — with fast indexed lookups, range queries, and crash-safe transactions — demystifying how real databases (Postgres/SQLite) find data fast and stay correct.

---

# 2. Learning Objectives

- Implement a **B-tree** (ordered, shallow/wide) for O(log n) **lookups** and **range queries** (lesson 02, Module 17).
- Compare **indexed seek vs full scan** empirically (lesson 01/02).
- Implement **transactions** (BEGIN/COMMIT/ROLLBACK) with a **write-ahead log** (lesson 03).
- Demonstrate **atomicity + durability** via **crash recovery** (WAL replay — lesson 03, Module 10).
- Understand **isolation** basics (a simple lock) and why the WAL is the same idea as FS journaling.

---

# 3. Prerequisites

- Databases lessons 01 (relational/SQL/index/ACID), 02 (B-trees/indexing), 03 (transactions/WAL/isolation/MVCC).
- Module 10 project (journaling → WAL) and Module 17 (trees) — this builds on both.

---

# 4. What You'll Build (spec)

```
   STORAGE: a key→value store (dict for the data) + a B-TREE INDEX over the keys (ordered).
   INDEX (B-tree, lesson 02): insert(key), search(key) O(log n), range(lo, hi) → sorted keys in range.
   TRANSACTIONS (lesson 03): begin() → puts/deletes buffered + logged → commit() (durable) or rollback().
   WRITE-AHEAD LOG (lesson 03/Module 10): append intended changes to a log FILE + mark committed BEFORE
     applying; on startup, REPLAY committed transactions → crash recovery (atomicity + durability).
   OPERATIONS: put(k,v), get(k), delete(k), range(lo,hi); all transactional.
```

---

# 5. Architecture / Design

```
   put(k,v) inside a transaction:
     1) append ("SET", k, v) to the in-memory transaction buffer
   commit():
     2) write all buffered ops to the WAL FILE, then a COMMIT marker, then FLUSH (durable — lesson 03)
     3) APPLY the ops to the data store + B-TREE INDEX
   get(k): B-tree search → O(log n) (vs scanning all keys O(n) — lesson 01/02)
   range(lo,hi): B-tree in-order traversal of the range → sorted keys (a hash index can't do this — lesson 02)
   CRASH RECOVERY (startup): read the WAL; replay COMMITTED transactions; discard uncommitted → consistent.
   → WAL = the same write-ahead-log idea as Module 10's FS journal, applied to DB transactions (lesson 03).
```
*(We'll use a simplified in-memory B-tree for clarity; a real DB stores B-tree nodes as disk pages — lesson 02/Module 10.)*

---

# 6. Step-by-Step Build

### Milestone 1 — A B-tree index (ordered, O(log n) — lesson 02, Module 17)

```python
import bisect

class BTreeNode:
    def __init__(self, leaf=True):
        self.keys = []            # sorted keys
        self.children = []        # child nodes (empty if leaf)
        self.leaf = leaf

class BTree:
    """A simplified B-tree: many keys per node, stays shallow/wide (lesson 02). Order t (min degree)."""
    def __init__(self, t=3):
        self.root = BTreeNode(leaf=True)
        self.t = t                # each node holds up to 2t-1 keys

    def search(self, key, node=None):
        node = node or self.root
        i = bisect.bisect_left(node.keys, key)
        if i < len(node.keys) and node.keys[i] == key:
            return True                                   # found (O(log n) — few node visits)
        if node.leaf: return False
        return self.search(key, node.children[i])         # descend to the right child

    def insert(self, key):
        r = self.root
        if len(r.keys) == 2*self.t - 1:                   # root full → grow taller (split)
            new_root = BTreeNode(leaf=False)
            new_root.children.append(r)
            self._split_child(new_root, 0)
            self.root = new_root
        self._insert_nonfull(self.root, key)

    def _insert_nonfull(self, node, key):
        i = len(node.keys) - 1
        if node.leaf:
            bisect.insort(node.keys, key)                 # keep keys sorted
        else:
            while i >= 0 and key < node.keys[i]: i -= 1
            i += 1
            if len(node.children[i].keys) == 2*self.t - 1:
                self._split_child(node, i)
                if key > node.keys[i]: i += 1
            self._insert_nonfull(node.children[i], key)

    def _split_child(self, parent, i):
        t = self.t; child = parent.children[i]
        new = BTreeNode(leaf=child.leaf)
        parent.keys.insert(i, child.keys[t-1])            # median moves up (keeps it balanced)
        parent.children.insert(i+1, new)
        new.keys = child.keys[t:]; child.keys = child.keys[:t-1]
        if not child.leaf:
            new.children = child.children[t:]; child.children = child.children[:t]

    def range(self, lo, hi):                              # in-order traversal of [lo, hi] → SORTED keys
        out = []
        def walk(node):
            if node is None: return
            for i, k in enumerate(node.keys):
                if not node.leaf: walk(node.children[i])
                if lo <= k <= hi: out.append(k)
            if not node.leaf: walk(node.children[-1])
        walk(self.root)
        return out                                        # a hash index CANNOT do range queries (lesson 02)
```

### Milestone 2 — Indexed lookup vs full scan (lesson 01/02)

```python
def demo_index_vs_scan():
    import time, random
    N = 200_000
    keys = random.sample(range(N * 5), N)
    tree = BTree(t=16)
    for k in keys: tree.insert(k)
    data = set(keys)                                     # for the "full scan" baseline (a list would be O(n))
    target = keys[-1]
    # Indexed search: O(log n) (few node visits)
    t = time.perf_counter(); tree.search(target); idx = time.perf_counter() - t
    # Full scan of a LIST: O(n)
    lst = list(keys)
    t = time.perf_counter(); (target in lst); scan = time.perf_counter() - t
    print(f"B-tree seek: {idx*1e6:.1f}µs   list scan: {scan*1e6:.1f}µs")   # index far faster (lesson 02)
```

### Milestone 3 — Transactions with a write-ahead log (lesson 03)

```python
import json, os

class MiniDB:
    def __init__(self, wal_path="minidb.wal"):
        self.data = {}                                   # key -> value (the store)
        self.index = BTree(t=16)                          # B-tree over the keys (ordered)
        self.wal_path = wal_path
        self.txn = None                                   # current transaction buffer
        self._recover()                                   # replay the WAL on startup (crash recovery)

    def begin(self): self.txn = []                        # start buffering ops
    def put(self, key, value):
        assert self.txn is not None, "call begin() first"
        self.txn.append(("SET", key, value))              # buffer (not yet applied)
    def delete(self, key):
        assert self.txn is not None
        self.txn.append(("DEL", key))

    def commit(self):
        # 1) WRITE the transaction to the WAL and FLUSH before applying (write-ahead — lesson 03/Module 10)
        with open(self.wal_path, "a") as f:
            for op in self.txn: f.write(json.dumps(op) + "\n")
            f.write(json.dumps(["COMMIT"]) + "\n")        # commit marker
            f.flush(); os.fsync(f.fileno())               # DURABLE (reaches disk — Module 10 l.03)
        # 2) APPLY to the store + index
        self._apply(self.txn)
        self.txn = None

    def rollback(self): self.txn = None                   # discard buffered ops (never logged/applied)

    def _apply(self, ops):
        for op in ops:
            if op[0] == "SET":
                if op[1] not in self.data: self.index.insert(op[1])   # new key → index it
                self.data[op[1]] = op[2]
            elif op[0] == "DEL":
                self.data.pop(op[1], None)
```

### Milestone 4 — Crash recovery: replay the WAL (atomicity + durability — lesson 03)

```python
    def _recover(self):
        if not os.path.exists(self.wal_path): return
        pending = []
        with open(self.wal_path) as f:
            for line in f:
                op = json.loads(line)
                if op[0] == "COMMIT":
                    self._apply(pending)                  # a full committed txn → REPLAY it (durable)
                    pending = []
                else:
                    pending.append(op)                    # buffer until we see COMMIT
            # any `pending` ops with NO trailing COMMIT = an uncommitted (crashed) txn → DISCARDED (atomic)
        # → committed txns survive a crash; a half-written (uncommitted) txn is discarded (lesson 03)

    def get(self, key): return self.data.get(key)         # (also: `key in self.index` for O(log n) existence)
    def range(self, lo, hi):
        return [(k, self.data[k]) for k in self.index.range(lo, hi)]   # sorted range query (lesson 02)
```

---

# 7. Reference Implementation (full demo, including a simulated crash)

```python
def demo():
    import os
    if os.path.exists("minidb.wal"): os.remove("minidb.wal")

    db = MiniDB()
    db.begin(); db.put(1, "alice"); db.put(2, "bob"); db.put(3, "carol"); db.commit()
    print("get(2):", db.get(2))                           # bob
    print("range(1,2):", db.range(1, 2))                  # [(1,'alice'),(2,'bob')] — sorted (B-tree)

    # rollback: buffered ops are discarded (never logged/applied)
    db.begin(); db.put(99, "temp"); db.rollback()
    print("get(99) after rollback:", db.get(99))          # None (atomicity — lesson 03)

    # SIMULATED CRASH: a new DB recovers from the WAL on startup (durability — lesson 03)
    db2 = MiniDB()                                         # reopens → replays the committed txn
    print("after 'restart', get(1):", db2.get(1))         # alice (survived — durable via WAL replay)

if __name__ == "__main__":
    demo()
    # (also run demo_index_vs_scan() to see the B-tree beat a linear scan)
```

---

# 8. Testing / Verification

```python
def test():
    import os
    # B-tree: insert many, search hits/misses, ordered range
    tree = BTree(t=3)
    for k in [50, 20, 80, 10, 30, 60, 90, 70]: tree.insert(k)
    assert tree.search(60) and not tree.search(61)
    assert tree.range(20, 70) == [20, 30, 50, 60, 70]     # SORTED range (lesson 02)
    # transactions: commit persists, rollback discards
    if os.path.exists("test.wal"): os.remove("test.wal")
    db = MiniDB("test.wal")
    db.begin(); db.put("a", 1); db.put("b", 2); db.commit()
    assert db.get("a") == 1 and db.get("b") == 2
    db.begin(); db.put("c", 3); db.rollback()
    assert db.get("c") is None                            # atomicity: rolled-back op not applied
    # durability: a fresh DB recovers committed data from the WAL (crash recovery)
    db2 = MiniDB("test.wal")
    assert db2.get("a") == 1 and db2.get("b") == 2 and db2.get("c") is None
    os.remove("test.wal")
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Isolation with a lock** (lesson 03): add a simple write lock so concurrent transactions don't interleave; then simulate a **lost update** (Module 9) without it and show the lock fixes it.
2. **Crash BETWEEN log-and-commit** (lesson 03): write the ops to the WAL but *not* the COMMIT marker, then recover → prove the uncommitted txn is discarded (atomicity). Compare to writing the COMMIT → replayed (durability).
3. **B-tree persistence** (lesson 02, Module 10): store B-tree nodes as fixed-size disk "pages" so the index survives restart without full rebuild — the real-DB design (pages match disk blocks).
4. **A tiny SQL-ish layer** (lesson 01): parse `SELECT * WHERE key BETWEEN a AND b` and route to `range()`; `INSERT`/`DELETE` to transactions — connect to the Module 11 parser.
5. **Compaction/checkpointing** (lesson 03): the WAL grows forever — periodically snapshot the store and truncate the log (like real DB checkpoints).
6. **Secondary index** (lesson 02): index a value field too; support `find_by_value` via a second B-tree.

---

# 10. Common Pitfalls

- **Write-AHEAD ordering (lesson 03):** you must write ops to the WAL *and* the COMMIT marker *and flush* **before** applying to the store — that ordering is what makes recovery correct (committed → replay; uncommitted → discard). Applying first, logging later, breaks atomicity.
- **fsync for real durability (lesson 03/Module 10):** `f.flush()` alone leaves data in the OS page cache; `os.fsync` forces it to disk. Without it, a power loss can lose a "committed" txn (Module 10 l.01).
- **Index the key only on first insert:** inserting a duplicate key into the B-tree corrupts ordering/counts — only `index.insert` for *new* keys (check `key not in self.data`).
- **Range query needs an ordered structure (lesson 02):** ranges work because the B-tree keeps keys sorted; a hash index (Module 17) can't do `BETWEEN`. Don't try to range-query a dict.
- **B-tree split logic:** the median key moves up on a split (keeping the tree balanced); off-by-one in the split indices is the classic B-tree bug — test with enough inserts to force multiple splits.

---

# 11. What This Teaches (concept callbacks)

- **B-tree indexes (lesson 02, Module 17):** you built an ordered, shallow/wide tree giving O(log n) search *and* range queries — and saw it crush a linear scan (lesson 01). Real DBs store these nodes as disk pages (lesson 02/Module 10).
- **Transactions + WAL (lesson 03):** BEGIN/COMMIT/ROLLBACK with a write-ahead log gives **atomicity** (rollback/uncommitted discarded) and **durability** (committed replayed after a crash) — the same journaling idea as your Module 10 file system.
- **Consistency vs durability (lesson 03/Module 10):** the WAL keeps the DB consistent, but true durability needs **fsync** (the durability chain — Module 10 l.03).
- **Why a DB > a file (lesson 01):** fast indexed lookups, range queries, and crash-safe transactions — exactly what files alone (Module 10) don't give you.

---

# 12. Next Project Connection

Your database finds keys fast with a B-tree and stays correct with transactions — both rest on **algorithms and data structures**. The next project builds a suite of those directly: implement and *benchmark* dynamic-programming and graph algorithms, and sorting — the algorithmic core behind databases, and the heart of technical interviews.

Next: **[Algorithms — Project: Algorithm Benchmark/Visualizer Suite](../16%20-%20Algorithms/04%20-%20Project%20-%20Algorithm%20Suite.md)** — implement and benchmark sorting, dynamic programming (knapsack/edit distance), and graph algorithms (BFS/Dijkstra), measuring complexity and comparing approaches.

> **You built a database powered by a B-tree and transactions (here); next you build and benchmark the algorithms that power databases and everything else.** The projects move into the algorithmic core.

---

## Notes
All tests are **deterministic** and pass reliably (B-tree operations and WAL recovery are deterministic). The most instructive experiments: `demo_index_vs_scan()` (watch the B-tree seek beat a linear scan — lesson 01/02), the **rollback** (buffered op never applied — atomicity), and the **"restart" recovery** (a fresh `MiniDB` replays committed data from the WAL — durability). The **crash-between-log-and-commit stretch goal** proves atomicity directly. This is the same WAL idea as your Module 10 file-system journal (lesson 03).
