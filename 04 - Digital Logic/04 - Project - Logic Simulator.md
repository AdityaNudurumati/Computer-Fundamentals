# Project — Build a Logic Simulator (Gates → ALU → Flip-Flop)

> **Hands-on project for Module 4 ([Digital Logic](./01%20-%20Digital%20Logic.md)).** You'll build a digital-logic simulator from the ground up: logic gates → half/full adder → an N-bit ALU → a flip-flop and register — the hardware that performs the arithmetic your Binary toolkit did in software. Prerequisites: Digital Logic lessons 01–03, Binary lessons 03 & 07.

---

# 1. Project Overview

You'll build **logisim-lite** in Python: start with the fundamental **logic gates**, prove **NAND is universal** by building the others from it, chain gates into a **half adder → full adder → N-bit ripple-carry adder → ALU** (with status flags), and finally add **sequential logic** (a D flip-flop → an N-bit register). By the end you'll have assembled — from booleans — the core components of a CPU.

**Why this cements Module 4:** the lessons said everything reduces to gates (01), the ALU computes by combining them (02), and registers remember via clocked feedback (03). Here you *build that stack yourself* and watch `1 + 1 = 10` emerge from XOR + AND, and a register hold a value across clock ticks.

> **The payoff:** you'll have literally built the ALU and register that the CPU (Modules 5–6) is made of — the transistor-to-processor story, in runnable code.

---

# 2. Learning Objectives

- Implement the fundamental **gates** and prove **NAND universality** (lesson 01).
- Build a **half adder / full adder** and see arithmetic emerge from logic (lesson 01/02, Binary 03).
- Chain full adders into an **N-bit ripple-carry adder** and an **ALU** with op-select + **status flags** (lesson 02).
- Implement **subtraction via two's complement** reusing the adder (lesson 02, Binary 03).
- Build a **D flip-flop** and an **N-bit register** — sequential memory via clocked update (lesson 03).

---

# 3. Prerequisites

- Digital Logic lessons 01 (gates, adders, MUX, flip-flops), 02 (ALU), 03 (sequential logic).
- Binary lessons 03 (two's complement/overflow) & 07 (bitwise).

---

# 4. What You'll Build (spec)

```
   GATES:        AND, OR, NOT, NAND, NOR, XOR (bits are 0/1)
   UNIVERSALITY: build NOT/AND/OR/XOR from NAND alone (prove it)
   ADDERS:       half_adder(a,b)→(sum,carry) ; full_adder(a,b,cin)→(sum,cout)
   N-BIT ADDER:  ripple-carry over bit lists → (result_bits, carry_out)
   ALU:          alu(a, b, op) for ADD/SUB/AND/OR/XOR/SHL → (result, flags)
                 flags: Z(zero), N(sign), C(carry), V(signed overflow)  (Binary 03)
   SEQUENTIAL:   DFlipFlop (clocked 1-bit memory) ; Register (n flip-flops)
```

---

# 5. Architecture / Design

```
   booleans (0/1)
      │ combine
      ▼
   GATES (AND/OR/NOT/XOR...) ──[NAND is universal]──▶ all built from NAND (lesson 01)
      │ combine
      ▼
   HALF ADDER (XOR=sum, AND=carry) → FULL ADDER (3 bits) → N-BIT RIPPLE ADDER (lesson 01)
      │ add op-select + invert-B + flags
      ▼
   ALU (add/sub/and/or/xor/shl + Z/N/C/V flags)  (lesson 02, Binary 03)
      │  (separate: sequential logic)
      ▼
   D FLIP-FLOP (clocked 1-bit memory) → REGISTER (n flip-flops)  (lesson 03)
   → combinational (gates/ALU) computes; sequential (flip-flops) remembers = the CPU's core.
```

---

# 6. Step-by-Step Build

### Milestone 1 — The gates (and NAND universality, lesson 01)

```python
def AND(a, b):  return 1 if (a and b) else 0
def OR(a, b):   return 1 if (a or b) else 0
def NOT(a):     return 1 - a
def NAND(a, b): return NOT(AND(a, b))
def NOR(a, b):  return NOT(OR(a, b))
def XOR(a, b):  return AND(OR(a, b), NAND(a, b))   # 1 iff inputs differ

# Prove NAND is universal — build everything from NAND alone (lesson 01):
def NOT_n(a):     return NAND(a, a)
def AND_n(a, b):  return NOT_n(NAND(a, b))
def OR_n(a, b):   return NAND(NOT_n(a), NOT_n(b))          # De Morgan (lesson 01)
def XOR_n(a, b):  c = NAND(a, b); return NAND(NAND(a, c), NAND(b, c))
```

### Milestone 2 — Half adder and full adder (lesson 01, Binary 03)

```python
def half_adder(a, b):
    return (XOR(a, b), AND(a, b))          # (sum, carry) — arithmetic from logic!

def full_adder(a, b, cin):
    s1, c1 = half_adder(a, b)
    s2, c2 = half_adder(s1, cin)
    return (s2, OR(c1, c2))                 # (sum, carry_out)

# full_adder(1,1,1) → (1,1)  → 1+1+1 = "11" = 3 ✓
```

### Milestone 3 — N-bit ripple-carry adder (lesson 01)

```python
def add_n(a_bits, b_bits, carry_in=0):     # bit lists, LSB-first (index 0 = least significant)
    assert len(a_bits) == len(b_bits)
    out, carry = [], carry_in
    for a, b in zip(a_bits, b_bits):
        s, carry = full_adder(a, b, carry)  # carry ripples left (lesson 01)
        out.append(s)
    return out, carry                        # (result bits LSB-first, final carry-out)

# helpers to convert ints ↔ bit lists (LSB-first), fixed width
def to_bits(n, width=8): return [(n >> i) & 1 for i in range(width)]
def from_bits(bits):     return sum(b << i for i, b in enumerate(bits))
```

### Milestone 4 — The ALU with op-select + flags (lesson 02, Binary 03)

```python
def alu(a, b, op, width=8):
    a_bits, b_bits = to_bits(a, width), to_bits(b, width)
    if op == "SUB":                                    # A - B = A + (NOT B) + 1 (two's complement!)
        b_bits = [NOT(x) for x in b_bits]              # invert B (a row of NOT gates)
        result_bits, carry = add_n(a_bits, b_bits, carry_in=1)   # +1 via carry-in
    elif op == "ADD":
        result_bits, carry = add_n(a_bits, b_bits, carry_in=0)
    elif op == "AND": result_bits, carry = [AND(x,y) for x,y in zip(a_bits,b_bits)], 0
    elif op == "OR":  result_bits, carry = [OR(x,y)  for x,y in zip(a_bits,b_bits)], 0
    elif op == "XOR": result_bits, carry = [XOR(x,y) for x,y in zip(a_bits,b_bits)], 0
    elif op == "SHL": result_bits, carry = [0] + a_bits[:-1], a_bits[-1]   # shift left (Binary 07)
    else: raise ValueError(op)
    result = from_bits(result_bits)
    flags = {
        "Z": 1 if result == 0 else 0,                  # zero flag
        "N": result_bits[-1],                          # sign flag (top bit, Binary 03)
        "C": carry,                                    # carry-out (unsigned overflow)
        "V": overflow_flag(a_bits, b_bits, result_bits, op),  # signed overflow (below)
    }
    return result, flags

def overflow_flag(a, b, r, op):
    # signed overflow: inputs same sign but result differs (for ADD/SUB) — Binary 03
    if op not in ("ADD", "SUB"): return 0
    return 1 if (a[-1] == b[-1] and r[-1] != a[-1]) else 0
```

### Milestone 5 — Sequential logic: D flip-flop and register (lesson 03)

```python
class DFlipFlop:
    def __init__(self): self.q = 0
    def clock_edge(self, d): self.q = d        # capture D on the clock edge, then HOLD it (lesson 03)

class Register:
    def __init__(self, width=8): self.ffs = [DFlipFlop() for _ in range(width)]
    def load(self, value):                      # on a clock edge, load all bits at once
        for i, ff in enumerate(self.ffs): ff.clock_edge((value >> i) & 1)
    def read(self): return sum(ff.q << i for i, ff in enumerate(self.ffs))

# A register REMEMBERS across "cycles" (it holds its value until the next load):
r = Register(8); r.load(65); print(r.read())   # 65 — sequential memory (lesson 03)
```

---

# 7. Reference Implementation (a tiny CPU-core demo)

```python
def demo():
    # Combinational: the ALU adds 5 + 3 (built from gates → half/full adders)
    result, flags = alu(5, 3, "ADD")
    print("5 + 3 =", result, "flags:", flags)          # 8, Z0 N0 C0 V0

    # Subtraction reuses the adder via two's complement (lesson 02):
    result, flags = alu(6, 6, "SUB")
    print("6 - 6 =", result, "flags:", flags)          # 0, Z1 (equal → zero flag set → basis of ==)

    # Overflow (127 + 1 in 8-bit signed → -128):
    result, flags = alu(127, 1, "ADD")
    print("127 + 1 =", result, "V(overflow)=", flags["V"])   # 128 unsigned; V=1 (signed overflow)

    # Sequential: a register holds an ALU result across a "clock cycle"
    acc = Register(8)
    total, _ = alu(0, 0, "ADD")
    for x in (10, 20, 12):
        total, _ = alu(total, x, "ADD")   # ALU computes
        acc.load(total)                   # register stores (clocked)
    print("accumulated:", acc.read())     # 42 — compute (ALU) + remember (register) = a CPU core

if __name__ == "__main__":
    demo()
```

---

# 8. Testing / Verification

```python
def test():
    # gates & NAND universality
    assert (AND(1,1), OR(0,1), NOT(0), XOR(1,0)) == (1, 1, 1, 1)
    for a in (0,1):
        for b in (0,1):
            assert AND_n(a,b)==AND(a,b) and OR_n(a,b)==OR(a,b) and XOR_n(a,b)==XOR(a,b)
            assert NOT_n(a)==NOT(a)
    # adders
    assert half_adder(1,1) == (0,1) and full_adder(1,1,1) == (1,1)
    # ALU
    assert alu(5,3,"ADD")[0] == 8
    assert alu(10,4,"SUB")[0] == 6
    assert alu(6,6,"SUB")[1]["Z"] == 1                 # equal → zero flag
    assert alu(0xF0,0x0F,"OR")[0] == 0xFF
    assert alu(0b0011,1,"SHL")[0] == 0b0110            # 3 << 1 = 6 (Binary 07)
    assert alu(127,1,"ADD")[1]["V"] == 1               # signed overflow (Binary 03)
    # register remembers
    r = Register(8); r.load(200); assert r.read() == 200
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Multiplexer & decoder** (lesson 01): build a 2-to-1 MUX from gates and use it to *select* the ALU operation (compute-all-then-select, lesson 02); build a decoder that turns an address into a one-hot select line.
2. **A finite state machine** (lesson 03): build a 3-state traffic-light FSM using a register + next-state logic.
3. **A tiny control unit** (lesson 03): an FSM cycling FETCH→DECODE→EXECUTE that drives your ALU + registers — connect this to the Module 1 project's TinyMachine.
4. **Gate/transistor counting:** count how many NAND gates your ALU uses (universality made quantitative).
5. **Carry-lookahead adder:** replace ripple-carry with a faster carry-lookahead design and compare.

---

# 10. Common Pitfalls

- **Bit order:** pick LSB-first *or* MSB-first and be consistent; `to_bits`/`from_bits` here are LSB-first (index 0 = 1s place).
- **Subtraction carry-in:** SUB is `A + (NOT B) + 1` — you must set `carry_in=1` *and* invert B; forgetting the +1 gives one's complement (off by one, Binary 03).
- **Sign flag = top bit:** the N flag is the *most significant* bit of the result (index `width-1` in LSB-first) — not index 0.
- **Overflow vs carry:** carry (C) is unsigned overflow; V is signed overflow — they're different flags for the same bits (Binary 03). Don't conflate them.
- **Flip-flop update timing:** `clock_edge` replaces the stored value; between edges it *holds*. Don't read and write in the same conceptual "tick" expecting the new value mid-cycle (lesson 03).

---

# 11. What This Teaches (concept callbacks)

- **NAND universality (lesson 01):** you built every gate from NAND — the whole machine is, in principle, a sea of NAND gates.
- **Arithmetic emerges from logic (lesson 01/02, Binary 03):** `1+1=10` comes out of XOR (sum) + AND (carry) — no arithmetic primitive underneath.
- **One adder does add AND subtract (lesson 02, Binary 03):** two's complement (invert B + carry-in 1) — the hardware payoff of Binary lesson 03.
- **Status flags drive control flow (lesson 02):** the Zero flag from `alu(6,6,"SUB")` is exactly what a CPU's `if a == b` reads (Module 5).
- **Sequential logic remembers (lesson 03):** a register built from flip-flops holds a value across cycles — the compute (ALU) + remember (register) split that *is* a CPU core.

---

# 12. Next Project Connection

You've built the ALU and registers — the *pieces* of a processor. The next project wires them into a full machine: a **custom instruction set**, an **assembler** that turns text into machine code, and a **CPU/VM** that runs it — the datapath and control the Digital Logic lessons pointed toward.

Next: **[Computer Architecture — Project: Assembler + VM for a Custom ISA](../05%20-%20Computer%20Architecture/04%20-%20Project%20-%20Assembler%20and%20VM.md)** — design a small ISA, write an assembler (text → instructions), and build a CPU that executes it, using the ALU/register ideas you just implemented.

> **You built the ALU and register (here); next you assemble them into a programmable CPU with its own instruction set.** The projects climb from gates → processor, mirroring the hardware layer.
