# Project — Pipeline Simulator, Branch Predictor & Cache-Effect Benchmark

> **Hands-on project for Module 6 ([CPU Internals](./01%20-%20CPU%20Internals.md)).** You'll simulate a pipelined CPU with hazards, build a branch predictor, and — the highlight — **measure the real "sorted array is faster" branch and cache effects on your own machine**. Prerequisites: CPU Internals lessons 01–03, Module 5 project (MiniCPU), Module 7 lesson 01.

---

# 1. Project Overview

Three connected builds: (1) a **pipeline simulator** that models the 5-stage pipeline with **data/control hazards**, forwarding, and stalls (lesson 02); (2) a **branch predictor** (lesson 01/02); and (3) **real benchmarks** that *measure* the effects the lessons described — the **sorted-vs-unsorted branch-misprediction** effect (lesson 01) and the **sequential-vs-random cache** effect (lesson 03) — on your actual hardware.

**Why this cements Module 6:** the lessons explained pipelining (02), branch prediction (01/02), and caches (03) — abstract mechanisms you can't normally see. Here you *simulate the pipeline* to understand hazards/CPI, and you *empirically measure* branch and cache effects, turning "the CPU does this" into numbers you produced.

> **The payoff:** you'll *witness* the famous performance phenomena (sorted array faster, sequential access faster) with your own timings — the deepest way to internalize why real code is fast or slow.

---

# 2. Learning Objectives

- Simulate a **5-stage pipeline** and compute **CPI** with and without hazards (lesson 02).
- Model **data hazards** (forwarding vs stalls) and **control hazards** (branch flush) (lesson 02).
- Build a simple **branch predictor** and measure its accuracy (lesson 01/02).
- **Empirically measure** the sorted-vs-unsorted branch effect (lesson 01) and sequential-vs-random cache effect (lesson 03) on real hardware.

---

# 3. Prerequisites

- CPU Internals lessons 01 (pipelining/prediction/SIMD), 02 (pipeline/hazards), 03 (caches).
- Module 5 project (MiniCPU) — the instruction model this pipelines.
- Basic Python; `time` module.

---

# 4. What You'll Build (spec)

```
   1. PIPELINE SIMULATOR: given a list of instructions with register reads/writes, simulate the 5-stage
      pipeline; detect data hazards (forward or stall) and control hazards (branch → flush); report
      total cycles and CPI (lesson 02).
   2. BRANCH PREDICTOR: a 1-bit or 2-bit predictor; feed it a sequence of branch outcomes; report accuracy.
   3. BENCHMARKS (real timings on your machine):
      • sorted vs unsorted array sum-over-threshold → branch predictability (lesson 01)
      • sequential vs random array access → cache locality (lesson 03)
      • NumPy vectorized vs Python loop → SIMD/overhead (lesson 01/06)
```

---

# 5. Architecture / Design

```
   PIPELINE SIM: instructions flow through stages IF→ID→EX→MEM→WB (lesson 02).
     track when each instruction's result is READY (after WB, or forwardable after EX);
     if a later instr needs a not-ready value in its EX → STALL (bubble); a branch → FLUSH penalty.
     cycles = base + stalls + flush penalties ; CPI = cycles / instructions.

   BRANCH PREDICTOR: a state machine per branch (1-bit: last outcome; 2-bit: saturating counter).
     predict → compare to actual → update → tally correct/wrong (misprediction = flush, lesson 02).

   BENCHMARKS: use time.perf_counter to measure identical work under different data orders/access
     patterns → observe branch (lesson 01) and cache (lesson 03) effects as real numbers.
```

---

# 6. Step-by-Step Build

### Milestone 1 — A 5-stage pipeline simulator with hazards (lesson 02)

```python
def simulate_pipeline(instrs, forwarding=True):
    """
    instrs: list of dicts {"reads": set(regs), "writes": reg_or_None, "is_branch": bool}
    Models IF ID EX MEM WB (5 stages). Returns (cycles, CPI).
    """
    STAGES = 5
    ready_at = {}            # register -> cycle its value is available
    completion = 0           # cycle when the last instruction finishes
    issue = 0                # cycle each instruction ENTERS the pipeline (IF)
    stalls = 0
    for i, ins in enumerate(instrs):
        ex_cycle = issue + 2                       # EX happens at issue+2 (after IF, ID)
        # DATA HAZARD: EX needs its source regs; wait until they're ready
        need = ex_cycle
        for r in ins["reads"]:
            avail = ready_at.get(r, 0)
            if not forwarding: avail += 2          # without forwarding, wait until WB (2 later)
            need = max(need, avail)
        bubble = need - ex_cycle
        stalls += bubble
        ex_cycle += bubble
        wb_cycle = ex_cycle + 2                     # MEM, WB
        if ins["writes"]:
            ready_at[ins["writes"]] = ex_cycle     # result forwardable after EX (with forwarding)
        completion = wb_cycle
        issue = issue + 1 + bubble                 # next instruction issues one cycle later (+bubbles)
        # CONTROL HAZARD: a branch flushes the pipeline (assume misprediction penalty here)
        if ins["is_branch"]:
            issue += 2                              # flush penalty (lesson 02, simplified)
            stalls += 2
    cycles = completion + 1
    return cycles, round(cycles / len(instrs), 2), stalls

# Example: a data hazard (add writes R1, sub reads R1)
prog = [
    {"reads": {"R2","R3"}, "writes": "R1", "is_branch": False},  # add R1 = R2+R3
    {"reads": {"R1","R5"}, "writes": "R4", "is_branch": False},  # sub R4 = R1-R5 (needs R1)
]
print("with forwarding:", simulate_pipeline(prog, forwarding=True))
print("without forwarding:", simulate_pipeline(prog, forwarding=False))  # more stalls
```

### Milestone 2 — A branch predictor (lesson 01/02)

```python
class TwoBitPredictor:
    """Saturating 2-bit counter per branch: 0-1 = predict NOT taken, 2-3 = predict taken."""
    def __init__(self): self.state = {}          # branch id -> counter (0..3)
    def predict(self, branch_id):
        return self.state.get(branch_id, 1) >= 2  # >=2 → predict TAKEN
    def update(self, branch_id, taken):
        s = self.state.get(branch_id, 1)
        s = min(3, s + 1) if taken else max(0, s - 1)   # saturate toward the recent trend
        self.state[branch_id] = s

def measure_predictor(outcomes):                   # outcomes: list of bool (taken?)
    p = TwoBitPredictor(); correct = 0
    for t in outcomes:
        if p.predict("b1") == t: correct += 1
        p.update("b1", t)
    return round(100 * correct / len(outcomes), 1)  # accuracy %

import random
predictable = [True]*1000 + [False]*1000           # a loop-like pattern
random_pattern = [random.random() < 0.5 for _ in range(2000)]  # 50/50 (unpredictable)
print("predictable accuracy:", measure_predictor(predictable), "%")   # ~99%+
print("random accuracy:", measure_predictor(random_pattern), "%")     # ~50% (mispredicts constantly)
```

### Milestone 3 — The sorted-vs-unsorted BENCHMARK (branch prediction, lesson 01)

```python
import random, time
N = 3_000_000
data = [random.randint(0, 255) for _ in range(N)]

def sum_over_threshold(arr):
    s = 0
    for v in arr:
        if v >= 128:            # THE branch whose predictability decides speed (lesson 01)
            s += v
    return s

t = time.perf_counter(); sum_over_threshold(data);  unsorted = time.perf_counter() - t
data.sort()                                         # now the branch is predictable
t = time.perf_counter(); sum_over_threshold(data);  sorted_t = time.perf_counter() - t
print(f"unsorted: {unsorted:.3f}s   sorted: {sorted_t:.3f}s   speedup: {unsorted/sorted_t:.2f}x")
# → sorted is faster: the predictor nails the branch (lesson 01). (Python's overhead dampens it;
#   in C the effect is dramatic — try the C stretch goal.)
```

### Milestone 4 — The sequential-vs-random cache BENCHMARK (lesson 03)

```python
import random, time
N = 5_000_000
data = list(range(N))
idx_seq = list(range(N))
idx_rnd = idx_seq[:]; random.shuffle(idx_rnd)      # random access order

def sum_by_index(arr, idx):
    s = 0
    for i in idx: s += arr[i]
    return s

t = time.perf_counter(); sum_by_index(data, idx_seq); seq = time.perf_counter() - t
t = time.perf_counter(); sum_by_index(data, idx_rnd); rnd = time.perf_counter() - t
print(f"sequential: {seq:.3f}s   random: {rnd:.3f}s   slowdown: {rnd/seq:.2f}x")
# → random is slower: cache + TLB misses (lesson 03 / Module 7 l.02). Same operations, worse locality.
```

---

# 7. Reference Implementation

Put Milestones 1–4 in `cpu_bench.py`. A `main()` that runs the pipeline sim (with vs without forwarding), the predictor (predictable vs random), and both benchmarks, printing a summary table:

```python
def main():
    print("=== Pipeline (data hazard) ===")
    prog = [{"reads":{"R2","R3"},"writes":"R1","is_branch":False},
            {"reads":{"R1","R5"},"writes":"R4","is_branch":False}]
    print(" forwarding   :", simulate_pipeline(prog, True))
    print(" no-forwarding:", simulate_pipeline(prog, False))
    print("=== Branch predictor ===")
    import random
    print(" predictable:", measure_predictor([True]*1000+[False]*1000), "%")
    print(" random:     ", measure_predictor([random.random()<0.5 for _ in range(2000)]), "%")
    print("=== Benchmarks (your machine) ===")
    # (call the sorted/unsorted and sequential/random benchmarks here)

if __name__ == "__main__":
    main()
```

---

# 8. Testing / Verification

```python
def test():
    # forwarding should never be SLOWER than no-forwarding
    prog = [{"reads":{"R2"},"writes":"R1","is_branch":False},
            {"reads":{"R1"},"writes":"R3","is_branch":False}]
    fwd_cycles = simulate_pipeline(prog, True)[0]
    nofwd_cycles = simulate_pipeline(prog, False)[0]
    assert fwd_cycles <= nofwd_cycles              # forwarding removes stalls (lesson 02)
    # predictor: predictable pattern beats random
    import random
    pred = measure_predictor([True]*500 + [False]*500)
    rand = measure_predictor([random.random()<0.5 for _ in range(1000)])
    assert pred > rand                              # predictability → accuracy (lesson 01)
    # sum-over-threshold correctness is order-independent (same result sorted or not)
    a = [200, 50, 130, 10, 255]
    assert sum_over_threshold(a) == sum_over_threshold(sorted(a))
    print("logic tests passed (run main() to see real timing effects)")
test()
```
> Note: the *timing* benchmarks are empirical — exact speedups vary by machine and Python version, but the *direction* (sorted faster, sequential faster) should hold. Run them a few times.

---

# 9. Stretch Goals

1. **C version of the benchmarks:** the sorted-vs-unsorted effect is *dramatic* in C (the compiler doesn't dampen it like the Python interpreter). Write the same loop in C, compile with `-O2`, and compare — this is the canonical demonstration (lesson 01).
2. **Working-set cache sweep** (lesson 03): time touching arrays of increasing size (16 KB → 256 KB → 4 MB → 64 MB); watch per-access time jump at each cache-level boundary (L1→L2→L3→RAM).
3. **Branchless version:** rewrite `sum_over_threshold` without the `if` (mask arithmetic, lesson 01) and compare — no branch, no mispredictions.
4. **NumPy/SIMD benchmark** (lesson 01/06): compare a vectorized `np.sum(a[a>=128])` to the Python loop — measure the SIMD/overhead gap.
5. **2-bit vs 1-bit predictor:** compare accuracy on patterns like `T T N T T N...` — 2-bit tolerates occasional flips better.
6. **Superscalar model:** extend the pipeline sim to issue 2 instructions/cycle (lesson 01) and show throughput on independent vs dependent instruction streams.

---

# 10. Common Pitfalls

- **Benchmark noise:** run each timing multiple times; a warm-up run first; close other apps. Absolute numbers vary — compare *relative* (ratios), not absolutes.
- **Python dampens the effects:** the interpreter's per-iteration overhead partly hides branch/cache effects (lesson 01/Module 12). The C stretch goal shows them starkly — that's expected.
- **Pipeline sim is a model, not a cycle-accurate CPU:** it illustrates hazards/CPI conceptually (lesson 02); real CPUs are far more complex (out-of-order, superscalar — lesson 01).
- **Forwarding vs load-use:** most data hazards are fixed by forwarding, but a load-use hazard still stalls (lesson 02); your model simplifies this — note the assumption.
- **Predictor "cold start":** initialize the counter sensibly; early predictions on an unseen branch are guesses.

---

# 11. What This Teaches (concept callbacks)

- **Pipelining & hazards (lesson 02):** you simulated stages, forwarding, stalls, and flushes — and computed **CPI**, seeing why hazards push it above the ideal 1.
- **Branch prediction (lesson 01/02):** your predictor's accuracy on predictable vs random patterns *is* why the sorted-array benchmark is faster — mispredictions cost flushes.
- **Cache locality (lesson 03 / Module 7):** the sequential-vs-random benchmark shows cache + TLB misses dominating identical work — the "memory is the bottleneck" lesson, measured.
- **Throughput vs latency, SIMD (lesson 01):** the NumPy stretch goal shows vectorization/overhead; the pipeline sim shows throughput from overlap.

---

# 12. Next Project Connection

Your benchmarks showed cache misses dominate performance — but the cache is only part of the memory story. Above it sits **virtual memory** (page tables, the TLB) and the whole hierarchy. The next project builds a **cache simulator** and a **virtual-memory/page-table simulator** so you can model *why* those misses happen and how address translation works.

Next: **[Memory Hierarchy — Project: Cache & Virtual-Memory Simulator](../07%20-%20Memory%20Hierarchy/04%20-%20Project%20-%20Cache%20and%20VM%20Simulator.md)** — simulate a set-associative cache (hits/misses/eviction) and a page-table + TLB translating virtual→physical, quantifying the effects you just measured.

> **You measured the effects (here); next you simulate the mechanisms (cache + virtual memory) that cause them.** The projects move from microarchitecture into the memory system.

---

## Notes on Section 8 (empirical results)
The pipeline and predictor *logic* tests are deterministic and should always pass. The **timing benchmarks** depend on your hardware/OS/Python — expect *sorted faster than unsorted* and *sequential faster than random*, but the exact ratios vary. Running the **C stretch goal** makes the branch effect unmistakable (often 3–6×), because a compiled loop isn't dominated by interpreter overhead (lesson 01 / Module 12).
