# CPU Scheduling in Depth — Deciding Who Runs Next

> **Deep-dive 03 of Module 8 ([Operating Systems](./01%20-%20Operating%20Systems.md)).** Lesson 01 introduced scheduling and context switches; lesson 02 showed how blocking syscalls hand control to the scheduler. Here we go deep on the **algorithms** and their tradeoffs. Prerequisites: Module 8 lessons 01–02, Module 9 lesson 01 (processes/threads — studied around here).

---

# 1. Definition

### What is CPU scheduling?

**CPU scheduling** is the OS's decision, made continuously, of **which ready process/thread runs on each CPU core next, and for how long**. Because there are usually far more runnable tasks than cores (lesson 01), the scheduler rapidly switches among them to share the CPU — creating the illusion that everything runs at once.

> **New words:**
> - **Scheduler:** the kernel component that picks the next task to run.
> - **Time slice (quantum):** the maximum time a task runs before the scheduler considers switching.
> - **Preemption:** forcibly interrupting a running task (via the timer interrupt, lesson 01) to run another — vs *cooperative* scheduling where tasks must voluntarily yield.
> - **Ready queue:** the set of tasks ready to run (not blocked on I/O).

### Why does scheduling exist, and why are there many algorithms?

With more tasks than cores, *something* must choose who runs. That choice has **competing goals** that can't all be maximized at once:
```
   THROUGHPUT:      total work completed per unit time (favor long CPU-bound jobs).
   LATENCY/RESPONSE: how quickly an interactive task reacts (favor short/interactive jobs).
   FAIRNESS:        every task gets a reasonable share (no starvation).
   PREDICTABILITY:  meeting deadlines (real-time systems).
```
No single algorithm optimizes all four — a batch server prioritizes throughput; a desktop prioritizes responsiveness; a real-time system prioritizes deadlines. That's *why* many scheduling algorithms exist: each is a different balance of these goals.

> **Why a Software Engineer needs this:** scheduling explains why your program sometimes "pauses," why a UI stays responsive during heavy work, why too many threads slow things down (context-switch overhead, lesson 01), why priorities and `nice` values matter, and how latency-sensitive services are tuned. It underpins concurrency (Module 9) and system responsiveness (Module 18).

---

# 2. Real-world Analogy

### The "hospital emergency room triage" analogy

One doctor (a CPU core), many patients (tasks). How does the ER decide who's seen next?

- **First-come-first-served (FCFS):** treat in arrival order. Simple, but a patient with a broken toe arriving first delays a heart-attack patient behind them (the **convoy effect**).
- **Shortest job first:** treat quick cases first → more patients seen sooner (great throughput) — but a patient needing long care might **wait forever** if quick ones keep arriving (**starvation**).
- **Round robin:** give each patient a fixed slot, rotate. Fair, everyone gets attention — but constant switching wastes time re-reading charts (**context-switch overhead**).
- **Priority/triage:** the sickest are seen first (priority), but with a rule that long-waiting minor cases eventually get bumped up (**aging**) so they aren't ignored forever.

A real ER blends these — exactly like a modern OS scheduler (a **multilevel feedback queue**): fast attention for urgent/interactive cases, fairness so nobody starves, and limited switching overhead.

---

# 3. Internal Working

### CPU bursts vs I/O bursts (the key behavior scheduling exploits)

Programs alternate between **CPU bursts** (computing) and **I/O bursts** (waiting on disk/network — a blocking syscall, lesson 02):
```
   CPU-BOUND task:  long CPU bursts (e.g., video encode) — wants lots of CPU time.
   I/O-BOUND task:  short CPU bursts then blocks on I/O (e.g., a text editor, a server
                    waiting on the network) — wants QUICK, frequent, short CPU access.
   → Good schedulers FAVOR I/O-bound/interactive tasks for responsiveness, while still
     making progress on CPU-bound ones. (This is the core insight behind modern schedulers.)
```

### Preemptive vs non-preemptive

```
   NON-PREEMPTIVE (cooperative): a task runs until it blocks or voluntarily yields. Simple,
        but one misbehaving task can hog the CPU forever (freeze). (Old systems; some event loops.)
   PREEMPTIVE: the TIMER INTERRUPT (lesson 01) periodically returns control to the kernel,
        which can switch tasks even if the running one didn't yield. → responsiveness + fairness.
   → Modern OSes are preemptive: no single task can monopolize a core.
```

### The scheduler and the context switch (recap, lesson 01)

When the scheduler picks a new task, the kernel performs a **context switch**: save the current task's registers/PC/SP into its **PCB** (lesson 01), load the next task's, switch its page table (Module 7 lesson 02), and resume it in user mode. This costs time *and* disturbs caches/TLB (Modules 6–7) — so switching *too* often hurts (the time-slice tradeoff below).

---

# 4. Step-by-Step Explanation

### Step 1 — FCFS (First-Come, First-Served)

```
   Run tasks in arrival order, to completion (non-preemptive).
   + Simple, no starvation.
   − CONVOY EFFECT: a long job blocks all shorter ones behind it → terrible average wait
     and awful responsiveness. Rarely used alone.
```

### Step 2 — SJF / SRTF (Shortest Job / Shortest Remaining Time First)

```
   Pick the task with the shortest (remaining) CPU burst.
   + PROVABLY minimizes average waiting time.
   − Requires knowing burst lengths (you usually don't → estimate from history).
   − STARVATION: long jobs may never run if short ones keep arriving.
```

### Step 3 — Round Robin (RR)

```
   Each ready task gets a fixed TIME SLICE (quantum), then is preempted and moved to the
   back of the queue; the next task runs. Rotate.
   + Fair, responsive, no starvation.
   − Quantum choice is a TRADEOFF:
       too LARGE → behaves like FCFS (poor responsiveness).
       too SMALL → excessive context-switch overhead (Module 8 lesson 01/Modules 6-7).
     Typical quantum: ~10-100 ms — long enough to amortize switch cost, short enough to feel responsive.
```

### Step 4 — Priority scheduling (and aging)

```
   Each task has a PRIORITY; the scheduler runs the highest-priority ready task.
   + Important/interactive tasks get CPU first.
   − STARVATION: low-priority tasks may never run.
   Fix: AGING — gradually raise the priority of tasks that have waited a long time, so
        they eventually run. (The ER "bump up long-waiting patients" rule.)
   → Related: `nice` values on Linux let you lower a task's priority (be "nice" to others).
```

### Step 5 — Multilevel Feedback Queue (MLFQ) — what real OSes approximate

Real desktop/server schedulers blend the above into an adaptive scheme:
```
   Multiple queues at different priority levels, each with its own quantum:
   1. A new task starts in the HIGHEST-priority queue (short quantum).
   2. If it uses its whole quantum (CPU-bound) → DEMOTE it to a lower queue (longer quantum).
   3. If it yields/blocks quickly (I/O-bound, interactive) → keep it HIGH priority.
   4. Periodically BOOST all tasks (aging) to prevent starvation.
   → Result: interactive tasks (short bursts) stay responsive; CPU-hogs sink to lower
     priority but still make steady progress. No prior knowledge of burst length needed —
     the scheduler LEARNS behavior. (Windows, older Linux, macOS use variants of this.)
```
> **Modern Linux uses the CFS (Completely Fair Scheduler):** instead of fixed queues, it tracks each task's accumulated runtime ("virtual runtime") and always runs the one that has run the *least*, approximating perfect fairness while still favoring tasks that use little CPU (interactive). Same goals, elegant mechanism.

### Step 6 — Multicore and real-time scheduling

```
   MULTICORE: each core has a run queue; the scheduler balances load across cores and tries
        to keep a task on the SAME core (CPU AFFINITY) so its cache stays warm (Modules 6-7).
   REAL-TIME: some systems must meet deadlines (car brakes, audio). Special schedulers
        (rate-monotonic, earliest-deadline-first) guarantee timing — PREDICTABILITY over
        throughput/fairness. (A different goal entirely.)
```

---

# 5. Visual Diagrams

### Convoy effect (why FCFS hurts)

```
   Arrival: [P1: 100ms CPU][P2: 2ms][P3: 2ms]  (FCFS, in order)
   Timeline: P1████████████████████ P2▌ P3▌
   → P2, P3 (tiny jobs) wait ~100ms behind P1. Awful average wait/responsiveness.
```

### Round robin (fair rotation)

```
   quantum = 10ms.  Ready: P1, P2, P3 (all CPU-bound)
   P1▐P2▐P3▐P1▐P2▐P3▐...   each runs 10ms then rotates → everyone progresses, feels responsive
   (too-small quantum → the ▐ switches dominate = wasted overhead)
```

### Multilevel feedback queue

```
   Q0 (high prio, short quantum):  new & interactive tasks ──┐ use full quantum? → demote
   Q1 (medium):                     demoted CPU-bound tasks ──┤
   Q2 (low, long quantum):          CPU hogs                  ┘  (periodic BOOST prevents starvation)
   Interactive tasks stay in Q0 (responsive); CPU-bound sink but still run.
```

---

# 6. Examples

**Responsive desktop under load:** you export a video (CPU-bound) while typing in an editor (I/O-bound/interactive). MLFQ/CFS keeps the editor high-priority (short bursts) so typing stays smooth, while the export runs in the background — Step 5 in daily life.

**Convoy effect:** a batch system running FCFS where one giant job blocks a queue of tiny ones → everyone waits (Step 1). Switching to RR or SJF fixes the responsiveness.

**Starvation + aging:** a low-priority backup task never runs because higher-priority web requests keep arriving; **aging** eventually boosts it so it completes (Step 4).

**Too many threads:** spawning 10,000 CPU-bound threads on 8 cores means the scheduler context-switches constantly (Module 8 lesson 01), and cache/TLB stay cold (Modules 6–7) — throughput *drops*. The scheduling overhead explains Module 9's "more threads ≠ faster."

---

# 7. Programming Connection

### Influence scheduling from your program
```python
import os
os.nice(10)     # LOWER this process's priority (be "nice") → scheduler favors others
# On Linux: `nice -n 10 python job.py` runs it at lower priority;
#           `chrt` sets real-time policies; `taskset` pins CPU affinity (Step 6).
print(os.sched_getaffinity(0))   # which cores this process may run on
```

### Yielding and blocking (cooperate with the scheduler)
```python
import time
time.sleep(0)      # a hint to yield the CPU (blocks briefly → scheduler runs others)
time.sleep(1)      # blocks (I/O-like) → the process sleeps; CPU serves other tasks (lesson 02)
# A blocking syscall (read/recv) also parks the process → scheduler picks another (lesson 02).
```

### Why thread count should match the workload (Module 9)
```python
import os
# CPU-bound work: use about as many workers as CORES — more just adds context-switch overhead
workers = os.cpu_count()
# I/O-bound work: many more tasks are fine (most are BLOCKED/parked, not competing for CPU)
```

### Simulate a round-robin scheduler
```python
from collections import deque
def round_robin(tasks, quantum):     # tasks: {name: cpu_time_needed}
    q = deque(tasks.items()); time = 0; log = []
    while q:
        name, remaining = q.popleft()
        run = min(quantum, remaining)
        time += run; log.append((name, run, time))
        if remaining - run > 0:
            q.append((name, remaining - run))   # preempted → back of the queue
    return log
print(round_robin({"P1":50, "P2":10, "P3":10}, quantum=20))
```

> **Unifying idea:** the scheduler decides who gets the CPU the moment a task blocks (lesson 02) or the timer interrupt fires (lesson 01). Understanding it explains responsiveness, why blocking yields, why thread counts matter (Module 9), and how to tune latency-sensitive systems (Module 18).

---

# 8. State Representation

Tasks and the scheduler's view (ready queue + PCBs, lesson 01):
```
   RUNNING (core 0): P2  (interactive, in high-priority queue)
   READY QUEUE (by priority):
     Q0 (high): [ P5 (interactive) ]
     Q1 (med):  [ P1 (was CPU-bound, demoted) ]
     Q2 (low):  [ P7 (CPU hog), P9 (backup — aging will boost it) ]
   BLOCKED (not schedulable until I/O completes — lesson 02):
     P3 (waiting on disk read), P4 (waiting on network recv)

   On timer interrupt: save P2's context to its PCB → pick next (P5 from Q0) → context switch → run P5.
   When P3's disk I/O completes (interrupt): move P3 from BLOCKED → a ready queue.
```
Each task's saved state (registers, PC, SP, page-table pointer) lives in its **PCB** (lesson 01); a context switch is saving one PCB's worth of state and loading another's.

---

# 9. Common Misconceptions

**❌ "The scheduler runs tasks truly simultaneously on one core."**
✅ One core runs **one task at a time**, switching fast for the *illusion* of simultaneity (lesson 01). True simultaneity needs multiple cores (parallelism, Module 9).

**❌ "A smaller time slice is always more responsive/better."**
✅ Too-small quanta cause excessive **context-switch overhead** (cache/TLB cold, Modules 6–7), reducing throughput. It's a tradeoff (~10–100 ms typical).

**❌ "Priority scheduling is best — just prioritize important tasks."**
✅ Pure priority causes **starvation** of low-priority tasks; real schedulers add **aging** and fairness (MLFQ/CFS). Balance beats naive priority.

**❌ "More threads = more CPU = faster."**
✅ Beyond core count, extra runnable threads just add scheduling/switching overhead (lesson 01) and contention — often *slower* (Module 9's GIL/CPU-bound lesson).

**❌ "A blocked task wastes a CPU slot."**
✅ Blocked tasks are **not schedulable** (removed from the ready queue, lesson 02); the scheduler runs ready tasks. Blocking frees the CPU for others.

**❌ "The scheduler needs to know how long each job will run."**
✅ SJF wants that (usually estimated), but MLFQ/CFS **learn behavior** (demote CPU hogs, favor short bursts) without knowing burst lengths in advance (Step 5).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is CPU scheduling and why is it needed?
2. What is a time slice / quantum? What is preemption?
3. CPU-bound vs I/O-bound tasks — how does each want to be scheduled?

**Intermediate**
4. Compare FCFS, SJF, and Round Robin (pros/cons, convoy effect, starvation).
5. What is the time-slice tradeoff (too large vs too small)?
6. What is priority scheduling and how does aging prevent starvation?

**Advanced**
7. How does a multilevel feedback queue adapt to task behavior without knowing burst lengths?
8. What does Linux's CFS do differently (virtual runtime / fairness)?
9. How does multicore scheduling use CPU affinity, and why (caches — Modules 6–7)?
10. Why can too many threads reduce performance? (Context-switch overhead — Module 9.)

---

# 11. Practice Questions

**Conceptual**
1. Explain the competing goals of a scheduler and why no algorithm optimizes all.
2. Why do modern schedulers favor I/O-bound/interactive tasks?

**Analysis**
3. Given jobs P1(24ms), P2(3ms), P3(3ms) arriving together, compute average waiting time under FCFS vs SJF. *(FCFS: (0+24+27)/3=17; SJF: (0+3+6)/3=3)*
4. Why does a very small quantum hurt throughput?

**Reasoning**
5. A backup job never completes on a busy server. What's happening and what scheduler feature fixes it?
6. Your UI stutters while a background compute task runs. What scheduling behavior should keep the UI smooth, and why?

**Prediction**
7. On 8 cores, you run 2,000 CPU-bound threads. What happens to throughput and why?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a Gantt chart for FCFS vs Round Robin (quantum 4) for jobs A(10), B(4), C(4).
2. Compute average waiting time for SJF given four bursts of your choice.
3. Explain the convoy effect with a 3-job example.
4. Describe how MLFQ classifies an interactive vs a CPU-bound task over time.

---

# 13. Programming Exercises (Python)

**1 — Simulate and compare FCFS vs SJF average wait:**
```python
def avg_wait(bursts, order):
    t = 0; total = 0
    for name in order:
        total += t          # this job waited t before starting
        t += bursts[name]
    return total / len(order)
bursts = {"P1":24, "P2":3, "P3":3}
print("FCFS:", avg_wait(bursts, ["P1","P2","P3"]))                 # 17.0
print("SJF :", avg_wait(bursts, sorted(bursts, key=bursts.get)))   # 3.0
```

**2 — Round-robin scheduler with context-switch cost:**
```python
from collections import deque
def rr(tasks, quantum, switch_cost=1):
    q = deque(tasks.items()); clock = 0; timeline = []
    while q:
        name, rem = q.popleft()
        run = min(quantum, rem); clock += run
        timeline.append((name, clock))
        rem -= run
        if rem > 0:
            clock += switch_cost      # each switch costs time (Modules 6-8)
            q.append((name, rem))
    return clock, timeline
print(rr({"A":10,"B":4,"C":4}, quantum=4))   # note how switch_cost inflates total time
```

**3 — Set your process priority / affinity (Linux/Mac):**
```python
import os
try:
    os.nice(5)                                   # lower priority (be nice)
    print("affinity:", os.sched_getaffinity(0))  # allowed cores
except (AttributeError, PermissionError) as e:
    print("not supported here:", e)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Oversubscribing threads (context-switch thrash):**
```python
# ❌ 1000 CPU-bound worker threads on 8 cores → constant switching, cold caches → slower
# ✅ use ~cpu_count() workers for CPU-bound work (processes if Python GIL — Module 9)
```

**2 — A greedy loop starving the UI (cooperative context):**
```python
# ❌ a long CPU-bound loop on the UI/event-loop thread blocks everything (Module 9 event loop)
# ✅ offload heavy work to a background thread/process so the scheduler keeps the UI responsive
```

**3 — Busy-waiting instead of blocking:**
```python
# ❌ while not ready: pass    → spins, burns a full CPU, and the scheduler can't help others much
# ✅ block/sleep (a syscall, lesson 02) so the process parks and the CPU serves other tasks
```

---

# 15. Summary

- **CPU scheduling** decides which ready task runs next and for how long, sharing scarce cores among many tasks. It balances **competing goals** — throughput, latency/responsiveness, fairness, predictability — which is why many algorithms exist.
- Programs alternate **CPU bursts** and **I/O bursts**; good schedulers **favor I/O-bound/interactive tasks** (short bursts) for responsiveness while progressing CPU-bound ones.
- **Preemptive** scheduling (via the timer interrupt, lesson 01) prevents any task from hogging a core. **FCFS** (convoy effect), **SJF** (optimal average wait but starvation), and **Round Robin** (fair; quantum is a switch-overhead tradeoff) are the building blocks.
- **Priority + aging** avoids starvation; the **multilevel feedback queue** and Linux's **CFS** adapt to behavior (favor interactive, demote CPU hogs) without knowing burst lengths.
- **Context switches cost** time + cold caches/TLB (Modules 6–8) — so too-small quanta and too-many threads hurt (Module 9). **Multicore** uses **affinity** to keep caches warm; **real-time** schedulers guarantee deadlines.

---

# 16. Key Takeaways

1. **Scheduling is a tradeoff among throughput, responsiveness, fairness, and deadlines** — no algorithm wins all; the right one depends on the goal.
2. **Modern schedulers (MLFQ/CFS) favor interactive tasks and learn behavior** — keeping UIs and servers responsive under load.
3. **Preemption (timer interrupt) guarantees no task monopolizes a core** — the basis of responsive multitasking (lesson 01).
4. **Context switches aren't free** — too-small quanta and oversubscribed threads waste CPU on switching and cold caches (Modules 6–8, Module 9).
5. **Blocking yields the CPU; busy-waiting wastes it** — cooperate with the scheduler by blocking, and match thread count to the workload (Module 9).

---

# 17. Next Deep-Dive Connection

🎉 **Module 8 is now deep** — you understand the kernel boundary programs cross to request resources (02) and how the scheduler shares the CPU among them (03). Together these are how the OS *manages* the machine (lesson 01).

But the tasks being scheduled — **processes and threads** — share memory and race with each other, creating the hardest bugs in software. How do we coordinate them safely?

Next: **Module 9 — [Processes and Threads](../09%20-%20Processes%20and%20Threads/)** deep-dives (synchronization primitives in depth; deadlock, async & the event loop), where the scheduling and blocking you just learned meet **race conditions, locks, and concurrency models**.

> **The scheduler decides who runs; synchronization (Module 9) decides how concurrent tasks safely share data.** Together they are the full concurrency story that started with lesson 01's context switches.

---

## Answers to Section 11
- **Q3:** FCFS order P1,P2,P3: waits 0, 24, 27 → avg **17ms**. SJF order P2,P3,P1: waits 0, 3, 6 → avg **3ms**. SJF minimizes average wait.
- **Q4:** Each switch costs time + cold caches/TLB (Modules 6–8); a tiny quantum means switches happen constantly, so a large fraction of CPU time is overhead rather than useful work → lower throughput.
- **Q5:** **Starvation** under priority scheduling — higher-priority work keeps preempting it. **Aging** (gradually raising a waiting task's priority) ensures it eventually runs.
- **Q6:** The UI task is I/O-bound/interactive (short bursts); an MLFQ/CFS scheduler keeps it high-priority so it preempts the CPU-bound task quickly on each event → smooth UI. Also offload heavy work off the UI thread.
- **Q7:** Throughput drops/plateaus: only 8 can truly run at once; 2000 runnable threads cause heavy context-switching (Module 8 lesson 01) and cache/TLB thrash (Modules 6–7), wasting CPU on overhead. Use ~8 workers (Module 9).
