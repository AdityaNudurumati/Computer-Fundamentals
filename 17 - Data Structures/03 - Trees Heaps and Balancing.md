# Trees, Heaps & Balancing — Ordered and Hierarchical Structures

> **Deep-dive 03 of Module 17 ([Data Structures](./01%20-%20Data%20Structures.md)).** Lesson 01 introduced trees/heaps; lesson 02 covered hash tables (unordered O(1)). Here we go deep on the *ordered* and *hierarchical* structures — BSTs, balancing, B-trees, heaps, and tries. Prerequisites: Module 17 lessons 01–02, Module 16 (Big-O, graph/DP), Module 15 (B-tree indexes), Module 7 (locality).

---

# 1. Definition

### What are trees and heaps?

- A **tree** is a hierarchical structure of **nodes** where each node has children, with exactly one **root** and no cycles. A **binary search tree (BST)** orders nodes so that for every node, everything in its left subtree is smaller and everything in its right is larger — enabling O(log n) search *if balanced*.
- A **heap** is a tree (stored compactly in an array) that keeps the min (or max) element instantly accessible at the root — the basis of **priority queues**.

> **Recall (lesson 01):** BSTs are O(log n) *only if balanced*; self-balancing trees (AVL/red-black) guarantee it; **B-trees** are the disk-friendly variant behind database indexes (Module 15); heaps give O(1) min/max + O(log n) updates (used by Dijkstra — Module 16); **tries** enable prefix search. This lesson opens all of them.

> **New words:**
> - **Balanced tree:** a tree kept shallow (height ~log n) so operations stay O(log n).
> - **Rotation:** a local restructuring operation that rebalances a tree.
> - **Heap property:** every parent ≤ (min-heap) or ≥ (max-heap) its children.
> - **Trie:** a tree where paths spell strings (prefix tree).

### Why do these exist? Why not just use hash tables (lesson 02)?

Hash tables give O(1) lookup but have **no ordering** — they can't answer "the smallest key," "keys between X and Y," or "iterate in sorted order" (lesson 02). Trees and heaps fill exactly those gaps:
```
   Need SORTED order / RANGE queries / predecessor-successor → balanced BST / B-tree.
   Need repeated MIN/MAX (priority) → heap (priority queue).
   Need PREFIX search (autocomplete) → trie.
   Need GUARANTEED O(log n) worst case (not O(n) like a hash's worst case, lesson 02) → balanced tree.
```
These are the **ordered/hierarchical** complement to the hash table's **unordered O(1)** — together the two pillars of practical data structures.

> **Why a Software Engineer needs this:** balanced trees and B-trees power database indexes (Module 15), sorted maps (`TreeMap`, `std::map`), and range queries; heaps power schedulers, Dijkstra (Module 16), and "top-K" problems; tries power autocomplete and routing. Knowing when ordering/priority/prefix matters — and the O(log n) guarantee — is core structure-selection skill (and a heavy interview topic).

---

# 2. Real-world Analogy

### Trees: the "20 questions / guess the number" analogy

A **balanced BST** search is like the game "guess my number 1–1000": each guess (node) halves the remaining range ("higher or lower?"). You find it in ~10 questions (log₂ 1000), not 1000. That's O(log n) — *if* the questions keep halving. But if you always guess sequentially (1, 2, 3…) — an **unbalanced** tree — it degrades to 1000 questions (O(n)). **Balancing** keeps the "halving" property so every search stays fast.

### Heaps: the "hospital triage board" analogy

A **heap/priority queue** is like an ER triage board that always surfaces the **most urgent patient** at the top, instantly (O(1) peek). Adding a new patient or removing the top re-sorts just enough to keep the most-urgent on top (O(log n)) — it doesn't fully sort everyone (that would be wasteful). You always know *who's next* without scanning the whole waiting room.

### Tries: the "phone contacts autocomplete" analogy

A **trie** is like typing "Ad" in your contacts and instantly seeing "Aditya, Adam, Aditi" — the phone walks a tree where each letter is a branch, so all names sharing the "Ad" prefix are down one path. Prefix search is just following the letters.

---

# 3. Internal Working

### Binary search tree (BST) and why balance is everything

```
   BST invariant: for each node, left subtree < node < right subtree.
   Search/insert/delete: compare, go left or right → O(height).
              8
            /   \          Search 6: 6<8 left → 6>3 right → found. Height ~log n if balanced.
          3      10
         / \       \
        1   6       14
   THE CATCH: insert SORTED data (1,2,3,4,5) into a plain BST → it degenerates into a LINKED LIST
   (each node only has a right child) → height n → operations become O(n)! (Lesson 01.)
   → So we need SELF-BALANCING trees to guarantee O(log n).
```

### Self-balancing trees: AVL & red-black (rotations)

```
   These keep height ~log n via ROTATIONS (local restructuring) after inserts/deletes:
   • AVL tree: strictly balanced (heights of subtrees differ by ≤1) → faster lookups, more rotations.
   • RED-BLACK tree: loosely balanced (color rules) → fewer rotations, slightly taller → great for
     frequent inserts/deletes. Used by Java TreeMap, C++ std::map, Linux kernel schedulers.
   → Guarantee O(log n) worst case for search/insert/delete AND keep keys SORTED (range queries!).
```

### B-trees & B+trees (the disk-friendly generalization — Module 15)

```
   A B-tree generalizes a BST: each node holds MANY keys and has MANY children (not just 2), so the
   tree is SHALLOW and WIDE. Each node = one DISK PAGE (Module 10) → a lookup is only 3-4 page reads
   even for billions of keys (vs a binary tree's ~30 levels). (Module 15 lesson 02 covered this.)
   → This is WHY databases and file systems (Module 10 inodes) use B-tree-family structures: they
     match the disk-block/memory-wall reality (Modules 7, 10). Ordered + range-capable + shallow.
```

### Heaps: array-backed priority queues

```
   A binary heap is a COMPLETE binary tree stored in a plain ARRAY (no pointers!):
   for index i:  children at 2i+1 and 2i+2 ; parent at (i-1)//2.
   HEAP PROPERTY: parent ≤ children (min-heap) → the MIN is always at index 0 (root).
   Operations: peek min = O(1) ; insert = O(log n) (bubble UP) ; remove min = O(log n) (sift DOWN).
   → Array storage = great cache locality (Module 7, no pointer chasing). Powers priority queues,
     Dijkstra/Prim (Module 16), schedulers, and "top-K" problems.
```

### Tries (prefix trees)

```
   Each edge is a character; a path from the root spells a string; a marker flags word-ends.
   Insert/lookup a word of length L = O(L) (independent of how many words are stored).
   Great for: autocomplete, spell-check, prefix matching, IP routing, dictionaries.
   Space cost: many nodes for many distinct prefixes (can be optimized with compressed tries).
```

---

# 4. Step-by-Step Explanation

### Step 1 — BST operations and the degeneration problem

```python
# Insert 8,3,10,1,6,14 → a nice balanced BST (height ~log n). Search 6 → O(log n).
# But insert 1,2,3,4,5 (sorted) → a right-leaning "stick" (height n) → search 5 → O(n)!
# → A plain BST's performance depends entirely on insertion order. Balanced trees fix this.
```

### Step 2 — Balancing via rotation (the core mechanism)

```
   After inserting into an AVL tree, if a node becomes unbalanced (subtree heights differ by >1),
   perform a ROTATION to restore balance:
         3                    (rotate left)          3
          \                   around 3          →   / \
           5      unbalanced (right-heavy)         (rebalanced, height reduced)
            \
             7
   → Rotations are O(1) local pointer changes; a few per insert keep the whole tree ~log n tall.
```

### Step 3 — The heap: insert and extract-min

```
   INSERT x: put x at the end of the array → BUBBLE UP (swap with parent while smaller) → O(log n).
   EXTRACT-MIN: take root (the min), move the last element to the root → SIFT DOWN (swap with the
        smaller child while larger) → O(log n). Peek min (root) = O(1).
   → HEAPSORT: insert all n, then extract-min n times → sorted output in O(n log n) (Module 16).
```

### Step 4 — Choosing the ordered structure (vs hash table — lesson 02)

```
   Need                                   → Use
   ────────────────────────────────────────────────────────────────
   O(1) unordered lookup                  → HASH TABLE (lesson 02)
   sorted order + range queries           → balanced BST (AVL/red-black) / B-tree
   guaranteed O(log n) worst case         → balanced BST (hash's worst case is O(n), lesson 02)
   repeated min/max (priority)            → HEAP (priority queue)
   disk-backed ordered index (billions)   → B+tree (Module 15)
   prefix search / autocomplete           → TRIE
   → Trees/heaps = ordered/priority/hierarchical; hash tables = unordered fast lookup. Complementary.
```

### Step 5 — Traversals (getting data out of a tree)

```
   IN-ORDER (left, node, right): visits a BST's keys in SORTED order → the natural "list all sorted".
   PRE-ORDER (node, left, right): copy/serialize a tree; prefix expression.
   POST-ORDER (left, right, node): delete a tree; evaluate an expression tree (compilers, Module 11).
   LEVEL-ORDER (BFS, a queue): visit level by level (Module 16's BFS on a tree).
   → In-order traversal of a BST is why balanced trees give "sorted iteration" for free.
```

### Step 6 — Advanced/related structures

```
   B+tree: all data in linked leaves → efficient RANGE SCANS (walk the leaf links) — DB indexes (Module 15).
   TRIE / compressed trie (radix tree): prefix search; used in routing tables and autocomplete.
   SEGMENT TREE / FENWICK (BIT): range-sum/range-min queries with updates in O(log n) (competitive/analytics).
   HEAP variants: binary (common), d-ary, Fibonacci heap (better amortized for Dijkstra in theory).
   → Pick the specialized structure when the access pattern demands it (range, prefix, priority).
```

---

# 5. Visual Diagrams

### Balanced vs degenerate BST

```
   BALANCED (height ~log n):      DEGENERATE (sorted inserts → height n):
          8                        1
        /   \                       \
       3     10                      2
      / \      \                      \
     1   6      14                     3  ...  → O(n) search (a linked list!)
   Search 6: ~3 steps (log n)         Search n: n steps (O(n))
   → Self-balancing (AVL/red-black) rotations keep it balanced → guaranteed O(log n).
```

### Heap as an array (no pointers → cache-friendly, Module 7)

```
   Tree:       1
             /   \
            3     5
           / \
          4   8
   Array: [1, 3, 5, 4, 8]   children of index i at 2i+1, 2i+2 ; parent at (i-1)//2
   → root (index 0) is always the min → O(1) peek ; insert/extract = O(log n) (bubble/sift).
```

### Trie (prefix tree)

```
        (root)
        /    \
       c      d
       |      |
       a      o
      / \     |
     t*  r*   g*         "cat","car","dog" share prefixes; * = word end. Lookup "ca..." = follow edges.
```

---

# 6. Examples

**Database index (Module 15):** a B+tree keeps keys sorted so `WHERE age BETWEEN 20 AND 30` scans a leaf range — impossible with a hash index (lesson 02). Shallow/wide → few disk reads (Module 15 lesson 02).

**Dijkstra's priority queue (Module 16):** the "closest unvisited node" is repeatedly extracted from a **min-heap** in O(log n) — the heap is what makes Dijkstra efficient (Module 16 lesson 03).

**Sorted map / range query:** `TreeMap` (Java) / `std::map` (C++) are red-black trees → sorted iteration and `floor/ceiling/range` queries that a hash map can't do (Step 4).

**Autocomplete:** typing a prefix walks a **trie** to list all completions in O(prefix length) — search engines and IDEs use this (Step: tries).

**Top-K:** "10 largest of a stream of a million" uses a size-10 **min-heap** — O(n log k), far better than sorting everything O(n log n).

---

# 7. Programming Connection

### Heaps (priority queues) in Python
```python
import heapq
h = []
heapq.heappush(h, 5); heapq.heappush(h, 1); heapq.heappush(h, 3)
print(heapq.heappop(h))     # 1 (min) — O(log n); peek = h[0] (O(1))
# Top-K largest with a size-k min-heap:
def top_k(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k: heapq.heappop(h)   # keep only the k largest
    return sorted(h, reverse=True)
print(top_k([5,1,9,3,7,2], 3))            # [9,7,5]
```

### Sorted structures (balanced trees) across languages
```
   Python: no built-in balanced tree; use `sortedcontainers.SortedDict/SortedList`, or `bisect` on a
           sorted list for O(log n) search (insert is O(n) on a list, though).
   Java:   TreeMap / TreeSet (red-black tree) → sorted, range queries (floorKey, ceilingKey, subMap).
   C++:    std::map / std::set (red-black tree). std::priority_queue (heap).
   → Reach for these when you need ORDER/RANGE (vs a hash map for unordered O(1), lesson 02).
```

### Build a BST + in-order traversal (sorted output — Step 5)
```python
class Node:
    def __init__(self, key): self.key=key; self.left=self.right=None
def insert(root, key):
    if root is None: return Node(key)
    if key < root.key: root.left = insert(root.left, key)
    else: root.right = insert(root.right, key)
    return root
def inorder(root, out):
    if root:
        inorder(root.left, out); out.append(root.key); inorder(root.right, out)
    return out
r = None
for k in [8,3,10,1,6,14]: r = insert(r, k)
print(inorder(r, []))   # [1,3,6,8,10,14] — sorted! (in-order traversal of a BST)
```

### Build a trie (autocomplete — Section 3)
```python
class Trie:
    def __init__(self): self.root = {}
    def insert(self, w):
        node = self.root
        for ch in w: node = node.setdefault(ch, {})
        node['$'] = True                       # word-end marker
    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node: return False
            node = node[ch]
        return True
t = Trie(); t.insert("cat"); t.insert("car")
print(t.starts_with("ca"), t.starts_with("do"))   # True False
```

> **Unifying idea:** trees and heaps provide **ordering, range queries, guaranteed O(log n), priority, and prefix search** — everything hash tables (lesson 02) can't. Balanced BSTs/B-trees keep data sorted and shallow (Module 15's indexes); heaps surface min/max instantly (Dijkstra — Module 16); tries walk prefixes. Choose by access pattern.

---

# 8. Memory Representation

Three ordered/hierarchical structures in memory:
```
   BALANCED BST (pointer-based):
     node{key, left→, right→} scattered on the heap → O(log n) search, but pointer-chasing (Module 7).

   HEAP (array-based — cache-friendly, Module 7):
     [1, 3, 5, 4, 8]  ← contiguous; children/parent by index arithmetic (2i+1, 2i+2, (i-1)//2)
     no pointers → good locality; root = min.

   B+TREE (disk pages — Module 15/10):
     each node = one ~8KB page holding MANY keys → 3-4 page reads for billions of entries.
   → array-backed heaps have the best locality; pointer BSTs are flexible but chase pointers; B-trees
     are tuned for disk blocks. (Module 7 locality shapes which is fast in practice — lesson 01.)
```

---

# 9. Common Misconceptions

**❌ "A binary search tree is always O(log n)."**
✅ Only if **balanced**. Inserting sorted data into a plain BST degenerates it into a linked list → O(n) (Section 3, lesson 01). Use self-balancing trees (AVL/red-black) or B-trees for the guarantee.

**❌ "A heap keeps everything sorted."**
✅ A heap only guarantees the **min/max at the root**; the rest is partially ordered (Section 3). To get fully sorted output you must extract repeatedly (heapsort). It's for *priority*, not sorted iteration.

**❌ "Databases use plain binary search trees for indexes."**
✅ They use **B-trees/B+trees** — wide and shallow to match disk pages (Module 15 lesson 02) → 3-4 page reads vs a binary tree's ~30 levels. A binary tree would be far too tall for disk.

**❌ "Trees are always better than hash tables (or vice versa)."**
✅ They're **complementary**: hash tables give unordered O(1) (lesson 02); trees give **ordered O(log n)** with ranges and guaranteed worst case. Choose by whether you need ordering/ranges/priority (Step 4).

**❌ "A heap needs pointers like a tree."**
✅ A binary heap is stored in a **contiguous array** (children/parent by index math) → no pointers → excellent cache locality (Module 7). This is a key efficiency advantage.

**❌ "In-order traversal works on any tree."**
✅ In-order gives **sorted** output specifically for a **BST** (left < node < right). On a general tree it's just a traversal order, not sorted (Step 5).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a BST and what's its ordering invariant?
2. Why is a heap good for priority queues? (O(1) min, O(log n) update.)
3. What's a trie good for?

**Intermediate**
4. Why does a plain BST degenerate, and how do balanced trees fix it? (Rotations.)
5. How is a heap stored in an array (index arithmetic)?
6. When would you use a tree over a hash table? (Ordering/range/worst-case — lesson 02.)

**Advanced**
7. Why do databases use B-trees instead of binary search trees? (Modules 7, 10, 15.)
8. AVL vs red-black — the tradeoff (strict vs loose balance).
9. How does Dijkstra use a heap, and what's the complexity? (Module 16.)
10. How does in-order traversal yield sorted output, and what are the other traversals used for? (Module 11.)

---

# 11. Practice Questions

**Conceptual**
1. Explain why balance is essential for a BST's O(log n) guarantee.
2. How do trees/heaps complement hash tables (lesson 02)?

**Reasoning**
3. You insert already-sorted data into a BST and searches are O(n). What happened and the fix?
4. You need the 100 largest items from a 10M stream. Which structure and complexity? *(size-100 min-heap, O(n log k))*

**Selection**
5. Choose the structure: (a) sorted iteration, (b) O(1) membership, (c) repeated min extraction, (d) autocomplete, (e) range query on billions of disk rows.

**Trace**
6. Insert 5,3,8,1 into a min-heap (array form) and show the array after each insert.

**Complexity**
7. Search/insert in a balanced BST vs a degenerate one? *(O(log n) vs O(n))*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Insert 7,3,9,1,5 into a BST; draw it; is it balanced? Do an in-order traversal (should be sorted).
2. Draw a min-heap after inserting 5,3,8,1 and give its array form.
3. Explain, via rotation, how a right-leaning "stick" gets rebalanced.
4. Choose tree vs heap vs hash vs trie for four scenarios and justify.

---

# 13. Programming Exercises (Python)

**1 — Min-heap operations (Section 7) + heapsort:**
```python
import heapq
def heapsort(nums):
    h = list(nums); heapq.heapify(h)          # O(n) build
    return [heapq.heappop(h) for _ in range(len(h))]   # extract-min n times → sorted
print(heapsort([5,1,9,3,7]))   # [1,3,5,7,9]  (O(n log n))
```

**2 — BST with search + sorted traversal (Section 7):**
```python
# (Use the Node/insert/inorder from Section 7)
def search(root, key):
    while root:
        if key == root.key: return True
        root = root.left if key < root.key else root.right
    return False
r = None
for k in [8,3,10,1,6,14]: r = insert(r, k)
print(search(r, 6), search(r, 7))   # True False
print(inorder(r, []))               # [1,3,6,8,10,14] sorted
```

**3 — Trie autocomplete (list all words with a prefix):**
```python
class Trie:
    def __init__(self): self.root = {}
    def insert(self, w):
        n = self.root
        for c in w: n = n.setdefault(c, {})
        n['$'] = True
    def with_prefix(self, prefix):
        n = self.root
        for c in prefix:
            if c not in n: return []
            n = n[c]
        out = []
        def dfs(node, path):
            if '$' in node: out.append(prefix + path)
            for c, child in node.items():
                if c != '$': dfs(child, path + c)
        dfs(n, "")
        return out
t = Trie()
for w in ["cat","car","card","dog"]: t.insert(w)
print(t.with_prefix("ca"))   # ['cat','car','card']
```

---

# 14. Debugging Exercises (conceptual)

**1 — Degenerate BST from sorted inserts:**
```python
# ❌ inserting 1,2,3,...,n into a plain BST → a linked list → O(n) ops (lesson 01)
# ✅ use a self-balancing tree (AVL/red-black) or a B-tree, or shuffle inserts (Section 3)
```

**2 — Using a heap expecting sorted iteration:**
```python
import heapq
h = [5,1,3]; heapq.heapify(h)
print(list(h))   # ❌ NOT sorted — heap only guarantees h[0] is the min
# ✅ pop repeatedly for sorted order (heapsort), or use a sorted structure
```

**3 — Choosing a hash map when you need range/order:**
```python
# ❌ using a dict then trying to get "keys between 10 and 20" → must scan all keys (O(n))
# ✅ use a balanced tree / sorted structure (SortedDict, TreeMap) for range queries (lesson 02/Step 4)
```

---

# 15. Summary

- **Trees and heaps** provide what hash tables (lesson 02) can't: **ordering, range queries, guaranteed O(log n), priority, and prefix search**.
- A **BST** is O(log n) *only if balanced*; sorted inserts degenerate a plain BST to O(n). **Self-balancing trees** (AVL/red-black) use **rotations** to guarantee O(log n) and keep keys sorted (range queries, in-order = sorted). **B-trees/B+trees** generalize BSTs to be wide/shallow for disk (Module 15's indexes; Modules 7, 10).
- A **heap** (array-backed, cache-friendly — Module 7) gives O(1) min/max and O(log n) insert/extract — the **priority queue** behind Dijkstra/Prim (Module 16), schedulers, and top-K.
- **Tries** enable O(prefix-length) prefix search (autocomplete, routing). **Traversals**: in-order (sorted, BST), pre/post-order (copy/evaluate — Module 11), level-order (BFS — Module 16).
- Choose by access pattern: **hash table** (unordered O(1)), **balanced tree/B-tree** (ordered/range/worst-case), **heap** (priority), **trie** (prefix).

---

# 16. Key Takeaways

1. **A BST must stay balanced** to be O(log n) — self-balancing trees (rotations) guarantee it; sorted inserts otherwise degenerate it to O(n).
2. **Trees/heaps are the ordered/priority complement to hash tables** — pick trees for order/range/guaranteed-log-n, heaps for min/max priority, hash tables for unordered O(1) (lesson 02).
3. **B-trees power database indexes** (wide/shallow for disk — Modules 15, 10, 7).
4. **Heaps are array-backed** (index arithmetic, no pointers) → cache-friendly (Module 7); they give priority, not sorted iteration.
5. **In-order traversal of a BST is sorted**; tries give prefix search — match the structure to the access pattern.

---

# 17. Next Deep-Dive Connection

🎉 **Module 17 is now deep — and the entire algorithmic core (Modules 16–17) has deep-dives.** You have the full toolkit: algorithms (DP, graphs) and the structures they run on (hash tables, trees, heaps, tries) — the same structures inside databases (B-trees, Module 15), OS schedulers (heaps), and compilers (symbol tables, Module 11).

Now everything comes together into **building real, large-scale systems**. The remaining deep-dives climb into the systems layer.

Next: **Module 18 — [System Design](../18%20-%20System%20Design/)** deep-dives (caching & scaling patterns; case studies like URL shortener, feed, chat), where these data structures, algorithms, databases, and networking combine into scalable architectures.

> **Data structures (Module 17) + algorithms (Module 16) are the building blocks; System Design (Module 18) assembles them — with databases, caching, and networking — into systems that serve millions.** The Application/algorithmic-core deep-dives are complete; the systems layer begins.

---

## Answers to Section 11
- **Q3:** Sorted inserts made the BST **degenerate into a linked list** (each node only a right child) → height n → O(n). Fix: a self-balancing tree (AVL/red-black), a B-tree, or randomize/shuffle insertion order (Section 3).
- **Q4:** A **size-100 min-heap**: push each item, pop the min whenever size exceeds 100, keeping the 100 largest → **O(n log k)** (k=100) — far better than sorting all 10M (O(n log n)).
- **Q5:** (a) balanced BST (in-order = sorted); (b) hash table/set (lesson 02); (c) heap; (d) trie; (e) B+tree (disk-backed range — Module 15).
- **Q6:** insert 5 → [5]; insert 3 → [3,5] (3 bubbles above 5); insert 8 → [3,5,8]; insert 1 → [1,3,8,5] (1 bubbles to root).
- **Q7:** Balanced BST: **O(log n)**; degenerate (unbalanced) BST: **O(n)**.
