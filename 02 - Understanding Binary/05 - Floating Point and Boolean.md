# Floating Point (IEEE 754) & Boolean Representation

> **Prerequisite:** [04 - Character Encoding](./04%20-%20Character%20Encoding.md). Now: how computers store **fractions and real numbers** (3.14, 0.1, 6.022e23), why they're *approximate*, and the simplest type of all — the **Boolean**.

---

# 1. Definition

### What is floating point?

**Floating point** is a binary format for representing **real numbers** — numbers with fractional parts and/or very large/small magnitudes — using a fixed number of bits.

The name comes from the fact that the **decimal (binary) point can "float"** to different positions, like scientific notation. `3.14`, `31400.0`, and `0.000314` all use the same format; only an exponent shifts the point.

> **New words:**
> - **Fixed point:** a number with the point locked in one place (e.g., always 2 decimals — like money `12.34`). Simple but limited range.
> - **Floating point:** the point can move via an exponent, giving huge dynamic range with limited bits.

### What is a Boolean?

A **Boolean** (named after mathematician George Boole) is a value that is either **true** or **false** — the direct embodiment of a single bit's two states.

### Why does floating point exist?

Integers can't represent `3.14` or `6.022 × 10²³`. Scientists, graphics, physics, finance, and ML all need real numbers spanning tiny to astronomical magnitudes. **IEEE 754** (the 1985 standard) defines *one* format so that `float` math gives the **same result on every CPU** — critical for portable, reproducible computation.

---

# 2. Real-world Analogy

### Scientific notation — you already know floating point

You write the mass of a proton as `1.6726 × 10⁻²⁷` kg, not `0.0000...16726`. Scientific notation has:
- a **sign** (+/−),
- a **mantissa / significand** (`1.6726` — the significant digits),
- an **exponent** (`−27` — where the decimal point goes).

**Floating point is scientific notation in binary.** Same three parts: sign, mantissa, exponent — just in base 2.

### The "ruler with limited marks" analogy for precision

Imagine a ruler that only has marks at certain positions. Some lengths land exactly on a mark; others fall *between* marks, so you record the nearest mark — slightly off. Floating point has a finite number of "marks" (representable values). Numbers between marks get **rounded** to the nearest one. This is why `0.1` can't be stored exactly — it falls between the binary marks.

---

# 3. Internal Working

### The IEEE 754 anatomy (32-bit `float`, "single precision")

32 bits are split into three fields:
```
 ┌─┬────────────┬───────────────────────────┐
 │S│  Exponent  │        Mantissa           │
 │1│   8 bits   │        23 bits            │
 └─┴────────────┴───────────────────────────┘
  bit31  30..23              22..0

 S        = sign (0 = positive, 1 = negative)
 Exponent = 8 bits, stored with a BIAS of 127
 Mantissa = 23 bits (the fractional part after an implied leading 1)
```

The value is reconstructed as:
```
value = (-1)^S  ×  1.mantissa (binary)  ×  2^(exponent − 127)
```

**64-bit `double` ("double precision")** uses the same scheme with bigger fields:
```
 1 sign  +  11 exponent (bias 1023)  +  52 mantissa  = 64 bits
```

### Why the "implied leading 1" (the hidden bit)

In binary scientific notation, the mantissa is *normalized* to `1.xxxxx` — the leading digit before the point is **always 1** (since the only nonzero binary digit is 1). Because it's *always* 1, they don't store it — it's implied. This gives one free extra bit of precision. Clever.

### Why the exponent is "biased"

The exponent must represent both negative (tiny numbers) and positive (huge numbers) powers. Instead of two's complement, IEEE 754 stores `actual_exponent + 127` (for float). So stored `127` means actual `0`; stored `128` means `+1`; stored `1` means `−126`. **Why bias instead of two's complement?** So that the bits, read as a plain unsigned integer, sort in the same order as the float values — this makes float comparison as fast as integer comparison in hardware.

---

# 4. Step-by-Step Explanation

### Step 1 — Convert a decimal fraction to binary

To store `5.75`:
```
Integer part 5   = 101 (binary)
Fraction 0.75:
  0.75 × 2 = 1.5  → 1
  0.5  × 2 = 1.0  → 1
  → 0.75 = .11 (binary)
So 5.75 = 101.11 (binary)
```

### Step 2 — Normalize (float the point to 1.xxxx)

```
101.11  →  1.0111 × 2²
```
- Mantissa bits (after the implied 1): `0111`
- Exponent: `2`

### Step 3 — Encode the fields (32-bit float)

```
Sign     = 0  (positive)
Exponent = 2 + 127 (bias) = 129 = 1000 0001
Mantissa = 0111 000...0  (23 bits, padded with zeros)

Full 32 bits:
 0 10000001 01110000000000000000000
 └ └──────┘ └─────────────────────┘
 S  exp=129        mantissa
= 0x40B80000
```

### Step 4 — Why 0.1 cannot be stored exactly (the famous bug)

Convert `0.1` to binary:
```
0.1 × 2 = 0.2 → 0
0.2 × 2 = 0.4 → 0
0.4 × 2 = 0.8 → 0
0.8 × 2 = 1.6 → 1
0.6 × 2 = 1.2 → 1
0.2 × 2 = 0.4 → 0  ← 0.2 repeats! we're in a loop
...
0.1 = 0.0001100110011001100... (repeating FOREVER in binary)
```
Just like `1/3 = 0.333...` never terminates in decimal, `0.1` never terminates in **binary**. With only 23 (or 52) mantissa bits, the computer **truncates/rounds** it. So the stored value is *almost* 0.1 but not exactly.

```python
>>> 0.1 + 0.2
0.30000000000000004     # the tiny rounding errors add up
>>> 0.1 + 0.2 == 0.3
False
```
> **This is not a bug in Python** — it's fundamental to binary floating point and happens in C, Java, JS, Dart, everywhere. **Lesson: never use `==` on floats; compare with a tolerance (epsilon).**

### Step 5 — Special values IEEE 754 reserves

The extreme exponent values encode special things:
```
+0 and -0       (yes, floats have two zeros)
+Infinity       (e.g., 1.0 / 0.0)
-Infinity
NaN (Not a Number)  (e.g., 0.0/0.0 or sqrt(-1))
```
> **NaN quirk:** `NaN != NaN` is **true** — NaN is not equal to anything, even itself. Useful for detecting invalid results.

### Step 6 — Overflow and Underflow (the precise floating-point meanings)

- **Overflow:** magnitude too **large** to represent → becomes `+Inf` or `−Inf`. (e.g., `1e308 * 10` → `inf`.)
- **Underflow:** magnitude too **small** (too close to zero) to represent → rounds to `0` (or a tiny "subnormal" number). *This is the true, original meaning of "underflow"* — a number so small it collapses toward zero, losing precision.

---

# 5. Visual Diagrams

### The three-field float

```
   value = (-1)^S × 1.M × 2^(E - bias)

   Example 5.75 as 32-bit float:
   ┌─┬──────────┬────────────────────────┐
   │0│10000001  │01110000000000000000000 │
   └─┴──────────┴────────────────────────┘
    +   129→2^2      1.0111₂ = 1.4375
   → +1.4375 × 4 = 5.75  ✅
```

### Why floats are unevenly spaced (the "marks on the ruler")

```
Near 0:      | |  |  |   |    |     |      (marks close together — high precision)
Near 1000:   |      |      |      |        (marks far apart — low precision)

The exponent scales the gap between representable values.
Big numbers have big gaps → you literally cannot represent
integers beyond 2^53 exactly in a double.
```

### Boolean

```
   true  ← any nonzero interpretation → conceptually bit 1
   false ←                            → conceptually bit 0

   Storage reality: often takes a whole BYTE (or int), not 1 bit,
   because CPUs address memory in bytes, not bits.
```

---

# 6. Examples

**Float examples (32-bit):**
```
 0.0   = 0 00000000 00000000000000000000000
 1.0   = 0 01111111 00000000000000000000000   (exp 127→2^0, mantissa 1.0)
-2.0   = 1 10000000 00000000000000000000000
+Inf   = 0 11111111 00000000000000000000000
 NaN   = 0 11111111 (nonzero mantissa)
```

**Precision loss example:**
```python
>>> 0.1 + 0.2
0.30000000000000004
>>> 2**53 + 1 == 2**53      # in float terms
True    # a double can't represent 2^53 + 1 exactly!
```

**Boolean examples:**
```python
True + True     # 2  (in Python, bool is a subtype of int: True==1, False==0)
bool(0)         # False
bool(42)        # True (any nonzero is truthy)
bool("")        # False;  bool("x") -> True
```

---

# 7. Programming Connection

### Python
```python
import struct
f = 5.75
bits = struct.pack('>f', f)          # pack as big-endian 32-bit float
print(bits.hex())                    # 40b80000  ← matches our hand calc!
print(0.1 + 0.2)                     # 0.30000000000000004
print(math.isclose(0.1+0.2, 0.3))    # True  ← the RIGHT way to compare
print(float('inf'), float('nan'))    # inf nan
```
> Python `float` is always a 64-bit IEEE 754 `double`.

### C (explicit float vs double)
```c
float  f = 5.75f;    // 32-bit
double d = 5.75;     // 64-bit
printf("%d\n", 0.1 + 0.2 == 0.3);   // 0 (false) — same rounding issue
```
> C lets you pick `float`/`double`/`long double`, exposing the size/precision tradeoff directly.

### JavaScript
```javascript
0.1 + 0.2;              // 0.30000000000000004
Number.MAX_SAFE_INTEGER // 9007199254740991 = 2^53 - 1
(0.1 + 0.2).toFixed(2); // "0.30"  (format, don't compare)
```
> **JS has no integer type** — *all* numbers are 64-bit doubles. That's why integers above 2^53 lose precision (hence `BigInt`).

### Dart
```dart
double x = 0.1 + 0.2;   // 0.30000000000000004
print(x == 0.3);        // false
print((x - 0.3).abs() < 1e-9);  // true — tolerance comparison
bool flag = true;       // Dart bool is strictly true/false (no truthy ints)
```

---

# 8. Memory Representation

Storing `5.75f` (32-bit float, little-endian x86) at `0x7000`:
```
Address   Byte   (bytes reversed because little-endian; value = 0x40B80000)
0x7000    00
0x7001    00
0x7002    B8
0x7003    40      → read as 0x40B80000 = 5.75
```

Storing a Boolean `true` (typical C `bool`, 1 byte):
```
Address   Binary Value   Meaning
0x7010    0000 0001      true
0x7011    0000 0000      false
```
> **Why a whole byte for 1 bit of info?** Because RAM is **byte-addressable** — the smallest thing the CPU can load/store by address is a byte. Packing many booleans into single bits is possible (bitfields/bitsets) but requires extra masking work, so the default is 1 byte per bool for speed/simplicity.

---

# 9. Common Misconceptions

**❌ "Floating point numbers are exact."**
✅ They're **approximations**. Most decimal fractions (0.1, 0.2, 0.3) have no exact binary form and are rounded.

**❌ "0.1 + 0.2 != 0.3 is a language bug."**
✅ It's the IEEE 754 standard behaving correctly. Every mainstream language does this. Compare with a tolerance.

**❌ "Bigger data type = more range only."**
✅ `double` vs `float` gives **both** more range *and* more precision (more mantissa bits). They're linked.

**❌ "A Boolean takes 1 bit of memory."**
✅ Conceptually 1 bit, but usually stored in a **full byte** (or word) because memory is byte-addressable.

**❌ "The exponent field is stored as a signed two's-complement number."**
✅ It's stored **biased** (add 127/1023), specifically so float bit-patterns compare like unsigned integers.

**❌ "Underflow and overflow are the same thing."**
✅ Overflow → too big → ±Infinity. Underflow → too small (near zero) → collapses toward 0. Opposite ends.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What are the three parts of a floating-point number? *(sign, exponent, mantissa)*
2. Why can't `0.1` be stored exactly in binary?
3. What is a Boolean?

**Intermediate**
4. How many bits are in a 32-bit float's exponent and mantissa? *(8 and 23)*
5. What does `NaN` mean and why is `NaN != NaN`?
6. Why should you never compare floats with `==`? What do you use instead?

**Advanced**
7. Why is the exponent stored with a bias instead of two's complement?
8. What is the "implied leading 1" and why does it save a bit?
9. Explain floating-point overflow vs underflow with examples.
10. Why is `2^53 + 1` not representable as a double, and what's the connection to `MAX_SAFE_INTEGER` in JS?

---

# 11. Practice Questions

**Conceptual**
1. Explain floating point as binary scientific notation.
2. Why does a `double` handle bigger integers exactly than a `float`?

**Numerical**
3. Convert `6.25` to binary and normalize it (1.xxx × 2ⁿ). *(110.01 = 1.1001 × 2²)*
4. What is the bias for double precision? *(1023)*

**Conversion**
5. Convert `0.375` to binary. *(0.011)*
6. Encode `1.0` as a 32-bit float (all three fields).

**Output Prediction**
7. Python: `print(0.1 + 0.2 == 0.3)` → ?
8. `print(True + True + False)` → ?

**Reasoning**
9. Why does the spacing between representable floats grow as numbers get larger?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Convert `2.5` to a normalized binary float; write sign, exponent (biased), and mantissa.
2. Convert `0.2` to binary far enough to see the repeating pattern.
3. Given the float bits `0 10000000 10000000000000000000000`, decode the value. *(+1.5 × 2¹ = 3.0)*
4. Explain, in one sentence each, what makes a value become `+Inf`, `NaN`, and underflow-to-0.

---

# 13. Programming Exercises (Python)

**1 — See the raw bits of a float:**
```python
import struct
def float_bits(f):
    [i] = struct.unpack('>I', struct.pack('>f', f))
    return format(i, '032b')
print(float_bits(5.75))   # 01000000101110000000000000000000
```

**2 — Safe float comparison:**
```python
def almost_equal(a, b, eps=1e-9):
    return abs(a - b) < eps
print(almost_equal(0.1 + 0.2, 0.3))   # True
```

**3 — Decimal fraction → binary fraction:**
```python
def frac_to_binary(x, bits=10):
    out = "0."
    for _ in range(bits):
        x *= 2
        bit = int(x)
        out += str(bit)
        x -= bit
        if x == 0: break
    return out
print(frac_to_binary(0.75))  # 0.11
print(frac_to_binary(0.1))   # 0.0001100110 (repeating)
```

---

# 14. Debugging Exercises

**1 — The `==` on floats trap:**
```python
price = 0.1 * 3
if price == 0.3:          # ❌ False! (0.30000000000000004)
    print("exact")
if abs(price - 0.3) < 1e-9:  # ✅ correct
    print("close enough")
```

**2 — Money in floats (real production bug):**
```python
total = 0.0
for _ in range(10):
    total += 0.1
print(total)              # 0.9999999999999999, not 1.0!
```
✅ Fix: use integer cents (`1000`), or `decimal.Decimal`, for money — never binary floats.

**3 — Losing large integers in a double:**
```javascript
console.log(9007199254740993);  // 9007199254740992  ❌ (2^53+1 lost)
console.log(9007199254740993n); // 9007199254740993n ✅ (BigInt)
```

---

# 15. Summary

- Floating point = **binary scientific notation**: `(-1)^S × 1.mantissa × 2^(exp−bias)`.
- IEEE 754 **float** = 1+8+23 bits; **double** = 1+11+52 bits. Same format everywhere → portable results.
- The **implied leading 1** saves a bit; the **biased exponent** makes floats sort like integers.
- Most decimal fractions (0.1, 0.2) **repeat forever in binary** → stored approximately → `0.1+0.2 != 0.3`. Compare with a tolerance, never `==`.
- Special values: **±0, ±Inf, NaN** (and `NaN != NaN`).
- **Overflow → ±Inf** (too big); **underflow → 0** (too small). This is the precise meaning of underflow.
- **Boolean** = true/false, conceptually 1 bit but usually stored in a full byte (byte-addressable memory).

---

# 16. Key Takeaways

1. **Floats are approximations, by design.** Trust them for ranges, not exact decimal equality.
2. **Never `==` floats; never store money as floats.** Use epsilon comparisons and integer/decimal types.
3. The **three fields (sign/exponent/mantissa)** and the **bias** are the whole model — memorize the shape.
4. **Precision shrinks as magnitude grows** — beyond 2^53 a double can't hold consecutive integers.
5. A **Boolean** is the purest expression of a single bit's two states.

---

# 17. Next Topic Connection

We've now covered every *numeric and textual* data type: integers, signed numbers, text, floats, and booleans. But real programs store **rich media** — photos, sound, video. How do those become bits?

Next: **[06 - Media as Binary](./06%20-%20Media%20as%20Binary%20-%20Images%20Audio%20Video.md)** — **pixels, RGB, RGBA, color depth, resolution, audio sampling, and video frames.** You'll see that a photo is just a huge array of numbers (which are just floats/ints — everything you already learned), and *why* RGB with 8 bits per channel became the standard.

---

## Answers to Section 11
- **Q3:** 6.25 = 110.01₂ = 1.1001 × 2².
- **Q4:** bias 1023.
- **Q5:** 0.375 = 0.011₂.
- **Q6:** 1.0 → sign 0, exponent 127 (`01111111`), mantissa all zeros.
- **Q7:** `False`.
- **Q8:** 2 (True=1, True=1, False=0).
- **Q9:** Because the exponent multiplies the mantissa's step size by 2^exp; larger exponents → larger gaps between consecutive representable values.
