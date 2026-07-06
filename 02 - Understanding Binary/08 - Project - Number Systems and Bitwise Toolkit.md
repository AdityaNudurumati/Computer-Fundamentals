# Project — Build a Number-Systems & Bitwise Toolkit

> **Hands-on project for Module 2 ([Understanding Binary](./README.md)).** You'll build a complete toolkit that converts between number systems, encodes/decodes two's complement, decodes IEEE 754 floats, and performs bitwise operations — all *from scratch* (no `bin()`/`hex()` shortcuts for the core logic). Prerequisites: Binary lessons 01–07.

---

# 1. Project Overview

You'll build **bittools** — a Python module implementing, from first principles, everything the Understanding Binary lessons taught: base conversions (bin/oct/hex/dec), **two's complement** encode/decode (lesson 03), a **32-bit float decoder** (lesson 05), **UTF-8 encoding** (lesson 04), and **bitwise operations** (lesson 07) — with a small CLI to explore them.

**Why this cements Module 2:** the Binary lessons had you convert and reason about bits by hand. This project makes you *implement the algorithms*, proving you truly understand place value, two's complement, IEEE 754, and bit manipulation — not just recognize them.

> **The payoff:** a reusable toolkit *and* the confidence that you can compute any binary representation yourself, without library magic.

---

# 2. Learning Objectives

- Implement **base conversions** (any base ↔ any base) via place-value math (lessons 01–02).
- Encode/decode **two's complement** signed integers (lesson 03).
- Decode a **32-bit IEEE 754 float** into sign/exponent/mantissa → value (lesson 05).
- Implement **UTF-8 encoding** of a code point (lesson 04).
- Implement **bitwise operations** and bit tricks (lesson 07).

---

# 3. Prerequisites

- Binary lessons 01 (bits/why binary), 02 (number systems/conversions), 03 (two's complement), 04 (UTF-8), 05 (IEEE 754), 07 (bitwise).
- Basic Python.

---

# 4. What You'll Build (spec)

A module `bittools.py` with these functions (all from scratch — no `bin/hex/oct/int(x,base)` for the *core* logic):
```
   to_base(n, base)              int → string in any base 2–16 (lesson 02)
   from_base(s, base)            string in any base → int (lesson 02)
   twos_complement(n, bits)      signed int → two's-complement bit string (lesson 03)
   from_twos_complement(bits)    two's-complement bit string → signed int (lesson 03)
   add_binary(a, b)              add two bit strings with carry (lesson 03)
   decode_float32(bits)          32-bit IEEE 754 bit string → float value (lesson 05)
   utf8_encode(codepoint)        Unicode code point → list of UTF-8 bytes (lesson 04)
   bit ops: get/set/clear/toggle bit, popcount, is_power_of_two (lesson 07)
```

---

# 5. Architecture / Design

```
   bittools.py
   ├── base conversion   (place-value: value = Σ digit_i × base^i — lessons 01-02)
   ├── two's complement  (flip + 1, or (1<<bits)+n for negatives — lesson 03)
   ├── binary arithmetic (bit-by-bit add with carry — lesson 03)
   ├── float decode      (split 1|8|23 bits → (-1)^s × 1.mantissa × 2^(exp-127) — lesson 05)
   ├── utf8 encode       (byte-length templates by code-point range — lesson 04)
   └── bitwise toolkit   (& | ^ ~ << >> masks — lesson 07)
   + a CLI to try them interactively.
```

---

# 6. Step-by-Step Build

### Milestone 1 — Base conversion (place value, lessons 01–02)

```python
DIGITS = "0123456789ABCDEF"

def to_base(n, base):                    # int → string (repeated division — lesson 02)
    if not 2 <= base <= 16: raise ValueError("base 2..16")
    if n == 0: return "0"
    neg = n < 0; n = abs(n)
    out = ""
    while n > 0:
        out = DIGITS[n % base] + out     # prepend the remainder (least significant first)
        n //= base
    return ("-" + out) if neg else out

def from_base(s, base):                  # string → int (place value — lesson 01)
    value = 0
    for ch in s.upper():
        value = value * base + DIGITS.index(ch)   # shift left, add digit
    return value

# to_base(178, 2) → "10110010" ; to_base(178,16) → "B2" ; from_base("B2",16) → 178
```

### Milestone 2 — Two's complement (lesson 03)

```python
def twos_complement(n, bits=8):          # signed int → bit string (lesson 03)
    if n < 0: n = (1 << bits) + n        # wrap negatives into range (flip+1 equivalent)
    return format(n & ((1 << bits) - 1), f"0{bits}b")

def from_twos_complement(bits_str):      # bit string → signed int (lesson 03)
    bits = len(bits_str)
    val = from_base(bits_str, 2)
    if bits_str[0] == "1": val -= (1 << bits)   # sign bit set → subtract 2^bits
    return val

# twos_complement(-5) → "11111011" ; from_twos_complement("11111011") → -5
```

### Milestone 3 — Binary addition with carry (lesson 03)

```python
def add_binary(a, b):                    # add two bit strings (ripple carry — lesson 03)
    width = max(len(a), len(b))
    a, b = a.zfill(width), b.zfill(width)
    result, carry = "", 0
    for i in range(width - 1, -1, -1):   # right to left
        total = int(a[i]) + int(b[i]) + carry
        result = str(total % 2) + result
        carry = total // 2               # carry out to the next column
    if carry: result = "1" + result       # final carry
    return result

# add_binary("0101","0011") → "1000"  (5 + 3 = 8)
```

### Milestone 4 — Decode a 32-bit IEEE 754 float (lesson 05)

```python
def decode_float32(bits):                # 32-bit string → float (lesson 05)
    assert len(bits) == 32
    sign = -1 if bits[0] == "1" else 1
    exp = from_base(bits[1:9], 2)         # 8 exponent bits
    mant_bits = bits[9:]                  # 23 mantissa bits
    if exp == 0 and from_base(mant_bits, 2) == 0: return sign * 0.0     # zero
    if exp == 255: return float("inf") * sign if from_base(mant_bits,2)==0 else float("nan")
    mantissa = 1.0                        # the implied leading 1 (lesson 05)
    for i, b in enumerate(mant_bits):
        if b == "1": mantissa += 2 ** -(i + 1)
    return sign * mantissa * (2 ** (exp - 127))    # (-1)^s × 1.m × 2^(exp-bias)

# decode_float32("01000000101110000000000000000000") → 5.75  (matches lesson 05's hand calc!)
```

### Milestone 5 — UTF-8 encode a code point (lesson 04)

```python
def utf8_encode(cp):                     # code point → UTF-8 bytes (lesson 04)
    if cp <= 0x7F:
        return [cp]                                              # 1 byte (ASCII)
    elif cp <= 0x7FF:
        return [0xC0 | (cp >> 6), 0x80 | (cp & 0x3F)]            # 2 bytes
    elif cp <= 0xFFFF:
        return [0xE0 | (cp >> 12), 0x80 | ((cp >> 6) & 0x3F), 0x80 | (cp & 0x3F)]  # 3 bytes
    else:
        return [0xF0 | (cp >> 18), 0x80 | ((cp >> 12) & 0x3F),
                0x80 | ((cp >> 6) & 0x3F), 0x80 | (cp & 0x3F)]   # 4 bytes

# utf8_encode(0x4E2D) → [0xE4, 0xB8, 0xAD]  ('中' — matches lesson 04)
```

### Milestone 6 — Bitwise toolkit (lesson 07)

```python
def get_bit(n, k):    return (n >> k) & 1
def set_bit(n, k):    return n | (1 << k)
def clear_bit(n, k):  return n & ~(1 << k)
def toggle_bit(n, k): return n ^ (1 << k)
def popcount(n):                          # count 1 bits (lesson 07)
    count = 0
    while n: count += n & 1; n >>= 1
    return count
def is_power_of_two(n): return n > 0 and (n & (n - 1)) == 0
```

---

# 7. Reference Implementation (a CLI to explore)

```python
def cli():
    print("bittools — try some conversions:")
    print("178 in binary:", to_base(178, 2))            # 10110010
    print("178 in hex   :", to_base(178, 16))           # B2
    print("parse 0xB2   :", from_base("B2", 16))        # 178
    print("-5 (8-bit 2's):", twos_complement(-5))       # 11111011
    print("decode 11111011:", from_twos_complement("11111011"))  # -5
    print("5 + 3 in binary:", add_binary("101", "11"))  # 1000
    print("float 5.75:", decode_float32("01000000101110000000000000000000"))  # 5.75
    print("UTF-8 of '中':", [hex(b) for b in utf8_encode(0x4E2D)])  # ['0xe4','0xb8','0xad']
    print("popcount(178):", popcount(178))              # 4
    print("16 power of 2? ", is_power_of_two(16))       # True

if __name__ == "__main__":
    cli()
```

---

# 8. Testing / Verification

```python
def test():
    assert to_base(178, 2) == "10110010" and to_base(178, 16) == "B2"
    assert from_base("10110010", 2) == 178 and from_base("B2", 16) == 178
    assert twos_complement(-5) == "11111011"
    assert from_twos_complement("11111011") == -5
    assert from_twos_complement("10000000") == -128     # asymmetric range (lesson 03)
    assert add_binary("101", "11") == "1000"            # 5 + 3 = 8
    assert abs(decode_float32("01000000101110000000000000000000") - 5.75) < 1e-6
    assert utf8_encode(ord("A")) == [0x41]
    assert utf8_encode(0x4E2D) == [0xE4, 0xB8, 0xAD]
    assert popcount(178) == 4 and is_power_of_two(16) and not is_power_of_two(18)
    # cross-check against Python's built-ins (which we didn't use in the core logic):
    assert to_base(255, 16) == "FF" and from_base("FF", 16) == 255
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Full IEEE 754 *encoder*** (float → 32 bits) — the reverse of decode; handle special values (inf/nan/zero/subnormals).
2. **UTF-8 *decoder*** (bytes → code point) using the leading-bit length markers (lesson 04).
3. **Hex dump tool:** given a string, print `address | hex bytes | ASCII` like a real debugger (lesson 02).
4. **Endianness converter:** given a multi-byte int, output big- vs little-endian byte order (lesson 04).
5. **Fixed-width signed arithmetic with overflow detection** (set a carry/overflow flag — lesson 03), reusing your `add_binary`.
6. **RGB↔hex color converter** (lesson 06) using your base tools.

---

# 10. Common Pitfalls

- **Reading remainders in the wrong order:** in `to_base`, *prepend* each remainder (least significant first) — appending reverses the digits.
- **Two's complement width:** always mask to `bits` and pad with `zfill`; forgetting the width gives wrong sign handling (lesson 03).
- **The implied leading 1:** in float decode, start the mantissa at `1.0` (not `0.0`) for normalized numbers — the hidden bit (lesson 05).
- **Exponent bias:** subtract 127 for float32 (`2^(exp-127)`) — forgetting the bias gives astronomically wrong values (lesson 05).
- **Mixing signed/unsigned:** the *same* bits are 251 (unsigned) or −5 (signed) — the type decides (lesson 03). Be explicit about which you're computing.

---

# 11. What This Teaches (concept callbacks)

- **Place value (lessons 01–02):** `to_base`/`from_base` *are* the place-value formula in code — you implemented the conversions you did by hand.
- **Two's complement (lesson 03):** flip-plus-one and the `(1<<bits)+n` trick, plus the asymmetric range (`10000000` = −128).
- **IEEE 754 (lesson 05):** decoding sign/exponent/mantissa with the implied 1 and biased exponent — proving why floats are what they are.
- **UTF-8 (lesson 04):** the byte-length templates and continuation bits, encoded directly.
- **Bitwise (lesson 07):** masks and shifts as real, reusable operations (set/clear/test/toggle, popcount).

---

# 12. Next Project Connection

Your toolkit computes binary representations — but binary values are ultimately produced by physical circuits: **logic gates**. The next project builds those gates and wires them into an adder and ALU, so you'll see *how the hardware* computes the two's-complement addition your `add_binary` did in software.

Next: **[Digital Logic — Project: Logic Simulator (Gates → ALU → Flip-Flop)](../04%20-%20Digital%20Logic/04%20-%20Project%20-%20Logic%20Simulator.md)** — build gates from booleans, chain them into a half/full adder and an ALU, and add a flip-flop/register — the hardware behind the arithmetic you just coded.

> **You coded binary math (here); next you build the gates that perform it in hardware.** The projects descend to the transistor level, then climb back up — each layer built by hand.
