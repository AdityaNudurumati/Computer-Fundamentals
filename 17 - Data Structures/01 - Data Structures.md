# Data Structures — Organizing Data for Efficiency

> **Module 17 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Algorithms](../16%20-%20Algorithms/) (Big-O — study together), [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) (why layout drives real speed). Explains *why* the B-tree index (Module 15) is O(log n) and a hash lookup is O(1).

---

# 1. Definition

### What is a data structure?

A **data structure** is a way of organizing and storing data in memory so that specific operations (insert, search, delete, traverse) can be done efficiently. The *right* structure makes an operation O(1); the *wrong* one makes it O(n).

> **Key idea:** a data structure is a deliberate **tradeoff** — each one is fast at some operations and slow at others. There is no "best" structure; you choose based on which operations your problem does most.

### Why do data structures exist? Why not just use arrays/lists for everything?

Because different problems need different operations to be fast:
- Need **instant lookup by key**? → a hash table (O(1)), not a list scan (O(n)).
- Need **always-sorted data with fast range queries**? → a balanced tree/B-tree (O(log n)).
- Need **fast insert/delete at the ends**? → a queue/deque or linked list.
- Need **the smallest/largest item repeatedly**? → a heap (O(log n)).

Using the wrong structure turns a fast program into a slow one. Matching structure to operation is one of the most impactful engineering decisions.

> **Why a Software Engineer needs this:** the right data structure often *is* the solution. It's central to writing efficient code, acing interviews (nearly every problem hinges on choosing a structure), and understanding the systems you use — databases (B-trees), caches (hash maps + LRU), schedulers (heaps), routers (tries).

---

# 2. Real-world Analogy

### The "different storage in your home" analogy

You don't store everything the same way:
- **A numbered row of lockers (array):** instant access if you know the locker number (index); but inserting a new locker in the middle means shifting everyone.
- **A treasure hunt with clues (linked list):** each note points to the next location; easy to insert a new step (just re-point a clue), but to find the 50th you must follow 49 clues.
- **A labeled filing cabinet by name (hash table):** go straight to the "S" drawer for "Serendipity" — near-instant lookup by key, no scanning.
- **A family tree (tree):** hierarchical; find any person by following branches (log-depth if balanced).
- **A cafeteria tray stack (stack):** you take the top tray (last in, first out).
- **A ticket queue (queue):** first person in line served first (first in, first out).

Each suits different needs. **Choosing the storage = choosing the data structure.**

---

# 3. Internal Working

### The foundational split: contiguous vs linked (ties to Module 7)

```
   ARRAY (contiguous memory):        [a][b][c][d][e]   ← all adjacent
     + O(1) random access (address = base + index × size — Module 5 indexed addressing)
     + cache-friendly (spatial locality — Module 7)
     − insert/delete in middle is O(n) (must shift elements)
     − fixed size (dynamic arrays resize by copying → amortized O(1) append)

   LINKED LIST (scattered nodes + pointers):  [a]→[b]→[c]→[d]
     + O(1) insert/delete if you have the node (just re-point)
     − O(n) access (must walk from the head)
     − cache-UNfriendly: nodes scattered → pointer chasing = cache misses (Module 7)
```
> **This is the deepest recurring theme (from Module 7):** arrays win in practice for traversal because contiguous memory exploits cache lines; linked lists win only when you frequently insert/delete in the middle *and* already hold the node. Same Big-O for traversal (O(n)), very different real speed.

### How a hash table achieves O(1) lookup

> **New word — "hash table" (dict/map/HashMap):** stores key→value pairs. A **hash function** converts a key into an array index; the value is stored at that slot → direct access, no scanning.
```
   put("email", X):  hash("email") = 3928 → 3928 % capacity = slot 5 → store there
   get("email"):     hash again → slot 5 → return X                → O(1) average
```
**Collisions** (two keys hashing to the same slot) are handled by **chaining** (a small list per slot) or **open addressing** (probe nearby slots). The **load factor** (items ÷ slots) is kept low (resize + rehash when too full) so collisions stay rare and lookups stay ~O(1).
> Worst case is O(n) (all keys collide), but with a good hash function and resizing, average is O(1). This is why `dict`/`set` membership is so fast (Module 16).

### How trees achieve O(log n)

> **New word — "binary search tree (BST)":** each node has ≤2 children; left subtree < node < right subtree. Searching halves the space at each level → O(log n) *if balanced*.
```
              8
            /   \
          3      10
         / \       \
        1   6       14
   Search 6: 6<8 go left → 6>3 go right → found. (depth ≈ log n)
```
**The catch — balance:** if you insert sorted data into a plain BST, it degenerates into a linked list → O(n)! **Self-balancing trees** (AVL, red-black) rotate nodes to stay shallow, guaranteeing O(log n). **This is exactly why databases use B-trees** (Module 15): a balanced, disk-block-friendly tree keeping lookups at a few block reads.

### Heaps and priority queues

> **New word — "heap":** a tree (stored compactly in an array!) where each parent is ≤ (min-heap) or ≥ (max-heap) its children. The min/max is always at the root → O(1) peek, O(log n) insert/remove.
```
   Min-heap:      1
                /   \
               3     5      → root (1) is always the minimum.
              / \
             4   8
   Used for: priority queues, Dijkstra (Module 16), scheduling, "top-K" problems.
   Stored as an array: [1,3,5,4,8] — child of index i is at 2i+1, 2i+2 (no pointers!).
```

### Tries (prefix trees)

> **New word — "trie":** a tree where each edge is a character; paths spell words. Great for prefix search (autocomplete), dictionaries, IP routing.
```
   Insert "cat","car","dog":
        (root)
        /    \
       c      d
       |      |
       a      o
      / \     |
     t   r    g      → "car" and "cat" share the "ca" prefix (space-efficient).
```

---

# 4. Step-by-Step Explanation

### Step 1 — The linear structures

```
   ARRAY / DYNAMIC ARRAY (Python list, JS array): index access O(1), append O(1)
        amortized, middle insert O(n). Default choice for ordered, iterated data.
   LINKED LIST: O(1) insert/delete at a known node, O(n) access. Rarely the best in
        practice due to cache misses (Module 7).
   STACK (LIFO): push/pop at one end — O(1). Used for: function calls (Module 5),
        undo, expression evaluation, DFS.
   QUEUE (FIFO): enqueue at back, dequeue at front — O(1). Used for: BFS (Module 16),
        task scheduling, buffering. A DEQUE allows both ends.
```

### Step 2 — Hash tables (the workhorse)

```
   Operations (average):  insert O(1), lookup O(1), delete O(1).
   Use for: dictionaries, caches, deduplication, counting, fast membership.
   Cost: no ordering, worst-case O(n) on bad collisions, extra memory for slots.
```

### Step 3 — Trees

```
   BST: ordered; search/insert/delete O(log n) IF balanced, O(n) if degenerate.
   Balanced BST (AVL/red-black): guarantees O(log n) via rotations.
   B-tree / B+tree: multi-way balanced tree matching disk BLOCKS → database indexes (Module 15).
   Heap: fast min/max access → priority queues.
   Trie: prefix-based → autocomplete, routing.
```

### Step 4 — Graphs (structure for connections)

```
   Represent a graph two ways:
   Adjacency LIST:  {A:[B,C], B:[D], ...}  → space O(V+E), good for sparse graphs (most real ones).
   Adjacency MATRIX: a V×V grid of 0/1     → O(V²) space, O(1) edge check, good for dense graphs.
   Traversed by BFS/DFS (Module 16). Model maps, social networks, dependencies.
```

### Step 5 — Choosing the right structure (the decision table)

```
   Need...                              → Use
   ─────────────────────────────────────────────────────────────
   fast index access, iteration         → array / dynamic list
   fast lookup by key                   → hash table (dict/map)
   sorted data + range queries          → balanced tree / B-tree
   repeatedly get min/max               → heap (priority queue)
   LIFO (undo, call stack, DFS)         → stack
   FIFO (scheduling, BFS)               → queue
   prefix search / autocomplete         → trie
   model connections/relationships      → graph
   fast dedup / membership              → hash set
```

### Step 6 — Composite/advanced structures (real-world power)

```
   LRU CACHE: hash map + doubly linked list → O(1) get/put with eviction of the
        least-recently-used item. (A classic interview question + used everywhere.)
   UNION-FIND (disjoint set): near-O(1) "are these connected?" / "merge groups" —
        used in network connectivity, Kruskal's MST.
   B+TREE: the database/file-system index structure (Modules 10, 15).
   SKIP LIST: probabilistic O(log n) alternative to balanced trees (used in Redis).
```

---

# 5. Visual Diagrams

### Array vs linked list in memory (the locality difference — Module 7)

```
   ARRAY (contiguous → cache-friendly):
   addr: 0x100 0x104 0x108 0x10C
         [ a ][ b ][ c ][ d ]      access d = base + 3×size → O(1), neighbors cached

   LINKED LIST (scattered → cache misses):
   0x900:[a|→0x340]   0x340:[b|→0xF10]   0xF10:[c|→null]
         each ->next likely a fresh cache-line miss (pointer chasing)
```

### Hash table with collision chaining

```
   slots:  0    1    2    3    4    5
           │         │              │
           ▼         ▼              ▼
         [k7]      [k2]           [k9]→[k4]   ← k9 and k4 collided → chained
   get(k): hash(k)→slot→(scan tiny chain)→value.  Average O(1).
```

### Heap as an array (no pointers needed)

```
   Tree:       1
             /   \
            3     5
           / \
          4   8
   Array: [1, 3, 5, 4, 8]
   index i → children at 2i+1 and 2i+2; parent at (i-1)//2   (contiguous → cache-friendly!)
```

---

# 6. Examples

**Complexity cheat-sheet (average):**
```
   Structure       Access   Search   Insert   Delete
   Array           O(1)     O(n)     O(n)*    O(n)     (*O(1) amortized append at end)
   Linked list     O(n)     O(n)     O(1)**   O(1)**   (**at a known node)
   Hash table      —        O(1)     O(1)     O(1)
   Balanced BST    —        O(log n) O(log n) O(log n)
   Heap            O(1)peek O(n)     O(log n) O(log n)
```

**Real-world mappings:**
```
   Browser back button        → stack (LIFO)
   Print jobs / task queue     → queue (FIFO)
   Python dict / JS object     → hash table
   Database index              → B+tree (Module 15)
   Autocomplete                → trie
   Dijkstra / task priority    → heap
   "Friends of friends"        → graph + BFS (Module 16)
```

**LRU cache:** an OS page cache, a CPU cache (Module 7), and a web cache all evict the least-recently-used item — implemented with hash map + doubly linked list for O(1).

---

# 7. Programming Connection

### Python — built-in structures map to these
```python
arr = [1, 2, 3]                 # dynamic array: O(1) index/append
d = {"a": 1}                    # hash table: O(1) get/put
s = {1, 2, 3}                   # hash set: O(1) membership
from collections import deque
q = deque()                     # queue/stack: O(1) both ends
q.append(1); q.popleft()        # FIFO;  q.append/q.pop() → LIFO stack
import heapq
h = []; heapq.heappush(h, 5); heapq.heappop(h)   # min-heap: O(log n)
```

### Implement core structures (interview staples)
```python
# Stack and Queue via list/deque
stack = []; stack.append(1); stack.pop()          # LIFO
from collections import deque
queue = deque(); queue.append(1); queue.popleft() # FIFO

# A simple hash map with chaining (understand the internals)
class HashMap:
    def __init__(self, cap=8): self.cap=cap; self.buckets=[[] for _ in range(cap)]
    def _idx(self, k): return hash(k) % self.cap
    def put(self, k, v):
        b = self.buckets[self._idx(k)]
        for i,(kk,_) in enumerate(b):
            if kk==k: b[i]=(k,v); return
        b.append((k,v))
    def get(self, k):
        for kk,v in self.buckets[self._idx(k)]:
            if kk==k: return v
        return None
m = HashMap(); m.put("x", 42); print(m.get("x"))  # 42
```

### Other languages — same structures, different names
```
   Python    dict / set / list      deque      heapq
   Java      HashMap / HashSet       ArrayList  ArrayDeque   PriorityQueue   TreeMap(balanced tree)
   JS        Map / Set / Object      Array                   (no built-in heap)
   Dart      Map / Set / List                                (SplayTreeMap = balanced tree)
```

> **Unifying idea:** every language ships these structures because they're fundamental. Knowing each one's Big-O (Module 16) and memory behavior (Module 7) lets you pick correctly — the single most impactful coding decision.

---

# 8. Memory Representation

The same 3 values stored three ways, showing the layout tradeoff (Module 7):
```
   ARRAY [10, 20, 30]  at 0x2000 (4-byte ints):
     0x2000: 10   0x2004: 20   0x2008: 30      → contiguous, index = base + i×4

   LINKED LIST 10→20→30 (scattered):
     0x5000: [10 | next=0x8800]
     0x8800: [20 | next=0x3100]
     0x3100: [30 | next=null]                   → pointers, cache-unfriendly

   HASH SET {10,20,30} (capacity 8):
     slot = value % 8:  10→2, 20→4, 30→6
     buckets: [_,_,10,_,20,_,30,_]              → direct slot, O(1) membership
```
> A **pointer/reference** in the linked list is just an address (Module 5, Module 13). The array's O(1) indexing *is* Module 5's indexed addressing. Data structures are these hardware concepts organized purposefully.

---

# 9. Common Misconceptions

**❌ "Linked lists are better than arrays because insertion is O(1)."**
✅ Only if you already hold the node *and* insert in the middle often. For most workloads (iteration, access), arrays win due to **cache locality** (Module 7). Insertion also requires *finding* the spot (O(n)) unless you have the node.

**❌ "Hash tables are always O(1)."**
✅ **Average** O(1); worst case O(n) if many keys collide (bad hash / high load factor). Ordering isn't preserved either.

**❌ "A binary search tree is always O(log n)."**
✅ Only if **balanced**. Inserting sorted data into a plain BST degenerates to O(n) (a linked list). Use self-balancing trees (AVL/red-black) or B-trees.

**❌ "A heap keeps everything sorted."**
✅ A heap only guarantees the **min/max at the root**; the rest is partially ordered. To get fully sorted output you must pop repeatedly (heapsort).

**❌ "Choosing a data structure is a minor detail."**
✅ It often determines whether your program is O(1) or O(n) per operation — the difference between scalable and unusable. It's a primary design decision.

**❌ "Python lists are linked lists."**
✅ Python `list` is a **dynamic array** (contiguous), not a linked list — hence O(1) indexing and cache-friendliness (Module 7).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Array vs linked list — tradeoffs?
2. What is a stack (LIFO) vs a queue (FIFO)? Give a use of each.
3. What is a hash table and why is lookup O(1)?

**Intermediate**
4. How does a hash table handle collisions? What is the load factor?
5. What's the difference between a BST and a balanced BST? Why does balance matter?
6. What is a heap and what is it used for?

**Advanced**
7. Why do databases use B-trees instead of binary search trees? (Modules 7, 10, 15.)
8. Implement an LRU cache with O(1) get/put. (Hash map + doubly linked list.)
9. When is an adjacency list better than an adjacency matrix?
10. Why can an array outperform a linked list for traversal despite equal Big-O? (Module 7.)
11. What is a trie good for and why?

---

# 11. Practice Questions

**Conceptual**
1. Give the operation each structure is fastest at: array, hash table, heap, balanced tree.
2. Why does a hash set beat a list for membership testing?

**Complexity**
3. State average complexity of get/insert for: dynamic array (end), hash map, balanced BST, heap.
4. What happens to BST operations if you insert already-sorted data?

**Selection**
5. Choose the best structure: (a) undo feature, (b) autocomplete, (c) task priority, (d) fast key lookup, (e) BFS frontier.

**Reasoning**
6. Why does a heap store as a contiguous array benefit from Module 7's cache behavior?
7. Explain why the database index (Module 15) is a B-tree, not a hash table, when range queries are needed.

**Prediction**
8. Membership test 1M times: list vs set — which, and what complexity each?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw an array and a linked list holding `[5,10,15]`; show memory addresses/pointers.
2. Insert `7,3,9,1` into an empty BST and draw the tree; is it balanced?
3. Trace hashing keys `12,22,32` into a table of size 10 (show collisions).
4. Draw a min-heap after inserting `5,3,8,1` and show its array form.

---

# 13. Programming Exercises (Python)

**1 — Implement a stack and queue, use them:**
```python
class Stack:
    def __init__(self): self.d = []
    def push(self, x): self.d.append(x)
    def pop(self): return self.d.pop()          # LIFO
class Queue:
    from collections import deque as _dq
    def __init__(self): self.d = __import__("collections").deque()
    def enqueue(self, x): self.d.append(x)
    def dequeue(self): return self.d.popleft()  # FIFO
```

**2 — Build an LRU cache (O(1) get/put) — classic interview:**
```python
from collections import OrderedDict
class LRUCache:
    def __init__(self, cap): self.cap = cap; self.d = OrderedDict()
    def get(self, k):
        if k not in self.d: return -1
        self.d.move_to_end(k)         # mark most-recently-used
        return self.d[k]
    def put(self, k, v):
        if k in self.d: self.d.move_to_end(k)
        self.d[k] = v
        if len(self.d) > self.cap:
            self.d.popitem(last=False)  # evict least-recently-used
c = LRUCache(2); c.put(1,1); c.put(2,2); c.get(1); c.put(3,3)  # evicts key 2
print(c.get(2))   # -1 (evicted)
```

**3 — Detect a cycle / find levels with BFS on a graph (ties to Module 16):**
```python
from collections import deque
def levels(graph, start):
    seen, q, out = {start}, deque([(start,0)]), {}
    while q:
        n, d = q.popleft(); out[n] = d
        for nb in graph.get(n, []):
            if nb not in seen: seen.add(nb); q.append((nb, d+1))
    return out
print(levels({'A':['B','C'],'B':['D'],'C':['D'],'D':[]}, 'A'))
```

**4 — Word autocomplete with a trie:**
```python
class Trie:
    def __init__(self): self.root = {}
    def insert(self, w):
        node = self.root
        for ch in w: node = node.setdefault(ch, {})
        node['$'] = True                     # end-of-word marker
    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node: return False
            node = node[ch]
        return True
t = Trie(); t.insert("cat"); t.insert("car")
print(t.starts_with("ca"), t.starts_with("do"))   # True False
```

---

# 14. Debugging Exercises

**1 — Using a list where a set belongs (accidental O(n²)):**
```python
seen = []
for x in data:
    if x not in seen:          # ❌ 'in list' is O(n) → overall O(n²)
        seen.append(x)
# ✅ use a set → O(1) membership → overall O(n)
seen = set()
for x in data:
    if x not in seen: seen.add(x)
```

**2 — Degenerate BST from sorted inserts:**
```python
# ❌ inserting 1,2,3,4,5 into a plain BST makes a linked list → O(n) ops
# ✅ use a balanced tree (or Python's sorted structures / bisect on a list)
```

**3 — Wrong end of a list as a queue (O(n) dequeue):**
```python
q = []
q.append(x)          # enqueue O(1)
q.pop(0)             # ❌ dequeue from front of a LIST is O(n) (shifts everything)
# ✅ use collections.deque → popleft() is O(1)
```

**4 — Mutating a structure while iterating:**
```python
for k in my_dict:          # ❌ changing size during iteration → RuntimeError
    if cond(k): del my_dict[k]
# ✅ iterate over a copy of the keys
for k in list(my_dict):
    if cond(k): del my_dict[k]
```

---

# 15. Summary

- A **data structure** organizes data so certain operations are fast; each is a **tradeoff** — choose by the operations your problem does most.
- **Contiguous (arrays)** give O(1) indexing and cache-friendliness (Module 7); **linked** structures give O(1) middle insert/delete but poor locality. Arrays usually win in practice.
- **Hash tables** give O(1) average lookup via a hash function + collision handling; no ordering, worst-case O(n).
- **Trees**: BSTs are O(log n) **only if balanced**; self-balancing trees (AVL/red-black) and **B-trees** (disk-friendly → database indexes, Module 15) guarantee it. **Heaps** give O(1) min/max + O(log n) updates (priority queues, Dijkstra). **Tries** enable prefix search.
- **Graphs** (adjacency list/matrix) model connections, traversed by BFS/DFS (Module 16).
- Composite structures (**LRU cache** = hash map + linked list, **union-find**, **B+tree**, **skip list**) power real systems.
- Every structure reduces to hardware concepts: array indexing = Module 5's indexed addressing; pointers = addresses; layout drives real speed via Module 7.

---

# 16. Key Takeaways

1. **The right data structure often *is* the solution** — it decides whether an operation is O(1) or O(n).
2. **Arrays beat linked lists in practice** for traversal because of cache locality (Module 7) — a top real-world truth.
3. **Hash table = O(1) average lookup; balanced/B-tree = O(log n) ordered + range queries** — know when each fits (the DB index choice, Module 15).
4. **A BST must stay balanced** to be O(log n); otherwise it degenerates.
5. **Data structures + algorithms are one skill** (Module 16) — and the heart of technical interviews.

---

# 17. Next Topic Connection

You now have the full toolkit: efficient algorithms (Module 16) and the structures that power them (here) — the same structures inside the databases, caches, and schedulers you've studied. It's time to **assemble everything** into real, large-scale systems: how do you design a service for millions of users, balancing latency, throughput, consistency, and cost?

Next: **Module 18 — System Design** — scalability, load balancing, caching, sharding, queues, and the design process. It integrates *every* prior module: hardware limits, OS concurrency, networking, databases, and the algorithms/structures you just mastered.

> **The through-line:** algorithms + data structures make code efficient → **now we combine all layers into scalable systems (System Design) → then Distributed Systems, Security, and Cloud.** The final, integrative layer begins. 🏗️

---

## Answers to Section 11
- **Q3:** dynamic array append O(1) amortized; hash map O(1) avg; balanced BST O(log n); heap insert O(log n).
- **Q4:** They degenerate into a linked list → operations become O(n); use a balanced tree.
- **Q5:** (a) stack; (b) trie; (c) heap; (d) hash map; (e) queue.
- **Q6:** A heap stored as a contiguous array (children at 2i+1/2i+2) has no pointer chasing → sequential-ish access exploits cache lines (Module 7).
- **Q7:** Hash tables can't do ordered/range queries ("all values between X and Y") — they scatter keys; a B-tree keeps keys sorted, enabling range scans and ordered traversal.
- **Q8:** A `set` — O(1) average membership vs O(n) for a list; over 1M checks the set is vastly faster.
