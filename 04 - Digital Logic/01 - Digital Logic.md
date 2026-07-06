# Digital Logic — How Switches Become a Computer

> **Module 4 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Computer Fundamentals](../01%20-%20Computer%20Fundamentals/) and [Understanding Binary](../02%20-%20Understanding%20Binary/) (especially lessons 01, 03). This is where the "CPU" and "ALU" boxes from earlier finally **open up into real circuits.**

---

# 1. Definition

### What is digital logic?

**Digital logic** is the study of circuits that work with only two voltage levels (**0** and **1**) and combine them using **logic gates** to compute results and store state.

> **New word — "logic gate":** A logic gate is a tiny circuit (built from transistors) that takes one or more bits as input and produces one bit as output, following a fixed rule. It is the **atom of computation** — the smallest building block from which adders, memory, and entire CPUs are assembled.

There are two families of digital circuits:
- **Combinational logic:** output depends *only* on the current inputs (no memory). Example: an adder.
- **Sequential logic:** output depends on current inputs *and* stored past state (has memory). Example: a register.

### Why does digital logic exist? Why was it invented?

Recall from Binary (lesson 01) that computers use two voltage states because they're *reliable*. But two states alone don't compute anything. We need a way to **combine** bits to produce new bits — to answer questions like "are both of these 1?" or "add these two numbers." Logic gates are that mechanism.

The genius, shown by **Claude Shannon in 1937**, is that **Boolean algebra** (a branch of logic/math with only true/false, invented by George Boole in the 1850s) maps *perfectly* onto electrical switches. `AND`, `OR`, `NOT` — abstract logical operations — can each be built as a small physical circuit. Once you can build those three, you can build **anything a computer does.** That realization is the birth of digital electronics.

> **Why a Software Engineer needs this:** The CPU that runs your Python is *literally* millions of these gates. Understanding gates demystifies how "add," "compare," and "if" are physically possible, and it sharpens the boolean reasoning (`&&`, `||`, `!`, bitmasks) you use in code every single day.

---

# 2. Real-world Analogy

### The water-pipes-and-valves analogy

Imagine water flowing through pipes, with valves (switches) that open or close.

- **A closed valve blocking water** = `0` (no flow). **An open valve letting water through** = `1` (flow).
- **AND gate** = two valves *in series* (one after the other). Water reaches the end only if **both** are open. → output 1 only if both inputs are 1.
- **OR gate** = two valves *in parallel* (side by side). Water reaches the end if **either** is open. → output 1 if either input is 1.
- **NOT gate** = a valve that's normally open but *closes* when you push it — it **inverts** the signal.

Electricity behaves like the water; transistors are the valves. That's all a gate is: **a rule about when current is allowed through.**

### The light-controlled-by-two-switches analogy (for XOR)

A hallway light controlled by two switches (one at each end): flipping *either* switch toggles the light. The light is ON when the switches **disagree**. That "on when inputs differ" behavior is exactly the **XOR** gate — and it's the heart of binary addition.

---

# 3. Internal Working

### How a gate is physically built (the transistor)

From Binary lesson 01, a **transistor** is an electronic switch: a small voltage on its "control" terminal decides whether current flows between its other two terminals.

- Wire two transistors in **series** → **AND** behavior (both must be "on").
- Wire them in **parallel** → **OR** behavior (either "on").
- A single transistor flipping high↔low → **NOT** (inverter).

> **Key fact — NAND is universal:** The gate **NAND** (NOT-AND) can be combined to build *every other gate* (AND, OR, NOT, XOR, everything). Real chips are often manufactured almost entirely from NAND (or NOR) gates because it's efficient to fabricate one gate type. So the entire computer, in principle, is a vast sea of NAND gates.

### How gates remember: from gate to stored bit

Combinational gates can't remember. But if you **feed a gate's output back into its own input** (a *feedback loop*), you can build a circuit that holds a value — a **latch**. Add a clock signal to control *when* it updates, and you get a **flip-flop**. Chain flip-flops together and you have a **register** — the fast storage *inside* the CPU you met in Computer Fundamentals.

```
   gate → (add feedback) → latch → (add clock) → flip-flop → (group of them) → register
```

This is the bridge: **combinational logic computes; sequential logic (built by feeding output back) remembers.** A CPU is just a huge, cleverly-arranged mix of both, driven by the clock.

---

# 4. Step-by-Step Explanation

### Step 1 — The three fundamental gates (with truth tables)

A **truth table** lists the output for every possible input combination.

```
   NOT (inverter)        AND                   OR
   A │ Y                 A B │ Y               A B │ Y
   ──┼──                 ────┼──               ────┼──
   0 │ 1                 0 0 │ 0               0 0 │ 0
   1 │ 0                 0 1 │ 0               0 1 │ 1
                         1 0 │ 0               1 0 │ 1
                         1 1 │ 1               1 1 │ 1
   "flip the bit"      "1 iff BOTH 1"       "1 if EITHER 1"
```

### Step 2 — The derived gates

```
   NAND (NOT AND)        NOR (NOT OR)          XOR (exclusive OR)
   A B │ Y               A B │ Y               A B │ Y
   ────┼──               ────┼──               ────┼──
   0 0 │ 1               0 0 │ 1               0 0 │ 0
   0 1 │ 1               0 1 │ 0               0 1 │ 1
   1 0 │ 1               1 0 │ 0               1 0 │ 1
   1 1 │ 0               1 1 │ 0               1 1 │ 0
   "NOT both"          "neither"            "1 iff inputs DIFFER"
```
> XOR = "1 when they disagree." Remember the hallway-light analogy. XOR is the gate that makes addition work (next step).

### Step 3 — Boolean algebra (the math of gates)

Gates obey algebra, letting us *simplify* circuits (fewer gates = cheaper, faster):
```
   AND is written ·   OR is written +   NOT is written ¬ or '
   Identity:   A · 1 = A        A + 0 = A
   Null:       A · 0 = 0        A + 1 = 1
   Idempotent: A · A = A        A + A = A
   Complement: A · A' = 0       A + A' = 1
   De Morgan:  (A · B)' = A' + B'      (A + B)' = A' · B'
```
> **De Morgan's laws** are the most useful in real code: `!(a && b)` is the same as `!a || !b`. You use this every time you refactor a complex `if` condition.

### Step 4 — Build a half adder (add two 1-bit numbers)

Adding two bits A and B gives a **Sum** and a **Carry** (from Binary lesson 03: `1+1 = 10`).
```
   A B │ Sum Carry
   ────┼──────────
   0 0 │  0    0
   0 1 │  1    0
   1 0 │  1    0
   1 1 │  0    1      ← 1+1 = "0 carry 1"

   Notice: Sum   = A XOR B   (1 when they differ)
           Carry = A AND B   (1 only when both are 1)
```
So a **half adder** = one XOR gate + one AND gate. **You just built arithmetic out of logic.**

### Step 5 — Full adder and the ripple-carry adder

A **full adder** also accepts a *carry-in* (from the previous column), so it adds *three* bits. Chain N full adders, feeding each carry-out into the next carry-in, and you get an **N-bit adder** — exactly the circuit inside the ALU that ran `2 + 3` back in Binary lesson 03.
```
   A3B3   A2B2   A1B1   A0B0
    │      │      │      │
   [FA]◀──[FA]◀──[FA]◀──[FA]◀─ carry-in=0
    │      │      │      │
   S3     S2     S1     S0     (+ final carry-out = overflow flag!)
   carry ripples from right to left, just like decimal addition
```

### Step 6 — Multiplexer (the "chooser") and decoder

- **Multiplexer (MUX):** picks one of several inputs based on a "select" signal — the hardware version of an `if`/`switch`. A 2-to-1 MUX: `Y = (S=0) ? A : B`.
- **Decoder:** turns an N-bit number into "activate exactly one of 2ᴺ output lines" — this is how a memory **address** selects one specific cell out of billions (ties to how RAM addressing works).

### Step 7 — Add memory: the latch and flip-flop

Feed outputs back to build a **SR latch** (can be Set to 1 or Reset to 0 and *holds* that value). Add a clock to make a **D flip-flop**: it captures its input bit on each clock tick and holds it until the next tick.
```
   D flip-flop (1-bit memory):
     input D ──▶┌─────────┐──▶ Q (stored bit)
                │   D-FF  │
     clock  ──▶ │ (edge)  │     "On each clock tick, Q becomes D and stays."
                └─────────┘
   Put 8 of these side by side → an 8-bit REGISTER (holds one byte).
   Put millions in a grid → SRAM (the CPU's cache).
```
This is the deep answer to *"how does a computer remember a bit?"* — a feedback loop of gates, gated by the clock.

---

# 5. Visual Diagrams

### Standard gate symbols (as drawn in circuit diagrams)

```
   AND      A ─┐‾‾‾D─ Y        OR       A ─┐   ⟩─ Y
            B ─┘___          (curved back) B ─┘

   NOT      A ─▷o─ Y          NAND = AND with a small ○ (bubble) on output
                               NOR  = OR  with a bubble;  XOR = OR with extra curve
   (the bubble ○ always means "invert the output")
```

### From gates to a computer (the ladder of assembly)

```
   Transistors
        │  (wire in series/parallel)
        ▼
   Logic gates (AND, OR, NOT, XOR, NAND...)
        │  (combine)
        ▼
   Functional blocks (adder, MUX, decoder, flip-flop)
        │  (combine)
        ▼
   ALU + Registers + Control Unit
        │  (combine)
        ▼
   CPU  → runs the fetch-decode-execute cycle (Modules 5–6)
```

---

# 6. Examples

**Logic in a truth table you can verify by hand:** For `Y = (A AND B) OR (NOT C)`, with A=1, B=0, C=0: `(1 AND 0)=0`, `(NOT 0)=1`, `0 OR 1 = 1`. Output **1**.

**Half-adder example:** A=1, B=1 → Sum = `1 XOR 1` = 0, Carry = `1 AND 1` = 1 → result "10" = decimal 2. ✓

**De Morgan in real code:** `if (!(loggedIn && verified))` ≡ `if (!loggedIn || !verified)`. Same behavior — a gate identity you use while coding.

**NAND builds NOT:** wire both inputs of a NAND together: `NAND(A, A) = NOT A`. From that one trick, all gates follow.

---

# 7. Programming Connection

### Boolean logic is gates you write in software
```python
# Python — the SAME truth tables as the gates:
print(True and False)   # AND  -> False
print(True or  False)   # OR   -> True
print(not True)         # NOT  -> False
print(True != False)    # XOR  -> True (True when they differ)
```

### Bitwise operators = many gates in parallel (one per bit)
```python
a, b = 0b1100, 0b1010
print(bin(a & b))   # 0b1000  — an AND gate on each of the 4 bit-positions
print(bin(a | b))   # 0b1110  — OR  per bit
print(bin(a ^ b))   # 0b0110  — XOR per bit
```
> **Deep connection:** when your CPU runs `a & b`, it literally routes the bits through a row of AND gates — one gate per bit — all at once. Bitwise operators are the closest your high-level code gets to touching raw gates. (You met these in Binary lesson 07.)

### De Morgan refactor (C / JS / Dart — identical logic)
```c
if (!(x > 0 && y > 0))  { ... }   // ≡  if (x <= 0 || y <= 0)
```

---

# 8. Memory Representation

A **register** is a row of D flip-flops. Storing the byte `01000001` (65 = 'A') in an 8-bit register:
```
   Flip-flop:  FF7 FF6 FF5 FF4 FF3 FF2 FF1 FF0
   Holds bit:   0   1   0   0   0   0   0   1
   Place:      128  64  32  16   8   4   2   1   → 64 + 1 = 65
```
Each flip-flop physically *holds* one bit via a gate feedback loop, refreshed on each clock tick. This is what a "register" — the fast storage inside the CPU — actually is at the circuit level. (Contrast with RAM's capacitors from Binary lesson 07: registers use gate-based flip-flops = faster but bigger per bit.)

---

# 9. Common Misconceptions

**❌ "Gates are software / abstract math only."**
✅ They're **physical circuits** made of transistors switching real voltages. Boolean algebra is the math that *describes* them.

**❌ "A computer needs all of AND, OR, NOT, XOR built separately."**
✅ **NAND (or NOR) alone is universal** — every other gate can be built from it. Chips exploit this heavily.

**❌ "Combinational and sequential logic are the same."**
✅ Combinational has **no memory** (output = f(inputs now)). Sequential **remembers** (output depends on stored past state). Memory *requires* feedback + a clock.

**❌ "Adding is a special hardware feature unrelated to logic."**
✅ Addition is *built from* XOR + AND gates (the half/full adder). Arithmetic **emerges** from logic — there's nothing more fundamental underneath.

**❌ "The clock computes things."**
✅ The clock computes nothing; it only **synchronizes** *when* sequential elements update, so all parts stay in step. Gates do the computing.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a logic gate? Name the three fundamental ones.
2. Give the truth table for XOR.
3. What's the difference between combinational and sequential logic?

**Intermediate**
4. Why is NAND called a universal gate? Build NOT and AND from NAND.
5. State and apply De Morgan's laws.
6. How do you build a half adder from gates? What are Sum and Carry?

**Advanced**
7. How does a flip-flop store a bit? Why is a clock needed?
8. Walk through a ripple-carry adder and where the overflow/carry-out appears.
9. What is a multiplexer and how does it relate to an `if` statement in hardware?
10. How does a decoder let a memory address select one cell out of billions?

---

# 11. Practice Questions

**Conceptual**
1. Explain, using series vs parallel switches, why AND and OR behave as they do.
2. Why does memory require feedback but arithmetic doesn't?

**Numerical / Logic**
3. Fill the truth table for `Y = A XOR B XOR C`.
4. Compute `Y = (A' + B) · C` for A=1, B=1, C=0.
5. Use De Morgan to rewrite `(A · B · C)'`.

**Output Prediction**
6. Python: `print((True != False) != True)` → ?
7. `bin(0b1011 ^ 0b0110)` → ?

**Reasoning**
8. Two engineers build the same logic; one uses 8 gates, one uses 5. Why might fewer gates be better, and what tool reduces gate count?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw truth tables for all 6 gates from memory.
2. Build a half adder diagram (label the XOR and AND). Then extend it into a full adder (hint: two half adders + an OR).
3. Prove `NAND(A,A) = NOT A` and `NOT(NAND(A,B)) = AND(A,B)` using truth tables.
4. Simplify `A·B + A·B'` using Boolean algebra. *(= A)*

---

# 13. Programming Exercises (Python)

**1 — Simulate gates as functions:**
```python
def AND(a, b): return a & b
def OR(a, b):  return a | b
def NOT(a):    return 1 - a
def XOR(a, b): return a ^ b
def NAND(a, b): return NOT(AND(a, b))
# Build everything from NAND to prove universality:
def NOT_from_nand(a):    return NAND(a, a)
def AND_from_nand(a, b): return NOT_from_nand(NAND(a, b))
print(AND_from_nand(1, 1), AND_from_nand(1, 0))  # 1 0
```

**2 — Build a half adder and full adder:**
```python
def half_adder(a, b):
    return (a ^ b, a & b)          # (sum, carry)
def full_adder(a, b, cin):
    s1, c1 = half_adder(a, b)
    s2, c2 = half_adder(s1, cin)
    return (s2, c1 | c2)           # (sum, carry_out)
print(full_adder(1, 1, 1))        # (1, 1)  -> 1+1+1 = "11" = 3
```

**3 — Ripple-carry adder for two 4-bit numbers:**
```python
def add4(a_bits, b_bits):          # bits given LSB-first, e.g. [1,0,1,1]
    carry, out = 0, []
    for a, b in zip(a_bits, b_bits):
        s, carry = full_adder(a, b, carry)
        out.append(s)
    out.append(carry)              # final carry (overflow)
    return out
print(add4([1,0,1,1], [1,1,0,0]))  # adds 1101(13)+0011... check by hand
```

---

# 14. Debugging Exercises

**1 — De Morgan mistake (a real bug):**
```python
# Intent: proceed unless BOTH flags are off.
if not a and not b:      # ❌ this means "both off" -> (NOT a) AND (NOT b)
    proceed()
# If you wanted "NOT (a AND b)" (proceed unless both ON), write:
if not (a and b):        # ✅ different logic! know which you mean
    proceed()
```

**2 — Forgetting XOR toggles:**
```python
flag = 0
flag ^= 1   # toggle to 1
flag ^= 1   # toggle back to 0  (XOR with 1 flips; XOR with self = 0)
```
Misusing `|=` (which only sets, never clears) instead of `^=` is a common bug.

**3 — Confusing bitwise `&` with logical `and`:**
```python
if 4 & 2:      # 4=100, 2=010 -> 000 -> falsy! (no common bits)
    print("x") # never prints — probably NOT what you meant
if 4 and 2:    # logical: both truthy -> 2 (truthy) -> prints
    print("y")
```
✅ Lesson: `&` is per-bit gates; `and` is logical. (Binary lesson 07.)

---

# 15. Summary

- **Digital logic** combines two-state signals with **logic gates** (AND, OR, NOT, and derived NAND, NOR, XOR) — the atoms of computation, built from transistors.
- **Boolean algebra** describes gates and lets us simplify circuits; **De Morgan's laws** show up directly in your `if` conditions.
- **Combinational logic** computes (no memory); **sequential logic** remembers, built by adding **feedback + a clock** → latches → flip-flops → **registers**.
- **Arithmetic emerges from logic:** a half adder = XOR (sum) + AND (carry); chaining full adders makes the ALU's N-bit adder from Binary lesson 03.
- **MUX** = hardware `if`; **decoder** = how an address selects a memory cell.
- **NAND is universal** — the whole computer can be built from one gate type.
- Bitwise operators in code are literally **rows of gates** acting in parallel.

---

# 16. Key Takeaways

1. **Everything the CPU does reduces to gates.** Add, compare, branch, remember — all are gate arrangements.
2. **Memory = feedback + clock.** A flip-flop holds a bit by feeding its output back to its input, updated on each tick.
3. **Arithmetic is not primitive — it's assembled from XOR/AND.** This dissolves the mystery of "how can a machine add?"
4. **De Morgan and boolean identities are daily coding tools**, not just circuit theory.
5. You've now connected **transistors → gates → adders/registers**, the last rung before a full processor.

---

# 17. Next Topic Connection

You can now build the *pieces* of a processor: an ALU (from adders + logic), registers (from flip-flops), and selectors (MUX/decoder). The obvious next question:

> *"How are these pieces wired together into a machine that runs a program — and what exactly is a 'machine instruction'?"*

That is **Module 5 — [Computer Architecture](../05%20-%20Computer%20Architecture/)**. You'll see the **datapath** (how bits flow between registers, ALU, and memory), the **instruction set** (the vocabulary of operations the CPU understands), and how a line of code like `x = a + b` becomes actual instruction bits that drive these gates through the fetch-decode-execute cycle.

> **The through-line:** transistors → **gates (here)** → the wired-up processor (Architecture) → making it fast (CPU Internals) → feeding it data (Memory Hierarchy). The hardware layer is taking shape. ⚙️

---

## Answers to Section 11
- **Q3:** `A XOR B XOR C` = 1 when an **odd** number of inputs are 1 (001→1, 010→1, 100→1, 111→1; else 0).
- **Q4:** A=1→A'=0; `0 + 1 = 1`; `1 · C(=0) = 0`. Output **0**.
- **Q5:** `(A·B·C)' = A' + B' + C'`.
- **Q6:** `(True != False)` = True; `True != True` = **False**.
- **Q7:** `0b1101` (1011 ^ 0110 = 1101 = 13).
- **Q8:** Fewer gates = less cost, less power, less delay (faster). **Boolean algebra / Karnaugh maps** reduce gate count.
