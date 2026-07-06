# Compilers (Module 11)

The tool that turns human-readable source code into the machine instructions from Module 5. Begins the Language layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Compilers](./01%20-%20Compilers.md) | The pipeline (lex → parse/AST → semantic analysis → IR → optimize → codegen → assemble/link), symbol tables, optimizations, static vs dynamic linking, compile-time vs runtime, AOT vs JIT, and undefined behavior |
| 02 | [Lexing & Parsing](./02%20-%20Lexing%20and%20Parsing.md) | The front end — tokens & the lexer (an FSM), grammars & precedence-via-nesting, recursive-descent parsing, building an AST, syntax errors, and a full Python lexer+parser+evaluator |
| 03 | [Optimization & Code Generation](./03%20-%20Optimization%20and%20Code%20Generation.md) | AST→IR (three-address/SSA), the optimization passes, register allocation as graph coloring, optimization levels, and how undefined behavior lets the optimizer surprise you |
| 04 | 🛠️ [Project — Compiler Front End](./04%20-%20Project%20-%20Compiler%20Front%20End.md) | **Build it:** a compiler for a small language — lexer → recursive-descent parser (AST) → semantic check → constant-folding optimizer → bytecode codegen → run it |

## Where this sits in the roadmap

```
   System Software (done: Modules 8–10)
   →  MODULE 11: Compilers   ← you are here (starts the Language layer)
      MODULE 12: Interpreters ...
```

> **The one idea to carry forward:** *A compiler translates, it does not run.* Errors are caught by phase (syntax → parsing, type → analysis, undefined reference → linking); optimizations preserve behavior *unless* your code has undefined behavior. Even "interpreted" Python has a compile-to-bytecode step.
