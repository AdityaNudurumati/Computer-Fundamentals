# Computer Architecture (Module 5)

How the pieces from Digital Logic (ALU, registers, decoders) are **wired into a machine that runs a program**, and what a "machine instruction" actually is.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Computer Architecture](./01%20-%20Computer%20Architecture.md) | The ISA (hardware/software contract), the datapath, instruction formats & categories, addressing modes, how `if`/loops/function calls map to instructions + the stack, and RISC vs CISC |
| 02 | [Assembly Language Hands-On](./02%20-%20Assembly%20Language%20Hands-On.md) | Reading/writing real assembly, registers, the instruction vocabulary, how `if`/loops become compare+jump, disassembly on godbolt, and Python bytecode vs machine assembly |
| 03 | [The Stack & Function Calls](./03%20-%20The%20Stack%20and%20Function%20Calls.md) | The call stack & stack frames, `call`/`ret`, calling conventions, recursion & stack overflow, locals vs heap, and the buffer-overflow security surface |
| 04 | 🛠️ [Project — Assembler + VM for a Custom ISA](./04%20-%20Project%20-%20Assembler%20and%20VM.md) | **Build it:** design an ISA, write a two-pass assembler (text+labels → machine code), and a CPU/VM with an ALU, flags, branches, and a call stack that runs loops, functions, and recursion |

## Where this sits in the roadmap

```
   Digital Logic (done)
   →  MODULE 5: Computer Architecture   ← you are here
      MODULE 6: CPU Internals ...
```

> **The one idea to carry forward:** *The ISA is a contract.* Every high-level construct maps to simple instructions — `if`→branch, `array[i]`→indexed addressing, function call→stack push/pop — and source code never runs directly; it becomes machine instructions (C) or bytecode on a VM (Python).
