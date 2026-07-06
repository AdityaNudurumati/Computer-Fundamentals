# Project — Build an Assembler + VM for a Custom ISA

> **Hands-on project for Module 5 ([Computer Architecture](./01%20-%20Computer%20Architecture.md)).** You'll design a small instruction set, write an **assembler** (human-readable text → machine instructions), and build a **CPU/VM** that executes it — including labels, jumps, and a **stack for function calls**. Prerequisites: Computer Architecture lessons 01–03, Module 1 project (TinyMachine), Module 4 project (ALU/registers).

---

# 1. Project Overview

You'll build **MiniCPU** — a complete little computer with its own **ISA** (instruction set architecture, lesson 01), an **assembler** that turns assembly text (with labels) into machine code (lesson 02), and a **VM** that runs it with registers, a program counter, an ALU, and a **call stack** for function calls (lesson 03).

**Why this cements Module 5:** the lessons covered the ISA as a contract (01), reading/writing assembly (02), and the stack behind function calls (03). Here you *design the ISA and build the whole toolchain* — assembler + CPU — so you see exactly how `text → machine code → execution` works, and how `if`/loops/calls map to branches and the stack.

> **The payoff:** you'll have a working assembly language *you designed*, an assembler, and a CPU that runs recursive functions — the complete architecture picture, built by hand. This extends Module 1's TinyMachine with real assembly, labels, and a stack.

---

# 2. Learning Objectives

- Design a small **ISA**: instruction formats, registers, addressing (lesson 01).
- Write an **assembler**: tokenize assembly text, resolve **labels** → addresses, emit machine code (lesson 02, Module 11).
- Build a **CPU/VM** with fetch-decode-execute, an **ALU**, and status flags (lessons 01–02, Module 4 project).
- Implement **control flow** (compare + conditional branch) and a **call stack** (CALL/RET, PUSH/POP) for functions (lesson 03).
- Run a **recursive** program and watch the stack grow/shrink (lesson 03).

---

# 3. Prerequisites

- Computer Architecture lessons 01 (ISA/datapath), 02 (assembly), 03 (stack/function calls).
- Module 1 project (TinyMachine) and Module 4 project (ALU/registers) — this builds on both.

---

# 4. What You'll Build (spec)

**The MiniCPU ISA** (register-based; R0–R7; a PC and SP):
```
   MOV   rd, imm        rd ← immediate
   LOAD  rd, [addr]     rd ← mem[addr]        STORE [addr], rs   mem[addr] ← rs
   ADD/SUB/MUL rd, rs   rd ← rd (op) rs       CMP rs1, rs2       set flags (rs1 - rs2)
   AND/OR/XOR  rd, rs   bitwise
   JMP   label          PC ← label            JZ/JNZ/JG/JL label conditional (read flags)
   PUSH  rs             stack push            POP  rd            stack pop
   CALL  label          push return addr; jump   RET             pop return addr; jump back
   PRINT rs             output                HALT               stop
```
**Assembler:** parse text (with `label:` definitions and comments), two passes (collect labels, then emit), producing a list of machine instructions.
**Milestones:** (1) assemble+run add-and-print; (2) a loop; (3) an `if`; (4) a **function call**; (5) **recursion** (factorial) using the stack.

---

# 5. Architecture / Design

```
   assembly text ("MOV R0, 5\n loop: ... JMP loop")
        │  ASSEMBLER (lesson 02 / Module 11):
        │   pass 1: record each label → instruction index
        │   pass 2: parse each line → (opcode, args), resolving label refs → indices
        ▼
   machine code (list of instructions)
        │  VM / CPU (lessons 01-03):
        │   registers R0-R7, PC, SP, flags ; memory ; a stack region
        │   loop: fetch mem[PC] → decode → execute (ALU for math, PC for jumps, SP for stack)
        ▼
   output + final state
   → text → machine code (assembler) → execution (CPU): the full architecture toolchain.
```

---

# 6. Step-by-Step Build

### Milestone 1 — The assembler (text → instructions, with labels — lesson 02)

```python
def assemble(source):
    lines = []
    for raw in source.splitlines():
        line = raw.split(";")[0].strip()        # strip comments (after ';') and whitespace
        if line: lines.append(line)
    # PASS 1: map labels → instruction index (labels don't emit instructions)
    labels, idx = {}, 0
    cleaned = []
    for line in lines:
        if line.endswith(":"):
            labels[line[:-1]] = idx             # label: points to the NEXT instruction's index
        else:
            cleaned.append(line); idx += 1
    # PASS 2: parse each instruction, resolving label references to indices
    program = []
    for line in cleaned:
        parts = line.replace(",", " ").split()
        op, args = parts[0].upper(), parts[1:]
        args = [labels[a] if a in labels else parse_arg(a) for a in args]
        program.append((op, *args))
    return program

def parse_arg(a):
    if a.startswith("[") and a.endswith("]"): return ("mem", int(a[1:-1]))  # [addr]
    if a.upper().startswith("R"): return a.upper()                          # register
    return int(a)                                                            # immediate/int
```

### Milestone 2 — The CPU/VM (fetch-decode-execute + ALU + flags — lessons 01–02)

```python
class MiniCPU:
    def __init__(self, program, mem_size=256, trace=False):
        self.prog = program
        self.reg = {f"R{i}": 0 for i in range(8)}
        self.mem = [0] * mem_size
        self.pc = 0
        self.sp = mem_size - 1          # stack grows DOWN from the top (lesson 03)
        self.flags = {"Z": 0, "N": 0}   # zero, negative (set by CMP)
        self.running = True
        self.trace = trace

    def val(self, a):                    # resolve an operand to a value
        if isinstance(a, str): return self.reg[a]           # register
        if isinstance(a, tuple): return self.mem[a[1]]      # [addr]
        return a                                             # immediate

    def run(self):
        while self.running:
            op, *args = self.prog[self.pc]
            if self.trace: print(f"pc={self.pc:2} {op} {args}  regs={self.reg} sp={self.sp}")
            self.pc += 1
            self.execute(op, args)
        return self.reg

    def execute(self, op, args):
        R = self.reg
        if op == "MOV":   R[args[0]] = self.val(args[1])
        elif op == "LOAD":  R[args[0]] = self.mem[args[1][1]]
        elif op == "STORE": self.mem[args[0][1]] = self.val(args[1])
        elif op == "ADD":   R[args[0]] += self.val(args[1])
        elif op == "SUB":   R[args[0]] -= self.val(args[1])
        elif op == "MUL":   R[args[0]] *= self.val(args[1])
        elif op in ("AND","OR","XOR"):
            x, y = R[args[0]], self.val(args[1])
            R[args[0]] = {"AND":x&y,"OR":x|y,"XOR":x^y}[op]
        elif op == "CMP":                                    # set flags = compare (subtract — lesson 02)
            diff = self.val(args[0]) - self.val(args[1])
            self.flags["Z"] = 1 if diff == 0 else 0
            self.flags["N"] = 1 if diff < 0 else 0
        elif op == "JMP":  self.pc = args[0]
        elif op == "JZ":   self.pc = args[0] if self.flags["Z"] else self.pc
        elif op == "JNZ":  self.pc = args[0] if not self.flags["Z"] else self.pc
        elif op == "JG":   self.pc = args[0] if (not self.flags["Z"] and not self.flags["N"]) else self.pc
        elif op == "JL":   self.pc = args[0] if self.flags["N"] else self.pc
        elif op == "PUSH": self.mem[self.sp] = self.val(args[0]); self.sp -= 1   # push (lesson 03)
        elif op == "POP":  self.sp += 1; R[args[0]] = self.mem[self.sp]          # pop
        elif op == "CALL": self.mem[self.sp] = self.pc; self.sp -= 1; self.pc = args[0]  # push return addr, jump
        elif op == "RET":  self.sp += 1; self.pc = self.mem[self.sp]             # pop return addr, jump back
        elif op == "PRINT": print("OUTPUT:", self.val(args[0]))
        elif op == "HALT":  self.running = False
        else: raise ValueError(f"unknown op {op}")
```

### Milestone 3 — Run programs: add, loop, if

```python
add = """
    MOV R0, 7
    MOV R1, 3
    ADD R0, R1
    PRINT R0        ; 10
    HALT
"""
MiniCPU(assemble(add)).run()

loop = """
    MOV R0, 3       ; counter
loop:
    CMP R0, 0
    JZ  end
    PRINT R0
    SUB R0, 1
    JMP loop        ; backward jump = the loop (lesson 02)
end:
    HALT
"""
MiniCPU(assemble(loop)).run()   # 3, 2, 1
```

### Milestone 4 — Function calls (CALL/RET + the stack, lesson 03)

```python
funcs = """
    MOV R0, 5
    CALL square     ; call square(R0) — pushes return addr, jumps
    PRINT R0        ; 25 (result left in R0)
    HALT
square:             ; R0 = R0 * R0
    MOV R1, R0
    MUL R0, R1
    RET             ; pop return addr, jump back (lesson 03)
"""
MiniCPU(assemble(funcs)).run()   # 25
```

### Milestone 5 — Recursion: factorial (watch the stack grow/shrink, lesson 03)

```python
fact = """
    MOV R0, 5
    CALL fact       ; R0 = fact(5)
    PRINT R0        ; 120
    HALT
fact:               ; fact(n in R0) → R0
    CMP R0, 1
    JG  recurse
    MOV R0, 1       ; base case: fact(<=1) = 1
    RET
recurse:
    PUSH R0         ; save n on the stack (lesson 03)
    SUB R0, 1       ; n-1
    CALL fact       ; R0 = fact(n-1)   ← each call pushes its own frame
    POP R1          ; restore n into R1
    MUL R0, R1      ; R0 = n * fact(n-1)
    RET
"""
MiniCPU(assemble(fact)).run()   # 120  — recursion works because each call gets its own stack frame
```

---

# 7. Reference Implementation

Combine Milestones 1–2 into `minicpu.py` (assembler + `MiniCPU` class), then run any of the Milestone 3–5 programs. Enable `trace=True` to watch fetch-decode-execute, the PC jumping on branches, and the SP moving on CALL/RET/PUSH/POP — the datapath and stack in action.

```python
if __name__ == "__main__":
    program = assemble(fact)          # the recursive factorial from Milestone 5
    MiniCPU(program, trace=True).run()  # observe the stack grow (CALLs) then unwind (RETs)
```

---

# 8. Testing / Verification

```python
def run_prog(src):
    return MiniCPU(assemble(src)).run()

def test():
    assert run_prog("MOV R0,7\nADD R0,3\nHALT")["R0"] == 10
    assert run_prog("MOV R0,10\nSUB R0,4\nHALT")["R0"] == 6
    # loop leaves counter at 0
    assert run_prog("MOV R0,3\nl:\nCMP R0,0\nJZ e\nSUB R0,1\nJMP l\ne:\nHALT")["R0"] == 0
    # function call: square(5) = 25
    assert run_prog("MOV R0,5\nCALL sq\nHALT\nsq:\nMOV R1,R0\nMUL R0,R1\nRET")["R0"] == 25
    # recursion: fact(5) = 120
    fact_src = "MOV R0,5\nCALL f\nHALT\nf:\nCMP R0,1\nJG r\nMOV R0,1\nRET\nr:\nPUSH R0\nSUB R0,1\nCALL f\nPOP R1\nMUL R0,R1\nRET"
    assert run_prog(fact_src)["R0"] == 120
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Encode to real machine code:** pack each instruction into integer bytes (opcode + operand fields, lesson 01) and have the VM decode from the byte array — true machine code, not tuples.
2. **Addressing modes** (lesson 01): add indirect `[R1]` and indexed `[R1+R2]` addressing (pointers/arrays).
3. **Disassembler:** turn machine code back into assembly text (the reverse of the assembler, lesson 02).
4. **Stack-overflow detection:** error when SP collides with the program/heap (recursion too deep — lesson 03).
5. **Use your Module 4 ALU:** replace Python `+`/`-` with your gate-built `alu()` so arithmetic runs through your logic simulator — connect the two projects.
6. **Calling convention:** pass args in registers/stack and document it (lesson 03's ABI idea).

---

# 10. Common Pitfalls

- **Label resolution (two passes):** you can't resolve a label used *before* it's defined in one pass — collect all labels first (pass 1), then emit (pass 2). Labels point to the *next* instruction's index.
- **PC increment vs jumps:** increment PC after fetch; jumps set the PC to the target *index*. A conditional jump that "does nothing" must leave PC as-is (already incremented).
- **Stack direction:** the stack grows *down* (SP decreases on push); CALL pushes the return address (the already-incremented PC), RET pops it (lesson 03). Get the push/pop order right or returns go wrong.
- **CMP sets flags, doesn't store:** conditional jumps read the flags CMP set — CMP itself changes no register (lesson 02).
- **Recursion needs saved state:** save `n` on the stack *before* the recursive CALL and restore it after (Milestone 5) — else the child call clobbers the parent's `n` (lesson 03).

---

# 11. What This Teaches (concept callbacks)

- **ISA as a contract (lesson 01):** you *designed* the instruction set the assembler and CPU agree on — the hardware/software contract, concretely.
- **Assembly ↔ machine code (lesson 02, Module 11):** the assembler is a mini-compiler (lex + resolve labels + emit); `if`/loops become CMP + conditional jumps; you saw text become executable instructions.
- **The stack & function calls (lesson 03):** CALL/RET push/pop return addresses; recursion works because each call gets its own frame — you watched the SP grow and unwind.
- **Fetch-decode-execute + ALU (lessons 01–02, Module 4 project):** the VM loop is the cycle; arithmetic goes through the ALU (optionally your gate-built one from the Module 4 project).

---

# 12. Next Project Connection

Your MiniCPU runs one instruction fully before the next. But real CPUs **overlap** instructions (pipelining), **predict branches**, and are slowed by **cache misses** (Module 6). The next project makes those effects measurable — you'll simulate a pipeline and *benchmark* how branch predictability and memory access patterns change performance.

Next: **[CPU Internals — Project: Pipeline, Branch Predictor & Cache-Effect Benchmark](../06%20-%20CPU%20Internals/04%20-%20Project%20-%20Pipeline%20and%20Cache%20Benchmark.md)** — simulate pipelining with hazards, a branch predictor, and measure the real "sorted array is faster" cache/branch effects on your machine.

> **You built a CPU that runs instructions one-at-a-time (here); next you explore why real CPUs are fast — and where they stall.** The projects follow the hardware layer from architecture into microarchitecture.
