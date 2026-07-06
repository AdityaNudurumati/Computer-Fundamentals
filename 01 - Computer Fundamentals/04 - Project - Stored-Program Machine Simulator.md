# Project — Build a Stored-Program Machine Simulator

> **Hands-on project for Module 1 ([Computer Fundamentals](./01%20-%20What%20Is%20a%20Computer.md)).** You'll build a working simulator of a von Neumann computer — memory, registers, and the fetch-decode-execute cycle — turning lessons 01–03 into runnable code. Prerequisites: lessons 01 (von Neumann model), 02 (boot), 03 (buses/clock/cycle).

---

# 1. Project Overview

You'll build **TinyMachine** — a simulator of a simple stored-program computer in Python. It has **memory** (an array holding both instructions *and* data — the stored-program idea), a few **registers** (including a **program counter**), and a **fetch-decode-execute loop** that runs programs you write in a tiny machine language.

**Why this cements Module 1:** lesson 01 said a computer is a stored-program machine running fetch-decode-execute; lesson 03 traced instructions across the datapath. Here you *build that machine* and watch instructions and data coexist in one memory, the PC advance, and the loop execute — making the abstract concrete.

> **The payoff:** after this, "the CPU runs fetch-decode-execute over memory holding a stored program" won't be words — it'll be code you wrote and ran.

---

# 2. Learning Objectives

- Implement the **fetch-decode-execute cycle** as a real loop.
- Model **memory** holding both instructions and data (the stored-program concept).
- Use a **program counter** and **registers** as actual variables.
- See how a "program" is just **numbers/opcodes in memory** interpreted by the CPU.
- Observe that **the same bytes are instruction or data depending on how they're used** (Module 1's recurring theme).

---

# 3. Prerequisites

- Module 1 lessons 01–03 (von Neumann model, boot, buses/clock/cycle).
- Basic Python (lists, dicts, loops, functions).

---

# 4. What You'll Build (spec)

TinyMachine executes programs written as a list of instructions. The instruction set (a tiny ISA — previewing Module 5):
```
   LOAD  reg, addr    reg ← memory[addr]         (load data from memory into a register)
   STORE reg, addr    memory[addr] ← reg
   LOADI reg, value   reg ← value                (load an immediate constant)
   ADD   reg, reg2    reg ← reg + reg2
   SUB   reg, reg2    reg ← reg - reg2
   JMP   addr         PC ← addr                  (unconditional jump)
   JZ    reg, addr    if reg == 0: PC ← addr     (conditional jump — enables if/loops)
   PRINT reg          output reg's value
   HALT               stop the machine
```
State: `memory` (a list), `registers` (R0..R3), `pc` (program counter), `running` (bool).

**Milestone goals:** (1) run a program that adds two numbers and prints the result; (2) run a **loop** (using JZ/JMP) that counts down; (3) show instructions and data living in the *same* memory.

---

# 5. Architecture / Design

```
   ┌─────────────── TinyMachine ───────────────┐
   │  registers: R0 R1 R2 R3   pc   running     │
   │  memory: [ instrs... | data... ]  (ONE array — stored program, Module 1)
   └───────────────────┬────────────────────────┘
                       │ the loop:
   while running:
     instr = memory[pc]      # FETCH (pc = program counter, Module 1 l.03)
     pc += 1                 # advance
     decode + execute instr  # DECODE + EXECUTE (Module 1 l.01/l.03)
   → mirrors the hardware fetch-decode-execute cycle exactly, in software.
```

---

# 6. Step-by-Step Build

### Milestone 1 — The machine skeleton + fetch-decode-execute

```python
class TinyMachine:
    def __init__(self, memory):
        self.memory = list(memory)      # holds BOTH instructions and data (stored program!)
        self.reg = {"R0": 0, "R1": 0, "R2": 0, "R3": 0}
        self.pc = 0                     # program counter (Module 1 lesson 03)
        self.running = True

    def run(self):
        while self.running:
            instr = self.memory[self.pc]     # FETCH
            self.pc += 1                      # advance the PC
            self.execute(instr)               # DECODE + EXECUTE

    def execute(self, instr):
        op = instr[0]                         # DECODE the opcode
        if op == "LOADI": self.reg[instr[1]] = instr[2]
        elif op == "LOAD":  self.reg[instr[1]] = self.memory[instr[2]]
        elif op == "STORE": self.memory[instr[2]] = self.reg[instr[1]]
        elif op == "ADD":   self.reg[instr[1]] += self.reg[instr[2]]
        elif op == "SUB":   self.reg[instr[1]] -= self.reg[instr[2]]
        elif op == "JMP":   self.pc = instr[1]
        elif op == "JZ":
            if self.reg[instr[1]] == 0: self.pc = instr[2]
        elif op == "PRINT": print("OUTPUT:", self.reg[instr[1]])
        elif op == "HALT":  self.running = False
        else: raise ValueError(f"unknown opcode {op}")
```

### Milestone 2 — Run a program (add two numbers)

```python
# Program: R0 = 7; R1 = 3; R0 = R0 + R1; print R0; halt
program = [
    ("LOADI", "R0", 7),
    ("LOADI", "R1", 3),
    ("ADD",   "R0", "R1"),
    ("PRINT", "R0"),
    ("HALT",),
]
TinyMachine(program).run()      # OUTPUT: 10
```

### Milestone 3 — A loop (countdown) using JZ/JMP

```python
# Count down from 3 to 1, printing each — a loop is just a backward JMP (Module 5 preview)
countdown = [
    ("LOADI", "R0", 3),         # 0: R0 = 3 (counter)
    ("LOADI", "R1", 1),         # 1: R1 = 1 (the step)
    # loop:
    ("JZ", "R0", 7),            # 2: if R0 == 0 → jump to HALT (index 7)
    ("PRINT", "R0"),            # 3: print R0
    ("SUB", "R0", "R1"),        # 4: R0 = R0 - 1
    ("JMP", 2),                 # 5: jump back to the test (backward jump = the loop!)
    ("HALT",),                  # 6: (unreachable filler)
    ("HALT",),                  # 7: HALT
]
TinyMachine(countdown).run()    # OUTPUT: 3, 2, 1
```

### Milestone 4 — Instructions and data in the SAME memory (the stored-program point)

```python
# Store a data value in memory alongside instructions, LOAD it, use it.
prog = [
    ("LOAD",  "R0", 6),         # 0: R0 ← memory[6]  (data lives at index 6, below)
    ("LOADI", "R1", 100),       # 1: R1 = 100
    ("ADD",   "R0", "R1"),      # 2: R0 = R0 + 100
    ("PRINT", "R0"),            # 3: print
    ("HALT",),                  # 4
    ("HALT",),                  # 5 (filler)
    42,                         # 6: DATA (a plain number) — same array as the instructions!
]
TinyMachine(prog).run()         # OUTPUT: 142  (42 loaded from memory + 100)
# → memory[6] is DATA; memory[0..4] are INSTRUCTIONS — one memory, meaning from how they're USED.
```

---

# 7. Reference Implementation (complete, with a trace mode)

```python
class TinyMachine:
    def __init__(self, memory, trace=False):
        self.memory = list(memory)
        self.reg = {f"R{i}": 0 for i in range(4)}
        self.pc = 0
        self.running = True
        self.trace = trace

    def run(self):
        steps = 0
        while self.running:
            if self.pc >= len(self.memory):
                raise RuntimeError("PC ran off the end of memory")
            instr = self.memory[self.pc]
            if self.trace:
                print(f"pc={self.pc:2} fetch {instr}   regs={self.reg}")
            self.pc += 1
            self.execute(instr)
            steps += 1
            if steps > 100000: raise RuntimeError("too many steps (infinite loop?)")
        return self.reg

    def execute(self, instr):
        op, *args = instr
        if op == "LOADI": self.reg[args[0]] = args[1]
        elif op == "LOAD":  self.reg[args[0]] = self.memory[args[1]]
        elif op == "STORE": self.memory[args[1]] = self.reg[args[0]]
        elif op == "ADD":   self.reg[args[0]] += self.reg[args[1]]
        elif op == "SUB":   self.reg[args[0]] -= self.reg[args[1]]
        elif op == "JMP":   self.pc = args[0]
        elif op == "JZ":
            if self.reg[args[0]] == 0: self.pc = args[1]
        elif op == "PRINT": print("OUTPUT:", self.reg[args[0]])
        elif op == "HALT":  self.running = False
        else: raise ValueError(f"unknown opcode {op!r}")

if __name__ == "__main__":
    prog = [("LOADI","R0",7), ("LOADI","R1",3), ("ADD","R0","R1"), ("PRINT","R0"), ("HALT",)]
    TinyMachine(prog, trace=True).run()   # watch the fetch-decode-execute cycle step by step
```

---

# 8. Testing / Verification

```python
def test():
    # add
    m = TinyMachine([("LOADI","R0",7),("LOADI","R1",3),("ADD","R0","R1"),("HALT",)])
    assert m.run()["R0"] == 10
    # subtract
    m = TinyMachine([("LOADI","R0",10),("LOADI","R1",4),("SUB","R0","R1"),("HALT",)])
    assert m.run()["R0"] == 6
    # loop leaves counter at 0
    m = TinyMachine([("LOADI","R0",3),("LOADI","R1",1),
                     ("JZ","R0",6),("SUB","R0","R1"),("JMP",2),("HALT",),("HALT",)])
    assert m.run()["R0"] == 0
    # data-in-memory
    m = TinyMachine([("LOAD","R0",4),("LOADI","R1",100),("ADD","R0","R1"),("HALT",),42])
    assert m.run()["R0"] == 142
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Add more instructions:** MUL, DIV, compare-and-branch (JGT/JLT), a HALT that returns a value.
2. **Add a stack** (SP register + PUSH/POP + CALL/RET) — previews Module 5 lesson 03 (function calls/the stack).
3. **Write a tiny assembler:** parse text like `LOADI R0, 7` into your instruction tuples (previews Module 5 lesson 02 / Module 11).
4. **Add a clock counter** and print "cycles" — connect to Module 1 lesson 03's clock.
5. **Bounded memory + addressing modes** (indirect: `LOAD R0, [R1]`) — previews Module 5's addressing modes.

---

# 10. Common Pitfalls

- **PC off-by-one:** increment the PC *after* fetching, *before* executing (so JMP/JZ set the right target). A jump sets the PC to the *index* of the target instruction.
- **Infinite loops:** a wrong jump target loops forever — add a max-steps guard (as in the reference).
- **Jump target = index, not label:** compute indices carefully (the assembler stretch goal fixes this with labels).
- **Forgetting HALT:** without HALT the PC runs off the end — the reference raises a clear error.

---

# 11. What This Teaches (concept callbacks)

- **Stored-program concept (lesson 01):** instructions and data live in the *same* memory array (Milestone 4) — meaning comes from how the CPU *uses* each cell (the recurring theme).
- **Fetch-decode-execute (lessons 01, 03):** the `run` loop *is* the cycle; `pc` is the program counter; `execute` is decode+execute.
- **Registers vs memory (lesson 01/03):** fast named registers vs addressed memory — exactly the split you simulated.
- **Control flow (preview Module 5):** `if`/loops are just JZ/JMP editing the PC — you'll see this again in assembly (Module 5 lesson 02).

---

# 12. Next Project Connection

You built a machine that runs numbers as a program. But *where do those numbers come from, and how are they represented?* Everything in your machine — instructions, data — is ultimately **binary**. The next project builds the tools to work with that binary representation directly.

Next: **[Understanding Binary — Project: Number-Systems & Bitwise Toolkit](../02%20-%20Understanding%20Binary/08%20-%20Project%20-%20Number%20Systems%20and%20Bitwise%20Toolkit.md)** — build converters, two's-complement encoders, a float decoder, and bitwise operations from scratch, turning Binary lessons 01–07 into a working toolkit.

> **You built the machine (here); next you build the tools for the binary it runs on.** The projects climb the same ladder as the lessons — each one making a layer concrete by building it.
