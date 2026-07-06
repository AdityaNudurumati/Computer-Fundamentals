# Compilers — Turning Source Code Into Machine Instructions

> **Module 11 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Computer Architecture](../05%20-%20Computer%20Architecture/) (machine instructions, the ISA), [Operating Systems](../08%20-%20Operating%20Systems/) (how a program is loaded). This module opens up the tool that turns your `.c`/`.dart`/`.java` into the bits the CPU runs. Begins the Language layer.

---

# 1. Definition

### What is a compiler?

A **compiler** is a program that **translates source code written in one language (usually human-readable) into another language (usually machine code or a lower-level form)** — all *before* the program runs.

```
   Source code (C, Rust, Go, Java, Dart...)  ──[COMPILER]──▶  machine code / bytecode
        (human writes this)                                    (the CPU/VM runs this)
```

> **New word — "translation vs execution":** A compiler **translates** (converts one form to another and stops); it does **not run** your program. That's a key distinction from an **interpreter** (Module 12), which *executes* code directly. A compiler is a one-time translator; the output runs separately, possibly millions of times.

### Why do compilers exist? Why not write machine code directly?

Because writing raw machine instructions (Module 5) by hand is brutal:
- It's **unreadable** (`10110000 01100001`) and error-prone.
- It's **not portable** — code written for x86 won't run on ARM; you'd rewrite everything per CPU.
- It's **unproductive** — no variables, no functions, no types; you manage registers and addresses manually.

A compiler lets humans write in a **high-level, readable, portable** language and *automatically* produces correct, optimized machine code for the target CPU. It also **catches errors early** (type mismatches, undefined variables) *before* the program ever runs.

> **Why a Software Engineer needs this:** understanding compilation demystifies error messages ("undefined reference", "type error"), explains why some code is fast (optimizations), clarifies compile-time vs runtime, reveals what "undefined behavior" really means, and deepens your grasp of every language you use. It's also a favorite interview and systems-design topic.

---

# 2. Real-world Analogy

### The "professional translator preparing a book" analogy

Imagine translating an entire novel from English to Japanese for publication:

- You don't translate *while the reader reads* (that's interpreting — Module 12). You translate the **whole book ahead of time**, print it, and readers read the finished translation at full speed.
- **Lexing** = breaking sentences into individual words.
- **Parsing** = understanding grammar/structure (which words form phrases, clauses).
- **Semantic analysis** = checking the meaning makes sense (not just grammatical) — "you can't add a color to a number."
- **Optimization** = rephrasing awkward sentences to be cleaner/shorter without changing meaning.
- **Code generation** = writing out the final Japanese text.
- **Linking** = binding all the translated chapters (and any referenced appendices/other books) into one complete volume.

The upfront work costs time, but the published book (compiled program) is then read (run) instantly, as many times as you like.

---

# 3. Internal Working

### The compiler pipeline (the phases every compiler has)

```
   SOURCE CODE
        │
        ▼
   [1] LEXER (tokenizer)        → stream of TOKENS
        │
        ▼
   [2] PARSER                   → Abstract Syntax Tree (AST)
        │
        ▼
   [3] SEMANTIC ANALYSIS        → checked AST (types, scopes) + symbol table
        │
        ▼
   [4] IR GENERATION            → Intermediate Representation (machine-independent)
        │
        ▼
   [5] OPTIMIZER                → improved IR (faster/smaller, same meaning)
        │
        ▼
   [6] CODE GENERATOR           → assembly / machine code for the target CPU
        │
        ▼
   [7] ASSEMBLER + LINKER       → final executable (with libraries linked in)
```

The pipeline is often split into a **front end** (phases 1–3, language-specific), a **middle end** (4–5, optimization on IR), and a **back end** (6–7, CPU-specific). This split is why **LLVM** (a famous compiler infrastructure) can support many languages *and* many CPUs: share the middle, swap front/back ends.

---

# 4. Step-by-Step Explanation

We'll compile the tiny statement `x = a + b * 2;` conceptually through every phase.

### Step 1 — Lexing (source text → tokens)

> **New word — "token":** the smallest meaningful unit of code — like a word in a sentence. The **lexer** scans characters and groups them into tokens, discarding whitespace/comments.
```
   Source:  x  =  a  +  b  *  2  ;
   Tokens:  [ID:x] [ASSIGN:=] [ID:a] [PLUS:+] [ID:b] [STAR:*] [NUM:2] [SEMI:;]
```

### Step 2 — Parsing (tokens → Abstract Syntax Tree)

> **New word — "AST (Abstract Syntax Tree):** a tree representing the *structure* of the code according to the language's **grammar**. It captures precedence and nesting — the *shape* of the program, not the raw text.

The parser knows `*` binds tighter than `+` (precedence), so it builds:
```
        =
       / \
      x   +
         / \
        a   *
           / \
          b   2
```
> **New word — "grammar":** the formal rules defining valid syntax (e.g., "an expression is a term, optionally plus another expression"). If the tokens don't fit the grammar, you get a **syntax error** at this phase.

### Step 3 — Semantic analysis (does it *mean* something valid?)

The compiler now checks meaning using a **symbol table** (a map of every declared name → its type/scope):
```
   - Are x, a, b declared and in scope?   (name resolution)
   - Are their TYPES compatible?           (type checking: can we add a to b*2?)
   - Is x assignable (not a constant)?
```
> **New word — "symbol table":** the compiler's directory of all identifiers (variables, functions), recording each one's type, scope, and location. This is how the compiler "remembers" that `a` is an `int` (connects to Binary lesson 07: types live in the compiler, not memory).
Errors here are **type errors / semantic errors** — caught *before* running.

### Step 4 — Intermediate Representation (IR)

The checked AST is lowered to a simpler, machine-independent form (three-address code style):
```
   t1 = b * 2
   t2 = a + t1
   x  = t2
```
> **New word — "IR (Intermediate Representation):** a middle language between source and machine code — simple, uniform, and CPU-independent. Optimizations run here so they apply regardless of source language or target CPU.

### Step 5 — Optimization (same meaning, better code)

The optimizer transforms IR to be faster/smaller *without changing behavior*. Common optimizations:
```
   Constant folding:    x = 3 * 4      →  x = 12        (compute at compile time)
   Dead-code elimination: remove code whose result is never used
   Common subexpression: compute a repeated expression once, reuse it
   Inlining:            replace a small function call with its body (avoids call cost)
   Loop-invariant hoisting: move unchanging work out of a loop
   Strength reduction:  x * 2  →  x << 1   (cheaper op, Binary lesson 07)
```
> This is *why* well-written high-level code can rival hand-tuned assembly — the optimizer is extremely good. **See it live on [godbolt.org](https://godbolt.org).**

### Step 6 — Code generation (IR → real instructions)

The back end maps IR to the target ISA (Module 5), assigning values to registers:
```
   (x86-ish)   mov  eax, [b]     ; load b
               shl  eax, 1       ; b * 2  (strength reduction: *2 → shift)
               add  eax, [a]     ; + a
               mov  [x], eax     ; store into x
```
> **New concept — "register allocation":** deciding which values live in the few fast registers (Module 5) vs memory. Doing this well is crucial for speed and is one of the hardest compiler problems.

### Step 7 — Assembling and linking

```
   ASSEMBLER: turns assembly text into machine-code OBJECT FILES (.o) — raw bits,
              but with unresolved references to external functions (like printf).
   LINKER:    combines object files + LIBRARIES, resolves those references
              (fills in real addresses), and produces the final EXECUTABLE.
```
> **New words:**
> - **Static linking:** copy library code *into* the executable (bigger file, self-contained).
> - **Dynamic linking:** the executable references shared libraries (`.dll`/`.so`) loaded at runtime (smaller file, shared across programs, but must be present). The famous `undefined reference to 'foo'` error is the **linker** failing to find a function's definition.

### Step 8 — Compile-time vs runtime (a crucial mental model)

```
   COMPILE TIME (translation):  syntax errors, type errors, missing symbols,
                                optimizations, and layout are all decided HERE.
   RUNTIME (execution):         the finished program runs; only now do things like
                                bad input, division by zero, or null dereferences occur.
```
> **AOT vs JIT (bridge to Module 12):** a traditional compiler is **AOT** (Ahead-Of-Time) — translate fully, then run. A **JIT** (Just-In-Time) compiler translates *during* execution, compiling hot code to machine instructions on the fly (used by the JVM, V8, Dart). Same core phases, different *timing*.

### Step 9 — What "undefined behavior" really is

In languages like C, some operations (signed overflow — Binary lesson 03, reading past an array, use-after-free) are **undefined behavior (UB)**: the standard imposes *no* requirement on what happens. The optimizer is *allowed to assume UB never occurs*, which can make it delete "impossible" checks or produce surprising results. **This is why UB causes bizarre, hard-to-debug bugs and security holes** (Module 20) — the compiler optimized based on an assumption your code violated.

---

# 5. Visual Diagrams

### The front/middle/back-end split (why LLVM is powerful)

```
   C     ─┐                                           ┌─▶ x86
   Rust  ─┤─▶ FRONT ENDS ─▶ IR ─▶ MIDDLE (optimize) ─▶│─▶ ARM
   Swift ─┘   (per language)     (shared)             └─▶ RISC-V
                                                        (per CPU: BACK ENDS)
   → N languages + M CPUs need only N front ends + M back ends, not N×M compilers.
```

### Source to executable (the whole journey)

```
   hello.c ─lex→ tokens ─parse→ AST ─check→ typed AST ─▶ IR ─opt→ IR' ─gen→ hello.s
   hello.s ─assemble→ hello.o ─link(+ libc)→ hello (executable)
   hello ─OS loads into RAM (Module 8)→ CPU runs (Module 5)
```

---

# 6. Examples

**Lexing example:** `if (x >= 10)` → tokens `[IF] [LPAREN] [ID:x] [GE:>=] [NUM:10] [RPAREN]`.

**Precedence in the AST:** `2 + 3 * 4` parses as `2 + (3*4)` (the `*` node is deeper), giving 14 — the tree *encodes* precedence, so evaluation is unambiguous.

**Optimization example (on godbolt):** `int f(){ return 2*3*4; }` compiles to `mov eax, 24; ret` — the compiler did the math at compile time (constant folding). Nothing multiplies at runtime.

**Linker error example:** calling `printf` but forgetting to link the C library → `undefined reference to 'printf'` — the linker (Step 7) couldn't resolve the symbol.

---

# 7. Programming Connection

### C — the classic explicit compile→link→run
```bash
gcc -c main.c        # compile to object file main.o (translation only)
gcc main.o -o app    # link into executable 'app'
./app                # OS loads and runs it (Module 8)
# gcc -O2 main.c     # -O2 enables aggressive optimizations (Step 5)
```

### Java / Dart — compile to bytecode, then JIT (bridge to Module 12)
```bash
javac Main.java      # compiles to Main.class = JVM BYTECODE (not machine code)
java Main            # the JVM interprets/JIT-compiles the bytecode at runtime
```
```bash
dart compile exe main.dart   # AOT: real native executable
# but 'dart run main.dart' uses a JIT VM during development
```

### Python — you can SEE its compile step (to bytecode)
```python
import dis
def f(x): return x * 2 + 1
dis.dis(f)     # Python COMPILES this to bytecode first (LOAD_FAST, BINARY_MULTIPLY...)
# The .pyc files in __pycache__ are cached compiled bytecode.
```
> **Surprise:** even "interpreted" Python has a **compiler** — it compiles source to bytecode, which the VM then executes (Module 12). Compilation and interpretation are not mutually exclusive.

### Inspect optimizations yourself
Paste C into [godbolt.org](https://godbolt.org), toggle `-O0` vs `-O2`, and watch the assembly shrink — the clearest way to *feel* what a compiler does.

---

# 8. Memory Representation

The compiler decides memory layout at **compile time** (recall Binary lesson 07). For `int a; int b; int x;`:
```
   Compiler's symbol table (compile-time only — not in the running program):
   ┌─────────┬──────┬──────────────┬────────────┐
   │ name    │ type │ storage      │ location   │
   ├─────────┼──────┼──────────────┼────────────┤
   │ a       │ int  │ stack        │ [rbp-12]   │
   │ b       │ int  │ stack        │ [rbp-8]    │
   │ x       │ int  │ stack        │ [rbp-4]    │
   └─────────┴──────┴──────────────┴────────────┘
   → The compiler emits instructions using these offsets. At RUNTIME, only raw
     bytes exist at those stack locations; the names/types are GONE (Binary 07).
```
The final executable file itself is laid out in **segments** the OS loads (Module 8): `.text` (code), `.data` (initialized globals), `.bss` (zeroed globals), plus metadata telling the loader where each goes.

---

# 9. Common Misconceptions

**❌ "A compiler runs my program."**
✅ A compiler **translates** and stops. The OS runs the resulting executable later (Module 8). (An interpreter runs code — Module 12.)

**❌ "Compiled languages have no compiler step you can see; interpreted ones have no compiler."**
✅ Both can involve compilation. Python compiles to bytecode; Java compiles to bytecode then JITs. "Compiled vs interpreted" is a spectrum, not a binary.

**❌ "Syntax errors and type errors are the same."**
✅ **Syntax errors** violate grammar (parsing, Step 2). **Type/semantic errors** are grammatically valid but meaningless (Step 3). Different phases, different messages.

**❌ "Optimizations can change what my program does."**
✅ Valid optimizations **preserve observable behavior** — *unless* your code has **undefined behavior**, in which case all bets are off. UB, not the optimizer, is the real culprit behind "the optimizer broke my code."

**❌ "The linker is part of running the program."**
✅ Linking happens at **build time** (static) or **load time** (dynamic) — before your code executes. `undefined reference` is a *build* error, not a runtime crash.

**❌ "More compiler optimization is always faster."**
✅ Usually, but aggressive optimization can increase code size (hurting instruction cache — Module 7), lengthen build times, and expose latent UB. `-O2` is a common sweet spot.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a compiler? How does it differ from an interpreter?
2. What are the main phases of compilation?
3. What is the difference between compile-time and runtime?

**Intermediate**
4. What is an AST and why is it built?
5. What does the linker do? What causes an "undefined reference" error?
6. What is a symbol table and what does it store?

**Advanced**
7. What is Intermediate Representation and why optimize on it? (Front/middle/back-end split.)
8. Name five compiler optimizations and what each does.
9. Static vs dynamic linking — tradeoffs.
10. What is undefined behavior and how does it interact with the optimizer?
11. AOT vs JIT compilation — differences and examples.

---

# 11. Practice Questions

**Conceptual**
1. Why does separating front end / IR / back end reduce the number of compilers needed for N languages and M CPUs?
2. Explain why Python is often called "interpreted" yet has a compile step.

**Tracing**
3. Tokenize `total = price * qty - 5;`.
4. Draw the AST for `a - b - c` (left-associative) and for `a = b + c * d`.

**Reasoning**
5. `x = 5 * 8; y = x; return 40;` — which optimizations could remove work here?
6. Why can undefined behavior make a program that "worked at -O0" break at -O2?

**Prediction**
7. What kind of error is each: (a) missing semicolon, (b) adding a string to an int, (c) calling an undefined library function?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. List the 7 compiler phases in order and one job of each.
2. Tokenize and draw the AST for `result = (a + b) * c`.
3. Apply constant folding + dead-code elimination to: `a = 2+3; b = a*0; c = 10; return c;`
4. Classify as compile-time or runtime: type mismatch, division by zero, undefined variable, out-of-memory, syntax error.

---

# 13. Programming Exercises (Python)

**1 — Build a real lexer for arithmetic:**
```python
import re
def tokenize(s):
    spec = [('NUM', r'\d+'), ('OP', r'[+\-*/]'), ('LP', r'\('), ('RP', r'\)'), ('WS', r'\s+')]
    regex = '|'.join(f'(?P<{n}>{p})' for n, p in spec)
    tokens = []
    for m in re.finditer(regex, s):
        kind, val = m.lastgroup, m.group()
        if kind != 'WS': tokens.append((kind, val))
    return tokens
print(tokenize("3 + 4 * (2 - 1)"))
```

**2 — Parse + evaluate (a tiny compiler front end → interpreter):**
```python
# Recursive-descent parser for + - * / with precedence, then evaluate.
def parse_eval(tokens):
    pos = 0
    def peek(): return tokens[pos] if pos < len(tokens) else (None, None)
    def eat():
        nonlocal pos; t = tokens[pos]; pos += 1; return t
    def factor():
        k, v = eat()
        if k == 'LP':
            val = expr(); eat()  # consume ')'
            return val
        return int(v)
    def term():
        val = factor()
        while peek()[1] in ('*', '/'):
            op = eat()[1]
            val = val * factor() if op == '*' else val // factor()
        return val
    def expr():
        val = term()
        while peek()[1] in ('+', '-'):
            op = eat()[1]
            val = val + term() if op == '+' else val - term()
        return val
    return expr()
from_tokens = parse_eval  # alias
print(parse_eval(tokenize("3 + 4 * (2 - 1)")))   # 7
```

**3 — See Python's own compiler output:**
```python
import dis
code = compile("x = a + b * 2", "<demo>", "exec")  # Python's compiler!
dis.dis(code)   # inspect the generated bytecode
```

---

# 14. Debugging Exercises

**1 — Confusing a syntax error with a logic bug:**
```python
def f(x)      # ❌ SyntaxError: missing ':' — caught at COMPILE (parse) time
    return x
```
✅ Lesson: the program never ran; fix the grammar first.

**2 — Linker error from a missing definition (C):**
```c
int compute(int);        // declared...
int main(){ return compute(5); }   // ...but never DEFINED anywhere
// ❌ linker: "undefined reference to 'compute'" — a BUILD-time error
```
✅ Fix: provide the function's body or link the library that has it.

**3 — Relying on undefined behavior:**
```c
int a[3]; a[5] = 1;   // ❌ out-of-bounds write = UB; may "work" at -O0, corrupt at -O2
```
✅ Lesson: UB isn't "usually fine" — the optimizer may assume it never happens.

**4 — Expecting optimization to fix slow algorithms:**
```python
# ❌ hoping -O2 turns an O(n^2) algorithm into O(n) — it won't
# ✅ optimizers improve constants, not your algorithm's complexity (Module 16)
```

---

# 15. Summary

- A **compiler translates** source code into machine code/bytecode **ahead of time**; it does not run the program (contrast: interpreter, Module 12).
- The pipeline: **lex → parse (AST) → semantic analysis (types/symbol table) → IR → optimize → code gen → assemble + link**. Front end (language-specific) / middle (IR optimization) / back end (CPU-specific) split enables tools like LLVM.
- **Errors are caught by phase:** syntax errors (parsing), type/semantic errors (analysis), linker errors (linking) — all at **compile/build time**, before runtime.
- **Optimizations** (constant folding, inlining, dead-code elimination, strength reduction…) make high-level code fast while preserving behavior — *unless* the code has **undefined behavior**.
- **Linking** resolves external references: **static** (copy in) vs **dynamic** (shared libs at load time).
- **AOT vs JIT** = the *timing* of compilation (before vs during execution) — the bridge to interpreters/VMs.

---

# 16. Key Takeaways

1. **A compiler is a translator, not an executor** — and the finished output runs at full native speed, many times.
2. **The AST and symbol table are the compiler's understanding of your code** — structure and meaning, respectively.
3. **Compile-time vs runtime** is a fundamental mental model: know which phase catches which error.
4. **Optimizers preserve behavior; undefined behavior forfeits that guarantee** — the true source of "the optimizer broke it."
5. **"Compiled vs interpreted" is a spectrum** — even Python compiles to bytecode; Java/Dart compile then JIT.

---

# 17. Next Topic Connection

A compiler produces code that runs *later*. But many languages — Python, JavaScript, Ruby — **execute code more directly**, often via a **bytecode virtual machine** with **just-in-time** compilation and **automatic memory management**. How do *those* run your code, and why does that explain their performance and the object model from Binary lesson 07?

Next: **Module 12 — [Interpreters](../12%20-%20Interpreters/)** — tree-walking vs bytecode interpreters, virtual machines, JIT compilation, and garbage collection. You'll extend the little parser/evaluator you just built into a real interpreter, and finally understand *why Python is slower than C* at the mechanism level.

> **The through-line:** hardware → system software → **how source becomes machine code (Compilers, here)** → how code runs directly (Interpreters) → the languages themselves (Programming Languages) → then networks, data, and scale. 🛠️

---

## Answers to Section 11
- **Q3:** `[ID:total] [ASSIGN:=] [ID:price] [STAR:*] [ID:qty] [MINUS:-] [NUM:5] [SEMI:;]`.
- **Q4:** `a - b - c` → `((a-b)-c)` (left node deeper). `a = b + c*d` → `=` with left `a`, right `+`(b, `*`(c,d)).
- **Q5:** Constant folding (`5*8`→40), copy propagation (`y=x`), dead-code elimination (`x`, `y` unused since we return 40) — the whole thing reduces to `return 40`.
- **Q6:** At -O0 the compiler emits literal code and the UB happens to "work"; at -O2 the optimizer *assumes UB can't occur* and transforms code based on that false assumption, changing behavior.
- **Q7:** (a) syntax error (parse), (b) type/semantic error (analysis), (c) linker error (link).
