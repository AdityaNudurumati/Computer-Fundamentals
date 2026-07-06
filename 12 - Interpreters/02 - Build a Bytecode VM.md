# Build a Bytecode VM — How Python and Java Actually Run

> **Deep-dive 02 of Module 12 ([Interpreters](./01%20-%20Interpreters.md)).** Lesson 01 surveyed interpretation strategies, VMs, JIT, and GC; here we *build* a bytecode virtual machine and see exactly how the "two stacked fetch-decode-execute loops" work. Prerequisites: Module 12 lesson 01, Module 11 lessons 02–03 (AST, codegen), Module 5 lesson 02 (assembly), Module 4 lesson 03 (fetch-decode-execute).

---

# 1. Definition

### What is a bytecode virtual machine?

A **bytecode virtual machine (VM)** is a *software* CPU: a program that executes a made-up, compact instruction set (**bytecode**) via its own fetch-decode-execute loop — instead of the code running directly as native machine instructions (Module 5). It's how CPython, the JVM, and JavaScript engines actually run your code (lesson 01).

> **Recall (lesson 01):** the three interpretation strategies are tree-walking → **bytecode VM** → JIT. The bytecode VM is the middle, dominant approach: compile source → bytecode (Module 11), then run a loop over the bytecode. This lesson builds one.

> **New words:**
> - **Bytecode:** a compact, low-level instruction set designed for a VM (not a real CPU) — e.g., `LOAD_CONST`, `BINARY_ADD`.
> - **Virtual machine (VM):** the software program that fetch-decode-executes bytecode.
> - **Stack machine:** a VM design where operands live on an operand **stack** (push/pop) — the most common style (CPython, JVM).
> - **Opcode:** the numeric/symbolic code for one bytecode instruction.

### Why do bytecode VMs exist? Why not tree-walk or compile to native?

Compared to the alternatives (lesson 01):
- **vs tree-walking** (walking the AST directly): bytecode is a *flat, compact* form that's much faster to execute repeatedly — no re-traversing tree structure, better cache behavior (Module 7), simpler dispatch.
- **vs compiling to native machine code (Module 11):** bytecode is **portable** (the same `.pyc`/`.class` runs on any machine with the VM — "write once, run anywhere"), safer (the VM sandboxes execution), and supports **dynamic features** (eval, runtime typing) that are hard to compile ahead of time. It trades some speed for portability, safety, and flexibility.

So the bytecode VM is the pragmatic middle ground — and JIT (lesson 01, Module 12 lesson 03 territory) later recovers speed by compiling *hot* bytecode to native.

> **Why a Software Engineer needs this:** building a VM makes concrete *why interpreted languages are slower than C* (the extra software loop + dynamic dispatch), what Python bytecode (`dis`) actually means, how portability works, and the exact mechanism your everyday code runs through. It also demystifies stack machines, which appear in the JVM, WebAssembly, and many DSLs.

---

# 2. Real-world Analogy

### The "universal remote following a macro" analogy

Imagine a universal remote that runs simple recorded "macros" — a list of tiny coded steps: `[press power][wait 2s][press input][press 3]`. The remote (VM) reads each coded step, decodes what it means, and performs it, one after another. The macro (bytecode) is a compact, device-independent recipe; the remote is the interpreter executing it.

- **The macro codes are not the TV's native infrared signals** (native machine code) — they're the remote's own simple instruction set. The remote *translates each code into action* as it runs (interpretation).
- **The same macro works on any remote of this model** (portability) — you don't re-record it per TV.
- **Executing a macro is slower than the TV doing something directly** — there's an extra layer (the remote reading and interpreting codes). That overhead is exactly the VM's interpretation cost vs native code.

The bytecode VM is that remote: a loop reading compact codes and performing each one.

---

# 3. Internal Working

### The two stacked fetch-decode-execute loops (lesson 01, made concrete)

```
   VM LOOP (software — what you'll build):
     while pc < len(bytecode):
         op = bytecode[pc]        # FETCH a bytecode instruction
         pc += 1                  # advance the VM's program counter
         dispatch(op)             # DECODE + EXECUTE (a big if/switch on the opcode)

   The VM loop is itself a program of NATIVE machine instructions, run by:

   CPU LOOP (hardware — Module 4 lesson 03):
     fetch-decode-execute real instructions billions/sec.

   → TWO loops stacked: each ONE bytecode op costs MANY native instructions (the dispatch,
     the stack push/pops, type checks). THIS is why interpreted code is slower than C (lesson 01).
```

### Stack-machine execution (how operands flow)

Most VMs are **stack machines**: instructions push/pop operands on an operand stack.
```
   To compute 3 + 4 * 2:
   PUSH 3        stack: [3]
   PUSH 4        stack: [3, 4]
   PUSH 2        stack: [3, 4, 2]
   MUL           pop 4,2 → push 8 → stack: [3, 8]
   ADD           pop 3,8 → push 11 → stack: [11]
   → The result is on top of the stack. No registers needed — operands live on the stack.
   (This is why the compiler emits bytecode in a specific order — like reverse Polish notation.)
```

### From source to bytecode (ties to Module 11)

The VM doesn't run source directly — a **compiler** (Module 11) first turns source → AST → bytecode:
```
   source "x = 3 + 4*2"  →(lex+parse, Module 11 l.02)→ AST  →(codegen, Module 11 l.03)→ bytecode:
     LOAD_CONST 3
     LOAD_CONST 4
     LOAD_CONST 2
     BINARY_MULTIPLY
     BINARY_ADD
     STORE_NAME x
   → CPython caches this compiled bytecode in .pyc files (lesson 01). The VM then runs it.
```

### Why the dispatch loop is the bottleneck

```
   Each iteration: fetch opcode, big switch to find the handler (a mispredicted branch often —
   Module 6!), pop/push objects, check types (dynamic typing — Binary lesson 07 object model).
   → Dozens of native instructions per bytecode op. Techniques to speed it up: "computed goto"
     / threaded dispatch (reduce branch mispredicts), superinstructions, and ultimately JIT
     (compile hot bytecode to native — lesson 01, Module 6).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Design the instruction set (a tiny bytecode)

```
   PUSH n        push constant n onto the operand stack
   LOAD name     push the value of a variable
   STORE name    pop and store into a variable
   ADD/SUB/MUL   pop two, push the result
   PRINT         pop and print
   JMP addr      set pc = addr (unconditional — Module 5 l.02)
   JZ addr       pop; if it's zero, set pc = addr (conditional branch → if/loops)
   HALT          stop
   → A handful of opcodes is enough to be Turing-complete (arithmetic + branching + memory).
```

### Step 2 — The VM's state

```
   pc:     program counter — index of the next bytecode (Module 4 l.03's PC, in software)
   stack:  operand stack (a Python list) — where operands and results live
   vars:   a dict — variable name → value (the VM's "memory")
   code:   the list of bytecode instructions
```

### Step 3 — The fetch-decode-execute loop (the heart)

```python
def run(code):
    pc, stack, vars = 0, [], {}
    while pc < len(code):
        op, *args = code[pc]      # FETCH
        pc += 1
        if op == "PUSH":  stack.append(args[0])                 # DECODE + EXECUTE
        elif op == "LOAD": stack.append(vars[args[0]])
        elif op == "STORE": vars[args[0]] = stack.pop()
        elif op == "ADD": b, a = stack.pop(), stack.pop(); stack.append(a + b)
        elif op == "SUB": b, a = stack.pop(), stack.pop(); stack.append(a - b)
        elif op == "MUL": b, a = stack.pop(), stack.pop(); stack.append(a * b)
        elif op == "PRINT": print(stack.pop())
        elif op == "JMP": pc = args[0]
        elif op == "JZ":  
            if stack.pop() == 0: pc = args[0]
        elif op == "HALT": break
    return vars
```
This is a complete stack-machine VM — the same architecture as CPython's, in ~15 lines.

### Step 4 — Compile a tiny language to this bytecode (connect Module 11)

`x = 3 + 4 * 2; print(x)` → compile the AST (Module 11 lesson 02) to bytecode:
```
   PUSH 3
   PUSH 4
   PUSH 2
   MUL          # 4*2 = 8   (multiplication binds tighter — precedence from the AST)
   ADD          # 3+8 = 11
   STORE x
   LOAD x
   PRINT        # → 11
```
Notice the bytecode order encodes precedence (the AST's structure, Module 11 lesson 02).

### Step 5 — Control flow: if and loops (branches → JMP/JZ)

`while n > 0: print(n); n = n - 1` compiles to conditional/unconditional jumps (Module 5 lesson 02):
```
   loop:  LOAD n ; PUSH 0 ; SUB           # compute n - 0 (test)
          JZ end                          # if zero → exit loop  (a branch)
          LOAD n ; PRINT
          LOAD n ; PUSH 1 ; SUB ; STORE n # n = n - 1
          JMP loop                        # backward jump = the loop (Module 5 l.02)
   end:   HALT
   → if/while become JZ/JMP editing the pc — exactly like real branches (Module 5 l.02 / M4 l.03).
```

### Step 6 — Why this is slower than C, precisely (lesson 01)

```
   Each bytecode op runs the WHOLE loop body: fetch, a long if/elif chain (branchy — Module 6),
   list push/pop (allocations), and (in a real dynamic VM) TYPE CHECKS on the operands
   (Binary lesson 07 object model). So `a + b` = dozens of native instructions here vs ~1 in C.
   → JIT (lesson 01) fixes this by compiling HOT bytecode sequences to native machine code
     (Module 6), skipping the interpreter loop for hot paths.
```

---

# 5. Visual Diagrams

### The stacked loops (interpreted-speed penalty)

```
   ┌── VM loop (software) ──────────────────────┐
   │ fetch bytecode → decode (big switch) →      │  ← runs YOUR bytecode
   │ execute (push/pop stack, type-check)        │
   │   ...compiled to native instructions...     │
   └──────────────────┬──────────────────────────┘
                      ▼
   ┌── CPU loop (hardware, Module 4 l.03) ───────┐
   │ fetch-decode-execute REAL instructions       │  ← runs the VM itself
   └──────────────────────────────────────────────┘
   Two loops → many native instructions per bytecode op → slower than native (lesson 01).
```

### Stack-machine evaluation of 3 + 4 * 2

```
   PUSH 3 → [3]
   PUSH 4 → [3,4]
   PUSH 2 → [3,4,2]
   MUL    → [3,8]      (pop 4,2 → 8)
   ADD    → [11]       (pop 3,8 → 11)
   result on top of the stack = 11
```

### Source → bytecode → VM (Module 11 → Module 12)

```
   source ─(compile: Module 11)→ bytecode ─(run: VM loop, this lesson)→ result
              (.pyc cache)                    (stack machine)
```

---

# 6. Examples

**CPython's real bytecode:** `dis.dis("x = 3 + 4*2")` shows `LOAD_CONST`, `BINARY_MULTIPLY`, `BINARY_ADD`, `STORE_NAME` — the same stack-machine ops your toy VM uses (Step 4). CPython even constant-folds `3+4*2` to `LOAD_CONST 11` (Module 11 lesson 03).

**JVM bytecode:** `javac` produces `.class` files of stack-machine bytecode (`iload`, `iadd`, `imul`); the JVM runs it and JIT-compiles hot methods (lesson 01).

**WebAssembly:** a portable stack-machine bytecode that browsers run (and JIT) — the same VM idea, enabling near-native code on the web.

**Portability in action:** a `.pyc` or `.class` compiled once runs on Windows, Mac, and Linux unchanged — the VM abstracts the CPU (Section 1), unlike native machine code which is per-ISA (Module 5).

---

# 7. Programming Connection

### Build and run the complete VM (extends Module 5 lesson 01's simulator)
```python
def run(code):
    pc, stack, vars = 0, [], {}
    while pc < len(code):
        op, *args = code[pc]; pc += 1
        if op == "PUSH":   stack.append(args[0])
        elif op == "LOAD": stack.append(vars[args[0]])
        elif op == "STORE": vars[args[0]] = stack.pop()
        elif op == "ADD":  b,a = stack.pop(), stack.pop(); stack.append(a+b)
        elif op == "SUB":  b,a = stack.pop(), stack.pop(); stack.append(a-b)
        elif op == "MUL":  b,a = stack.pop(), stack.pop(); stack.append(a*b)
        elif op == "PRINT": print(stack.pop())
        elif op == "JMP":  pc = args[0]
        elif op == "JZ":
            if stack.pop() == 0: pc = args[0]
        elif op == "HALT": break
    return vars

# x = 3 + 4*2 ; print(x)
run([("PUSH",3),("PUSH",4),("PUSH",2),("MUL",),("ADD",),("STORE","x"),
     ("LOAD","x"),("PRINT",),("HALT",)])   # → 11
```

### A countdown loop on the VM (branches)
```python
# n = 3 ; while n>0: print(n); n=n-1
prog = [
    ("PUSH",3),("STORE","n"),          # 0-1: n=3
    ("LOAD","n"),("JZ",11),            # 2-3: if n==0 goto end(11)
    ("LOAD","n"),("PRINT",),           # 4-5: print n
    ("LOAD","n"),("PUSH",1),("SUB",),("STORE","n"),  # 6-9: n=n-1
    ("JMP",2),                          # 10: loop back
    ("HALT",),                          # 11: end
]
run(prog)   # 3 2 1
```

### See CPython's bytecode (the real thing)
```python
import dis
dis.dis("x = 3 + 4*2\nprint(x)")   # LOAD_CONST/BINARY_.../STORE_NAME — same idea as your VM
# The __pycache__/*.pyc files are cached compiled bytecode (lesson 01).
```

> **Unifying idea:** a bytecode VM is a software fetch-decode-execute loop (Module 4 lesson 03) over a compact, portable instruction set produced by a compiler (Module 11). Building one shows precisely why interpreted languages are slower (the extra loop + dynamic dispatch) and why they're portable (the VM abstracts the CPU).

---

# 8. Representation

The VM's state evolving while running `3 + 4 * 2` (Step 3 trace):
```
   pc │ instruction        │ operand stack │ vars
   ───┼────────────────────┼───────────────┼──────
    0 │ PUSH 3             │ [3]            │ {}
    1 │ PUSH 4             │ [3,4]          │ {}
    2 │ PUSH 2             │ [3,4,2]        │ {}
    3 │ MUL                │ [3,8]          │ {}
    4 │ ADD                │ [11]           │ {}
    5 │ STORE x            │ []             │ {x:11}
   → The operand STACK holds intermediate values; `vars` is the VM's memory. The pc marches
     through the bytecode exactly like a hardware PC through machine code (Module 4 l.03).
```

---

# 9. Common Misconceptions

**❌ "Bytecode is machine code."**
✅ Bytecode is the **VM's** instruction set (portable, run by software); machine code is the **CPU's** (per-ISA, run by hardware, Module 5). Bytecode runs *on* the VM, which is itself machine code (Section 1).

**❌ "Interpreted languages don't compile."**
✅ They compile source → **bytecode** first (Module 11), then interpret it. Python caches this as `.pyc`; Java as `.class`. Compilation and interpretation coexist (lesson 01).

**❌ "Bytecode VMs are slow because interpretation is inherently slow magic."**
✅ The slowness is concrete: an **extra software loop** + **dynamic dispatch** + **type checks/allocations** per op (Section 6, lesson 01). JIT removes it for hot code by compiling to native (Module 6).

**❌ "Stack machines need registers."**
✅ Stack-machine VMs use an **operand stack** (push/pop) instead of registers — simpler bytecode. (Register-based VMs like Lua's exist too, trading bytecode complexity for fewer ops.)

**❌ "The `.pyc` file is machine code for my CPU."**
✅ `.pyc` is **portable bytecode** for the CPython VM — it runs on any platform with a matching CPython, unlike a native `.exe` (Module 5). That's the point of a VM.

**❌ "Control flow in a VM is special."**
✅ `if`/loops are just **JMP/JZ editing the pc** — identical in spirit to real branches (Module 5 l.02 / Module 4 l.03). The VM's PC works like the hardware PC.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is bytecode and what is a virtual machine?
2. How does a stack machine evaluate `3 + 4 * 2`?
3. Why do Python/Java compile to bytecode instead of native code?

**Intermediate**
4. Explain the "two stacked fetch-decode-execute loops" and why they make interpretation slower. (Lesson 01.)
5. How does a VM implement `if`/loops? (JMP/JZ + the pc.)
6. What is `.pyc`, and how does bytecode enable portability?

**Advanced**
7. Stack-based vs register-based VMs — tradeoffs.
8. Why is the dispatch loop a performance bottleneck (branch mispredicts — Module 6), and how is it sped up?
9. How does JIT relate to a bytecode VM? (Lesson 01, Module 6.)
10. Walk source → AST → bytecode → VM execution for a small expression (Modules 11–12).

---

# 11. Practice Questions

**Conceptual**
1. Why is a bytecode VM faster than tree-walking but slower than native? (Lesson 01.)
2. Explain how bytecode gives portability that native code doesn't.

**Tracing**
3. Trace the operand stack for `PUSH 5, PUSH 3, SUB, PUSH 2, MUL`. *(final: [4] → (5-3)*2=4)*
4. Write bytecode (for the Section 1 ISA) for `y = (a + 1) * b`.

**Reasoning**
5. Why does `a + b` cost far more in this VM than in compiled C? Name three per-op costs.
6. How would you add a `JNZ` (jump-if-not-zero) opcode, and where would you use it?

**Build**
7. Extend the VM with a `DUP` opcode (duplicate the top of stack) and describe a use.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Trace the stack for `PUSH 2, PUSH 3, PUSH 4, MUL, ADD` and give the result. *(14)*
2. Write bytecode for `print(2 * (3 + 1))`.
3. Draw the two-stacked-loops diagram and label which loop runs bytecode vs native.
4. Write bytecode for a loop that prints 1,2,3 using JMP/JZ.

---

# 13. Programming Exercises (Python)

**1 — Run the VM (Section 7) and add variables/branches yourself.**

**2 — Write a mini-compiler from the Module 11 AST to this bytecode:**
```python
def compile_ast(node, code):
    if node[0] == 'num':   code.append(("PUSH", node[1]))
    elif node[0] == 'var': code.append(("LOAD", node[1]))
    else:
        op, a, b = node
        compile_ast(a, code); compile_ast(b, code)      # post-order → operands before op
        code.append({'+':("ADD",),'-':("SUB",),'*':("MUL",)}[op])
    return code
# AST for 3 + 4*2 (from Module 11 lesson 02):
ast = ('+', ('num',3), ('*', ('num',4), ('num',2)))
bc = compile_ast(ast, []); bc.append(("PRINT",)); bc.append(("HALT",))
print(bc)            # [('PUSH',3),('PUSH',4),('PUSH',2),('MUL',),('ADD',),('PRINT',),('HALT',)]
run(bc)              # 11  ← full pipeline: AST (M11) → bytecode → VM (M12)
```

**3 — Compare your VM's bytecode to CPython's:**
```python
import dis
dis.dis("print(3 + 4*2)")   # note LOAD_CONST/BINARY_* / CALL — same stack-machine spirit
```

---

# 14. Debugging Exercises (conceptual)

**1 — Wrong operand order on the stack:**
```python
# ❌ for SUB, popping in the wrong order: a,b = pop(),pop() then a-b gives b-a for non-commutative ops
elif op == "SUB": a, b = stack.pop(), stack.pop(); stack.append(a - b)   # BUG: computes second-top - top
# ✅ b = pop() (top), a = pop() (second) → a - b (correct: 5-3, not 3-5)
elif op == "SUB": b, a = stack.pop(), stack.pop(); stack.append(a - b)
```

**2 — Bad jump target (infinite loop / crash):**
```python
# ❌ JMP to the wrong index → skips the exit test → infinite loop, or IndexError
# ✅ compute label addresses carefully (a two-pass assembler resolves labels → indices)
```

**3 — Expecting the VM to be as fast as C:**
```python
# ❌ benchmarking a tight numeric loop in a pure bytecode VM and expecting native speed
# ✅ the interpreter loop overhead is inherent (Section 6); use native libs / JIT for hot loops (lesson 01)
```

---

# 15. Summary

- A **bytecode VM** is a *software* CPU: a fetch-decode-execute loop (Module 4 lesson 03) over a compact, portable instruction set (**bytecode**) produced by a compiler (Module 11). It's how CPython, the JVM, and JS engines run code (lesson 01).
- Most VMs are **stack machines**: operands live on an operand stack (push/pop); the compiler emits bytecode in an order that encodes the AST's precedence (Module 11 lesson 02).
- The VM loop runs *on top of* the CPU loop — **two stacked fetch-decode-execute loops** — so each bytecode op costs many native instructions (dispatch + stack ops + type checks). This is the concrete reason **interpreted code is slower than C** (lesson 01); **JIT** removes it for hot code (Module 6).
- **Control flow** (`if`/loops) is **JMP/JZ editing the pc** — just like real branches (Module 5 lesson 02). Bytecode is **portable** (same `.pyc`/`.class` on any platform with the VM), unlike per-ISA native code (Module 5).
- Building one (~15 lines) makes the whole pipeline concrete: **source → AST (Module 11) → bytecode → VM execution (this lesson)**.

---

# 16. Key Takeaways

1. **A VM is a software fetch-decode-execute loop** — the same cycle as hardware (Module 4 lesson 03), one level up, run *on* the CPU.
2. **Stack machines push/pop operands** — no registers; the bytecode order reflects the AST (Module 11).
3. **Two stacked loops = the interpreted-speed penalty** — many native instructions per bytecode op (lesson 01); JIT fixes hot paths (Module 6).
4. **Bytecode buys portability and safety** at some speed cost — `.pyc`/`.class`/WASM run anywhere with the VM.
5. **`if`/loops are just pc edits (JMP/JZ)** — VM control flow mirrors real branches (Module 5 lesson 02).

---

# 17. Next Deep-Dive Connection

Your VM creates values (objects) as it runs — but it never frees them. Real VMs must **automatically reclaim memory** no longer in use, or they'd leak until they crash. That's **garbage collection** — a defining feature of managed languages (lesson 01) with real performance implications (pauses).

Next: **[03 - Garbage Collection Algorithms in Depth](./03%20-%20Garbage%20Collection%20in%20Depth.md)** — reference counting (and cycles), mark-and-sweep, generational and compacting collectors, GC pauses and tuning — building on lesson 01's overview and the object model (Binary lesson 07).

> **The VM (here) runs your bytecode and allocates objects; the garbage collector (next) reclaims them automatically.** Together they are the managed runtime that Python, Java, and JavaScript provide. The Language layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** PUSH 5 → [5]; PUSH 3 → [5,3]; SUB → [2] (5−3); PUSH 2 → [2,2]; MUL → [4]. Final **[4]**.
- **Q4:** `LOAD a, PUSH 1, ADD, LOAD b, MUL` (compute a+1, then multiply by b).
- **Q5:** (1) the VM fetch + big-switch **dispatch** (a branchy, often-mispredicted step — Module 6); (2) operand **stack push/pop** (list ops/allocations); (3) **type checks / object handling** for dynamic operands (Binary lesson 07) — vs ~1 native add in C.
- **Q6:** Add `elif op == "JNZ": v = stack.pop(); \n if v != 0: pc = args[0]` — useful for looping *while nonzero* (e.g., counting down until zero), the complement of JZ.
- **Q7:** `elif op == "DUP": stack.append(stack[-1])` — duplicates the top; useful when a value is needed twice (e.g., compute then also test it) without recomputing/reloading it.
