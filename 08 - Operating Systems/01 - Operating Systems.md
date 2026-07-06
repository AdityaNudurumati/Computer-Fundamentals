# Operating Systems — The Manager of the Machine

> **Module 8 of the [ROADMAP](../ROADMAP.md).** Prerequisites: the whole Hardware layer ([Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) especially — virtual memory, page faults). This module introduces the **privileged program that shares the hardware among all other programs.** It begins the System Software layer.

---

# 1. Definition

### What is an operating system?

An **operating system (OS)** is the master program that **manages the computer's hardware and shares it safely among all other programs.** Windows, Linux, macOS, Android, and iOS are operating systems.

It provides two things:
1. **Abstractions** — clean, simple interfaces that hide messy hardware (a "file" instead of raw disk sectors; a "process" instead of manual CPU juggling).
2. **Management** — it decides *who* gets the CPU, *how much* memory, and *when* devices are used, while keeping programs isolated from each other.

> **New word — "kernel":** The core of the OS — the always-running, most-privileged part that directly controls hardware (CPU scheduling, memory, devices). "The kernel" and "the OS core" mean the same thing. Everything else (the GUI, utilities) sits *around* the kernel.

### Why does the OS exist? Why was it invented?

Recall from Computer Fundamentals that early computers ran **one program at a time**, and the programmer manually controlled every device. Three problems forced the invention of the OS:

1. **Hardware is hard.** Every disk, printer, and network card has different low-level details. Without the OS, *every* program would need to know how to talk to *every* device. The OS provides one clean interface (**abstraction**).
2. **Sharing is necessary.** A modern computer runs dozens of programs at once on a few CPU cores and limited RAM. Something must fairly and safely **share** those resources (**management**).
3. **Programs must be isolated.** A buggy or malicious program must not crash or spy on others (**protection**). Recall virtual memory from Module 7 — that isolation is an OS job.

> **Why a Software Engineer needs this:** *Every* program you write runs on an OS. Files, network sockets, threads, memory allocation, permissions, process crashes — all are OS services. Understanding the OS explains program behavior, limits, and whole classes of bugs (permission errors, resource exhaustion, "why is my process being killed?").

---

# 2. Real-world Analogy

### The "apartment building manager" analogy

Think of the computer as an **apartment building** and programs as **tenants**:

- **The building manager (kernel)** controls shared resources: heating (CPU time), rooms (memory), the mailroom and utilities (I/O devices).
- **Tenants (programs)** don't rewire the electricity themselves — they *ask the manager* ("I need hot water"). That request is a **system call**.
- **The manager enforces rules:** tenant A can't enter tenant B's apartment (**memory isolation**); no tenant can hog all the heat forever (**fair scheduling**); only the manager has the master keys (**privileged/kernel mode**).
- If a tenant misbehaves, the manager can **evict** them (kill the process) without harming the others.

This captures the OS's whole job: **abstract the building's plumbing, share it fairly, and keep tenants safely apart.**

### The "restaurant kitchen with one chef, many orders" analogy (for scheduling)

One chef (CPU core), many orders (programs) waiting. The **head waiter (scheduler)** decides which order the chef works on next, and switches between them so no table waits forever — even though the chef only cooks one dish at a time. That rapid switching creates the *illusion* that all tables are served simultaneously. That's **CPU scheduling** and the illusion of multitasking.

---

# 3. Internal Working

### The two-world split: user mode vs kernel mode

The CPU itself has (at least) two privilege levels, enforced in hardware:

```
   KERNEL MODE (privileged):   can execute ANY instruction, touch ANY memory,
                               control devices directly.  ← only the OS runs here.
   USER MODE   (restricted):   cannot touch hardware or other programs' memory
                               directly; must ASK the kernel.  ← your programs run here.
```

> **Why two modes?** Protection. If every program ran with full hardware access, one bug or virus could destroy everything. By running apps in **user mode** and reserving dangerous operations for **kernel mode**, the OS becomes a gatekeeper. This hardware-enforced boundary is the foundation of all system security (Module 20).

### The system call — crossing the boundary

When a user-mode program needs something only the kernel can do (read a file, send network data, allocate memory), it makes a **system call** ("syscall"):

```
   1. Program puts the request + arguments in registers (e.g., "read file #3").
   2. It executes a special TRAP instruction (syscall/int) → CPU switches to KERNEL MODE.
   3. The kernel validates the request (are you allowed? are the arguments safe?),
      performs it (talks to the device), and puts the result in a register.
   4. CPU switches back to USER MODE; the program resumes with the result.
```

> **New word — "system call":** A controlled, well-defined request from a user program to the kernel to perform a privileged operation. Examples: `read`, `write`, `open`, `fork`, `exec`, `mmap`, `socket`. **Every** interaction with files, network, or devices ultimately goes through syscalls — even `print("hi")` becomes a `write` syscall.

### Interrupts — how the OS regains control and reacts to hardware

The OS can't "watch" everything in a loop — that would waste the CPU. Instead it uses **interrupts**:

> **New word — "interrupt":** A signal (from hardware or a timer) that abruptly pauses the CPU's current work, jumps to a kernel handler, then resumes. It's how the machine reacts to events *without* constantly checking.

```
   Hardware interrupt: a key is pressed / network packet arrives / disk finishes →
        device raises an interrupt → CPU jumps to the kernel's handler → OS reacts.
   Timer interrupt:   a hardware timer fires every few milliseconds → the kernel
        regains control → runs the SCHEDULER (this is how preemptive multitasking works!).
```

> **This is the key mechanism** behind multitasking: a **timer interrupt** periodically yanks control back to the kernel, which can then switch to another program. Without it, a program that never voluntarily yields could freeze the whole machine.

---

# 4. Step-by-Step Explanation

### Step 1 — The core jobs of an OS

The OS has four classic responsibilities:
```
   1. PROCESS MANAGEMENT — create/run/stop programs; schedule the CPU among them.
   2. MEMORY MANAGEMENT  — give each program memory; manage virtual memory & swapping.
   3. FILE/STORAGE MANAGEMENT — organize data on disk as files/directories (Module 10).
   4. DEVICE / I-O MANAGEMENT  — talk to keyboard, screen, disk, network via drivers.
```
Plus cross-cutting duties: **security/permissions**, **networking**, and providing the **user interface** (shell/GUI).

### Step 2 — Memory management (building on Module 7)

The OS gives each program a private **virtual address space** (Module 7). It:
- decides which physical RAM frames back each virtual page (**page table** setup),
- handles **page faults** (loads missing pages from disk),
- **swaps** rarely-used pages out to disk when RAM is tight,
- kills processes that exceed limits (Linux's "OOM killer" — Out Of Memory).

> This is where Module 7's virtual memory becomes concrete: *the OS is the thing that builds and updates those page tables and services page faults.*

### Step 3 — CPU scheduling (sharing one core among many programs)

With more programs than CPU cores, the **scheduler** rapidly switches between them (context switching, Step 4), creating the illusion of simultaneity. Common algorithms:
```
   FCFS (First-Come-First-Served): simple; a long job blocks everyone (convoy effect).
   Round Robin: each program gets a small time slice (quantum), then rotates. Fair.
   Priority: higher-priority tasks run first (risk: starvation of low-priority).
   Multilevel Feedback Queue: real OSes blend these — favors interactive tasks,
                              demotes CPU-hogs. (Used by Linux/Windows in practice.)
```
Key tradeoff: **throughput** (total work done) vs **latency/responsiveness** (how quickly an interactive task reacts). A desktop favors responsiveness; a batch server favors throughput.

### Step 4 — The context switch (how switching actually works)

To switch from program A to program B, the kernel must **save A's state and restore B's**:
```
   1. Timer interrupt (or syscall) traps into the kernel.
   2. SAVE program A's context: all registers, program counter, stack pointer →
      stored in A's process control block (PCB) in kernel memory.
   3. Scheduler picks program B.
   4. RESTORE B's context: reload B's registers, PC, SP; switch to B's page table.
   5. Return to USER MODE running B, exactly where B left off.
```
> **A context switch isn't free** — it costs time (saving/restoring state) *and* trashes the CPU cache/TLB (Module 7), since B's data isn't cached yet. This is why spawning thousands of threads can *slow* a program: switching overhead dominates. (Ties directly to Module 9.)

> **New word — "PCB (Process Control Block)":** the kernel's data structure holding everything it needs to know about a process — its ID, saved registers, memory map, open files, priority, state. The OS keeps one PCB per process.

### Step 5 — What happens on `print("hello")` (full trace)

```
   Python: print("hello")
      → CPython calls the C library's write()
      → write() executes a TRAP instruction → CPU switches to KERNEL MODE
      → kernel's write handler validates, sends bytes to the terminal device driver
      → driver moves bytes toward the screen hardware
      → kernel returns; CPU switches back to USER MODE
      → your program continues
```
That "simple" print crossed the user/kernel boundary via a syscall. **Every** output does.

### Step 6 — Types of kernels (design tradeoff)

```
   Monolithic kernel (Linux): all core services (scheduler, memory, drivers, filesystems)
        run together in kernel mode. Fast (no boundary-crossing between services),
        but a driver bug can crash the whole kernel.
   Microkernel (e.g. seL4, parts of macOS): only the bare minimum in kernel mode;
        drivers/filesystems run as user-mode services. More robust/isolated,
        but more boundary-crossings → historically slower.
```

---

# 5. Visual Diagrams

### The layered view (where the OS sits)

```
   ┌─────────────────────────────────────────────┐
   │   USER PROGRAMS (browser, Python, games)     │  ← user mode
   │      │  system calls (read/write/fork...)     │
   ├──────▼──────────────────────────────────────┤
   │              THE KERNEL (OS core)             │  ← kernel mode
   │  scheduler │ memory mgr │ file systems │ net  │
   │            │ device drivers               │   │
   ├───────────────────────────────────────────── ┤
   │           HARDWARE (CPU, RAM, disk, NIC)      │
   └───────────────────────────────────────────────┘
```

### The user/kernel boundary crossing (a syscall)

```
   USER MODE                          KERNEL MODE
   ─────────                          ───────────
   program runs
   needs to read a file
   put args in registers
   TRAP instruction  ───────────────▶ switch to kernel mode
                                       validate + perform read (talk to disk driver)
                                       put result in register
   resume with result ◀─────────────  switch back to user mode
```

### Context switch timeline

```
   Program A running │ timer interrupt │ kernel: save A, pick B, restore B │ Program B running
   ──────────────────┼─────────────────┼──────────────────────────────────┼──────────────────
                     ▲ trap to kernel                                       ▲ back to user mode
                                     (cache/TLB now "cold" for B)
```

---

# 6. Examples

**Real-world:** You have a browser, music player, and code editor open on a 4-core laptop running 300+ threads. The OS scheduler interleaves them so all feel responsive — that's Round-Robin-style scheduling + fast context switches in action.

**Syscall example (Linux, observed):** running `strace ls` shows `ls` making syscalls like `openat`, `read`, `write`, `close` — proving even a trivial command constantly asks the kernel.

**Isolation example:** A crashing app shows "Program stopped working" but your other apps keep running. The OS caught the fault (e.g., illegal memory access → a **segmentation fault**), killed just that process, and protected the rest — thanks to user-mode + virtual-memory isolation.

**Scheduling example:** A CPU-bound video export runs in the background while your mouse still moves smoothly — the scheduler keeps giving the interactive UI thread quick turns.

---

# 7. Programming Connection

### Python — syscalls hide behind everyday functions
```python
import os
fd = os.open("data.txt", os.O_RDONLY)  # 'open' SYSCALL → returns a file descriptor
data = os.read(fd, 100)                # 'read' SYSCALL
os.close(fd)                           # 'close' SYSCALL
print(os.getpid())                     # your process ID (the OS assigned it)
```
> A **file descriptor** is a small integer the kernel hands you to refer to an open file/socket — an OS abstraction. `open()`, `read()`, `write()`, `print()` all become syscalls.

### C — syscalls via the standard library
```c
#include <unistd.h>
write(1, "hello\n", 6);   // 'write' syscall directly; fd 1 = standard output
```

### Any language: exit codes & signals are OS concepts
```python
import sys
sys.exit(1)     # returns exit code 1 to the OS (0 = success, nonzero = error)
# Ctrl+C sends the SIGINT signal; the OS delivers it to your process.
```

> **The unifying idea:** high-level calls (`print`, `open`, `requests.get`) are thin wrappers that eventually **trap into the kernel via syscalls**. The OS is always the intermediary between your code and the hardware.

---

# 8. Memory Representation

The kernel tracks each process in a **PCB**; here's a conceptual view of two processes:
```
   Process Control Block (in KERNEL memory, per process):
   ┌───────────────────────────────────────────────┐
   │ PID: 4021        State: RUNNING                 │
   │ Saved registers: PC=0x40312C, SP=0x7ffe...      │  ← restored on context switch
   │ Page table pointer → its virtual address space  │  ← memory isolation (Module 7)
   │ Open file descriptors: 0=stdin,1=stdout,3=data  │
   │ Priority, CPU time used, parent PID...           │
   └───────────────────────────────────────────────┘
```
Each process's **virtual address space** (managed by the OS) typically looks like:
```
   High addr │ Stack   │  ↓ grows down (function frames, Module 5)
             │  ...    │
             │ Heap    │  ↑ grows up (malloc/new, dynamic allocation)
             │ Data    │  global/static variables
   Low addr  │ Code    │  the program's instructions (read-only)
```
> The OS sets up this layout when it loads the program (recall Module 1's "load program into RAM"), and the page table keeps it isolated from every other process.

---

# 9. Common Misconceptions

**❌ "The OS runs the CPU / executes programs."**
✅ The **CPU** executes all code, including the OS. The OS is a (privileged) program that *schedules and supervises* which code runs and mediates hardware. (Reinforced from Computer Fundamentals.)

**❌ "Multitasking means the CPU runs many programs at the exact same time."**
✅ On a single core, it runs **one at a time**, switching rapidly (context switches) for the *illusion* of simultaneity. True simultaneity needs multiple cores (parallelism — Module 9).

**❌ "System calls are just normal function calls."**
✅ A syscall **crosses into kernel mode** via a trap — far more expensive than a regular call, and validated by the kernel. Minimizing syscalls in hot paths is a real optimization.

**❌ "The OS gives programs direct access to hardware."**
✅ User-mode programs **never** touch hardware directly; they *ask* the kernel via syscalls. This gatekeeping is what enables protection.

**❌ "More threads/processes always means faster."**
✅ Beyond the number of cores, extra threads add **context-switch overhead** and cache thrashing, often slowing things down. (Module 9.)

**❌ "A segfault is a random crash."**
✅ A **segmentation fault** is the OS *correctly* stopping a process that accessed memory it doesn't own — protection working as designed, not a mystery.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is an operating system and what are its main responsibilities?
2. What is the difference between user mode and kernel mode?
3. What is a system call? Give examples.

**Intermediate**
4. What is a context switch and why is it expensive?
5. Explain CPU scheduling and name a few algorithms.
6. What is an interrupt? How does a timer interrupt enable multitasking?

**Advanced**
7. Walk through what happens on `read()` from user program to hardware and back.
8. Monolithic vs microkernel — tradeoffs.
9. How does the OS provide memory isolation between processes? (Virtual memory + page tables.)
10. What is a PCB, and what state must be saved/restored on a context switch?

---

# 11. Practice Questions

**Conceptual**
1. Why must dangerous operations be restricted to kernel mode? What breaks without this?
2. Explain how the illusion of running 300 programs on 4 cores is created.

**Reasoning**
3. Why can spawning 10,000 threads make a program *slower*?
4. A program does 1 million tiny `write()` calls vs buffering into one big `write()`. Which is faster and why?

**Trace Prediction**
5. List the syscalls likely made by a program that opens a file, reads it, prints a line, and exits.

**Numerical**
6. If a context switch costs ~2 µs and the scheduler switches 10,000 times/second, how much CPU time per second is spent just switching? *(~20 ms = 2%)*

**Ordering**
7. Put in order: [timer interrupt], [restore B's registers], [save A's state], [scheduler picks B], [run B in user mode].

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the user/kernel boundary and label which of these run where: your Python script, the disk driver, the scheduler, a game.
2. List 8 things that require a syscall (hint: anything touching files, network, devices, memory, processes).
3. Sketch a process's virtual address space (code/data/heap/stack) and say which direction stack and heap grow.
4. Explain, in your own words, why a timer interrupt is essential for preemptive multitasking.

---

# 13. Programming Exercises (Python)

**1 — Watch your process interact with the OS:**
```python
import os
print("PID:", os.getpid())            # OS-assigned process ID
print("Parent PID:", os.getppid())    # who started me
print("CPU count:", os.cpu_count())   # cores the scheduler shares
print("CWD:", os.getcwd())            # current directory (an OS concept)
```

**2 — Create a child process (a preview of Module 9):**
```python
import os
pid = os.fork()          # SYSCALL: duplicates the current process (Unix/Mac/Linux)
if pid == 0:
    print("I am the CHILD, pid", os.getpid())
else:
    print("I am the PARENT; my child is", pid)
    os.wait()            # parent waits for child to finish
# (fork() is Unix-only; on Windows use the multiprocessing module.)
```

**3 — Observe syscalls (run in a terminal, not Python):**
```
# Linux:   strace -c python3 -c "open('/etc/hostname').read()"
# macOS:   sudo dtruss python3 -c "open('/etc/hostname').read()"
# Look for openat / read / close — the kernel doing your file work.
```

**4 — Measure syscall cost (buffered vs unbuffered):**
```python
import time
N = 100_000
t = time.time()
with open("a.txt", "w") as f:
    for i in range(N): f.write("x")     # buffered → few real write() syscalls
print("buffered:", time.time()-t)
# Compare to os.write(fd, b"x") per iteration → a syscall EACH time (much slower).
```

---

# 14. Debugging Exercises

**1 — Too many syscalls in a hot loop:**
```python
# ❌ flushing every line forces a write() syscall each iteration (slow)
for line in huge_data:
    f.write(line); f.flush()
# ✅ let buffering batch writes; flush once at the end
for line in huge_data:
    f.write(line)
f.flush()
```
✅ Lesson: syscalls cross into the kernel and are costly — batch them.

**2 — Ignoring exit codes:**
```python
import subprocess
subprocess.run(["some_tool"])          # ❌ ignores whether it failed
r = subprocess.run(["some_tool"])
if r.returncode != 0:                   # ✅ check the OS exit code
    raise RuntimeError("tool failed")
```

**3 — Assuming a killed process = a bug in your code:**
> "My data job just gets 'Killed' with no traceback."
✅ Likely the **OS OOM killer** terminated it for exceeding RAM (Module 7 thrashing). Fix: reduce memory use / stream data, not "debug" a phantom crash.

---

# 15. Summary

- The **OS** manages hardware and shares it safely among programs, providing **abstractions** (files, processes, memory) and **management** (scheduling, memory, I/O, protection).
- The **kernel** is the privileged core. The CPU enforces **user mode** (restricted) vs **kernel mode** (full access); crossing between them happens via a **system call** (a trap), used for all file/network/device/memory operations.
- **Interrupts** let the OS react to hardware and, via the **timer interrupt**, regain control to run the **scheduler** — enabling **preemptive multitasking**.
- **Scheduling** (Round Robin, priority, multilevel feedback) shares the CPU; switching between programs is a **context switch** — saving/restoring state (via the **PCB**), and it's costly (state + cold caches).
- The OS builds each process's **virtual address space** (code/data/heap/stack) and enforces **isolation** via page tables (Module 7). A **segfault** is the OS correctly stopping an illegal access.
- Everything your code does with the outside world (`print`, `open`, sockets) is ultimately a **syscall** into the kernel.

---

# 16. Key Takeaways

1. **The OS is the gatekeeper** between user programs and hardware; the user/kernel split is the root of protection and stability.
2. **Syscalls are the only doorway to hardware** — and they're expensive, so batch them in hot paths.
3. **Multitasking is an illusion of fast switching**; context switches cost time and cache warmth.
4. **The OS realizes Module 7's virtual memory** — it builds page tables and services page faults, giving each process an isolated address space.
5. **Many "mysterious" behaviors** (segfaults, OOM kills, slow I/O) are the OS doing its job — recognizing them is real engineering skill.

---

# 17. Next Topic Connection

You now know the OS shares the CPU among **programs**. But what *is* a running program precisely, and how does one program do several things at once (download while rendering, handle many users)? That requires distinguishing **processes** from **threads**, and confronting the hardest bugs in software: **race conditions and deadlocks.**

Next: **Module 9 — [Processes and Threads](../09%20-%20Processes%20and%20Threads/)** — process vs thread, concurrency vs parallelism, synchronization (mutexes/semaphores), deadlock, and async — building directly on this module's scheduling and context-switch machinery.

> **The through-line:** hardware → **the OS that manages it (here)** → the OS's core abstraction for running work: **processes & threads** → then how they persist data: **file systems**. The System Software layer is underway. 🧩

---

## Answers to Section 11
- **Q4:** Buffering into one big `write()` is far faster — one kernel crossing instead of a million; syscalls are expensive.
- **Q6:** 10,000 × 2 µs = 20,000 µs = 20 ms/second ≈ **2%** of CPU time spent switching.
- **Q7:** [timer interrupt] → [save A's state] → [scheduler picks B] → [restore B's registers] → [run B in user mode].
