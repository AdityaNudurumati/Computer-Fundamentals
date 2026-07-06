# Operating Systems (Module 8)

The privileged program that **manages the hardware and shares it safely among all other programs.** Begins the System Software layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Operating Systems](./01%20-%20Operating%20Systems.md) | Kernel vs user mode, system calls (traps), interrupts & the timer interrupt, CPU scheduling, context switches & the PCB, and how the OS realizes virtual memory |
| 02 | [System Calls & the Kernel Boundary](./02%20-%20System%20Calls%20and%20the%20Kernel%20Boundary.md) | The trap mechanism, the syscall table & ABI, argument validation, why syscalls are expensive (buffering), user/kernel data copying, blocking & the scheduler, and seccomp sandboxing |
| 03 | [CPU Scheduling in Depth](./03%20-%20CPU%20Scheduling%20in%20Depth.md) | CPU vs I/O bursts, preemption, FCFS/SJF/Round Robin/priority tradeoffs, aging, the multilevel feedback queue & Linux CFS, multicore affinity, and why too many threads hurt |
| 04 | 🛠️ [Project — CPU Scheduler Simulator](./04%20-%20Project%20-%20CPU%20Scheduler%20Simulator.md) | **Build it:** implement FCFS/SJF/Round Robin/Priority/MLFQ, measure turnaround/waiting/response, and see the convoy effect, SJF optimality, the quantum tradeoff, and MLFQ favoring interactive tasks |

## Where this sits in the roadmap

```
   Hardware layer (done: Modules 4–7)
   →  MODULE 8: Operating Systems   ← you are here (starts System Software)
      MODULE 9: Processes and Threads ...
```

> **The one idea to carry forward:** *The OS is the gatekeeper between user programs and hardware.* Everything your code does with the outside world (`print`, `open`, sockets) traps into the kernel via a **system call**; multitasking is the illusion of fast **context switching** driven by the **timer interrupt**.
