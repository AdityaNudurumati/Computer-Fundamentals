# Project — Build a Concurrency Lab

> **Hands-on project for Module 9 ([Processes and Threads](./01%20-%20Processes%20and%20Threads.md)).** You'll *reproduce* a real race condition and fix it, build a thread-safe producer/consumer, *trigger and prevent* a deadlock, and compare threads vs async vs multiprocessing — turning Module 9's hardest concepts into experiments you run. Prerequisites: Module 9 lessons 01–03.

---

# 1. Project Overview

You'll build **conc-lab** — a set of runnable experiments demonstrating concurrency's power and perils: (1) a **race condition** you can *see* fail, then fix with a lock (lesson 01/02); (2) a **thread-safe producer/consumer** with a bounded queue (lesson 02); (3) a **deadlock** you trigger and then prevent with lock ordering (lesson 01/03); and (4) a **workload comparison** — threads vs async vs multiprocessing for I/O-bound vs CPU-bound work (lesson 01/03, the GIL).

**Why this cements Module 9:** the lessons said `count += 1` isn't atomic (races are real), deadlock needs consistent lock ordering, and I/O-bound vs CPU-bound decides your concurrency model. Here you *make the race fail*, *watch the deadlock hang*, and *measure* threads-vs-processes — proving these aren't abstractions.

> **The payoff:** you'll have *witnessed* a lost update, a deadlock, and the GIL's effect — the visceral understanding that makes concurrency bugs recognizable and fixable.

---

# 2. Learning Objectives

- **Reproduce a race condition** (lost update) and fix it with a mutex (lesson 01/02).
- Build a **thread-safe producer/consumer** with a bounded queue (lesson 02).
- **Trigger a deadlock** (opposite lock order) and **prevent** it (consistent ordering) (lesson 01/03).
- **Measure** threads vs async vs multiprocessing for I/O-bound vs CPU-bound work; see the **GIL** (lesson 01/03).

---

# 3. Prerequisites

- Module 9 lessons 01 (process/thread, race, deadlock, GIL), 02 (mutex/semaphore/condition), 03 (deadlock conditions, async/event loop).
- Python `threading`, `queue`, `asyncio`, `multiprocessing`.

---

# 4. What You'll Build (spec)

```
   1. RACE LAB: two threads increment a shared counter N times each; show the result is < 2N (lost
      updates), then add a Lock and show it's exactly 2N (lesson 01/02).
   2. PRODUCER/CONSUMER: producers push, consumers pop, via a thread-safe bounded queue (lesson 02).
   3. DEADLOCK LAB: two threads acquire two locks in OPPOSITE order → hangs (with a timeout to detect it);
      then acquire in CONSISTENT order → no deadlock (lesson 01/03).
   4. WORKLOAD COMPARISON: time an I/O-bound task and a CPU-bound task under threads / async /
      multiprocessing; observe the GIL blocks thread-based CPU parallelism (lesson 01/03).
```

---

# 5. Architecture / Design

```
   RACE:      shared `counter`; `counter += 1` = load-add-store (3 ops, NOT atomic — lesson 01) →
              interleaving loses updates → wrap the critical section in a Lock (lesson 02) → correct.
   PROD/CONS: a bounded queue.Queue (built on locks+conditions, lesson 02); producers put, consumers get.
   DEADLOCK:  lockA/lockB; T1 wants A then B, T2 wants B then A → circular wait (lesson 03) → hang.
              Fix: BOTH acquire A then B (break circular wait — lesson 03).
   WORKLOAD:  I/O-bound (sleep/network) → threads/async help; CPU-bound → only multiprocessing helps
              (GIL — lesson 01) → measured with time.
```

---

# 6. Step-by-Step Build

### Milestone 1 — Reproduce a race condition, then fix it (lesson 01/02)

```python
import threading

def race(use_lock, iterations=1_000_000, threads=2):
    counter = 0
    lock = threading.Lock()
    def worker():
        nonlocal counter
        for _ in range(iterations):
            if use_lock:
                with lock:            # critical section — only one thread at a time (lesson 02)
                    counter += 1
            else:
                counter += 1          # ❌ NOT atomic (load-add-store) → interleaving loses updates
    ts = [threading.Thread(target=worker) for _ in range(threads)]
    for t in ts: t.start()
    for t in ts: t.join()
    return counter

print("no lock:", race(use_lock=False))   # often < 2,000,000 — the lost-update RACE (lesson 01)
print("lock:   ", race(use_lock=True))     # exactly 2,000,000 — the fix (lesson 02)
```

### Milestone 2 — Thread-safe producer/consumer (bounded queue, lesson 02)

```python
import threading, queue, time

def producer_consumer():
    q = queue.Queue(maxsize=5)             # thread-safe, bounded (built on locks+conditions — lesson 02)
    DONE = object()
    results = []

    def producer():
        for i in range(10):
            q.put(i)                        # blocks if the queue is full (backpressure)
            time.sleep(0.01)
        q.put(DONE)

    def consumer():
        while True:
            item = q.get()                  # blocks if the queue is empty
            if item is DONE: q.task_done(); break
            results.append(item * item)
            q.task_done()

    tp = threading.Thread(target=producer)
    tc = threading.Thread(target=consumer)
    tp.start(); tc.start(); tp.join(); tc.join()
    return results

print("produced/consumed:", producer_consumer())   # [0,1,4,9,...,81]
```

### Milestone 3 — Trigger a deadlock, then prevent it (lesson 01/03)

```python
import threading, time

def deadlock_demo(consistent_order):
    lock_a, lock_b = threading.Lock(), threading.Lock()
    done = []
    def t1():
        with lock_a:
            time.sleep(0.1)                 # give t2 time to grab its first lock
            with lock_b: done.append("t1")
    def t2():
        first, second = (lock_a, lock_b) if consistent_order else (lock_b, lock_a)
        with first:
            time.sleep(0.1)
            with second: done.append("t2")
    threads = [threading.Thread(target=t1), threading.Thread(target=t2)]
    for t in threads: t.start()
    for t in threads: t.join(timeout=2)     # timeout detects the hang (deadlock)
    deadlocked = any(t.is_alive() for t in threads)
    return "DEADLOCK (hung)" if deadlocked else f"completed: {done}"

print("opposite order:  ", deadlock_demo(consistent_order=False))  # ❌ DEADLOCK (circular wait — lesson 03)
print("consistent order:", deadlock_demo(consistent_order=True))   # ✅ completed (breaks circular wait)
```

### Milestone 4 — Workload comparison (threads vs async vs multiprocessing, lesson 01/03)

```python
import time, threading, asyncio
from multiprocessing import Pool

# --- I/O-bound task (simulated wait) ---
def io_task(_): time.sleep(0.5)

def threads_io(n=8):
    ts = [threading.Thread(target=io_task, args=(i,)) for i in range(n)]
    t = time.perf_counter(); [x.start() for x in ts]; [x.join() for x in ts]
    return time.perf_counter() - t

async def async_io(n=8):
    async def one(): await asyncio.sleep(0.5)
    t = time.perf_counter(); await asyncio.gather(*(one() for _ in range(n)))
    return time.perf_counter() - t

# --- CPU-bound task ---
def cpu_task(n): return sum(i*i for i in range(n))

def threads_cpu(n=4, size=5_000_000):
    ts = [threading.Thread(target=cpu_task, args=(size,)) for _ in range(n)]
    t = time.perf_counter(); [x.start() for x in ts]; [x.join() for x in ts]
    return time.perf_counter() - t          # GIL → NO real parallelism (lesson 01)

def procs_cpu(n=4, size=5_000_000):
    t = time.perf_counter()
    with Pool(n) as p: p.map(cpu_task, [size]*n)   # separate processes → real parallelism (lesson 01)
    return time.perf_counter() - t
```

---

# 7. Reference Implementation (run all experiments)

```python
def main():
    print("=== RACE (lost update) ===")
    print(f" no lock: {race(False)}   (expected < 2,000,000 — the race)")
    print(f" lock:    {race(True)}    (exactly 2,000,000 — fixed)")

    print("=== PRODUCER/CONSUMER ===")
    print(" results:", producer_consumer())

    print("=== DEADLOCK ===")
    print(" opposite order:  ", deadlock_demo(False))
    print(" consistent order:", deadlock_demo(True))

    print("=== WORKLOADS ===")
    print(f" I/O-bound  threads: {threads_io():.2f}s   async: {asyncio.run(async_io()):.2f}s")  # both ~0.5s
    print(f" CPU-bound  threads: {threads_cpu():.2f}s   processes: {procs_cpu():.2f}s")           # processes faster (GIL)

if __name__ == "__main__":
    main()   # NOTE: multiprocessing requires the __main__ guard on Windows/macOS
```

---

# 8. Testing / Verification

```python
def test():
    # With a lock, the counter is ALWAYS exactly 2N (deterministic correctness)
    assert race(use_lock=True, iterations=100_000, threads=2) == 200_000
    # Producer/consumer processes every item
    r = producer_consumer(); assert r == [i*i for i in range(10)]
    # Consistent lock order NEVER deadlocks
    assert "completed" in deadlock_demo(consistent_order=True)
    print("correctness tests passed")
    # Note: the NO-lock race is NONDETERMINISTIC — it USUALLY loses updates but occasionally hits 2N;
    # run it many times to see < 2N (that intermittency IS the lesson — lesson 01).
    losses = sum(1 for _ in range(5) if race(False, 500_000, 2) < 1_000_000)
    print(f"race lost updates in {losses}/5 runs (intermittent — that's why races are dangerous)")
test()
```

---

# 9. Stretch Goals

1. **Semaphore rate-limiter** (lesson 02): allow only N threads into a section at once (e.g., 3 concurrent "DB connections"); show the 4th blocks until one exits.
2. **Condition-variable producer/consumer** (lesson 02): rebuild Milestone 2 with an explicit `threading.Condition` + a `while`-guarded `wait()` (instead of `queue.Queue`) to see the primitive underneath.
3. **Deadlock via `try-lock` + backoff** (lesson 03): instead of consistent ordering, use `lock.acquire(timeout=...)` and release+retry on failure (break "no preemption") — compare to lock ordering.
4. **Async web scraper** (lesson 03): fetch many URLs with `asyncio.gather` vs a sequential loop; measure the I/O-concurrency win (use a real or mocked HTTP client).
5. **Amdahl's law demo:** vary the parallel fraction of a workload and measure speedup vs process count → plot diminishing returns.
6. **Atomic counter** (lesson 02): use `multiprocessing.Value` with a lock or a lock-free approach; compare to the threaded lock version.

---

# 10. Common Pitfalls

- **The race is intermittent:** without a lock it *usually* loses updates but sometimes gets lucky and hits 2N — that nondeterminism is *exactly* why races are dangerous (lesson 01). Run it repeatedly.
- **`__main__` guard for multiprocessing:** on Windows/macOS, `multiprocessing` re-imports the module — wrap the entry in `if __name__ == "__main__":` or it errors/forks endlessly.
- **Deadlock hangs forever:** always use `join(timeout=...)` to *detect* the deadlock rather than freezing your test run (Milestone 3).
- **GIL confusion:** threads *don't* speed up CPU-bound Python (GIL — lesson 01); expect `threads_cpu ≈ serial`, `procs_cpu` faster. But threads *do* help I/O-bound work (they release the GIL while blocked).
- **Holding a lock during slow work:** in producer/consumer, don't hold a lock across `sleep`/I/O — lock only the brief shared-state update (lesson 02).

---

# 11. What This Teaches (concept callbacks)

- **Races are real (lesson 01/02):** `count += 1` isn't atomic; you *watched* it lose updates and *fixed* it with a mutex — the canonical concurrency bug and its fix.
- **Producer/consumer + queues (lesson 02):** a bounded thread-safe queue coordinates producers/consumers with backpressure — the high-level tool over raw locks.
- **Deadlock & the fix (lesson 01/03):** opposite lock order → circular wait → hang; consistent ordering breaks it (one of the four Coffman conditions).
- **Match model to workload + the GIL (lesson 01/03):** I/O-bound → threads/async; CPU-bound → multiprocessing (the GIL blocks thread parallelism) — measured, not just stated.

---

# 12. Next Project Connection

Your concurrent programs produce data — but it lives in volatile memory and vanishes when they exit. To make it **persist**, you need a file system. The next project builds a **mini file system** with inodes, blocks, and journaling — so data survives, and survives crashes.

Next: **[File Systems — Project: Mini File System](../10%20-%20File%20Systems/04%20-%20Project%20-%20Mini%20File%20System.md)** — build an in-memory/on-disk file system with inodes, block allocation, directories, and a write-ahead journal for crash consistency.

> **You ran concurrent work (here); next you persist its results durably in a file system.** The projects complete the system-software layer.

---

## Notes
Correctness tests (locked counter, producer/consumer, consistent-order no-deadlock) are **deterministic** and pass reliably. The **race** and **timing** experiments are **nondeterministic/hardware-dependent** — the *point* is to observe the intermittent lost update, the deadlock hang, and the GIL's effect (threads ≈ serial for CPU work, processes faster). Run `main()` a few times.
