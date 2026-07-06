# Garbage Collection in Depth — Automatic Memory Management

> **Deep-dive 03 of Module 12 ([Interpreters](./01%20-%20Interpreters.md)).** Lesson 01 introduced GC strategies; lesson 02 built a VM that allocates but never frees. Here we go deep on how managed runtimes automatically reclaim memory. Prerequisites: Module 12 lessons 01–02, Binary lesson 07 (object model), Module 7 (memory), Module 13 (memory models — studied around here).

---

# 1. Definition

### What is garbage collection?

**Garbage collection (GC)** is automatic memory management: the runtime finds objects your program can no longer reach and reclaims their memory, so you never manually `free()` (unlike C — Module 13). "Garbage" = allocated objects that are **unreachable** from the running program.

> **Recall (lesson 01):** managed languages (Python, Java, JavaScript, Go, C#) include a GC; the main strategies are **reference counting**, **mark-and-sweep**, and **generational**. The VM you built (lesson 02) allocated objects — GC is what would reclaim them. This lesson opens the algorithms.

> **New words:**
> - **Reachable:** an object you can get to by following references starting from the **roots**.
> - **Roots:** definitely-live references — global variables, local variables on active call stacks (Module 5 lesson 03), and CPU registers.
> - **Reclaim / collect:** free an unreachable object's memory for reuse.
> - **GC pause (stop-the-world):** time the program is paused while the collector works.

### Why does GC exist? Why not manual memory management?

In C (Module 13), you manually `malloc`/`free`. This is fast and precise but error-prone — three classic, catastrophic bugs:
```
   MEMORY LEAK:     forget to free → memory grows until you run out.
   USE-AFTER-FREE:  use memory after freeing it → corruption / security exploit (Module 20).
   DOUBLE-FREE:     free the same memory twice → corruption / crash.
```
GC eliminates this entire bug class by freeing memory *automatically* when it becomes unreachable — trading some CPU time and control for **safety and productivity** (the manual-vs-GC-vs-ownership tradeoff, Module 13). This is why most modern application languages are garbage-collected.

> **Why a Software Engineer needs this:** GC affects performance (pauses, throughput), memory usage, and latency-critical systems (games, trading). Understanding it explains why "memory leaks" still happen in GC'd languages (retained references), why GC tuning matters, why `del`/nulling helps, and the fundamental safety-vs-control tradeoff between languages (Module 13).

---

# 2. Real-world Analogy

### The "office cleaning crew" analogy

Imagine an office where people leave objects (documents, cups) on desks. A cleaning crew (the GC) periodically decides what to throw away:

- **The rule: keep anything someone can still reach.** Start from the people currently working (the **roots** — active variables/stack) and follow what they're holding, and what *those* things reference, and so on. Everything reachable is **kept**; everything else is **trash** (unreachable) and gets thrown out (reclaimed).
- **Reference counting** = a tally on each object of how many people are holding it; when it hits zero, toss it *immediately*. Simple and prompt — but if two objects hold *each other* (a **cycle**) and nobody else holds either, their tallies never reach zero, so they're never tossed (a leak) — you need a smarter sweep for that.
- **Mark-and-sweep** = periodically the crew pauses everyone (**stop-the-world**), walks from the working people marking everything reachable, then sweeps away all unmarked items — catching cycles.
- **Generational** = most trash is *new* (scratch paper you just used), so the crew cleans the "recent items" area frequently and the "long-term archive" rarely — far more efficient.

The crew's job is exactly GC: keep the reachable, reclaim the rest, as efficiently as possible.

---

# 3. Internal Working

### Reachability: the core principle

All tracing GC is based on **reachability from roots**:
```
   ROOTS (definitely live): globals, locals on active stacks (Module 5 l.03), registers.
   An object is REACHABLE if a path of references leads to it from any root.
   Unreachable objects can NEVER be used again → safe to reclaim.
   (This is why `x = None` can free memory: it drops a reference, possibly making the old
    object unreachable — object model from Binary lesson 07.)
```

### Strategy 1 — Reference counting (CPython's primary GC)

```
   Each object stores a REFERENCE COUNT = how many references point to it (Binary lesson 07).
   • assign a reference → count++    • drop a reference (reassign, del, scope exit) → count--
   • count hits 0 → free the object IMMEDIATELY (and decrement what it referenced → cascade).
   + Prompt (frees ASAP), incremental (no big pause), simple.
   − Overhead on every ref change; NOT THREAD-SAFE without locking (a reason for CPython's GIL,
     lesson 01); and CANNOT collect CYCLES (below).
```

### The cycle problem (why reference counting alone fails)

```
   a = Node(); b = Node(); a.next = b; b.next = a   # a↔b reference each other
   del a; del b                                      # external refs gone, but each still
                                                     # references the other → counts stay 1
   → Unreachable from any root, yet never freed → MEMORY LEAK.
   Fix: CPython adds a separate CYCLE DETECTOR (a mark-sweep-style collector) to find and
        reclaim unreachable cycles. So CPython = reference counting + cycle collection.
```

### Strategy 2 — Mark-and-sweep (tracing; handles cycles)

```
   MARK phase:  start from the roots, traverse ALL reachable objects, MARK each as live.
   SWEEP phase: scan the heap; free every object NOT marked (it's unreachable garbage).
   + Handles cycles (a cycle unreachable from roots is simply never marked → swept).
   − Traditionally STOP-THE-WORLD (pauses the program during collection) → latency spikes.
   − Can fragment the heap (freed gaps scattered) → some collectors COMPACT (below).
```

### Strategy 3 — Generational GC (the efficiency insight; JVM, V8, .NET)

Based on the **generational hypothesis**: *most objects die young* (short-lived temporaries vastly outnumber long-lived data).
```
   Split the heap into a YOUNG generation (new objects) and OLD generation (survivors).
   • Collect the YOUNG gen FREQUENTLY (it's small, mostly garbage → fast, tiny pauses).
   • PROMOTE objects that survive several young collections to the OLD gen.
   • Collect the OLD gen RARELY (a bigger, slower collection).
   → Most collection work happens on the small young gen → far more efficient than scanning
     the whole heap every time. This is what modern high-performance GCs do.
```

### Compaction (fixing fragmentation)

```
   After sweeping, free space is scattered (fragmentation, like Module 10's disk fragmentation).
   COMPACTING/COPYING collectors MOVE live objects together → contiguous free space →
   fast allocation (just bump a pointer) + better cache locality (Module 7).
   (Copying collectors copy survivors to a new region and abandon the old — common for young gens.)
```

### GC pauses and the throughput-vs-latency tradeoff

```
   "Stop-the-world" pauses freeze the program during (parts of) collection → latency spikes.
   • Batch/throughput GCs: fewer, longer pauses; maximize total work done.
   • Low-latency/CONCURRENT GCs (Go, Java ZGC/Shenandoah): do most work CONCURRENTLY with the
     program → tiny pauses, at some throughput cost. Vital for games/trading/real-time (Module 18).
   → GC is a tunable tradeoff between pause time, throughput, and memory footprint.
```

---

# 4. Step-by-Step Explanation

### Step 1 — What makes an object collectable

```
   x = [1, 2, 3]     # a list object; x references it (reachable)
   x = None          # drop the reference → the list is now UNREACHABLE → collectable
   → Reachability, not scope alone, decides liveness. A returned/stored object stays alive.
```

### Step 2 — Reference counting in action (CPython)

```
   import sys
   a = []                    # refcount 1
   b = a                     # refcount 2 (b also references it)
   del a                     # refcount 1
   del b                     # refcount 0 → freed IMMEDIATELY
   → CPython frees promptly the moment the last reference goes (unless it's in a cycle).
```

### Step 3 — A cycle that reference counting can't free

```
   a = {}; b = {}; a['b'] = b; b['a'] = a    # a↔b cycle
   del a, b                                    # external refs gone; internal refs keep counts ≥ 1
   → NOT freed by refcounting alone. CPython's cycle collector (gc module) reclaims it later.
   import gc; gc.collect()                      # force the cycle collector to run
```

### Step 4 — Mark-and-sweep, traced

```
   Heap: A (root→A), A→B, C→D, D→C  (C,D form a cycle with no root)
   MARK from roots: visit A, then B → mark A, B.  C, D unreachable → NOT marked.
   SWEEP: free everything unmarked → free C and D (the cycle) → memory reclaimed.
   → Tracing finds garbage by reachability, so cycles are handled naturally.
```

### Step 5 — Generational collection, traced

```
   Allocate many temporaries → they land in the YOUNG gen.
   Minor GC (frequent): scan young gen → most temporaries are dead → reclaim fast (tiny pause).
   Objects that keep surviving → PROMOTED to OLD gen.
   Major GC (rare): occasionally scan/collect the old gen (bigger pause).
   → Because "most objects die young," the frequent-but-cheap minor GCs do most of the work.
```

### Step 6 — Why "leaks" still happen in GC'd languages

GC frees *unreachable* objects — but if you **keep a reference alive**, the object is (correctly) never collected:
```
   cache = {}
   def handle(key, value): cache[key] = value    # ❌ never evicted → 'cache' keeps everything
                                                  #    reachable → memory grows forever
   → Common real leaks: unbounded caches/lists, event listeners never removed, closures capturing
     large objects, global registries. Fix: bound caches (LRU — Module 17), remove listeners,
     drop references (`del`, set to None) when done.
```

---

# 5. Visual Diagrams

### Reachability from roots

```
   ROOTS (globals, stack, registers)
      │ references
      ▼
   [A] → [B] → [C]          reachable → KEEP
   [X] ⇄ [Y]                a cycle, NOT reachable from any root → GARBAGE → reclaim
   → Tracing GC keeps what's reachable, reclaims the rest (cycles included).
```

### Reference counting + the cycle problem

```
   x → [obj: count 1]        drop x → count 0 → FREE immediately ✔
   Cycle:  [A]→[B] , [B]→[A]  external refs dropped, counts stay 1 each → NEVER freed �’(
           → needs a cycle collector (mark-sweep) to catch it.
```

### Generational heap

```
   YOUNG gen (small):  [new][new][new]...   ← collected OFTEN (mostly garbage, fast, tiny pause)
        survivors promoted ↓
   OLD gen (large):    [long-lived data]    ← collected RARELY (bigger, slower)
   Most work is in the cheap young-gen collections (generational hypothesis).
```

---

# 6. Examples

**Prompt free (refcount):** in CPython, a large temporary list dropped out of scope is freed *immediately* when its refcount hits zero — no waiting for a GC cycle (Step 2). This is why CPython's memory use is often tight and predictable.

**Cycle leak fixed:** two objects referencing each other aren't freed by refcounting; `gc.collect()` (the cycle collector) reclaims them (Step 3) — you can even see the count of collected objects.

**GC pause in a game:** a game in a GC'd language occasionally drops a frame when a stop-the-world collection runs — mitigated by generational/concurrent collectors and by reducing per-frame allocations (Section: pauses; Module 18 latency).

**JVM tuning:** production Java services tune the GC (heap sizes, young/old ratio, choosing G1/ZGC) to balance throughput vs pause time — a real ops concern for latency-sensitive systems.

---

# 7. Programming Connection

### Inspect reference counts and the cycle collector (CPython)
```python
import sys, gc
x = []
print(sys.getrefcount(x))     # count (note: getrefcount adds 1 temporarily)
a, b = {}, {}
a['b'] = b; b['a'] = a         # create a cycle
del a, b
print(gc.collect())            # cycle collector reclaims the unreachable cycle → prints count freed
gc.disable(); gc.enable()      # you can control the cyclic GC (rarely needed)
```

### Dropping references to allow collection
```python
big = load_huge_dataset()      # lots of memory
result = summarize(big)
del big                        # ✅ drop the reference → 'big' becomes unreachable → collectable
# (or let it go out of scope). Without this, keeping 'big' referenced blocks reclamation.
```

### Avoid accidental leaks (Step 6)
```python
from functools import lru_cache
@lru_cache(maxsize=1000)       # ✅ BOUNDED cache → old entries evicted → become garbage
def expensive(x): ...
# ❌ a plain global dict cache with no eviction grows forever (reachable → never collected)
```

### Language contrast (Module 13 memory models)
```c
// C (manual): you must free — leak/use-after-free/double-free are YOUR responsibility (Module 13/20)
int *p = malloc(4); ... free(p);
```
```rust
// Rust (ownership): freed automatically at scope end, checked at COMPILE time — safe, no GC (Module 13)
{ let s = String::from("hi"); }  // freed here, deterministically, no runtime collector
```
```python
# Python/Java/JS/Go (GC): freed automatically at RUNTIME when unreachable — safe, but pauses/overhead
```

> **Unifying idea:** GC automates the reclamation your VM (lesson 02) needs, by tracing reachability from roots. It removes the manual-memory bug class (Module 13/20) at the cost of CPU and pauses — the safety-vs-control tradeoff that distinguishes managed languages (Python/Java/JS/Go) from manual (C) and ownership (Rust) languages (Module 13).

---

# 8. Representation

An object's GC-relevant state and a heap during mark-sweep (Binary lesson 07 object model):
```
   CPython object header (Binary lesson 07):
   ┌───────────────────────────────────────┐
   │ ob_refcnt: 2      ← reference count (refcounting GC)   │
   │ ob_type:   list   ← type tag                            │
   │ ...payload (the list's items)...                        │
   └───────────────────────────────────────┘

   Mark-sweep over the heap:
   roots → A(marked) → B(marked)      C↔D (a cycle, unmarked)
   Heap after sweep:  [A][B][ free ][ free ]   ← C, D reclaimed; gaps may be COMPACTED
```

---

# 9. Common Misconceptions

**❌ "Garbage collection means I never have to think about memory."**
✅ GC frees **unreachable** objects, but **reachable** ones you forgot to release (caches, globals, listeners, closures) accumulate — real "leaks" in GC'd languages (Step 6). And GC pauses/overhead still matter.

**❌ "Reference counting frees everything perfectly and immediately."**
✅ It's prompt for non-cyclic objects but **cannot collect reference cycles** (Step 3) — hence CPython adds a cycle collector. And it costs overhead on every reference change.

**❌ "Encryption... " — no; "GC and manual free are equally fast."**
✅ Manual free (C) has no runtime tracing overhead and no pauses, but risks leaks/use-after-free/double-free (Module 13/20). GC trades CPU + pauses for safety. Different tradeoffs, not equal.

**❌ "GC runs continuously / instantly reclaims dead objects."**
✅ Tracing GCs run **periodically** (often when memory pressure hits), and objects may linger until the next collection. Refcounting is prompt, but tracing (cycles, mark-sweep) is not immediate.

**❌ "A GC pause is negligible."**
✅ Stop-the-world pauses can be milliseconds+ — fatal for games/trading/real-time (Module 18). Concurrent/generational GCs exist specifically to shrink pauses.

**❌ "Setting a variable to None does nothing."**
✅ It **drops a reference**, which can make an object unreachable and thus collectable (Step 1) — a real way to help the GC release large objects sooner.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is garbage collection and what problem does it solve? (vs manual free — Module 13.)
2. What does "reachable" mean, and what are GC roots?
3. What memory bugs does GC eliminate? (Leak / use-after-free / double-free.)

**Intermediate**
4. How does reference counting work, and why can't it handle cycles?
5. Explain mark-and-sweep. How does it handle cycles?
6. What is generational GC and why is it efficient? (Generational hypothesis.)

**Advanced**
7. What is a GC pause / stop-the-world, and how do concurrent GCs reduce it? (Module 18.)
8. Why does CPython use refcounting + a cycle collector, and how does this relate to the GIL? (Lesson 01.)
9. What is compaction and why does it help (fragmentation, cache locality — Modules 7/10)?
10. Compare manual (C), GC (Python/Java), and ownership (Rust) memory management. (Module 13.)

---

# 11. Practice Questions

**Conceptual**
1. Explain reachability-based collection and why unreachable = safe to free.
2. Why does GC not prevent all memory problems?

**Reasoning**
3. Two objects reference each other and nothing else. Does refcounting free them? Does mark-sweep? (Lesson 01.)
4. Why does a game engine care about GC pauses, and what mitigates them?

**Prediction**
5. In CPython, when is `x = []` freed if `x` is the only reference and then `x = None`? *(immediately, refcount→0)*
6. A service's memory grows forever despite a GC. Name two likely causes. (Step 6.)

**Tradeoff**
7. Give one advantage and one disadvantage of GC vs manual memory management (Module 13).

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a heap with roots, a reachable chain, and an unreachable cycle; mark what mark-sweep reclaims.
2. Trace reference counts for `a=[]; b=a; c=a; del b; del a; del c` — when is the list freed?
3. Explain, using the generational hypothesis, why collecting the young gen often is efficient.
4. Give a code sketch of an accidental leak in a GC'd language and its fix.

---

# 13. Programming Exercises (Python)

**1 — Observe refcounting and cycles:**
```python
import sys, gc
class Node: pass
a, b = Node(), Node()
a.ref = b; b.ref = a               # cycle
del a, b
before = gc.collect()              # reclaim the unreachable cycle
print("objects collected:", before)
```

**2 — Simulate mark-and-sweep:**
```python
def mark_and_sweep(objects, roots, refs):
    # objects: set of ids; roots: set of ids; refs: id -> list of referenced ids
    marked = set()
    stack = list(roots)
    while stack:                    # MARK: traverse reachable
        o = stack.pop()
        if o not in marked:
            marked.add(o)
            stack.extend(refs.get(o, []))
    return objects - marked         # SWEEP: everything unmarked is garbage
objs = {1,2,3,4}; roots = {1}
refs = {1:[2], 2:[], 3:[4], 4:[3]}  # 3<->4 is an unreachable cycle
print("garbage:", mark_and_sweep(objs, roots, refs))   # {3, 4}
```

**3 — Bounded cache to prevent a leak (Module 17 LRU):**
```python
from functools import lru_cache
@lru_cache(maxsize=100)            # old entries evicted → become unreachable → collectable
def fib(n): return n if n < 2 else fib(n-1) + fib(n-2)
print(fib(50))                      # fast + bounded memory (vs an unbounded dict cache leak)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Unbounded cache leak (GC can't help):**
```python
cache = {}
def process(k, v): cache[k] = v    # ❌ reachable forever via 'cache' → grows unbounded
# ✅ use an LRU/bounded cache so old entries become unreachable and get collected (Module 17)
```

**2 — Lingering listener/closure references:**
```python
# ❌ registering callbacks that capture large objects and never unregistering them → leak
# ✅ remove listeners when done; avoid closures capturing more than needed
```

**3 — Relying on prompt collection for a scarce resource:**
```python
f = open("big.log")                # ❌ relying on GC to close the file "eventually"
# ✅ manage scarce resources deterministically (files/sockets) with `with` / close(),
#    not GC — GC timing is not guaranteed (use context managers)
```

---

# 15. Summary

- **Garbage collection** automatically reclaims **unreachable** objects (found by tracing references from **roots**: globals, stacks — Module 5 lesson 03, registers), eliminating manual-memory bugs (leak/use-after-free/double-free — Module 13/20).
- **Reference counting** (CPython) frees promptly when an object's count hits zero, but **cannot collect cycles** and adds per-reference overhead (and isn't thread-safe without locking — a GIL factor, lesson 01) → CPython adds a **cycle collector**.
- **Mark-and-sweep** traces reachability (handling cycles) but is traditionally **stop-the-world**; **generational** GC exploits "most objects die young" to collect a small **young gen** cheaply and often (the efficient default in JVM/V8/.NET); **compaction** cures fragmentation and improves locality (Module 7).
- **GC pauses** trade against throughput; **concurrent/low-latency GCs** shrink pauses for games/trading/real-time (Module 18).
- **Leaks still happen** in GC'd languages via **retained references** (unbounded caches, listeners, globals, closures) — fix by dropping references / bounding caches (Module 17). GC = the safety-vs-control tradeoff vs manual (C) and ownership (Rust) memory (Module 13).

---

# 16. Key Takeaways

1. **GC reclaims the unreachable** by tracing from roots — automating what your VM (lesson 02) needs and killing the manual-memory bug class.
2. **Reference counting is prompt but can't do cycles; tracing (mark-sweep) handles cycles but pauses** — real runtimes combine approaches (CPython) or use generational/concurrent GCs (JVM/Go).
3. **"Most objects die young"** makes generational GC the efficient standard.
4. **GC doesn't prevent leaks from retained references** — bound caches, remove listeners, drop references.
5. **GC is a safety-for-control trade** (Module 13): safe + productive vs manual C's speed/precision and Rust's compile-time ownership.

---

# 17. Next Deep-Dive Connection

🎉 **Module 12 is now deep** — you've built a bytecode VM (lesson 02) and seen how it reclaims memory (this lesson). Together with Module 11 (compilers), you understand the full journey: **source → AST → bytecode → VM execution → automatic memory management.**

GC is one point on a spectrum of **memory models**, and it's one of the deep **design axes** that distinguish programming languages. The next module's deep-dives step back to those language-design choices themselves.

Next: **Module 13 — [Programming Languages](../13%20-%20Programming%20Languages/)** deep-dives (type systems in depth; memory models — manual vs GC vs ownership), where GC (here), manual `malloc/free` (C), and Rust's ownership are compared as deliberate design tradeoffs, alongside static vs dynamic typing.

> **The VM runs your code and the GC manages its memory (Module 12); the language's design (Module 13) decides how memory and types work in the first place.** The Language layer's deep-dives near completion.

---

## Answers to Section 11
- **Q3:** Reference counting does **not** free them (mutual references keep each count ≥ 1); **mark-and-sweep does** (neither is reachable from a root → unmarked → swept) — lesson 01.
- **Q4:** GC **pauses** (stop-the-world) can drop a frame → visible stutter. Mitigations: generational/concurrent/low-latency GCs and reducing per-frame allocations (Module 18).
- **Q5:** Immediately — `x = None` drops the last reference, the refcount hits 0, and CPython frees it right away (Step 2).
- **Q6:** (1) An **unbounded cache/collection** keeping objects reachable; (2) **listeners/closures/global registries** retaining references. Both keep objects reachable so the GC (correctly) won't reclaim them (Step 6).
- **Q7:** Advantage: eliminates manual-free bugs (leak/use-after-free/double-free) → safer, more productive. Disadvantage: runtime CPU overhead + unpredictable **pause** latency + less control (Module 13).
