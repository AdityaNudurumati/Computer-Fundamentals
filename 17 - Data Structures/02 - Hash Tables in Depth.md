# Hash Tables in Depth — How O(1) Lookup Actually Works

> **Deep-dive 02 of Module 17 ([Data Structures](./01%20-%20Data%20Structures.md)).** Lesson 01 introduced hash tables among the structures; here we go deep on the hash function, collision handling, resizing, and *why* lookup is O(1) average. Prerequisites: Module 17 lesson 01, Module 16 (Big-O), Module 7 (cache locality), Binary lesson 07 (objects/hashing).

---

# 1. Definition

### What is a hash table?

A **hash table** (dict, map, HashMap, associative array) stores **key → value** pairs and provides **average O(1)** insert, lookup, and delete. It works by using a **hash function** to convert a key into an array index, so you jump *directly* to where the value is stored — no scanning.

> **Recall (lesson 01):** a hash function turns a key into an array index; the value is stored at that slot → direct access. Collisions (two keys → same slot) are handled by chaining or open addressing; the **load factor** is kept low (resize when too full) so lookups stay ~O(1). This lesson opens all of that.

> **New words:**
> - **Hash function:** maps a key to an integer (its **hash code**), then to an array index (usually `hash % capacity`).
> - **Bucket/slot:** an array position where entries are stored.
> - **Collision:** two different keys hashing to the same bucket.
> - **Load factor:** entries ÷ buckets — how "full" the table is (drives resizing).

### Why do hash tables exist? Why are they everywhere?

Finding a value by key with an array or list is O(n) (scan every element); with a sorted structure it's O(log n) (Module 17 lesson 01, Module 15 B-trees). Hash tables achieve **O(1) average** by *computing where the value lives* instead of searching for it — the fastest possible general-purpose lookup by key.

This makes them the workhorse of computing:
```
   Language built-ins:  Python dict/set, JS Map/Object, Java HashMap — used constantly.
   Databases:           hash indexes, in-memory caches (Redis is a giant hash table — Module 15/18).
   Compilers:           symbol tables (Module 11 — name → type/location).
   Networking/systems:  routing tables, DNS caches (Module 14), dedup, counting, memoization (Module 16).
```

> **Why a Software Engineer needs this:** hash tables are the most-used data structure in practice. Understanding hashing, collisions, load factor, and worst-case behavior explains why `dict`/`set` are fast, when they degrade, why keys must be hashable/immutable, and how to avoid the accidental O(n²) from misusing them (Module 16). It's essential for both real code and interviews.

---

# 2. Real-world Analogy

### The "coat check with a smart numbering rule" analogy

At a busy coat check, instead of searching every hook for your coat, they use a rule:
- **The hash function = the numbering rule.** When you hand over a coat, they compute a number from your ticket (say, last two digits of your phone) and hang the coat on **that numbered hook** — going *directly* to it, no searching. To retrieve, they recompute the number and go straight to the hook. That's O(1).
- **A collision = two people mapping to the same hook.** The rule isn't perfect — sometimes two tickets give the same number. Then that hook holds a small **bundle** of coats (chaining); they check the few coats there (still fast if bundles stay tiny).
- **Load factor = coats per hook.** If the room gets crowded (many coats per hook), bundles grow and retrieval slows. So when it gets too full, they **expand to a bigger rack** (resize) and **re-number everything** (rehash) to keep bundles small.
- **A bad numbering rule = everyone on one hook.** If the rule maps all tickets to the same number (a bad hash), you're back to searching one giant pile — O(n) worst case.

Direct-to-the-hook via a computed number is O(1); the whole design (good hash + collision handling + resizing) keeps it that way.

---

# 3. Internal Working

### The hash function: key → index

```
   Two steps:
   1. HASH CODE: turn the key into an integer. hash("apple") → 3948572019 (some big number).
      A good hash spreads keys UNIFORMLY (avalanche: small key change → very different hash).
   2. INDEX: map the hash code into the array: index = hash_code % capacity.
      → "apple" → index 5 (say). Store/find the entry at bucket 5. Direct access = O(1).
   Requirements: the hash must be DETERMINISTIC (same key → same hash always) and FAST to compute.
   Keys must be HASHABLE (and typically IMMUTABLE — see misconceptions): if a key's hash could
   change, you'd never find it again.
```

### Collisions are inevitable (the pigeonhole principle)

```
   There are FAR more possible keys than buckets → by the pigeonhole principle, DIFFERENT keys
   WILL sometimes map to the SAME bucket (a collision). Even a perfect hash can't avoid this when
   #keys > #buckets. So every hash table MUST handle collisions. Two main strategies:
```

### Collision strategy 1 — Separate chaining

```
   Each bucket holds a LIST (chain) of entries that hashed there.
   Insert: compute index → append to that bucket's list.
   Lookup: compute index → scan the (short) list for the matching key.
   → Average chain length = load factor. Keep it low (~<1) → chains tiny → O(1) average.
   Worst case (all keys collide): one long list → O(n). Python's dict/set are more sophisticated,
   but chaining is the classic mental model (Java HashMap uses chaining, upgrading to a tree if a
   chain gets long).
```

### Collision strategy 2 — Open addressing (probing)

```
   No lists: on a collision, PROBE for the next free slot in the array itself.
   • Linear probing: try index+1, index+2, ... (cache-friendly — contiguous, Module 7 — but clusters).
   • Quadratic probing / double hashing: spread probes out to reduce clustering.
   Lookup: probe from the hashed index until you find the key or an empty slot.
   → All data in one array → great cache locality (Module 7). Needs a lower load factor than chaining.
     (Python's dict uses open addressing.)
```

### Load factor and resizing (keeping O(1))

```
   LOAD FACTOR α = entries / buckets. As α rises, collisions rise → lookups slow.
   When α exceeds a threshold (e.g., 0.66–0.75), the table RESIZES: allocate a bigger array
   (usually ~2×) and REHASH every entry into the new array (indices change because capacity changed).
   → Resizing is O(n) once, but AMORTIZED O(1) per insert (Module 16 amortized analysis / Module 17
     lesson 01's dynamic-array idea) — spread over many cheap inserts. This keeps α low → O(1) average.
```

### Why O(1) average — and O(n) worst case

```
   AVERAGE O(1): a good hash spreads keys uniformly + low load factor → each bucket has ~1 entry →
        compute index + check a tiny bucket = constant time.
   WORST O(n): a BAD hash (or adversarial keys) maps everything to one bucket → one long chain →
        lookup degrades to a linear scan. (Hash-flooding DoS attacks exploit this → languages use
        RANDOMIZED hashing to defend — Module 20 relevance.)
   → "O(1) hash table" is AVERAGE-case, assuming a good hash and managed load factor.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Insert and lookup (the core operations)

```
   put("email", X):
     h = hash("email") ; index = h % capacity     → say bucket 5
     store (key, value) at bucket 5 (append to chain / place in slot)
   get("email"):
     h = hash("email") ; index = h % capacity     → bucket 5 (same computation → same bucket)
     scan bucket 5 for key "email" → return X
   → Both are O(1) average: compute an index, touch one (small) bucket. No scanning the whole table.
```

### Step 2 — Handling a collision (chaining)

```
   put("apple", 1): hash → bucket 3 → bucket 3 = [("apple",1)]
   put("grape", 9): hash → bucket 3 (collision!) → bucket 3 = [("apple",1), ("grape",9)]
   get("grape"): bucket 3 → scan [("apple",1),("grape",9)] → match "grape" → 9
   → As long as chains stay short (low load factor), the scan is O(1) on average.
```

### Step 3 — Resizing (rehash to keep O(1))

```
   Table capacity 8, load factor threshold 0.75 → resize when >6 entries.
   Insert the 7th entry → RESIZE: new capacity 16 → REHASH all entries (index = hash % 16 now,
   so entries move to new buckets) → load factor drops to ~0.44 → chains short again → O(1).
   → Amortized O(1) per insert despite the occasional O(n) resize (Module 16 / Module 17 lesson 01).
```

### Step 4 — Why keys must be hashable & immutable

```
   The bucket is chosen from the key's hash. If a key's hash CHANGES after insertion (mutable key),
   you'd look in a DIFFERENT bucket and never find it → broken.
   → That's why Python dict keys / set elements must be IMMUTABLE (str, int, tuple) — NOT lists/dicts.
     `d[[1,2]] = x` → TypeError: unhashable type 'list'. Use a tuple key instead.
```

### Step 5 — Hash sets (same structure, keys only)

```
   A SET is a hash table storing only KEYS (no values) → O(1) membership, add, remove.
   Use for: deduplication, fast "have I seen this?" (Module 16's set-vs-list lesson), intersections.
   → `x in myset` is O(1); `x in mylist` is O(n) — the classic accidental-O(n²) fix (Module 16 l.01).
```

### Step 6 — When NOT to use a hash table

```
   NO ORDERING: hash tables don't maintain sorted order or support range queries ("keys between X,Y").
        → use a balanced tree / B-tree for ordered + range access (Module 17 l.03, Module 15).
   WORST-CASE guarantees needed: if O(n) worst case is unacceptable (real-time, adversarial input),
        a balanced tree gives guaranteed O(log n) (Module 17 l.03).
   HASHING COST: for tiny collections, a simple array/list may be faster (hashing overhead).
   → Hash table = fast average lookup, no order; tree = ordered + guaranteed log n. Choose by need.
```

---

# 5. Visual Diagrams

### Hash function: key → bucket

```
   key "apple" ──hash()──▶ 3948572019 ──% capacity(8)──▶ bucket 3
   Store/find at bucket 3 directly → O(1). Same key always → same bucket (deterministic).
```

### Collision handling (chaining vs open addressing)

```
   CHAINING:            OPEN ADDRESSING (linear probing):
   bucket 3: [apple][grape]   collision → put "grape" in the next FREE slot (bucket 4)
   (each bucket = a list)     buckets: [_][_][_][apple][grape][_]  (all in one array → cache-friendly)
```

### Load factor & resize

```
   capacity 8, entries 7 → load factor 0.875 (too high → long chains → slow)
        │ resize (2×) + rehash all entries
        ▼
   capacity 16, entries 7 → load factor 0.44 (short chains → O(1) restored)
```

---

# 6. Examples

**Word frequency count:** a `dict` mapping word → count computes each word's bucket and updates in O(1) — total O(n) for n words. With a list you'd scan for each word → O(n²) (Module 16's accidental-O(n²) trap).

**Deduplication:** `seen = set()` + `if x not in seen` is O(1) per check → O(n) total; the list version is O(n²) (Module 16 lesson 01 / Step 5).

**Symbol table (compiler, Module 11):** name → (type, location) lookups during semantic analysis are hash-table lookups — O(1) per identifier.

**Cache (Redis, Module 18):** an in-memory key-value store *is* a giant distributed hash table — O(1) get/set is why caching is the top performance lever (Module 7's idea at system scale).

---

# 7. Programming Connection

### Python dict/set (hash tables you use daily)
```python
d = {"apple": 1, "grape": 9}     # hash table: O(1) get/put
d["kiwi"] = 5                     # insert (may trigger a resize internally)
print(d["apple"])                 # O(1) lookup
s = {1, 2, 3}                      # hash SET
print(2 in s)                     # O(1) membership (vs O(n) for a list — Module 16)
print(hash("apple"))              # the hash code behind the scenes (randomized per run — Step: security)
```

### Keys must be hashable/immutable (Step 4)
```python
d = {}
d[(1, 2)] = "ok"                  # ✅ tuple is immutable → hashable
# d[[1, 2]] = "no"                # ❌ TypeError: unhashable type 'list'
class Point:                       # custom objects: define __hash__ and __eq__ to use as keys
    def __init__(self, x, y): self.x, self.y = x, y
    def __hash__(self): return hash((self.x, self.y))
    def __eq__(self, o): return (self.x, self.y) == (o.x, o.y)
```

### Build a hash table from scratch (understand the internals)
```python
class HashMap:
    def __init__(self, capacity=8):
        self.capacity = capacity; self.size = 0
        self.buckets = [[] for _ in range(capacity)]      # chaining
    def _index(self, key): return hash(key) % self.capacity
    def put(self, key, value):
        b = self.buckets[self._index(key)]
        for i, (k, _) in enumerate(b):
            if k == key: b[i] = (key, value); return       # update existing
        b.append((key, value)); self.size += 1
        if self.size / self.capacity > 0.75: self._resize() # keep load factor low
    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            if k == key: return v                           # scan the (short) chain
        return default
    def _resize(self):
        old = [pair for b in self.buckets for pair in b]
        self.capacity *= 2; self.buckets = [[] for _ in range(self.capacity)]; self.size = 0
        for k, v in old: self.put(k, v)                     # REHASH everything (indices change)
m = HashMap(); m.put("apple", 1); m.put("grape", 9)
print(m.get("grape"))   # 9
```

### Other languages (same structure)
```
   Python: dict/set   JS: Map/Set/Object   Java: HashMap/HashSet   Go: map   C++: unordered_map
   → All are hash tables: O(1) average, no ordering. (Ordered variants use trees — Module 17 l.03.)
```

> **Unifying idea:** a hash table achieves **O(1) average** lookup by *computing* a key's location (hash → index) instead of searching — handling inevitable collisions (chaining/probing) and resizing to keep the load factor low. It's the most-used structure in practice; know its O(n) worst case, hashable-key requirement, and lack of ordering.

---

# 8. Memory Representation

A chaining hash table's layout (capacity 8, a few keys):
```
   buckets (an array of 8 lists):
   [0] → []
   [1] → [("id",42)]
   [2] → []
   [3] → [("apple",1), ("grape",9)]     ← collision: both hashed to bucket 3 (chained)
   [4] → []
   [5] → [("email","a@x")]
   [6] → []
   [7] → [("name","aditya")]
   → get("grape"): hash("grape")%8 = 3 → scan bucket 3's short list → 9. O(1) average.
   Load factor = 4 entries / 8 buckets = 0.5 (healthy → short chains).
```
Open-addressing tables instead store entries directly in one contiguous array (better cache locality — Module 7), probing to the next slot on collision.

---

# 9. Common Misconceptions

**❌ "Hash table lookup is always O(1)."**
✅ It's **O(1) average**; the **worst case is O(n)** if a bad/adversarial hash puts everything in one bucket (Section 3). Good hash + managed load factor keeps it O(1) in practice; languages randomize hashing to resist attacks (Module 20).

**❌ "Any object can be a hash-table key."**
✅ Keys must be **hashable** and effectively **immutable** — if a key's hash changed after insertion, you'd never find it again (Step 4). Lists/dicts aren't valid keys in Python; use tuples.

**❌ "Hash tables keep keys in order."**
✅ They have **no ordering** and no range queries. For sorted/range access use a **balanced tree / B-tree** (Module 17 l.03, Module 15). (Python 3.7+ `dict` preserves *insertion* order as an implementation detail, but still isn't sorted or range-queryable.)

**❌ "Collisions are rare/avoidable."**
✅ Collisions are **inevitable** (pigeonhole principle — more keys than buckets, Section 3). Every hash table must handle them (chaining/probing); the goal is to keep them *few* via a good hash + low load factor.

**❌ "Resizing makes inserts slow."**
✅ A resize is O(n) *once*, but **amortized O(1)** per insert over many operations (Section 3, Module 16). Doubling capacity keeps resizes rare.

**❌ "A hash table and a hash *function* are the same."**
✅ The hash **function** maps keys to integers; the hash **table** is the data structure that *uses* a hash function plus collision handling and resizing to store key-value pairs.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a hash table and why is lookup O(1) average?
2. What is a hash function and a collision?
3. Why is `x in set` faster than `x in list`? (Module 16.)

**Intermediate**
4. How does chaining handle collisions? How does open addressing?
5. What is the load factor, and why/when does a hash table resize?
6. Why must hash-table keys be immutable/hashable?

**Advanced**
7. Why is the worst case O(n), and how do languages defend against hash-flooding? (Module 20.)
8. Chaining vs open addressing — tradeoffs (cache locality — Module 7)?
9. When would you choose a balanced tree over a hash table? (Ordering/range/worst-case — Module 17 l.03.)
10. How is resizing amortized O(1)? (Module 16 amortized analysis.)

---

# 11. Practice Questions

**Conceptual**
1. Explain how a hash function + collision handling + resizing together yield O(1) average lookup.
2. Why are collisions inevitable? (Pigeonhole.)

**Reasoning**
3. Your `dict` lookups mysteriously slow to O(n)-ish. Give two possible causes.
4. Why can't a list be a Python dict key, and what's the fix?

**Selection**
5. Choose hash table or balanced tree: (a) fast membership, (b) range query "keys between 10 and 20", (c) word frequency count, (d) always-sorted iteration.

**Numerical**
6. With capacity 16 and 12 entries, what's the load factor, and would a 0.75 threshold trigger a resize? *(0.75 — at the threshold)*

**Prediction**
7. Membership-test 1M items: list vs set — which, and the complexity of each? *(set, O(1) vs O(n))*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Hash keys 12, 22, 5, 15 into a table of capacity 10 (`hash=value`); show collisions and chains.
2. Explain what changes when the table resizes from capacity 8 to 16 (rehashing).
3. Explain why `d[[1,2]] = x` fails and how to fix it.
4. Give the average and worst-case complexity of insert/lookup/delete and when the worst case happens.

---

# 13. Programming Exercises (Python)

**1 — Build a hash map with chaining + resizing (Section 7) and test it:**
```python
# (Use the HashMap class from Section 7)
m = HashMap(capacity=4)
for i in range(10): m.put(f"k{i}", i)   # forces resizes as load factor grows
print(m.get("k7"), m.capacity)          # 7, and capacity grew past 4 (resized)
```

**2 — Word frequency (O(n) with a dict vs O(n²) with a list):**
```python
def word_count(words):
    counts = {}
    for w in words:
        counts[w] = counts.get(w, 0) + 1   # O(1) per word → O(n) total
    return counts
print(word_count("the cat the dog the".split()))   # {'the':3,'cat':1,'dog':1}
```

**3 — Custom hashable key:**
```python
class Coord:
    def __init__(self, x, y): self.x, self.y = x, y
    def __hash__(self): return hash((self.x, self.y))    # hash on immutable contents
    def __eq__(self, o): return (self.x, self.y) == (o.x, o.y)
grid = {Coord(0,0): "start", Coord(1,2): "goal"}
print(grid[Coord(1,2)])   # "goal" — custom objects as keys
```

---

# 14. Debugging Exercises (conceptual)

**1 — Accidental O(n²) via list membership (Module 16):**
```python
seen = []
for x in data:
    if x not in seen: seen.append(x)   # ❌ 'in list' is O(n) → overall O(n²)
seen = set()
for x in data:
    if x not in seen: seen.add(x)       # ✅ O(1) membership → overall O(n)
```

**2 — Unhashable / mutable key:**
```python
cache = {}
key = [user_id, date]
cache[key] = result        # ❌ TypeError: unhashable type 'list'
cache[(user_id, date)] = result   # ✅ tuple (immutable) key
```

**3 — Mutating an object used as a key:**
```python
p = Coord(0, 0); d = {p: "x"}
p.x = 5                     # ❌ hash changed → d[p] may no longer find it (broken invariant)
# ✅ never mutate objects used as keys; use immutable keys
```

---

# 15. Summary

- A **hash table** stores key→value pairs with **O(1) average** insert/lookup/delete by using a **hash function** to compute a key's bucket index — jumping directly to the value instead of searching.
- **Collisions are inevitable** (pigeonhole) and handled by **chaining** (a list per bucket) or **open addressing** (probing within one array — better cache locality, Module 7). Keeping the **load factor** low (resize + rehash when too full — amortized O(1), Module 16) keeps chains short and lookups O(1).
- **Worst case is O(n)** (bad/adversarial hash → one bucket); good hashing + low load factor avoids it, and randomized hashing defends against hash-flooding (Module 20).
- Keys must be **hashable and immutable** (a changing hash would break lookup). Hash tables have **no ordering/range queries** — use a **balanced tree/B-tree** for those (Module 17 l.03, Module 15).
- They're the **most-used structure** (dicts/sets, caches like Redis, symbol tables, dedup, memoization) and the fix for accidental O(n²) list-scans (Module 16).

---

# 16. Key Takeaways

1. **O(1) lookup by *computing* location, not searching** — the hash function is the magic; collisions + load factor + resizing keep it O(1) average.
2. **O(1) is average, not guaranteed** — worst case O(n); good hash + low load factor (and randomized hashing for security) keep it fast.
3. **Keys must be immutable/hashable** — a changing hash breaks the invariant (use tuples, define `__hash__`/`__eq__` for custom keys).
4. **No ordering** — for sorted/range access use a balanced tree/B-tree (Module 17 l.03, Module 15).
5. **Reach for a set/dict to kill O(n²) scans** — the single most common real-world/interview performance fix (Module 16).

---

# 17. Next Deep-Dive Connection

Hash tables give unordered O(1) lookup — but many problems need **ordering, range queries, or guaranteed O(log n)**: sorted data, priority queues (Dijkstra's heap — Module 16), and the B-trees behind database indexes (Module 15). Those are **trees** and **heaps**.

Next: **[03 - Trees, Heaps & Balancing](./03%20-%20Trees%20Heaps%20and%20Balancing.md)** — binary search trees, why balance matters (AVL/red-black), B-trees (Module 15's indexes), heaps (priority queues for Dijkstra — Module 16), and tries — the ordered/hierarchical structures that complement hash tables.

> **Hash tables (here) = unordered O(1) lookup; trees & heaps (next) = ordered O(log n), ranges, and priorities.** Together they are the two pillars of practical data structures — completing Module 17's deep-dives.

---

## Answers to Section 11
- **Q3:** (1) A **bad hash function** (or adversarial keys) causing many collisions → long chains; (2) using **mutable keys** whose hashes changed, or a pathological load pattern. (In Python specifically, more likely you're accidentally scanning a list, not a dict.)
- **Q4:** Lists are **mutable** → unhashable (their hash could change, breaking lookup). Fix: use an immutable **tuple** as the key.
- **Q5:** (a) hash table (set); (b) balanced tree/B-tree (range query); (c) hash table (dict for counts); (d) balanced tree (sorted iteration).
- **Q6:** Load factor = 12/16 = **0.75** — exactly at a common 0.75 threshold, so it would typically trigger (or be about to trigger) a resize.
- **Q7:** A **set** — O(1) average membership vs O(n) for a list; over 1M checks the set is dramatically faster (Module 16).
