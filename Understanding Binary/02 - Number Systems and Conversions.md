# Number Systems & Conversions — Bits, Bytes, Nibbles, Decimal, Binary, Octal, Hex

> **Prerequisite:** [01 - Understanding Binary](./01%20-%20Understanding%20Binary.md). This lesson goes deeper into *all four number systems* and how to convert between any of them fluently.

---

# 1. Definition

### What is a "number system"?

A **number system** (or *numeral system*) is an agreed-upon set of symbols and rules for writing numbers. The single most important property of a number system is its **base** (also called *radix*).

> **New word — "base / radix":** The base is *how many distinct symbols* the system uses before it must "carry over" to a new column. Base 10 uses 10 symbols (0–9). Base 2 uses 2 (0–1). Base 16 uses 16 (0–9, A–F).

The four systems you must know as a software engineer:

| Name | Base | Symbols | Where you see it |
|------|------|---------|------------------|
| **Binary** | 2 | `0 1` | The machine's true language; flags, masks |
| **Octal** | 8 | `0–7` | Unix file permissions (`chmod 755`) |
| **Decimal** | 10 | `0–9` | Everyday human numbers |
| **Hexadecimal** | 16 | `0–9 A–F` | Memory addresses, colors, byte dumps |

### The units of binary data (this is the "why 8 bits" section)

| Unit | Size | Holds |
|------|------|-------|
| **Bit** | 1 binary digit | `0` or `1` |
| **Nibble** | **4 bits** | 0–15 (exactly one hex digit) |
| **Byte** | **8 bits** | 0–255 (or one character) |
| **Word** | CPU-dependent (16/32/64 bits) | one "natural" unit the CPU processes at once |

> **New word — "nibble":** Half a byte = 4 bits. The name is a pun ("a small bite"). A nibble matters because **1 nibble = exactly 1 hexadecimal digit** — this is why hex and binary convert so cleanly.

### ❓ Why 8 bits in a byte?

This is a famous "why." The answer is **historical + practical**, not a law of physics:

1. **Text was the killer app.** Early computers needed to store characters (letters, digits, punctuation). English text needs roughly 100+ symbols. **7 bits** gives 128 symbols (enough for ASCII), and adding **1 more bit** for error-checking/extension gave **8**.
2. **8 is a power of 2** (2³). Powers of 2 make hardware addressing and bit-manipulation clean (you can split a byte into two nibbles, or address bits with 3 bits).
3. **IBM's System/360 (1964)** standardized the 8-bit byte commercially, and the industry followed.

Earlier machines actually used 6-bit and 7-bit bytes! 8 won because it comfortably held one character *and* was a tidy power of 2. So the "byte" is really "the number of bits needed to store one character," which converged on 8.

---

# 2. Real-world Analogy

### The odometer analogy (understanding base and carrying)

Picture a car **odometer** — those spinning number wheels.

- A **decimal** odometer: each wheel has digits 0–9. When a wheel passes 9, it flips to 0 and *carries* +1 to the wheel on its left. `...0099` → `...0100`.
- A **binary** odometer: each wheel has only 0 and 1. It carries *much* more often. Counting up: `00 → 01 → 10 → 11 → 100`.
- A **hex** odometer: each wheel goes `0..9,A,B,C,D,E,F` before carrying. `...09 → ...0A → ...0F → ...10`.

> **The insight:** *All* number systems are odometers. The only difference is **how many digits each wheel has before it rolls over and carries.** That number is the base.

### The "boxes of eggs" analogy for grouping bits

Bits are like single eggs. A **nibble** is a half-carton (4). A **byte** is a full carton (8). Hexadecimal is like counting in half-cartons — one hex digit describes exactly one half-carton (4 eggs/bits) at a glance.

---

# 3. Internal Working

### Why the computer only *natively* has binary — and hex/octal are human conveniences

Inside the machine, there is **only binary** (voltages). Octal and hexadecimal do **not exist in hardware**. They are purely **notations for humans** to read binary more easily.

Here's the mechanism that makes them work — **grouping**:

```
The raw bits in memory:   1 0 1 1 0 0 1 0

Group into NIBBLES (4 bits) for HEX:
   1011   0010
     B      2      →  humans write 0xB2

Group into TRIADS (3 bits) for OCTAL:
  10 110 010   →  (pad left)  010 110 010
    2   6   2                   2   6   2   →  humans write 0o262
```

> **Why hex groups by 4 and octal by 3?** Because 16 = 2⁴ (4 bits) and 8 = 2³ (3 bits). When the base is a *power of 2*, each digit maps to a fixed clean block of bits — no arithmetic needed, just look up the block. That's why converting binary↔hex is *instant* but binary↔decimal requires actual division (10 is not a power of 2).

---

# 4. Step-by-Step Explanation

We'll master **every** conversion direction. There are really only a few core skills; everything else combines them.

### Skill A — Binary → Decimal (expand place values)

Decode `110101`:
```
Bit:      1    1    0    1    0    1
Place:   32   16    8    4    2    1
Take:    32 + 16 + 0 + 4 + 0 + 1  = 53
```

### Skill B — Decimal → Binary (repeated division by 2)

Convert `53`:
```
53 ÷ 2 = 26 r 1   (LSB)
26 ÷ 2 = 13 r 0
13 ÷ 2 =  6 r 1
 6 ÷ 2 =  3 r 0
 3 ÷ 2 =  1 r 1
 1 ÷ 2 =  0 r 1   (MSB)
Read bottom→top: 110101 ✅
```

**Alternative (subtraction method), often faster by hand:** Subtract the largest power of 2 that fits, repeat.
```
53 − 32 = 21   → 32s bit = 1
21 − 16 =  5   → 16s bit = 1
 5 − 4  =  1   →  8s=0, 4s=1
 1 − 1  =  0   →  2s=0, 1s=1
→ 110101 ✅
```

### Skill C — Binary → Hex (group by 4, right to left)

Convert `11010110`:
```
Split: 1101   0110
       13→D    6→6
Result: 0xD6
```
*(Reference: A=10, B=11, C=12, D=13, E=14, F=15)*

### Skill D — Hex → Binary (expand each digit to 4 bits)

Convert `0x2F`:
```
2 → 0010
F → 1111
Result: 0010 1111
```

### Skill E — Binary → Octal (group by 3, right to left)

Convert `11010110`:
```
Pad to multiple of 3:  011 010 110
                        3   2   6
Result: 0o326
```

### Skill F — Decimal → Hex (divide by 16)

Convert `700`:
```
700 ÷ 16 = 43 r 12 (C)   (LSB digit)
 43 ÷ 16 =  2 r 11 (B)
  2 ÷ 16 =  0 r  2 (2)   (MSB digit)
Read bottom→top: 0x2BC
Check: 2×256 + 11×16 + 12 = 512 + 176 + 12 = 700 ✅
```

### Skill G — Going through binary as a "hub"

For any awkward conversion (e.g., octal → hex), the easy route is:
```
Octal → BINARY → Hex
```
Example `0o57` → binary: `101 111` → regroup by 4: `0010 1111` → `0x2F`.

> **Rule of thumb:** When converting between two powers-of-2 bases (2, 8, 16), **always hop through binary**. It's faster and error-proof.

---

# 5. Visual Diagrams

### The universal place-value machine

```
          BASE b, digits d3 d2 d1 d0
          value = d3·b³ + d2·b² + d1·b¹ + d0·b⁰

  Decimal (b=10):  7  0  0   = 7·100 + 0·10 + 0·1     = 700
  Binary  (b=2):   1 0 1 1   = 1·8 + 0·4 + 1·2 + 1·1  = 11
  Octal   (b=8):   2  6  2   = 2·64 + 6·8 + 2·1       = 178
  Hex     (b=16):  B  2      = 11·16 + 2·1            = 178
```
> Notice: `10110010` binary = `0o262` = `0xB2` = `178` decimal. **Four different spellings of the exact same quantity.**

### The clean binary↔hex↔octal map (one byte)

```
   Bits:   1 0 1 1   0 0 1 0
            └──┬──┘   └──┬──┘
             nibble    nibble
              B          2         →  HEX  = B2

   Bits:  1 0   1 1 0   0 1 0     (regrouped in 3s from right, padded)
          0 1 0 1 1 0 0 1 0
          └┬┘ └─┬─┘ └─┬─┘
           2    6     2            →  OCTAL = 262
```

---

# 6. Examples

**Real-world (Unix permissions — octal in the wild):**
```
chmod 755 file.sh
   7 = 111 = rwx  (owner: read+write+execute)
   5 = 101 = r-x  (group: read+execute)
   5 = 101 = r-x  (others: read+execute)
```
Each octal digit is exactly 3 permission bits. That's *why* Unix chose octal here.

**Real-world (hex color):** `#1E90FF` = `1E`=30 red, `90`=144 green, `FF`=255 blue → "Dodger Blue".

**Binary example (counting 0–15 in all bases):**
```
Dec Bin   Oct Hex        Dec Bin   Oct Hex
 0  0000   0   0          8  1000  10   8
 1  0001   1   1          9  1001  11   9
 2  0010   2   2         10  1010  12   A
 3  0011   3   3         11  1011  13   B
 4  0100   4   4         12  1100  14   C
 5  0101   5   5         13  1101  15   D
 6  0110   6   6         14  1110  16   E
 7  0111   7   7         15  1111  17   F
```

**Memory example (a hex dump — what real debuggers show):**
```
Address    Hex bytes            ASCII
0x1000     48 65 6C 6C 6F        Hello
```
Each pair (`48`) is one byte in hex. `0x48` = 72 = `'H'`.

---

# 7. Programming Connection

### Python
```python
n = 178
print(bin(n))   # 0b10110010
print(oct(n))   # 0o262
print(hex(n))   # 0xb2

# parse FROM any base:
print(int("10110010", 2))  # 178
print(int("262", 8))       # 178
print(int("b2", 16))       # 178

# format WITH padding:
print(format(178, '08b'))  # 10110010
print(format(178, '04x'))  # 00b2
```

### C
```c
int n = 0xB2;        // hex literal
int m = 0262;        // OCTAL literal (leading 0!) = 178
int b = 0b10110010;  // binary literal (GCC/C23)
printf("%d %o %x\n", n, n, n);  // 178 262 b2
```
> **Gotcha:** In C, a leading `0` means octal! `int x = 010;` is **8**, not 10. Classic bug.

### JavaScript
```javascript
let n = 178;
n.toString(2);   // "10110010"
n.toString(16);  // "b2"
parseInt("b2", 16); // 178
0o262; 0xB2; 0b10110010; // all = 178
```

### Dart
```dart
178.toRadixString(2);  // "10110010"
178.toRadixString(16); // "b2"
int.parse("b2", radix: 16); // 178
0xB2; // 178
```

> **Unifying idea:** every language stores `178` as the *same bits* `10110010`. `bin/hex/oct/toString/toRadixString` are just **formatters** that render those bits as text in a chosen base.

---

# 8. Memory Representation

Storing `178` in one byte at address `0x4000`:
```
Address   Binary Value   Hex   Oct   Meaning
0x4000    1011 0010      B2    262   decimal 178
```

Storing the two-byte value `700` (`0x02BC`):
```
Address   Binary Value   Hex   Meaning
0x4000    0000 0010      02    high byte
0x4001    1011 1100      BC    low byte    → 0x02BC = 700
```
> The *decimal* 700 is a human view. In RAM it is literally two bytes of bits. The debugger shows you hex because hex ↔ bits is lossless and compact.

---

# 9. Common Misconceptions

**❌ "Hexadecimal is stored differently in memory than binary."**
✅ There is no "hex in memory." Memory is only bits. Hex is a *display format*. `0xB2` and `10110010` occupy the identical transistors.

**❌ "A nibble is rarely useful."**
✅ A nibble = 1 hex digit. Every time you read a hex dump or a color code, you're reading nibbles. It's the bridge unit.

**❌ "Leading zeros change the value."**
✅ `0000 0101` = `101` = 5. Leading zeros only affect *width/padding*, not value — **except** in source code where a leading `0` may signal octal (C/older JS).

**❌ "Octal is obsolete."**
✅ It survives in Unix permissions (`chmod`) and some legacy formats. Less common, but not dead.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. How many bits in a nibble? A byte? How many values can each hold?
2. Convert `0x1F` to decimal. *(31)*
3. Convert `27` decimal to binary. *(11011)*

**Intermediate**
4. Why is hex used so widely in programming instead of decimal?
5. Convert `10111011` to hex and to octal. *(0xBB, 0o273)*
6. Why does one hex digit equal exactly 4 bits?

**Advanced**
7. Why did the byte settle on 8 bits historically?
8. In C, what is the value of `010` and why? *(8 — octal literal)*
9. Convert `0o644` (a file permission) to its rwx meaning. *(rw-r--r--)*

---

# 11. Practice Questions

**Conceptual**
1. Explain in one line why binary↔hex is instant but binary↔decimal is not.
2. What is the difference between a bit, nibble, byte, and word?

**Numerical**
3. How many nibbles in a 32-bit word? *(8)* How many bytes? *(4)*

**Conversion**
4. Decimal→Hex: `255`, `4096`, `1000`
5. Hex→Binary: `0x3C`, `0xA5`, `0xFF`
6. Binary→Octal: `110011`, `10101010`
7. Octal→Decimal: `0o17`, `0o777`

**Output Prediction**
8. `print(int("777", 8))` → ?
9. `print(hex(4096))` → ?

**Reasoning**
10. Why does grouping bits in 3s give octal but in 4s give hex?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Convert your birth year to binary, then to hex.
2. Take `0xCAFE`, expand each hex digit to 4 bits, then read the full 16-bit binary.
3. Do a hex dump by hand: write `"Hi"` as two ASCII bytes in hex. *(H=0x48, i=0x69)*
4. Convert `0o325` to hex by hopping through binary.

---

# 13. Programming Exercises (Python)

**1 — Universal base converter (no built-ins):**
```python
DIGITS = "0123456789ABCDEF"
def to_base(n, base):
    if n == 0: return "0"
    out = ""
    while n > 0:
        out = DIGITS[n % base] + out
        n //= base
    return out

print(to_base(178, 2))   # 10110010
print(to_base(178, 8))   # 262
print(to_base(178, 16))  # B2
```

**2 — Hex dump a string:**
```python
def hexdump(s):
    return " ".join(format(ord(c), "02X") for c in s)
print(hexdump("Hello"))  # 48 65 6C 6C 6F
```

**3 — Parse any base back to int (no int(x,b)):**
```python
def from_base(s, base):
    DIGITS = "0123456789ABCDEF"
    value = 0
    for ch in s.upper():
        value = value * base + DIGITS.index(ch)
    return value
print(from_base("B2", 16))  # 178
```

---

# 14. Debugging Exercises

**1 — The leading-zero octal trap (C/JS):**
```c
int minutes = 09;  // ❌ compile error / wrong: '9' is not a valid octal digit
```
✅ Fix: drop the leading zero → `int minutes = 9;`. Leading `0` = octal mode.

**2 — Forgetting base in parsing:**
```python
port = int("0x1F")   # ❌ ValueError
port = int("0x1F", 16)  # ✅ 31   (or int("1F",16))
```

**3 — Confusing width with value:**
```python
# These are the SAME number, different display width:
format(5, '08b')  # '00000101'
format(5, '03b')  # '101'
# The leading zeros do NOT change the value 5.
```

---

# 15. Summary

- **Base/radix** = how many symbols before carrying. Binary 2, Octal 8, Decimal 10, Hex 16.
- **Bit → nibble (4) → byte (8) → word (16/32/64).** 1 nibble = 1 hex digit; 1 byte = 2 hex digits.
- **8 bits/byte** won for historical (fits a character) + practical (power of 2) reasons.
- **Hex & octal are human notations** for binary — they don't exist in hardware. They work by *grouping* bits (4 for hex, 3 for octal) because 16 and 8 are powers of 2.
- Master these skills: binary↔decimal (division/place value), binary↔hex/octal (grouping), and **hop through binary** between power-of-2 bases.

---

# 16. Key Takeaways

1. All number systems are the *same place-value machine*; only the base differs.
2. **Powers-of-2 bases convert to binary by pure grouping** — no arithmetic. That's why hex rules programming.
3. A number's *value* is independent of the base you write it in. `178 = 0xB2 = 0o262 = 10110010b`.
4. In memory there is **only binary**; everything else is a lens for humans.

---

# 17. Next Topic Connection

You can now read and write numbers in any base and convert freely. But so far every number has been **positive**. Real programs need **negative numbers**, and they need to **add, subtract, and detect overflow**.

Next: **[03 - Binary Arithmetic & Signed Numbers](./03%20-%20Binary%20Arithmetic%20and%20Signed%20Numbers.md)** — how the CPU actually does math on bits, how negative numbers are encoded (sign bit, one's complement, **two's complement**), and what happens when a result is too big to fit (**overflow/underflow**).

---

## Answers to Section 11
- **Q4:** 255=`0xFF`, 4096=`0x1000`, 1000=`0x3E8`.
- **Q5:** 0x3C=`00111100`, 0xA5=`10100101`, 0xFF=`11111111`.
- **Q6:** 110011=`0o63`, 10101010=`0o252`.
- **Q7:** 0o17=15, 0o777=511.
- **Q8:** 511. **Q9:** `0x1000`.
- **Q10:** Because 8=2³ (3 bits per octal digit) and 16=2⁴ (4 bits per hex digit); a power-of-2 base maps each digit onto a fixed block of bits.
- **Q3:** 8 nibbles, 4 bytes.
