# Interpreters (Module 12)

How Python, JavaScript, Java, and Dart actually run — and *why Python is slower than C* at the mechanism level.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Interpreters](./01%20-%20Interpreters.md) | Tree-walking vs bytecode interpreters, virtual machines, the two stacked fetch-decode-execute loops, JIT compilation (warm-up, deoptimization), and garbage collection (reference counting, mark-sweep, generational) |
| 02 | [Build a Bytecode VM](./02%20-%20Build%20a%20Bytecode%20VM.md) | Designing bytecode, the stack machine, a complete ~15-line VM, compiling an AST to bytecode, control flow via JMP/JZ, and why interpreted code is slower (two stacked loops) |
| 03 | [Garbage Collection in Depth](./03%20-%20Garbage%20Collection%20in%20Depth.md) | Reachability & roots, reference counting + cycles, mark-and-sweep, generational & compacting collectors, GC pauses/tuning, why leaks still happen, and manual vs GC vs ownership |
| 04 | 🛠️ [Project — Bytecode VM + Garbage Collector](./04%20-%20Project%20-%20Bytecode%20VM%20and%20GC.md) | **Build it:** a stack-based bytecode VM (fetch-decode-execute, functions via a call stack) + a mark-and-sweep GC tracing reachability from roots — the runtime that runs your Module 11 compiler's output |

## Where this sits in the roadmap

```
   Compilers (done)
   →  MODULE 12: Interpreters   ← you are here
      MODULE 13: Programming Languages ...
```

> **The one idea to carry forward:** *"Interpreted" still means "compiled to bytecode," then run by a software VM.* Interpreted slowness has a concrete mechanism — VM per-op overhead + runtime type checks + object allocation — softened by JITs and native libraries (NumPy). GC removes free-bugs but not memory awareness.
