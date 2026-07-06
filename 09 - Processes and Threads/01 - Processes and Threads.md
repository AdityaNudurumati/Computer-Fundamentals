# Processes and Threads — Doing Many Things at Once

> **Module 9 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Operating Systems](../08%20-%20Operating%20Systems/) (scheduling, context switches, PCB). This module covers concurrency — and the hardest bugs in software: **race conditions and deadlocks.**

---

# 1. Definition

### What is a process? What is a thread?

- A **process** is a running program *plus* its own private resources: its own memory (virtual address space), open files, and at least one thread of execution. Each process is **isolated** from others (Module 8).
- A **thread** is a single flow of execution *within* a process — its own program counter and stack, but **sharing the process's memory** with sibling threads.

```
   PROCESS = an isolated container (memory + files + ≥1 thread)
   THREAD  = one worker inside that container (shares the container's memory)
```

> **New words:**
> - **Concurrency:** *dealing with* many tasks at once by interleaving them (may be on one core, via switching). "Making progress on multiple things."
> - **Parallelism:** *actually doing* many tasks at the same instant, requiring multiple CPU cores. "Physically simultaneous."
> - Concurrency is about *structure*; parallelism is about *execution*. You can have concurrency without parallelism (one core, switching), and parallelism is one way to run concurrent tasks.

### Why do processes and threads exist? Why do we need concurrency?

Three reasons:
1. **Responsiveness:** a UI must stay interactive while doing slow work (loading a file). Put the slow work on another thread so the UI thread keeps responding.
2. **Throughput via parallelism:** a 8-core CPU can do 8× the work *only* if the program splits into parallel pieces. One thread uses one core.
3. **Waiting efficiently:** most programs spend huge time *waiting* (disk, network). While one task waits, another can run — so the CPU isn't idle.

> **Why a Software Engineer needs this:** every server (handling many users), every mobile/desktop app (responsive UI), and every high-performance job uses concurrency. And concurrency bugs — **race conditions, deadlocks** — are among the hardest to find and fix, and are heavily tested in interviews.

---

# 2. Real-world Analogy

### The "restaurant kitchen" analogy

- A **process** is an entire self-contained **restaurant**: its own kitchen, ingredients (memory), and staff. Two restaurants don't share fridges (isolation).
- **Threads** are the **cooks inside one restaurant**, all sharing the *same* kitchen and fridge (shared memory). Many cooks = more done at once, *but* they can collide: two cooks grabbing the last egg simultaneously = a **race condition**.
- A **mutex (lock)** is like the rule "only the cook holding the single knife may use the cutting board." It prevents two cooks from clobbering the same workspace.
- **Deadlock:** cook A holds the knife and waits for the pan; cook B holds the pan and waits for the knife. Neither lets go. The kitchen freezes forever.

This analogy carries the entire module: **sharing enables speed but invites collisions; locks prevent collisions but can freeze everything.**

### The "one chef, many orders" vs "many chefs" (concurrency vs parallelism)

One chef juggling five orders by switching between them = **concurrency** (one core). Five chefs each on their own order = **parallelism** (five cores). Both serve five orders; only the second does it physically simultaneously.

---

# 3. Internal Working

### Process memory vs thread memory (the crucial difference)

```
   ONE PROCESS with two threads:
   ┌────────────────────── Process (shared address space) ──────────────────────┐
   │  CODE  │  DATA / HEAP (SHARED between threads)  │                            │
   │                                                                             │
   │   Thread 1: own STACK + own registers/PC   │   Thread 2: own STACK + regs   │
   └─────────────────────────────────────────────────────────────────────────────┘
   → Threads SHARE code, globals, and the heap; each has its OWN stack & registers.

   TWO PROCESSES:
   ┌─ Process A: own memory ─┐   ┌─ Process B: own memory ─┐
   │ code/data/heap/stack    │   │ code/data/heap/stack    │
   └─────────────────────────┘   └─────────────────────────┘
   → Fully ISOLATED. To communicate they need IPC (Step 6).
```

> **This shared-heap fact is the root of both the power and the danger of threads.** Sharing memory makes communication instant (no copying) — but two threads writing the same variable at once corrupts it (a race condition).

### Why sharing memory causes races (down to the instruction)

Recall Module 5: even `count = count + 1` is **three instructions**: LOAD count → ADD 1 → STORE count. It is *not* atomic. If two threads interleave:
```
   Thread A: LOAD count (reads 5)
   Thread B: LOAD count (reads 5)      ← both saw 5!
   Thread A: ADD 1 (6), STORE 6
   Thread B: ADD 1 (6), STORE 6        ← should be 7, but it's 6. One update LOST.
```
> **New word — "race condition":** a bug where the result depends on the *unpredictable timing* of thread interleaving. They're nasty because they're **intermittent** — the code works 999 times, then fails once under a specific interleaving.

> **New word — "critical section":** a piece of code that accesses shared data and must not be run by two threads at once. We protect it with synchronization.

### How locks work (atomic hardware instructions)

A **mutex** must itself be race-free to acquire. This relies on a special **atomic CPU instruction** — **compare-and-swap (CAS)** or test-and-set — that reads *and* writes a memory location in one uninterruptible step (hardware-guaranteed). Locks, and all higher-level synchronization, are built on this hardware primitive.

### Memory visibility and caches (a subtle hardware link)

Because each core has its own cache (Module 7), a value written by thread A on core 1 may not be immediately visible to thread B on core 2 (it's still in core 1's cache). CPUs and languages define a **memory model** with **memory barriers** to force visibility at the right moments. This is why you can't rely on plain shared variables for signaling — you need proper synchronization (locks, atomics, `volatile`/atomic types).

---

# 4. Step-by-Step Explanation

### Step 1 — Process vs thread, side by side

```
                        Process                  Thread
   Memory              own, isolated             shared with siblings
   Creation cost       expensive (new addr space) cheap (shares memory)
   Communication       IPC (pipes, sockets...)   shared variables (fast, risky)
   Crash impact        isolated (one dies alone)  can corrupt the whole process
   Context switch      costlier (swap page table) cheaper (same address space)
   Use when            isolation/robustness needed  fast shared-memory concurrency
```

### Step 2 — The synchronization tools

```
   MUTEX (lock):    only one thread holds it at a time → protects a critical section.
                    lock() ... critical work ... unlock().
   SEMAPHORE:       a counter allowing up to N threads in at once (e.g., "5 DB
                    connections available"). Mutex ≈ semaphore with N=1.
   CONDITION VAR:   lets a thread WAIT until notified ("wait until the queue is
                    non-empty"), releasing the lock while waiting.
   ATOMIC:          a variable whose read-modify-write is indivisible (via CAS) —
                    no lock needed for simple counters.
```

### Step 3 — Fixing the race with a lock

```python
import threading
count = 0
lock = threading.Lock()

def increment():
    global count
    for _ in range(100000):
        with lock:          # critical section: only one thread at a time
            count += 1      # now atomic w.r.t. other threads

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)
t1.start(); t2.start(); t1.join(); t2.join()
print(count)   # correctly 200000 (without the lock, it'd be less & unpredictable)
```

### Step 4 — Deadlock and its four necessary conditions

A **deadlock** is when threads wait on each other forever. It requires **all four** (Coffman conditions):
```
   1. Mutual exclusion   — a resource can be held by only one at a time.
   2. Hold and wait      — a thread holds one resource while waiting for another.
   3. No preemption      — you can't forcibly take a resource away.
   4. Circular wait      — A waits for B's resource, B waits for A's (a cycle).
```
Break **any one** condition and deadlock is impossible. The most common fix: **impose a global lock ordering** (always acquire lock1 before lock2) → breaks *circular wait*.

```python
# ❌ classic deadlock: two threads acquire two locks in OPPOSITE order
# Thread 1: lock A then B     Thread 2: lock B then A  → can freeze
# ✅ fix: BOTH threads always acquire A before B (consistent ordering)
```

### Step 5 — The two flavors of work: CPU-bound vs I/O-bound

This determines *which* concurrency tool to use:
```
   CPU-BOUND (heavy computation): limited by CPU. Needs PARALLELISM → multiple
        processes/cores. Threads alone won't help if the language has a GIL (Step 7).
   I/O-BOUND (waiting on disk/network): limited by waiting. Needs CONCURRENCY →
        threads or async let other work proceed during the waits. One core is fine.
```

### Step 6 — Inter-Process Communication (IPC)

Isolated processes can't share variables, so they communicate via OS-provided channels:
```
   Pipes / stdin-stdout : stream bytes between related processes.
   Message queues       : send discrete messages.
   Shared memory        : a region both map (fast; needs synchronization).
   Sockets              : even across machines (bridges to Networking, Module 14).
```

### Step 7 — The event loop & async (concurrency without threads)

Instead of many threads, one thread can juggle thousands of I/O tasks using an **event loop**: start an operation, and while it waits, do other work; resume when it completes.
```
   async/await (Python asyncio, JavaScript, Dart):
     - single thread, no locks needed for the task-switching
     - great for I/O-bound work (thousands of network connections)
     - "cooperative" — a task yields at await points (vs preemptive threads)
```
> **JavaScript is single-threaded** and uses this model exclusively (the event loop). Python's `asyncio`, Dart's `Future`/`async`, and Node all follow it. It avoids race conditions on shared data (one thread) but a long CPU-bound task blocks the whole loop.

### Step 8 — Python's GIL (a famous gotcha)

> **New term — "GIL (Global Interpreter Lock)":** In CPython, a single lock allows only **one thread to execute Python bytecode at a time**. So Python threads give concurrency (good for I/O-bound work) but **not CPU parallelism** — CPU-bound Python code won't speed up with threads. For CPU parallelism, use **multiprocessing** (separate processes, separate GILs) or native libraries (NumPy releases the GIL).

---

# 5. Visual Diagrams

### Concurrency vs parallelism

```
   CONCURRENCY (1 core, interleaved):
   Core:  |A|B|A|B|A|B|   ← switching; tasks overlap in time, not instant

   PARALLELISM (2 cores, simultaneous):
   Core1: |AAAAAAAAA|
   Core2: |BBBBBBBBB|     ← truly at the same instant
```

### The lost-update race

```
   count = 5
   Thread A: read 5 ──┐
   Thread B: read 5 ──┤ both read before either writes
   A: write 6         │
   B: write 6         ┘  → final 6, but two increments happened. Update LOST.
```

### Deadlock cycle

```
   Thread 1 ──holds──▶ Lock A ──wanted by──▶ Thread 2
      ▲                                          │
      └───── wanted by ── Lock B ──held by ──────┘
   A cycle of waiting → nobody proceeds → frozen forever.
```

---

# 6. Examples

**Real-world:** A web server spawns a thread (or async task) per request so 1,000 users are served "at once." A photo editor applies a filter on worker threads across cores (parallelism) while the UI thread stays responsive (concurrency).

**Race condition:** Two bank ATMs withdraw from the same account simultaneously; both read balance $100, both approve a $100 withdrawal, balance ends at $0 instead of rejecting one. Classic lost update — fixed with a lock/transaction (Module 15).

**Deadlock:** Transferring money: `transfer(A→B)` locks A then B; `transfer(B→A)` locks B then A. Run concurrently → deadlock. Fix: always lock the lower account number first (consistent ordering).

**CPU vs I/O:** Downloading 100 files (I/O-bound) → threads/async give huge speedup. Computing 100 large primes (CPU-bound) in Python → threads *don't* help (GIL); use multiprocessing.

---

# 7. Programming Connection

### Python — threads (I/O), multiprocessing (CPU), async (many I/O)
```python
# I/O-bound: threads help (they wait on network, releasing the GIL)
import threading
threads = [threading.Thread(target=download, args=(url,)) for url in urls]
[t.start() for t in threads]; [t.join() for t in threads]

# CPU-bound: use processes (bypass the GIL → real parallelism)
from multiprocessing import Pool
with Pool(4) as p:
    results = p.map(heavy_compute, big_inputs)

# Many I/O tasks: async (one thread, event loop)
import asyncio
async def main():
    await asyncio.gather(*(fetch(u) for u in urls))
asyncio.run(main())
```

### JavaScript — single-threaded event loop
```javascript
// No threads for your code; async everywhere via the event loop:
const [a, b] = await Promise.all([fetch(u1), fetch(u2)]);
// CPU-heavy work would block the loop → offload to a Web Worker (a real thread).
```

### Dart — isolates (no shared memory!) + async
```dart
// Dart uses ISOLATES: separate memory, communicate by messages (no shared-state races).
final result = await Isolate.run(() => heavyCompute());
// async/await for I/O, like JS.
```

### C — real OS threads with explicit locks
```c
#include <pthread.h>
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_lock(&lock);   // critical section
shared_counter++;
pthread_mutex_unlock(&lock);
```

> **Language design spectrum:** C gives raw threads+locks (powerful, dangerous); Python has threads but a GIL; JS avoids shared-memory threading entirely (event loop); Dart uses message-passing isolates. Each is a different answer to "how do we get concurrency without race-condition chaos?"

---

# 8. Memory Representation

Two threads in one process sharing the heap but with separate stacks:
```
   Process address space (one page table, Module 7/8):
   ┌──────────────────────────────────────────────────────────┐
   │ CODE   (shared)                                            │
   │ DATA / HEAP  (SHARED)  → e.g., global `count` lives here   │ ← races happen here
   │   ...                                                      │
   │ Thread-1 STACK   (private: its locals, call frames)        │
   │ Thread-2 STACK   (private)                                 │
   └──────────────────────────────────────────────────────────┘
   Registers/PC: each thread has its OWN set (saved/restored on switch, Module 8).
```
> A variable on a thread's **stack** (a local) is private and race-free. A variable on the **shared heap/globals** is the danger zone — that's what needs locking. *Rule of thumb: prefer local/immutable data; share as little mutable state as possible.*

---

# 9. Common Misconceptions

**❌ "Threads and processes are the same thing."**
✅ Processes are isolated (separate memory); threads share memory within a process. That sharing is the source of both speed and race bugs.

**❌ "Concurrency = parallelism."**
✅ Concurrency = interleaving/structure (possible on one core); parallelism = simultaneous execution (needs multiple cores). Related but distinct.

**❌ "Adding threads always speeds up a program."**
✅ For CPU-bound Python, the GIL prevents speedup; beyond core count, context-switch overhead hurts. Match the tool to CPU-bound vs I/O-bound work.

**❌ "If it works in my tests, there's no race condition."**
✅ Races are **timing-dependent and intermittent** — they can hide for millions of runs, then corrupt data in production. Correctness needs proper synchronization, not luck.

**❌ "Locks make everything safe, so lock generously."**
✅ Over-locking kills parallelism (threads serialize) and risks **deadlock**. Lock the minimum, briefly, in a consistent order.

**❌ "Python threads give parallel CPU speedup."**
✅ The **GIL** means only one thread runs Python bytecode at a time. Use multiprocessing for CPU parallelism.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Process vs thread — what's shared and what's private?
2. Concurrency vs parallelism — define and contrast.
3. What is a race condition?

**Intermediate**
4. What is a mutex? A semaphore? A condition variable?
5. Why isn't `count += 1` thread-safe?
6. CPU-bound vs I/O-bound — how does each change your concurrency choice?

**Advanced**
7. Explain deadlock and the four Coffman conditions; how do you prevent it?
8. What is the GIL and what are its implications? How do you get CPU parallelism in Python?
9. How do locks rely on hardware (compare-and-swap)? What is a memory barrier?
10. Compare threads, async/event-loop, and multiprocessing — when to use each.

---

# 11. Practice Questions

**Conceptual**
1. Why does shared memory make threads fast but dangerous?
2. Explain why a UI framework insists slow work go on a background thread.

**Reasoning**
3. You have 8 cores and a CPU-heavy Python job. Threads or processes? Why?
4. Identify the deadlock risk: `f1` locks A then B; `f2` locks B then A. Give a fix.

**Prediction**
5. Without a lock, two threads each increment a shared counter 1,000,000 times. Is the final value exactly 2,000,000? Why or why not?

**Design**
6. Design a thread-safe bounded queue (producer/consumer). Which primitives do you need?

**Numerical**
7. A task is 90% parallelizable. On infinite cores, max speedup? (Amdahl's law: 1/(1−0.9)) *(10×)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. List which of these are shared vs private between two threads: globals, heap objects, a thread's local variable, the code, the program counter.
2. Draw an interleaving of two `count+=1` threads that loses an update.
3. Given two locks and two threads, write a lock-ordering rule that prevents deadlock.
4. Classify as CPU-bound or I/O-bound: image resizing, downloading files, matrix multiply, querying a database.

---

# 13. Programming Exercises (Python)

**1 — Reproduce a race, then fix it:**
```python
import threading
count = 0
def bump():
    global count
    for _ in range(1_000_000):
        count += 1
ts = [threading.Thread(target=bump) for _ in range(2)]
[t.start() for t in ts]; [t.join() for t in ts]
print(count)   # often < 2,000,000 — the race! Now add a threading.Lock and re-run.
```

**2 — Producer/consumer with a thread-safe queue:**
```python
import threading, queue, time
q = queue.Queue(maxsize=5)          # built-in thread-safe bounded queue
def producer():
    for i in range(10): q.put(i)
def consumer():
    while True:
        item = q.get()
        print("got", item); q.task_done()
threading.Thread(target=consumer, daemon=True).start()
producer(); q.join()
```

**3 — CPU parallelism with multiprocessing (beats the GIL):**
```python
from multiprocessing import Pool
def heavy(n): return sum(i*i for i in range(n))
with Pool(4) as p:
    print(p.map(heavy, [10**6]*4))   # runs on 4 cores in parallel
```

**4 — Async for many I/O tasks:**
```python
import asyncio
async def work(i):
    await asyncio.sleep(1)      # simulates I/O wait
    return i
async def main():
    return await asyncio.gather(*(work(i) for i in range(100)))
print(len(asyncio.run(main())))  # 100 tasks in ~1s total, one thread
```

---

# 14. Debugging Exercises

**1 — Unsynchronized shared state:**
```python
# ❌ two threads append to a shared list without a lock → possible corruption/lost items
shared = []
def add(): shared.append(compute())   # not safe for complex invariants
# ✅ guard with a lock, or use queue.Queue / a thread-safe structure
```

**2 — Deadlock from inconsistent lock order:**
```python
# ❌ Thread1: with a: with b: ...   Thread2: with b: with a: ...  → deadlock
# ✅ define an order (e.g., always acquire `a` before `b`) everywhere
```

**3 — Using threads for CPU work in Python:**
```python
# ❌ expecting 4x speedup from 4 threads on a pure-Python CPU task → GIL prevents it
# ✅ use multiprocessing (or a native lib like NumPy that releases the GIL)
```

**4 — Blocking the event loop:**
```python
async def handler():
    heavy_cpu_task()     # ❌ blocks the WHOLE event loop; all other tasks stall
    # ✅ offload to a process/thread executor: await loop.run_in_executor(...)
```

---

# 15. Summary

- A **process** is an isolated program (own memory/files); a **thread** is a flow of execution inside a process, **sharing the heap/globals** but with its own stack and registers.
- **Concurrency** (interleaving, structure) ≠ **parallelism** (simultaneous, needs multiple cores). We use concurrency for responsiveness and efficient waiting; parallelism for CPU throughput.
- Shared mutable memory causes **race conditions** (e.g., `count += 1` isn't atomic → lost updates). Protect **critical sections** with **mutexes/semaphores/condition variables**, built on the hardware's **atomic compare-and-swap**.
- **Deadlock** needs all four Coffman conditions; break one (usually via **consistent lock ordering**) to prevent it.
- Choose tools by workload: **I/O-bound → threads/async**; **CPU-bound → multiprocessing/parallel cores**. Python's **GIL** blocks thread-based CPU parallelism.
- Alternatives to shared-memory threads: **async/event loop** (JS, asyncio, Dart) and **message-passing** (Dart isolates, IPC between processes).

---

# 16. Key Takeaways

1. **Sharing memory is the power and the peril of threads** — it's fast but invites races; minimize shared mutable state.
2. **`count += 1` is not atomic** — the canonical proof that races are real at the instruction level.
3. **Deadlock is preventable** by breaking one of the four conditions — usually consistent lock ordering.
4. **Match concurrency model to workload:** I/O-bound → threads/async; CPU-bound → processes/cores.
5. **Race conditions are intermittent** — "it passed my tests" is not proof of correctness; reason about interleavings.

---

# 17. Next Topic Connection

Processes and threads compute and coordinate — but their data vanishes when they exit (it's in volatile RAM, Module 1). To **persist** data across runs and share it as named files, we need the OS's storage abstraction.

Next: **Module 10 — [File Systems](../10%20-%20File%20Systems/)** — how the OS organizes bytes on disk into files and directories, what durability really guarantees (`fsync`), and how storage devices work — building on the OS (Module 8) and the storage layer from 01 - Computer Fundamentals/Memory Hierarchy.

> **The through-line:** the OS shares the machine → **processes & threads run the work (here)** → **file systems persist the results** → then we go up to how languages are built (11%20-%2011 - Compilers/Interpreters). The System Software layer nears completion. 💾

---

## Answers to Section 11
- **Q3:** **Processes** — the GIL prevents thread-based CPU parallelism in CPython; separate processes each have their own interpreter/GIL and run on separate cores.
- **Q4:** Deadlock if run concurrently (opposite lock order → circular wait). Fix: both functions acquire A before B (consistent global ordering).
- **Q5:** No — without a lock, interleaved read-modify-write causes lost updates; the final value is unpredictable and usually less than 2,000,000.
- **Q6:** A bounded buffer + a mutex (protect the buffer) + condition variables (or a semaphore) to block producers when full and consumers when empty — or just use `queue.Queue`.
- **Q7:** 1/(1−0.9) = **10×** (Amdahl's law — the serial 10% caps the speedup).
