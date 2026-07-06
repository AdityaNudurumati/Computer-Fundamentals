# Caches & Cache-Aware Code — Keeping the Pipeline Fed

> **Deep-dive 03 of Module 6 ([CPU Internals](./01%20-%20CPU%20Internals.md)).** Lesson 02 showed the pipeline stalls when the MEM stage waits on memory. Here we go deep on **how CPU caches actually work** and how to write code that stays cache-resident. This bridges Module 6 → Module 7 (which covers the whole hierarchy + virtual memory). Prerequisites: Module 6 lessons 01–02, Module 7 lesson 01 (the hierarchy overview), Binary lesson 07.

---

# 1. Definition

### What is a CPU cache (precisely)?

A **CPU cache** is a small, very fast memory *inside/next to* the CPU that automatically holds **copies of recently and nearby-used data and instructions** from RAM, so the CPU can access them in a few cycles instead of the ~200 cycles a RAM trip costs (Module 7's memory wall).

> **Recall the hierarchy (Module 7 lesson 01):** registers → **L1 → L2 → L3 cache** → RAM → disk. This lesson zooms into the **cache levels' internal design and behavior** — the part that most directly keeps the Module 6 pipeline fed.

> **Key distinction from Module 7:** Module 7 covers the *whole* hierarchy and *virtual memory*. This lesson is specifically about **CPU cache mechanics** (lines, sets, associativity, eviction, prefetching) and **writing cache-aware code** — the CPU-internals view.

### Why do caches exist? Why does the pipeline demand them?

From lesson 02, the pipeline completes ~one instruction per cycle — *if* data is available. But a load from RAM costs ~200 cycles. Without a cache, the MEM stage would stall the whole pipeline on nearly every memory access, wasting the fast CPU you built in lessons 01–02.

Caches exploit **locality** (Module 7): programs reuse recent data (temporal) and nearby data (spatial). A small fast cache captures the vast majority (>90%) of accesses, so the pipeline rarely waits. **The cache is what makes a fast pipelined CPU actually fast on real code.**

> **Why a Software Engineer needs this:** cache behavior is *the* dominant factor in real performance — often more than Big-O constants (Module 16). Understanding lines, associativity, and access patterns lets you write code that's 2–10× faster with the *same algorithm*, just by cooperating with the cache.

---

# 2. Real-world Analogy

### The "chef's counter vs the walk-in freezer" analogy

A chef (the pipelined CPU) works at a small counter (the cache). Ingredients live in a walk-in freezer far away (RAM):
- Walking to the freezer for each item (RAM access) is slow — the chef stands idle (pipeline stall).
- So the chef grabs a **whole tray of related ingredients** at once (a **cache line** — you don't fetch one egg, you grab the carton) and keeps them on the counter.
- While cooking one dish, the chef keeps reusing counter items (**temporal locality**) and reaches for adjacent ones already on the tray (**spatial locality**).
- The counter is small; when it fills, the chef clears the **least-recently-used** tray to make room (**eviction / LRU**).
- A smart assistant notices the chef working through trays in order and **pre-fetches the next tray** before it's asked for (**hardware prefetching**).

Cook in a way that reuses the counter and works through trays in order → the chef never walks to the freezer → maximum speed. That's cache-aware code.

---

# 3. Internal Working

### Cache lines — the unit of transfer

The cache never stores single bytes; it stores fixed-size blocks called **cache lines**, typically **64 bytes**. A miss fetches the whole line from RAM (or the next level).
```
   Access one int (4 bytes) at address A → the CPU loads the entire 64-byte line
   containing A → the 15 neighboring ints come along "for free" (spatial locality).
   → This is WHY sequential access is fast: after 1 miss, the next 15 are hits.
```

### Cache organization: sets, ways, associativity

A cache is divided into **sets**; each set holds several **ways** (line slots). An address maps to exactly one set; within that set it can occupy any way:
```
   An address is split into 3 parts:
   [  TAG   |  SET INDEX  |  OFFSET  ]
      │          │            └─ which byte within the 64-byte line
      │          └─ which SET this line maps to
      └─ identifies WHICH line (compared against stored tags to detect a hit)

   Direct-mapped:   1 way per set  → each address has exactly ONE possible slot (simple, more conflicts).
   Fully associative: any line anywhere → no conflict misses, but expensive to search.
   Set-associative (real CPUs, e.g. 8-way): a middle ground → each set has 8 slots.
```

### Hit, miss, and the three C's (Module 7, deepened)

```
   HIT:  the line is present → ~4 cycles (L1). MISS: fetch from L2/L3/RAM (slower).
   Three kinds of miss:
     COMPULSORY (cold): first-ever access to a line — unavoidable.
     CAPACITY:          working set > cache size → useful lines get evicted then re-needed.
     CONFLICT:          too many hot addresses map to the SAME set (they evict each other,
                        even though the cache isn't full) — an associativity/mapping problem.
```

### Eviction policy (LRU)

When a set is full and a new line must enter, one must be **evicted**. The common policy is **LRU (Least Recently Used)** — drop the line untouched longest, betting on temporal locality. (Real caches use LRU approximations for speed.)

### Write policies (how writes reach RAM)

```
   WRITE-BACK (common): write only to the cache; mark the line "dirty"; write to RAM later
        (on eviction). Fast; fewer RAM writes.
   WRITE-THROUGH: write to cache AND RAM immediately. Simpler, more RAM traffic.
   → Write-back is why a value can be "written" but not yet in RAM (relevant to
     multi-core visibility — Module 9's memory model, and coherence below).
```

### Hardware prefetching

The CPU watches access patterns and **prefetches** lines it predicts you'll need — especially for sequential/strided access — hiding miss latency before you even ask:
```
   Detects "you're reading arr[0], arr[16], arr[32]..." (stride) → fetches ahead.
   → Another reason sequential access screams and random access crawls: prefetchers
     can't predict random addresses.
```

### Cache coherence (multi-core — bridge to Module 9)

With multiple cores each having their own L1/L2, the same memory can be cached in several places. **Coherence protocols (e.g., MESI)** ensure that when one core writes, others don't keep stale copies — the hardware basis of the memory-visibility issues you reason about with locks/atomics in Module 9.

---

# 4. Step-by-Step Explanation

### Step 1 — Anatomy of a cache access

```
   CPU wants address A:
   1. Split A into TAG | SET INDEX | OFFSET.
   2. Go to the set given by SET INDEX.
   3. Compare A's TAG against the tags stored in that set's ways.
   4. Match (and valid) → HIT → return the byte at OFFSET (~4 cycles for L1).
      No match → MISS → fetch the 64-byte line from L2/L3/RAM, install it (evicting LRU
      if the set is full), then return the data. (Tens to ~200 cycles.)
```

### Step 2 — Why sequential access is fast (cache line reuse)

```
   Summing arr[0..N] of 4-byte ints, 64-byte lines (16 ints/line):
     arr[0]  → MISS → loads arr[0..15] into a line.
     arr[1..15] → HITS (already in the line). Then arr[16] → MISS → loads next line...
   → 1 miss per 16 elements + prefetching → ~fully cache-served → pipeline never waits.
```

### Step 3 — Why random/strided access is slow

```
   Accessing arr[random_index] each time:
     almost every access → different line → MISS → ~200 cycle RAM trip → pipeline stalls.
   Large strides (e.g., every 64th element) also waste each line (use 1 of 16 ints) and
   defeat the prefetcher.
   → Same number of operations, but 10–50× slower due to misses (Module 7's core lesson).
```

### Step 4 — The row-major vs column-major effect (mechanism, Module 7)

A 2D array is stored row-by-row (C/Python). The access order decides cache behavior:
```
   Row-major storage:  a[0][0] a[0][1] ... a[0][N] a[1][0] ...  (contiguous by row)
   Row traversal (j inner): sequential in memory → cache-line reuse → FAST
   Col traversal (i inner): jumps N elements each step → new line each time → SLOW (misses)
   → Swapping two loop lines can be several times faster — pure cache mechanics.
```

### Step 5 — Conflict misses and data layout

```
   If many hot arrays are spaced by a power-of-two that maps them to the SAME set,
   they evict each other (conflict misses) even with cache to spare.
   Fixes: adjust sizes/padding, use Struct-of-Arrays (Module 7), or blocking (Step 6).
```

### Step 6 — Cache blocking/tiling (a key optimization)

For operations over big data (matrix multiply), process **cache-sized blocks** so each block is reused fully before eviction:
```
   Naive matrix multiply: streams whole rows/columns → data evicted before reuse → misses.
   Tiled: split matrices into small tiles that FIT in cache; multiply tile-by-tile so each
          loaded tile is reused many times before eviction.
   → Same O(n³) work, but often 2–5× faster from drastically fewer cache misses.
```

### Step 7 — Practical cache-aware coding rules

```
   1. Access memory SEQUENTIALLY / contiguously (arrays, right loop order) — Module 7.
   2. Keep the WORKING SET small (fit hot data in cache; block/tile big computations).
   3. Prefer contiguous structures (arrays) over pointer-chasing ones (linked lists — Module 17).
   4. Group fields you use together; consider Struct-of-Arrays for bulk field processing (Module 7).
   5. Align/pad to avoid false sharing across cores (multi-threaded — Module 9).
```

---

# 5. Visual Diagrams

### Address breakdown and set lookup

```
   Address:  [   TAG   |  SET INDEX  |  OFFSET (6 bits = 64B line) ]
                             │
                             ▼
   Set 5:  [ way0: tag,data ][ way1: tag,data ]...[ way7 ]   ← 8-way set-associative
             compare A's TAG against each way's tag → hit if match (and valid)
```

### Cache line fetch (spatial locality)

```
   Access arr[5] (miss) → load the whole 64-byte line:
   [ arr[0] arr[1] ... arr[15] ]   ← arr[5]'s neighbors arrive free
   Next: arr[6], arr[7]... = HITS.  (1 miss buys 16 sequential hits.)
```

### Row vs column traversal (mechanism)

```
   Memory (row-major):  a[0][0] a[0][1] a[0][2] | a[1][0] a[1][1] ...
   Row loop (j inner):  ───▶───▶───▶  sequential → cache line reuse → FAST
   Col loop (i inner):  ─────────────▶ jump a whole row → new line each step → SLOW
```

---

# 6. Examples

**Sequential vs random sum:** summing a 100M-element array in order is often 5–10× faster than summing it in random order — identical additions, but sequential enjoys line reuse + prefetching while random misses constantly (Step 2 vs 3).

**Loop-order flip:** a 4000×4000 matrix sum with the contiguous index innermost vs outermost can differ several-fold — the classic row-major-vs-column-major effect (Step 4).

**Linked list vs array:** traversing 10M items in a contiguous array crushes traversing them as a scattered linked list (pointer chasing = a miss per node), despite equal O(n) (Module 17).

**Struct-of-Arrays:** a physics loop that only needs `x` coordinates runs far faster if all `x`s are contiguous (SoA) than if interleaved with `y,z,mass` (AoS) that pollute each cache line (Module 7).

---

# 7. Programming Connection

### Measure the sequential-vs-strided gap
```python
import time
N = 8_000_000
data = list(range(N))
# Sequential (cache-friendly): line reuse + prefetch
t=time.time(); s=sum(data);                        print("sequential:", round(time.time()-t,3))
# Large stride (cache-hostile): each access likely a new line
t=time.time(); s=sum(data[i] for i in range(0, N, 64)); print("strided  :", round(time.time()-t,4))
```

### Row-major vs column-major (NumPy makes it dramatic)
```python
import numpy as np, time
n = 4000
a = np.ones((n, n))              # C-order (row-major)
t=time.time(); a.sum(axis=1);    print("row-wise (contiguous):", round(time.time()-t,3))
t=time.time(); a.sum(axis=0);    print("col-wise (strided)   :", round(time.time()-t,3))
```

### Contiguous vs pointer-chasing (Module 17)
```python
# Array/list: contiguous → cache-friendly.  Linked structure: scattered → cache misses.
# (See Module 17 lesson 01's array-vs-linked-list benchmark — same principle, cache mechanics.)
```

### C: cache-aware loop order
```c
// FAST: j inner matches row-major layout → sequential → cache-line reuse
for (int i=0;i<N;i++) for (int j=0;j<N;j++) sum += a[i][j];
// SLOW: i inner strides by a full row each step → cache miss per access
for (int j=0;j<N;j++) for (int i=0;i<N;i++) sum += a[i][j];
```

> **Unifying idea:** the cache silently decides whether the fast pipeline (lessons 01–02) actually runs fast. Your access *patterns* — sequential, contiguous, small working set — are how you keep it fed. This is the CPU-internals half of Module 7's locality lessons.

---

# 8. Cache-State Representation

Tracing a small cache (2 sets, 2-way, 64-byte lines) over a sequential scan of ints:
```
   Access arr[0] (addr → set 0): MISS (cold) → load line L0 (arr[0..15]) into set0/way0
   Access arr[1..15]:            HITS (all in L0)
   Access arr[16] (→ set 1):     MISS → load line L1 (arr[16..31]) into set1/way0
   Access arr[17..31]:           HITS
   → miss rate ≈ 1/16 for sequential; the prefetcher may even make arr[16] a hit.

   Contrast random access:
   Access arr[938], arr[12], arr[7701]...: each likely a different line → MISS each → stalls
```
Each line carries a **tag** (to verify identity), a **valid** bit, and (for write-back) a **dirty** bit — the metadata behind Step 1's hit/miss check.

---

# 9. Common Misconceptions

**❌ "The cache stores individual bytes/variables I ask for."**
✅ It stores **64-byte lines**. Touching one byte pulls in its neighbors — which is *why* spatial locality and sequential access matter.

**❌ "Cache is something I program or manage directly."**
✅ CPU caches are **automatic and transparent** — you can't address them. You *cooperate* via access patterns and data layout; you don't allocate into them.

**❌ "Big-O is all that matters for speed."**
✅ Two equal-Big-O programs can differ 10× from cache behavior (sequential vs random, array vs linked list). Constants and locality — driven by the cache — often dominate (Module 16).

**❌ "A cache miss is a small penalty."**
✅ An L1 hit is ~4 cycles; a miss to RAM is ~200 — more than 100 arithmetic ops. Misses in a hot loop dominate runtime and stall the pipeline (lesson 02).

**❌ "More cache always fixes performance."**
✅ Helps capacity misses, but conflict misses (bad mapping/layout) and random access patterns still hurt. Fixing the *access pattern* often beats waiting for bigger cache.

**❌ "Write-back means my write is immediately in RAM."**
✅ Write-back keeps it in cache (dirty) until eviction — relevant to multi-core visibility and coherence (Module 9). The write isn't in RAM yet.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a CPU cache and why does it exist? (Ties to the pipeline, lesson 02.)
2. What is a cache line and why is it ~64 bytes?
3. What's the difference between a cache hit and a miss?

**Intermediate**
4. Explain temporal vs spatial locality and how the cache exploits each. (Module 7.)
5. Why is sequential array access faster than random access?
6. Why is row-major traversal faster than column-major? (Mechanism.)

**Advanced**
7. Explain set-associativity, tags, and the three types of misses (compulsory/capacity/conflict).
8. What is cache blocking/tiling and when does it help?
9. What is hardware prefetching and why does it favor sequential access?
10. What is cache coherence (MESI) and how does it relate to multi-threaded memory visibility? (Module 9.)

---

# 11. Practice Questions

**Conceptual**
1. Why does the fast pipeline (lesson 02) *require* a cache to be fast on real code?
2. Explain the three C's of cache misses with an example of each.

**Numerical**
3. With 64-byte lines and 8-byte doubles, how many doubles per line? *(8)* Miss rate for a sequential scan? *(~1/8)*
4. L1 hit = 4 cycles, RAM = 200 cycles. If a loop has a 90% hit rate, average access cost? *(0.9×4 + 0.1×200 = 23.6 cycles)*

**Reasoning**
5. A matrix operation is slow; swapping two nested loops makes it 4× faster. Explain.
6. Why can an O(n²) cache-friendly algorithm beat an O(n log n) pointer-chasing one for moderate n? (Module 16.)

**Prediction**
7. Summing an array sequentially vs in random order — which is faster and by roughly how much, and why?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Split a 32-bit address into tag/set-index/offset for a cache with 64-byte lines and 64 sets.
2. For 64-byte lines and 4-byte ints, mark which of arr[0..17] cause misses in a sequential scan. *(arr[0], arr[16])*
3. Rewrite a column-major loop into row-major and explain the cache benefit.
4. Compute average access time for hit rates of 95% and 50% (L1=4, RAM=200 cycles).

---

# 13. Programming Exercises (Python)

**1 — Measure the working-set / cache-size effect (stride sweep):**
```python
import time
def touch(size_kb, reps=200):
    n = size_kb * 1024 // 8
    data = [0] * n
    t = time.time()
    for _ in range(reps):
        for i in range(0, n, 8):   # touch ~one element per cache line
            data[i] += 1
    return round(time.time() - t, 3)
for kb in (16, 256, 4096, 32768):  # crosses L1 → L2 → L3 → RAM
    print(kb, "KB:", touch(kb))     # time-per-access jumps as you exceed each cache level
```

**2 — Sequential vs random access:**
```python
import random, time
N = 5_000_000
data = list(range(N))
idx_seq = list(range(N))
idx_rnd = idx_seq[:]; random.shuffle(idx_rnd)
for name, idx in [("sequential", idx_seq), ("random", idx_rnd)]:
    t=time.time(); s=sum(data[i] for i in idx); print(name, round(time.time()-t,3))
```

**3 — Row-major vs column-major (NumPy):**
```python
import numpy as np, time
a = np.ones((4000, 4000))
t=time.time(); a.sum(axis=1); print("rows:", round(time.time()-t,3))   # contiguous → fast
t=time.time(); a.sum(axis=0); print("cols:", round(time.time()-t,3))   # strided → slower
```

---

# 14. Debugging Exercises (conceptual)

**1 — Column-major loop tanking performance:**
```c
// ❌ i inner over a row-major array → a cache miss almost every iteration
for (j...) for (i...) total += a[i][j];
// ✅ put the contiguous index innermost
for (i...) for (j...) total += a[i][j];
```

**2 — Linked list for a hot traversal:**
```python
# ❌ pointer-chasing a linked structure in a hot loop → a cache miss per node
# ✅ use a contiguous array/list for traversal-heavy workloads (Module 17)
```

**3 — Blaming the CPU for a memory-bound loop:**
```
# ❌ "one core is pegged at 100%, I need a faster CPU"
# The pipeline is stalling on cache misses (lesson 02 + this lesson), not computing.
# ✅ improve locality: sequential access, smaller working set, blocking/tiling.
```

---

# 15. Summary

- A **CPU cache** holds copies of recently/nearby-used memory so the pipelined CPU (lesson 02) rarely stalls on RAM (~200 cycles). It's what makes a fast pipeline fast on real code.
- Caches transfer **64-byte lines** (so touching one byte caches its neighbors — spatial locality), are organized into **set-associative** sets/ways addressed by **tag | set-index | offset**, and evict via **LRU**.
- **Misses** come in three C's: compulsory (cold), capacity (working set too big), conflict (bad mapping). **Hardware prefetching** hides latency for sequential/strided access.
- **Access patterns decide performance:** sequential/contiguous access + a small **working set** → mostly hits; random/strided access or pointer-chasing → misses that stall the pipeline. The **row-major vs column-major** effect is pure cache mechanics.
- **Cache-aware techniques:** right loop order, contiguous structures (arrays > linked lists), **blocking/tiling** big computations, Struct-of-Arrays, and alignment (to avoid false sharing, Module 9).
- **Write-back** and **cache coherence (MESI)** underlie multi-core memory visibility (Module 9).

---

# 16. Key Takeaways

1. **The cache is what keeps the pipeline fed** — without it, the fast CPU stalls on nearly every memory access.
2. **Data moves in 64-byte lines** — sequential, contiguous access is king; random access and pointer chasing are the enemy.
3. **Access pattern often beats Big-O constants** — the same algorithm can be 2–10× faster by cooperating with the cache (Module 16).
4. **You don't manage the cache; you cooperate** via layout and loop order — blocking/tiling and SoA are the power tools.
5. **This is the CPU-internals view of Module 7's locality** — and the mechanism behind lesson 01's "sorted array / memory-bound" performance effects.

---

# 17. Next Deep-Dive Connection

🎉 **Module 6 is now deep.** You understand how instructions overlap and reorder (01–02) and how caches keep them fed (03) — the full story of *why* a modern CPU is fast and where it stalls.

But caches are only part of the memory story. Above the caches sits **virtual memory** — the OS+CPU illusion that gives each program its own private, large address space, backed by page tables and the TLB, spilling to disk when needed. That's the next module's deep-dive territory.

Next: **Module 7 — [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/)** deep-dives (virtual memory/paging/TLB in depth, and cache design & performance engineering), which zoom out from CPU caches to the full hierarchy and the address-translation machinery the OS manages (Module 8).

> **Caches keep the pipeline fed; virtual memory keeps programs isolated and lets them use more memory than exists.** Together they complete the picture of how data reaches the CPU. 🧠

---

## Answers to Section 11
- **Q3:** 64/8 = **8 doubles per line**; sequential scan miss rate ≈ **1/8** (one miss per line, then 7 hits).
- **Q4:** 0.9×4 + 0.1×200 = 3.6 + 20 = **23.6 cycles** average — one miss in ten dominates the cost.
- **Q5:** Swapping the loops changed a strided (column, cache-missing) traversal into a sequential (row, cache-line-reusing) one → far fewer misses → ~4× faster, same work.
- **Q6:** For moderate n, the cache-friendly O(n²) touches contiguous memory (hits + prefetch) while the O(n log n) pointer-chases (a miss per node); the miss penalty (~200 cyc) can outweigh the extra operations (Module 16).
- **Q7:** Sequential is faster, typically ~5–10×, because it reuses cache lines and benefits from prefetching; random access misses on nearly every access, stalling the pipeline (~200-cycle RAM trips).
