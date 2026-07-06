# Algorithms — Solving Problems Efficiently

> **Module 16 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Programming Languages](../13%20-%20Programming%20Languages/), and study *alongside* [Data Structures](../17%20-%20Data%20Structures/) (Module 17) — they're two halves of one skill. Ties back to [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) (why constants/locality matter) and [Databases](../15%20-%20Databases/) (why a B-tree index is O(log n)).

---

# 1. Definition

### What is an algorithm?

An **algorithm** is a precise, finite sequence of steps that solves a problem or computes a result. Given valid input, it always terminates with the correct output.

> **New word — "algorithm":** a well-defined procedure — like a recipe — with clear inputs, unambiguous steps, and a defined output. "Sort this list", "find the shortest route", "search for this value" each have many possible algorithms with very different efficiency.

**Algorithm analysis** is the study of *how efficient* an algorithm is — how its time and memory needs grow as the input grows. The central tool is **Big-O notation**.

### Why do algorithms (and their analysis) matter?

Because the *same problem* can be solved in ways that differ by **enormous** factors as data grows:
```
   Searching 1,000,000,000 sorted items:
     Linear search (check each):   up to 1,000,000,000 steps
     Binary search (halve each):   ~30 steps
   → The algorithm choice is the difference between instant and never.
```
Hardware gets ~2× faster every few years; a better algorithm can be **millions of times** faster *today*. As data scales (millions of users, billions of rows), algorithmic efficiency decides whether a system works at all.

> **Why a Software Engineer needs this:** algorithmic thinking + complexity analysis is the core of problem-solving, the backbone of technical interviews at top companies, and what determines whether your systems scale. It's also *how* you reason about the cost of any code you write.

---

# 2. Real-world Analogy

### The "finding a word in a dictionary" analogy

You want "serendipity" in a physical dictionary:
- **Linear search:** start at page 1, read every word until you find it. For a huge dictionary, hopeless. → **O(n)**.
- **Binary search:** open to the middle. "S" is after "M", so ignore the first half. Open the middle of the remaining half. Repeat. Each step **halves** the search space. You find it in a dozen flips. → **O(log n)**.

You *naturally* use binary search on sorted things — because halving the problem each step is exponentially faster. That intuition **is** algorithmic thinking. The catch: binary search *requires the dictionary be sorted* (a data-structure precondition — Module 17).

### The "planning a road trip" analogy (for graph algorithms & DP)

Finding the shortest route through many cities: you don't try every possible ordering (that's exponential — the traveling-salesman trap). You use smarter strategies — explore nearest-first (Dijkstra), or reuse sub-route calculations you've already done (dynamic programming). Good algorithms **avoid redundant work**.

---

# 3. Internal Working

### Big-O notation — measuring growth, not seconds

> **New word — "Big-O":** describes how an algorithm's cost grows as input size **n** grows, ignoring constant factors and lower-order terms. It answers *"how does this scale?"* not *"how many milliseconds?"*

```
   Common complexities, best → worst:
   O(1)        constant       — same cost regardless of n (hash lookup, array index)
   O(log n)    logarithmic    — halve each step (binary search, balanced-tree ops)
   O(n)        linear         — touch each item once (scan a list)
   O(n log n)  linearithmic   — good sorts (merge/heap sort); the sorting "speed limit"
   O(n²)       quadratic      — nested loops over the data (bubble sort, naive pairs)
   O(2ⁿ)       exponential    — try all subsets (naive recursion) — infeasible fast
   O(n!)       factorial      — all permutations (brute-force TSP) — hopeless quickly
```

### Why constants are dropped (and when they still bite)

Big-O ignores constants because for large n, growth **rate** dominates. An O(n) algorithm eventually beats an O(n²) one no matter the constants:
```
   n = 1,000,000:
     O(n)   ≈ 1,000,000 steps
     O(n²)  ≈ 1,000,000,000,000 steps   → a MILLION times more
```
> **But** for *small* n, or between two algorithms of the *same* Big-O, **constants and cache locality (Module 7) matter**. A cache-friendly O(n log n) beats a pointer-chasing O(n log n); real sort libraries switch to insertion sort for tiny inputs because its constant is smaller. **Big-O tells you scaling; the memory hierarchy tells you the constant.**

### Time vs space complexity

Every algorithm has **time complexity** (steps) and **space complexity** (extra memory). Often you can **trade** one for the other:
```
   Recompute a value each time      → less memory, more time.
   Cache/memoize computed values    → more memory, less time (dynamic programming!).
```

### Best / average / worst case & amortized analysis

```
   Worst case:   the guaranteed upper bound (what interviews usually ask).
   Average case: expected over typical inputs (e.g., quicksort is O(n log n) average).
   Amortized:    average cost per operation over a sequence — e.g., a dynamic array's
                 append is O(1) AMORTIZED (occasional O(n) resize spread over many O(1) appends).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Determine Big-O by counting how work grows

```
   for x in list:            # runs n times            → O(n)
       print(x)

   for i in list:            # n times ...
       for j in list:        # ... times n             → O(n²)
           print(i, j)

   while n > 1:              # halves each step         → O(log n)
       n = n // 2
```
Rule of thumb: **sequential** steps add (drop the smaller), **nested** loops multiply.

### Step 2 — Searching: linear vs binary

```
   LINEAR SEARCH (works on any list):  check each element → O(n)
   BINARY SEARCH (requires SORTED input): repeatedly halve → O(log n)
```
```python
def binary_search(arr, target):        # arr must be sorted
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target: return mid
        elif arr[mid] < target: lo = mid + 1   # discard left half
        else: hi = mid - 1                      # discard right half
    return -1
```
> This is *exactly* why databases sort index keys into B-trees (Module 15): to enable O(log n) lookups instead of O(n) scans.

### Step 3 — Sorting (and why O(n log n) is the comparison "speed limit")

```
   O(n²) sorts (simple, slow):  bubble, selection, insertion — nested comparisons.
   O(n log n) sorts (efficient): merge sort, heap sort, quicksort (avg).
   → Any comparison-based sort needs at least O(n log n) in the worst case (provable).
     Special cases (counting/radix sort) can beat it when keys are bounded integers.
```
**Merge sort** (a divide-and-conquer example):
```
   Split the list in half, sort each half (recursively), then MERGE the two
   sorted halves. Splitting is log n levels; merging each level is O(n) → O(n log n).
```

### Step 4 — The core algorithmic paradigms

```
   BRUTE FORCE:        try everything. Correct but often too slow.
   DIVIDE & CONQUER:   split into subproblems, solve, combine. (merge sort, binary search)
   GREEDY:             make the locally-best choice at each step. Fast when it works
                       (Dijkstra, Huffman), but doesn't always give the optimum.
   DYNAMIC PROGRAMMING (DP): break into overlapping subproblems, solve each ONCE and
                       reuse (memoize). Turns exponential into polynomial. (Fibonacci,
                       knapsack, edit distance)
   BACKTRACKING:       try a choice, recurse, undo if it fails. (sudoku, N-queens, permutations)
   TWO POINTERS / SLIDING WINDOW: scan with indices to avoid nested loops. (O(n) instead of O(n²))
```

### Step 5 — Dynamic programming, concretely (the classic aha)

Naive recursive Fibonacci recomputes the same values exponentially:
```
   fib(5) → fib(4)+fib(3) → ... recomputes fib(2) many times → O(2ⁿ)  (terrible)
```
Memoize (store results) → each value computed once → **O(n)**:
```python
def fib(n, memo={}):
    if n < 2: return n
    if n in memo: return memo[n]          # reuse — the DP trick
    memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
```
> DP = **trading memory for time** (Step: time vs space) by never solving the same subproblem twice. Recognizing "overlapping subproblems" is the key skill.

### Step 6 — Graph algorithms (data as connections)

Graphs (nodes + edges) model networks, maps, dependencies, social links:
```
   BFS (Breadth-First Search): explore level by level (queue). Finds SHORTEST path in
        an UNWEIGHTED graph. O(V + E).
   DFS (Depth-First Search): go deep before backtracking (stack/recursion). Used for
        cycle detection, topological sort, connectivity. O(V + E).
   DIJKSTRA: shortest path in a WEIGHTED graph (non-negative weights) — greedy + a
        priority queue (a heap — Module 17). Powers GPS/routing.
   TOPOLOGICAL SORT: order tasks respecting dependencies (build systems, schedulers).
```

### Step 7 — Recognizing problem patterns (the interview skill)

Most interview problems map to a paradigm/structure:
```
   "shortest path / fewest steps"       → BFS
   "all combinations / try options"     → backtracking / recursion
   "optimal with overlapping subproblems"→ DP
   "sorted array, find something"       → binary search / two pointers
   "top-K / running min-max"            → heap (Module 17)
   "fast membership / counting"         → hash set/map (Module 17)
```

---

# 5. Visual Diagrams

### Growth-rate comparison (why Big-O dominates)

```
   steps
    ▲                                        O(2ⁿ)  O(n²)
    │                                       /      /
    │                                     /      /
    │                                   /     /
    │                                 /    /        O(n log n)
    │                              /   /        __/
    │                          _/  __/    _____/         O(n)
    │                    _____/__________/_______________ 
    │        __________/______________________________ O(log n)
    │_______/_________________________________________ O(1)
    └───────────────────────────────────────────────▶ n
   For large n, the order completely dominates constant factors.
```

### Binary search halving

```
   Search 42 in [3 8 15 23 42 56 71 90]  (sorted)
   lo........mid........hi        mid=23 <42 → discard left
              [42 56 71 90]       mid=71 >42 → discard right
              [42 56]             mid=42 = found!  (~3 steps for 8 items = log₂8)
```

### Merge sort (divide & conquer)

```
        [38 27 43 3 9 82 10]
         split ↓
     [38 27 43]      [3 9 82 10]
      ...split & sort recursively...
     [27 38 43]      [3 9 10 82]
         merge ↓ (compare fronts, take smaller)
        [3 9 10 27 38 43 82]
```

---

# 6. Examples

**Complexity of everyday operations:**
```
   Access array[i]           O(1)
   Search unsorted list      O(n)
   Search sorted (binary)    O(log n)
   Hash map get/put          O(1) average
   Sort a list               O(n log n)
   All pairs (nested loop)   O(n²)
```

**Two-pointer win:** "does a sorted array have two numbers summing to target?" Naive nested loop = O(n²); two pointers from both ends = **O(n)**.

**DP win:** naive Fibonacci fib(50) does ~10¹⁰ calls (freezes); memoized does 50 (instant). Same result, exponential → linear.

**BFS win:** fewest moves for a knight to reach a square, or shortest social connection ("degrees of separation") — BFS explores nearest-first and stops at the answer.

---

# 7. Programming Connection

### Python — built-ins hide efficient algorithms
```python
sorted(data)          # Timsort — O(n log n), hybrid merge+insertion (cache-aware!)
x in my_set           # O(1) average (hash set — Module 17), vs O(n) for a list
import bisect
bisect.bisect_left(sorted_list, x)   # binary search — O(log n)
import heapq
heapq.heappush(h, x); heapq.heappop(h)  # heap → O(log n), for top-K/Dijkstra
```

### Implementing the paradigms
```python
# Divide & conquer (merge sort)
def merge_sort(a):
    if len(a) <= 1: return a
    m = len(a)//2
    L, R = merge_sort(a[:m]), merge_sort(a[m:])
    out, i, j = [], 0, 0
    while i < len(L) and j < len(R):
        if L[i] <= R[j]: out.append(L[i]); i += 1
        else: out.append(R[j]); j += 1
    return out + L[i:] + R[j:]

# BFS (shortest path in unweighted graph)
from collections import deque
def bfs(graph, start, goal):
    q, seen = deque([(start, 0)]), {start}
    while q:
        node, dist = q.popleft()
        if node == goal: return dist
        for nb in graph[node]:
            if nb not in seen: seen.add(nb); q.append((nb, dist+1))
    return -1
```

### Any language — the same complexities apply
Big-O is language-independent: a hash map is O(1) average in Python (`dict`), JS (`Map`/object), Java (`HashMap`), Dart (`Map`). The constants differ; the *scaling* is the same.

> **Unifying idea:** language libraries package efficient algorithms (Timsort, hash tables, heaps). Knowing their Big-O lets you *choose* correctly — and connects straight to Module 17's structures and the database indexes of Module 15.

---

# 8. Memory/Cost Representation

Comparing two algorithms on the same task shows *why* analysis matters:
```
   Task: check if a value exists among n items.

   Approach A — scan a LIST:            O(n)   → n = 10^7 → ~10^7 comparisons
   Approach B — look up in a HASH SET:  O(1)   → ~1 operation
   (Building the set costs O(n) once; then each lookup is O(1) — a time/space trade.)

   Task: sort n items.
   Bubble sort  O(n²):  n=10^5 → ~10^10 ops  (minutes)
   Merge sort   O(n log n): n=10^5 → ~1.7×10^6 ops  (instant)
```
Recall from Module 7 that even the *same* Big-O differs in real time by cache behavior: a contiguous-array sort beats a linked-structure sort of equal complexity.

---

# 9. Common Misconceptions

**❌ "Big-O tells me how many seconds my code takes."**
✅ Big-O describes **growth rate**, not wall-clock time. Two O(n) algorithms can differ 10× in real speed due to constants and cache (Module 7). Big-O tells you how it *scales*.

**❌ "A lower Big-O is always faster."**
✅ For **large** n, yes; for **small** n or equal Big-O, constants/locality decide. Real libraries switch algorithms by input size for this reason.

**❌ "Optimizing constants beats improving Big-O."**
✅ For scaling data, algorithm choice dwarfs micro-optimizations. Fix the O(n²) before tuning the loop body.

**❌ "Recursion is just an elegant style — same cost as loops."**
✅ Recursion uses the **call stack** (Module 5) and can overflow it or repeat work (naive Fibonacci is O(2ⁿ)). DP/memoization or iteration often fixes both.

**❌ "Greedy always gives the optimal answer."**
✅ Greedy is fast and works for *some* problems (Dijkstra, Huffman) but gives wrong answers for others (e.g., certain coin systems). Prove it or use DP.

**❌ "Sorting can always be O(n)."**
✅ **Comparison-based** sorting is bounded by O(n log n). Only special cases with bounded integer keys (counting/radix) beat it.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is Big-O? Give the complexity of linear vs binary search.
2. What is the time complexity of accessing an array element? Searching an unsorted list?
3. What's the complexity of a nested loop over n items?

**Intermediate**
4. Explain binary search and its precondition. Why O(log n)?
5. Compare bubble sort and merge sort complexities. Why is O(n log n) important?
6. What is dynamic programming? Give an example (Fibonacci/knapsack).

**Advanced**
7. When does greedy fail and DP succeed? Give an example.
8. BFS vs DFS — how do they differ and when use each?
9. How does Dijkstra find shortest paths, and what data structure does it rely on? (Heap.)
10. What is amortized analysis? Why is dynamic-array append O(1) amortized?
11. Why can't comparison-based sorting beat O(n log n)?

---

# 11. Practice Questions

**Conceptual**
1. Explain why Big-O drops constants, and when constants still matter (tie to Module 7).
2. What's the difference between time and space complexity? Give a trade example.

**Complexity analysis**
3. Give Big-O: (a) two separate loops over n; (b) a loop over n containing a binary search; (c) generating all subsets of n items.
4. What's the amortized complexity of appending to a dynamic array?

**Reasoning**
5. A function computes the same subproblem exponentially. Which technique fixes it and what's the new complexity?
6. You must find the shortest number of steps in an unweighted maze. Which algorithm?

**Numerical**
7. For n = 1000, roughly how many steps for O(n²) vs O(n log n)? *(10⁶ vs ~10⁴)*

**Prediction**
8. Which is faster to check membership 1M times: a Python `list` or a `set`? Why?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Determine the Big-O of three code snippets (your choice) by counting loop nesting.
2. Trace binary search for target 7 in `[1,3,5,7,9,11]`, listing each `mid`.
3. Fill a DP table for fib(0..7) by hand.
4. Do a BFS by hand on a small graph and record the visiting order.

---

# 13. Programming Exercises (Python)

**1 — Implement and compare search:**
```python
def linear_search(a, t):
    for i, v in enumerate(a):
        if v == t: return i
    return -1
def binary_search(a, t):
    lo, hi = 0, len(a)-1
    while lo <= hi:
        m = (lo+hi)//2
        if a[m] == t: return m
        elif a[m] < t: lo = m+1
        else: hi = m-1
    return -1
import time
data = list(range(10_000_000)); target = 9_999_999
for name, fn in [("linear", linear_search), ("binary", binary_search)]:
    t = time.time(); fn(data, target); print(name, time.time()-t)
```

**2 — DP: fewest coins to make an amount:**
```python
def min_coins(coins, amount):
    INF = float('inf')
    dp = [0] + [INF]*amount
    for a in range(1, amount+1):
        for c in coins:
            if c <= a: dp[a] = min(dp[a], dp[a-c] + 1)
    return dp[amount] if dp[amount] != INF else -1
print(min_coins([1,3,4], 6))   # 2  (3+3)
```

**3 — Graph BFS shortest path:**
```python
from collections import deque
def shortest(graph, s, g):
    q, seen = deque([(s,0)]), {s}
    while q:
        n, d = q.popleft()
        if n == g: return d
        for nb in graph.get(n, []):
            if nb not in seen: seen.add(nb); q.append((nb, d+1))
    return -1
g = {'A':['B','C'], 'B':['D'], 'C':['D'], 'D':['E']}
print(shortest(g, 'A', 'E'))   # 3
```

**4 — Measure the set-vs-list difference:**
```python
import time
n = 100_000
lst = list(range(n)); st = set(lst)
t=time.time(); sum(x in lst for x in range(n)); print("list:", time.time()-t)  # O(n) each
t=time.time(); sum(x in st  for x in range(n)); print("set :", time.time()-t)  # O(1) each
```

---

# 14. Debugging Exercises

**1 — Accidental O(n²) via membership in a list:**
```python
# ❌ 'in list' is O(n); inside a loop over n → O(n²)
result = [x for x in items if x in other_list]
# ✅ convert to a set first → 'in set' is O(1) → overall O(n)
other = set(other_list)
result = [x for x in items if x in other]
```

**2 — Recursion without memoization (exponential):**
```python
def fib(n):                      # ❌ O(2ⁿ) — recomputes subproblems
    return n if n < 2 else fib(n-1) + fib(n-2)
# ✅ memoize (or iterate) → O(n)
from functools import lru_cache
@lru_cache
def fib(n): return n if n < 2 else fib(n-1) + fib(n-2)
```

**3 — Binary search on unsorted data:**
```python
# ❌ binary search REQUIRES sorted input; on unsorted data it returns wrong results
binary_search([5,2,9,1], 9)
# ✅ sort first (O(n log n)) if you'll search many times, else linear search once
```

**4 — Ignoring locality (Module 7) between equal-Big-O options:**
```python
# Two O(n) traversals: contiguous array vs pointer-chasing linked structure.
# ❌ assuming they're equally fast — the linked one cache-misses (Module 7)
```

---

# 15. Summary

- An **algorithm** is a precise problem-solving procedure; **Big-O** measures how its time/space **grows** with input size (ignoring constants and lower-order terms).
- Key complexities: **O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)**. Growth rate dominates for large n; **constants + cache locality (Module 7)** decide among equal Big-O and small n.
- Core techniques: **divide & conquer** (merge sort, binary search), **greedy** (Dijkstra — fast but not always optimal), **dynamic programming** (memoize overlapping subproblems → exponential to polynomial), **backtracking**, **two-pointers/sliding window**.
- **Searching:** linear O(n) vs binary O(log n) (needs sorted input — the basis of DB indexes, Module 15). **Sorting:** comparison sorts bottom out at **O(n log n)**.
- **Graph algorithms:** BFS (shortest unweighted path), DFS (connectivity/cycles/topo-sort), Dijkstra (weighted shortest path, uses a heap).
- **Time↔space trade** (memoization) and **amortized analysis** (dynamic-array append O(1) amortized) are essential lenses.

---

# 16. Key Takeaways

1. **Algorithm choice can beat hardware by millions of times** — the highest-leverage performance decision.
2. **Big-O = scaling, not seconds** — pair it with Module 7's locality to reason about real speed.
3. **Recognize the pattern** (BFS/DP/binary search/two-pointer) — that's the interview and real-world skill.
4. **DP trades memory for time** by never re-solving a subproblem; **greedy** is fast but must be justified.
5. **Algorithms and data structures are inseparable** (Module 17) — the right structure often *is* the efficient algorithm.

---

# 17. Next Topic Connection

Every algorithm here operates on data held in some **structure** — binary search needs a sorted array, BFS needs a queue, Dijkstra needs a heap, fast membership needs a hash set. The efficiency of an algorithm is inseparable from the structure holding its data.

Next: **Module 17 — [Data Structures](../17%20-%20Data%20Structures/)** — arrays, linked lists, stacks/queues, hash tables, trees, heaps, tries, graphs, and B-trees. You'll see *why* a hash lookup is O(1), *why* a balanced tree is O(log n) (the B-tree index from Module 15!), and how each structure's memory layout (Module 7) shapes its real performance.

> **The through-line:** networking + databases handle data at rest and in motion → **algorithms + data structures (here) make all of it efficient** → then System Design, Distributed Systems, Security, and Cloud assemble everything into large-scale software. 🧮

---

## Answers to Section 11
- **Q3:** (a) O(n); (b) O(n log n); (c) O(2ⁿ).
- **Q4:** O(1) amortized (occasional O(n) resize averaged over many appends).
- **Q5:** Dynamic programming / memoization → typically O(n) or polynomial.
- **Q6:** BFS (breadth-first search) — finds fewest steps in an unweighted graph/maze.
- **Q7:** O(n²) ≈ 1,000,000; O(n log n) ≈ 1000 × ~10 ≈ 10,000.
- **Q8:** A `set` — membership is O(1) average (hash) vs O(n) for a list; over 1M checks the set is dramatically faster.
