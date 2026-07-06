# Project — Cache & Virtual-Memory Simulator

> **Hands-on project for Module 7 ([Memory Hierarchy](./01%20-%20Memory%20Hierarchy.md)).** You'll build a **set-associative cache simulator** (hits/misses/eviction) and a **virtual-memory simulator** (page table + TLB + page faults) — modeling the mechanisms behind the performance effects you *measured* in the Module 6 project. Prerequisites: Memory Hierarchy lessons 01–03, Module 6 project (cache benchmark).

---

# 1. Project Overview

Two connected builds: (1) a **cache simulator** that models a set-associative cache with LRU eviction, reporting hit/miss rates for different access patterns (lesson 01/Module 6 l.03); and (2) a **virtual-memory simulator** with a multi-level-style page table, a **TLB**, and **page-fault** handling with LRU frame eviction (lesson 02). Then you'll use them to *explain* why sequential access hits and random access misses (the effect you measured in the Module 6 project).

**Why this cements Module 7:** the lessons explained the memory hierarchy (01), virtual memory/paging/TLB (02), and cache-aware design (03) — and the Module 6 project *measured* the effects. Here you *build the mechanisms* that cause them, so hit/miss rates, TLB hits, and page faults become numbers you compute from an access trace.

> **The payoff:** you'll turn "sequential access is faster because of cache lines and locality" into a simulator that *shows* the hit rate difference — the mechanism behind the measurement.

---

# 2. Learning Objectives

- Simulate a **set-associative cache**: address → tag/index/offset, hit/miss, **LRU eviction**, cache lines (lesson 01/Module 6 l.03).
- Measure **hit/miss rates** for sequential vs random vs strided access (lesson 01).
- Simulate **virtual→physical translation**: page number/offset, a **page table**, a **TLB**, and **page faults** with frame eviction (lesson 02).
- Connect miss rates to the **AMAT** formula and to real performance (lesson 03).

---

# 3. Prerequisites

- Memory Hierarchy lessons 01 (hierarchy/locality/cache lines), 02 (virtual memory/paging/TLB), 03 (AMAT/cache-aware).
- Module 6 project (you measured these effects; now you model them).

---

# 4. What You'll Build (spec)

```
   CACHE SIMULATOR:
     Cache(size, line_size, associativity) with LRU per set.
     access(address) → "HIT" or "MISS" ; tracks totals; report hit_rate().
     address split: [ tag | set index | block offset ] (Module 6 l.03)

   VIRTUAL-MEMORY SIMULATOR:
     VM(page_size, num_frames, tlb_size)
     translate(virtual_addr) → (physical_addr, "TLB_HIT" | "PAGE_TABLE_HIT" | "PAGE_FAULT")
     page table (virtual page → frame), a TLB (recent translations, LRU), page faults evict LRU frame.

   EXPERIMENTS: run sequential / random / strided access traces through both; report hit rates,
     TLB hits, and page faults → explain the Module 6 benchmark results (lesson 03).
```

---

# 5. Architecture / Design

```
   CACHE: address → (tag, set_index, offset).  Each SET holds `associativity` lines (ways) with LRU.
     access: compute set → is the tag present (valid) there? HIT : MISS (load line, evict LRU if full).
     one MISS loads a whole LINE → the next (line_size/word) accesses in that line are HITS (spatial locality).

   VIRTUAL MEMORY (lesson 02):
     virtual addr → (page number, offset).  Translate page number via:
       TLB (fast cache of translations) → miss → page table → not present → PAGE FAULT (load, evict LRU frame).
     physical addr = frame << page_bits | offset.

   EXPERIMENTS feed access traces (sequential/random/strided) → both simulators → hit/miss/fault counts
     that mirror the Module 6 timings (lesson 03: more misses = slower).
```

---

# 6. Step-by-Step Build

### Milestone 1 — Address breakdown (tag / index / offset — Module 6 l.03)

```python
import math

class Cache:
    def __init__(self, total_size, line_size, associativity):
        self.line_size = line_size
        self.assoc = associativity
        self.num_lines = total_size // line_size
        self.num_sets = self.num_lines // associativity
        self.offset_bits = int(math.log2(line_size))
        self.index_bits = int(math.log2(self.num_sets))
        self.sets = [[] for _ in range(self.num_sets)]   # each set = list of tags (MRU at end = LRU order)
        self.hits = self.misses = 0

    def _split(self, addr):
        offset = addr & (self.line_size - 1)
        index = (addr >> self.offset_bits) & (self.num_sets - 1)
        tag = addr >> (self.offset_bits + self.index_bits)
        return tag, index, offset
```

### Milestone 2 — Cache access with LRU eviction (lesson 01)

```python
    def access(self, addr):
        tag, index, _ = self._split(addr)
        s = self.sets[index]
        if tag in s:                       # HIT
            s.remove(tag); s.append(tag)   # move to MRU (most-recently-used) end
            self.hits += 1
            return "HIT"
        # MISS: load the line; evict LRU (front) if the set is full (lesson 01)
        self.misses += 1
        if len(s) >= self.assoc:
            s.pop(0)                        # evict least-recently-used
        s.append(tag)
        return "MISS"

    def hit_rate(self):
        total = self.hits + self.misses
        return round(100 * self.hits / total, 1) if total else 0.0

# (add these methods to the Cache class from Milestone 1)
```

### Milestone 3 — Measure access patterns (sequential vs random vs strided — lesson 01/03)

```python
import random

def run_pattern(cache, addresses):
    for a in addresses: cache.access(a)
    return cache.hit_rate()

WORD = 4
N = 100_000
# 32 KB cache, 64-byte lines, 8-way (a realistic-ish L1)
def fresh(): return Cache(total_size=32*1024, line_size=64, associativity=8)

seq   = [i * WORD for i in range(N)]                       # sequential → cache-line reuse (lesson 01)
rand  = [random.randrange(N) * WORD for _ in range(N)]     # random → mostly misses
strided = [(i * 64) % (N*WORD) for i in range(N)]          # big stride → 1 word per line (waste)

print("sequential hit rate:", run_pattern(fresh(), seq))    # HIGH (~1 miss per 16 words)
print("random hit rate:    ", run_pattern(fresh(), rand))   # LOW (many misses)
print("strided hit rate:   ", run_pattern(fresh(), strided))# LOW (each access a new line)
# → mirrors the Module 6 benchmark: sequential hits, random/strided miss (lesson 01/03)
```

### Milestone 4 — Virtual memory: page table + TLB + page faults (lesson 02)

```python
class VirtualMemory:
    def __init__(self, page_size=4096, num_frames=64, tlb_size=8):
        self.page_bits = int(math.log2(page_size))
        self.num_frames = num_frames
        self.page_table = {}        # virtual page -> frame
        self.tlb = []               # recent (vpage, frame), LRU order
        self.tlb_size = tlb_size
        self.frames = []            # allocated virtual pages, LRU order (for eviction)
        self.stats = {"TLB_HIT": 0, "PT_HIT": 0, "PAGE_FAULT": 0}

    def translate(self, vaddr):
        vpage = vaddr >> self.page_bits
        offset = vaddr & ((1 << self.page_bits) - 1)
        # 1) TLB lookup (fast, lesson 02)
        for entry in self.tlb:
            if entry[0] == vpage:
                self.stats["TLB_HIT"] += 1
                frame = entry[1]
                return (frame << self.page_bits) | offset
        # 2) page table
        if vpage in self.page_table:
            self.stats["PT_HIT"] += 1
            frame = self.page_table[vpage]
        else:
            # 3) PAGE FAULT: allocate a frame (evict LRU page if full — lesson 02)
            self.stats["PAGE_FAULT"] += 1
            if len(self.frames) >= self.num_frames:
                victim = self.frames.pop(0)             # evict LRU page
                frame = self.page_table.pop(victim)
            else:
                frame = len(self.frames)
            self.page_table[vpage] = frame
            self.frames.append(vpage)
        self._tlb_insert(vpage, frame)
        return (frame << self.page_bits) | offset

    def _tlb_insert(self, vpage, frame):
        self.tlb = [e for e in self.tlb if e[0] != vpage]
        self.tlb.append((vpage, frame))
        if len(self.tlb) > self.tlb_size: self.tlb.pop(0)   # LRU evict
```

---

# 7. Reference Implementation

Put the `Cache` and `VirtualMemory` classes in `mem_sim.py`, then a `main()` running the access-pattern experiments through both:

```python
def main():
    print("=== CACHE (32KB, 64B lines, 8-way) ===")
    for name, pat in [("sequential", seq), ("random", rand), ("strided", strided)]:
        print(f" {name:12} hit rate: {run_pattern(fresh(), pat)}%")

    print("=== VIRTUAL MEMORY (4KB pages, 64 frames, 8-entry TLB) ===")
    for name, pat in [("sequential", seq), ("random", rand)]:
        vm = VirtualMemory()
        for a in pat[:50000]: vm.translate(a)
        print(f" {name:12} {vm.stats}")   # sequential → few page faults, high TLB hits; random → more faults

if __name__ == "__main__":
    main()
```

---

# 8. Testing / Verification

```python
def test():
    # A line fetched on the first access → subsequent same-line accesses are HITS (spatial locality)
    c = Cache(total_size=1024, line_size=64, associativity=2)
    assert c.access(0) == "MISS"          # cold miss loads the line
    assert c.access(4) == "HIT"           # same 64-byte line → hit
    assert c.access(60) == "HIT"          # still same line
    assert c.access(64) == "MISS"         # next line → miss
    # Sequential hit rate >> random hit rate (the core lesson)
    assert run_pattern(fresh(), seq) > run_pattern(fresh(), rand)
    # VM: re-accessing the same page → TLB hit; new pages → faults
    vm = VirtualMemory(page_size=4096, num_frames=4, tlb_size=2)
    vm.translate(0); vm.translate(100)     # same page 0
    assert vm.stats["PAGE_FAULT"] == 1 and vm.stats["TLB_HIT"] >= 1
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **AMAT calculator** (lesson 03): given your simulated miss rate + L1/RAM latencies, compute `AMAT = hit_time + miss_rate × miss_penalty` and relate it to the Module 6 timings.
2. **Multi-level cache** (L1 → L2 → RAM, lesson 01): a miss falls through to L2; report per-level hit rates and combined AMAT.
3. **Row-major vs column-major matrix trace** (lesson 03): generate the address trace of iterating a 2D array both ways; show the hit-rate difference that explains the row/column benchmark.
4. **Thrashing demo** (lesson 02): shrink `num_frames` below the working set and watch page faults explode.
5. **Associativity study:** vary associativity (direct-mapped → 8-way) on a conflict-heavy pattern; show conflict misses drop as associativity rises (lesson 01's three C's).
6. **Cache-line-size study:** vary line size; observe the tradeoff (bigger lines → more spatial-locality hits but more wasted transfer on random access).

---

# 10. Common Pitfalls

- **Powers of two:** total size, line size, and set count should be powers of 2 so the bit-splitting (`log2`) works cleanly.
- **LRU bookkeeping:** on a HIT you must move the entry to the MRU position, or LRU eviction becomes wrong (the "recently used" order drifts).
- **Offset vs index vs tag:** offset = within-line bits (line_size), index = which set (num_sets), tag = the rest. Mixing them up breaks hit detection (Module 6 l.03).
- **VM ≠ cache:** the cache simulates *data* caching (lesson 01); the VM simulates *address translation* + paging (lesson 02). Every real access uses both (TLB translate → cache lookup) — Module 7 l.02's "access gauntlet."
- **Simulator ≠ real hardware:** it models *why* misses happen; absolute cycle counts aren't real (use the Module 6 benchmark for real timings). They complement each other.

---

# 11. What This Teaches (concept callbacks)

- **Cache lines & locality (lesson 01/Module 6 l.03):** one miss loads a whole line → subsequent same-line accesses hit (your test proves it) → sequential beats random, exactly the Module 6 benchmark result.
- **The three C's & associativity (lesson 01):** the associativity stretch goal shows conflict misses; shrinking the cache shows capacity misses.
- **Virtual memory (lesson 02):** you built page-number/offset splitting, a page table, a **TLB**, and **page faults** with LRU eviction — the address-translation machinery; the thrashing demo shows working-set > frames.
- **AMAT (lesson 03):** miss rates from your sim feed the AMAT formula, connecting hit rate → average access time → the real timings you measured (Module 6).

---

# 12. Next Project Connection

You've simulated the cache and virtual memory — mechanisms the *OS manages* (the OS builds page tables and handles page faults, lesson 02). The next project climbs into the OS itself: you'll build a **CPU scheduler simulator** that decides which process runs when — the other half of how the OS shares the machine.

Next: **[Operating Systems — Project: CPU Scheduler Simulator](../08%20-%20Operating%20Systems/04%20-%20Project%20-%20CPU%20Scheduler%20Simulator.md)** — implement FCFS, Round Robin, priority, and a multilevel feedback queue; measure turnaround/waiting time and see the tradeoffs the OS lessons described.

> **You simulated the memory system the OS manages (here); next you build the OS's CPU scheduler.** The projects cross from hardware into system software.

---

## Notes
The cache/VM simulators are **deterministic** (given a trace) so tests pass reliably. The *point* is comparing **hit/miss/fault rates across access patterns** — sequential should dominate random, mirroring the empirical Module 6 project. Together the two projects give you both the **measurement** (Module 6) and the **mechanism** (Module 7) of memory performance.
