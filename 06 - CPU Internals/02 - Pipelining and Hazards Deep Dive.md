# Pipelining & Hazards Deep Dive — How CPUs Overlap Instructions

> **Deep-dive 02 of Module 6 ([CPU Internals](./01%20-%20CPU%20Internals.md)).** Lesson 01 surveyed pipelining, prediction, and out-of-order. Here we go deep on the **pipeline itself** — its stages, the three hazard types, and exactly how forwarding, stalls, and prediction keep it full. Prerequisites: Module 6 lesson 01, Module 5 lessons 02–03 (instructions, the stack), Module 4 lesson 03 (the clock/FSM).

---

# 1. Definition

### What is pipelining, precisely?

**Pipelining** is an implementation technique where the CPU splits instruction processing into **stages**, each handled by separate hardware, so that **multiple instructions are in flight at once** — each at a different stage — like an assembly line. It increases **throughput** (instructions completed per unit time) without speeding up any single instruction.

> **Recall the key distinction (lesson 01):**
> - **Latency:** time for *one* instruction to finish (all its stages).
> - **Throughput:** instructions finished *per second*.
> Pipelining improves **throughput**, not latency — a single instruction still passes through every stage.

### Why does pipelining exist? Why not run one instruction fully, then the next?

Recall from Module 4 lesson 03 that an instruction takes several steps (fetch, decode, execute…), each using *different* hardware (the fetch unit, decoder, ALU). If the CPU ran one instruction completely before starting the next, then while the ALU executes, the fetch unit and decoder sit **idle** — most of the chip is wasting most of the time.
```
   Without pipelining (5 stages, each 1 cycle):
   instr1: F D E M W                    ← 5 cycles
   instr2:           F D E M W          ← starts only after instr1 fully done
   → 2 instructions take 10 cycles; each stage's hardware is used only 1/5 of the time.

   With pipelining: overlap them → a new instruction finishes almost every cycle.
```
The clock can only tick so fast (Module 4 lesson 03: limited by the slowest stage's settling time). So to go faster, do **more useful work per tick** by keeping every stage busy. That's pipelining — the single biggest reason modern CPUs achieve ~several instructions per cycle.

> **Why a Software Engineer needs this:** pipelining (and its hazards) explains why *the arrangement* of your instructions matters — why an unpredictable branch or a tight dependency chain slows a hot loop even with the same instruction count. This is the mechanism behind "why is my loop slow?" performance intuition tested at top companies.

---

# 2. Real-world Analogy

### The "car wash" analogy (deeper than lesson 01's laundromat)

A car wash has stations: **rinse → soap → scrub → wax → dry** (5 stages). Each car passes through all five.

- **Naïve:** one car goes through all 5 stations before the next enters. 5 cars × 5 min/station = a car finishes every 25 min of total occupancy — 4 stations always idle.
- **Pipelined:** as car 1 moves to soap, car 2 enters rinse. Once "full," a car exits every 5 minutes. Same per-car time (25 min latency), but **5× throughput**.
- **A hazard:** if the wax station needs the *previous* car's custom wax choice before it can start (a **dependency**), it must **wait** — a bubble in the line. If a car might need to be pulled out for a redo (a **branch** you guessed wrong), you may have to **flush** the cars behind it and restart.

The car wash *is* the pipeline: stages, overlap for throughput, and stalls/flushes when work depends on unfinished results or wrong guesses.

---

# 3. Internal Working

### The classic 5-stage RISC pipeline (recap + depth)

```
   IF  Instruction Fetch  — read the instruction from I-cache; PC += size (Module 4 lesson 03)
   ID  Instruction Decode — decode opcode, read source registers (Module 5 lesson 02)
   EX  Execute            — ALU computes / address calculation (Module 4 lesson 02)
   MEM Memory access      — load/store to D-cache if needed
   WB  Write Back         — write the result into the destination register
```
Each stage has its own hardware and a **pipeline register** (flip-flops, Module 4 lesson 03) that passes an instruction's partial results to the next stage on each clock edge. With overlap:
```
   Cycle:    1    2    3    4    5    6    7    8    9
   I1:      IF   ID   EX  MEM   WB
   I2:           IF   ID   EX  MEM   WB
   I3:                IF   ID   EX  MEM   WB
   I4:                     IF   ID   EX  MEM   WB
   I5:                          IF   ID   EX  MEM   WB
                     ▲ steady state: one instruction COMPLETES every cycle (WB column)
```

### Why "one per cycle" is the ideal (and CPI)

> **New word — "CPI (Cycles Per Instruction)":** average clock cycles to complete one instruction. Ideal pipelined CPI = **1** (one finishes each cycle). Hazards raise CPI above 1 (stalls); superscalar (lesson 01) can push it *below* 1 (several per cycle). Real performance ≈ instructions × CPI × cycle-time.

### The three hazard types (why the pipeline stalls)

Hazards are situations where the next instruction can't proceed in the next cycle:
```
   1. DATA HAZARD:    an instruction needs a result not yet produced by an earlier one.
   2. CONTROL HAZARD: a branch — the CPU doesn't yet know which instruction comes next.
   3. STRUCTURAL HAZARD: two instructions need the same hardware resource in the same cycle.
```
These are the "friction" that keeps real CPUs below the ideal. The rest of this lesson is how each is handled.

---

# 4. Step-by-Step Explanation

### Step 1 — Data hazard (the most common)

```
   add r1, r2, r3    ; r1 is computed in EX, written back in WB
   sub r4, r1, r5    ; needs r1 in ITS EX — but r1 isn't in the register file until WB!

   Cycle:    1    2    3    4    5
   add:     IF   ID   EX  MEM   WB   ← r1 ready at end of WB (cycle 5)
   sub:          IF   ID   EX  ...   ← sub's EX is cycle 4, needs r1 NOW → hazard!
```

**Fix A — Forwarding (bypassing):** route the ALU's result *directly* from where it's produced (end of EX) to the next instruction's EX input, without waiting for WB:
```
   add's EX result ──forward──▶ sub's EX input   → no stall needed! (extra wires + a MUX)
```
Most data hazards are solved by forwarding, invisibly, in hardware.

**Fix B — Stall (a bubble)** when forwarding can't help — classically a **load** whose value isn't ready until after MEM:
```
   ld  r1, [r2]     ; value available only after MEM (cycle 4)
   add r3, r1, r4   ; needs r1 in its EX → must WAIT one cycle (insert a bubble)
   Cycle:  ld:  IF ID EX MEM WB
           add:    IF ID ⊘  EX MEM WB     ⊘ = bubble (pipeline stalled 1 cycle)
   → This is the "load-use hazard." Compilers reorder code to fill that slot with useful work.
```

### Step 2 — Control hazard (branches)

When a branch (`if`/loop, Module 5 lesson 02) is fetched, the CPU doesn't know the *next* instruction's address until the branch resolves (in EX). But it can't leave the pipeline empty for several cycles:
```
   cmp r1, r2
   je  target        ; taken or not? unknown until EX resolves the comparison
   ???               ; which instruction do we FETCH next cycle??
```

**Fix — Branch prediction (lesson 01):** guess the outcome and **speculatively** fetch/execute down the predicted path:
```
   Predict correctly → no stall (the guessed instructions were the right ones).
   Predict wrong      → FLUSH the speculatively-started instructions and restart on the
                        correct path → the misprediction penalty (~pipeline-depth cycles).
```
> **This is why branch predictability dominates hot-loop performance (lesson 01's sorted-array effect):** a 95%+ accurate predictor makes branches nearly free; a 50/50 branch flushes constantly.

### Step 3 — Structural hazard

Two instructions need the same unit at once — e.g., a single memory port that both IF (fetch) and MEM (load) want in the same cycle:
```
   Fix: duplicate the resource. Real CPUs have SEPARATE instruction and data caches
        (the split-cache / modified-Harvard design — Module 1 lesson 03's von Neumann fix)
        so IF and MEM don't collide. Also multiple ALUs, multiple ports, etc.
```

### Step 4 — Pipeline depth: the tradeoff

```
   Deeper pipeline (more, shorter stages) → each stage is faster to settle → HIGHER CLOCK.
   BUT: a misprediction flushes MORE stages → BIGGER penalty; more hazards to manage.
   Historical extreme: Pentium 4 had ~20-31 stages (high GHz, but costly mispredicts).
   Modern designs (~14-19 stages) balance clock speed vs misprediction cost.
   → "More GHz" often came from deeper pipelines — but with diminishing returns (lesson 01).
```

### Step 5 — Superscalar + out-of-order interplay (bridge to lesson 01)

Pipelining runs one instruction per stage; **superscalar** widens the pipeline to fetch/decode/execute *several* per cycle (multiple ALUs), and **out-of-order** execution runs independent later instructions while an earlier one stalls (e.g., on a load or cache miss — Module 7):
```
   Pipelining:    overlap stages of consecutive instructions (throughput ~1/cycle).
   Superscalar:   multiple pipelines side by side (throughput >1/cycle).
   Out-of-order:  reorder to keep units busy during stalls; retire in program order (lesson 01).
   → Together they hide hazards and memory latency, pushing real CPI below 1.
```

### Step 6 — How software cooperates (actionable, ties to lesson 01)

You can't change the microarchitecture, but you can feed it well:
```
   • Reduce dependency chains: independent operations pipeline/superscale better
     (e.g., sum into multiple accumulators, then combine — breaks the serial chain).
   • Make branches predictable: sort data, hoist invariant conditions, or go branchless
     (Module 6 lesson 01's abs() trick) for hot 50/50 branches.
   • Keep hot code/data in cache (lesson 03) so MEM stages don't stall on RAM (Module 7).
   • Let the compiler reorder (it fills load-use bubbles) — don't fight it with -O0 in hot paths.
```

---

# 5. Visual Diagrams

### Pipeline filling and steady state

```
   Cycle:  1   2   3   4   5   6   7
   I1:    IF  ID  EX MEM  WB
   I2:        IF  ID  EX MEM  WB
   I3:            IF  ID  EX MEM  WB
                       ▲ pipeline full → one WB (completion) every cycle → CPI≈1
```

### Data hazard + forwarding vs stall

```
   Forwarding (ALU→ALU, no stall):
     add: IF ID EX─┐MEM WB
     sub:    IF ID EX←┘ ...   ← r1 forwarded from add's EX to sub's EX

   Load-use stall (bubble):
     ld:  IF ID EX MEM─┐WB
     add:    IF ID ⊘   EX←┘...  ← must wait; load value ready only after MEM
```

### Control hazard: predict, and flush on miss

```
   je target (predicted TAKEN):
     fetch target-path instrs speculatively ─┐
     branch resolves in EX ────── correct? ──┤── yes → keep going (no penalty)
                                              └── no  → FLUSH speculated instrs, restart (~penalty)
```

---

# 6. Examples

**Throughput math:** 1000 independent instructions on a 5-stage pipeline ≈ 1000 + 4 = ~1004 cycles (fill + drain), vs ~5000 unpipelined — nearly **5× throughput** (Module 6 lesson 01).

**Forwarding saves the day:** `a = b + c; d = a + e;` has a data hazard (d needs a), but forwarding sends the first ALU result straight into the second's EX — no stall.

**Load-use bubble:** `x = arr[i]; y = x + 1;` — `y` needs `x` right after the load, forcing a 1-cycle stall unless the compiler slots an independent instruction between them.

**Misprediction cost (lesson 01's sorted array):** summing values `> 128` over a random array mispredicts ~50% of the time; each miss flushes ~15–20 stages. Sorting makes the branch predictable → far fewer flushes → dramatically faster, *same instructions*.

---

# 7. Programming Connection

### Break dependency chains for the pipeline/superscalar
```python
# Dependency chain: each add waits for the previous sum (serializes → poor pipelining)
def sum_chain(a):
    s = 0
    for x in a: s += x            # serial dependency on s
    return s

# Parallel accumulators: independent partial sums pipeline/superscale better (in C/JIT langs)
def sum_parallel(a):
    s0 = s1 = s2 = s3 = 0
    for i in range(0, len(a) - 3, 4):
        s0 += a[i]; s1 += a[i+1]; s2 += a[i+2]; s3 += a[i+3]   # 4 independent chains
    return s0 + s1 + s2 + s3
# (In Python the interpreter dominates; the effect is dramatic in C/Rust/JIT — the CPU
#  can execute the independent adds in parallel across pipeline/superscalar units.)
```

### Make branches predictable (the sorted-array effect, lesson 01)
```python
import random, time
data = [random.randint(0,255) for _ in range(2_000_000)]
def total(a):
    s = 0
    for v in a:
        if v >= 128: s += v      # the branch whose predictability matters
    return s
t=time.time(); total(data);       print("unsorted:", time.time()-t)
data.sort()
t=time.time(); total(data);       print("sorted  :", time.time()-t)   # faster (predictable)
```

### Let the compiler schedule (fill load-use bubbles)
```bash
# -O2 lets the compiler REORDER instructions to fill stall slots and expose parallelism.
gcc -O2 hot.c    # vs -O0 which emits naive, hazard-prone code in hot loops
```

> **Unifying idea:** the CPU pipelines the assembly from Module 5 lesson 02. Your job is to give it *predictable branches* and *independent work* so hazards rarely stall it — the software side of Module 6.

---

# 8. Pipeline/State Representation

A hazard-and-forward trace with pipeline registers holding partial results:
```
   Program:  add r1,r2,r3   |   sub r4,r1,r5   (sub depends on r1)

   Cycle │ IF        │ ID        │ EX              │ MEM      │ WB
   ──────┼───────────┼───────────┼─────────────────┼──────────┼──────
     1   │ add       │           │                 │          │
     2   │ sub       │ add       │                 │          │
     3   │           │ sub       │ add (r1=r2+r3)  │          │      ← r1 produced here
     4   │           │           │ sub (uses r1 ◀forwarded from cycle-3 EX) │
   → Without forwarding, sub's EX (cycle 4) would need r1 from add's WB (cycle 5) → stall.
     Forwarding wires the cycle-3 EX result into the cycle-4 EX input. No bubble.
```
Each column's contents live in **pipeline registers** (flip-flops, Module 4 lesson 03) clocked every cycle — the pipeline is itself sequential logic carrying instructions stage to stage.

---

# 9. Common Misconceptions

**❌ "Pipelining makes each instruction faster."**
✅ It improves **throughput** (instructions/second), not single-instruction **latency**. One instruction still traverses every stage (lesson 01).

**❌ "A stall/bubble means the CPU stopped."**
✅ A bubble delays *one* dependent instruction by a cycle or two; the pipeline keeps moving. Forwarding eliminates most would-be stalls entirely.

**❌ "Branches are the only thing that hurts the pipeline."**
✅ Three hazard types: **data** (dependencies — mostly fixed by forwarding), **control** (branches — fixed by prediction), **structural** (resource conflicts — fixed by duplicating units). Data hazards are the most frequent.

**❌ "Deeper pipelines are always better/faster."**
✅ Deeper allows higher clocks but makes mispredictions costlier (more stages to flush) and adds complexity — a tradeoff, not a free win (Step 4).

**❌ "Instruction count is what determines speed."**
✅ Real time ≈ instructions × **CPI** × cycle-time. Hazards, mispredictions, and cache misses (lesson 03) change CPI dramatically — arrangement matters as much as count.

**❌ "The compiler's reordering breaks my program."**
✅ The compiler (and out-of-order CPU) preserve *observable* single-threaded behavior; they reorder only independent work to reduce stalls (lesson 01). Trust `-O2` in hot paths.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is pipelining and how does it improve performance?
2. Latency vs throughput — which does pipelining improve?
3. What are the classic pipeline stages?

**Intermediate**
4. What are the three types of hazards? Give an example of each.
5. What is forwarding/bypassing and what problem does it solve?
6. What is a load-use hazard and why does it cause a stall?

**Advanced**
7. Explain the pipeline-depth tradeoff (clock speed vs misprediction penalty).
8. What is CPI? What makes it go above 1 or below 1?
9. How do pipelining, superscalar, and out-of-order execution combine? (Lesson 01.)
10. How can you write code that pipelines well (branch predictability, dependency chains)?

---

# 11. Practice Questions

**Conceptual**
1. Explain why running one instruction fully before the next wastes the hardware.
2. Why does a mispredicted branch cost roughly the pipeline depth in cycles?

**Analysis**
3. Identify the hazard: `ld r1,[r2]` then `add r3,r1,r4`. How is it handled?
4. Identify the hazard: `add r1,r2,r3` then `mul r4,r1,r5`. Stall or forward?

**Numerical**
5. A 5-stage pipeline runs 200 independent instructions with no stalls — about how many cycles? *(~204)*
6. If a branch mispredicts (penalty 16 cycles) 200,000 times, how many cycles wasted? *(3.2M)*

**Reasoning**
7. Rewrite `s+=a[i]` accumulation to expose instruction-level parallelism.
8. Why does sorting an array before a threshold-based sum speed it up? (Lesson 01.)

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a 5-stage pipeline for 4 instructions; mark the cycle where steady state begins.
2. Insert a bubble for a load-use hazard between `ld r1,[r2]` and `add r3,r1,r4`.
3. Show how forwarding removes the stall between `add r1,...` and `sub ...,r1,...`.
4. Given a 14-stage pipeline, estimate the misprediction penalty and explain why depth matters.

---

# 13. Programming Exercises (Python)

**1 — Feel branch prediction (sorted vs unsorted):**
```python
import random, time
N = 3_000_000
data = [random.randint(0, 255) for _ in range(N)]
def total(a):
    s = 0
    for v in a:
        if v >= 128: s += v
    return s
t=time.time(); total(data);  print("unsorted:", round(time.time()-t,3))
data.sort()
t=time.time(); total(data);  print("sorted  :", round(time.time()-t,3))
```

**2 — Simulate a simple pipeline with stalls:**
```python
def simulate(instrs):
    # instrs: list of dicts {"name":.., "reads":set(), "writes":str}
    ready_at = {}                      # register -> cycle its value is available (after WB)
    cycle = 0; completions = []
    for i, ins in enumerate(instrs):
        start = i                       # ideal: one per cycle (IF staggered)
        ex_cycle = start + 2            # EX at start+2 (after IF, ID)
        # data hazard: must wait if a source isn't ready by EX
        need = max([ready_at.get(r, 0) for r in ins["reads"]] + [ex_cycle])
        stall = max(0, need - ex_cycle)
        finish = ex_cycle + stall + 2   # + MEM, WB
        ready_at[ins["writes"]] = finish
        completions.append((ins["name"], stall))
    return completions
prog = [{"name":"ld r1","reads":set(),"writes":"r1"},
        {"name":"add r3=r1+r4","reads":{"r1"},"writes":"r3"}]  # load-use hazard
print(simulate(prog))   # add shows a stall > 0
```

**3 — Parallel accumulators (measure in a compiled/JIT context, conceptual in Python):**
```python
def sum4(a):
    s0=s1=s2=s3=0; n=len(a)
    for i in range(0, n - n % 4, 4):
        s0+=a[i]; s1+=a[i+1]; s2+=a[i+2]; s3+=a[i+3]
    return s0+s1+s2+s3+sum(a[n - n%4:])
print(sum4(list(range(100))))   # 4950
```

---

# 14. Debugging Exercises (conceptual)

**1 — Unpredictable branch in a hot loop:**
```python
# ❌ a data-dependent 50/50 branch inside a million-iteration loop → constant mispredicts
for v in data:
    if is_special(v): total += v
# ✅ if possible, sort/group so the branch is predictable, or make it branchless
```

**2 — Long dependency chain limiting throughput:**
```c
// ❌ each iteration depends on the previous (serial) → underuses superscalar/pipeline
for (i=0;i<n;i++) acc = acc * x + a[i];   // Horner-style: strictly serial
// ✅ where math allows, split into independent partial results, then combine
```

**3 — Fighting the optimizer in hot paths:**
```
# ❌ compiling hot code at -O0 (naive, hazard-prone, no reordering) then blaming the CPU
# ✅ use -O2/-O3 so the compiler schedules instructions to avoid stalls (Module 11)
```

---

# 15. Summary

- **Pipelining** overlaps instruction **stages** (IF/ID/EX/MEM/WB) so a new instruction completes almost every cycle — improving **throughput**, not single-instruction **latency**. Ideal **CPI ≈ 1**.
- **Hazards** keep the pipeline below ideal: **data** (dependencies — mostly fixed by **forwarding**, sometimes a **stall/bubble** as in load-use), **control** (branches — fixed by **prediction**, with a flush penalty on mispredicts), **structural** (resource conflicts — fixed by duplicating units, e.g., split I/D caches).
- **Pipeline depth** trades higher clock speed against costlier mispredictions. **Superscalar** (multiple pipelines) and **out-of-order** execution (lesson 01) push CPI below 1 and hide memory latency.
- **You cooperate** by making branches predictable, breaking dependency chains, keeping data in cache (lesson 03), and letting the compiler schedule (`-O2`).
- Real time ≈ **instructions × CPI × cycle-time** — arrangement (hazards, mispredicts, misses) matters as much as instruction count.

---

# 16. Key Takeaways

1. **Throughput comes from overlap** — every stage stays busy; a single instruction isn't faster.
2. **Data hazards are the common case**, usually erased by forwarding; load-use is the classic unavoidable stall.
3. **Branch predictability dominates hot loops** — the deep reason behind the sorted-array speedup.
4. **Pipeline depth is a clock-vs-penalty tradeoff**, and superscalar/out-of-order build on pipelining to exceed 1 IPC.
5. **Write pipeline-friendly code**: predictable branches, independent operations, cache-resident data, and trust `-O2`.

---

# 17. Next Deep-Dive Connection

The pipeline runs beautifully — until the MEM stage asks for data that isn't in cache and must wait ~200 cycles for RAM (Module 7's memory wall). At that point even a perfect pipeline stalls. The single biggest real-world performance factor is therefore **the cache**: keeping the data the pipeline needs close by.

Next: **[03 - Caches, Prefetching & Cache-Aware Code](./03%20-%20Caches%20and%20Cache-Aware%20Code.md)** — how CPU caches work in detail (lines, sets, associativity, eviction), hardware prefetching, and how to write code that keeps the pipeline fed instead of stalling on memory — connecting Module 6 to Module 7.

---

## Answers to Section 11
- **Q3:** A **load-use data hazard**; handled by a 1-cycle **stall** (bubble) since the loaded value isn't ready until after MEM (forwarding alone can't cover it); compilers reorder to fill the slot.
- **Q4:** A **data hazard**, but handled by **forwarding** (add's EX result routed to mul's EX input) — no stall needed.
- **Q5:** ~200 + 4 = **204** cycles (fill/drain a 5-stage pipeline).
- **Q6:** 200,000 × 16 = **3,200,000** cycles wasted on flushes.
- **Q7:** Use multiple independent accumulators (`s0..s3`) summing strided elements, then add them — the partial sums have no dependency on each other, so the CPU runs them in parallel.
- **Q8:** Sorting makes the `>= threshold` branch predictable (all false then all true), so the predictor rarely misses → far fewer pipeline flushes → faster, despite identical work (lesson 01).
