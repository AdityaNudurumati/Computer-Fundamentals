# Binary Arithmetic & Signed Numbers — Complement, Sign Bit, Overflow, Underflow

> **Prerequisite:** [02 - Number Systems and Conversions](./02%20-%20Number%20Systems%20and%20Conversions.md). Now we make the computer *do math* on bits, and we teach it about **negative numbers**.

---

# 1. Definition

### What is binary arithmetic?

**Binary arithmetic** is doing math — addition, subtraction, multiplication, division — directly on binary numbers, using the same place-value carrying you learned for decimal, but with only `0` and `1`.

### What are signed vs unsigned numbers?

- **Unsigned:** the number is always ≥ 0. All bits are used for magnitude (size). An 8-bit unsigned byte holds **0 to 255**.
- **Signed:** the number can be negative or positive. One bit's meaning is repurposed to indicate the sign. An 8-bit signed byte holds **−128 to +127**.

> **New word — "sign bit":** In a signed number, the **leftmost (most significant) bit** indicates sign: `0` = positive, `1` = negative. But — *crucially* — a `1` there does **not** simply mean "put a minus in front." The actual encoding is **two's complement** (explained below), which is cleverer than that.

### Why do we need special encodings for negatives? Why not just add a minus sign?

Because **the computer has no minus sign.** It only has bits. There is no physical `−` character in a register — only 0s and 1s. So engineers had to invent a way to represent "negative" *using only bits*, in a way that also makes **subtraction work with the same adder circuit as addition**. That constraint is what led to **two's complement**.

---

# 2. Real-world Analogy

### The "10,000-mile odometer" analogy for two's complement

Imagine a car odometer that shows 3 digits: `000` to `999`, and it wraps around. If you're at `000` and drive **backward** 1 mile, the odometer rolls to `999`.

So on this odometer, `999` *behaves like* `−1`: adding 1 to it gives `000` (which is 0), exactly like −1 + 1 = 0.

This is the whole idea of **two's complement**: the *largest* values "wrap around" to behave like negatives. `999 ≈ −1`, `998 ≈ −2`, etc. The computer does the same with bits — the top half of the range is reinterpreted as negatives, and **wrap-around arithmetic makes subtraction just work.**

### The "temperature below zero" analogy for underflow

If a thermometer can only show 0–100 and it's at 0°, and temperature drops further, it can't display −5. Depending on design it might wrap to 95 or stick at 0. That "went below the minimum" event is **underflow**.

---

# 3. Internal Working

### The CPU's adder — how bits are physically added

Inside the CPU is the **ALU** (Arithmetic Logic Unit). Its core is built from **logic gates** (tiny circuits computing AND, OR, XOR from voltages). The fundamental building block is the **full adder**, which adds three bits (two inputs + a carry-in) and outputs a **sum bit** and a **carry-out**.

```
   A  B  Cin │ Sum  Cout
   0  0   0  │  0    0
   0  1   0  │  1    0
   1  1   0  │  0    1     ← 1+1 = "0 carry 1"
   1  1   1  │  1    1     ← 1+1+1 = "1 carry 1"
```

Chain 8 full adders together → an 8-bit adder. Chain 64 → a 64-bit adder. The carry ripples left, exactly like carrying in decimal.

> **This is the deepest answer to "how does the CPU add?"** — it's not magic software; it's *physical wiring* of gates that implement carrying. Voltages in, voltages out, in a fraction of a nanosecond.

### Why subtraction reuses the adder

Building a separate subtraction circuit would waste hardware. Two's complement lets the CPU compute `A − B` as `A + (−B)`, where `−B` is formed by a quick bit trick. **One adder circuit does both.** This hardware simplicity is the #1 reason two's complement won.

---

# 4. Step-by-Step Explanation

### Step 1 — Binary addition (the four rules)

```
0 + 0 = 0
0 + 1 = 1
1 + 0 = 1
1 + 1 = 10   (write 0, carry 1)      ← the only "interesting" one
1 + 1 + 1 = 11 (write 1, carry 1)    ← when a carry arrives too
```
Add `0101` (5) + `0011` (3):
```
   carry:  1 1 1
            0 1 0 1
          + 0 0 1 1
          ---------
            1 0 0 0   = 8 ✅
```

### Step 2 — Three ways to represent negatives (historical progression)

Engineers tried three schemes. Understanding the first two shows *why* the third won.

**(a) Sign-Magnitude** — simplest idea: leftmost bit = sign, rest = magnitude.
```
+5 = 0 0000101
-5 = 1 0000101   (just flip the sign bit)
```
Problems: **two zeros** (`00000000` = +0 and `10000000` = −0 😵), and **addition doesn't work naturally** (need special logic). Rejected.

**(b) One's Complement** — to negate, **flip every bit** (0↔1).
```
+5 = 0000 0101
-5 = 1111 1010   (invert all bits)
```
Better, but *still* has **two zeros** (`00000000` and `11111111` both mean 0), and requires an "end-around carry" fix in addition. Rejected for general use (though it appears in checksums).

**(c) Two's Complement** — the winner. To negate: **flip all bits, then add 1.**
```
+5 = 0000 0101
flip → 1111 1010
add 1 → 1111 1011  = -5
```

### Step 3 — Why two's complement is beautiful

1. **Only ONE zero.** `00000000` is the sole zero. No wasted −0.
2. **Subtraction = addition.** `7 − 5` becomes `7 + (−5)`:
```
   7 = 0000 0111
  -5 = 1111 1011
  ---------------
   1|0000 0010   → drop the extra carry-out → 0000 0010 = 2 ✅
```
The carry that falls off the left is simply discarded, and the answer is correct automatically. **Same adder, no special case.**
3. **The sign bit still tells you the sign** for free (leftmost bit: 0=+, 1=−).

### Step 4 — Reading a two's-complement number

If the leftmost bit is `0`: read it as normal positive binary.
If the leftmost bit is `1`: it's negative. To find its value, negate it (flip+1) and put a minus sign.
```
1111 1011:  leftmost is 1 → negative.
flip → 0000 0100, +1 → 0000 0101 = 5  →  so original = -5
```
**Shortcut formula (8-bit):** value = (unsigned reading) − 256 if sign bit is 1.
`11111011` unsigned = 251; 251 − 256 = **−5**. ✅

### Step 5 — The range, and why it's asymmetric (−128 to +127)

For 8 bits signed:
```
0111 1111 = +127   (largest positive)
0000 0000 =    0
1111 1111 =   -1
1000 0000 = -128   (largest negative)
```
> **❓ Why −128 to +127 and not −127 to +127?** Because there's only **one** zero (it lives on the positive side's "0"), so the negative side gets **one extra** slot. The 256 patterns split as: 128 negatives (−128..−1) + 1 zero + 127 positives (+1..+127). That's why the negative range is one bigger.

### Step 6 — Overflow and Underflow

- **Overflow:** result is **too large (too positive)** to fit → wraps to negative.
- **Underflow:** result is **too small (too negative)** to fit → wraps to positive. *(For integers, "underflow" often just means overflow off the bottom end; the term is more precise for floating-point, covered in lesson 05.)*

**Unsigned overflow example (8-bit):**
```
  255 = 1111 1111
+   1 = 0000 0001
------------------
 1|0000 0000  → drop carry → 0000 0000 = 0   (255 + 1 "wrapped" to 0!)
```

**Signed overflow example (8-bit):**
```
  127 = 0111 1111
+   1 = 0000 0001
------------------
        1000 0000 = -128   (127 + 1 gave -128! sign flipped)
```

> **❓ How does the CPU know overflow happened?** It sets special 1-bit registers called **flags**:
> - **Carry Flag (CF):** set when there's a carry-out of the top bit (matters for *unsigned* overflow).
> - **Overflow Flag (OF):** set when the *signed* result has the wrong sign (matters for *signed* overflow).
> The CPU computes both flags on every add; your program (or the language) decides which to care about based on whether the values are signed or unsigned.

---

# 5. Visual Diagrams

### The two's-complement number circle (8-bit) — the "odometer"

```
                     0000 0000 (0)
                  /                \
        1111 1111 (-1)          0000 0001 (+1)
             |                        |
        1000 0001 (-127)        0111 1111 (+127)
                  \                /
                     1000 0000
                       (-128)   ← the wrap point / "bottom"

   Going clockwise = +1 each step. Past +127 you fall to -128 (OVERFLOW).
   Going counter-clockwise = -1 each step. Below -128 you jump to +127 (UNDERFLOW).
```

### Negation procedure (flip + 1)

```
   value:  6  =  0 0 0 0 0 1 1 0
   flip:         1 1 1 1 1 0 0 1
   +1:                        +1
   -----------------------------
   -6      =     1 1 1 1 1 0 1 0
```

### Same bits, two meanings (signed vs unsigned)

```
   Bits:        1 0 0 0 0 0 0 1
   as UNSIGNED: 129
   as SIGNED:   -127
   → The bits are identical. The TYPE decides the meaning.
```

---

# 6. Examples

**Binary addition:** `1010` (10) + `0110` (6) = `10000` (16). Carry ripples all the way.

**Two's complement of various numbers (8-bit):**
```
 +1 = 0000 0001      -1 = 1111 1111
 +2 = 0000 0010      -2 = 1111 1110
+64 = 0100 0000     -64 = 1100 0000
+127= 0111 1111    -128 = 1000 0000
```

**Subtraction via addition:** `10 − 3`:
```
 10 = 0000 1010
 -3 = 1111 1101   (3=00000011 → flip 11111100 → +1 = 11111101)
 --------------
 1|0000 0111 → drop carry → 7 ✅
```

**CPU flag example:** After `250 + 10` on an 8-bit unsigned register → result `4` (260−256), **Carry Flag = 1** signals the overflow to software.

---

# 7. Programming Connection

### C — where signed/unsigned is explicit and overflow bites
```c
unsigned char u = 255;
u = u + 1;          // wraps to 0 (well-defined for unsigned)
printf("%u\n", u);  // 0

signed char s = 127;
s = s + 1;          // -128 (signed overflow is UNDEFINED BEHAVIOR in C!)
printf("%d\n", s);  // typically -128
```
> **Why C matters here:** C exposes the raw hardware behavior. Signed overflow is *undefined behavior* — the compiler may assume it never happens and optimize aggressively, causing surprising bugs. Real CVEs (security vulnerabilities) come from this.

### Python — arbitrary precision, no overflow
```python
x = 255
print(x + 1)          # 256 — Python ints NEVER overflow
print((2**100) + 1)   # huge number, still exact
print(-5 & 0xFF)      # 251 → view -5 as an 8-bit two's-complement byte
```
> **Why Python differs:** Python integers auto-grow to any size (it allocates more memory as needed). It trades raw speed for safety and convenience. There's no fixed byte to overflow.

### JavaScript
```javascript
// Numbers are 64-bit float; bitwise ops use 32-bit signed two's complement:
console.log(~5);        // -6   (bitwise NOT = flip bits)
console.log(-1 >>> 0);  // 4294967295 (view -1 as 32-bit UNSIGNED)
```

### Dart
```dart
int x = 127;
print(x + 1);        // 128 — Dart native int is 64-bit, plenty of room
print((-1).toUnsigned(8)); // 255
print((200).toSigned(8));  // -56  (reinterpret 8 bits as signed)
```

---

# 8. Memory Representation

Storing `−5` in one signed byte at `0x5000`:
```
Address   Binary Value   Unsigned view   Signed view (two's comp)
0x5000    1111 1011      251             -5
```
> The **same byte** is 251 or −5. Nothing in the byte says which. The variable's **type** (declared `signed char` vs `unsigned char`) tells the compiler how to interpret and how to print it. Memory itself is type-blind.

Storing `+5`:
```
Address   Binary Value   Meaning
0x5000    0000 0101      +5 (sign bit 0)
```

---

# 9. Common Misconceptions

**❌ "The first bit being 1 means the number is negative."**
✅ Only if the number is **signed**. If it's **unsigned**, a leading 1 is just the 128s place (a big positive). The *type* decides. `10000001` = 129 (unsigned) or −127 (signed).

**❌ "To make a number negative, you just flip the sign bit."**
✅ That's sign-magnitude, which computers **abandoned**. Real hardware uses two's complement: **flip ALL bits, then add 1**. Flipping only the sign bit gives a wrong value.

**❌ "There are two zeros in two's complement."**
✅ No — that was the *problem* two's complement solved. It has exactly **one** zero. (Sign-magnitude and one's complement had two.)

**❌ "Overflow is an error the CPU refuses to do."**
✅ The CPU happily computes the wrapped result and just *sets a flag*. Whether it becomes an error depends on the language/program checking that flag.

**❌ "Underflow means the number got very small (like 0.0001)."**
✅ For *integers*, underflow = going below the minimum (wrapping). The "tiny number" meaning of underflow belongs to **floating point** (lesson 05).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What's the range of an 8-bit signed vs unsigned integer? *(−128..127 vs 0..255)*
2. Add `0110 + 0011` in binary. *(1001 = 9)*
3. What is the sign bit?

**Intermediate**
4. Find the 8-bit two's complement of −20. *(11101100)*
5. Why does two's complement have only one zero?
6. Why is the signed range asymmetric (−128 to +127)?

**Advanced**
7. Why did hardware designers choose two's complement over sign-magnitude?
8. What is the difference between the Carry Flag and the Overflow Flag?
9. In C, why is signed integer overflow "undefined behavior" while unsigned overflow is defined?
10. Show that `A − B` equals `A + two's_complement(B)` and explain why the final carry is discarded.

---

# 11. Practice Questions

**Conceptual**
1. Explain why subtraction can reuse the addition circuit.
2. Why is a leading `1` ambiguous without knowing the type?

**Numerical / Binary**
3. Compute (8-bit two's complement): `−7`, `−1`, `−128`.
4. Binary add: `1101 + 1011`. What's the decimal result and is there a carry-out?
5. Subtract `12 − 20` in 8-bit two's complement; show the bits and interpret.

**Output Prediction**
6. C: `unsigned char x = 0; x = x - 1; printf("%u", x);` → ?
7. Python: `print(200 & 0xFF, (200).__class__)` conceptually — will 200+... ever overflow?

**Reasoning**
8. If you have `n` bits signed, what is the min and max value in terms of `n`?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write −45 as an 8-bit two's-complement number (decimal→binary→flip→+1).
2. Take `10110110`, decide if it's positive/negative as signed, then find its decimal value.
3. Add `01111111 + 00000001` and identify which flag (carry/overflow) is set.
4. Prove to yourself there's one zero: negate `00000000` (flip+1) and see you get `00000000` back.

---

# 13. Programming Exercises (Python)

**1 — Two's complement encoder:**
```python
def to_twos_complement(n, bits=8):
    if n < 0:
        n = (1 << bits) + n   # wrap into range
    return format(n, f'0{bits}b')

print(to_twos_complement(-5))   # 11111011
print(to_twos_complement(5))    # 00000101
```

**2 — Two's complement decoder:**
```python
def from_twos_complement(bits_str):
    bits = len(bits_str)
    val = int(bits_str, 2)
    if bits_str[0] == '1':      # sign bit set
        val -= (1 << bits)
    return val

print(from_twos_complement("11111011"))  # -5
```

**3 — Simulate 8-bit unsigned overflow:**
```python
def add8(a, b):
    result = (a + b) & 0xFF          # keep only 8 bits
    carry = (a + b) > 0xFF           # did it overflow?
    return result, carry

print(add8(255, 1))   # (0, True)
```

---

# 14. Debugging Exercises

**1 — Signed/unsigned mixup (a classic C bug):**
```c
int len = -1;
if (len < some_unsigned_size) { ... }  // ❌ -1 becomes HUGE when compared to unsigned!
```
✅ Explanation: comparing signed `-1` with an unsigned value promotes `-1` to `4294967295`. The check silently breaks. Fix: keep types consistent.

**2 — Flipping only the sign bit:**
```python
# WRONG way to negate an 8-bit value:
x = 0b00000101      # +5
wrong = x ^ 0b10000000   # 0b10000101 = 133 unsigned / -123 signed — NOT -5!
```
✅ Correct: `(~x + 1) & 0xFF` → `11111011` = −5.

**3 — Assuming Python overflows like C:**
```python
big = 2**63
print(big * big)   # works fine — Python won't overflow (C would)
```
✅ Lesson: overflow reasoning depends on the language's integer model.

---

# 15. Summary

- Binary addition uses carry, just like decimal (`1+1=10`). The CPU's **ALU / full-adder** chain does this in hardware.
- Negatives can't use a literal minus sign — only bits. Three schemes existed; **two's complement** won.
- **Two's complement:** negate by *flip all bits + 1*. Benefits: **one zero**, and **subtraction = addition** with the same circuit.
- **Sign bit** = leftmost bit (0=+, 1=−), but the value is the full two's-complement reading, not just "minus the rest."
- 8-bit signed range **−128..+127** (asymmetric because of the single zero); unsigned **0..255**.
- **Overflow/underflow** = result doesn't fit → wraps around. CPU sets **Carry Flag** (unsigned) and **Overflow Flag** (signed); software decides if that's an error.
- **Same bits, different meaning:** signed vs unsigned is decided by the *type*, not the bits.

---

# 16. Key Takeaways

1. **Two's complement exists to make one adder do both `+` and `−`** and to eliminate the double-zero. That hardware economy is the whole reason.
2. The **type** (signed/unsigned, width) is what gives a bit pattern meaning — the hardware just holds bits and sets flags.
3. **Overflow is silent** at the hardware level; safety comes from software checking flags or from languages (like Python) using unbounded integers.
4. Negation is **flip + 1**, never just "toggle the sign bit."

---

# 17. Next Topic Connection

You can now represent and compute with any integer, positive or negative. But numbers aren't the only data — computers must store **text**. How does `01000001` become the letter `'A'`? Who decides?

Next: **[04 - Character Encoding](./04%20-%20Character%20Encoding.md)** — **ASCII, Unicode, UTF-8/16/32, and endianness.** We'll finally answer *"How does the CPU know 01000001 means 65 or 'A'?"* completely, and see how emojis and every world language fit into bytes.

---

## Answers to Section 11
- **Q3:** −7=`11111001`, −1=`11111111`, −128=`10000000`.
- **Q4:** `1101`(13)+`1011`(11)=`11000`=24; yes, carry-out of the 4th bit.
- **Q5:** 12=`00001100`, −20=`11101100`; sum=`11111000`=−8. ✅ (12−20=−8)
- **Q6:** 255 (0−1 wraps to max unsigned byte).
- **Q7:** No — Python ints never overflow; `200 & 0xFF` = 200; type is `int`.
- **Q8:** min = −2^(n−1), max = 2^(n−1) − 1.
