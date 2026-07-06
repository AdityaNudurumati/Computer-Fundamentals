# CPU Internals (Module 6)

Why real CPUs are *fast* — and why some code is mysteriously slow. This is where deep **performance intuition** (the kind top companies test) lives.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [CPU Internals](./01%20-%20CPU%20Internals.md) | Pipelining & hazards, branch prediction, out-of-order & superscalar execution, register renaming, SIMD, hardware-friendly code, and the Spectre/Meltdown security twist |
| 02 | [Pipelining & Hazards Deep Dive](./02%20-%20Pipelining%20and%20Hazards%20Deep%20Dive.md) | The 5-stage pipeline, CPI, the three hazard types, forwarding vs stalls (load-use), control hazards & prediction/flush, pipeline depth tradeoff, and pipeline-friendly code |
| 03 | [Caches & Cache-Aware Code](./03%20-%20Caches%20and%20Cache-Aware%20Code.md) | Cache lines, set-associativity (tag/index/offset), the three C's of misses, LRU & write-back, prefetching, coherence, and cache-aware coding (loop order, blocking, SoA) |
| 04 | 🛠️ [Project — Pipeline, Branch Predictor & Cache Benchmark](./04%20-%20Project%20-%20Pipeline%20and%20Cache%20Benchmark.md) | **Build it:** a 5-stage pipeline simulator (hazards/CPI), a 2-bit branch predictor, and real benchmarks measuring the sorted-vs-unsorted branch effect and sequential-vs-random cache effect on your machine |

## Where this sits in the roadmap

```
   Computer Architecture (done)
   →  MODULE 6: CPU Internals   ← you are here
      MODULE 7: Memory Hierarchy ...
```

> **The one idea to carry forward:** *Throughput comes from overlap and parallelism, not a faster single instruction.* Branch predictability and memory access patterns often dominate real performance — hence a **sorted array sums faster** than an unsorted one running identical code.
