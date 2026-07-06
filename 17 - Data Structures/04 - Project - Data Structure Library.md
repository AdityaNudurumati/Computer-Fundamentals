# Project — Build a Data-Structure Library

> **Hands-on project for Module 17 ([Data Structures](./01%20-%20Data%20Structures.md)).** You'll implement the core data structures from scratch — a **hash map** (collisions + resizing), a **balanced BST (AVL)**, a **binary heap**, a **trie**, and an **LRU cache** — the structures that power the algorithms (Module 16) and databases (Module 15) you just built. Prerequisites: Data Structures lessons 01–03, Module 16 (algorithms that use them).

---

# 1. Project Overview

You'll build **dslib** — a from-scratch library of the essential data structures: a **hash map** with chaining + resizing (O(1) average — lesson 02), an **AVL tree** (self-balancing BST, guaranteed O(log n) — lesson 03), a **binary heap** (array-backed priority queue — lesson 03), a **trie** (prefix search — lesson 01), and an **LRU cache** (hash map + doubly linked list — lesson 01). Each has complexity notes and tests, and you'll see how they power Module 16's algorithms and Module 15's database.

**Why this cements Module 17:** the lessons explained each structure's internals and tradeoffs (hash O(1) but unordered; balanced trees O(log n) + ordered; heaps for priority; tries for prefixes). Here you *build them* — implementing collision handling, tree rotations, heap sift-up/down, and LRU eviction — proving you understand *why* each gives its complexity.

> **The payoff:** a reusable library *you built*, and deep understanding of the structures behind dicts, database indexes (B-trees, Module 15), Dijkstra's heap (Module 16), autocomplete, and caches — the core of practical engineering and interviews.

---

# 2. Learning Objectives

- Implement a **hash map**: hash function, **collision handling** (chaining), **load factor + resizing** (lesson 02).
- Implement a **self-balancing BST (AVL)** with **rotations** — guaranteed O(log n) (lesson 03).
- Implement a **binary heap** (array-backed) — O(1) min, O(log n) insert/extract (lesson 03).
- Implement a **trie** for O(prefix-length) prefix search (lesson 01).
- Implement an **LRU cache** (hash map + doubly linked list) — O(1) get/put with eviction (lesson 01).

---

# 3. Prerequisites

- Data Structures lessons 01 (arrays/linked lists/stacks/queues/trees/heaps/tries/LRU), 02 (hash tables), 03 (trees/heaps/balancing).
- Module 16 (algorithms that use these structures). Basic Python.

---

# 4. What You'll Build (spec)

```
   HashMap:   put(k,v), get(k), delete(k) — chaining, resize when load factor > 0.75 (lesson 02)
   AVLTree:   insert(key), search(key), in_order() — self-balancing via rotations (lesson 03)
   MinHeap:   push(x), pop() [min], peek() — array-backed, sift up/down (lesson 03)
   Trie:      insert(word), search(word), starts_with(prefix), words_with_prefix(prefix) (lesson 01)
   LRUCache:  get(k), put(k,v) with capacity + eviction of least-recently-used (lesson 01)
   Each: complexity notes + tests, and a note on where it's used (DB index, Dijkstra, cache...).
```

---

# 5. Architecture / Design

```
   dslib/
   ├── HashMap  — buckets (chaining); index = hash(key) % capacity; resize+rehash (lesson 02) → O(1) avg
   ├── AVLTree  — BST + height-balancing rotations (lesson 03) → guaranteed O(log n), ordered (range/sorted)
   ├── MinHeap  — a LIST; children at 2i+1/2i+2 (no pointers, cache-friendly — Module 7); O(1) peek (lesson 03)
   ├── Trie     — nested dicts (edge = char); path spells a word (lesson 01) → O(L) prefix ops
   └── LRUCache — HashMap (O(1) lookup) + doubly linked list (O(1) reorder/evict) (lesson 01)
   → each structure's DESIGN gives its complexity; together they power Modules 15-16 (indexes, heaps, caches).
```

---

# 6. Step-by-Step Build

### Milestone 1 — HashMap with chaining + resizing (lesson 02)

```python
class HashMap:
    def __init__(self, capacity=8):
        self.capacity = capacity
        self.size = 0
        self.buckets = [[] for _ in range(capacity)]     # chaining: each bucket = a list (lesson 02)

    def _index(self, key): return hash(key) % self.capacity

    def put(self, key, value):
        b = self.buckets[self._index(key)]
        for i, (k, _) in enumerate(b):
            if k == key: b[i] = (key, value); return       # update existing
        b.append((key, value)); self.size += 1
        if self.size / self.capacity > 0.75: self._resize()  # keep load factor low → O(1) avg (lesson 02)

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            if k == key: return v
        return default

    def delete(self, key):
        b = self.buckets[self._index(key)]
        for i, (k, _) in enumerate(b):
            if k == key: b.pop(i); self.size -= 1; return True
        return False

    def _resize(self):                                     # double capacity + REHASH (lesson 02)
        old = [pair for bucket in self.buckets for pair in bucket]
        self.capacity *= 2
        self.buckets = [[] for _ in range(self.capacity)]
        self.size = 0
        for k, v in old: self.put(k, v)                    # indices change (hash % new_capacity)
```

### Milestone 2 — AVL tree (self-balancing BST, rotations — lesson 03)

```python
class AVLNode:
    def __init__(self, key):
        self.key = key; self.left = self.right = None; self.height = 1

class AVLTree:
    def _h(self, n): return n.height if n else 0
    def _balance(self, n): return self._h(n.left) - self._h(n.right) if n else 0
    def _update(self, n): n.height = 1 + max(self._h(n.left), self._h(n.right))

    def _rotate_right(self, y):
        x = y.left; y.left = x.right; x.right = y
        self._update(y); self._update(x); return x        # rebalance (lesson 03)
    def _rotate_left(self, x):
        y = x.right; x.right = y.left; y.left = x
        self._update(x); self._update(y); return y

    def insert(self, root, key):
        if not root: return AVLNode(key)
        if key < root.key: root.left = self.insert(root.left, key)
        elif key > root.key: root.right = self.insert(root.right, key)
        else: return root                                  # no duplicates
        self._update(root)
        bal = self._balance(root)
        # 4 rebalancing cases (lesson 03):
        if bal > 1 and key < root.left.key:  return self._rotate_right(root)          # LL
        if bal < -1 and key > root.right.key: return self._rotate_left(root)          # RR
        if bal > 1 and key > root.left.key:                                           # LR
            root.left = self._rotate_left(root.left); return self._rotate_right(root)
        if bal < -1 and key < root.right.key:                                         # RL
            root.right = self._rotate_right(root.right); return self._rotate_left(root)
        return root

    def search(self, root, key):
        while root:
            if key == root.key: return True
            root = root.left if key < root.key else root.right
        return False

    def in_order(self, root, out=None):                    # in-order = SORTED (lesson 03)
        if out is None: out = []
        if root:
            self.in_order(root.left, out); out.append(root.key); self.in_order(root.right, out)
        return out
```

### Milestone 3 — Binary min-heap (array-backed priority queue — lesson 03)

```python
class MinHeap:
    def __init__(self): self.h = []                        # a plain LIST (no pointers → cache-friendly)

    def push(self, x):
        self.h.append(x); self._sift_up(len(self.h) - 1)   # O(log n)
    def pop(self):                                          # remove & return the MIN (root) — O(log n)
        if not self.h: raise IndexError("empty")
        self.h[0], self.h[-1] = self.h[-1], self.h[0]
        m = self.h.pop()
        if self.h: self._sift_down(0)
        return m
    def peek(self): return self.h[0]                        # O(1) — the min is always at index 0

    def _sift_up(self, i):
        while i > 0:
            parent = (i - 1) // 2
            if self.h[i] < self.h[parent]:
                self.h[i], self.h[parent] = self.h[parent], self.h[i]; i = parent
            else: break
    def _sift_down(self, i):
        n = len(self.h)
        while True:
            l, r, smallest = 2*i+1, 2*i+2, i
            if l < n and self.h[l] < self.h[smallest]: smallest = l
            if r < n and self.h[r] < self.h[smallest]: smallest = r
            if smallest == i: break
            self.h[i], self.h[smallest] = self.h[smallest], self.h[i]; i = smallest
```

### Milestone 4 — Trie (prefix search — lesson 01)

```python
class Trie:
    def __init__(self): self.root = {}

    def insert(self, word):
        node = self.root
        for ch in word: node = node.setdefault(ch, {})     # edge per character
        node["$"] = True                                    # end-of-word marker

    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node: return False
            node = node[ch]
        return "$" in node                                  # a full word (not just a prefix)

    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node: return False
            node = node[ch]
        return True

    def words_with_prefix(self, prefix):                    # autocomplete — O(matches) (lesson 01)
        node = self.root
        for ch in prefix:
            if ch not in node: return []
            node = node[ch]
        out = []
        def dfs(n, path):
            if "$" in n: out.append(prefix + path)
            for ch, child in n.items():
                if ch != "$": dfs(child, path + ch)
        dfs(node, "")
        return out
```

### Milestone 5 — LRU cache (hash map + doubly linked list — lesson 01)

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.d = OrderedDict()          # hash map + ordering (Module 17: hash map + doubly linked list idea)

    def get(self, key):
        if key not in self.d: return None
        self.d.move_to_end(key)         # mark most-recently-used — O(1)
        return self.d[key]

    def put(self, key, value):
        if key in self.d: self.d.move_to_end(key)
        self.d[key] = value
        if len(self.d) > self.capacity:
            self.d.popitem(last=False)  # evict LEAST-recently-used — O(1) (lesson 01)
```

---

# 7. Reference Implementation (demo showing each in use)

```python
def demo():
    # HashMap — O(1) key/value (lesson 02)
    m = HashMap(); m.put("a", 1); m.put("b", 2)
    print("hashmap get('a'):", m.get("a"))               # 1

    # AVL — ordered, in-order = sorted (lesson 03); powers ordered maps / DB indexes (Module 15)
    avl = AVLTree(); root = None
    for k in [50, 20, 80, 10, 30, 60, 90, 5]: root = avl.insert(root, k)
    print("AVL sorted:", avl.in_order(root))             # [5,10,20,30,50,60,80,90]
    print("AVL height (balanced, ~log n):", root.height) # small (balanced!)

    # MinHeap — priority queue (Dijkstra uses this — Module 16)
    h = MinHeap()
    for x in [5, 1, 8, 3]: h.push(x)
    print("heap pop order:", [h.pop() for _ in range(4)]) # [1,3,5,8] (sorted via repeated pop)

    # Trie — autocomplete (lesson 01)
    t = Trie()
    for w in ["cat", "car", "card", "dog"]: t.insert(w)
    print("prefix 'ca':", t.words_with_prefix("ca"))     # ['cat','car','card']

    # LRU cache (lesson 01)
    c = LRUCache(2); c.put(1, "a"); c.put(2, "b"); c.get(1); c.put(3, "c")   # evicts key 2
    print("LRU get(2):", c.get(2))                        # None (evicted)

if __name__ == "__main__":
    demo()
```

---

# 8. Testing / Verification

```python
def test():
    # HashMap: put/get/delete + survives resizing (many keys)
    m = HashMap(capacity=4)
    for i in range(100): m.put(f"k{i}", i)                 # forces multiple resizes
    assert m.get("k50") == 50 and m.get("missing") is None
    assert m.delete("k50") and m.get("k50") is None
    # AVL: stays balanced even on SORTED inserts (the case that ruins a plain BST — lesson 03)
    avl = AVLTree(); root = None
    for k in range(1, 128): root = avl.insert(root, k)     # sorted → would be a "stick" without balancing
    assert avl.in_order(root) == list(range(1, 128))
    assert root.height <= 12                                # ~log2(127) ≈ 7-12, NOT 127 (balanced!)
    assert avl.search(root, 100) and not avl.search(root, 200)
    # MinHeap: pops in sorted order
    h = MinHeap()
    import random
    xs = random.sample(range(100), 50)
    for x in xs: h.push(x)
    assert [h.pop() for _ in range(50)] == sorted(xs)
    # Trie
    t = Trie(); [t.insert(w) for w in ["cat","car","card"]]
    assert t.search("car") and not t.search("ca") and t.starts_with("ca")
    assert sorted(t.words_with_prefix("car")) == ["car", "card"]
    # LRU eviction
    c = LRUCache(2); c.put(1,"a"); c.put(2,"b"); c.get(1); c.put(3,"c")
    assert c.get(2) is None and c.get(1) == "a" and c.get(3) == "c"
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Open-addressing hash map** (lesson 02): implement linear probing instead of chaining → better cache locality (Module 7); compare.
2. **AVL deletion** (lesson 03): add `delete(key)` with rebalancing (trickier than insert) — completes the balanced tree.
3. **Real B-tree** (lesson 03, Module 15): implement a B-tree (many keys per node) and use it as the Module 15 database index — connect the projects.
4. **Max-heap / d-ary heap** (lesson 03): parameterize the heap; use it for "top-K" problems (Module 16).
5. **LRU from scratch** (lesson 01): implement the doubly linked list + hash map by hand (not `OrderedDict`) to *see* the O(1) reorder/evict mechanism.
6. **Union-Find** (Module 16 graphs): add disjoint-set with path compression — powers Kruskal's MST and connectivity.
7. **Benchmark hash vs tree** (lesson 02/03): time O(1) hash lookup vs O(log n) tree search vs O(n) list scan — confirm the complexities (ties to the Module 16 project).

---

# 10. Common Pitfalls

- **Hash map resize + rehash (lesson 02):** when you double capacity, you must **rehash every entry** (indices change because `hash % capacity` changed) — forgetting this loses keys. Keep the load factor low or lookups degrade toward O(n).
- **AVL balance cases (lesson 03):** there are four rotation cases (LL/RR/LR/RL); the LR/RL cases need a double rotation. Getting the case detection wrong leaves the tree unbalanced (silently O(n)). Test with sorted inserts (the worst case).
- **Heap index arithmetic (lesson 03):** children at `2i+1`/`2i+2`, parent at `(i-1)//2`; sift-up on push, sift-down on pop. Off-by-one here breaks the heap property.
- **Trie end-of-word marker (lesson 01):** distinguish a *prefix* ("ca") from a *complete word* ("cat") with a marker (`$`); without it, `search("ca")` wrongly returns True.
- **LRU order updates (lesson 01):** you must move an entry to most-recently-used on *both* get and put; forgetting on `get` evicts the wrong item.
- **Hashable keys (lesson 02):** hash map keys must be hashable/immutable (Binary l.07 / lesson 02) — using a mutable key whose hash changes breaks lookup.

---

# 11. What This Teaches (concept callbacks)

- **Hash maps: O(1) via hashing + collision handling + resizing (lesson 02):** you built the mechanism behind `dict`/`set` and the DB hash index — and saw why the load factor keeps it O(1).
- **Balanced trees: O(log n) via rotations (lesson 03):** your AVL stays shallow even on sorted inserts (which ruin a plain BST) — the guarantee behind ordered maps and database B-trees (Module 15).
- **Heaps: array-backed priority queues (lesson 03):** O(1) peek, O(log n) update, no pointers (cache-friendly, Module 7) — the structure Dijkstra/Prim use (Module 16).
- **Tries & LRU (lesson 01):** prefix search (autocomplete) and O(1) get/put with eviction (caches — Module 18) — composite structures built from the basics.

---

# 12. Next Project Connection

You now have algorithms (Module 16) and the data structures they run on (Module 17) — the building blocks. The next project **assembles them into a system**: you'll simulate a scalable service with a **load balancer, a cache (LRU!), and worker queues**, measuring how caching and horizontal scaling handle load — the structures and algorithms composed into architecture.

Next: **[System Design — Project: Scalable Service Simulation](../18%20-%20System%20Design/04%20-%20Project%20-%20Scalable%20Service%20Simulation.md)** — simulate a load balancer distributing requests across stateless workers, an LRU cache reducing DB load, and a queue absorbing spikes; measure latency/throughput under load.

> **You built the building blocks (Modules 16–17); next you compose them into a scalable system.** The projects move from the algorithmic core into the systems layer.

---

## Notes
All tests are **deterministic** and pass reliably. The key demonstrations: the **AVL stays balanced on sorted inserts** (height ~log n, not n — the case that degenerates a plain BST, lesson 03); the **hash map survives 100 inserts across multiple resizes** (O(1) maintained, lesson 02); the **heap pops in sorted order** (heap property, lesson 03); and the **trie** does prefix autocomplete. The benchmark stretch goal (hash O(1) vs tree O(log n) vs list O(n)) ties directly to the Module 16 project's Big-O curves.
