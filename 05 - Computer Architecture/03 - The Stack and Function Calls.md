# The Stack & Function Calls — How Programs Remember Where They Came From

> **Deep-dive 03 of Module 5 ([Computer Architecture](./01%20-%20Computer%20Architecture.md)).** Lesson 01 introduced the stack; lesson 02 read assembly for straight-line code, `if`s, and loops. Here we open the **function call** — the mechanism behind every function, recursion, stack overflow, and buffer-overflow exploit. Prerequisites: lessons 01–02, Module 4 lesson 03.

---

# 1. Definition

### What is the call stack?

The **call stack** is a region of memory that tracks **active function calls** — for each call, it remembers where to return, the arguments, saved registers, and local variables. It grows when you call a function and shrinks when you return, following **LIFO** (Last-In-First-Out) order.

> **New words:**
> - **Stack frame (activation record):** the chunk of stack memory for *one* function call — its return address, arguments, saved registers, and locals.
> - **Stack pointer (rsp):** a register holding the address of the current top of the stack (Module 5 lesson 02).
> - **Base/frame pointer (rbp):** a register marking a fixed reference point within the current frame, so locals/arguments are found at stable offsets.

> **Note — two meanings of "stack":** this hardware **call stack** (a memory region for function calls) is related to but distinct from the **stack data structure** (LIFO abstract type, Module 17). They share the LIFO idea; this lesson is the *hardware* call stack.

### Why does the stack exist? Why is it the perfect structure for calls?

Function calls **nest** and **return in reverse order**: if `main` calls `f`, and `f` calls `g`, then `g` must finish and return to `f` *before* `f` returns to `main`. That's exactly **LIFO** — last called, first to return. A stack naturally models this:
```
   main calls f → push f's frame
   f calls g    → push g's frame  (g is on top)
   g returns    → pop g's frame   (back to f)
   f returns    → pop f's frame   (back to main)
```
The stack also solves *where do locals live?* Each call gets a **fresh frame**, so recursive calls and re-entrant functions each have their own copy of locals — automatically, just by pushing.

> **Why a Software Engineer needs this:** the stack explains local variables, recursion, stack overflow (`RecursionError`), why locals are fast, calling conventions, and — critically — **buffer overflow exploits** (Module 20). It's also the thing debuggers show you as the "call stack"/backtrace.

---

# 2. Real-world Analogy

### The "stack of sticky notes for interruptions" analogy

You're doing task A. Someone interrupts with task B, so you jot a note: *"was doing A, at step 5"* and **stack it on top**, then start B. B is interrupted by C — another note on top. You finish C, **peel off the top note** (C's), and resume B where its note says. Finish B, peel B's note, resume A at step 5.

- **Each sticky note (stack frame)** records *where you were* (the return address) and *what you were holding* (arguments, locals).
- **You always resume the most recent interruption first** — LIFO, exactly how function calls nest.
- **Piling too many notes (deep recursion)** → you run out of desk space → **stack overflow.**

The stack pointer is "where the top note is"; pushing adds a note, popping removes one.

---

# 3. Internal Working

### Stack memory layout and growth direction

The stack lives at the high end of a process's address space (Module 8) and **grows downward** (toward lower addresses) as frames are pushed:
```
   HIGH addresses │ ...caller frames...        │
                  │ return address             │ ← pushed by `call`
                  │ saved registers            │
                  │ local variables            │ ← current frame
   rsp (top) ───▶ │ (next push goes here)      │
   LOW addresses  │ (free space below)         │
   → PUSH decreases rsp (moves down); POP increases rsp (moves up).
```

### `call` and `ret` — the hardware primitives (Module 5 lesson 02)

Two instructions do the core work, using the stack pointer and the PC (rip, Module 4 lesson 03):
```
   call func   ≡  push (address of next instruction)   ; remember where to return
                  jmp func                              ; set PC to the function's start
   ret         ≡  pop into the PC (rip)                 ; resume at the saved return address
   → `call` saves the return address on the stack; `ret` restores it. LIFO guarantees correctness.
```

### The stack frame (what one call stores)

When a function runs, it typically sets up a frame:
```
   1. `call` pushed the RETURN ADDRESS.
   2. The function pushes the old rbp and sets rbp = rsp (a stable frame reference).
   3. It reserves space for LOCALS by subtracting from rsp (sub rsp, N).
   4. Arguments are in registers and/or on the stack (per the calling convention).
   Now locals are at fixed offsets from rbp, e.g. [rbp-8], [rbp-16] (lesson 02).
   On return: undo (restore rsp/rbp), then `ret` pops the return address into the PC.
```

### Calling conventions — the contract between caller and callee

> **New word — "calling convention":** the agreed rules for *how* functions pass arguments, return values, and preserve registers. It's an ABI (Application Binary Interface) detail so code compiled separately can interoperate.
```
   Example (x86-64 System V, Linux/Mac):
   • First 6 integer args → registers rdi, rsi, rdx, rcx, r8, r9 (fast, no memory).
   • Extra args → pushed on the stack.
   • Return value → rax (lesson 02).
   • Some registers are "callee-saved" (the function must preserve them), others "caller-saved".
   → Both sides must agree, or arguments/returns get scrambled. This is why ABIs matter.
```

---

# 4. Step-by-Step Explanation

### Step 1 — A single call, step by step

`int r = add(3, 4);` where `int add(int a, int b){ return a + b; }`:
```asm
    ; caller
    mov  edi, 3         ; 1st arg → edi (calling convention)
    mov  esi, 4         ; 2nd arg → esi
    call add            ; push return address, jump to add
    ; ...execution resumes HERE after ret, with result in eax...
    mov  [r], eax

add:                    ; callee
    mov  eax, edi       ; eax = a
    add  eax, esi       ; eax = a + b
    ret                 ; pop return address into PC → back to caller; result in eax
```
> Notice: `call` remembered the return address; `ret` used it. Arguments came in registers; the result went back in `eax` — all per the calling convention.

### Step 2 — Nested calls build a stack of frames

`main → f → g`:
```
   main running        stack: [ main's frame ]
   main calls f  →      stack: [ main ][ f: return→main ]
   f calls g     →      stack: [ main ][ f ][ g: return→f ]   ← g on top
   g returns     →      stack: [ main ][ f ]                   (popped g)
   f returns     →      stack: [ main ]                        (popped f)
   → LIFO: g (last called) returns first. The stack automatically tracks the chain.
```
This chain is exactly what a debugger's **backtrace** / **call stack** shows when you hit a breakpoint or crash.

### Step 3 — Local variables live in the frame

Each call reserves space for its locals in its own frame, so they're **private to that call**:
```
   void f(){ int x = 5; ... }
   ; on entry: sub rsp, 16   (reserve space)
   ; x lives at, say, [rbp-4]:  mov dword [rbp-4], 5
   ; on exit: the space is reclaimed simply by restoring rsp (locals vanish)
   → This is why locals are FAST (just stack offsets) and automatically cleaned up.
```

### Step 4 — Recursion: each call gets its own frame

Because every call pushes a fresh frame, recursion "just works" — each level has its own locals and return address:
```
   factorial(3):
     frame: factorial(3), n=3, return→caller
       frame: factorial(2), n=2, return→factorial(3)
         frame: factorial(1), n=1, return→factorial(2)
           (base case returns 1) → pop → 2*1 → pop → 3*2 → pop → 6
   → Each n is separate because each frame is separate. The stack IS recursion's memory.
```

### Step 5 — Stack overflow (Module 5 lesson 01, revisited with mechanism)

The stack is a **finite** region. Each call consumes some; too many nested calls exhaust it:
```
   Unbounded recursion (no base case) → push frame, push frame, ... → rsp runs past the
   stack's limit → the OS detects the access to a guard page (Module 7/8) → CRASH:
     C: "segmentation fault" / stack overflow ;  Python: RecursionError (a software limit)
   → This is WHY infinite/deep recursion crashes: it physically fills the stack region.
```

### Step 6 — The security dimension: buffer overflows (bridge to Module 20)

The return address sits on the stack *next to* local buffers — a dangerous adjacency:
```
   void f(){ char buf[8]; gets(buf); }   // reads unbounded input into an 8-byte buffer
   Stack:  [ buf (8 bytes) ][ saved rbp ][ RETURN ADDRESS ]
   If input > 8 bytes, it overwrites saved rbp and then the RETURN ADDRESS.
   → An attacker overwrites the return address to point at their own code. On `ret`, the CPU
     JUMPS THERE. Classic remote-code-execution exploit (Module 20).
   Defenses: bounds-checked input, stack CANARIES (a guard value checked before ret),
             non-executable stack (NX/DEP), ASLR (randomized addresses). Memory-safe
             languages (Rust/Python/Java) prevent it by not allowing the overflow.
```
> **This is why Modules 5 and 20 connect:** a buffer overflow is only comprehensible once you know the stack holds the return address right past local buffers.

---

# 5. Visual Diagrams

### `call`/`ret` and the return address

```
   caller:  ... call add ──┐  (1) push return address (addr of next instr)
                           │  (2) PC ← add
   add:     ... ret ───────┘  pop return address → PC → resume in caller
   The stack remembers exactly where to go back — even through deep nesting (LIFO).
```

### The stack of frames (backtrace)

```
   HIGH │ main frame            │
        │ f frame  (return→main)│
   rsp─▶│ g frame  (return→f)   │ ← top; g is executing now
   LOW  │ (free)                │
   A debugger prints this top-down as the call stack:  g ← f ← main
```

### Buffer overflow overwriting the return address (Module 20)

```
   Intended:  [ buf........ ][ saved rbp ][ RET → caller ]
   Overflow:  [ AAAAAAAAAAAA A A A A A A A][ RET → 0xATTACKER ]
                                            └─ on `ret`, CPU jumps to attacker code
```

---

# 6. Examples

**Debugger backtrace:** when a program crashes, the debugger shows `g() called by f() called by main()` — it's literally reading the chain of return addresses up the stack (Step 2).

**Recursion depth:** Python caps recursion (~1000 frames by default) and raises `RecursionError` before the real stack overflows — a software guard over the hardware limit (Step 5).

**Fast locals:** a local `int x` is just an offset from `rbp` (e.g., `[rbp-4]`) — no allocation, no memory search; created by adjusting `rsp`, destroyed by restoring it. This is why locals are far cheaper than heap allocation (Module 13/12).

**The `gets()` disaster:** the C function `gets()` was deprecated precisely because it enables the buffer overflow in Step 6 — a canonical security lesson (Module 20).

---

# 7. Programming Connection

### Recursion uses the stack (and can overflow it)
```python
import sys
def depth(n):
    return 1 + depth(n + 1)   # no base case → RecursionError (stack guard)
print(sys.getrecursionlimit())   # ~1000 — Python's software stack-depth cap
# try: depth(0)  → RecursionError: maximum recursion depth exceeded
```

### Convert recursion to iteration with an explicit stack
```python
# Deep recursion risks overflow; an explicit stack (Module 17) avoids the call-stack limit:
def factorial_iterative(n):
    result = 1
    for i in range(2, n + 1):   # no recursion → no call-stack growth
        result *= i
    return result
print(factorial_iterative(10000) != None)   # works; recursion would overflow
```

### See stack frames in a traceback
```python
def a(): b()
def b(): c()
def c(): raise ValueError("boom")
# a()  → the traceback prints the frames: c ← b ← a — the call stack (Step 2)
```

### Local vs heap (ties to Module 13)
```c
void f() {
    int x = 5;            // STACK: fast, auto-freed when f returns (a frame local)
    int *p = malloc(4);   // HEAP: manual lifetime, slower, survives until free() (Module 13)
}
```

> **Unifying idea:** the stack is *automatic memory* for function calls — it makes locals cheap, recursion possible, and returns correct, all via LIFO push/pop of frames. Its structure is also the classic security surface (Module 20).

---

# 8. Memory Representation

The stack during `main → f(3)` where `f` has a local `int x`:
```
   Address (high→low)   Contents                    Note
   0x7fff...f0          [ main's locals ]            main's frame
   0x7fff...e8          [ return addr → main ]       pushed by `call f`
   0x7fff...e0          [ saved rbp ]                f's frame setup
   0x7fff...dc          [ x = 5 ]                    f's local (at [rbp-4])
   rsp ─▶ 0x7fff...d8   [ (free — next push here) ]  top of stack
   → f finds its arg/locals at fixed offsets from rbp; `ret` uses the saved return address.
```
The **return address** and **local buffer** adjacency (Step 6) is visible here — overflowing `x`/a buffer upward toward the return address is the exploit mechanism (Module 20).

---

# 9. Common Misconceptions

**❌ "The call stack is the same as the stack data structure I import."**
✅ They share the **LIFO idea**, but the **call stack** is a hardware-managed memory region for function calls (rsp, frames), while the **stack ADT** (Module 17) is a general data structure. Related concept, different thing.

**❌ "Local variables are stored in RAM like globals."**
✅ Locals live in the current **stack frame** (created by adjusting rsp) and vanish on return — that's why they're fast and automatically cleaned up. Globals live in a separate data segment (Module 8).

**❌ "Recursion is inherently slow/bad."**
✅ Recursion is elegant and fine when bounded; each call just pushes a frame. The risk is **unbounded depth** exhausting the finite stack (overflow) — convert to iteration or ensure a base case.

**❌ "`call` and `ret` are complex operations."**
✅ They're simple: `call` = push return address + jump; `ret` = pop into the PC. The stack's LIFO order makes deeply nested calls return correctly with no bookkeeping beyond push/pop.

**❌ "Buffer overflows are an obscure academic concern."**
✅ They've caused countless real exploits. The mechanism — overwriting the return address next to a local buffer — is exactly the stack layout here (Module 20). Memory-safe languages exist largely to prevent this.

**❌ "Calling conventions don't matter to me."**
✅ They're why separately-compiled code (your code + libraries) interoperates. Mismatched conventions/ABIs scramble arguments and returns — relevant for FFI, linking, and cross-language calls (Module 13).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is the call stack and why is it LIFO?
2. What is a stack frame and what does it contain?
3. What causes a stack overflow?

**Intermediate**
4. What do `call` and `ret` do at the instruction level?
5. How does recursion use the stack? Why does each call have its own locals?
6. What is a calling convention and why does it matter?

**Advanced**
7. Explain a buffer overflow exploit in terms of the stack layout (Module 20).
8. How would you convert deep recursion to iteration, and why?
9. What defenses exist against stack-based exploits? (Canaries, NX, ASLR.)
10. Difference between the hardware call stack and the stack data structure (Module 17).

---

# 11. Practice Questions

**Conceptual**
1. Why is LIFO the natural structure for function calls?
2. Why are local variables fast and automatically cleaned up?

**Trace**
3. Draw the stack of frames for `main → a → b → a` (a calls b, b calls a again). What's on top?
4. Show what `call f` pushes and what `ret` pops.

**Reasoning**
5. A recursive function crashes with a stack overflow at depth ~50,000. What happened and two fixes?
6. Given `char buf[16]` next to the return address, how could too-long input hijack control? (Module 20.)

**Prediction**
7. In Python, roughly how deep can default recursion go before `RecursionError`? *(~1000)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the stack (with return addresses) for `main` calling `f` calling `g`; mark rsp and the top frame.
2. Write what `call add` and `ret` do as push/pop + PC operations.
3. Trace `factorial(4)` as a stack of frames growing then unwinding.
4. Sketch a stack frame with a local buffer and the return address, and mark where an overflow would strike (Module 20).

---

# 13. Programming Exercises (Python)

**1 — Simulate a call stack:**
```python
call_stack = []
def call(func_name, return_to): call_stack.append((func_name, return_to))
def ret(): return call_stack.pop()
call("main", None); call("f", "main"); call("g", "f")
print([f for f, _ in call_stack])   # ['main', 'f', 'g']  (g on top)
print(ret())                         # ('g', 'f')  → return to f (LIFO)
```

**2 — Recursion vs iteration (avoid overflow):**
```python
import sys
def fact_rec(n): return 1 if n <= 1 else n * fact_rec(n - 1)   # overflows for huge n
def fact_iter(n):
    r = 1
    for i in range(2, n + 1): r *= i
    return r
# fact_rec(50000) → RecursionError ; fact_iter(50000) → works
print(fact_iter(20))
```

**3 — Explicit stack to replace recursion (DFS without call stack):**
```python
def dfs(graph, start):
    stack, seen, order = [start], {start}, []      # our OWN stack (Module 17)
    while stack:
        node = stack.pop()                          # LIFO, like the call stack
        order.append(node)
        for nb in graph.get(node, []):
            if nb not in seen: seen.add(nb); stack.append(nb)
    return order
print(dfs({'A':['B','C'],'B':['D'],'C':[],'D':[]}, 'A'))
```

---

# 14. Debugging Exercises (conceptual)

**1 — Unbounded recursion:**
```python
def count(n): return count(n + 1)   # ❌ no base case → RecursionError (stack fills)
def count(n):                        # ✅ add a terminating condition
    if n > 1000: return n
    return count(n + 1)
```

**2 — Returning a pointer to a local (C — dangling stack memory):**
```c
int* bad() { int x = 5; return &x; }   // ❌ x's frame is destroyed on return → dangling pointer
// ✅ allocate on the heap (malloc) or return by value — locals don't outlive their frame
```

**3 — Unbounded input into a fixed buffer (overflow — Module 20):**
```c
char buf[8]; gets(buf);              // ❌ overflows buf → can overwrite the return address
fgets(buf, sizeof(buf), stdin);      // ✅ bounds-checked input
```

---

# 15. Summary

- The **call stack** tracks active function calls in **LIFO** order — the natural fit because calls nest and return in reverse. Each call gets a **stack frame** (return address, arguments, saved registers, locals).
- **`call`** pushes the return address and jumps; **`ret`** pops it into the PC — simple primitives that, with LIFO, make deeply nested and recursive calls return correctly.
- **Locals live in the frame** (offsets from rbp), created by adjusting **rsp** and auto-freed on return — hence fast and self-cleaning. **Recursion** works because each call gets its own frame.
- The stack is **finite**: unbounded/deep recursion exhausts it → **stack overflow** (segfault / RecursionError).
- **Calling conventions** (ABI) define how args/returns/registers are handled so separately-compiled code interoperates.
- The **return-address-next-to-buffer** layout is the classic **buffer overflow** exploit surface (Module 20); defenses include canaries, NX, ASLR, and memory-safe languages.

---

# 16. Key Takeaways

1. **The stack is automatic memory for function calls** — it makes locals cheap, recursion possible, and returns correct via LIFO push/pop of frames.
2. **`call`/`ret` + the stack pointer** are the whole mechanism behind every function invocation and the debugger backtrace.
3. **Stack overflow = filling the finite stack** with too many frames — fix with a base case or iteration + an explicit stack.
4. **The stack layout is a prime security surface** — buffer overflows overwrite the adjacent return address (Module 20).
5. **Locals vs heap**: stack memory is fast and scoped to the call; heap memory (Module 13) has manual/GC'd lifetime.

---

# 17. Next Deep-Dive Connection

🎉 **Module 5 is now deep.** You can read assembly (02) and you understand the stack machinery behind every function call and exploit (03) — the full picture of how a program's control flow and data are managed at the instruction level.

But real CPUs don't execute these instructions strictly one-at-a-time — they overlap and reorder them for speed. Why is one instruction sequence faster than another with the same result? That's the next module.

Next: **Module 6 — [CPU Internals](../06%20-%20CPU%20Internals/)** and its deep-dives (pipelining & hazards, caches & cache-aware code), where the instructions you now read get pipelined, predicted, and reordered — explaining real performance.

> **The call stack you just mastered underlies recursion, debugging, and security (Module 20); the assembly from lesson 02 is what pipelining (Module 6) accelerates.** Module 5 connects the compiler above to the hardware below. 🧵

---

## Answers to Section 11
- **Q3:** frames bottom→top: main, a, b, a — the **second `a`** is on top (LIFO). It returns to b, which returns to the first a, which returns to main.
- **Q4:** `call f` pushes the return address (address of the instruction after `call`) and sets PC←f; `ret` pops that address into the PC.
- **Q5:** Unbounded (or extremely deep) recursion pushed ~50,000 frames and exhausted the finite stack region. Fixes: add/verify a base case, or convert to iteration with an explicit stack (Module 17).
- **Q6:** Input longer than 16 bytes writes past `buf`, over the saved rbp and the return address; setting the return address to attacker code means `ret` jumps there (Module 20). Fix: bounds-checked input + canaries/NX/ASLR.
- **Q7:** ~1000 (CPython's default `sys.getrecursionlimit()`), a software cap before the real stack overflows.
