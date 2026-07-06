# Data Structures (Module 17)

Organizing data so operations are fast — the right structure often *is* the solution. Study together with [Algorithms](../16%20-%20Algorithms/) (Module 16).

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Data Structures](./01%20-%20Data%20Structures.md) | Arrays vs linked lists (locality), stacks/queues, hash tables (why O(1)), trees (BST, balanced, B-tree), heaps, tries, graphs, and composite structures (LRU cache, union-find) |
| 02 | [Hash Tables in Depth](./02%20-%20Hash%20Tables%20in%20Depth.md) | Hash functions, collisions (chaining vs open addressing), load factor & resizing, why O(1) average and O(n) worst case, hashable/immutable keys, and when NOT to use a hash table |
| 03 | [Trees, Heaps & Balancing](./03%20-%20Trees%20Heaps%20and%20Balancing.md) | BSTs & why balance matters (AVL/red-black rotations), B-trees (DB indexes), array-backed heaps (priority queues/Dijkstra), tries, traversals, and choosing ordered vs unordered structures |
| 04 | 🛠️ [Project — Data-Structure Library](./04%20-%20Project%20-%20Data%20Structure%20Library.md) | **Build it:** from scratch — a hash map (chaining + resizing), an AVL tree (self-balancing), a binary heap, a trie (autocomplete), and an LRU cache, with complexity notes and tests |

## Where this sits in the roadmap

```
   Algorithms (done)
   →  MODULE 17: Data Structures   ← you are here (completes the efficiency pair)
      MODULE 18: System Design ...
```

> **The one idea to carry forward:** *The right data structure decides whether an operation is O(1) or O(n).* Arrays beat linked lists in practice (cache locality, Module 7); hash tables give O(1) lookup, balanced/B-trees give O(log n) ordered + range queries (the DB index choice, Module 15). Every structure reduces to hardware concepts — indexing is addressing, pointers are addresses.
