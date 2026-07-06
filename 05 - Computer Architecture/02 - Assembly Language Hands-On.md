# Assembly Language Hands-On — Speaking the CPU's Language

> **Deep-dive 02 of Module 5 ([Computer Architecture](./01%20-%20Computer%20Architecture.md)).** Lesson 01 described the ISA and instruction categories; here we *write and read* actual assembly, seeing how your C/Python becomes the instructions that drive the ALU (Module 4 lesson 02) and control-unit FSM (Module 4 lesson 03). Prerequisites: Module 5 lesson 01, Module 4 lessons 02–03, Binary lesson 07.

---

# 1. Definition

### What is assembly language?

**Assembly language** is a human-readable, one-to-(almost)-one textual representation of a CPU's **machine code** (Module 5 lesson 01). Each assembly instruction (like `add rax, rbx`) corresponds to a specific machine instruction — a specific pattern of bits the CPU decodes and executes.

> **New words:**
> - **Assembly:** readable mnemonics (`mov`, `add`, `jmp`) for machine instructions.
> - **Assembler:** the tool that translates assembly text → machine-code bytes (Module 11).
> - **Mnemonic:** the short name for an operation (`mov` = move, `cmp` = compare).
> - **Disassembly:** the reverse — turning machine-code bytes back into readable assembly (what `objdump`/godbolt show).

> **Recall (Module 5 lesson 01):** assembly is **per-ISA** — x86-64, ARM, and RISC-V have *different* assembly languages. It's a thin layer over one specific machine's instructions, not a universal language.

### Why learn assembly? Why does it exist?

You'll rarely *write* assembly professionally, but **reading** it is a superpower:
- **See what your code actually does** — how `if`, loops, and function calls (Module 5 lesson 01) become branches and stack operations.
- **Understand performance** — why one version is faster (fewer instructions, better register use, no memory access) — grounding Modules 6–7.
- **Debug the un-debuggable** — crashes, optimizer surprises (Module 11), undefined behavior.
- **Grasp security** — buffer overflows and exploits (Module 20) live at this level.

Assembly exists because machine code (raw bits) is unreadable by humans, but programmers sometimes need exact control or visibility at that level. It's the lowest rung you'd normally touch.

> **Why a Software Engineer needs this:** this is where the abstraction fully drops away. Every high-level construct you've used becomes a handful of these instructions — and seeing that makes the whole stack (compiler → ISA → ALU → gates) click into one continuous picture.

---

# 2. Real-world Analogy

### The "choreographer's notation" analogy

A dance looks fluid and expressive (high-level code), but choreographers write it down as **precise, atomic steps**: "step left foot forward, turn 90°, raise right arm." Assembly is that notation for the CPU — each instruction is one tiny, exact physical move (load this, add that, jump there). The beautiful dance (your program) *is* just a long sequence of these atomic steps executed in order.

- **The dancer (CPU)** can only do the small vocabulary of steps it was trained on (the ISA).
- **The choreography notation (assembly)** is human-readable; the dancer's actual muscle signals (machine code bits) are what execute.
- **Different dance styles (different ISAs)** have different step vocabularies — ballet notation ≠ hip-hop notation, just as x86 ≠ ARM.

---

# 3. Internal Working

### Registers: the CPU's working variables (Module 4 lesson 03)

Assembly operates mostly on **registers** — the fast flip-flop storage inside the CPU (Module 4 lesson 03). A simplified x86-64 view:
```
   General-purpose (64-bit): rax rbx rcx rdx rsi rdi rbp rsp r8..r15
        (32-bit views: eax, ebx...; these are the "working variables")
   rsp  = STACK POINTER (top of the stack — lesson 03 of this module)
   rbp  = BASE POINTER (current stack frame reference)
   rip  = INSTRUCTION POINTER = the Program Counter (Module 4 lesson 03's PC!)
   FLAGS register = the ALU's status flags (Zero/Carry/Sign/Overflow — Module 4 lesson 02)
```
> Instructions mostly move data *between registers* and occasionally to/from memory. Register-only operations are fastest (no bus trip — Module 1 lesson 03); memory access is slower (the memory wall, Module 7).

### The shape of an instruction

Most instructions are `operation destination, source` (x86 "Intel" syntax):
```
   mov rax, 5        ; rax ← 5            (put the constant 5 into register rax)
   add rax, rbx      ; rax ← rax + rbx    (ALU ADD, Module 4 lesson 02)
   mov rax, [rbx]    ; rax ← memory[rbx]  (LOAD via the address in rbx — indirect, lesson 01)
   mov [rbx], rax    ; memory[rbx] ← rax  (STORE)
```
> Each of these decodes (Module 4 lesson 03's DECODE state) into control signals: which registers feed the ALU, what op-select (Module 4 lesson 02), where the result goes.

### How assembly maps to the datapath you built

```
   mov rax, rbx   → route register rbx's output into rax's input, clock it in (registers, M4-03)
   add rax, rbx   → feed rax, rbx into the ALU with op-select=ADD (M4-02), result → rax, set FLAGS
   cmp rax, rbx   → ALU SUBTRACT, discard result, keep FLAGS (M4-02)
   je  label      → if Zero flag set, load rip (PC) with label's address (M4-03 PC + MUX)
   → Every mnemonic is a command to the ALU + registers + control FSM you built in Module 4.
```

---

# 4. Step-by-Step Explanation

### Step 1 — The core instruction vocabulary (a working subset)

```
   DATA MOVEMENT:  mov dst, src     ; copy
                   lea dst, [addr]  ; load effective address (compute an address)
   ARITHMETIC:     add / sub / imul / idiv / inc / dec
   LOGIC:          and / or / xor / not / shl / shr   (Binary lesson 07)
   COMPARE:        cmp a, b         ; a - b, set flags (Module 4 lesson 02)
                   test a, b        ; a AND b, set flags (often test rax,rax → is it zero?)
   CONTROL FLOW:   jmp label        ; unconditional jump (set PC)
                   je/jne/jl/jg...  ; conditional jump based on FLAGS
                   call / ret       ; function call/return (uses the stack — lesson 03)
   STACK:          push / pop       ; push/pop a register to/from the stack
```

### Step 2 — Translate a simple expression

`c = a + b * 2;` (a in rdi, b in rsi — a common calling convention, lesson 03):
```asm
    mov  rax, rsi      ; rax = b
    add  rax, rax      ; rax = b + b = b*2   (add is cheaper than a multiply)
    add  rax, rdi      ; rax = a + b*2
    mov  [c], rax      ; store into c
```
> The compiler chose `add rax, rax` for `*2` (a strength reduction, Module 11) — cheaper than `imul`. This is the kind of insight reading assembly gives you.

### Step 3 — Translate an `if` (compare + conditional branch)

`if (x > 0) y = 1; else y = 2;` (x in rdi):
```asm
    cmp  rdi, 0        ; compare x to 0  (ALU subtract, set FLAGS — Module 4 lesson 02)
    jle  else_branch   ; if x <= 0, jump (reads Sign/Zero flags)
    mov  rax, 1        ; y = 1  (the "then")
    jmp  done
else_branch:
    mov  rax, 2        ; y = 2  (the "else")
done:
    mov  [y], rax
```
> **This is Module 5 lesson 01's "an `if` is compare + conditional branch," now concrete.** The `jle` reads the flags the ALU set; the PC either falls through or jumps (Module 4 lesson 03's PC MUX).

### Step 4 — Translate a loop (a backward branch)

`for (i = 0; i < n; i++) sum += i;` (n in rdi):
```asm
    xor  rax, rax      ; sum = 0   (xor reg,reg is the idiom for "= 0")
    xor  rcx, rcx      ; i = 0
loop:
    cmp  rcx, rdi      ; compare i to n
    jge  done          ; if i >= n, exit loop
    add  rax, rcx      ; sum += i
    inc  rcx           ; i++
    jmp  loop          ; branch BACKWARD = the loop (Module 5 lesson 01)
done:
```
> A loop is just a **backward jump** with a condition to exit — exactly Module 5 lesson 01's claim, now visible.

### Step 5 — Reading real disassembly (the practical skill)

Use [godbolt.org](https://godbolt.org) or `objdump`/`gcc -S` to see the compiler's output:
```asm
; int square(int x){ return x*x; }   compiled with -O2 (x in edi):
square:
    mov  eax, edi     ; eax = x
    imul eax, edi     ; eax = x * x   (ALU multiply, Module 4 lesson 02)
    ret               ; return; result in eax (calling convention, lesson 03)
```
> **Try it yourself:** paste C into godbolt, toggle `-O0` vs `-O2`, and watch the optimizer (Module 11) shrink and rearrange the assembly. This is the single best way to *feel* the compiler-to-ISA connection.

### Step 6 — Assembly across ISAs (RISC vs CISC — Module 5 lesson 01)

Same `a + b` on different ISAs shows the RISC/CISC contrast:
```
   x86-64 (CISC):  add rax, [rbx]     ; one instruction can add memory to a register
   ARM/RISC-V (RISC): ldr r2, [r1]    ; must LOAD first...
                      add r0, r0, r2  ; ...then add (only load/store touch memory)
   → RISC uses more, simpler, fixed-size instructions (easier to pipeline — Module 6).
```

---

# 5. Visual Diagrams

### An instruction driving the datapath (Module 4)

```
   add rax, rbx
        │  decode (Module 4 lesson 03 DECODE state)
        ▼
   registers rax, rbx ─▶ [ ALU, op-select=ADD ] ─▶ result ─▶ rax   +  FLAGS updated
                              (Module 4 lesson 02)
```

### if → compare + conditional branch

```
   cmp rdi, 0           → ALU: rdi − 0, set FLAGS (Zero/Sign)
        │
   jle else_branch      → control FSM: if (Sign or Zero) { PC ← else_branch } else PC+=size
        │                                        (PC MUX, Module 4 lesson 03)
   ┌────┴─────┐
   then       else
```

### Loop = backward branch

```
   loop:  cmp i, n
          jge done ───────────┐   (forward exit)
          ... body ...        │
          jmp loop  ◀── backward jump = the loop
   done:  ◀───────────────────┘
```

---

# 6. Examples

**Constant → register:** `mov eax, 42` puts 42 into eax (the ALU isn't even needed — just a register load, Module 4 lesson 03).

**Zeroing idiom:** `xor eax, eax` sets eax to 0 (a value XOR itself = 0, Binary lesson 07) — smaller/faster than `mov eax, 0`. Recognizing idioms is part of reading assembly.

**Multiply by power of 2:** the compiler turns `x * 8` into `shl eax, 3` (shift left 3 = ×8, Binary lesson 07 / Module 4 lesson 02's shifter) — no multiplier used.

**Function result:** by x86-64 convention, integer results come back in `rax`/`eax`; the caller reads it there after `call`/`ret` (lesson 03).

---

# 7. Programming Connection

### See the assembly your compiler produces
```bash
# C → assembly (don't run, just translate):
gcc -O2 -S add.c -o add.s      # produces human-readable assembly
gcc -O2 -c add.c && objdump -d add.o   # disassemble the machine code
# Or paste into https://godbolt.org and toggle optimization levels.
```

### Python's "assembly" is bytecode (Module 5 lesson 01, Module 12)
```python
import dis
def f(x): return x * x + 1
dis.dis(f)
#   LOAD_FAST x        ← Python's bytecode: its VM's "assembly"
#   LOAD_FAST x
#   BINARY_MULTIPLY
#   LOAD_CONST 1
#   BINARY_ADD
#   RETURN_VALUE
# The CPython VM (Module 12) runs THIS; the VM itself is x86/ARM machine code.
```
> **Two levels of "assembly":** Python compiles to **bytecode** (its VM's instruction set); the VM is real machine code running real assembly on the CPU. Compiled C goes straight to machine assembly. Same idea, different depth.

### Inline assembly (rarely needed, but exists)
```c
// C can embed assembly for special instructions the language can't express:
int result;
asm("mov $42, %0" : "=r"(result));   // put 42 into result via assembly
// Used for hardware intrinsics, SIMD (Module 6), atomics (Module 9). Advanced/rare.
```

> **Unifying idea:** every language ultimately becomes instructions from *some* instruction set — machine code (C, Rust, Go) or bytecode-then-machine-code (Python, Java, JS). Reading assembly/bytecode shows you the true, unhidden behavior of your code.

---

# 8. Memory/Instruction Representation

Assembly → machine-code bytes → what the CPU fetches (Module 5 lesson 01, Module 1 lesson 03):
```
   Assembly          Machine code (hex)   In memory (CODE segment, Module 8)
   mov eax, 5        B8 05 00 00 00       0x0400: B8 05 00 00 00
   add eax, ebx      01 D8                0x0405: 01 D8
   ret               C3                   0x0407: C3
   → The CPU's PC (rip) points at 0x0400; FETCH reads B8..., DECODE identifies "mov eax, imm32",
     EXECUTE loads 5 into eax. Then PC advances to 0x0405. (Module 4 lesson 03 FSM.)
```
Registers referenced (`eax`, `ebx`) are flip-flop groups inside the CPU (Module 4 lesson 03); the immediate `5` is encoded *inside* the instruction bytes (`B8 05 00 00 00`) — the "immediate addressing mode" from lesson 01.

---

# 9. Common Misconceptions

**❌ "Assembly is one universal low-level language."**
✅ It's **per-ISA** (Module 5 lesson 01): x86-64, ARM, RISC-V each have different assembly. Machine code for one won't run on another.

**❌ "Writing in assembly is always faster than a compiler."**
✅ Modern **optimizing compilers** (Module 11) usually beat hand-written assembly — they apply register allocation and optimizations expertly. Assembly is for *reading/understanding* and rare special cases, not routine speed.

**❌ "Each line of my C code becomes one assembly instruction."**
✅ One C line may become many instructions (or, after optimization, *fewer* — constant folding, Module 11). The mapping isn't 1:1.

**❌ "`cmp` computes a result I can use."**
✅ `cmp` performs a subtraction but **discards the result, keeping only the flags** (Module 4 lesson 02) for the following conditional jump.

**❌ "Registers are just fast RAM."**
✅ Registers are inside the CPU (flip-flops, Module 4 lesson 03), addressed by *name* not memory address, and are far faster than RAM (no bus trip, Module 1 lesson 03 / Module 7).

**❌ "Python has no assembly."**
✅ Python compiles to **bytecode** — its VM's instruction set (Module 12) — which you can view with `dis`. The VM then runs as real machine assembly.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is assembly language and how does it relate to machine code?
2. What is a register and why is `mov reg, reg` fast?
3. What does `cmp` do, and why is it usually followed by a jump?

**Intermediate**
4. Show how an `if/else` becomes assembly (compare + conditional jump).
5. Show how a `for` loop becomes assembly (backward branch).
6. Why is assembly ISA-specific? Contrast x86 and ARM for `a + b`.

**Advanced**
7. Why do optimizing compilers usually beat hand-written assembly?
8. How does a mnemonic like `add rax, rbx` map to the ALU and control FSM (Module 4)?
9. What's the difference between machine assembly and Python bytecode?
10. What common idioms (`xor eax,eax`, `shl` for `*2`, `test rax,rax`) will you see and why?

---

# 11. Practice Questions

**Conceptual**
1. Why is reading assembly a valuable skill even if you never write it?
2. Explain why one C line may become many (or fewer) assembly instructions.

**Translate (to pseudo-assembly)**
3. `z = x - y;`
4. `if (a == b) c = 1;`
5. `while (n > 0) n = n - 1;`

**Read**
6. What does this do? `xor eax, eax` / `ret`  *(return 0)*
7. What high-level operation is `shl eax, 2`? *(multiply eax by 4)*

**Reasoning**
8. Why does the compiler emit `add rax, rax` instead of a multiply for `x * 2`?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write pseudo-assembly for `d = (a + b) * (a - b)` using mov/add/sub/imul.
2. Translate `if (x < 10) x++;` into cmp + conditional jump + inc.
3. Translate a countdown loop `for(i=5; i>0; i--) print(i);` into assembly with a backward jump.
4. Identify the ALU op and flags involved in `cmp rax, rbx` (Module 4 lesson 02).

---

# 13. Programming Exercises

**1 — See your code's assembly (C) and bytecode (Python):**
```bash
# C: write add.c with `int add(int a,int b){return a+b;}` then:
gcc -O2 -S add.c -o add.s   # open add.s and read the 3-4 instructions
```
```python
import dis
def add(a, b): return a + b
dis.dis(add)   # compare Python's bytecode to C's assembly
```

**2 — Hand-assemble into an emulator (extend Module 5 lesson 01's simulator):**
```python
def run(asm):
    regs = {"rax":0,"rbx":0,"rcx":0}; pc = 0; flags = {"Z":False}
    labels = {name: i for i, (op,*a) in enumerate(asm) if op == "label" for name in [a[0]]}
    while pc < len(asm):
        op, *args = asm[pc]
        if op == "mov":  regs[args[0]] = args[1] if isinstance(args[1], int) else regs[args[1]]
        elif op == "add": regs[args[0]] += regs[args[1]]
        elif op == "cmp": flags["Z"] = (regs[args[0]] == args[1])
        elif op == "je":  
            if flags["Z"]: pc = labels[args[0]]; continue
        elif op == "print": print(regs[args[0]])
        pc += 1
run([("mov","rax",7),("mov","rbx",3),("add","rax","rbx"),("print","rax")])  # 10
```

**3 — Translate a small function to pseudo-assembly by hand, then verify on godbolt.**

---

# 14. Debugging Exercises (conceptual)

**1 — Expecting portable assembly:**
```
# ❌ compiling x86 assembly and running it on an ARM Mac (M1/M2) → won't work
# ✅ assembly is per-ISA; recompile from source for the target, or use portable high-level code
```

**2 — Misreading `cmp` as producing a value:**
```asm
   cmp rax, rbx      ; ❌ thinking rax now holds rax-rbx — it does NOT
   mov rcx, rax      ; rax is unchanged; cmp only set FLAGS
   ; ✅ use `sub` if you actually want the difference stored
```

**3 — Assuming 1 line = 1 instruction when profiling:**
```
# ❌ counting C source lines to estimate instruction count
# ✅ inspect the actual assembly (godbolt/objdump); optimizer changes the count drastically
```

---

# 15. Summary

- **Assembly** is human-readable machine code — one mnemonic per (roughly one) machine instruction, translated by an **assembler**. It's **per-ISA** (x86/ARM/RISC-V differ).
- Instructions operate mostly on **registers** (fast flip-flop storage, Module 4 lesson 03), with a small vocabulary: **mov, add/sub, and/or/xor/shl, cmp, jumps, call/ret, push/pop**.
- High-level constructs map directly: **`if` = cmp + conditional jump**, **loop = backward jump**, **`x*2` = `shl`/`add`** — each mnemonic commands the ALU (Module 4 lesson 02) and control FSM (Module 4 lesson 03).
- **`cmp` sets flags** and discards the result; conditional jumps read those flags. **Reading disassembly** (godbolt/objdump) reveals what your code truly does and why it's fast/slow (Modules 6–7, 11).
- **Python has bytecode** (its VM's assembly, Module 12); compiled C emits machine assembly. Both ultimately run as CPU instructions.

---

# 16. Key Takeaways

1. **Reading assembly is the skill** — it dissolves the last abstraction and shows exactly how your code drives the CPU.
2. **Every high-level construct is a few simple instructions**: if→branch, loop→backward jump, arithmetic→ALU ops (Module 4).
3. **Registers first, memory second** — register operations are fast; memory access is the slow part (Module 7).
4. **Compilers usually out-optimize hand assembly** — use assembly to *understand*, not routinely to write.
5. **Assembly is ISA-specific; bytecode is VM-specific** — but everything converges on instructions executed by fetch-decode-execute (Module 4 lesson 03).

---

# 17. Next Deep-Dive Connection

You can now read the instructions for straight-line code, `if`s, and loops. But the most important control-flow construct — **the function call** — needs a mechanism to remember where to return, pass arguments, and hold local variables. That mechanism is the **stack**, managed by `push`/`pop`/`call`/`ret` and the stack pointer (`rsp`).

Next: **[03 - The Stack, Calling Conventions & Function Calls](./03%20-%20The%20Stack%20and%20Function%20Calls.md)** — how function calls really work at the instruction level, stack frames, calling conventions, recursion and stack overflow, and the security surface (buffer overflows, Module 20) this creates.

---

## Answers to Section 11
- **Q3:** `mov rax, [x]` / `sub rax, [y]` / `mov [z], rax`.
- **Q4:** `mov rax,[a]` / `cmp rax,[b]` / `jne skip` / `mov [c],1` / `skip:`.
- **Q5:** `loop: cmp [n],0` / `jle done` / `dec [n]` / `jmp loop` / `done:`.
- **Q6:** returns 0 (zeroes eax, then returns — eax is the return register).
- **Q7:** multiply eax by 4 (shift left 2 = ×2² , Binary lesson 07).
- **Q8:** `add rax, rax` (rax+rax) is a single fast ALU add giving ×2, cheaper than invoking the multiplier (`imul`) — a strength reduction (Module 11).
