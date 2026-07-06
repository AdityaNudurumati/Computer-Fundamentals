# Building an ALU from Gates — How the CPU Computes

> **Deep-dive 02 of Module 4 ([Digital Logic](./01%20-%20Digital%20Logic.md)).** Lesson 01 built gates, adders, and flip-flops. Here we assemble them into a real **ALU** — the circuit that does *all* the CPU's arithmetic and logic. Prerequisite: lesson 01 (gates, half/full adder, MUX), and Binary lessons 03 (two's complement) & 07 (bitwise).

---

# 1. Definition

### What is an ALU?

The **ALU (Arithmetic Logic Unit)** is the part of the CPU that performs **arithmetic** (add, subtract) and **logic** (AND, OR, XOR, NOT, shifts, comparisons) on binary numbers. It's the "calculator" at the heart of every processor — the thing that actually *computes* when an `ADD` or `CMP` instruction executes (Module 5).

> **Recall the layers:** transistors → gates (lesson 01) → adders/MUX (lesson 01) → **ALU (here)** → CPU (Module 5). The ALU is the crucial assembly step where isolated circuits become a general-purpose compute engine.

### Why does the ALU exist? Why one unit for many operations?

A CPU needs to do many different operations, but building a *separate* dedicated circuit for each and wiring them independently would be wasteful. Instead, the ALU is **one circuit that can perform any of several operations**, selected by a small control signal (the **opcode's** relevant bits, Module 5). It's the hardware embodiment of "one flexible tool instead of many single-purpose ones."

> **Why a Software Engineer needs this:** the ALU is where `a + b`, `x & mask`, `p < q`, and `n << 2` (your everyday code, Binary lesson 07) physically happen. Understanding it dissolves the last bit of magic: you'll see that "the CPU computes" is just a MUX selecting the output of parallel gate networks, and that the **status flags** (Binary lesson 03) driving your `if` statements come straight out of the ALU.

---

# 2. Real-world Analogy

### The "multi-function kitchen appliance" analogy

Think of a food processor with a **dial**: one motor and body, but turning the dial selects **chop / slice / blend / knead**. Inside, all the blades are attached; the dial just routes power (or engages) the one you chose. You don't buy four separate machines.

The ALU is exactly this:
- The **dial** = the operation-select control lines (which op to perform).
- The **attachments** = parallel gate networks — an adder, an AND network, an OR network, a shifter — all computing at once on the same inputs.
- The **selector routing the chosen output** = a **multiplexer (MUX, lesson 01)** that picks *which* network's result becomes the ALU's output.

Everything computes simultaneously; the control signal just chooses which result to keep. That's the trick that makes one unit do many jobs.

---

# 3. Internal Working

### The structure: compute-everything, then select

An ALU typically works by **computing all candidate operations in parallel** and using a MUX to output the selected one:
```
         inputs A, B (n bits each)
            │      │
      ┌─────┼──────┼──────┬───────────┐      each block is a gate network from lesson 01
      ▼     ▼      ▼      ▼           ▼
   [ADDER] [AND]  [OR]  [XOR]     [SHIFTER]   ← all compute at once on A, B
      │     │      │      │           │
      └─────┴──────┴──────┴───────────┘
                    │
              [ MUX ]  ◀── operation-select control lines (from the opcode, Module 5)
                    │
                 RESULT (n bits)  +  STATUS FLAGS (below)
```
> **Key insight:** the ALU doesn't "decide then compute." It **computes everything, then selects**. Gates are cheap and fast; running an unused adder wastes a little power but avoids slow decision logic. The MUX selection is the "operation."

### Subtraction reuses the adder (two's complement — Binary lesson 03)

The ALU doesn't need a separate subtractor. Recall `A − B = A + (−B)` and that `−B` in two's complement is `(NOT B) + 1`:
```
   To subtract: 1) invert B (XOR each bit of B with 1 — a row of XOR gates),
                2) set the adder's CARRY-IN to 1 (that's the "+1"),
                3) feed A and (NOT B) into the SAME adder.
   → One adder does both ADD and SUBTRACT, controlled by one signal. (Lesson 01's promise, realized.)
```
This is *why* two's complement was chosen (Binary lesson 03): it lets one adder circuit serve both operations with a single control line.

### The status flags — where your `if` statements come from

After computing, the ALU sets **flag bits** describing the result (Binary lesson 03). These feed the control unit's conditional branches (Module 5):
```
   ZERO flag (Z):     set if the result is all zeros (used by "branch if equal": A−B==0 → A==B)
   CARRY flag (C):    set if there's a carry-out of the top bit (unsigned overflow/borrow)
   SIGN/NEGATIVE (N): copy of the result's top bit (negative in two's complement)
   OVERFLOW flag (V): set if signed overflow occurred (Binary lesson 03)
```
> **This closes a loop from Binary lesson 03:** those flags aren't abstract — they are literally output wires from the ALU. Your `if (a == b)` compiles to a `CMP` (which subtracts and checks the **Zero flag**) plus a branch (Module 5).

---

# 4. Step-by-Step Explanation

### Step 1 — A 1-bit ALU slice

Build one bit's worth of ALU, then stack n of them (like stacking full adders into an n-bit adder, lesson 01):
```
   Inputs: a, b (1 bit each), carry-in, and operation-select lines.
   Compute in parallel:
     and_result = a AND b
     or_result  = a OR  b
     xor_result = a XOR b            (also the ADD sum bit, lesson 01)
     sum, carry_out = full_adder(a, b_maybe_inverted, carry_in)
   MUX selects one based on op-select → this bit's result.
```

### Step 2 — Chain slices into an n-bit ALU

Stack 8 (or 32/64) 1-bit slices; the adder's carry ripples between slices exactly as in lesson 01's ripple-carry adder:
```
   slice7 ← slice6 ← ... ← slice1 ← slice0 ← carry-in (= 1 for subtract, 0 for add)
     │        │              │        │
   bit7     bit6           bit1     bit0   → the n-bit RESULT
   final carry-out → CARRY flag ;  top bit → SIGN flag ;  all-bits-NOR → ZERO flag
```

### Step 3 — Selecting the operation (the control lines)

A few control bits choose the operation. A tiny truth-table maps them to the MUX select and to the adder's mode:
```
   op-select │ operation │ how
   ──────────┼───────────┼──────────────────────────────────
     000     │ ADD       │ MUX = adder, invert-B = 0, carry-in = 0
     001     │ SUBTRACT  │ MUX = adder, invert-B = 1, carry-in = 1  (A + NOT B + 1)
     010     │ AND       │ MUX = and network
     011     │ OR        │ MUX = or  network
     100     │ XOR       │ MUX = xor network
     101     │ SHIFT-L   │ MUX = shifter (wire bit i → bit i+1, lesson 01 / Binary 07)
   → These op-select bits come from DECODING the instruction's opcode (Module 5).
```

### Step 4 — Comparison is subtraction + flags

The CPU has no separate "compare" hardware — **`CMP A, B` is `A − B` with the result thrown away, keeping only the flags**:
```
   A == B  →  A − B == 0  →  ZERO flag set
   A <  B  →  A − B is negative (signed) →  SIGN flag (adjusted with OVERFLOW) 
   A != B  →  ZERO flag clear
   → This is why comparisons and branches (Module 5) are ALU operations. Your loops and
     ifs literally run through the ALU's subtractor.
```

### Step 5 — The barrel shifter (fast shifts — Binary lesson 07)

Shifts (`<<`, `>>`) are just **rewiring** — moving each bit to a neighboring position, filling the vacated end:
```
   x << 1: bit i goes to position i+1; a 0 fills bit 0.  (= multiply by 2, Binary lesson 07)
   A "barrel shifter" is a network of MUXes that can shift by any amount in one step.
   → Shifting needs NO arithmetic — it's pure wiring/selection, hence very fast.
```

### Step 6 — From ALU to CPU (bridge to Module 5)

```
   The instruction's OPCODE is decoded (Module 5) into ALU op-select lines.
   Operands come from REGISTERS (flip-flops, lesson 01) onto the ALU inputs.
   The ALU computes; the RESULT goes back to a register; the FLAGS update.
   The control unit then uses flags for conditional branches → this IS the "Execute"
   stage of fetch-decode-execute (Module 5 / Binary lesson 07).
```

---

# 5. Visual Diagrams

### The compute-everything-then-select ALU

```
   A ─┬───────┬───────┬───────┬─────────┐
   B ─┤       │       │       │         │  (B may be inverted for subtract)
      ▼       ▼       ▼       ▼         ▼
   [ADD/SUB][ AND ][ OR  ][ XOR ][ SHIFT ]   ← parallel gate networks (lesson 01)
      │       │       │       │         │
      └───────┴───┬───┴───────┴─────────┘
              [   MUX   ] ◀── op-select (decoded opcode, Module 5)
                  │
              RESULT ──▶ register        FLAGS: Z (zero), C (carry), N (sign), V (overflow)
```

### Subtraction via the adder (two's complement)

```
   A ───────────────▶┌───────┐
   B ─[XOR with 1s]──▶│ n-bit │   carry-in = 1
      (invert B)      │ ADDER │◀──(the "+1")
                      └───┬───┘
                          ▼
                    A + (NOT B) + 1  =  A − B    (one adder, controlled by 2 signals)
```

### Comparison = subtract, keep only flags

```
   CMP A, B:  A − B → [discard result] → keep FLAGS
      Z set  → A == B
      Z clear→ A != B
   branch instruction (Module 5) reads the flag → changes the PC. That's your `if`.
```

---

# 6. Examples

**ADD:** A=`0101`(5), B=`0011`(3), op=ADD → adder outputs `1000`(8), carry-out 0, Zero flag 0. (Binary lesson 03's addition, now in silicon.)

**SUBTRACT (equal operands → Zero flag):** A=`0110`(6), B=`0110`(6), op=SUB → invert B = `1001`, +A +1 → `10000` → drop carry → `0000`; **Zero flag = 1** → a following `CMP`/branch concludes "equal."

**AND (masking, Binary lesson 07):** A=`1100`, B=`1010`, op=AND → `1000` — the ALU's AND network, used for bit masks.

**SHIFT (× 2):** A=`0011`(3), op=SHL → `0110`(6) — pure rewiring, no arithmetic (Binary lesson 07's `x << 1`).

---

# 7. Programming Connection

Your high-level operators map directly to ALU operations:
```python
a + b       # → ALU ADD
a - b       # → ALU SUBTRACT (adder + invert-B + carry-in, via two's complement)
a & b       # → ALU AND network      (Binary lesson 07)
a | b       # → ALU OR  network
a ^ b       # → ALU XOR network
a << 2      # → ALU barrel shifter   (= a × 4)
a == b      # → ALU SUBTRACT, check ZERO flag, branch (Module 5)
a < b       # → ALU SUBTRACT, check SIGN/OVERFLOW flags
```

### Simulate a tiny ALU (the compute-then-select structure)
```python
def alu(a, b, op, bits=8):
    mask = (1 << bits) - 1
    results = {
        "ADD": (a + b) & mask,
        "SUB": (a - b) & mask,          # Python handles two's comp; hardware does invert+1
        "AND": a & b,
        "OR":  a | b,
        "XOR": a ^ b,
        "SHL": (a << 1) & mask,
    }
    result = results[op]                 # the MUX selecting one precomputed result
    flags = {
        "Z": result == 0,                # zero flag
        "N": (result >> (bits - 1)) & 1, # sign/negative flag (top bit)
        "C": (a + b) > mask if op == "ADD" else None,  # carry (unsigned overflow)
    }
    return result, flags

print(alu(5, 3, "ADD"))    # (8, {'Z': False, 'N': 0, 'C': False})
print(alu(6, 6, "SUB"))    # (0, {'Z': True, ...})  → equal! (basis of ==)
```

> **Unifying idea:** every arithmetic/logic/comparison operator in Python, C, JS, and Dart ultimately becomes ALU op-select lines choosing among parallel gate networks — the flags feeding your control flow. "The CPU computes" now has no magic left in it.

---

# 8. Memory/Signal Representation

An ALU operation traced at the signal level (`SUB` of 6 and 6, 4-bit):
```
   Inputs:  A = 0110 (6)   B = 0110 (6)   op-select = SUB
   Step:    invert B → 1001 ;  carry-in = 1
   Adder:   0110 + 1001 + 1 = 1|0000  → drop carry-out → RESULT = 0000
   Flags:   Z = 1 (result all zeros) → "A equals B"
            N = 0 (top bit)          C = 1 (carry-out present)
   → A later conditional-branch instruction reads Z and takes the "equal" path (Module 5).
```
Registers holding A and B are rows of flip-flops (lesson 01); their outputs are wired straight into the ALU's input lines — no memory bus needed (registers are *inside* the CPU, Module 1/lesson 03).

---

# 9. Common Misconceptions

**❌ "The ALU decides which operation to do, then computes it."**
✅ It typically **computes all operations in parallel** and a **MUX selects** the chosen result. Gates are cheap; selecting is fast. There's no sequential "decide first."

**❌ "The CPU has a separate subtractor and comparator."**
✅ **Subtraction reuses the adder** (two's complement: invert B + carry-in 1). **Comparison is subtraction** keeping only the flags. One adder, many uses.

**❌ "Shifting is a kind of multiplication done by the arithmetic circuit."**
✅ Shifting is **pure rewiring** (a barrel shifter of MUXes) — no arithmetic. It *equals* ×/÷ by powers of 2 (Binary lesson 07) as a side effect of moving bits.

**❌ "Status flags are a software concept."**
✅ Flags (Zero, Carry, Sign, Overflow) are **physical output wires of the ALU** (Binary lesson 03). Your `if`/loops read them via conditional branches (Module 5).

**❌ "The ALU stores data."**
✅ The ALU is **combinational** (lesson 01) — it computes outputs from current inputs and holds nothing. Storage is in **registers** (flip-flops); the ALU just transforms.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is an ALU and what does it do?
2. Which everyday operators map to ALU operations?
3. What are status flags? Name a few.

**Intermediate**
4. How does an ALU perform several operations with one circuit? (Compute-all + MUX.)
5. How does the ALU subtract without a subtractor? (Two's complement — Binary lesson 03.)
6. How is comparison (`==`, `<`) implemented in hardware?

**Advanced**
7. Trace a SUBTRACT through the ALU including flag setting.
8. What is a barrel shifter and why are shifts fast?
9. How do the ALU's flags connect to conditional branches and your `if` statements? (Module 5.)
10. Why compute all operations in parallel instead of only the selected one?

---

# 11. Practice Questions

**Conceptual**
1. Explain the "compute everything, then select" design and why it's efficient.
2. Why does two's complement let one adder do both add and subtract?

**Circuit/Logic**
3. Show how `A − B` becomes `A + (NOT B) + 1` for A=`1001`(9), B=`0011`(3), 4-bit; give the result and flags.
4. Which flag is set to implement `A == B`? Why?

**Reasoning**
5. Why is `x << 3` faster than `x * 8` at the gate level, even though they give the same value?
6. Your code does `if (count == 0)`. Describe the ALU + flag + branch sequence.

**Prediction**
7. ALU 4-bit ADD of `1111`(15) + `0001`(1): result and Carry flag? *(0000, C=1)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the compute-all-then-MUX ALU with ADD/AND/OR/XOR/SHIFT blocks.
2. Compute `A − B` via invert-plus-carry for A=`0101`, B=`0010`; give result + Zero flag.
3. Build the op-select truth table for ADD/SUB/AND/OR.
4. Explain, in one sentence each, what the Z, C, N, V flags mean.

---

# 13. Programming Exercises (Python)

**1 — Extend the ALU simulator with all flags:**
```python
def alu(a, b, op, bits=8):
    mask = (1 << bits) - 1
    if op == "ADD": raw = a + b
    elif op == "SUB": raw = a - b
    elif op == "AND": raw = a & b
    elif op == "OR":  raw = a | b
    elif op == "XOR": raw = a ^ b
    elif op == "SHL": raw = a << 1
    result = raw & mask
    flags = {"Z": result == 0, "N": (result >> (bits-1)) & 1,
             "C": raw > mask or raw < 0}
    return result, flags
for op in ["ADD","SUB","AND","OR","XOR","SHL"]:
    print(op, alu(12, 10, op))
```

**2 — Implement compare using only subtraction + flags:**
```python
def compare(a, b):
    _, flags = alu(a, b, "SUB")
    if flags["Z"]: return "equal"
    return "less" if flags["N"] else "greater/other"   # simplified (ignores overflow)
print(compare(5, 5), compare(3, 5), compare(9, 2))
```

**3 — Build a full adder → n-bit adder (the ALU's core, from lesson 01):**
```python
def full_adder(a, b, cin): s = a ^ b ^ cin; cout = (a & b) | (cin & (a ^ b)); return s, cout
def add_n(a_bits, b_bits):          # LSB-first lists
    carry, out = 0, []
    for a, b in zip(a_bits, b_bits):
        s, carry = full_adder(a, b, carry); out.append(s)
    return out, carry               # bits + carry-out (the Carry flag)
print(add_n([1,0,1,1],[1,1,0,0]))   # add 1101 + 0011 style — check by hand
```

---

# 14. Debugging Exercises (conceptual)

**1 — Expecting a separate compare instruction to not affect flags:**
```
# In assembly, CMP A,B performs A−B and SETS FLAGS but discards the result.
# ❌ assuming CMP leaves flags untouched → your branch reads stale/wrong flags
# ✅ CMP exists precisely to set flags for the following conditional branch (Module 5)
```

**2 — Confusing logical `<<` with multiplication semantics on signed overflow:**
```python
x = 0b0100_0000   # 64 in 8-bit
print((x << 1) & 0xFF)   # 128 → in SIGNED 8-bit that's -128! (Binary lesson 03 overflow)
# ✅ shifting is bit-movement; watch width/overflow just like ALU flags would flag it
```

**3 — Assuming the ALU remembers previous results:**
```
# ❌ treating the ALU like it holds state between operations
# ✅ the ALU is combinational (no memory); results must be stored in REGISTERS (lesson 01)
```

---

# 15. Summary

- The **ALU** performs all arithmetic and logic in the CPU. It's built from lesson 01's gates/adders/MUX: **compute every candidate operation in parallel, then a MUX selects** the one chosen by op-select lines (decoded opcode, Module 5).
- **Subtraction reuses the adder** via two's complement (invert B + carry-in 1) — the hardware payoff of Binary lesson 03. **Comparison is subtraction** keeping only the **flags**.
- The ALU outputs **status flags** — **Zero, Carry, Sign/Negative, Overflow** (Binary lesson 03) — which drive conditional branches and thus your `if`/loops (Module 5).
- **Shifts** are pure rewiring (barrel shifter) — fast, no arithmetic — and equal ×/÷ by powers of 2 (Binary lesson 07).
- The ALU is **combinational** (holds no state); operands come from and results return to **registers** (flip-flops, lesson 01). This *is* the "Execute" stage of fetch-decode-execute.

---

# 16. Key Takeaways

1. **"The CPU computes" = a MUX selecting among parallel gate networks** — no magic, just lesson 01's building blocks assembled.
2. **One adder does add, subtract, and compare** thanks to two's complement — the deepest justification for Binary lesson 03's encoding.
3. **Status flags are physical ALU output wires** that your control flow reads (Module 5) — the loop from Binary lesson 03 to your `if` is now closed.
4. **Shifts are wiring, not arithmetic** — hence their speed (Binary lesson 07).
5. **The ALU holds nothing** — it transforms; registers store. Combinational vs sequential (lesson 01) in action.

---

# 17. Next Deep-Dive Connection

The ALU computes, but it holds no state and doesn't remember what to do next. A working CPU needs **memory of its state** and a way to step through operations in sequence — which requires the *other* half of digital logic: **sequential circuits** (flip-flops, registers, and state machines driven by the clock).

Next: **[03 - Sequential Circuits, Clocks & State Machines](./03%20-%20Sequential%20Circuits%20and%20State%20Machines.md)** — how feedback + the clock (Module 1, lesson 03) build registers, counters (the program counter!), and the **finite state machines** that form the CPU's control unit — turning the combinational ALU into a machine that *sequences* through fetch-decode-execute.

---

## Answers to Section 11
- **Q3:** NOT B = `1100`; `1001 + 1100 + 1 = 1|0110` → drop carry → `0110` = 6 = 9−3 ✓; Zero flag 0, Carry-out 1.
- **Q4:** The **Zero flag** — `A − B == 0` exactly when `A == B`.
- **Q5:** `x << 3` is pure rewiring (bits move 3 positions) — instant; `x * 8` would use the multiplier/adder logic. Same value, but shifting needs no arithmetic gates.
- **Q6:** `count == 0` → ALU computes `count − 0` (or ANDs count with itself), sets the **Zero flag** if zero, then a conditional branch reads Z and takes the equal path (Module 5).
- **Q7:** `1111 + 0001 = 1|0000` → result `0000`, **Carry flag = 1** (unsigned overflow).
