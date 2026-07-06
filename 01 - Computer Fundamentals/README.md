# Computer Fundamentals (Module 1)

The **true starting point** of the whole journey. Before we talk about bits, gates, or CPUs, we answer the most basic question of all: **what *is* a computer, and what actually happens when it runs a program?**

This module builds the mental model that every later topic hangs on.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [What Is a Computer?](./01%20-%20What%20Is%20a%20Computer.md) | The von Neumann model, the roles of CPU/RAM/storage/I-O, hardware vs software vs firmware, and what "running a program" really means — from power-on to output |
| 02 | [The Boot Process & Firmware in Depth](./02%20-%20The%20Boot%20Process%20and%20Firmware%20in%20Depth.md) | The boot chicken-and-egg, the reset vector, BIOS/UEFI & POST, the bootstrap chain (firmware → bootloader → kernel → init), and Secure Boot |
| 03 | [Inside the von Neumann Machine](./03%20-%20Inside%20the%20von%20Neumann%20Machine.md) | The three buses (address/data/control), the clock & cycles, a memory read traced cycle-by-cycle, wait states, and the von Neumann bottleneck |
| 04 | 🛠️ [Project — Stored-Program Machine Simulator](./04%20-%20Project%20-%20Stored-Program%20Machine%20Simulator.md) | **Build it:** a working von Neumann machine (memory + registers + fetch-decode-execute loop) that runs programs, loops, and shows instructions & data in one memory |

## Where this sits in the roadmap

```
   →  MODULE 1: Computer Fundamentals   ← you are here (absolute beginner)
      MODULE 2: Binary Understanding    (done — 02 - Understanding Binary/)
      MODULE 3: Data Representation      ...
```

> **The one idea to carry forward:** A computer is a machine that follows a **stored program** — a list of simple instructions and data, both held in memory as numbers — repeating a tiny cycle (fetch → decode → execute) billions of times per second. Everything else is built on that.
