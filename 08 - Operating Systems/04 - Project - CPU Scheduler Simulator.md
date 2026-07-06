# Project — Build a CPU Scheduler Simulator

> **Hands-on project for Module 8 ([Operating Systems](./01%20-%20Operating%20Systems.md)).** You'll build a scheduler that runs multiple processes under different algorithms — **FCFS, SJF, Round Robin, Priority, and a Multilevel Feedback Queue** — and measure turnaround/waiting time to *see* the tradeoffs the OS lessons described. Prerequisites: OS lessons 01–03 (scheduling, context switches, the timer interrupt).

---

# 1. Project Overview

You'll build **schedsim** — a discrete-event CPU scheduler simulator. It models a set of **processes** (each with an arrival time and CPU burst), a **clock**, and pluggable **scheduling algorithms**. It runs each algorithm and reports metrics — **turnaround time, waiting time, response time** — so you can *compare* FCFS's convoy effect, SJF's optimality, Round Robin's fairness, and MLFQ's adaptiveness (lesson 03).

**Why this cements Module 8:** lesson 03 explained the algorithms and their tradeoffs abstractly. Here you *implement them* and *measure* the metrics — watching the convoy effect inflate waiting time, seeing SJF minimize it, and observing how the quantum affects Round Robin. The scheduler decides "who runs next," which you saw is the heart of how the OS shares the CPU (lesson 01).

> **The payoff:** you'll produce a comparison table showing exactly why each algorithm behaves as the lessons said — abstract scheduling theory turned into numbers you generated.

---

# 2. Learning Objectives

- Model **processes** (arrival, burst, priority) and a **scheduler** clock/queue (lesson 01/03).
- Implement **FCFS, SJF, Round Robin, Priority, and MLFQ** (lesson 03).
- Compute scheduling **metrics**: turnaround, waiting, response time.
- *Observe* the **convoy effect** (FCFS), SJF optimality, the Round Robin **quantum tradeoff**, priority **starvation**, and MLFQ's favoring of interactive tasks (lesson 03).
- Model **preemption** and (conceptually) **context-switch cost** (lesson 01/03).

---

# 3. Prerequisites

- OS lessons 01 (scheduling/context switch/PCB), 02 (blocking → scheduler), 03 (FCFS/RR/priority/MLFQ, quantum, preemption).
- Basic Python (classes, lists, a simple event loop).

---

# 4. What You'll Build (spec)

```
   Process(pid, arrival, burst, priority):  the workload.
   Metrics per process: completion, turnaround (= completion − arrival),
     waiting (= turnaround − burst), response (= first-run − arrival).
   Schedulers (each returns a timeline + per-process metrics):
     • FCFS  — first-come-first-served (non-preemptive) → shows the convoy effect
     • SJF   — shortest job first (non-preemptive) → minimizes average waiting
     • RR    — round robin with a quantum (preemptive) → fair, quantum tradeoff
     • PRIORITY — highest priority first (preemptive) → risk of starvation
     • MLFQ  — multilevel feedback queue → favors short/interactive bursts (lesson 03)
   A comparison report of average turnaround/waiting/response across algorithms.
```

---

# 5. Architecture / Design

```
   Workload: a list of Process(arrival, burst, priority).
   A scheduler advances a CLOCK, picks which process runs (per its policy), decrements the running
   process's remaining burst, records first-run (response) and completion (turnaround).
   PREEMPTIVE schedulers (RR/Priority/MLFQ) re-decide each time step (or each quantum) — modeling the
   TIMER INTERRUPT handing control back to the scheduler (lesson 01/03).
   → metrics = (completion, turnaround, waiting, response) per process → averages compared across algos.
```

---

# 6. Step-by-Step Build

### Milestone 1 — The Process model + metrics

```python
from dataclasses import dataclass, field

@dataclass
class Process:
    pid: int
    arrival: int
    burst: int
    priority: int = 0
    remaining: int = field(init=False)
    start: int = -1          # first time it runs (for response time)
    completion: int = -1
    def __post_init__(self): self.remaining = self.burst

def metrics(procs):
    rows = []
    for p in procs:
        turnaround = p.completion - p.arrival
        waiting = turnaround - p.burst
        response = p.start - p.arrival
        rows.append((p.pid, turnaround, waiting, response))
    n = len(procs)
    avg = lambda i: round(sum(r[i] for r in rows) / n, 2)
    return rows, {"avg_turnaround": avg(1), "avg_waiting": avg(2), "avg_response": avg(3)}
```

### Milestone 2 — FCFS (non-preemptive) → the convoy effect (lesson 03)

```python
def fcfs(procs):
    procs = sorted(procs, key=lambda p: p.arrival)
    clock = 0
    for p in procs:
        if clock < p.arrival: clock = p.arrival     # CPU idle until the process arrives
        p.start = clock
        clock += p.burst                             # run to completion (non-preemptive)
        p.completion = clock
    return procs

# Convoy effect: a long job first makes short jobs wait behind it (lesson 03).
```

### Milestone 3 — SJF (shortest job first) → minimizes average waiting (lesson 03)

```python
def sjf(procs):
    procs = list(procs); clock, done = 0, []
    remaining = sorted(procs, key=lambda p: p.arrival)
    ready = []
    while remaining or ready:
        while remaining and remaining[0].arrival <= clock:
            ready.append(remaining.pop(0))
        if not ready:
            clock = remaining[0].arrival; continue    # jump to next arrival
        ready.sort(key=lambda p: p.burst)             # pick the SHORTEST available job
        p = ready.pop(0)
        p.start = clock; clock += p.burst; p.completion = clock; done.append(p)
    return done
```

### Milestone 4 — Round Robin (preemptive, quantum) → fair, quantum tradeoff (lesson 03)

```python
from collections import deque

def round_robin(procs, quantum=2):
    procs = sorted(procs, key=lambda p: p.arrival)
    clock, i, q = 0, 0, deque()
    order = list(procs)
    while order and order[0].arrival <= clock: q.append(order.pop(0))
    while q:
        p = q.popleft()
        if p.start == -1: p.start = clock             # first run → response time
        run = min(quantum, p.remaining)               # run for one quantum (or less)
        clock += run; p.remaining -= run
        # any processes that ARRIVED during this quantum join the queue
        while order and order[0].arrival <= clock: q.append(order.pop(0))
        if p.remaining > 0: q.append(p)               # not done → back of the queue (preempted)
        else: p.completion = clock
        if not q and order:                            # CPU idle → jump to next arrival
            clock = order[0].arrival; q.append(order.pop(0))
    return procs
# quantum too large → behaves like FCFS; too small → context-switch overhead dominates (lesson 03).
```

### Milestone 5 — Priority (preemptive) → risk of starvation (lesson 03)

```python
def priority_preemptive(procs, lower_is_higher=True):
    procs = list(procs)
    clock = 0
    total = sum(p.burst for p in procs)
    end = max(p.arrival for p in procs) + total
    while any(p.completion == -1 for p in procs):
        ready = [p for p in procs if p.arrival <= clock and p.remaining > 0]
        if not ready:
            clock += 1; continue
        # pick highest priority (lower number = higher priority by convention)
        p = min(ready, key=lambda x: x.priority if lower_is_higher else -x.priority)
        if p.start == -1: p.start = clock
        p.remaining -= 1; clock += 1                  # run 1 time unit, then RE-DECIDE (preemptive)
        if p.remaining == 0: p.completion = clock
    return procs
# Low-priority processes can STARVE if high-priority ones keep arriving (lesson 03) — fix with aging (stretch).
```

### Milestone 6 — Multilevel Feedback Queue → favors short/interactive bursts (lesson 03)

```python
def mlfq(procs, quanta=(1, 2, 4)):
    """3 priority queues; a process that uses its full quantum is DEMOTED to a lower queue (longer quantum)."""
    procs = sorted(procs, key=lambda p: p.arrival)
    clock = 0
    queues = [deque() for _ in quanta]                # queues[0] = highest priority
    order = list(procs)
    def admit():                                       # move arrived processes into the top queue
        while order and order[0].arrival <= clock: queues[0].append(order.pop(0))
    admit()
    while any(q for q in queues) or order:
        level = next((i for i, q in enumerate(queues) if q), None)
        if level is None:                              # all empty but more will arrive
            clock = order[0].arrival; admit(); continue
        p = queues[level].popleft()
        if p.start == -1: p.start = clock
        run = min(quanta[level], p.remaining)
        clock += run; p.remaining -= run
        admit()
        if p.remaining == 0:
            p.completion = clock
        elif level + 1 < len(queues):
            queues[level + 1].append(p)                # used full quantum → DEMOTE (CPU-bound sinks)
        else:
            queues[level].append(p)                    # already lowest → stay
    return procs
# Short/interactive jobs finish in high queues (fast response); CPU-hogs sink but still progress (lesson 03).
```

---

# 7. Reference Implementation (compare all algorithms)

```python
def make_workload():
    # (pid, arrival, burst, priority)
    return [Process(1, 0, 8, 2), Process(2, 1, 4, 1), Process(3, 2, 9, 3), Process(4, 3, 5, 2)]

def run_all():
    algos = {
        "FCFS": lambda p: fcfs(p),
        "SJF": lambda p: sjf(p),
        "RR(q=2)": lambda p: round_robin(p, quantum=2),
        "Priority": lambda p: priority_preemptive(p),
        "MLFQ": lambda p: mlfq(p),
    }
    print(f"{'Algorithm':12} {'avg_turnaround':>15} {'avg_waiting':>12} {'avg_response':>13}")
    for name, fn in algos.items():
        procs = make_workload()                # fresh copy per algorithm
        _, m = metrics(fn(procs))
        print(f"{name:12} {m['avg_turnaround']:>15} {m['avg_waiting']:>12} {m['avg_response']:>13}")

if __name__ == "__main__":
    run_all()
    # Observe: SJF has the lowest avg waiting; FCFS shows the convoy effect; RR has good response;
    #          MLFQ favors short jobs' response time (lesson 03).
```

---

# 8. Testing / Verification

```python
def test():
    # FCFS: single process → waiting 0, turnaround = burst
    p = fcfs([Process(1, 0, 5)])
    assert p[0].completion == 5 and (p[0].completion - p[0].arrival) == 5
    # SJF minimizes average waiting vs FCFS on the classic case (lesson 03)
    def avg_wait(fn):
        procs = [Process(1,0,24), Process(2,0,3), Process(3,0,3)]
        _, m = metrics(fn(procs)); return m["avg_waiting"]
    assert avg_wait(sjf) < avg_wait(fcfs)          # SJF wins (3 vs 17 in the classic example)
    # RR: all processes eventually complete
    procs = round_robin([Process(1,0,5), Process(2,0,5)], quantum=2)
    assert all(p.completion != -1 for p in procs)
    # MLFQ: all complete
    procs = mlfq([Process(1,0,3), Process(2,0,6), Process(3,1,2)])
    assert all(p.completion != -1 for p in procs)
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Aging** (lesson 03): in Priority/MLFQ, gradually raise the priority of long-waiting processes → prevent starvation. Show a starved process now completes.
2. **Context-switch cost** (lesson 01/03): add a small time penalty per switch; show that a too-small RR quantum wastes time on switching (the quantum tradeoff, quantified).
3. **I/O bursts** (lesson 03): give processes alternating CPU/IO bursts; a process that blocks on IO leaves the CPU (yields to the scheduler — lesson 02) and returns later. Show MLFQ favoring IO-bound (interactive) tasks.
4. **Gantt chart:** print a text timeline of which process ran each time unit (visualize the convoy effect and RR interleaving).
5. **Linux CFS-style fairness** (lesson 03): track per-process "virtual runtime" and always run the one that has run least; compare to RR.
6. **Randomized workloads:** generate many random workloads and average metrics per algorithm → statistically compare (which minimizes waiting? which gives best response?).

---

# 10. Common Pitfalls

- **Idle time:** when no process has arrived yet, the CPU is idle — advance the clock to the next arrival (don't count idle as running). FCFS/SJF/RR all need this.
- **Fresh workload per algorithm:** each scheduler mutates `remaining`/`start`/`completion` — use a *fresh copy* of the process list per run, or metrics are wrong (the reference does this).
- **Response vs turnaround vs waiting:** response = first *start* − arrival; turnaround = completion − arrival; waiting = turnaround − burst. Mixing them up gives nonsense comparisons.
- **Preemption bookkeeping:** RR/Priority/MLFQ must record `start` on the *first* run only, and re-queue correctly on preemption (arrivals during a quantum join before the preempted process, in typical implementations).
- **Priority convention:** decide whether lower number = higher priority (common) and be consistent.

---

# 11. What This Teaches (concept callbacks)

- **The scheduler decides who runs (lesson 01/03):** you implemented the policy that shares the single CPU among many processes — the heart of multitasking.
- **Convoy effect & SJF optimality (lesson 03):** your metrics *show* FCFS's long-job-blocks-short-jobs problem and SJF minimizing average waiting.
- **Preemption & the quantum tradeoff (lesson 01/03):** RR re-decides each quantum (the timer interrupt); too-small quanta waste time on switches (the context-switch-cost stretch goal quantifies it).
- **MLFQ favors interactive tasks (lesson 03):** short bursts finish in high queues (fast response); CPU-hogs get demoted — exactly why real OSes feel responsive under load.
- **Starvation & aging (lesson 03):** pure priority starves low-priority work; aging fixes it — you can demonstrate both.

---

# 12. Next Project Connection

Your scheduler ran *one* process at a time, switching between them — but real programs run **concurrent threads that share memory**, creating race conditions and deadlocks. The next project confronts that: you'll build a thread-safe producer/consumer, *reproduce a race condition and fix it with a lock*, and demonstrate a deadlock.

Next: **[Processes & Threads — Project: Concurrency Lab](../09%20-%20Processes%20and%20Threads/04%20-%20Project%20-%20Concurrency%20Lab.md)** — reproduce and fix a race condition, build a thread-safe producer/consumer, trigger and prevent a deadlock, and compare threads vs async vs multiprocessing.

> **You scheduled processes onto the CPU (here); next you confront what happens when concurrent threads share data.** The projects continue through system software.

---

## Notes
The scheduler *logic* tests are deterministic (given a workload) and should pass reliably. The **insight** comes from `run_all()`'s comparison table and the Gantt-chart stretch goal — seeing *why* each algorithm behaves as lesson 03 described, in metrics you generated. Try varying the workload (add a long job first for FCFS's convoy effect) and the RR quantum.
