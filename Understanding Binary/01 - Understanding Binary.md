# Understanding Binary — The Complete Guide

> **How to read this document:** Go top to bottom. Every section builds on the previous one. Do not skip the "why" — it is the whole point. Whenever you see a diagram, trace it slowly with your finger. Whenever you see binary, we explain *every bit*.

---

# 1. Definition

### What is Binary?

**Binary** is a number system that uses only **two symbols: `0` and `1`**.

That's it. Two symbols. Every single thing a computer does — every game, every video, every line of Python — is ultimately built out of patterns of `0`s and `1`s.

- A single `0` or `1` is called a **bit** (short for **b**inary dig**it**). This is the smallest unit of information a computer can hold.
- The word "binary" comes from *bi-* meaning **two** (like *bicycle* = two wheels).

> **New word — "bit":** A bit is one slot that can hold exactly one of two values: `0` or `1`. Nothing else. Not 2, not 7, not "hello". Just `0` or `1`.

### Why does binary exist? Why was it invented?

To answer this, we must ask a deeper question:

> **How does a computer physically store a number?**

A computer is made of electronic circuits. Inside those circuits, the only thing that physically exists is **electricity** — specifically, **voltage** (electrical pressure on a wire).

Now here is the key engineering problem. Electricity is *noisy and unreliable*:

- A wire might carry 3.0 volts, then drop to 2.97, then 3.04, then 2.91...
- Temperature, interference, and manufacturing imperfections make voltage **wobble constantly**.

Imagine we tried to store the digits `0` through `9` (the decimal system) directly as voltage:

```
Decimal digit  →  Voltage we'd assign
    0           →  0.0 V
    1           →  0.5 V
    2           →  1.0 V
    3           →  1.5 V
    ...
    9           →  4.5 V
```

The problem: if the wire is *supposed* to hold `2` (1.0 V) but noise pushes it to 1.3 V, is that a `2` or a `3`? The computer **cannot tell**. The gaps are too small. Errors everywhere.

**The brilliant solution:** Use only **TWO** states that are **far apart** and easy to tell apart:

```
State   →  Voltage range        →  Meaning
LOW     →  around 0 V (0–0.8V)   →  we call this  0
HIGH    →  around 5 V (2–5V)     →  we call this  1
```

Now noise doesn't matter. If the wire is supposed to be HIGH (5 V) and noise drops it to 4.2 V — it's *still clearly* HIGH. There is a huge safe gap in the middle. The computer can **reliably** tell the two states apart, billions of times per second, without mistakes.

> **This is the entire reason binary exists:**
> Two widely-separated states are *reliable* to store and detect in the physical world of electricity. Ten states are not.

Binary was formalized mathematically by **Gottfried Wilhelm Leibniz** in **1703**, long before computers. But it became the foundation of computing in the 1930s–1940s because it maps perfectly onto electrical switches (ON/OFF).

---

# 2. Real-world Analogy

### Analogy 1: The Light Switch

Think of a single **light switch** on your wall:

- Switch **OFF** = `0`
- Switch **ON** = `1`

One switch can only tell you one of two things: on or off. Not very useful alone.

But now imagine a **row of 8 light switches**:

```
Switch:   [ON] [OFF] [ON] [ON] [OFF] [OFF] [OFF] [ON]
Value:      1    0    1    1    0     0     0    1
```

Suddenly, this row of switches can represent **256 different patterns** (we'll prove this number later). Each unique pattern can *mean* something — a number, a letter, a color. This row of 8 switches is exactly what a computer calls a **byte**.

> **Why this analogy is perfect:** A computer's memory is literally made of billions of microscopic "switches" (called **transistors**) that are either ON or OFF. Binary is just the written form of "which switches are on."

### Analogy 2: Morse Code

Morse code sends messages using only **dots** and **dashes** — two symbols. With just two symbols, you can spell out *any* word in English. Binary is the same idea: with only `0` and `1`, you can represent *anything*, as long as everyone agrees what the patterns mean.

---

# 3. Internal Working

### What actually happens inside the computer?

Let's go layer by layer, from the physical world up to the number you see on screen.

**Layer 1 — The Transistor (the physical switch).**

> **New word — "transistor":** A transistor is a tiny electronic switch with no moving parts. A modern CPU chip (the size of a fingernail) contains **tens of billions** of them. Each one is either letting current flow (ON = `1`) or blocking it (OFF = `0`).

**Layer 2 — Voltage represents the bit.**

Each transistor's state shows up as a voltage on a wire:
```
Transistor ON   →  HIGH voltage (~5V or ~3.3V or ~1.2V in modern chips)  →  bit = 1
Transistor OFF  →  LOW  voltage (~0V)                                    →  bit = 0
```

**Layer 3 — Grouping bits into cells.**

A single bit is too small to be useful. So the computer groups **8 bits** together into a **byte**. Memory (RAM) is organized as a giant array of bytes, each with its own **address** (like house numbers on a street).

**Layer 4 — The CPU reads and interprets.**

The **CPU** (Central Processing Unit — the "brain") reads these bytes. But here is the crucial insight:

> **The same binary pattern can mean different things.** The bits `01000001` might mean the number `65`, OR the letter `'A'`, OR part of a machine instruction. **The meaning comes from context** — what the program *tells* the CPU to do with those bits.

This answers a question you should always be asking: *"How does the computer know `01000001` is a letter and not a number?"*
**Answer:** It doesn't know on its own. The **program's instructions** tell the CPU how to interpret each byte. The bits are just bits; the *meaning* is imposed by software.

---

# 4. Step-by-Step Explanation

Let's build understanding gradually. We'll start from decimal (the system you already know) and slowly move to binary.

### Step 1 — Understand what a "number system" really is

You've used the **decimal** system (base 10) your whole life. It uses 10 symbols: `0 1 2 3 4 5 6 7 8 9`.

Here is the secret you were never told: **the position of a digit determines its value.** This is called **place value**.

Take the number `237`:
```
   2        3        7
   |        |        |
hundreds   tens    ones
 (10²)    (10¹)   (10⁰)

= 2×100  +  3×10  +  7×1
= 200    +  30    +  7
= 237
```

Notice the powers of **10**: 10⁰=1, 10¹=10, 10²=100. That's why it's called **base 10**.

> **Key realization:** There is nothing magical about 10. Humans use base 10 because we have 10 fingers. A computer uses **base 2** because it has 2 states (on/off).

### Step 2 — Apply the same idea to binary (base 2)

Binary works *exactly* the same way, but with powers of **2** and only two symbols (`0`, `1`):

```
Place values in binary (right to left):
2⁷   2⁶   2⁵   2⁴   2³   2²   2¹   2⁰
128   64   32   16    8    4    2    1
```

### Step 3 — Convert a binary number to decimal (read the pattern)

Let's decode `10110010`. Write each bit under its place value:

```
Bit:      1    0    1    1    0    0    1    0
Place:  128   64   32   16    8    4    2    1
        ---  ---  ---  ---  ---  ---  ---  ---
Take:   128    0   32   16    0    0    2    0    ← only where bit = 1
```
Now add up the places where the bit is `1`:
```
128 + 32 + 16 + 2 = 178
```
So binary `10110010` = decimal `178`. **Every bit was accounted for.**

### Step 4 — Convert decimal to binary (the division method)

Let's convert decimal `178` back to binary. Repeatedly divide by 2 and record the **remainder**:

```
178 ÷ 2 = 89  remainder 0   ← least significant bit (rightmost)
 89 ÷ 2 = 44  remainder 1
 44 ÷ 2 = 22  remainder 0
 22 ÷ 2 = 11  remainder 0
 11 ÷ 2 =  5  remainder 1
  5 ÷ 2 =  2  remainder 1
  2 ÷ 2 =  1  remainder 0
  1 ÷ 2 =  0  remainder 1   ← most significant bit (leftmost)
```
Now read the remainders **from bottom to top**: `10110010`. ✅ It matches Step 3.

> **Why bottom-to-top?** The first remainder you get is the *smallest* place value (the 1s place). Each later division gives the next-bigger place. So the last remainder is the most significant bit.

### Step 5 — Understand the two "alternative" number systems used in programming

Because long binary strings are hard for humans to read, programmers use two shorthand systems:

- **Octal (base 8):** groups of 3 bits. Symbols `0–7`. (Less common today.)
- **Hexadecimal (base 16):** groups of 4 bits. Symbols `0–9` then `A B C D E F` (where A=10, B=11, ... F=15). **Very common** — you'll see it everywhere (colors like `#FF5733`, memory addresses like `0x7FFE`).

Why hex is loved: **one hex digit = exactly 4 bits.** So a byte (8 bits) = exactly **2 hex digits**. Clean.

```
Binary:  1011 0010
Hex:       B    2      →  0xB2   (and 0xB2 = 178 in decimal, same number!)
```

---

# 5. Visual Diagrams

### Diagram A — From decimal to what you see on screen

```
   Decimal number you type (e.g. 178)
              │
              ▼
   Converted to BINARY  → 10110010
              │
              ▼
   Stored in MEMORY (RAM) as 8 transistors:
     ON OFF ON ON OFF OFF ON OFF
              │
              ▼
   CPU FETCHES the byte over the BUS
              │
              ▼
   CPU DECODES + EXECUTES (does math on it)
              │
              ▼
   Result converted back to decimal for display
              │
              ▼
   OUTPUT on screen
```

### Diagram B — The memory/CPU hierarchy (where bits live)

```
        CPU (the brain — does the actual work)
         │
         ├── Registers   ← tiny, ultra-fast storage INSIDE the CPU
         │                 (holds the bits being worked on RIGHT NOW)
         │
         ├── Cache (L1/L2/L3) ← small, very fast, keeps recently-used bytes
         │
         ├── RAM         ← main memory, larger but slower
         │                 (billions of bytes, each with an address)
         │
         └── Disk/SSD    ← huge, permanent, but slowest
```

> **Read this as a speed/size tradeoff:** the closer to the CPU, the *faster* but *smaller*. Registers hold a few bytes and are lightning fast; disk holds terabytes but is slow. Bits flow *up* this pyramid to be worked on, and *down* to be stored.

### Diagram C — One byte, fully labeled

```
  Most Significant Bit (MSB)              Least Significant Bit (LSB)
         │                                          │
         ▼                                          ▼
       ┌───┬───┬───┬───┬───┬───┬───┬───┐
 Bit:  │ 1 │ 0 │ 1 │ 1 │ 0 │ 0 │ 1 │ 0 │
       └───┴───┴───┴───┴───┴───┴───┴───┘
Place: 128  64  32  16   8   4   2   1
```
- **MSB (Most Significant Bit):** the leftmost bit — it carries the *biggest* place value (128 here).
- **LSB (Least Significant Bit):** the rightmost bit — the *smallest* place value (1).

---

# 6. Examples

### Real-world example
A **light switch panel** in a room with 3 switches. Each on/off combination could turn on a different scene: `000` = all off, `111` = party mode, `101` = reading lamp + fan. Three switches → 2³ = **8 possible scenes**.

### Binary examples (decode each bit)
```
Binary 0000 0001 = 1        (only the 1s place is on)
Binary 0000 0010 = 2        (only the 2s place)
Binary 0000 0100 = 4        (only the 4s place)
Binary 0000 1000 = 8
Binary 0000 1111 = 8+4+2+1 = 15   (all four low bits on)
Binary 1111 1111 = 128+64+32+16+8+4+2+1 = 255  (max value in 1 byte)
```

### Memory example
Storing the number `5` in one byte of RAM at address `0x1000`:
```
Address    Binary Value    Meaning
0x1000     0000 0101       decimal 5  (4 + 1)
```

### Programming example
```python
x = 5           # you write decimal 5
# In memory it becomes: 00000101
print(bin(x))   # Python shows: 0b101  (the '0b' just means "this is binary")
```

### CPU example
When the CPU adds `2 + 3`, it does **binary addition**:
```
   0000 0010   (2)
 + 0000 0011   (3)
 -----------
   0000 0101   (5)
```
The CPU has a dedicated circuit called the **ALU** (Arithmetic Logic Unit) that adds these bits using logic gates — no decimal involved at all.

---

# 7. Programming Connection

The same concept — "numbers are stored as binary" — shows up in every language, but each hides it to a different degree.

### Python
```python
x = 10
print(bin(x))    # 0b1010   → binary representation
print(hex(x))    # 0xa      → hexadecimal
print(oct(x))    # 0o12     → octal
print(int('1010', 2))  # 10 → parse a binary string back to decimal
```
**What happens internally:** Python stores integers as objects, but at the lowest level the value `10` lives in memory as the bit pattern `...00001010`. `bin()` just formats those bits as text for you to read.

### C (closest to the metal)
```c
#include <stdio.h>
int main() {
    unsigned char x = 10;   // 'char' = exactly 1 byte (8 bits)
    printf("%d\n", x);      // 10
    // In memory, x is literally: 00001010
    return 0;
}
```
**What happens internally:** In C, you *choose* the size (`char`=1 byte, `int`=usually 4 bytes). The bits sit directly in RAM with no wrapper object. This is why C is "close to the hardware."

### JavaScript
```javascript
let x = 10;
console.log(x.toString(2));  // "1010"  → binary
console.log((0b1010));       // 10      → binary literal
```
**What happens internally:** JS numbers are 64-bit floating point, but for whole numbers it still boils down to binary bits in memory. `toString(2)` converts to a base-2 string.

### Dart
```dart
void main() {
  int x = 10;
  print(x.toRadixString(2)); // "1010"  → binary
  print(0xA);                // 10       → hex literal
}
```
**What happens internally:** Dart's `int` is a 64-bit integer (on native platforms). Same underlying binary storage.

> **The unifying truth across all four languages:** the *syntax* differs, but underneath, `10` is always the bit pattern `...00001010` in memory. The language is just a convenient human interface over binary.

---

# 8. Memory Representation

Let's store several values in RAM and show exactly what the bytes look like.

### Storing the number 65
```
Address    Binary Value    Meaning
0x2000     0100 0001       decimal 65   (64 + 1)
```

### Storing the character 'A'
Here's the twist — `'A'` uses the **same bits** as 65!
```
Address    Binary Value    Meaning (under ASCII rules)
0x2000     0100 0001       the letter 'A'
```

> **How does the computer know it's 'A' and not 65?**
> It doesn't — *by itself*. There is a standard called **ASCII** (a lookup table) that *agrees* `65` = `'A'`. If your program declared this byte as `char`, the code treats it as text `'A'`. If declared as `int`, it's the number `65`. **Same bits, different interpretation, chosen by the program.**

### Storing a multi-byte number (the integer 300)
`300` is too big for one byte (max 255), so it needs **2 bytes**:
```
300 in binary = 0000 0001 0010 1100

Address    Binary Value    Meaning
0x3000     0000 0001       high byte (256)
0x3001     0010 1100       low byte  (44)     → 256 + 44 = 300
```
> **This raises "endianness"** — the order in which multi-byte numbers are stored (which byte comes first in memory). You'll meet it deeply in the Computer Hardware topic. For now, just know: big numbers span multiple memory addresses.

---

# 9. Common Misconceptions

**❌ Misconception 1: "The first (leftmost) bit always means negative."**
✅ **Reality:** Only when a number is declared as **signed** does the leftmost bit act as a sign bit (this is called *two's complement*). If the number is **unsigned**, the leftmost bit is just the normal 128s place. So `1000 0001` is `129` if unsigned, but `-127` if signed. **The type declared in your program decides.** The bit itself has no built-in meaning.

**❌ Misconception 2: "Binary is a different kind of number — bigger or smaller than decimal."**
✅ **Reality:** Binary and decimal are just *two ways of writing the same number*. `1010` (binary) and `10` (decimal) are the **exact same quantity** — like how "10" and "ten" and "diez" all mean the same amount.

**❌ Misconception 3: "Computers convert everything to decimal internally to do math."**
✅ **Reality:** The opposite. Computers do **everything** in binary. Decimal only appears when *displaying* results to humans. The ALU adds, subtracts, and compares purely in binary.

**❌ Misconception 4: "A bit can store a small number like 5."**
✅ **Reality:** A single bit stores only `0` or `1`. To store `5` you need at least 3 bits (`101`). To store any value up to 255 you need 8 bits (a byte).

**❌ Misconception 5: "Kilobyte = 1000 bytes."**
✅ **Reality:** Traditionally in computing, 1 KB = **1024** bytes (2¹⁰), because memory is organized in powers of 2. (Storage marketers sometimes use 1000; the strict binary unit is now called a *kibibyte*, KiB.)

---

# 10. Frequently Asked Interview Questions

### Beginner
1. What is a bit? What is a byte? How many bits are in a byte?
2. Convert decimal `13` to binary. *(Answer: `1101`)*
3. Convert binary `1001` to decimal. *(Answer: `9`)*
4. Why do computers use binary instead of decimal?
5. What is the maximum value a single byte can hold? *(Answer: 255 unsigned)*

### Intermediate
6. What is the difference between signed and unsigned numbers?
7. Explain two's complement and why it's used for negative numbers.
8. Why do programmers use hexadecimal? How many bits does one hex digit represent?
9. How is the character `'A'` stored in memory? What is ASCII?
10. What does `bin(x)` do in Python, and what is happening under the hood?

### Advanced
11. What is endianness (big-endian vs little-endian) and when does it matter?
12. How does the CPU physically add two binary numbers? (Mention ALU and logic gates.)
13. How are floating-point numbers (like 3.14) stored in binary? (IEEE 754.)
14. Why is 1 KB equal to 1024 bytes and not 1000?
15. How many unique values can `n` bits represent, and why is it `2ⁿ`?

---

# 11. Practice Questions

### Conceptual Questions
1. In one sentence, explain why noise/reliability is the *real* reason binary won over decimal in hardware.
2. Explain what "place value" means and how it applies to both base 10 and base 2.
3. Why does the *same* byte sometimes mean a number and sometimes a letter?

### Numerical Questions
4. How many different values can 4 bits represent? 8 bits? 16 bits?
5. What is the largest number storable in 10 bits (unsigned)?

### Binary Conversion Questions
6. Decimal → Binary: `19`, `64`, `100`, `255`
7. Binary → Decimal: `1111`, `10000`, `10101010`, `11001100`
8. Binary → Hex: `11111111`, `10110010`
9. Hex → Decimal: `0xFF`, `0x1A`, `0x80`

### Output Prediction Questions
10. What does this print?
```python
print(int('1101', 2))
```
11. What does this print?
```python
print(bin(255))
```

### Reasoning Questions
12. If a color is written as `#FF0000`, and each pair of hex digits is one byte for Red, Green, Blue — what color is this and why? *(Hint: FF = 255 = maximum.)*
13. Explain why adding one more bit **doubles** the number of representable values.

> Answers to the numerical/conversion questions are at the bottom of this file. Try them **by hand** first.

---

# 12. Mini Exercises (solve manually — no computer)

1. Draw 8 empty boxes and write the place values (128…1) under them. Then fill in the bits for decimal `150`.
2. Without dividing, use the "subtract the biggest place value" method to convert `200` to binary:
   - Biggest place ≤ 200? 128. → 200−128=72, bit=1
   - 64 ≤ 72? yes → 72−64=8, bit=1... continue.
3. Count from `0000` to `1111` in binary out loud (0 through 15). Notice the pattern in the rightmost bit (it flips every step).
4. Convert `10110010` to hexadecimal by splitting into two groups of 4 bits.
5. Write your age in binary.

---

# 13. Programming Exercises (Python)

Try these in a `.py` file or the Python REPL.

**Exercise 1 — Build your own decimal→binary converter (no `bin()` allowed):**
```python
def to_binary(n):
    if n == 0:
        return "0"
    bits = ""
    while n > 0:
        bits = str(n % 2) + bits   # prepend the remainder
        n = n // 2
    return bits

print(to_binary(178))   # expected: 10110010
```

**Exercise 2 — Build your own binary→decimal converter (no `int(x,2)` allowed):**
```python
def to_decimal(binary_str):
    value = 0
    for ch in binary_str:
        value = value * 2 + int(ch)   # shift left and add
    return value

print(to_decimal("10110010"))   # expected: 178
```

**Exercise 3 — Show the byte for any character:**
```python
ch = 'A'
code = ord(ch)              # ASCII/Unicode code point
print(code)                 # 65
print(format(code, '08b'))  # 01000001  (padded to 8 bits)
```

**Exercise 4 — Count how many `1` bits are in a number (this is a real interview question, "popcount"):**
```python
def count_ones(n):
    count = 0
    while n > 0:
        count += n & 1   # check the last bit
        n = n >> 1       # shift right to drop it
    return count

print(count_ones(178))   # 178 = 10110010 → four 1s
```

---

# 14. Debugging Exercises (common mistakes explained)

**Mistake 1 — Confusing the binary *string* with the binary *value*.**
```python
x = bin(10)      # this is the STRING "0b1010", not a number!
print(x + 1)     # ❌ TypeError: can't add int to str
```
✅ **Fix:** `bin()` returns text for display. Keep the integer if you want to compute: `x = 10; print(x + 1)`.

**Mistake 2 — Forgetting to specify base when parsing.**
```python
print(int("1010"))       # ❌ gives 1010 (interpreted as decimal!)
print(int("1010", 2))    # ✅ gives 10  (interpreted as binary)
```
✅ **Lesson:** `int()` defaults to base 10. Always pass the base when the string is binary/hex.

**Mistake 3 — Assuming a byte can hold any number.**
```c
unsigned char x = 255;
x = x + 1;    // ❌ wraps around to 0! (overflow)
```
✅ **Explanation:** 255 is `11111111`. Adding 1 needs a 9th bit, but a byte only has 8. The extra bit is lost, so it wraps to `00000000` = 0. This is called **integer overflow** — a famous source of bugs and security holes.

**Mistake 4 — Mixing up bit-shift and multiplication mentally.**
```python
print(1 << 3)   # 8, NOT 6.  (1 shifted left 3 places = 1000 = 8 = 2³)
```
✅ **Lesson:** `x << n` means "shift bits left by n," which equals `x × 2ⁿ`. It's not `x × n`.

---

# 15. Summary

- Computers physically store data as **voltage** in **transistors** (switches that are ON or OFF).
- Two states are used because they are **reliable** despite electrical noise — this is *why binary exists*.
- A **bit** = one `0`/`1`. **8 bits = 1 byte.** A byte holds 0–255 (unsigned).
- Binary is **base 2**, using place values that are **powers of 2** (…128, 64, 32, 16, 8, 4, 2, 1), exactly like decimal uses powers of 10.
- Convert **decimal→binary** by repeated division by 2 (read remainders bottom-up); **binary→decimal** by summing the on-bits' place values.
- **Hexadecimal** (base 16) is shorthand: 1 hex digit = 4 bits, 1 byte = 2 hex digits.
- **The same bits can mean different things** — number, letter, or instruction — depending on how the *program* interprets them. The computer imposes meaning through software (e.g., the ASCII table).
- The leftmost bit is only a "sign" when the number is **signed**; otherwise it's just the largest place value.
- **n bits → 2ⁿ possible values.** Each extra bit **doubles** the range.

---

# 16. Key Takeaways

1. **Binary exists for physical reliability**, not because it's mathematically special.
2. **Bits are meaningless until a program gives them meaning.** Always ask *"how is this byte being interpreted?"*
3. **Everything is binary underneath** — text, images, code, decimals. Higher-level languages just hide it.
4. **Place value is the universal rule** for all number systems; only the base changes.
5. **n bits = 2ⁿ values** is the single most important formula in this topic.
6. Hardware (transistors → voltage → bits → bytes → CPU) is a **stack of interpretations**, each layer trusting the one below.

---

# 17. Next Topic Connection

You now understand *what* bits are and *why* binary exists. The natural next questions are:

- *"Where exactly do these transistors live, and what physical components hold and move the bits?"*
- *"What is the CPU, RAM, cache, and the bus that carries bits between them?"*

That is exactly the next topic: **Computer Hardware**. There, we'll open up the machine and see the **physical homes** of the bits you just learned about — how the CPU, registers, cache, RAM, and buses are wired together, and how a byte physically travels from memory into the CPU to be worked on (the **Fetch → Decode → Execute** cycle).

After Hardware, we climb one more layer to the **Operating System** — the master program that decides *which* bits get to use the CPU and memory, and when.

> **The through-line of this whole journey:** Binary (what data *is*) → Hardware (where data *lives*) → OS (who *controls* the hardware) → Processes & Threads (how *programs* use it all). Each topic is one layer up from the last. You just laid the foundation stone. 🧱

---

## Answers to Section 11 (check yourself)

- **Q4:** 4 bits → 16 values; 8 bits → 256; 16 bits → 65,536.
- **Q5:** 10 bits max = 2¹⁰ − 1 = **1023**.
- **Q6:** 19=`10011`, 64=`1000000`, 100=`1100100`, 255=`11111111`.
- **Q7:** 1111=15, 10000=16, 10101010=170, 11001100=204.
- **Q8:** 11111111=`0xFF`, 10110010=`0xB2`.
- **Q9:** 0xFF=255, 0x1A=26, 0x80=128.
- **Q10:** `13`. **Q11:** `0b11111111`.
- **Q12:** Pure **red** — Red byte is FF (255, max), Green=00, Blue=00.
- **Q13:** Because each new bit adds a new place value equal to the *sum of all previous places + 1*, effectively giving every existing pattern a `0` and a `1` version → the count doubles.
