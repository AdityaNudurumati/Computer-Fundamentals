# Programming Languages (Module 13)

The *design* of languages themselves — paradigms, type systems, and memory models — and how each feature maps to the machine you've studied.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Programming Languages](./01%20-%20Programming%20Languages.md) | Paradigms (imperative/OOP/functional/declarative), static vs dynamic & strong vs weak typing, value vs reference semantics, memory models (manual/GC/ownership), vtables, closures, and how to learn any language fast |
| 02 | [Type Systems in Depth](./02%20-%20Type%20Systems%20in%20Depth.md) | Type checking & inference, static vs dynamic (compile-time vs runtime tags), strong vs weak, generics, Option/null-safety/sum types, gradual typing, and how types enable optimization |
| 03 | [Memory Models: Manual vs GC vs Ownership](./03%20-%20Memory%20Models%20Manual%20vs%20GC%20vs%20Ownership.md) | Stack vs heap, C's manual malloc/free & its bugs, garbage collection, Rust's ownership/borrow-checker (safe without GC), and the safety/speed/control triangle |
| 04 | 🛠️ [Project — Design a Small Language](./04%20-%20Project%20-%20Design%20a%20Small%20Language.md) | **Build it:** a tree-walking interpreter with variables, functions & closures, plus experiments demonstrating value vs reference semantics and static vs dynamic typing |

## Where this sits in the roadmap

```
   Compilers + Interpreters (done)
   →  MODULE 13: Programming Languages   ← you are here (completes core Language layer)
      MODULE 14: Networking ...
```

> **The one idea to carry forward:** *A language is a bundle of design tradeoffs (speed/safety/productivity/control).* Master the axes — paradigm, typing, memory model, value vs reference — and you can learn any language fast. Every feature reduces to the hardware: a reference is an address, a dynamic type is a heap-object tag, GC frees unreachable memory.
