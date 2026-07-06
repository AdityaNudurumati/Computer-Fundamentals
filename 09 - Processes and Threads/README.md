# Processes and Threads (Module 9)

Doing many things at once — and the hardest bugs in software: **race conditions and deadlocks.**

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Processes and Threads](./01%20-%20Processes%20and%20Threads.md) | Process vs thread, concurrency vs parallelism, race conditions, mutexes/semaphores/condition variables, deadlock (4 conditions), CPU- vs I/O-bound, IPC, async/event loop, and Python's GIL |
| 02 | [Synchronization Primitives in Depth](./02%20-%20Synchronization%20Primitives%20in%20Depth.md) | Mutex/semaphore/condition variable/atomic/rwlock/barrier, the atomic CAS foundation, memory barriers & visibility, spin vs block, and choosing the right primitive |
| 03 | [Deadlock, Async & the Event Loop](./03%20-%20Deadlock%20Async%20and%20the%20Event%20Loop.md) | The 4 Coffman conditions & how to break each, detection/recovery, livelock/starvation, and the single-threaded event-loop/async model (cooperative vs preemptive) |
| 04 | 🛠️ [Project — Concurrency Lab](./04%20-%20Project%20-%20Concurrency%20Lab.md) | **Build it:** reproduce & fix a race condition, a thread-safe producer/consumer, trigger & prevent a deadlock, and measure threads vs async vs multiprocessing (see the GIL) |

## Where this sits in the roadmap

```
   Operating Systems (done)
   →  MODULE 9: Processes and Threads   ← you are here
      MODULE 10: File Systems ...
```

> **The one idea to carry forward:** *Sharing memory is the power and the peril of threads.* `count += 1` isn't atomic, so shared mutable state needs synchronization; match the tool to the work (I/O-bound → threads/async, CPU-bound → processes/cores); prevent deadlock with consistent lock ordering.
