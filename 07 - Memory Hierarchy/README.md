# Memory Hierarchy (Module 7)

The single biggest real-world performance factor: **how data reaches the CPU.** This module completes the Hardware layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Memory Hierarchy](./01%20-%20Memory%20Hierarchy.md) | Registers→cache→RAM→disk, the memory wall, temporal/spatial locality, cache lines, why data layout beats Big-O constants, and virtual memory (page tables, TLB, page faults, thrashing) |
| 02 | [Virtual Memory, Paging & the TLB](./02%20-%20Virtual%20Memory%20Paging%20and%20the%20TLB.md) | Virtual vs physical addresses, the MMU & multi-level page tables, the TLB, page faults & swapping, thrashing, protection/isolation, copy-on-write, and huge pages |
| 03 | [Cache Design & Performance Engineering](./03%20-%20Cache%20Design%20and%20Performance%20Engineering.md) | AMAT, memory- vs compute-bound & arithmetic intensity, the three levers (pattern/layout/working-set), cache blocking/tiling, AoS vs SoA, false sharing, and measuring before optimizing |
| 04 | 🛠️ [Project — Cache & Virtual-Memory Simulator](./04%20-%20Project%20-%20Cache%20and%20VM%20Simulator.md) | **Build it:** a set-associative cache (tag/index/offset, LRU, hit/miss rates for access patterns) + a virtual-memory simulator (page table, TLB, page faults) explaining the Module 6 benchmark results |

## Where this sits in the roadmap

```
   CPU Internals (done)
   →  MODULE 7: Memory Hierarchy   ← you are here (completes the HARDWARE layer)
      MODULE 8: Operating Systems ...
```

> **The one idea to carry forward:** *Most performance problems are memory problems.* Sequential, contiguous access exploits cache lines and locality; the same algorithm can run 10× faster or slower purely from data layout. Virtual memory is an illusion the OS+CPU maintain for isolation and flexibility — the doorway to the Operating System.
