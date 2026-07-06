# Project — Build an Algorithm Benchmark/Visualizer Suite

> **Hands-on project for Module 16 ([Algorithms](./01%20-%20Algorithms.md)).** You'll implement and *empirically benchmark* the core algorithms — sorting (O(n²) vs O(n log n)), **dynamic programming** (knapsack, edit distance), and **graph algorithms** (BFS, Dijkstra) — measuring how runtime grows with input size to *see* Big-O in action. Prerequisites: Algorithms lessons 01–03, Module 17 (structures the algorithms use).

---

# 1. Project Overview

You'll build **algolab** — a suite that implements the module's key algorithms and *measures* them: a **sorting benchmark** (watch O(n²) explode vs O(n log n)), a **dynamic-programming** section (memoized Fibonacci, 0/1 knapsack, edit distance — exponential → polynomial), and a **graph** section (BFS shortest path, Dijkstra). Each comes with a timing harness that grows the input and prints how runtime scales — turning Big-O from notation into curves you generate.

**Why this cements Module 16:** the lessons taught Big-O (01), DP (02), and graph algorithms (03) — theory. Here you *implement them* and *measure* the growth: bubble sort's runtime quadruples when you double n (O(n²)); merge sort's roughly doubles (O(n log n)); naive Fibonacci freezes while memoized is instant. You *see* the complexity you were told about.

> **The payoff:** a benchmark suite proving Big-O with real timings, plus clean implementations of the interview-critical algorithms — the algorithmic core, measured and mastered.

---

# 2. Learning Objectives

- Implement and **benchmark sorting** (bubble O(n²) vs merge/quick O(n log n)) — *see* the growth (lesson 01).
- Implement **dynamic programming**: memoized Fibonacci, 0/1 knapsack, edit distance (lesson 02).
- Implement **graph algorithms**: BFS shortest path, Dijkstra (lesson 03, Module 17 heap).
- Build a **timing harness** that grows n and reports how runtime scales — empirically confirming Big-O.
- Recognize when constants/locality matter vs asymptotic complexity (lesson 01, Module 7).

---

# 3. Prerequisites

- Algorithms lessons 01 (Big-O, sorting/searching, paradigms), 02 (dynamic programming), 03 (graph algorithms).
- Module 17 (arrays, heaps, queues, adjacency lists — the structures these use). Basic Python + `time`.

---

# 4. What You'll Build (spec)

```
   SORTING: bubble_sort (O(n²)), merge_sort (O(n log n)), quick_sort — + a benchmark growing n.
   SEARCH:  linear vs binary search — + a benchmark (O(n) vs O(log n)).
   DP:      fib (naive O(2ⁿ) vs memoized O(n)); knapsack (O(n·W)); edit_distance (O(m·n)).
   GRAPHS:  bfs_shortest_path (O(V+E)); dijkstra (O((V+E) log V), min-heap — Module 17).
   HARNESS: time each algorithm at doubling input sizes; print the growth ratio (confirm Big-O).
```

---

# 5. Architecture / Design

```
   algolab/
   ├── sorting   (bubble/merge/quick + benchmark) — observe O(n²) vs O(n log n) growth (lesson 01)
   ├── search    (linear/binary + benchmark)       — O(n) vs O(log n)
   ├── dp        (fib memo, knapsack, edit distance) — exponential → polynomial (lesson 02)
   ├── graphs    (BFS, Dijkstra)                    — traversal + shortest paths (lesson 03, Module 17)
   └── bench     (time(fn, input); grow n; print runtime + ratio) — Big-O made empirical
   → runtime RATIO when doubling n reveals the complexity: ~4x → O(n²); ~2x → O(n); ~2-2.2x → O(n log n).
```

---

# 6. Step-by-Step Build

### Milestone 1 — Sorting + a timing harness (see O(n²) vs O(n log n) — lesson 01)

```python
import time, random

def bubble_sort(a):                          # O(n²) — nested comparisons (lesson 01)
    a = a[:]
    for i in range(len(a)):
        for j in range(len(a) - 1 - i):
            if a[j] > a[j+1]: a[j], a[j+1] = a[j+1], a[j]
    return a

def merge_sort(a):                           # O(n log n) — divide & conquer (lesson 01)
    if len(a) <= 1: return a
    m = len(a) // 2
    L, R = merge_sort(a[:m]), merge_sort(a[m:])
    out, i, j = [], 0, 0
    while i < len(L) and j < len(R):
        if L[i] <= R[j]: out.append(L[i]); i += 1
        else: out.append(R[j]); j += 1
    return out + L[i:] + R[j:]

def time_it(fn, arg):
    t = time.perf_counter(); fn(arg); return time.perf_counter() - t

def benchmark_sorting():
    print(f"{'n':>6} {'bubble(s)':>12} {'merge(s)':>12}")
    prev_bubble = None
    for n in (500, 1000, 2000, 4000):
        data = random.sample(range(n * 10), n)
        b = time_it(bubble_sort, data)
        m = time_it(merge_sort, data)
        ratio = f"(x{b/prev_bubble:.1f})" if prev_bubble else ""
        print(f"{n:>6} {b:>12.4f} {m:>12.4f}  bubble {ratio}")   # doubling n → bubble ~4x (O(n²)!)
        prev_bubble = b
```

### Milestone 2 — Search: linear vs binary (O(n) vs O(log n) — lesson 01)

```python
def linear_search(a, target):
    for i, v in enumerate(a):
        if v == target: return i
    return -1

def binary_search(a, target):                # requires SORTED input (lesson 01)
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == target: return mid
        elif a[mid] < target: lo = mid + 1
        else: hi = mid - 1
    return -1

def benchmark_search():
    for n in (10**5, 10**6, 10**7):
        data = list(range(n)); target = n - 1
        lin = time_it(lambda a: linear_search(a, target), data)
        bin_ = time_it(lambda a: binary_search(a, target), data)
        print(f"n={n:>9}  linear={lin*1e3:8.2f}ms  binary={bin_*1e6:8.2f}µs")  # binary ~flat (O(log n))
```

### Milestone 3 — Dynamic programming (exponential → polynomial — lesson 02)

```python
from functools import lru_cache

def fib_naive(n): return n if n < 2 else fib_naive(n-1) + fib_naive(n-2)   # O(2ⁿ) — DON'T call for big n!

@lru_cache(maxsize=None)
def fib_memo(n): return n if n < 2 else fib_memo(n-1) + fib_memo(n-2)      # O(n) — memoized (lesson 02)

def knapsack(weights, values, capacity):     # 0/1 knapsack — O(n·W) (lesson 02)
    n = len(weights)
    dp = [[0]*(capacity+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for c in range(capacity+1):
            dp[i][c] = dp[i-1][c]
            if weights[i-1] <= c:
                dp[i][c] = max(dp[i][c], values[i-1] + dp[i-1][c - weights[i-1]])
    return dp[n][capacity]

def edit_distance(a, b):                      # min edits a→b — O(m·n) (lesson 02)
    m, n = len(a), len(b)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0] = i
    for j in range(n+1): dp[0][j] = j
    for i in range(1, m+1):
        for j in range(1, n+1):
            dp[i][j] = dp[i-1][j-1] if a[i-1]==b[j-1] else 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[m][n]

def demo_dp():
    import time
    t = time.perf_counter(); fib_memo(400); print("fib_memo(400):", time.perf_counter()-t, "s (instant)")
    # fib_naive(40) already takes seconds; fib_naive(100) would never finish (O(2ⁿ) — lesson 02)
    print("knapsack:", knapsack([1,3,4], [15,20,30], 4))   # 35
    print("edit_distance('kitten','sitting'):", edit_distance("kitten", "sitting"))  # 3
```

### Milestone 4 — Graph algorithms: BFS + Dijkstra (lesson 03, Module 17)

```python
from collections import deque
import heapq

def bfs_shortest(graph, start, goal):         # shortest UNWEIGHTED path — O(V+E) (lesson 03)
    q, seen = deque([(start, 0)]), {start}
    while q:
        node, dist = q.popleft()
        if node == goal: return dist
        for nb in graph.get(node, []):
            if nb not in seen: seen.add(nb); q.append((nb, dist+1))
    return -1

def dijkstra(graph, start):                   # shortest WEIGHTED path — O((V+E) log V), min-heap (Module 17)
    dist = {start: 0}
    pq = [(0, start)]                          # a min-heap (priority queue — Module 17)
    while pq:
        d, node = heapq.heappop(pq)
        if d > dist.get(node, float('inf')): continue
        for nb, w in graph.get(node, []):
            nd = d + w
            if nd < dist.get(nb, float('inf')):
                dist[nb] = nd; heapq.heappush(pq, (nd, nb))
    return dist

def demo_graphs():
    g = {'A':['B','C'], 'B':['D'], 'C':['D'], 'D':['E'], 'E':[]}
    print("BFS A→E:", bfs_shortest(g, 'A', 'E'))          # 3
    wg = {'A':[('B',4),('C',1)], 'C':[('B',2),('D',5)], 'B':[('D',1)], 'D':[]}
    print("Dijkstra from A:", dijkstra(wg, 'A'))          # {'A':0,'C':1,'B':3,'D':4}
```

---

# 7. Reference Implementation (run the whole suite)

```python
def main():
    print("=== SORTING (watch bubble ~4x per doubling → O(n²); merge ~2x → O(n log n)) ===")
    benchmark_sorting()
    print("\n=== SEARCH (binary stays ~flat → O(log n)) ===")
    benchmark_search()
    print("\n=== DYNAMIC PROGRAMMING (exponential → polynomial) ===")
    demo_dp()
    print("\n=== GRAPHS ===")
    demo_graphs()

if __name__ == "__main__":
    main()
    # KEY OBSERVATION: the runtime RATIO as n doubles reveals the Big-O you were taught (lesson 01).
```

---

# 8. Testing / Verification

```python
def test():
    # sorting correctness (all agree with Python's sorted)
    import random
    a = random.sample(range(1000), 200)
    assert bubble_sort(a) == sorted(a) == merge_sort(a)
    # binary search correctness (on sorted data)
    s = sorted(a)
    assert binary_search(s, s[50]) != -1 and binary_search(s, -1) == -1
    # DP correctness
    assert fib_memo(10) == 55
    assert knapsack([1,3,4], [15,20,30], 4) == 35
    assert edit_distance("kitten", "sitting") == 3
    assert edit_distance("", "abc") == 3 and edit_distance("abc", "abc") == 0
    # graph correctness
    g = {'A':['B','C'], 'B':['D'], 'C':['D'], 'D':[]}
    assert bfs_shortest(g, 'A', 'D') == 2
    wg = {'A':[('B',4),('C',1)], 'C':[('B',2)], 'B':[('D',1)], 'D':[]}
    d = dijkstra(wg, 'A'); assert d['B'] == 3 and d['D'] == 4   # A→C→B→D beats A→B
    print("all correctness tests passed (run main() to see the timing curves)")
test()
```

---

# 9. Stretch Goals

1. **Plot the growth curves:** log timings to a CSV and plot runtime-vs-n (matplotlib) → *see* the O(n²) parabola vs the near-linear O(n log n) line — Big-O visualized.
2. **Confirm Big-O by ratio:** automatically compute the runtime ratio as n doubles and *assert* it matches the expected complexity (~4 for O(n²), ~2 for O(n), ~2.1 for O(n log n)).
3. **Sorting visualizer:** animate bubble/merge/quick sort step-by-step (text or matplotlib) — see how each rearranges the array.
4. **A* search** (lesson 03): add a heuristic to Dijkstra → A* for grid pathfinding; compare nodes explored.
5. **Cache-effect twist (lesson 01, Module 7):** benchmark summing a contiguous list vs a linked structure of equal size — show constants/locality can beat asymptotics for realistic n.
6. **More DP:** coin change (min coins), longest common subsequence, max subarray (Kadane's) — with the state/recurrence written out (lesson 02).

---

# 10. Common Pitfalls

- **Don't call `fib_naive` for large n:** it's O(2ⁿ) — `fib_naive(40)` takes seconds, `fib_naive(100)` never finishes (lesson 02). That's the *point* — but keep it small in benchmarks.
- **Binary search needs sorted input (lesson 01):** running it on unsorted data returns wrong results — sort first (and note the sort cost if you sort per-search).
- **Benchmark noise:** run multiple times, warm up, and compare *ratios* not absolute times (Python/hardware vary — lesson 01/Module 6). The growth *pattern* is what confirms Big-O.
- **Dijkstra requires non-negative weights (lesson 03):** negative edges break its greedy correctness — use Bellman-Ford there.
- **Mutating vs copying in sort:** `bubble_sort` copies (`a[:]`) so it doesn't clobber the caller's list — be consistent, or benchmarks reuse a half-sorted array (skewing results).
- **Recursion depth (lesson 02, Module 5 l.03):** deep recursive DP can overflow the stack for huge n — use tabulation (iterative) for very large inputs.

---

# 11. What This Teaches (concept callbacks)

- **Big-O made empirical (lesson 01):** you *measured* bubble sort quadrupling per doubling (O(n²)) and binary search staying flat (O(log n)) — the growth rates, as curves you produced.
- **DP: exponential → polynomial (lesson 02):** memoized Fibonacci is instant where naive freezes; knapsack and edit distance run in polynomial time via the state/recurrence.
- **Graph algorithms (lesson 03, Module 17):** BFS (queue) for shortest unweighted paths, Dijkstra (min-heap) for weighted — the algorithms rest on Module 17's structures.
- **Constants & locality still matter (lesson 01, Module 7):** the cache-effect stretch goal shows a cache-friendly structure can beat a "better" Big-O for realistic n — Big-O is scaling, not the whole story.

---

# 12. Next Project Connection

Every algorithm here rests on a **data structure** — BFS needs a queue, Dijkstra a heap, memoized DP a hash map, the database a B-tree (Module 15). The next project builds that toolkit directly: a **data-structure library** with a hash map, a balanced tree, a heap, a trie, and an LRU cache — the structures that power the algorithms you just benchmarked.

Next: **[Data Structures — Project: Data-Structure Library](../17%20-%20Data%20Structures/04%20-%20Project%20-%20Data%20Structure%20Library.md)** — implement a hash map (with collisions/resizing), an AVL/BST, a binary heap, a trie, and an LRU cache from scratch, with complexity notes and tests.

> **You built and measured the algorithms (here); next you build the data structures they run on.** Algorithms + data structures are one skill — the projects build both.

---

## Notes
Correctness tests are **deterministic** and pass reliably (all sorts match `sorted`; DP/graph results are exact). The **timing benchmarks** are empirical — absolute numbers vary by machine/Python, but the *growth pattern* holds: **bubble ~4× per doubling (O(n²))**, **merge ~2× (O(n log n))**, **binary search ~flat (O(log n))**, **naive Fibonacci explodes while memoized is instant**. The ratio-checking stretch goal turns "confirm Big-O" into an assertion.
