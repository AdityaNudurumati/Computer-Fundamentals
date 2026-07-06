# Optimization & Code Generation in Depth — From AST to Fast Machine Code

> **Deep-dive 03 of Module 11 ([Compilers](./01%20-%20Compilers.md)).** Lesson 02 built the AST; here we follow the compiler's *middle* and *back* end — AST → IR → optimized IR → machine code — and see exactly how the assembly of Module 5 lesson 02 gets produced. Prerequisites: Module 11 lessons 01–02, Module 5 lessons 02–03 (assembly, the stack), Module 6 (why some code is fast).

---

# 1. Definition

### What are optimization and code generation?

After the front end produces an AST (lesson 02), the compiler:
- **Lowers** the AST to an **Intermediate Representation (IR)** — a simple, uniform, machine-independent instruction form.
- **Optimizes** the IR — transforms it to be faster/smaller while preserving observable behavior.
- **Generates code** — translates optimized IR into target-specific **machine code/assembly** (Module 5), assigning values to registers.

> **Recall (lesson 01):** the pipeline is front end (lex/parse/analyze) → middle (IR + optimize) → back end (codegen). The front/middle/back split is why one compiler (LLVM) supports many languages and CPUs. This lesson is the middle + back.

> **New words:**
> - **IR (Intermediate Representation):** a simplified instruction language between source and machine code — easy to analyze and optimize, independent of source language and target CPU.
> - **Optimization pass:** one transformation over the IR (e.g., constant folding); compilers run dozens in sequence.
> - **Register allocation:** deciding which values live in the CPU's few fast registers (Module 5) vs memory.
> - **Codegen:** emitting the final machine instructions.

### Why do optimization and code generation exist?

**Codegen** exists because the CPU runs machine instructions, not ASTs — *something* must translate structure into the ISA (Module 5). **Optimization** exists because a naive translation is wasteful: it recomputes values, keeps everything in slow memory, and includes work whose results are never used. Optimizers make high-level, readable code run *as fast as* (often faster than) hand-tuned assembly — so you can write clear code and still get speed.

> **Why a Software Engineer needs this:** this explains why `-O2` code is faster, why the assembly doesn't match your source line-for-line (Module 5 lesson 02), why "clever" micro-optimizations are often pointless (the compiler already does them), why **undefined behavior** causes bizarre bugs at high optimization (lesson 01), and why you should write clear code and let the compiler optimize. It's the last stage turning your source into what the hardware actually runs.

---

# 2. Real-world Analogy

### The "editor polishing a manuscript" analogy

You wrote a rough draft (naive code from the AST). A skilled editor (the optimizer) polishes it *without changing the meaning*:
- **Cuts redundant sentences** that say the same thing twice → **common subexpression elimination**.
- **Deletes paragraphs nobody reads** → **dead-code elimination**.
- **Precomputes a fact stated as a calculation** ("2+2" → "4") → **constant folding**.
- **Inlines a short footnote into the main text** to avoid flipping to the back → **function inlining**.
- **Moves a repeated preamble out of a loop** you'd otherwise reread each chapter → **loop-invariant hoisting**.

The published book (machine code) is tighter and faster to read, but says exactly what you meant — *unless your draft had a contradiction* (undefined behavior), in which case the editor's assumptions can produce something you didn't expect (Section 4, Step 6).

---

# 3. Internal Working

### From AST to IR (lowering)

The AST (lesson 02) is lowered to a flat, simple IR — commonly **three-address code** (each instruction has at most one operation and a few operands):
```
   AST for `x = a + b * 2`:        →   IR (three-address code):
        =                                t1 = b * 2
       / \                               t2 = a + t1
      x   +                              x  = t2
         / \
        a   *
           / \
          b   2
   → IR is uniform and simple — ideal for analysis/optimization, and independent of both the
     source language and the target CPU (the "middle end", lesson 01).
```

### SSA form (why modern optimizers are powerful)

> **New word — "SSA (Static Single Assignment):** an IR form where every variable is assigned exactly once (new versions get new names: `x1`, `x2`). This makes data flow explicit — the compiler can instantly see where each value comes from — enabling powerful, precise optimizations. LLVM and modern compilers use SSA internally.
```
   x = 1; x = x + 2;   →  x1 = 1 ; x2 = x1 + 2    (each assignment = a distinct name)
   → Now "which x?" is never ambiguous → optimizations (constant propagation, etc.) are precise.
```

### The optimization passes (a pipeline of transforms)

Compilers run **many** passes, each preserving behavior:
```
   CONSTANT FOLDING:        3 * 4 → 12 (compute at compile time)
   CONSTANT PROPAGATION:    x = 5; y = x + 1 → y = 6 (substitute known values)
   DEAD-CODE ELIMINATION:   remove code whose result is never used
   COMMON SUBEXPRESSION:    a*b computed twice → compute once, reuse
   STRENGTH REDUCTION:      x * 2 → x << 1 (cheaper op — Module 5 l.02 / Binary l.07)
   INLINING:                replace a small function call with its body (removes call overhead,
                            enables further optimization across the boundary)
   LOOP-INVARIANT HOISTING: move computation that doesn't change out of a loop
   LOOP UNROLLING:          replicate the loop body to reduce branch overhead (Module 6)
   VECTORIZATION (auto):    turn a scalar loop into SIMD instructions (Module 6)
   → Passes feed each other: inlining exposes constants; folding enables dead-code removal; etc.
```

### Code generation and register allocation

The back end maps optimized IR to the target ISA (Module 5), the crucial sub-problem being **register allocation**:
```
   The CPU has only a handful of fast REGISTERS (Module 5 l.02) but code has many values.
   Register allocation decides which values live in registers vs SPILL to the stack (memory).
   → Modeled as GRAPH COLORING: values that are "live" at the same time can't share a register
     (an edge between them); color the graph with K colors (K = # registers). Spill when you
     run out of colors. Good allocation = fewer memory accesses = faster code (Module 7).
```
Then it emits actual instructions, choosing the best ones (instruction selection) and ordering them to help the pipeline (instruction scheduling — Module 6).

---

# 4. Step-by-Step Explanation

### Step 1 — Lower the AST to IR

```
   Source: int y = (a + b) * (a + b);
   AST → IR (naive):
     t1 = a + b
     t2 = a + b      ← computed twice!
     y  = t1 * t2
```

### Step 2 — Optimize the IR (apply passes)

```
   Common subexpression elimination (a+b computed once):
     t1 = a + b
     y  = t1 * t1
   → Fewer operations, same result. Other passes (folding, propagation) run similarly.
```

### Step 3 — Constant folding + propagation + dead code (a chain)

```
   int f() { int x = 2 * 3; int z = x + 4; int unused = z * 99; return z; }
   → fold: x = 6
   → propagate: z = 6 + 4 = 10
   → dead code: `unused` is never used → REMOVE it
   → result: return 10;   (the whole function reduces to a constant!)
   → This is why f() might compile to `mov eax, 10 ; ret` (Module 5 l.02).
```

### Step 4 — Generate machine code with register allocation

```
   Optimized IR:  t1 = a + b ; y = t1 * t1
   Codegen (x86-ish, a in edi, b in esi):
     mov eax, edi     ; eax = a
     add eax, esi     ; eax = a + b   (t1 lives in register eax — good allocation)
     imul eax, eax    ; eax = t1 * t1 (y)
     ret              ; return y in eax
   → t1 stayed in a register (no memory) → fast (Module 5 l.02 / Module 7). If registers ran
     out, some value would SPILL to the stack (slower).
```

### Step 5 — Optimization levels (the knobs you actually use)

```
   -O0: no optimization — fast compiles, naive code, easy debugging (1:1 with source).
   -O1/-O2: increasing optimization — the common production choice (-O2). Reorders/removes code.
   -O3: aggressive (more inlining, vectorization) — sometimes bigger/no faster (i-cache pressure, Module 6).
   -Os: optimize for SIZE (smaller binary) — good for embedded.
   → -O2 code won't match your source line-by-line (Module 5 l.02); that's the optimizer working.
```

### Step 6 — Undefined behavior and the optimizer (lesson 01, mechanism)

Optimizations preserve behavior *only for well-defined programs*. **Undefined behavior (UB)** — signed overflow (Binary lesson 03), out-of-bounds access, use-after-free — lets the optimizer *assume it never happens*:
```
   if (x + 1 < x) { ... }   // signed overflow is UB → compiler assumes x+1 < x is IMPOSSIBLE
                            // → it may DELETE this check entirely → "the check vanished" bug
   → The optimizer isn't "wrong"; your program violated the language's rules, and the
     optimizer optimized based on the (false) assumption that UB can't occur.
   → This is WHY UB causes bugs that appear only at -O2/-O3 and not -O0 (lesson 01). Avoid UB;
     use sanitizers (ASan/UBSan) to catch it.
```

---

# 5. Visual Diagrams

### The middle + back end pipeline

```
   AST (lesson 02)
     │ lower
     ▼
   IR (three-address / SSA)
     │ OPTIMIZATION PASSES (fold, propagate, DCE, CSE, inline, hoist, vectorize...)
     ▼
   optimized IR
     │ CODEGEN: instruction selection + REGISTER ALLOCATION + scheduling
     ▼
   machine code / assembly (Module 5) → runs on the CPU (Module 6)
```

### Optimization shrinking code (Step 3)

```
   return 2*3 + 4;
     │ constant folding + propagation + dead-code elimination
     ▼
   return 10;
     │ codegen
     ▼
   mov eax, 10
   ret
```

### Register allocation as graph coloring

```
   Values live at the same time can't share a register (edge between them):
      a ── b        (a and b both needed now → different registers)
      │
      t1            (t1 later → may reuse a's register once a is dead)
   Color with K registers; if not enough colors → SPILL a value to the stack (Module 5 l.03).
```

---

# 6. Examples

**Constant folding on godbolt:** `int f(){ return 100 * 100; }` compiles (at -O2) to `mov eax, 10000 ; ret` — the multiply happened at *compile* time (Step 3). Nothing multiplies at runtime.

**Strength reduction:** `x * 8` becomes `shl eax, 3` (shift, Module 5 l.02 / Binary l.07) — the compiler picked the cheaper instruction automatically.

**Dead-code elimination:** a computed-but-unused variable, or a function whose result is discarded, simply disappears in the output — don't bother "optimizing" it yourself.

**UB surprise (Step 6):** a signed-overflow "safety check" is silently removed at -O2 because overflow is UB — the classic "worked at -O0, broke at -O2" bug (lesson 01). Real CVEs stem from this.

---

# 7. Programming Connection

### See optimization happen (C on godbolt / locally)
```bash
# Compare unoptimized vs optimized assembly for the SAME source:
gcc -O0 -S calc.c -o calc_O0.s     # naive: many instructions, values in memory
gcc -O2 -S calc.c -o calc_O2.s     # optimized: folded constants, values in registers, dead code gone
# Or paste into https://godbolt.org and toggle -O0 / -O2 / -O3 to watch the code transform.
```

### Python compiles to bytecode, with light optimization (Module 12)
```python
import dis
dis.dis("x = 2 * 3 + 4")
# CPython does some constant folding: you'll see LOAD_CONST 10 (it precomputed 2*3+4!)
# → even Python's compiler (lesson 01) applies basic optimizations before the VM runs it.
```

### JIT compilers optimize at runtime (Module 6/12)
```javascript
// V8/JVM JIT-compile HOT functions to optimized machine code, using runtime type info to
// specialize (e.g., assume this variable is always an int) — sometimes beating AOT (Module 12).
function hot(n){ let s=0; for(let i=0;i<n;i++) s+=i*2; return s; }  // *2 → shift after JIT
```

### Don't fight the optimizer; avoid UB
```c
// ❌ hand "optimizing" clear code into obscure bit tricks — the compiler already does strength
//    reduction, folding, etc. Obscure code just hurts readability.
// ✅ write clear code at -O2; catch UB with sanitizers:
//    gcc -fsanitize=undefined,address ...   (UBSan/ASan flag the UB the optimizer exploits)
```

> **Unifying idea:** the optimizer turns your clear, high-level code into fast machine instructions by lowering to IR, running many behavior-preserving passes, and allocating registers — which is why readable code can rival hand assembly, why `-O2` output doesn't match your source, and why **undefined behavior** (not the optimizer) is the true cause of "optimization broke it."

---

# 8. Representation

`y = (a + b) * (a + b)` traced through IR → optimized IR → registers:
```
   AST (lesson 02):   =(y, *(+(a,b), +(a,b)))
   IR (naive):        t1 = a + b ; t2 = a + b ; y = t1 * t2
   OPTIMIZED (CSE):   t1 = a + b ; y = t1 * t1        ← redundant a+b removed
   REGISTER-ALLOCATED codegen (a=edi, b=esi):
        mov eax, edi        ; eax ← a
        add eax, esi        ; eax ← a + b   (t1 in register eax)
        imul eax, eax       ; eax ← t1 * t1 (y)
        ret                 ; y returned in eax
   → From a tree, to simple IR, to optimized IR, to real registers/instructions (Module 5).
```

---

# 9. Common Misconceptions

**❌ "The compiler translates my code line-by-line to assembly."**
✅ The optimizer **removes, merges, reorders, and precomputes** — optimized assembly rarely maps 1:1 to source lines (Module 5 l.02). One line may vanish or become several instructions; several may collapse to one.

**❌ "I should hand-optimize with clever tricks."**
✅ The compiler already does constant folding, strength reduction, CSE, inlining, etc. **Write clear code at -O2**; hand-tricks usually just hurt readability without helping (and may inhibit the optimizer).

**❌ "Optimizations can change what my program does."**
✅ Valid optimizations **preserve observable behavior** — *unless* your program has **undefined behavior**, in which case the optimizer's assumptions can produce surprises (Step 6). Blame UB, not the optimizer.

**❌ "-O3 is always faster than -O2."**
✅ -O3 (aggressive inlining/unrolling/vectorization) can **bloat code** and hurt the instruction cache (Module 6), sometimes making things slower. -O2 is the common sweet spot; measure.

**❌ "Optimization fixes slow algorithms."**
✅ Optimizers improve **constants**, not asymptotic complexity. An O(n²) algorithm stays O(n²) — fix the algorithm first (Module 16), then let the compiler handle the constants.

**❌ "Register allocation is a minor detail."**
✅ Keeping hot values in registers vs spilling to memory hugely affects speed (Module 7). It's one of the hardest, most impactful codegen problems (graph coloring).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is IR and why optimize on it rather than the AST or machine code?
2. Name five compiler optimizations and what each does.
3. What is register allocation?

**Intermediate**
4. Walk `y = (a+b)*(a+b)` from AST → IR → optimized IR → assembly.
5. Why doesn't optimized assembly match source line-by-line? (Module 5 l.02.)
6. What are optimization levels (-O0/-O2/-O3/-Os) and their tradeoffs?

**Advanced**
7. What is SSA form and why does it enable powerful optimizations?
8. How is register allocation modeled as graph coloring? What is spilling?
9. How does undefined behavior interact with the optimizer (with an example)? (Lesson 01.)
10. How do JIT compilers optimize using runtime information? (Module 6/12.)

---

# 11. Practice Questions

**Conceptual**
1. Why is the front/middle/back split (with IR in the middle) valuable? (Lesson 01.)
2. Why do valid optimizations preserve behavior but UB breaks that guarantee?

**Apply optimizations**
3. Optimize: `a = 5; b = a * 2; c = b + 0; d = c; return d;`
4. Which optimization turns `x * 4` into `x << 2`, and why is it faster? (Module 5 l.02.)

**Reasoning**
5. A signed-overflow check disappears at -O2 but works at -O0. Explain. (Step 6.)
6. Why might -O3 produce slower code than -O2 in some cases?

**Trace**
7. Show the IR and optimized IR for `int r = a + a + a;` (hint: could become `3*a` or `a<<1 + a`).

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Lower `x = (a - b) + (a - b)` to three-address IR, then apply CSE.
2. Fully optimize `int g(){ int t = 3*4; int u = t; return 7; }` and give the resulting assembly.
3. Convert `x = 1; x = x + 5;` to SSA form.
4. Sketch a register-interference graph for values a, b, t1 where a,b are live together and t1 after.

---

# 13. Programming Exercises

**1 — See constant folding in Python's compiler:**
```python
import dis
dis.dis("y = 60 * 60 * 24")   # CPython folds → LOAD_CONST 86400 (computed at compile time)
```

**2 — Compare -O0 vs -O2 assembly (C):**
```bash
# echo 'int f(int a,int b){int t=a+b; return t*t;}' > f.c
gcc -O0 -S f.c -o f0.s        # values in memory, many instructions
gcc -O2 -S f.c -o f2.s        # values in registers, minimal instructions — diff them
```

**3 — Extend the Module 11 lesson 02 evaluator into a tiny optimizer (constant folding on the AST):**
```python
def fold(node):
    if node[0] == 'num': return node
    op, a, b = node
    a, b = fold(a), fold(b)
    if a[0] == 'num' and b[0] == 'num':          # both operands constant → fold now
        val = {'+':a[1]+b[1], '-':a[1]-b[1], '*':a[1]*b[1], '/':a[1]//b[1]}[op]
        return ('num', val)
    return (op, a, b)
ast = ('+', ('num', 3), ('*', ('num', 4), ('num', 2)))   # 3 + 4*2
print(fold(ast))    # ('num', 11)  ← whole tree folded to a constant at compile time
```

---

# 14. Debugging Exercises (conceptual)

**1 — "Optimization broke my code" (actually UB):**
```c
int a[4]; int x = a[7];   // ❌ out-of-bounds = UB; -O2 may exploit the assumption → weird results
// ✅ fix the real bug (bounds); run with -fsanitize=undefined,address to catch UB (Step 6)
```

**2 — Hand-optimizing what the compiler already does:**
```c
// ❌ writing `y = (x << 3) + (x << 1)` "for speed" instead of `y = x * 10`
// ✅ write `y = x * 10;` — the compiler applies strength reduction; clarity wins
```

**3 — Expecting -O2 to fix an O(n²) hotspot:**
```python
# ❌ hoping the optimizer turns a quadratic loop into linear — it optimizes constants, not Big-O
# ✅ fix the algorithm/data structure (Modules 16-17), THEN rely on the optimizer for constants
```

---

# 15. Summary

- After the AST (lesson 02), the compiler **lowers** to **IR** (simple, uniform, machine-independent — often SSA form for precise data flow), runs many **optimization passes**, then does **code generation** for the target ISA (Module 5).
- Key optimizations: **constant folding/propagation, dead-code & common-subexpression elimination, strength reduction, inlining, loop-invariant hoisting, unrolling, auto-vectorization** — each preserves observable behavior and feeds the next.
- **Register allocation** (modeled as graph coloring) keeps hot values in the CPU's few registers, **spilling** to the stack when needed — hugely affecting speed (Module 5/7).
- **Optimization levels** (-O0/-O2/-O3/-Os) trade compile time, code size, and speed; **-O2 output won't match your source line-by-line** (Module 5 l.02).
- **Optimizations are behavior-preserving only for well-defined programs** — **undefined behavior** lets the optimizer assume impossible things, causing "-O2-only" bugs (lesson 01). Avoid UB; use sanitizers.

---

# 16. Key Takeaways

1. **The optimizer makes clear code fast** — write readable code at -O2 and let it do constant folding, strength reduction, inlining, etc.
2. **IR (esp. SSA) is where optimization happens** — machine-independent, precise, reusable across languages and CPUs (lesson 01).
3. **Register allocation is a top codegen problem** — registers vs memory spills decide real speed (Modules 5, 7).
4. **Optimizations preserve behavior; UB forfeits that** — the true cause of "optimization broke my code" (lesson 01).
5. **Optimizers fix constants, not Big-O** — fix your algorithm first (Module 16), then trust the compiler.

---

# 17. Next Deep-Dive Connection

🎉 **Module 11 is now deep** — you can build a front end (lex/parse → AST, lesson 02) and follow the middle/back end (IR → optimize → machine code, this lesson). That's the full compiler, from source text to the instructions the hardware layer runs.

But many languages don't compile fully ahead of time — they **interpret** bytecode on a virtual machine, often **JIT-compiling** hot code at runtime and managing memory automatically. How do *those* run your code?

Next: **Module 12 — [Interpreters](../12%20-%20Interpreters/)** deep-dives (build a bytecode VM; garbage collection algorithms in depth), where the compilation you just learned meets the runtime execution model of Python, JavaScript, and Java — and where the "two stacked fetch-decode-execute loops" (Module 12 lesson 01) become concrete.

> **Compilers (here) translate source to instructions; interpreters/VMs (next) execute instructions (often bytecode) at runtime.** The Language layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** fold `5*2=10` (b=10), `+0` is identity (c=10), copy propagation (d=10) → `return 10;` (everything else is dead code).
- **Q4:** **Strength reduction** turns `x * 4` into `x << 2`; shifting is pure bit-movement (Module 5 l.02 / Binary l.07) — cheaper than invoking the multiplier.
- **Q5:** Signed overflow is **undefined behavior** (Binary l.03); at -O2 the optimizer assumes it can't occur, so `x+1 < x` is treated as always false and the check is removed. At -O0 the literal code runs, so it appears to "work" (Step 6).
- **Q6:** -O3's aggressive inlining/unrolling/vectorization can **increase code size**, hurting the instruction cache (Module 6) and sometimes reducing performance; -O2 balances this.
- **Q7:** IR: `t1 = a + a ; r = t1 + a`. Optimized (strength reduction/associativity): `t1 = a << 1 (=2a) ; r = t1 + a` (= 3a), or the compiler may emit an `lea`-style `3*a`. Either way, no three separate adds.
