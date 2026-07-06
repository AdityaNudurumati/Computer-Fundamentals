# Memory, the Machine & Languages — Bitwise Ops, CPU/RAM, Compilers, Python vs C, OS

> **Prerequisite:** lessons [01](./01%20-%20Understanding%20Binary.md)–[06](./06%20-%20Media%20as%20Binary%20-%20Images%20Audio%20Video.md). This is the **capstone** of the Binary journey. It answers the deepest "how does the machine actually do this?" questions and ties every earlier lesson to the physical CPU, RAM, compilers, languages, and the OS.

---

# 1. Definition

This lesson covers five tightly-linked ideas:

1. **Memory representation & variables in memory** — how a named variable maps to bytes at an address.
2. **Bitwise operations** — instructions that manipulate individual bits directly.
3. **How the CPU interprets binary** — fetch/decode/execute, and how the same bits can be data or instructions.
4. **How programming languages hide binary** — why Python feels nothing like bits, and how C stays close.
5. **How the operating system interacts with binary** — the layer between your program and raw hardware.

> **New words:**
> - **Register:** a tiny, ultra-fast storage slot *inside* the CPU (holds the bits currently being worked on). Typically 64 bits wide today.
> - **Address:** the numeric "house number" of a byte in RAM.
> - **Bus:** the set of wires that carry bits between CPU, RAM, and devices.
> - **Word:** the natural data width of the CPU (64-bit CPUs move 64 bits at a time).

### Why this layer exists

Everything above (numbers, text, media) is *meaning*. This lesson is *mechanism* — the physical and logical machinery that stores those bits and does work on them. Without understanding this, higher topics (OS, processes, threads) are just words. **This is the bridge from "what data is" to "how the computer runs."**

---

# 2. Real-world Analogy

### The giant hotel analogy for RAM

RAM is a **hotel with billions of identical rooms**, each numbered (the **address**). Each room holds exactly one **byte** (8 bits). To store or fetch data, you name a room number. A big value (like a 4-byte int) occupies several *consecutive* rooms.

- **The CPU** is a guest that can only work on things at its **desk (registers)** — a tiny surface holding just a few items.
- To work on data, the CPU sends a bellhop (**the bus**) to fetch the byte(s) from a room number into a register, works on them, then sends results back.
- **Cache** is a small shelf right next to the desk holding recently-used items, so the CPU doesn't send the bellhop all the way to the rooms every time.

### The "librarian who doesn't read" analogy for the CPU

The CPU is like a librarian who fetches and shelves books extremely fast but **cannot read**. It follows instructions ("take book from shelf 500, add its number to shelf 501") without understanding meaning. **Meaning lives in the instructions (the program), not the librarian.** This is why the CPU never "knows" if a byte is 65 or 'A'.

---

# 3. Internal Working

### How RAM stores binary (physically)

RAM (specifically **DRAM**) stores each bit in a tiny **capacitor** (a bucket that holds electric charge):
```
Capacitor charged   → bit = 1
Capacitor empty     → bit = 0
```
These leak charge, so DRAM is **refreshed** thousands of times per second (rewritten to keep the 1s as 1s). Billions of these capacitors, organized in a grid, each reachable by an **address**. (Registers and cache use faster **SRAM** — transistor latches, no refresh needed, but more expensive.)

### How the CPU fetches data — the Fetch → Decode → Execute cycle

This is the **heartbeat of every computer**, run billions of times per second:

```
   ┌──────────────────────────────────────────────────────┐
   │  1. FETCH                                              │
   │     The Program Counter (PC) holds the address of the │
   │     next instruction. CPU puts that address on the    │
   │     ADDRESS BUS; RAM sends the instruction bits back   │
   │     over the DATA BUS into the Instruction Register.   │
   ├──────────────────────────────────────────────────────┤
   │  2. DECODE                                             │
   │     The Control Unit reads the instruction's bits and │
   │     figures out WHAT operation it is (add? load?) and │
   │     WHICH registers/memory it involves.               │
   ├──────────────────────────────────────────────────────┤
   │  3. EXECUTE                                            │
   │     The ALU (for math/logic) or memory unit does the  │
   │     work. Result goes into a register or back to RAM. │
   │     PC advances to the next instruction. Repeat.      │
   └──────────────────────────────────────────────────────┘
```

### How the CPU knows whether bits are an instruction or data — and 65 vs 'A'

The famous question, answered mechanically and completely:

> **The bits themselves carry NO type.** The CPU decides based on *which part of the cycle it's in* and *what the instruction says*:
> - During **FETCH**, whatever the PC points to is treated as an **instruction** — its bits are decoded as an opcode.
> - During **EXECUTE**, whatever an instruction reads/writes is treated as **data**.
> - Whether a data byte `01000001` is "the number 65" or "the character 'A'" depends **entirely on which instruction operates on it** — an integer-add instruction treats it as 65; a "print as character" routine treats it as 'A'.
>
> So the same byte `01000001` could be: the number 65, the letter 'A', or (if the PC points at it) a CPU instruction. **Context — imposed by the program — is the only source of meaning.** This is the single most important idea in this entire folder, now explained at the hardware level.

### The memory hierarchy (speed vs size)

```
        FASTEST, SMALLEST
   ┌──────────────────────────┐
   │ Registers (~64 bits ×few) │  <1 ns   — bits being worked on NOW
   ├──────────────────────────┤
   │ L1 / L2 / L3 Cache        │  ~1-30 ns — recently used bytes
   ├──────────────────────────┤
   │ RAM (main memory)         │  ~100 ns  — active programs & data
   ├──────────────────────────┤
   │ SSD / Disk                │  ~microsec–millisec — permanent storage
   └──────────────────────────┘
        SLOWEST, LARGEST
```
Data flows **up** to be worked on and **down** to be stored. The CPU is thousands of times faster than RAM, so cache exists to hide that gap.

---

# 4. Step-by-Step Explanation

### Step 1 — A variable in memory (the full lifecycle)

Consider C:
```c
int x = 65;
```
```
1. The COMPILER sees type `int` (4 bytes on most systems) → reserves 4 bytes.
2. It picks an address, say 0x1000, to hold x.
3. It generates instructions to write 65's bits into those bytes:
      0x1000: 41 00 00 00   (65 little-endian; 0x41=65, rest zero)
4. From now on, the NAME "x" is just a human label. The machine code
   only knows "the 4 bytes at 0x1000". The name is gone at runtime.
```

### Step 2 — How the compiler decides data types

> **❓ How does the compiler decide data types?** In **statically typed** languages (C, Java, Dart), *you* declare the type (`int`, `float`, `char`), and the compiler uses that to:
> - decide **how many bytes** to reserve (`char`=1, `int`=4, `double`=8),
> - decide **how to interpret** those bytes (two's complement int? IEEE 754 float? — lessons 03/05),
> - pick **which machine instructions** to emit (integer-add vs float-add are *different* CPU instructions!),
> - **check for errors** at compile time (can't add a string to an int).
>
> The type is a **compile-time promise**. Once compiled, the type largely disappears — the machine code just manipulates bytes with the instructions the compiler chose. **This is why C is fast: type-checking and layout happen once, up front.**

### Step 3 — How memory "knows" a byte's data type

> **❓ How does memory know what data type something is?** **It doesn't.** RAM is type-blind — every address just holds a byte. The type information lives:
> - in C/Java/Dart: **at compile time**, baked into the instructions (memory itself stores no type).
> - in Python/JS: **at runtime**, stored as extra metadata *alongside* the value (a type tag in the object header).
>
> So "does memory know the type?" → No. Either the compiler remembered it (static languages) or the runtime attaches a tag to the value (dynamic languages).

### Step 4 — How Python knows a variable is an integer

> **❓ How does Python know a variable is an integer?** Python variables don't have types — **objects do**. When you write `x = 65`:
```
1. Python creates an integer OBJECT in memory. That object is NOT just 4 bytes —
   it's a struct containing:
      - a TYPE POINTER  → points to the "int" type
      - a reference count (for garbage collection)
      - the actual value bits (65)
2. The name `x` is a reference (pointer) to that object.
3. When you do x + 1, Python:
      - follows x to the object,
      - reads its TYPE POINTER → sees "int",
      - calls the int type's addition routine.
```
> So Python "knows" `x` is an int because the **object carries a type tag**, checked *at runtime* on every operation. This flexibility (a variable can later point to a string) costs speed and memory — every int is a full object, not a bare 4 bytes.

### Step 5 — How C differs from Python (the core contrast)

> **❓ How does C differ from Python?**

| Aspect | C (static, compiled) | Python (dynamic, interpreted) |
|--------|----------------------|-------------------------------|
| Type known | at **compile time** (you declare it) | at **runtime** (object carries tag) |
| `int x = 65` in memory | bare **4 bytes** (`41 00 00 00`) | a **whole object** (~28 bytes: type ptr + refcount + value) |
| Type checking | before running (compile error) | while running (may crash mid-execution) |
| Speed | very fast (direct machine code) | slower (interpreter checks type every op) |
| Flexibility | rigid (x is always int) | flexible (x can become a string later) |
| Closeness to hardware | very close (you manage bytes/pointers) | far (bits fully hidden) |

```
C:        x ──▶ [41 00 00 00]                    (4 raw bytes at an address)

Python:   x ──▶ [PyObject: type=int | refs=1 | value=65 | ...]   (a tagged object)
```
This single contrast explains most performance and safety differences between the two languages.

### Step 6 — How languages hide binary (the abstraction ladder)

> **❓ How do programming languages hide binary?** Each language is a **layer of abstraction** over bits. Higher layers hide more:

```
   Python / JS / Dart   ← objects, garbage collection, no manual memory. Bits fully hidden.
        │  (interpreter / VM translates to lower level)
        ▼
   C / C++ / Rust       ← you see bytes, pointers, sizes, but write readable code.
        │  (compiler translates to machine code)
        ▼
   Assembly             ← human-readable names for CPU instructions (MOV, ADD).
        │  (assembler maps 1:1 to opcodes)
        ▼
   Machine code         ← raw binary instructions the CPU decodes. THE ACTUAL BITS.
        │
        ▼
   Transistors / voltage ← physical reality (lesson 01).
```
Every line of Python is, after many translation steps, **binary machine instructions** operating on **binary data**. The language is a convenience for humans; the CPU only ever runs bits.

### Step 7 — How the OS interacts with binary

> **❓ How does the OS interact with binary?** The **Operating System** (Windows, Linux, macOS) is itself a program (in binary) with special privileges. It sits between your program and the hardware:
> - **Loads programs:** reads your program's binary file (`.exe`, ELF) from disk into RAM and sets the PC to its first instruction.
> - **Manages memory:** decides which physical RAM addresses your program gets (**virtual memory** — the OS gives each program its own fake address space and translates to real addresses).
> - **Schedules the CPU:** decides which program's instructions the CPU runs next (this is the gateway to **Processes** and **Threads** — the next topics!).
> - **Mediates hardware:** your program can't touch the disk/network/screen directly; it asks the OS via **system calls**, and the OS does it safely.
>
> So raw binary data flows: **your program's bits → OS-managed memory → CPU → back**, all supervised by the OS to keep programs isolated and safe.

---

# 5. Visual Diagrams

### The full machine (where every earlier lesson's bits live)

```
   ┌─────────────────────────── CPU ───────────────────────────┐
   │   Control Unit  │  ALU (add/sub/bitwise) │  Registers      │
   │   (decodes)     │  (lesson 03)           │  PC, IR, R0..Rn │
   └────────┬──────────────────┬───────────────────┬───────────┘
            │  ADDRESS BUS      │   DATA BUS         │  CONTROL BUS
   ┌────────▼───────────────────▼───────────────────▼───────────┐
   │                        CACHE (L1/L2/L3)                      │
   ├──────────────────────────────────────────────────────────── ┤
   │                        RAM  (billions of addressed bytes)    │
   │   0x1000: 41 00 00 00   ← the int 65 from Step 1            │
   └──────────────────────────────────────────────────────────── ┘
            │
   ┌────────▼──────┐
   │  SSD / Disk   │  ← programs & files live here until loaded
   └───────────────┘
```

### Bitwise operations at a glance

```
   AND (&)  : 1 only if BOTH bits are 1     1100 & 1010 = 1000
   OR  (|)  : 1 if EITHER bit is 1          1100 | 1010 = 1110
   XOR (^)  : 1 if bits DIFFER              1100 ^ 1010 = 0110
   NOT (~)  : flip every bit                ~1100      = ...0011 (width-dependent)
   << (left shift) : ×2 per shift           0001 << 3  = 1000  (1→8)
   >> (right shift): ÷2 per shift           1000 >> 2  = 0010  (8→2)
```

---

# 6. Examples

### Bitwise operations — worked bit by bit
```
   A = 12 = 1 1 0 0
   B = 10 = 1 0 1 0

   A & B:   1 1 0 0
            1 0 1 0
            -------
            1 0 0 0  = 8

   A | B  = 1 1 1 0  = 14
   A ^ B  = 0 1 1 0  = 6
   A << 1 = 1 1 0 0 0 = 24  (12 × 2)
   A >> 2 = 0 0 1 1   = 3   (12 ÷ 4)
```

### Real uses of bitwise ops (why engineers care)
```
- Check if a number is EVEN:      (n & 1) == 0    (last bit is 0)
- Multiply/divide by powers of 2: n << 3 (×8),  n >> 1 (÷2)  — faster than * /
- FLAGS packed in one int:        permissions = READ | WRITE   (1|2 = 3)
- Test a flag:                    if (permissions & WRITE) ...
- Set a bit:   x |= (1 << k)      Clear a bit: x &= ~(1 << k)   Toggle: x ^= (1<<k)
- Extract a color channel:        red = (pixel >> 16) & 0xFF    (lesson 06!)
```

### Fetch-decode-execute example (adding two variables)
```
Source:  c = a + b;   (a=5 at 0x100, b=3 at 0x104, c at 0x108)
Machine steps:
   FETCH  "load 0x100 into R1" → R1 = 5
   FETCH  "load 0x104 into R2" → R2 = 3
   FETCH  "add R1, R2 → R3"    → ALU computes 0101+0011=1000, R3 = 8
   FETCH  "store R3 into 0x108"→ RAM[0x108] = 8
```

---

# 7. Programming Connection

### Python (bitwise + inspecting the object model)
```python
print(12 & 10)          # 8
print(12 | 10)          # 14
print(12 ^ 10)          # 6
print(1 << 4)           # 16
print(id(x := 65))      # memory address of the int OBJECT
import sys
print(sys.getsizeof(65))   # ~28 bytes! (a full object, not 4 bytes)
```

### C (bits are bare; you control everything)
```c
int flags = 0;
flags |= (1 << 2);          // set bit 2
if (flags & (1 << 2)) { }   // test bit 2
printf("%zu\n", sizeof(int));  // 4  (bytes — the compiler's choice)
int *p = &flags;            // a POINTER: the raw address of flags
```

### JavaScript (bitwise forces 32-bit ints)
```javascript
12 & 10;      // 8
1 << 4;       // 16
5 & 1;        // 1 (odd)
// note: JS numbers are 64-bit float, but bitwise ops convert to 32-bit int first
```

### Dart
```dart
print(12 & 10);   // 8
print(1 << 4);    // 16
print(0xABCDEF >> 16 & 0xFF);  // extract a byte (=0xAB=171)
```

> **Unifying idea:** bitwise operators are **thin wrappers over the CPU's actual bit instructions** (the ALU logic gates from lesson 03). They're the same across languages because they map directly to hardware.

---

# 8. Memory Representation

`int x = 65;` in C on a little-endian 64-bit machine:
```
Address   Byte   Bits         Note
0x1000    41     0100 0001    low byte (65)
0x1001    00     0000 0000
0x1002    00     0000 0000
0x1003    00     0000 0000    (4 bytes total for int; little-endian)
```

The **same value** `x = 65` in Python (conceptual object layout):
```
Address     Contents                         Note
0x5A00      pointer to int type object       "this is an int"
0x5A08      reference count = 1              (garbage collection)
0x5A10      digit array holding 65           the actual value
(name `x` elsewhere holds 0x5A00 — a pointer to this object)
```
> The contrast is the whole story of Step 5: C stores **4 raw bytes**; Python stores a **tagged object** many times larger. Memory itself is type-blind in both cases — the difference is *where the type lives*.

---

# 9. Common Misconceptions

**❌ "The CPU understands numbers and letters."**
✅ The CPU only moves/compares/adds bits per instructions. All meaning is imposed by the program. It never "knows" 65 vs 'A'.

**❌ "Variables have types."**
✅ In C, *the code/compiler* tracks types (memory doesn't). In Python, *objects* have types, not variable names. A variable is just a name/reference.

**❌ "Memory stores the data type alongside every value."**
✅ Only dynamically-typed runtimes (Python/JS) tag values at runtime. In C, raw memory has no type info at all.

**❌ "`x << 1` is the same as `x * 1`."**
✅ `<<` shifts bits: `x << 1` = `x × 2`. `x << 3` = `x × 8`. It's multiply/divide by powers of 2, and it's very fast.

**❌ "Bitwise `~5` gives 5 with a minus sign."**
✅ `~` flips *all* bits (two's complement): `~5 == -6`. It's not negation; negation is flip **+1** (lesson 03).

**❌ "The OS runs the CPU / the OS executes my code."**
✅ The **CPU** executes all code (including the OS). The OS is just a privileged program that *schedules* and *supervises* which code runs and what resources it gets.

**❌ "Registers and RAM are the same, just different sizes."**
✅ Registers are *inside* the CPU (sub-nanosecond); RAM is external (~100× slower). The gap is why cache exists.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a register? What is RAM? How do they differ?
2. Compute `13 & 6`, `13 | 6`, `13 ^ 6`. *(4, 15, 11)*
3. What does `n << 2` do to a number? *(×4)*

**Intermediate**
4. Explain the fetch-decode-execute cycle.
5. How can you check if a number is even using one bitwise operation? *(`n & 1`)*
6. How does the CPU decide if bits are an instruction or data?

**Advanced**
7. How does C's memory layout of an `int` differ from Python's? Why is Python slower?
8. How does Python know a variable is an integer at runtime?
9. What does the OS do when it "runs" your program? (Loading, virtual memory, scheduling, syscalls.)
10. Why does `~5 == -6`, and how does this relate to two's complement?
11. Explain the memory hierarchy and why cache exists.

---

# 11. Practice Questions

**Conceptual**
1. Explain in one sentence why the same byte can be an instruction or data.
2. Why is static typing (C) generally faster than dynamic typing (Python)?

**Numerical / Binary**
3. Compute: `0b1010 & 0b0110`, `0b1010 | 0b0110`, `0b1010 ^ 0b0110`.
4. What is `1 << 10`? *(1024)*
5. Use bitwise ops to set bit 3 of `0b00000001`. *(0b00001001)*

**Output Prediction**
6. Python: `print(5 & 1, 6 & 1)` → ?
7. Python: `print(~0)` → ? *(-1)*

**Reasoning**
8. Why does moving data from RAM to a register cost far more time than a register-to-register operation?
9. If memory is type-blind, how does a C program avoid confusing an int for a float?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Compute `0b11001010 & 0b10101010` bit by bit.
2. Show that `x ^ x == 0` for any x (XOR a value with itself).
3. Extract the green channel from the 24-bit color `0x1E90FF` using shift+mask. *(`(0x1E90FF >> 8) & 0xFF = 0x90 = 144`)*
4. Trace fetch-decode-execute for `y = x - 2` (invent addresses).

---

# 13. Programming Exercises (Python)

**1 — Bit toolkit:**
```python
def get_bit(n, k):    return (n >> k) & 1
def set_bit(n, k):    return n | (1 << k)
def clear_bit(n, k):  return n & ~(1 << k)
def toggle_bit(n, k): return n ^ (1 << k)

print(get_bit(0b1010, 1))   # 1
print(bin(set_bit(0b1000, 0)))   # 0b1001
print(bin(clear_bit(0b1111, 2))) # 0b1011
```

**2 — Fast even/odd and power-of-2 check:**
```python
def is_even(n):        return (n & 1) == 0
def is_power_of_two(n): return n > 0 and (n & (n - 1)) == 0
print(is_even(10), is_power_of_two(16), is_power_of_two(18))  # True True False
```

**3 — Pack RGBA into one 32-bit int and unpack (connects to lesson 06):**
```python
def pack(r, g, b, a):   return (r << 24) | (g << 16) | (b << 8) | a
def unpack(v):          return ((v>>24)&0xFF, (v>>16)&0xFF, (v>>8)&0xFF, v&0xFF)
c = pack(255, 165, 0, 255)
print(hex(c))       # 0xffa500ff
print(unpack(c))    # (255, 165, 0, 255)
```

**4 — Inspect object sizes (see the C-vs-Python difference):**
```python
import sys
print(sys.getsizeof(0))      # ~24-28 bytes for the int OBJECT
print(sys.getsizeof(10**100))# grows! (arbitrary precision — lesson 03)
```

---

# 14. Debugging Exercises

**1 — Operator precedence with bitwise (very common bug):**
```python
if x & 1 == 0:      # ❌ parses as x & (1 == 0) = x & False = x & 0 !
if (x & 1) == 0:    # ✅ always parenthesize bitwise vs comparison
```

**2 — Signed shift surprise:**
```python
print(-8 >> 1)   # -4 in Python (arithmetic shift keeps sign)
# In C with unsigned vs signed types, >> behaves differently — know your type!
```

**3 — Assuming Python ints are fixed-size like C:**
```python
x = 1 << 64
print(x)   # 18446744073709551616 — Python just grows the int.
# In C, (1 << 64) on a 64-bit int is UNDEFINED BEHAVIOR (overflow, lesson 03).
```

**4 — Confusing `~` with negation:**
```python
print(~5)    # -6, NOT -5!  (~x == -(x+1) in two's complement)
print(-5)    # -5
```

---

# 15. Summary

- **RAM = billions of addressed bytes**, each bit a charged/empty capacitor (DRAM). **Registers** (inside CPU) and **cache** are faster, smaller SRAM. Data flows up the hierarchy to be worked on.
- The CPU runs the **fetch → decode → execute** cycle billions of times/sec. The **PC** points to the next instruction; the **ALU** does math/bitwise/logic; results go to registers or RAM.
- **The CPU never knows a byte's meaning** — instructions impose it. Bits are an instruction during FETCH, data during EXECUTE; 65-vs-'A' depends on which instruction touches the byte.
- **Bitwise operations** (`& | ^ ~ << >>`) manipulate individual bits and map directly to hardware; used for flags, fast ×/÷ by powers of 2, and packing/extracting fields (like color channels).
- **Compilers (C/Dart/Java)** decide types at compile time → reserve bytes, choose instructions, check errors → then the type mostly vanishes. **Memory is type-blind.**
- **Dynamic languages (Python/JS)** attach a **type tag to each object at runtime**; a variable is just a reference. This is why Python is flexible but slower and heavier (`sys.getsizeof(65)` ≈ 28 bytes vs C's 4).
- **Languages are layers of abstraction** over binary: Python → (VM/interpreter) → C → assembly → machine code → transistors.
- **The OS** loads program bits into RAM, manages (virtual) memory, schedules the CPU, and mediates hardware via system calls.

---

# 16. Key Takeaways

1. **The CPU is a fast, unthinking bit-manipulator; all meaning comes from the program.** (Now proven at the hardware level.)
2. **Type lives in the code (static) or in the object (dynamic) — never in raw memory.** This one idea explains C-vs-Python performance, safety, and flexibility.
3. **Bitwise ops are the programmer's direct handle on hardware** — master set/clear/test/toggle and shift-as-multiply.
4. **Every language ultimately becomes binary machine instructions** running the fetch-decode-execute cycle.
5. **The OS is the privileged supervisor** standing between your bits and the hardware — the doorway to the next topics.

---

# 17. Next Topic Connection

🎉 **You have completed the Understanding Binary journey.** You now know how *all* data becomes bits, how the CPU physically stores and processes those bits, how languages hide or expose them, and how the OS supervises it all.

The natural next layer is **hardware itself** — opening the machine to study the CPU, memory chips, buses, clock, and I/O devices in physical depth.

**Next folder: [Digital Logic](../04%20-%20Digital%20Logic/)** — where the abstract "CPU, RAM, registers, cache, bus" you've met here become concrete circuits (gates → adders → ALU → flip-flops). (Then **Computer Architecture** and **CPU Internals** open up the processor itself.)

After the hardware layer comes **Operating Systems**, then **Processes & Threads** — and notice how Step 7 of this lesson (the OS loading programs and scheduling the CPU) is *exactly* the door into those topics. Everything connects. You built the foundation stone; now you climb. 🧗

> **The through-line, complete:** Binary (what data *is*) → **you are here, having just linked it to** → Hardware (where data *lives*) → OS (who *controls* it) → Processes & Threads (how programs *use* it).

---

## Answers to Section 11
- **Q3:** `1010 & 0110`=`0010`(2); `1010 | 0110`=`1110`(14); `1010 ^ 0110`=`1100`(12).
- **Q4:** 1024.
- **Q5:** `0b00001001` (9).
- **Q6:** `1 0` (5 is odd → 1; 6 is even → 0).
- **Q7:** −1 (flipping all bits of 0 in two's complement).
- **Q8:** RAM is external and ~100× slower than the CPU; a register-to-register op happens inside the CPU in well under a nanosecond, while a RAM fetch travels the bus and waits on slower memory.
- **Q9:** The compiler remembers each variable's type and emits the correct instruction (integer-add vs float-add) and correct byte size; the type never needs to live in memory because it was resolved at compile time.
