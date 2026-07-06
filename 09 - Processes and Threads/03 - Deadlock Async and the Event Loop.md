# Deadlock, Async & the Event Loop — Concurrency Without (and With) Locks

> **Deep-dive 03 of Module 9 ([Processes and Threads](./01%20-%20Processes%20and%20Threads.md)).** Lesson 01 introduced deadlock and async; lesson 02 covered synchronization primitives. Here we go deep on **deadlock** (and its cousins), then the **event-loop / async model** that avoids shared-state races entirely. Prerequisites: Module 9 lessons 01–02, Module 8 (scheduling, blocking syscalls).

---

# 1. Definition

### What is deadlock? What is async?

- **Deadlock** is a state where two or more threads/processes are each **waiting forever** for a resource the other holds — none can proceed. It's the classic failure of lock-based concurrency (lesson 01).
- **Asynchronous (async) programming** is a concurrency model where a *single thread* juggles many tasks by starting slow operations and moving on to other work while they complete — coordinated by an **event loop** — instead of using multiple threads with shared-memory locks.

> **Two philosophies of concurrency (the crux of this lesson):**
> - **Shared-memory + locks (lessons 01–02):** many threads share data; correctness via mutexes/semaphores; risk = races and **deadlock**.
> - **Event loop + async (here):** one thread, no shared-state locks needed; concurrency via cooperative task-switching at `await` points; used by JavaScript, Python `asyncio`, Dart.

### Why does this matter?

**Deadlock** silently freezes production systems and is hard to reproduce — you must understand its causes to prevent it. **Async** is how modern high-concurrency systems (web servers handling 10,000s of connections, responsive UIs) achieve massive I/O concurrency *without* the overhead and hazards of thousands of threads (Module 8's context-switch cost, lesson 02's locking bugs).

> **Why a Software Engineer needs this:** deadlock and async are everywhere — every multi-lock system risks the former; every modern web/UI framework uses the latter. Knowing when to reach for threads-and-locks vs async, and how to avoid deadlock, is core concurrency judgment (tested heavily, and a top production-bug source).

---

# 2. Real-world Analogy

### Deadlock: the "narrow bridge" / "dining philosophers" analogy

- **Narrow bridge:** two cars meet head-on on a one-lane bridge; each waits for the other to back up; neither does → frozen forever. Each "holds" its half and "waits" for the other's half — a **circular wait**.
- **Dining philosophers:** 5 philosophers around a table, one fork between each pair. Each grabs the fork on their left, then waits for the fork on their right — but every right fork is someone else's left fork, already taken. All wait forever, all starve. This is the canonical deadlock: everyone holds one resource and waits for another in a cycle.

### Async: the "efficient chef" analogy

A single chef (one thread) cooking many dishes doesn't stand idle waiting for water to boil. They **start the water, then chop vegetables for another dish, then check the oven** — switching tasks whenever one is "waiting." The chef never does two things at the literal same instant (one thread), but by never idling on waits, they keep many dishes progressing (**concurrency**). The "start it and move on, come back when ready" is exactly `await`; the chef's mental to-do list is the **event loop**.

---

# 3. Internal Working

### The four conditions for deadlock (Coffman conditions — lesson 01)

Deadlock requires **all four** simultaneously; break **any one** and deadlock is impossible:
```
   1. MUTUAL EXCLUSION: a resource can be held by only one at a time (e.g., a mutex).
   2. HOLD AND WAIT:    a thread holds one resource while waiting for another.
   3. NO PREEMPTION:    a resource can't be forcibly taken away; only released voluntarily.
   4. CIRCULAR WAIT:    a cycle of threads each waiting for the next's resource (A→B→A).
```

### How to break each condition (prevention strategies)

```
   Break MUTUAL EXCLUSION: use lock-free/atomic structures (lesson 02) where possible → no exclusive hold.
   Break HOLD-AND-WAIT:    acquire ALL needed locks at once (all-or-nothing), or hold none while waiting.
   Break NO PREEMPTION:    use lock timeouts (try-lock; if it fails, release what you hold and retry).
   Break CIRCULAR WAIT:    impose a GLOBAL LOCK ORDERING — always acquire locks in the same order.
                           ← the most common, practical fix.
```

### Deadlock's cousins: livelock and starvation

```
   LIVELOCK: threads aren't blocked but keep reacting to each other and make NO progress
             (like two people stepping side-to-side in a hallway, mirroring, never passing).
   STARVATION: a thread never gets a resource because others keep winning it (a low-priority
               thread under greedy high-priority ones — Module 8's aging fixes this).
   → All three mean "no useful progress," but by different mechanisms.
```

### The event loop (how single-threaded async achieves concurrency)

> **New word — "event loop":** a single thread running a loop that: picks a ready task, runs it until it hits an `await` (a point where it must wait for I/O), **suspends** it, runs other ready tasks meanwhile, and **resumes** the suspended task when its I/O completes.
```
   loop:
     take a READY task from the queue
     run it until it AWAITS (yields control) or finishes
     if it awaited on I/O → register a callback; when the OS says I/O is done (Module 8),
        mark the task ready again
     repeat
   → ONE thread, but many tasks progress by never blocking on I/O. Cooperative, not preemptive.
```

### Cooperative vs preemptive (the key contrast with lessons 01–02/Module 8)

```
   PREEMPTIVE (threads, Module 8): the scheduler can switch threads ANYWHERE (timer interrupt)
        → shared data can be interrupted mid-update → RACES → need locks.
   COOPERATIVE (async): a task only yields at explicit `await` points → between awaits it runs
        ATOMICALLY on the single thread → NO shared-state races for non-awaited sections → usually no locks.
   → This is why async avoids most race conditions: nothing preempts you mid-computation.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Produce a deadlock (inconsistent lock order)

```python
import threading
lock_a, lock_b = threading.Lock(), threading.Lock()
def t1():
    with lock_a:
        with lock_b:  # ❌ acquires A then B
            ...
def t2():
    with lock_b:
        with lock_a:  # ❌ acquires B then A → opposite order → circular wait possible
            ...
# If t1 holds A and t2 holds B simultaneously, each waits for the other's lock → DEADLOCK.
```

### Step 2 — Fix it (break circular wait via lock ordering)

```python
def t1():
    with lock_a:
        with lock_b: ...     # both functions acquire A BEFORE B
def t2():
    with lock_a:             # ✅ same order as t1
        with lock_b: ...
# A consistent global order makes a cycle impossible → no deadlock. (Break condition #4.)
```
A common real pattern: transferring between accounts — always lock the lower account id first, regardless of transfer direction (lesson 01's example).

### Step 3 — Detect vs prevent vs avoid

```
   PREVENTION: design so a deadlock condition can never hold (lock ordering, no hold-and-wait).
   AVOIDANCE:  grant resources only if the system stays in a "safe state" (Banker's algorithm —
               theoretical; rarely used in practice due to needing advance knowledge).
   DETECTION + RECOVERY: let deadlocks happen, detect cycles (a wait-for graph), then recover
               (kill/rollback a victim). Databases do this — they detect deadlocks and abort
               one transaction (Module 15). Lock TIMEOUTS are a lightweight practical version.
   → In app code, PREVENTION via consistent lock ordering is the everyday go-to.
```

### Step 4 — The async model in action

```python
import asyncio
async def fetch(name, delay):
    print(f"start {name}")
    await asyncio.sleep(delay)     # AWAIT: suspend here; event loop runs OTHER tasks meanwhile
    print(f"done {name}")
    return name

async def main():
    # run three "I/O" tasks CONCURRENTLY on ONE thread:
    results = await asyncio.gather(fetch("A",2), fetch("B",1), fetch("C",3))
    print(results)
asyncio.run(main())
# Total time ≈ 3s (the longest), NOT 6s — while one awaits, others run. One thread, no locks.
```
> At each `await`, the task yields to the event loop, which runs other ready tasks. Between awaits, a task runs uninterrupted (cooperative) — so no locks are needed to protect its own local computation.

### Step 5 — When async helps vs when it doesn't (ties to lesson 01)

```
   ASYNC SHINES for I/O-BOUND concurrency: thousands of network/disk waits handled by one
        thread (or a few) — no thread-per-connection overhead (Module 8), no shared-state races.
        (Web servers, API gateways, scrapers, chat servers.)
   ASYNC DOESN'T HELP CPU-BOUND work: a long computation between awaits BLOCKS the whole event
        loop (single thread!) → all other tasks stall. For CPU parallelism use PROCESSES/threads
        across cores (lesson 01's multiprocessing / the GIL discussion).
   → Rule: async for waiting (I/O); parallelism (processes/cores) for computing.
```

### Step 6 — The gotcha: don't block the event loop

```python
async def bad():
    heavy_cpu_computation()        # ❌ blocks the SINGLE thread → every other task freezes
async def good(loop):
    await loop.run_in_executor(None, heavy_cpu_computation)  # ✅ offload to a thread/process pool
# Any long, non-awaiting call (CPU work or a BLOCKING syscall) stalls the whole loop.
```

### Step 7 — Choosing your concurrency model (the synthesis)

```
   I/O-bound, high concurrency (10k connections)      → ASYNC (event loop) — one thread, no races
   I/O-bound, moderate, simple code                    → THREADS (blocking is OK; scheduler parks them)
   CPU-bound, need parallelism                          → PROCESSES / multiple cores (bypass GIL, lesson 01)
   Shared mutable state among threads                   → LOCKS/atomics (lesson 02) + consistent order (deadlock!)
   Cross-machine concurrency                            → message passing / distributed (Module 19)
   → Many real systems combine: an async server that offloads CPU work to a process pool.
```

---

# 5. Visual Diagrams

### Deadlock cycle (circular wait)

```
   Thread 1 ──holds──▶ Lock A ──wanted by──▶ Thread 2
      ▲                                          │
      └──── wanted by ── Lock B ──held by ───────┘
   A cycle of "holds / waits-for" → nobody proceeds. Break the cycle (lock ordering) → no deadlock.
```

### Lock ordering breaks the cycle

```
   Both threads: acquire A, THEN B (never B then A)
   → impossible to form A→B and B→A simultaneously → no circular wait → no deadlock.
```

### The event loop (one thread, many tasks)

```
   Event loop (single thread):
   [Task A]run→await(I/O)→suspend ──┐
   [Task B]run→await→suspend ──┐    │   while A,B,C wait on I/O, the loop runs whoever is READY
   [Task C]run→await→suspend   │    │
        ...OS signals A's I/O done → A becomes ready → loop resumes A...
   No task blocks the thread on I/O → thousands progress concurrently, no shared-state locks.
```

---

# 6. Examples

**Dining philosophers deadlock:** all five grab their left fork simultaneously, then wait for the right → total freeze. Fix: make one philosopher pick up forks in the opposite order (breaks circular wait), or require picking up both forks atomically (breaks hold-and-wait).

**Database deadlock:** two transactions lock rows in opposite orders (Module 15); the DB **detects** the cycle and **aborts** one (you get a "deadlock detected" error to retry) — Step 3's detection-and-recovery in practice.

**Async web server:** Node.js / Python `asyncio` / Dart handle tens of thousands of simultaneous connections on one (or few) threads, because each request spends most time *awaiting* I/O; the event loop keeps them all progressing (Step 4).

**Blocking the loop (bug):** a synchronous `time.sleep(5)` or a heavy loop inside an `async` handler freezes the entire server for 5 seconds — all other requests stall (Step 6). Fix: `await asyncio.sleep(5)` or offload CPU work.

---

# 7. Programming Connection

### Deadlock and its fix (Python threads)
```python
import threading, time
a, b = threading.Lock(), threading.Lock()
# ❌ deadlock-prone: opposite orders
def t1(): 
    with a: time.sleep(0.1); 
    with b: pass
# ✅ safe: consistent ordering everywhere (acquire a before b)
def worker():
    with a:
        with b:
            ...   # do work
```

### try-lock with timeout (break "no preemption")
```python
import threading
lock = threading.Lock()
if lock.acquire(timeout=1):        # give up after 1s instead of waiting forever
    try: ...
    finally: lock.release()
else:
    ...  # couldn't get it → back off/retry (avoids indefinite deadlock)
```

### Async concurrency (Python asyncio)
```python
import asyncio, time
async def fetch(u): 
    await asyncio.sleep(1)          # simulate I/O wait (non-blocking)
    return u
async def main():
    t = time.time()
    results = await asyncio.gather(*(fetch(i) for i in range(100)))  # 100 tasks, 1 thread
    print(len(results), "in", round(time.time()-t,2), "s")           # ~1s, not 100s
asyncio.run(main())
```

### JavaScript — single-threaded event loop (Module 14 servers)
```javascript
// No shared-memory threads for your code; concurrency via the event loop + await:
const [a, b] = await Promise.all([fetch(u1), fetch(u2)]);   // both requests concurrent
// CPU-heavy work would block the loop → offload to a Web Worker (a real separate thread).
```

### Dart — async + isolates (lesson 01)
```dart
final results = await Future.wait([fetch(u1), fetch(u2)]);  // async I/O, one thread
final heavy = await Isolate.run(() => bigComputation());    // CPU work in a separate isolate
```

> **Unifying idea:** locks (lesson 02) make shared state safe but risk **deadlock** (break circular wait via ordering); the **event loop** avoids shared-state races by running one thread cooperatively — ideal for I/O concurrency, useless for CPU parallelism (use processes/cores, lesson 01).

---

# 8. State Representation

A deadlock as a **wait-for graph** (what detection algorithms build — Step 3):
```
   Nodes = threads; edges = "waits for a lock held by".
   T1 ──waits-for──▶ T2 ──waits-for──▶ T1        ← a CYCLE = deadlock detected
   (Databases build this graph; a cycle → abort a victim transaction, Module 15.)

   Async task states in the event loop:
   READY:     [T_a, T_c]        ← will run next
   RUNNING:   T_b               ← currently on the single thread
   WAITING:   [T_d (on socket), T_e (on timer)]   ← suspended at an await; resume when I/O done
   → The loop moves tasks WAITING → READY when the OS signals completion (Module 8).
```

---

# 9. Common Misconceptions

**❌ "Deadlock happens randomly and can't be prevented."**
✅ It requires all **four** Coffman conditions; break any one — usually via **consistent lock ordering** — and it's impossible. It's designed against, not left to luck.

**❌ "Async means multithreading / parallelism."**
✅ Async is typically **single-threaded** cooperative concurrency (one task at a time, switching at `await`). It gives **concurrency for I/O**, not CPU **parallelism** (which needs multiple cores/processes — lesson 01).

**❌ "Async code needs locks like threaded code."**
✅ Between `await` points a task runs uninterrupted on one thread (cooperative), so shared-state **races are largely avoided** without locks. (You still coordinate across awaits carefully.)

**❌ "Async makes everything faster."**
✅ Async helps **I/O-bound** concurrency (many waits). For **CPU-bound** work it's useless or harmful — a heavy computation **blocks the whole event loop** (Step 6). Use processes/cores instead.

**❌ "A blocking call inside async is fine."**
✅ A synchronous/blocking call (or long CPU loop) in an async handler **freezes the entire single thread** → all tasks stall. Use the async equivalent or offload to an executor (Step 6).

**❌ "Deadlock and livelock are the same."**
✅ Deadlock = threads **blocked** waiting forever. Livelock = threads **active** but making no progress (endlessly reacting). Starvation = a thread perpetually **denied** a resource. Different mechanisms, same "no progress."

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is deadlock? Give a simple example.
2. What is async/the event loop, and how is it different from threads?
3. Concurrency vs parallelism — where does async fit? (Lesson 01.)

**Intermediate**
4. State the four Coffman conditions and how to break each.
5. What's the most common practical deadlock fix? (Consistent lock ordering.)
6. When should you use async vs threads vs processes? (I/O-bound vs CPU-bound.)

**Advanced**
7. Explain deadlock detection (wait-for graph) and recovery (Module 15 databases).
8. Why does async avoid most shared-state races (cooperative vs preemptive)?
9. Why does blocking the event loop hurt, and how do you offload CPU work?
10. Livelock and starvation — how do they differ from deadlock and from each other?

---

# 11. Practice Questions

**Conceptual**
1. Why must all four deadlock conditions hold, and why is breaking one sufficient?
2. Why can a single-threaded event loop handle 10,000 connections but not 10,000 heavy computations?

**Reasoning**
3. Two functions lock (A then B) and (B then A). Show the deadlock and give the fix.
4. An async web server becomes unresponsive during a report-generation endpoint. Diagnose and fix.

**Selection**
5. Choose the model: (a) 50,000 concurrent websocket connections, (b) resizing 10,000 images fast, (c) a script making 200 API calls, (d) a shared in-memory counter across threads.

**Prediction**
6. `asyncio.gather` of 100 tasks that each `await asyncio.sleep(1)` — total time? *(~1s)* If each did a blocking `time.sleep(1)` instead? *(~100s)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the dining-philosophers deadlock and mark the four conditions.
2. Rewrite two opposite-order lock acquisitions into a consistent order.
3. Draw a wait-for graph with a cycle (deadlock) and one without.
4. List which of these are I/O-bound vs CPU-bound and pick async or processes: downloading files, hashing passwords, serving API requests, video encoding.

---

# 13. Programming Exercises (Python)

**1 — Reproduce and fix a deadlock:**
```python
import threading, time
a, b = threading.Lock(), threading.Lock()
def worker(first, second):
    with first:
        time.sleep(0.1)      # give the other thread time to grab its first lock
        with second:
            print("did work")
# ❌ deadlock: opposite orders
# threading.Thread(target=worker, args=(a,b)).start()
# threading.Thread(target=worker, args=(b,a)).start()
# ✅ fix: both use the SAME order
threading.Thread(target=worker, args=(a,b)).start()
threading.Thread(target=worker, args=(a,b)).start()
```

**2 — Compare async vs blocking for I/O concurrency:**
```python
import asyncio, time
async def io_task(): await asyncio.sleep(1)
async def main():
    t=time.time(); await asyncio.gather(*(io_task() for _ in range(50)))
    print("async 50 tasks:", round(time.time()-t,2), "s")   # ~1s
asyncio.run(main())
# Blocking equivalent: 50 × time.sleep(1) serially = ~50s (or 50 threads with overhead)
```

**3 — Offload CPU work so it doesn't block the loop:**
```python
import asyncio
def heavy(n): return sum(i*i for i in range(n))       # CPU-bound
async def main():
    loop = asyncio.get_running_loop()
    # ❌ heavy(10**7) here would freeze the loop; ✅ offload to a thread/process pool:
    result = await loop.run_in_executor(None, heavy, 10**7)
    print(result)
asyncio.run(main())
```

**4 — try-lock with timeout (avoid indefinite deadlock):**
```python
import threading
lock = threading.Lock()
def try_work():
    if lock.acquire(timeout=0.5):
        try: print("got lock")
        finally: lock.release()
    else:
        print("gave up (avoids waiting forever)")
```

---

# 14. Debugging Exercises (conceptual)

**1 — Inconsistent lock order (deadlock):**
```python
# ❌ transfer(A→B) locks A then B; transfer(B→A) locks B then A → deadlock under concurrency
# ✅ always lock the lower account id first, regardless of direction (break circular wait)
```

**2 — Blocking call in async (frozen server):**
```python
async def handler():
    data = requests.get(url)     # ❌ SYNCHRONOUS/blocking → freezes the whole event loop
    # ✅ use an async client: data = await aiohttp_get(url)  (or run_in_executor)
```

**3 — Using async for CPU parallelism:**
```python
# ❌ expecting asyncio.gather of CPU-heavy tasks to use multiple cores → it uses ONE thread
# ✅ use multiprocessing / a process pool for CPU-bound parallelism (lesson 01, GIL)
```

**4 — Livelock from over-polite retrying:**
```python
# ❌ two threads that both back off and retry in lockstep forever make no progress (livelock)
# ✅ add randomized backoff (jitter) so they don't keep colliding (Module 14/19 retry pattern)
```

---

# 15. Summary

- **Deadlock** = threads waiting forever for each other's resources. It needs **all four Coffman conditions** (mutual exclusion, hold-and-wait, no preemption, circular wait); break **any one** — most practically via **consistent lock ordering** — to prevent it.
- Handle deadlock by **prevention** (design), **avoidance** (safe-state, rare), or **detection + recovery** (wait-for graph → abort a victim; databases do this — Module 15; lock **timeouts** are a lightweight version). Watch also for **livelock** and **starvation**.
- The **event loop / async** model runs **one thread** that switches tasks cooperatively at `await` points — giving huge **I/O concurrency** with **no shared-state races and no locks** (used by JS, asyncio, Dart).
- Async is **cooperative** (yields only at awaits) vs threads' **preemptive** switching (races → locks). Async is for **I/O-bound** concurrency; **CPU-bound** work must use **processes/cores** (lesson 01) — and must not **block the event loop**.
- Choose the model by workload: async for many waits, processes for parallel compute, locks (lesson 02, ordered) for shared mutable state, message passing for cross-machine (Module 19).

---

# 16. Key Takeaways

1. **Deadlock is preventable** — break one of the four conditions; consistent lock ordering is the everyday fix.
2. **The event loop trades parallelism for simplicity** — one thread, no shared-state races, massive I/O concurrency.
3. **Cooperative (async) vs preemptive (threads)** is the core distinction: async avoids races because nothing preempts you mid-computation.
4. **Async ≠ parallelism** — it's for waiting (I/O), not computing; CPU work needs processes/cores and must never block the loop.
5. **Match model to workload** — async (I/O), processes (CPU), ordered locks (shared state), messaging (distributed) — the full concurrency toolkit from lessons 01–03.

---

# 17. Next Deep-Dive Connection

🎉 **Module 9 is now deep** — you can coordinate shared state safely (lesson 02), avoid deadlock, and choose between the lock-based and event-loop concurrency models (03). Together with scheduling (Module 8) this is the complete story of *running many things at once*.

The programs and threads you've been running produce data that must **outlive them** — persisted to disk with structure and durability. That's the file system's job, and its internals are the next module's deep-dive territory.

Next: **Module 10 — [File Systems](../10%20-%20File%20Systems/)** deep-dives (inodes, journaling & crash consistency; storage devices & durability), where the data your concurrent programs produce is safely, durably stored — building on the syscalls (Module 8 lesson 02) and durability concepts you've already met.

> **Scheduling (Module 8) + synchronization & async (Module 9) = how programs run concurrently and correctly. File systems (Module 10) = how their results persist.** The system-software layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** T1 holds A waits for B; T2 holds B waits for A → circular wait → deadlock. Fix: both acquire A **then** B (consistent global order).
- **Q4:** The report endpoint is doing **CPU-bound or blocking work inside the async handler**, freezing the single-threaded event loop → all requests stall. Fix: offload it via `run_in_executor` (thread/process pool) or make it truly async.
- **Q5:** (a) async; (b) processes/cores (CPU-bound); (c) async (I/O-bound); (d) threads + a lock/atomic (lesson 02).
- **Q6:** ~1s with `await asyncio.sleep` (all wait concurrently on one thread); ~100s with blocking `time.sleep` (it blocks the event loop, serializing everything) — the canonical "don't block the loop" lesson.
