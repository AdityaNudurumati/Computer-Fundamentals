# Computer Architecture — How a Processor Runs a Program

> **Module 5 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Digital Logic](../04%20-%20Digital%20Logic/) (gates, adders, registers), [Understanding Binary](../02%20-%20Understanding%20Binary/) (lesson 07's fetch-decode-execute). Now we wire the pieces into a machine and define the **instructions** it runs.

---

# 1. Definition

### What is computer architecture?

**Computer architecture** is the design of the interface between hardware and software — specifically, the **Instruction Set Architecture (ISA)**: the complete set of instructions a CPU understands, its registers, and how it accesses memory.

> **New word — "ISA (Instruction Set Architecture):** The ISA is the **contract** between hardware and software. It defines *what* instructions exist (add, load, jump…), how they're encoded in bits, what registers are available, and how memory is addressed — *without* saying *how* the hardware implements them. x86-64, ARM, and RISC-V are ISAs.

> **New word — "microarchitecture":** The *implementation* of an ISA — the actual circuits, pipelines, and caches. Two chips can share an ISA (run the same programs) but have wildly different microarchitectures (Module 6).

### Why does computer architecture exist? Why the ISA "contract"?

Because software and hardware are built by different people, at different times, and must work together. If every new CPU needed entirely new software, progress would be impossible. The **ISA is a stable promise**: "write your program to *these* instructions, and any CPU implementing this ISA will run it." That's why a Windows program from years ago still runs on a brand-new Intel chip — same x86 ISA contract, newer microarchitecture underneath.

> **Why a Software Engineer needs this:** This module explains *how your code actually executes*, why compilers target specific instructions, why the stack matters, and where performance intuition begins. Every high-level line you write becomes these instructions.

---

# 2. Real-world Analogy

### The "restaurant order ticket" analogy

The **ISA is like a restaurant's menu of order codes**. The kitchen (CPU) understands a fixed set of coded instructions ("Dish #12, extra sauce"). The waiter (compiler) translates a customer's plain-English request ("something spicy with chicken") into those exact codes. The kitchen doesn't need to understand English — only its fixed menu. **A new, faster kitchen can open using the same menu**, so customers' orders still work. Menu = ISA; kitchen = microarchitecture; waiter = compiler.

### The "assembly line worker with a clipboard" analogy

The CPU is a worker who repeatedly: reads the next line on a clipboard (**fetch** the instruction), understands what it says (**decode**), does it (**execute**), then moves the clipboard's marker to the next line (**advance the program counter**). The clipboard is the program in memory; the marker is the **program counter**. Simple, relentless, billions of times a second.

---

# 3. Internal Working

### The datapath — how bits physically flow

The **datapath** is the network of components (built from Module 4's gates) that data travels through:

```
   ┌──────────────────────── CPU ────────────────────────────┐
   │                                                          │
   │   ┌───────────────┐        ┌──────────┐                 │
   │   │  REGISTERS    │───────▶│   ALU    │──┐              │
   │   │ (R0..Rn, PC,  │───────▶│ (add/sub │  │ result       │
   │   │  IR, SP...)   │◀───────│  and/or) │◀─┘              │
   │   └───────▲───────┘        └──────────┘                 │
   │           │                                              │
   │   ┌───────┴────────┐   CONTROL UNIT decodes the          │
   │   │  Instruction   │──▶ instruction and sets signals      │
   │   │  Register (IR) │    that steer this whole datapath.   │
   │   └────────────────┘                                     │
   └───────────┬──────────────────────────────────────────────┘
               │ address bus / data bus
        ┌──────▼───────┐
        │    MEMORY    │  (instructions + data, Module 1's stored program)
        └──────────────┘
```

- **Registers:** the CPU's tiny, instant storage (flip-flops from Module 4). Special ones:
  - **PC (Program Counter):** address of the *next* instruction.
  - **IR (Instruction Register):** holds the instruction currently being decoded.
  - **SP (Stack Pointer):** top of the call stack (for function calls).
  - General-purpose registers (R0…Rn) hold operands and results.
- **ALU:** does arithmetic/logic (Module 4's adder + logic gates).
- **Control Unit:** decodes the instruction's opcode and generates the control signals that route data through the datapath (which register feeds the ALU, what operation, where the result goes).

### How the control unit "understands" an instruction

An instruction is just bits. The **opcode** field (some of those bits) feeds into a **decoder** (Module 4) that activates the right control lines. For example, opcode `0010` might switch the ALU to "add" and route registers R1, R2 into it. **This is how meaning is imposed on instruction bits — the decoder circuit is the codebook.** (The recurring theme: bits are neutral; the decoder gives them meaning.)

---

# 4. Step-by-Step Explanation

### Step 1 — Anatomy of a machine instruction

An instruction packs an **opcode** (what to do) + **operands** (what to do it to) into a fixed number of bits:
```
   Example 32-bit instruction format (simplified):
   ┌────────┬────────┬────────┬──────────────┐
   │ opcode │  reg A │  reg B │  reg dest / immediate │
   │ 6 bits │ 5 bits │ 5 bits │   16 bits            │
   └────────┴────────┴────────┴──────────────┘
   e.g.  ADD R3, R1, R2   →   "R3 = R1 + R2"
```

### Step 2 — Instruction categories (the CPU's whole vocabulary)

Nearly every ISA has just a few families:
```
   1. Data movement:  LOAD  (memory → register), STORE (register → memory), MOV
   2. Arithmetic:     ADD, SUB, MUL, DIV
   3. Logic:          AND, OR, XOR, NOT, shifts (Module 4 gates!)
   4. Control flow:   JMP (jump), BEQ (branch if equal), CALL, RET
   5. Comparison:     CMP (sets flags: zero, carry, sign, overflow)
```
> That's essentially it. Your entire program — every app, every game — is built from this tiny vocabulary, repeated billions of times.

### Step 3 — Addressing modes (how instructions find their data)

> **New word — "addressing mode":** the *way* an instruction specifies where its operand is.
```
   Immediate:   ADD R1, #5        operand is a constant baked in (5)
   Register:    ADD R1, R2        operand is in a register
   Direct:      LOAD R1, [0x2000] operand is at a fixed memory address
   Indirect:    LOAD R1, [R2]     R2 holds the address of the operand (a pointer!)
   Indexed:     LOAD R1, [R2+R3]  address = base + offset (arrays!)
```
> **Programming connection:** *indirect* addressing is exactly what a **pointer** (C) or **reference** (Python/Java) is at the hardware level. *Indexed* addressing is how `array[i]` is computed: base address + i×element_size.

### Step 4 — Fetch-decode-execute, now with the datapath

Revisiting the cycle from Binary lesson 07, now grounded in real registers:
```
   FETCH:   IR ← Memory[PC];  PC ← PC + instruction_size
   DECODE:  Control Unit reads IR's opcode → sets control signals;
            reads operand fields → selects registers
   EXECUTE: ALU computes (or memory is accessed); result written to register/memory
   (repeat)
```

### Step 5 — How control flow works (`if`, loops)

The CPU normally runs instructions in order (PC += size each time). **Branches change the PC:**
```
   CMP R1, R2        ; compare (subtract, set the Zero flag if equal)
   BEQ label         ; if Zero flag set, PC ← address of 'label' (jump!)
   ...               ; else fall through to next instruction
```
An `if` is a **compare + conditional branch**. A loop is a **branch backward**. That's all "control flow" is at the metal.

### Step 6 — How function calls work (the stack)

Calling a function must (a) remember where to return, and (b) pass arguments and make room for locals. The **stack** (a region of memory, tracked by the Stack Pointer) does this:
```
   CALL func   →  push return address onto stack; PC ← func's address
   (inside func: push saved registers + local variables onto the stack = a "stack frame")
   RET         →  pop return address off stack; PC ← that address
```
```
   Stack grows downward in memory:
   high addr │ ...caller's frame...  │
             │ return address        │ ← pushed by CALL
             │ arguments             │
             │ local variables       │ ← current frame (SP points near here)
   low addr  │ (free space)          │
```
> **This is why infinite recursion causes a "stack overflow"** — each call pushes a frame; too many frames run out of stack space. And it's the mechanism behind the buffer-overflow attacks you'll meet in Security (Module 20).

### Step 7 — RISC vs CISC (two design philosophies)

```
   CISC (e.g. x86):   many complex, variable-length instructions; one instruction
                      can do a lot (e.g. memory-to-memory add). Rich but complex hardware.
   RISC (e.g. ARM,    few simple, fixed-length instructions; load/store architecture
        RISC-V):      (only LOAD/STORE touch memory). Simpler hardware, easier to
                      pipeline (Module 6) → great for power efficiency (phones!).
```
> **Why it matters:** RISC's simplicity made deep pipelining easy, which is a big reason ARM dominates phones (efficiency) and now laptops/servers. x86 (CISC) actually *translates* its complex instructions into RISC-like "micro-ops" internally — the philosophies have converged.

---

# 5. Visual Diagrams

### One instruction, end to end (`x = a + b`)

```
  Source:   x = a + b;        (a@0x100, b@0x104, x@0x108)
     │  compiler translates to instructions:
     ▼
  LOAD  R1, [0x100]   FETCH→DECODE→EXECUTE:  R1 ← Memory[0x100]  (= a)
  LOAD  R2, [0x104]                          R2 ← Memory[0x104]  (= b)
  ADD   R3, R1, R2                           R3 ← R1 + R2  (ALU adder, Module 4)
  STORE [0x108], R3                          Memory[0x108] ← R3   (= x)
```

### The instruction encoding (bits → meaning via decoder)

```
   bits:   001000  00001  00010  00011...
           opcode   regA   regB   dest
             │
             ▼ (into the control unit's DECODER — Module 4)
        activates "ALU = ADD, read R1 & R2, write R3"
```

---

# 6. Examples

**Reading real disassembly** (what `int add(int a,int b){return a+b;}` compiles to, x86-ish):
```
   add:
     mov  eax, edi     ; eax ← first argument
     add  eax, esi     ; eax ← eax + second argument
     ret               ; return (pop address, jump back); result in eax
```
Try this yourself on [godbolt.org](https://godbolt.org) — type C and watch the assembly appear.

**Loop example (counting to 3):**
```
        mov  R1, #0          ; i = 0
   loop:
        cmp  R1, #3          ; compare i to 3
        beq  done            ; if equal, exit loop
        add  R1, R1, #1      ; i++
        jmp  loop            ; branch backward = the loop
   done:
```

**Addressing mode = array access:** `arr[i]` where arr@R2, i in R3, 4-byte ints → `LOAD R1, [R2 + R3*4]` (indexed addressing).

---

# 7. Programming Connection

### C — closest to the ISA; pointers ARE addressing modes
```c
int a = 5, b = 3;
int *p = &a;        // p holds a's ADDRESS -> indirect addressing at the metal
int x = a + b;      // compiles to LOAD, LOAD, ADD, STORE (see diagram above)
int arr[10];
arr[i] = 7;         // indexed addressing: base(arr) + i*sizeof(int)
```

### Python — the same instructions, buried under a VM
```python
import dis
def add(a, b):
    return a + b
dis.dis(add)
#   LOAD_FAST  a       ← Python BYTECODE (its own mini-ISA for the interpreter)
#   LOAD_FAST  b
#   BINARY_ADD
#   RETURN_VALUE
```
> **Deep connection:** Python compiles to **bytecode** — its *own* virtual instruction set run by the CPython VM (Module 12). That VM is itself a C program made of real machine instructions. So there are *two* fetch-decode-execute loops stacked: the VM's (software) and the CPU's (hardware). This is why Python is slower — every one bytecode op costs many machine instructions.

### JavaScript / Dart
JS (V8) and Dart also compile to bytecode/IR and then **JIT-compile hot code to real machine instructions** at runtime (Module 6/12) — which is why they can approach native speed for hot loops.

---

# 8. Memory Representation

A tiny program lives in memory as instruction bytes; the stack holds call frames:
```
   CODE (instructions):
   Address   Bytes (opcode+operands)   Meaning
   0x0400    ...                       LOAD R1, [0x1000]
   0x0404    ...                       LOAD R2, [0x1004]
   0x0408    ...                       ADD  R3, R1, R2
   0x040C    ...                       STORE [0x1008], R3

   DATA:
   0x1000    05 00 00 00               a = 5
   0x1004    03 00 00 00               b = 3
   0x1008    08 00 00 00               x = 8 (after execution)

   STACK (during a function call), grows downward:
   0x7FF0    [return address]          where to resume after RET
   0x7FE8    [saved registers/locals]  the current stack frame
```
> Instructions and data are both just bytes in the same memory (Module 1's stored-program idea). The PC pointing at `0x0400` is what makes those bytes "an instruction."

---

# 9. Common Misconceptions

**❌ "Assembly is one universal language."**
✅ Assembly is **per-ISA**. x86, ARM, and RISC-V assembly are different languages. Assembly is a thin human-readable layer over a *specific* machine's instructions.

**❌ "The CPU runs my C/Python directly."**
✅ The CPU runs **machine instructions**. C is *compiled* to them; Python is *compiled to bytecode* run by a VM (itself machine code). Source code never executes directly.

**❌ "More instructions per program = slower."**
✅ Not necessarily — RISC uses *more, simpler* instructions but runs them faster and pipelines them better than CISC's fewer complex ones. Total *time* matters, not instruction count.

**❌ "The stack is a data structure I import."**
✅ The **call stack** is a hardware-supported region of memory managed by the Stack Pointer, used automatically for every function call. (Distinct from the `stack` abstract data type, though same LIFO idea.)

**❌ "if/loops are special CPU features."**
✅ They're just **compare + conditional branch** (change the PC). There's no dedicated "if circuit."

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is an ISA? What is the program counter?
2. Name the main categories of machine instructions.
3. What is a register and why is it fast?

**Intermediate**
4. How does an `if` statement work at the instruction level?
5. What is an addressing mode? How does `array[i]` use one?
6. How does a function call use the stack? What causes a stack overflow?

**Advanced**
7. RISC vs CISC — differences and why ARM's approach suits phones.
8. Difference between ISA and microarchitecture? Give an example.
9. Trace `x = a + b` from source to instructions to datapath activity.
10. How does the control unit turn opcode bits into actions? (Decoder.)

---

# 11. Practice Questions

**Conceptual**
1. Why is the ISA called a "contract," and why does that enable decades of software compatibility?
2. Explain why Python is generally slower than C in terms of instruction layers.

**Numerical / Encoding**
3. If opcode is 6 bits, how many distinct instructions can the ISA encode? *(64)*
4. A 32-bit instruction with 6-bit opcode and three 5-bit registers leaves how many bits for an immediate? *(11)*

**Trace Prediction**
5. Given `mov R1,#0 / loop: cmp R1,#2 / beq end / add R1,R1,#1 / jmp loop / end:` — how many times does the loop body run? *(2)*

**Reasoning**
6. Why does deep recursion risk a crash, and how does the stack pointer relate?
7. Why can x86 stay compatible for decades yet keep getting faster?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Hand-translate `y = (a - b) + c` into LOAD/SUB/ADD/STORE instructions.
2. Write pseudo-assembly for `while (x > 0) x = x - 1;` using CMP + branch.
3. Draw the stack after calling `f()` which calls `g()` — show two frames and the return addresses.
4. Encode `ADD R3, R1, R2` into a 32-bit instruction using the format in Section 4.

---

# 13. Programming Exercises (Python)

**1 — Inspect real bytecode (your code's "instructions"):**
```python
import dis
def f(a, b):
    c = a + b
    if c > 10:
        return c
    return 0
dis.dis(f)   # read the LOAD_FAST / BINARY_ADD / COMPARE_OP / POP_JUMP... ops
```

**2 — Build a tiny CPU simulator (a real fetch-decode-execute machine):**
```python
def run(program):
    regs = [0]*4          # R0..R3
    pc = 0
    while pc < len(program):
        op, *args = program[pc]        # FETCH
        if op == "LOADI":  regs[args[0]] = args[1]           # DECODE+EXECUTE
        elif op == "ADD":  regs[args[0]] = regs[args[1]] + regs[args[2]]
        elif op == "CMP":  regs[3] = (regs[args[0]] == args[1])  # R3 = zero flag
        elif op == "BEQ":
            if regs[3]: pc = args[0]; continue                # branch changes PC
        elif op == "PRINT": print(regs[args[0]])
        pc += 1                                                # advance PC
    return regs

run([("LOADI",0,7), ("LOADI",1,3), ("ADD",2,0,1), ("PRINT",2)])  # -> 10
```
You built a working ISA + interpreter — the software mirror of the hardware datapath.

**3 — Simulate a stack for function calls:**
```python
stack = []
def call(return_addr): stack.append(return_addr)   # CALL pushes
def ret():             return stack.pop()           # RET pops
call(0x100); call(0x200)
print(ret(), ret())    # 0x200 0x100  (LIFO — last call returns first)
```

---

# 14. Debugging Exercises

**1 — Stack overflow from unbounded recursion:**
```python
def f(n): return f(n+1)    # ❌ no base case → pushes frames forever → RecursionError
# Fix: add a terminating condition so RET eventually pops frames.
```

**2 — Assuming instruction count == speed:**
> "My RISC build has more instructions than the CISC one, so it must be slower."
✅ Wrong metric. Pipelining and clock speed (Module 6) mean more-but-simpler instructions often finish sooner. Measure *time*, not instruction count.

**3 — Confusing a pointer's address with its value (indirect addressing):**
```c
int a = 5;
int *p = &a;
printf("%d", p);    // ❌ prints the ADDRESS (garbage-looking number)
printf("%d", *p);   // ✅ dereference → 5 (the value at that address)
```
Maps directly to *direct* vs *indirect* addressing modes.

---

# 15. Summary

- **Computer architecture = the ISA**, the stable hardware/software contract (what instructions exist, registers, memory access). **Microarchitecture** is how it's implemented.
- The **datapath** wires registers + ALU + control unit (all from Module 4's gates); the **control unit decodes** opcodes via a decoder to steer data.
- Instructions come in a few families: **data movement, arithmetic, logic, control flow, comparison**. Your whole program is built from these.
- **Addressing modes** (immediate/register/direct/indirect/indexed) determine where operands live — *indirect = pointers*, *indexed = array access*.
- **Control flow** (`if`, loops) = **compare + conditional branch** (changing the PC). **Function calls** use the **stack** (Stack Pointer + frames); runaway calls cause **stack overflow**.
- **RISC vs CISC**: simple/many vs complex/few instructions; RISC's simplicity enabled pipelining and power efficiency (ARM).
- Source code never runs directly — it's compiled to machine instructions (C) or bytecode on a VM (Python), which is itself machine code.

---

# 16. Key Takeaways

1. **The ISA is a contract** — the reason software and hardware can evolve independently yet stay compatible.
2. **Every high-level construct maps to simple instructions:** `if`→branch, `array[i]`→indexed addressing, function call→stack push/pop.
3. **The stack is hardware-managed and finite** — the basis of recursion limits and a key security surface.
4. **Instruction count ≠ speed;** implementation (Module 6) dominates.
5. You've assembled the pieces into a working processor model — the software `run()` simulator *is* the hardware datapath in miniature.

---

# 17. Next Topic Connection

You now understand the *logical* machine: instructions, the datapath, the cycle. But a real CPU doesn't run one instruction fully before starting the next — that would waste most of the hardware. Modern CPUs overlap instructions, predict branches, and reorder work to run *far* faster.

Next: **Module 6 — [CPU Internals](../06%20-%20CPU%20Internals/)** — **pipelining, hazards, superscalar/out-of-order execution, branch prediction, and SIMD.** This is where "why is my loop slow?" and famous issues like Spectre/Meltdown get explained — and where the performance intuition that top companies test really lives.

> **The through-line:** gates (Module 4) → **the wired-up processor (here)** → making it fast (CPU Internals) → feeding it data fast enough (Memory Hierarchy). 🏎️

---

## Answers to Section 11
- **Q3:** 2⁶ = 64 instructions.
- **Q4:** 32 − 6 − (3×5) = 11 bits.
- **Q5:** 2 times (i=0→run→1, i=1→run→2, then cmp equal → exit).
- **Q6:** Each call pushes a stack frame + return address; unbounded depth exhausts stack memory → overflow crash.
- **Q7:** The x86 **ISA** stays fixed (compatibility) while the **microarchitecture** underneath is redesigned each generation (faster, more parallel).
