# Dynamic Programming Mastery — Turning Exponential Into Polynomial

> **Deep-dive 02 of Module 16 ([Algorithms](./01%20-%20Algorithms.md)).** Lesson 01 introduced DP among the paradigms; here we master it — recognizing DP problems, the memoization/tabulation techniques, and the classic patterns. Prerequisites: Module 16 lesson 01 (Big-O, recursion), Module 5 lesson 03 (the call stack), Module 17 (arrays/tables — studied alongside).

---

# 1. Definition

### What is dynamic programming?

**Dynamic programming (DP)** is a technique for solving problems by breaking them into **overlapping subproblems**, solving each subproblem **once**, and **reusing** those answers — turning exponential brute-force recursion into polynomial time. It applies when a problem has two properties:
```
   1. OVERLAPPING SUBPROBLEMS: the same subproblem is solved repeatedly by naive recursion.
   2. OPTIMAL SUBSTRUCTURE: the optimal solution is built from optimal solutions of subproblems.
```

> **Recall (lesson 01):** DP is one of the core paradigms (alongside divide-and-conquer, greedy, backtracking). Its signature: it **trades memory for time** by never re-solving a subproblem. Naive Fibonacci is O(2ⁿ); memoized is O(n) (lesson 01).

> **New words:**
> - **Memoization (top-down):** recursion + a cache; compute a subproblem, store its result, return the cache on repeat.
> - **Tabulation (bottom-up):** build an array/table of subproblem answers from smallest to largest, iteratively.
> - **State:** the parameters that uniquely identify a subproblem (what you memoize on).
> - **Recurrence (transition):** the formula expressing a problem's answer in terms of smaller ones.

### Why does DP exist / matter?

Many optimization and counting problems have a **combinatorial explosion** if solved by trying all possibilities (exponential). But often the *same* smaller problems recur enormously. Naive recursion re-solves them again and again (like Fibonacci recomputing `fib(2)` billions of times). DP **remembers** each subproblem's answer, collapsing the exponential recomputation into polynomial work — the difference between "runs forever" and "instant" (lesson 01).

> **Why a Software Engineer needs this:** DP is one of the most-tested interview topics at top companies (edit distance, knapsack, longest common subsequence, etc.) and appears in real systems (diff tools, spell-checkers, DNA alignment, resource allocation, query planners). It's the technique that most reliably separates strong problem-solvers — and the hardest paradigm to recognize, so mastering it pays off.

---

# 2. Real-world Analogy

### The "climbing stairs while writing down landings" analogy

You want to count the ways to climb a staircase, taking 1 or 2 steps at a time. To reach step *n*, you came from step *n−1* (a 1-step) or step *n−2* (a 2-step), so `ways(n) = ways(n−1) + ways(n−2)`.

- **Naive recursion = recomputing every path from scratch each time** — you'd re-figure "ways to reach step 5" over and over as you explore different routes. Exponentially wasteful.
- **DP = writing each landing's count on a sticky note the first time you compute it** (memoization). Next time you need "ways to reach step 5," you just read the note — no recomputation.
- **Bottom-up DP = filling a chart from step 0 upward**: write ways(0), ways(1), then compute ways(2), ways(3)… each from the two below it — no recursion, just a table you fill once.

The sticky notes / chart are the DP table; the "you can only arrive from n−1 or n−2" is the **recurrence**. Solve each landing once, reuse forever.

---

# 3. Internal Working

### The two DP styles: memoization vs tabulation

```
   MEMOIZATION (top-down): natural recursion + a cache.
     def f(state): if state in cache: return cache[state]   # reuse
                   result = combine(f(smaller states))       # recurse on subproblems
                   cache[state] = result; return result
     + Intuitive (mirrors the recurrence); computes only the subproblems you actually need.
     − Uses the call STACK (Module 5 l.03) → deep recursion can overflow (lesson 01); cache overhead.

   TABULATION (bottom-up): iterative, fill a table from base cases up.
     dp = array of base cases
     for state in increasing order: dp[state] = combine(dp[smaller states])
     + No recursion (no stack overflow); often faster (no call overhead); easy to optimize space.
     − Must compute ALL subproblems in order; less intuitive to derive.
   → Same time complexity; choose by clarity, recursion-depth limits, and space-optimization needs.
```

### Why memoization collapses the exponential (Fibonacci, mechanism — lesson 01)

```
   Naive fib(n): fib(5)→fib(4)+fib(3)→... recomputes fib(2) MANY times → O(2ⁿ) calls (a binary tree).
   Memoized: each fib(k) computed ONCE (n distinct states), then cached → O(n) time, O(n) space.
   → The overlapping subproblems (fib(2), fib(3)...) are the reused states. Memory-for-time trade (lesson 01).
```

### Identifying the STATE (the crux of DP)

The hardest part is defining the **state** — the minimal parameters identifying a subproblem:
```
   Fibonacci:          state = n (one number).
   Knapsack:           state = (item index, remaining capacity).
   Edit distance:      state = (position in string A, position in string B).
   Longest common subsequence: state = (index in A, index in B).
   Grid paths:         state = (row, col).
   → Number of distinct states × work per state = the time complexity. Fewer/simpler states = faster.
   → If you can define the state and the recurrence, the code (memo or table) follows mechanically.
```

### The recurrence (transition) — expressing the answer in subproblems

```
   Climbing stairs:  dp[n] = dp[n-1] + dp[n-2]                 (came from 1 or 2 steps below)
   Knapsack (0/1):   dp[i][c] = max( skip item i: dp[i-1][c],
                                      take item i: value[i] + dp[i-1][c - weight[i]] )
   Edit distance:    dp[i][j] = if chars match: dp[i-1][j-1]
                                else: 1 + min(insert dp[i][j-1], delete dp[i-1][j], replace dp[i-1][j-1])
   → The recurrence + base cases fully define the solution. This IS the algorithm.
```

---

# 4. Step-by-Step Explanation

### Step 1 — The DP recipe (a repeatable process)

```
   1. Is it DP? Look for OVERLAPPING SUBPROBLEMS + OPTIMAL SUBSTRUCTURE (Section 1), and for
      "count the ways / min-max cost / can we reach / longest-shortest" over choices.
   2. Define the STATE: the minimal parameters identifying a subproblem.
   3. Write the RECURRENCE: express dp[state] from smaller states + BASE CASES.
   4. Choose MEMOIZATION (top-down) or TABULATION (bottom-up).
   5. Analyze complexity: (# states) × (work per state).
   6. Optionally OPTIMIZE SPACE: keep only the states you still need (Step 6).
```

### Step 2 — Fibonacci: naive → memoized → tabulated → O(1) space

```python
# ❌ naive: O(2ⁿ) — recomputes overlapping subproblems (lesson 01)
def fib_naive(n): return n if n < 2 else fib_naive(n-1) + fib_naive(n-2)

# ✅ memoized (top-down): O(n) time, O(n) space
def fib_memo(n, cache={}):
    if n < 2: return n
    if n in cache: return cache[n]
    cache[n] = fib_memo(n-1, cache) + fib_memo(n-2, cache)
    return cache[n]

# ✅ tabulated (bottom-up): O(n) time, O(n) space
def fib_tab(n):
    if n < 2: return n
    dp = [0, 1]
    for i in range(2, n+1): dp.append(dp[i-1] + dp[i-2])
    return dp[n]

# ✅ space-optimized: O(1) space (only the last two values matter)
def fib_opt(n):
    a, b = 0, 1
    for _ in range(n): a, b = b, a + b
    return a
```

### Step 3 — The 0/1 Knapsack (the classic optimization DP)

Given items with weights/values and a capacity, maximize value:
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    # dp[i][c] = best value using first i items with capacity c
    dp = [[0]*(capacity+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for c in range(capacity+1):
            dp[i][c] = dp[i-1][c]                                  # skip item i
            if weights[i-1] <= c:                                  # or take it (if it fits)
                dp[i][c] = max(dp[i][c], values[i-1] + dp[i-1][c - weights[i-1]])
    return dp[n][capacity]
print(knapsack([1,3,4], [15,20,30], 4))   # 35 (items of weight 1+3)
# State = (i, c); complexity = O(n × capacity). (Note: "pseudo-polynomial" — depends on capacity value.)
```

### Step 4 — Edit distance (a real-world DP: spell-check, diff, DNA)

Minimum insertions/deletions/replacements to turn string A into B:
```python
def edit_distance(a, b):
    m, n = len(a), len(b)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1): dp[i][0] = i          # base: delete all of a
    for j in range(n+1): dp[0][j] = j          # base: insert all of b
    for i in range(1, m+1):
        for j in range(1, n+1):
            if a[i-1] == b[j-1]:
                dp[i][j] = dp[i-1][j-1]        # match → no cost
            else:
                dp[i][j] = 1 + min(dp[i][j-1],  # insert
                                   dp[i-1][j],  # delete
                                   dp[i-1][j-1])# replace
    return dp[m][n]
print(edit_distance("kitten", "sitting"))   # 3
# State = (i, j); complexity O(m×n). Powers diff tools, autocorrect, bioinformatics.
```

### Step 5 — Common DP patterns (recognize these)

```
   1D DP:        Fibonacci, climbing stairs, house robber, max subarray (Kadane's).
   2D grid DP:   unique paths, min path sum, edit distance, LCS (two-string DP).
   Knapsack family: 0/1 knapsack, subset sum, coin change (min coins / count ways), partition.
   Interval DP:  matrix-chain multiplication, longest palindromic substring.
   DP on trees/graphs: longest path in a DAG, tree DP.
   → Recognizing which pattern a problem fits is the interview skill — the state/recurrence follow.
```

### Step 6 — Space optimization (a key advanced move)

```
   If dp[i] only depends on dp[i-1] (and dp[i-2]), you DON'T need the whole table — keep just the
   last row(s). Fibonacci → O(1) (Step 2). Knapsack → O(capacity) using a single 1D array updated
   right-to-left. Edit distance → O(min(m,n)) with two rows.
   → Same time complexity, drastically less memory (better cache behavior too — Module 7).
```

---

# 5. Visual Diagrams

### Overlapping subproblems (why naive recursion is exponential)

```
   fib(5)
   ├─ fib(4)
   │  ├─ fib(3)
   │  │  ├─ fib(2) ← computed
   │  │  └─ fib(1)
   │  └─ fib(2) ← RECOMPUTED
   └─ fib(3)          ← RECOMPUTED
      ├─ fib(2) ← RECOMPUTED  ...
   → fib(2), fib(3) recomputed many times = O(2ⁿ). Memoization computes each ONCE = O(n).
```

### The DP table (bottom-up fill, edit distance)

```
        ""  s  i  t  t  i  n  g
    ""   0  1  2  3  4  5  6  7
    k    1  1  2  3  4  5  6  7
    i    2  2  1  2  3  4  5  6
    t    3  3  2  1  2  3  4  5
    ...                    → dp[m][n] = 3 (bottom-right). Each cell from its neighbors (recurrence).
```

### Memoization vs tabulation

```
   MEMO (top-down):  recurse from the goal → cache subproblems on the way down → reuse
   TAB  (bottom-up): fill base cases → build up to the goal iteratively (no recursion)
   Same states, same time; memo computes only needed states, tab avoids the call stack.
```

---

# 6. Examples

**Coin change (count ways / min coins):** `dp[amount] = min over coins of dp[amount - coin] + 1` — a knapsack-family DP (Module 16 lesson 01's coin exercise). Naive recursion is exponential; DP is O(amount × coins).

**Longest Common Subsequence (LCS):** the basis of `diff` and version-control merge — a 2D DP on `(i, j)` positions in two sequences, O(m×n).

**Max subarray (Kadane's):** a 1D DP where `dp[i]` = best subarray ending at `i` = `max(nums[i], dp[i-1] + nums[i])` — O(n), a classic interview problem.

**Real systems:** edit distance powers spell-checkers and DNA sequence alignment; DP appears in query planners (Module 15), resource allocation, and text justification (the algorithm behind LaTeX/word-wrap).

---

# 7. Programming Connection

### Python — memoization the easy way (built-in cache)
```python
from functools import lru_cache
@lru_cache(maxsize=None)               # ✅ automatic memoization on the arguments (the state)
def fib(n): return n if n < 2 else fib(n-1) + fib(n-2)
print(fib(100))                        # instant — O(n), no recomputation (vs naive O(2ⁿ))
```

### Recognizing state → writing the recurrence (the skill)
```python
# Unique paths in an m×n grid (only move right/down):
from functools import lru_cache
def unique_paths(m, n):
    @lru_cache(maxsize=None)
    def ways(r, c):                    # STATE = (row, col)
        if r == 0 or c == 0: return 1  # base: only one way along the edges
        return ways(r-1, c) + ways(r, c-1)   # RECURRENCE: from above or from the left
    return ways(m-1, n-1)
print(unique_paths(3, 3))              # 6
```

### Tabulation with space optimization (Step 6)
```python
def climb_stairs(n):                   # O(n) time, O(1) space
    a, b = 1, 1
    for _ in range(n-1): a, b = b, a + b
    return b
print(climb_stairs(5))                 # 8
```

### Watch recursion depth (memoization uses the stack — Module 5 l.03)
```python
import sys
# Deep top-down DP can hit Python's recursion limit (~1000) → RecursionError.
# ✅ use TABULATION (iterative) for large inputs to avoid stack overflow (lesson 01 / Module 5 l.03)
```

> **Unifying idea:** DP turns exponential recursion into polynomial time by **identifying overlapping subproblems (the state), writing a recurrence, and caching each subproblem's answer once** — trading memory for time (lesson 01). Master the recipe (Step 1) and the patterns (Step 5), and most DP problems become mechanical.

---

# 8. Complexity Representation

Fibonacci across approaches (the DP payoff, lesson 01):
```
   Approach          │ Time    │ Space  │ n=50 behavior
   ──────────────────┼─────────┼────────┼─────────────────────────
   naive recursion   │ O(2ⁿ)   │ O(n)   │ ~10^10 calls → freezes
   memoized (top-down)│ O(n)    │ O(n)   │ 50 computations → instant
   tabulated (bottom-up)│ O(n)  │ O(n)   │ 50 iterations → instant
   space-optimized   │ O(n)    │ O(1)   │ instant, minimal memory
   → complexity = (# distinct states) × (work per state). For Fibonacci: n states × O(1) = O(n).
```

---

# 9. Common Misconceptions

**❌ "DP is just recursion."**
✅ DP is recursion (or iteration) **plus caching of overlapping subproblems**. Plain recursion without reuse (like naive Fibonacci) is exponential; the *memoization/tabulation* is what makes it DP (Section 3).

**❌ "Every recursive problem is a DP problem."**
✅ DP needs **overlapping subproblems** AND **optimal substructure** (Section 1). If subproblems don't repeat (e.g., merge sort's halves are distinct), it's divide-and-conquer, not DP — caching wouldn't help.

**❌ "Top-down and bottom-up have different complexity."**
✅ Same **time complexity** (same states computed once). They differ in style: memoization uses the **call stack** (risk of overflow) and computes only needed states; tabulation is iterative and easier to space-optimize (Section 3).

**❌ "DP always needs a big 2D table."**
✅ Many DPs are 1D, and most can be **space-optimized** to O(1) or O(one row) by keeping only recent states (Step 6). Table size = the state space, which you can often shrink.

**❌ "Greedy and DP are interchangeable."**
✅ Greedy makes locally-best choices and works only when the problem has the greedy-choice property; **DP considers all subproblem combinations** and is needed when greedy fails (lesson 01). DP is more general (but slower); greedy is faster when it applies.

**❌ "The hard part is coding DP."**
✅ The hard part is **recognizing it's DP and defining the state + recurrence** (Steps 1–3). Once those are clear, the memoization/tabulation code is mechanical.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is dynamic programming and when does it apply? (Two properties.)
2. Memoization vs tabulation — the difference?
3. Why is memoized Fibonacci O(n) but naive O(2ⁿ)?

**Intermediate**
4. What is a "state" in DP, and how do you find it?
5. Solve climbing stairs / coin change / unique paths with DP.
6. When is DP needed instead of greedy? (Lesson 01.)

**Advanced**
7. Explain the 0/1 knapsack recurrence and its complexity (and why "pseudo-polynomial").
8. Explain edit distance / LCS and their real-world uses.
9. How do you space-optimize a DP (e.g., knapsack to 1D)?
10. Top-down recursion overflows the stack on large input — how do you fix it? (Tabulation — Module 5 l.03.)

---

# 11. Practice Questions

**Conceptual**
1. State the two properties a problem needs for DP, with an example of each.
2. Why does DP "trade memory for time"? (Lesson 01.)

**Identify the state/recurrence**
3. For "min coins to make amount N," what is the state and the recurrence?
4. For grid paths (right/down only), what is the state and recurrence?

**Complexity**
5. What's the time/space of the 2D edit-distance DP? Can space be reduced? *(O(mn) time; O(min(m,n)) space)*

**Reasoning**
6. Why does naive recursion for Fibonacci recompute so much, and how does caching fix it?
7. A top-down DP crashes with RecursionError on n=1e6. Diagnose and fix.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Fill a DP table for climbing stairs, n=5 (values 1,1,2,3,5,8).
2. Write the state and recurrence for the "house robber" problem (can't rob adjacent houses).
3. Trace the edit-distance table for "cat" → "cut".
4. Convert a memoized solution to bottom-up tabulation for climbing stairs.

---

# 13. Programming Exercises (Python)

**1 — Coin change (min coins) — knapsack-family DP:**
```python
def min_coins(coins, amount):
    INF = float('inf')
    dp = [0] + [INF]*amount            # dp[a] = min coins to make amount a
    for a in range(1, amount+1):
        for c in coins:
            if c <= a: dp[a] = min(dp[a], dp[a-c] + 1)
    return dp[amount] if dp[amount] != INF else -1
print(min_coins([1,3,4], 6))          # 2 (3+3)
```

**2 — Longest Common Subsequence (the diff engine):**
```python
def lcs(a, b):
    m, n = len(a), len(b)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(1, m+1):
        for j in range(1, n+1):
            dp[i][j] = dp[i-1][j-1] + 1 if a[i-1]==b[j-1] else max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
print(lcs("ABCBDAB", "BDCAB"))        # 4
```

**3 — Max subarray (Kadane's, 1D DP):**
```python
def max_subarray(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)          # dp: best ending here = extend or restart
        best = max(best, cur)
    return best
print(max_subarray([-2,1,-3,4,-1,2,1,-5,4]))   # 6
```

**4 — Space-optimize the knapsack to 1D:**
```python
def knapsack_1d(weights, values, cap):
    dp = [0]*(cap+1)
    for i in range(len(weights)):
        for c in range(cap, weights[i]-1, -1):   # iterate RIGHT-TO-LEFT (0/1 constraint)
            dp[c] = max(dp[c], values[i] + dp[c - weights[i]])
    return dp[cap]
print(knapsack_1d([1,3,4], [15,20,30], 4))   # 35 — O(cap) space instead of O(n×cap)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Forgetting to memoize (exponential blowup):**
```python
def f(n): return 1 if n<2 else f(n-1)+f(n-2)   # ❌ O(2ⁿ) — recomputes subproblems (lesson 01)
from functools import lru_cache
@lru_cache                                      # ✅ add memoization → O(n)
def f(n): return 1 if n<2 else f(n-1)+f(n-2)
```

**2 — Wrong knapsack iteration order (0/1 vs unbounded):**
```python
# ❌ iterating capacity LEFT-TO-RIGHT in the 1D knapsack lets you reuse an item (unbounded, not 0/1)
# ✅ iterate RIGHT-TO-LEFT so each item is used at most once (Step: knapsack_1d)
```

**3 — Missing/incorrect base cases:**
```python
# ❌ edit distance without dp[i][0]=i and dp[0][j]=j → wrong answers
# ✅ initialize base cases (empty-string transformations) before the main loops (Step 4)
```

**4 — Stack overflow on deep top-down DP:**
```python
# ❌ recursive memoization on n=10^6 → RecursionError (call stack limit — Module 5 l.03)
# ✅ use bottom-up tabulation (iterative) for large state spaces (Section 3)
```

---

# 15. Summary

- **Dynamic programming** solves problems with **overlapping subproblems** + **optimal substructure** by computing each subproblem **once** and reusing it — turning exponential brute force into polynomial time (lesson 01), trading memory for time.
- Two styles, same complexity: **memoization** (top-down recursion + cache; uses the call stack — Module 5 l.03) and **tabulation** (bottom-up iterative table; no recursion, easy to space-optimize).
- The **recipe**: (1) confirm it's DP, (2) define the **state**, (3) write the **recurrence + base cases**, (4) memo or tabulate, (5) complexity = **(# states) × (work per state)**, (6) optimize space.
- Master the **patterns** (1D, 2D grid, knapsack family, interval, tree DP) — recognizing the pattern gives you the state/recurrence. Classic examples: Fibonacci, coin change, knapsack, edit distance, LCS, Kadane's.
- Most DPs can be **space-optimized** by keeping only recent states (Fibonacci → O(1); knapsack → O(capacity)).

---

# 16. Key Takeaways

1. **DP = recursion + caching of overlapping subproblems** — the caching is what collapses exponential into polynomial (lesson 01).
2. **The hard part is the state + recurrence, not the code** — nail those and memo/tabulation is mechanical.
3. **Memoization and tabulation have equal time complexity** — choose by clarity, recursion-depth limits (tabulation avoids stack overflow), and space optimization.
4. **Space-optimize by keeping only needed states** — often O(1) or O(one row), with better cache behavior (Module 7).
5. **Recognize DP patterns** (knapsack, grid, two-string, interval) — the top interview and real-world skill (diff, spell-check, alignment, planning).

---

# 17. Next Deep-Dive Connection

DP works on linear/grid states; another huge algorithmic domain is **graphs** — networks of nodes and edges (maps, social networks, dependencies, the web itself). Traversing and finding paths in graphs is a core skill with its own set of algorithms.

Next: **[03 - Graph Algorithms in Depth](./03%20-%20Graph%20Algorithms%20in%20Depth.md)** — BFS/DFS, shortest paths (Dijkstra, Bellman-Ford), topological sort, minimum spanning trees, and union-find — the algorithms behind routing, scheduling, dependency resolution, and network analysis.

> **DP (here) optimizes over overlapping subproblems; graph algorithms (next) traverse and optimize over networks.** Together they are the algorithmic heart of Module 16 — and both rely on the data structures of Module 17 (heaps, queues, adjacency lists).

---

## Answers to Section 11
- **Q3:** State = `amount` (a). Recurrence: `dp[a] = min over coins c of (dp[a - c] + 1)` for `c ≤ a`; base `dp[0] = 0`.
- **Q4:** State = `(row, col)`. Recurrence: `dp[r][c] = dp[r-1][c] + dp[r][c-1]` (from above or left); base: edges = 1 (only one path).
- **Q5:** O(m×n) time; O(m×n) space naively, reducible to **O(min(m,n))** by keeping just two rows.
- **Q6:** Naive Fibonacci re-solves the same `fib(k)` in different branches of the recursion tree (overlapping subproblems) → exponential calls; caching computes each `fib(k)` **once** → O(n).
- **Q7:** Top-down recursion hit the **call-stack limit** (Module 5 l.03 / lesson 01). Fix: rewrite as **bottom-up tabulation** (iterative) so there's no recursion depth.
