# Synchronization Primitives in Depth — Coordinating Concurrent Access Safely

> **Deep-dive 02 of Module 9 ([Processes and Threads](./01%20-%20Processes%20and%20Threads.md)).** Lesson 01 introduced race conditions, mutexes, and the GIL; here we go deep on *how* synchronization primitives work — down to the atomic hardware instruction — and how to choose among them. Prerequisites: Module 9 lesson 01, Module 6 lesson 03 (caches/coherence), Module 8 (scheduling/blocking).

---

# 1. Definition

### What is a synchronization primitive?

A **synchronization primitive** is a low-level tool that coordinates concurrent threads/processes so they access shared data correctly — preventing race conditions (lesson 01) by controlling *who* can enter a **critical section** and *when*.

> **Recall (lesson 01):** a **race condition** happens when the result depends on unpredictable thread interleaving (e.g., `count += 1` is really load-add-store, which can interleave and lose updates). A **critical section** is code touching shared data that must not run in two threads at once. Synchronization primitives enforce that.

The core primitives:
```
   MUTEX (lock):        mutual exclusion — one thread in the critical section at a time.
   SEMAPHORE:           a counter permitting up to N concurrent holders.
   CONDITION VARIABLE:  lets a thread WAIT until some condition becomes true (and be notified).
   ATOMIC operation:    an indivisible read-modify-write, needing no lock for simple ops.
   BARRIER:             makes threads wait until all reach a common point.
   READ-WRITE LOCK:     many concurrent readers OR one exclusive writer.
```

### Why do these exist? Why isn't shared memory enough?

Threads share memory (lesson 01) — that's their power (fast communication) and peril (races). The hardware executes `count += 1` as *separate* load/add/store instructions (Module 5), and the scheduler (Module 8) can interleave threads *anywhere*. Without coordination, concurrent updates corrupt data unpredictably and intermittently — the hardest bugs to reproduce.

Synchronization primitives provide **atomicity** (an operation completes without interference) and **ordering/visibility** (changes become visible to other threads at defined points, despite per-core caches — Module 6 lesson 03). They're the vocabulary for writing correct concurrent code.

> **Why a Software Engineer needs this:** every server, UI, and parallel program shares state. Choosing and using the right primitive correctly is the difference between correct code and intermittent corruption/deadlocks — heavily tested and a top source of real production bugs.

---

# 2. Real-world Analogy

### The "shared bathroom / meeting room" analogies

- **Mutex = a single-key bathroom.** Only the person holding the one key can be inside (the critical section). Others wait for the key. Exactly one at a time → mutual exclusion.
- **Semaphore = a parking lot with N spaces + a counter sign.** Up to N cars enter; the sign counts free spaces. When full (counter 0), arrivals wait until someone leaves (increments the counter). A mutex is a semaphore with N=1.
- **Condition variable = a waiting room with a "your table is ready" call.** You don't want to repeatedly ask "is a table free?" (wasteful spinning); you **wait** in the room, releasing your spot, until the host **notifies** you the condition ("table ready") holds — then you re-check and proceed.
- **Read-write lock = a whiteboard.** Many people can *read* it simultaneously, but *writing* requires exclusive access (nobody reads a half-written note).
- **Barrier = "nobody starts the meeting until everyone arrives."** All threads wait at the barrier until the last one reaches it, then all proceed together.

These map one-to-one to the primitives — pick the analogy that matches your coordination need.

---

# 3. Internal Working

### The atomic foundation: compare-and-swap (CAS)

Every lock ultimately relies on a special **atomic CPU instruction** that reads *and* writes a memory location in one uninterruptible step (the hardware guarantees no interleaving), because acquiring a lock must itself be race-free:
```
   Compare-And-Swap (CAS):  atomically do → if memory[addr] == expected: memory[addr] = new; return success
                                            else: return failure
   Test-And-Set:            atomically set a flag to 1 and return its OLD value.
   → These are single instructions the CPU executes atomically (locking the cache line via
     coherence, Module 6 lesson 03). Locks, atomics, and lock-free structures are BUILT on them.
```

### How a mutex is built (on top of CAS)

```
   lock():   loop: if CAS(lock_flag, 0→1) succeeds → we hold the lock, enter critical section.
                    else → the lock is held; WAIT (see below).
   unlock(): set lock_flag = 0 (and wake a waiter).
```
**How to wait** distinguishes lock types:
```
   SPINLOCK: keep retrying CAS in a tight loop ("spin"). Good ONLY if the wait is very short
             (avoids the cost of sleeping), but BURNS CPU while spinning.
   BLOCKING MUTEX: if the lock is taken, the thread SLEEPS (a syscall, Module 8) so the
             scheduler runs others; it's woken when the lock frees. Better for longer waits.
   → Real mutexes often "spin briefly, then block" (adaptive).
```

### Memory visibility and barriers (ties to Module 6 lesson 03)

Because each core caches memory (Module 6 lesson 03), a write by thread A on core 1 may sit in core 1's cache, invisible to thread B on core 2. Locks and atomics include **memory barriers** (fences) that force writes to become visible and prevent the CPU/compiler from reordering operations across the barrier:
```
   Acquiring a lock → an "acquire barrier": subsequent reads see the latest data.
   Releasing a lock → a "release barrier": prior writes are made visible to others.
   → This is WHY you can't just use a plain shared flag for signaling — without a barrier,
     another thread may never see your write. Use locks/atomics/`volatile`-like types.
```

### Condition variables and the wait/notify pattern

A condition variable lets a thread **release a lock and sleep** until notified, avoiding busy-waiting:
```
   with lock:
       while not condition:      # ALWAYS re-check in a loop (spurious wakeups + races)
           cond.wait()           # atomically: release lock + sleep; on wake: reacquire lock
       # condition is true here; proceed
   ...
   # another thread:
   with lock:
       change_state()
       cond.notify()             # wake a waiter (or notify_all)
```

---

# 4. Step-by-Step Explanation

### Step 1 — The mutex (mutual exclusion), correctly

```python
import threading
lock = threading.Lock()
counter = 0
def increment():
    global counter
    for _ in range(100000):
        with lock:            # acquire (blocks if held) → critical section → release on exit
            counter += 1      # now atomic w.r.t. other threads (no lost updates, lesson 01)
```
Rules: **hold the lock as briefly as possible** (long critical sections serialize threads, killing parallelism), and **always release** it (the `with` statement guarantees this even on exceptions).

### Step 2 — The semaphore (limit concurrency to N)

Use when up to N threads may proceed — e.g., a pool of N database connections or limiting concurrent downloads:
```python
import threading
sem = threading.Semaphore(3)   # allow 3 concurrent holders
def worker():
    with sem:                   # acquire (blocks if 3 already in) → do work → release
        do_limited_resource_work()
# A mutex is a Semaphore(1). Semaphores also coordinate producer/consumer counts.
```

### Step 3 — Condition variable (wait for a state, not spin)

The right way to wait for "the queue is non-empty" without wasting CPU:
```python
import threading, collections
buf = collections.deque(); cond = threading.Condition()
def producer(item):
    with cond:
        buf.append(item); cond.notify()      # signal a waiting consumer
def consumer():
    with cond:
        while not buf:                        # loop-guard (not `if`) — re-check on wake
            cond.wait()                       # release lock + sleep until notified
        return buf.popleft()
```
> **Always guard `wait()` with a `while` loop**, never `if` — because of **spurious wakeups** and because another thread may have changed the state between notify and reacquire.

### Step 4 — Atomics (lock-free simple operations)

For simple counters/flags, an **atomic** avoids lock overhead entirely by using CAS directly:
```
   atomic increment: loop { old = load(x); if CAS(x, old→old+1) break }  ← no lock needed
   → Faster than a mutex for tiny operations; the basis of LOCK-FREE data structures.
   Python: the GIL (lesson 01) makes some ops effectively atomic, but don't rely on it;
           use threading.Lock or multiprocessing for real guarantees.
   Java: AtomicInteger; C++: std::atomic; Go: sync/atomic.
```

### Step 5 — Read-write locks and barriers

```
   READ-WRITE LOCK: when reads vastly outnumber writes (e.g., a config read by many threads,
        rarely updated). Many readers concurrently OR one exclusive writer → more parallelism
        than a plain mutex. (Careful: writers can starve if readers never stop → fairness policy.)
   BARRIER: parallel algorithms with phases — all threads must finish phase 1 before ANY starts
        phase 2. threading.Barrier(n) blocks until n threads arrive, then releases them together.
```

### Step 6 — Choosing the right primitive

```
   Protect a critical section (one at a time)          → MUTEX
   Limit concurrency to N (resource pool)              → SEMAPHORE
   Wait for a condition/state change                    → CONDITION VARIABLE (+ mutex)
   Simple counter/flag, hot path                        → ATOMIC (lock-free)
   Read-heavy shared data, rare writes                  → READ-WRITE LOCK
   Phase synchronization across threads                 → BARRIER
   Producer/consumer queue                              → a thread-safe QUEUE (built from the above)
   → Prefer the HIGHEST-LEVEL tool that fits (e.g., queue.Queue over hand-rolled locks) — fewer bugs.
```

### Step 7 — Correctness pitfalls (preview deadlock, lesson 03)

```
   • Holding a lock too long → serializes threads (kills parallelism; sometimes deadlock).
   • Acquiring multiple locks in inconsistent order → DEADLOCK (lesson 03).
   • Forgetting to release (early return/exception) → permanent block. Use `with`/RAII.
   • Using `if` instead of `while` around wait() → acting on a false condition.
   • Relying on a plain shared flag without a barrier → the other thread never sees it (Section 3).
```

---

# 5. Visual Diagrams

### Mutex protecting a critical section

```
   Thread A: ──lock──[ critical section: count+=1 ]──unlock──▶
   Thread B: ────────wait for lock───────────────lock──[ ... ]──unlock──▶
   Only one thread inside at a time → no interleaving → no lost update (lesson 01).
```

### CAS loop (the atomic foundation)

```
   increment(x):
     old = load(x)
     while NOT CAS(x, expected=old, new=old+1):   ← atomic; retries if another thread changed x
         old = load(x)
   → Single hardware instruction (CAS) makes the read-modify-write indivisible.
```

### Condition variable wait/notify

```
   consumer:  with lock:  while empty: cond.wait()  → (releases lock, sleeps)
   producer:  with lock:  add item; cond.notify()   → wakes a consumer
   consumer:  (wakes, REACQUIRES lock, RE-CHECKS while, then proceeds)
```

---

# 6. Examples

**Lost update fixed (lesson 01):** two threads each incrementing a shared counter 1M times without a lock end below 2M (races); wrapping `count += 1` in a mutex yields exactly 2M — the critical section is now atomic (Step 1).

**Connection pool:** a `Semaphore(10)` caps concurrent database connections at 10; the 11th caller blocks until one is released — protecting a limited resource (Step 2).

**Producer/consumer:** a worker sleeps on a condition variable until items arrive, using zero CPU while waiting, then wakes on `notify` — vs a busy-wait loop that pins a core (Step 3).

**Read-write lock:** a config object read by 50 threads and updated once a minute uses a read-write lock so the 50 readers proceed concurrently, blocking only briefly during the rare write (Step 5).

---

# 7. Programming Connection

### Python — the standard primitives
```python
import threading, queue
lock = threading.Lock()               # mutex
sem = threading.Semaphore(5)          # up to 5 concurrent
cond = threading.Condition()          # wait/notify
rlock = threading.RLock()             # reentrant (same thread can re-acquire)
barrier = threading.Barrier(4)        # wait for 4 threads
q = queue.Queue()                     # thread-safe queue (built on locks+conditions)

# Prefer the high-level queue for producer/consumer:
def producer(): q.put(item)
def consumer(): item = q.get(); q.task_done()   # blocks until an item is available
```

### The GIL caveat (lesson 01) — locks still needed for invariants
```python
# The GIL serializes bytecode, but COMPOUND operations still race:
counter = 0
def bump():
    global counter
    counter += 1          # ❌ still not atomic across threads (load/add/store) — use a lock
# ✅ with lock: counter += 1   — or use multiprocessing for true parallelism (lesson 01)
```

### Other languages (same concepts)
```java
// Java: synchronized blocks, ReentrantLock, Semaphore, AtomicInteger, ReadWriteLock
synchronized(obj) { count++; }        // mutex via monitor
```
```go
// Go: sync.Mutex, sync.WaitGroup, channels (preferred: "share by communicating")
mu.Lock(); count++; mu.Unlock()
```
```c
// C: pthread_mutex_t, pthread_cond_t, C11 <stdatomic.h>
pthread_mutex_lock(&m); shared++; pthread_mutex_unlock(&m);
```

> **Unifying idea:** every language offers the same family (mutex/semaphore/condition/atomic), all built on the hardware's **atomic CAS** + **memory barriers**. Choosing the right one and holding locks briefly + in consistent order is the craft of correct concurrency.

---

# 8. State/Memory Representation

A mutex and the shared data it protects, across two cores (Module 6 lesson 03):
```
   Shared memory:  lock_flag = 1 (held by Thread A)   counter = 41
   Core 0 (Thread A): in critical section, counter cached & being updated → 42
        on UNLOCK: RELEASE BARRIER flushes counter=42 to be visible; lock_flag → 0
   Core 1 (Thread B): spinning/blocked on lock_flag
        on ACQUIRE (CAS 0→1 succeeds): ACQUIRE BARRIER → now reads counter = 42 (fresh, not stale)
   → Without the barriers, Core 1 might read a STALE counter from its own cache. The lock
     provides BOTH mutual exclusion AND visibility (Section 3).
```
The atomic CAS on `lock_flag` works by the cache-coherence protocol (MESI, Module 6 lesson 03) giving one core exclusive ownership of that cache line during the operation.

---

# 9. Common Misconceptions

**❌ "The GIL means I don't need locks in Python."**
✅ The GIL serializes *bytecode*, but compound operations (`count += 1`, check-then-act) still race across threads (lesson 01). Use locks/atomics for invariants; use multiprocessing for CPU parallelism.

**❌ "A mutex and a semaphore are interchangeable."**
✅ A mutex = mutual exclusion (one holder, ownership); a semaphore = a counter (up to N holders, no ownership). Use a mutex for critical sections, a semaphore for resource counting.

**❌ "Guarding `wait()` with `if` is fine."**
✅ Use a **`while` loop** — spurious wakeups and races between notify and reacquire mean the condition may be false when you wake. `if` acts on stale state.

**❌ "A shared boolean flag safely signals between threads."**
✅ Without a **memory barrier** (via a lock/atomic), another thread may never see your write due to per-core caches (Module 6 lesson 03). Use proper synchronization, not a plain flag.

**❌ "Spinlocks are always faster (no sleeping)."**
✅ Spinning **burns CPU**; it's only good for very short waits. For longer waits, a blocking mutex (sleep + let the scheduler run others, Module 8) is far better.

**❌ "More/finer locking is always safer."**
✅ Over-locking serializes threads (kills parallelism) and multiplies deadlock risk (lesson 03). Lock the *minimum*, briefly, in a consistent order — or use lock-free/high-level structures.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a critical section and why protect it?
2. Mutex vs semaphore — the difference?
3. What is a condition variable used for?

**Intermediate**
4. How is a mutex built on top of an atomic instruction (CAS)?
5. Why must you loop (`while`) around `cond.wait()`?
6. Spinlock vs blocking mutex — when to use each?

**Advanced**
7. What is a memory barrier and why is a plain shared flag insufficient? (Module 6 lesson 03.)
8. What are atomics/lock-free operations and when are they preferable?
9. What is a read-write lock and when does it help (and how can writers starve)?
10. Why does the GIL not remove the need for locks in Python? (Lesson 01.)

---

# 11. Practice Questions

**Conceptual**
1. Explain why `count += 1` needs a lock even though it's "one line."
2. Why do locks provide *visibility*, not just mutual exclusion?

**Selection**
3. Choose a primitive: (a) limit to 4 concurrent API calls, (b) protect a shared list, (c) wait until a queue is non-empty, (d) a hot counter incremented by many threads, (e) config read by many, written rarely.

**Reasoning**
4. A worker busy-waits `while not ready: pass`. What's wrong and what should it use?
5. Why can holding a lock during a slow I/O call destroy throughput?

**Prediction**
6. Two threads increment a shared counter 1,000,000 times each without a lock. Is the result exactly 2,000,000? Why not?

**Design**
7. Sketch a thread-safe bounded producer/consumer queue using a mutex + condition variables.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write the CAS-based pseudocode for `lock()` and `unlock()`.
2. Show an interleaving where two unsynchronized `count += 1` operations lose an update (lesson 01).
3. Rewrite a busy-wait loop into a condition-variable wait/notify.
4. Decide mutex vs semaphore vs rwlock for three scenarios of your choice and justify.

---

# 13. Programming Exercises (Python)

**1 — Race, then fix with a lock:**
```python
import threading
counter = 0
lock = threading.Lock()
def bump(use_lock):
    global counter
    for _ in range(200000):
        if use_lock:
            with lock: counter += 1
        else:
            counter += 1
for use in (False, True):
    counter = 0
    ts = [threading.Thread(target=bump, args=(use,)) for _ in range(2)]
    [t.start() for t in ts]; [t.join() for t in ts]
    print("lock" if use else "no lock", "→", counter)   # no lock: < 400000; lock: 400000
```

**2 — Semaphore limiting concurrency:**
```python
import threading, time
sem = threading.Semaphore(3)
def task(i):
    with sem:                       # at most 3 run this block at once
        print("start", i); time.sleep(0.5); print("end", i)
ts = [threading.Thread(target=task, args=(i,)) for i in range(9)]
[t.start() for t in ts]; [t.join() for t in ts]
```

**3 — Producer/consumer with a condition variable:**
```python
import threading, collections, time
buf = collections.deque(); cond = threading.Condition(); DONE = object()
def producer():
    for i in range(5):
        with cond: buf.append(i); cond.notify()
        time.sleep(0.1)
    with cond: buf.append(DONE); cond.notify()
def consumer():
    while True:
        with cond:
            while not buf: cond.wait()      # while-guarded wait
            item = buf.popleft()
        if item is DONE: break
        print("consumed", item)
threading.Thread(target=consumer).start(); producer()
```

**4 — Prefer the high-level queue (fewer bugs):**
```python
import threading, queue
q = queue.Queue(maxsize=5)          # thread-safe; blocks when full/empty
def consumer():
    while (item := q.get()) is not None:
        print("got", item); q.task_done()
threading.Thread(target=consumer, daemon=True).start()
for i in range(10): q.put(i)
q.put(None); q.join()
```

---

# 14. Debugging Exercises (conceptual)

**1 — Missing lock on a compound operation:**
```python
# ❌ check-then-act race: two threads both see balance >= amount, both withdraw → overdraft
if balance >= amount: balance -= amount
# ✅ make the check + update atomic under a lock
with lock:
    if balance >= amount: balance -= amount
```

**2 — `if` instead of `while` around wait:**
```python
with cond:
    if not ready:      # ❌ spurious wakeup / state changed → proceeds on false condition
        cond.wait()
    use_resource()
# ✅ while not ready: cond.wait()
```

**3 — Holding a lock during slow I/O:**
```python
with lock:
    data = slow_network_call()   # ❌ all other threads block for the whole network wait
# ✅ do I/O OUTSIDE the lock; lock only the brief shared-state update
data = slow_network_call()
with lock: shared.append(data)
```

**4 — Signaling via a plain flag (visibility bug):**
```python
# ❌ thread A sets `stop = True`; thread B loops `while not stop` and may never see it
# ✅ use threading.Event() (built on a lock/condition) for correct cross-thread signaling
stop = threading.Event(); ...; stop.set(); ...; while not stop.is_set(): ...
```

---

# 15. Summary

- **Synchronization primitives** coordinate concurrent access to shared data, providing **atomicity** and **visibility** to prevent race conditions (lesson 01). Core tools: **mutex** (one holder), **semaphore** (up to N), **condition variable** (wait/notify), **atomic** (lock-free simple ops), **read-write lock**, **barrier**.
- All are built on an **atomic hardware instruction (compare-and-swap)** plus **memory barriers** that force cross-core visibility (Module 6 lesson 03) — which is why a plain shared flag is unsafe.
- **Mutexes** protect critical sections (hold briefly, always release, consistent order); **spinlocks** suit very short waits, **blocking mutexes** longer ones (sleep + scheduler, Module 8).
- **Condition variables** avoid busy-waiting — always guard `wait()` with a **`while`** loop (spurious wakeups). **Atomics** beat locks for hot simple counters; **read-write locks** suit read-heavy data.
- **Choose the highest-level tool that fits** (e.g., a thread-safe `queue`) to reduce bugs. The **GIL doesn't remove the need for locks** in Python (lesson 01).

---

# 16. Key Takeaways

1. **Shared mutable state needs synchronization** — `count += 1` is not atomic; locks/atomics make it so.
2. **Locks give both mutual exclusion AND visibility** (memory barriers) — plain flags don't (Module 6 lesson 03).
3. **All primitives rest on atomic CAS + barriers** — the hardware foundation of correct concurrency.
4. **Match the primitive to the need** (mutex/semaphore/condition/atomic/rwlock/barrier) and prefer high-level structures (queues) when possible.
5. **Hold locks minimally, never during slow I/O, always in consistent order** — the recipe for correctness and performance (deadlock avoidance → lesson 03).

---

# 17. Next Deep-Dive Connection

Synchronization prevents races — but using multiple locks carelessly creates a new failure: **deadlock**, where threads wait on each other forever. And there's an entirely different way to handle concurrency without shared-memory locks at all: the **event loop** and **async/await**.

Next: **[03 - Deadlock, Async & the Event Loop](./03%20-%20Deadlock%20Async%20and%20the%20Event%20Loop.md)** — the four deadlock conditions and how to break them, livelock/starvation, and the single-threaded async model (used by JavaScript, asyncio, and Dart) that sidesteps shared-state races entirely.

> **Locks (here) make shared state safe but risk deadlock; the event loop (next) avoids shared-state races by design.** Together they complete Module 9's concurrency toolkit that began with lesson 01's races and the scheduler (Module 8).

---

## Answers to Section 11
- **Q3:** (a) semaphore(4); (b) mutex; (c) condition variable; (d) atomic (or mutex); (e) read-write lock.
- **Q4:** Busy-waiting burns a full CPU and can starve others; it should **block** on a condition variable / Event (sleep until notified) so the scheduler runs other work (Module 8).
- **Q5:** Other threads needing that lock are blocked for the *entire* I/O duration, serializing everything → throughput collapses. Do I/O outside the lock; lock only the brief state update.
- **Q6:** No — without a lock the load-add-store interleaves and updates are lost; the result is unpredictable and usually less than 2,000,000 (lesson 01's race).
- **Q7:** A bounded buffer + a mutex + two condition variables ("not full" for producers, "not empty" for consumers); producers wait while full, consumers wait while empty, each notifying the other — or just use `queue.Queue(maxsize=N)`.
