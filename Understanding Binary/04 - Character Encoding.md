# Character Encoding — ASCII, Unicode, UTF-8/16/32, Endianness

> **Prerequisite:** [03 - Binary Arithmetic and Signed Numbers](./03%20-%20Binary%20Arithmetic%20and%20Signed%20Numbers.md). Now: how *text* becomes bits, and how one byte can be a number **or** a letter.

---

# 1. Definition

### What is character encoding?

**Character encoding** is an agreed-upon **mapping** between characters (letters, digits, symbols, emoji) and numbers — and then those numbers are stored as binary.

There are really **two separate ideas** people often confuse:

1. **Character set (code points):** a giant numbered list assigning each character a unique number. *"The letter A is number 65. The emoji 😀 is number 128512."*
2. **Encoding:** the rule for turning those numbers into actual **bytes** in memory/files. *"How do we store 128512 as bytes?"*

> **New words:**
> - **Code point** = the unique number assigned to a character (e.g., `U+0041` = 65 = 'A'). The `U+` prefix means "Unicode code point, in hex."
> - **Encoding** = the byte-level format (UTF-8, UTF-16, UTF-32) used to serialize code points.

### Why does character encoding exist?

Because the computer only stores numbers (as bits). To store the sentence "Hi", we must first turn each letter into a number, then into bits. Everyone — every keyboard, file, and network — must **agree on the same mapping**, or your "Hi" would arrive as garbage on another machine. Encoding standards are that shared agreement.

---

# 2. Real-world Analogy

### The "spy codebook" analogy

Two spies share an identical codebook: `01 = "attack", 02 = "retreat"`. One sends "01"; the other looks it up and reads "attack." If they had *different* codebooks, the message would be misread.

- **ASCII/Unicode** = the shared codebook (which number means which character).
- **UTF-8/16/32** = how they physically write those numbers on paper (as one byte? two? variable?).
- **Mojibake** (garbled text like `Ã©` instead of `é`) = what happens when sender and receiver use *different* codebooks. This is why encoding mismatches produce garbage.

---

# 3. Internal Working

### The full answer: "How does the CPU know 01000001 means 65 or 'A'?"

Short answer: **it doesn't. The CPU never knows.** Here's the complete chain:

```
1. In RAM sits a byte: 0100 0001.  It is JUST bits. No label, no type tag.

2. The CPU, on its own, has NO concept of "letter" or "number."
   It only moves, adds, and compares bytes as instructed.

3. The PROGRAM's instructions decide the interpretation:
   - If the code says "print this byte as a decimal number" → you see 65
   - If the code says "print this byte as an ASCII character" → you see 'A'
   - If the code treats it as a CPU instruction → it means something else entirely

4. The DATA TYPE in your source code (int vs char) is what generates
   those different instructions at compile time.
```

So the meaning lives in **the code/type**, imposed *from above*. The byte is a passive number. **ASCII is the codebook** the program consults when it decides "treat this as text."

### Where the codebook physically lives

The ASCII/Unicode mapping isn't stored as a table the CPU reads at runtime for basic ASCII — it's baked into fonts, standard libraries, and the logic of functions like `print`/`ord`/`chr`. When you press `A` on the keyboard, the keyboard controller sends the *scan code*; the OS translates it to the code point `65`; programs store `65`; and a **font** later maps `65` to the *shape* (glyph) you see. Number → shape is the font's job; character → number is the encoding's job.

---

# 4. Step-by-Step Explanation

### Step 1 — ASCII (1963): the original codebook

**ASCII** (American Standard Code for Information Interchange) maps **128 characters** to numbers **0–127**, which fit in **7 bits**.

```
Range     Meaning
0–31      Control characters (non-printable): newline(10), tab(9), etc.
32        Space
48–57     Digits '0'–'9'   (so '0'=48, '9'=57)
65–90     Uppercase 'A'–'Z' ('A'=65, 'Z'=90)
97–122    Lowercase 'a'–'z' ('a'=97, 'z'=122)
```
> **Handy patterns:** `'a' − 'A' = 32`, so flipping case = flipping bit 5 (value 32). And `'5'` the character is `53`, NOT `5` the number — a constant source of bugs.

> **❓ Why ASCII?** In the 1960s, teleprinters and computers from different vendors couldn't exchange text. ASCII was the **standard codebook** so everyone agreed. 7 bits was enough for English + control codes and fit the hardware of the era.

### Step 2 — The problem ASCII couldn't solve

ASCII only has 128 slots — enough for **English**. But the world has `é, ñ, ü, ©, α, β, 中, 日, ع, 😀`... millions of characters. 128 slots is hopelessly small.

Vendors hacked in "extended ASCII" (using the 8th bit for 128 more chars, 128–255), but everyone chose *different* extra characters ("code pages"). Result: chaos and mojibake between regions.

### Step 3 — Unicode (1991): one codebook for ALL of humanity

**Unicode** is a single, universal character set that assigns every character in every language (plus emoji, symbols, historic scripts) a unique **code point**. It has room for **1,114,112** code points (`U+0000` to `U+10FFFF`).

```
'A'   = U+0041 (65)
'é'   = U+00E9 (233)
'中'  = U+4E2D (20013)
'😀'  = U+1F600 (128512)
```
> **❓ Why Unicode?** To end the code-page chaos. One global mapping means a document, webpage, or database can mix English, Arabic, Chinese, and emoji **without ambiguity**, and any machine reads it correctly. **Crucially, Unicode is backward-compatible with ASCII:** code points 0–127 are identical to ASCII.

> **Key distinction:** Unicode says *"'中' is number 20013."* It does **not** say how to store 20013 as bytes. That's the encoding's job — next step.

### Step 4 — Encodings: turning code points into bytes

A code point like `20013` needs to become actual bytes. There are three main ways:

**UTF-32 — fixed 4 bytes per character.**
```
'A'  (U+0041)  → 00 00 00 41   (4 bytes)
'中' (U+4E2D)  → 00 00 4E 2D   (4 bytes)
```
- ✅ Simple: every character is exactly 4 bytes, easy random access.
- ❌ Wasteful: English text uses 4× the space it needs (three `00` bytes per letter).

**UTF-16 — 2 bytes for common characters, 4 for rare ones.**
```
'A'  (U+0041)  → 00 41          (2 bytes)
'中' (U+4E2D)  → 4E 2D          (2 bytes)
'😀' (U+1F600) → D8 3D DE 00    (4 bytes — a "surrogate pair")
```
- Used internally by Windows, Java, JavaScript strings.
- ❌ Still wastes space for ASCII; ❌ has endianness issues; ❌ variable-length surrogate complexity.

**UTF-8 — variable length, 1 to 4 bytes. The winner of the web.**
```
'A'  (U+0041)  → 41                (1 byte  — same as ASCII!)
'é'  (U+00E9)  → C3 A9             (2 bytes)
'中' (U+4E2D)  → E4 B8 AD          (3 bytes)
'😀' (U+1F600) → F0 9F 98 80       (4 bytes)
```

### Step 5 — How UTF-8 encoding actually works (the bit pattern)

UTF-8 uses the **high bits of each byte as length markers**:
```
Code point range     Byte pattern (x = payload bits)
U+0000 – U+007F      0xxxxxxx                              (1 byte)
U+0080 – U+07FF      110xxxxx 10xxxxxx                     (2 bytes)
U+0800 – U+FFFF      1110xxxx 10xxxxxx 10xxxxxx            (3 bytes)
U+10000–U+10FFFF     11110xxx 10xxxxxx 10xxxxxx 10xxxxxx   (4 bytes)
```
Rules that make it self-describing:
- A byte starting with `0` = a lone ASCII char (1 byte).
- A byte starting with `110/1110/11110` = **start** of a 2/3/4-byte sequence (count the leading 1s).
- A byte starting with `10` = a **continuation** byte.

**Worked example — encode '中' (U+4E2D = binary `0100 1110 0010 1101`):**
```
U+4E2D needs 3 bytes. Template:  1110xxxx 10xxxxxx 10xxxxxx
Take the 16 code-point bits:     0100  111000  101101
Fit into the x slots:
   1110 0100   10 111000   10 101101
   =  E4          B8           AD
→ UTF-8 bytes: E4 B8 AD ✅
```

> **❓ Why UTF-8? Why did it win the internet (>98% of web pages)?**
> 1. **ASCII-compatible:** every ASCII file is *already* valid UTF-8. Old English text and code "just work" — 1 byte each, zero waste.
> 2. **Compact for common cases:** English/code is 1 byte/char; only rarer characters cost more.
> 3. **No endianness problem:** the byte order is defined by the format itself (unlike UTF-16/32).
> 4. **Self-synchronizing:** if you jump into the middle of a stream, the `10` continuation marker lets you find the next character boundary — resilient to corruption.
> 5. **No embedded zero bytes** for ASCII, so old C string functions (which stop at `\0`) don't choke.

### Step 6 — Endianness (byte order)

> **New word — "endianness":** For any value that spans **multiple bytes**, endianness is the *order* those bytes are stored in memory.

Take the 4-byte number `0x12345678`:
```
Big-Endian (BE):    most significant byte first ("big end first")
   Address:  0    1    2    3
   Byte:     12   34   56   78

Little-Endian (LE): least significant byte first ("little end first")
   Address:  0    1    2    3
   Byte:     78   56   34   12
```
- **Little-endian:** x86/x64 (Intel/AMD) PCs, most ARM in practice. Your laptop is almost certainly LE.
- **Big-endian:** older network protocols, some CPUs. "Network byte order" (used in TCP/IP headers) is big-endian.

> **❓ Why does endianness exist / why two orders?** It's a historical design choice with genuine tradeoffs. **Little-endian** makes it easy to read a number at different widths (the low byte is always at the same address — a 32-bit value and its low 8 bits share address 0). **Big-endian** matches how humans write numbers (most significant first) and is nice for reading hex dumps. Neither is "better"; vendors just chose differently, and we've lived with both ever since.

> **When does endianness matter to YOU?** When bytes cross a boundary between systems: reading binary files, network packets, or memory dumps. Within one program on one machine, the language hides it. UTF-8 sidesteps endianness entirely (byte order is fixed). UTF-16/32 need a **BOM** (Byte Order Mark, `FE FF` or `FF FE`) to announce their endianness.

---

# 5. Visual Diagrams

### The two-layer model (the mental model to keep)

```
   CHARACTER            'A'        '中'         '😀'
      │                  │           │            │
      ▼   (character set: Unicode assigns a NUMBER = code point)
   CODE POINT         U+0041      U+4E2D      U+1F600
      │
      ▼   (encoding: turn the number into BYTES)
   ┌──────────┬───────────┬────────────────┬─────────────────────┐
   │ UTF-8    │    41     │   E4 B8 AD      │   F0 9F 98 80        │
   │ UTF-16   │   00 41   │    4E 2D        │   D8 3D DE 00        │
   │ UTF-32   │ 00 00 00 41│ 00 00 4E 2D    │   00 01 F6 00        │
   └──────────┴───────────┴────────────────┴─────────────────────┘
      │
      ▼   (stored in memory/file/network as raw bits)
   TRANSISTORS / DISK / WIRE
```

### One byte, two meanings (the eternal picture)

```
        Bits in memory:  0 1 0 0 0 0 0 1
                              │
             ┌────────────────┴────────────────┐
        "treat as int"                    "treat as ASCII char"
             │                                  │
             ▼                                  ▼
            65                                 'A'
     (program's choice — the byte itself is neutral)
```

---

# 6. Examples

**ASCII table snippets:**
```
'0'=48  '9'=57   'A'=65  'Z'=90   'a'=97  'z'=122
space=32  newline='\n'=10  tab='\t'=9  null='\0'=0
```

**Encoding the word "Hi😀" in UTF-8:**
```
'H' = 48        (1 byte)
'i' = 69        (1 byte)
'😀'= F0 9F 98 80 (4 bytes)
→ bytes: 48 69 F0 9F 98 80   (6 bytes total for 3 characters)
```

**Memory example (why byte-count ≠ character-count):**
The string "café" in UTF-8 is **5 bytes** (`63 61 66 C3 A9`) but **4 characters**. This trips up many programs that assume 1 byte = 1 character.

---

# 7. Programming Connection

### Python 3 (strings are Unicode code points; bytes are separate)
```python
s = "A中😀"
print(ord('A'))          # 65   (char → code point)
print(chr(65))           # 'A'  (code point → char)
print(len(s))            # 3    (three characters/code points)

b = s.encode('utf-8')    # convert to bytes
print(b)                 # b'A\xe4\xb8\xad\xf0\x9f\x98\x80'
print(len(b))            # 8    (bytes, not characters!)
print(b.decode('utf-8')) # 'A中😀'  (back to text)
```
> **Why Python 3 split `str` and `bytes`:** to force clarity. `str` = abstract text (code points). `bytes` = concrete encoded data. You must explicitly `.encode()`/`.decode()`, which prevents the silent encoding bugs that plagued Python 2.

### C (a char is literally one byte; strings are byte arrays)
```c
char c = 'A';           // stores the byte 65
printf("%d\n", c);      // 65  (print the byte as a number)
printf("%c\n", c);      // A   (print the byte as a character)
char *s = "中";          // in UTF-8 source: 3 bytes: E4 B8 AD, plus '\0'
```
> **Why C differs:** C's `char` IS a byte. C has no built-in Unicode concept — a "string" is just bytes ending in `\0`. You handle encoding yourself. This is raw and error-prone but maximally close to the hardware.

### JavaScript (UTF-16 internally — with famous gotchas)
```javascript
"A中😀".length          // 4 !!  (😀 counts as 2 UTF-16 "code units")
[..."A中😀"].length     // 3   (spread iterates real code points)
"A".charCodeAt(0)       // 65
String.fromCharCode(65) // "A"
```
> **Why JS is quirky here:** JS strings are UTF-16, so characters above U+FFFF (like emoji) take 2 code units, making `.length` misleading. A well-known interview gotcha.

### Dart (UTF-16 code units, with `runes` for real code points)
```dart
'A中😀'.length            // 4  (UTF-16 code units)
'A中😀'.runes.length      // 3  (actual code points)
'A'.codeUnitAt(0);        // 65
String.fromCharCode(65);  // 'A'
utf8.encode('中');         // [228, 184, 173]
```

---

# 8. Memory Representation

Storing the string "A中" in **UTF-8** starting at `0x6000`:
```
Address   Byte (hex)   Bits         Meaning
0x6000    41           0100 0001    'A' (1-byte char)
0x6001    E4           1110 0100    start of 3-byte sequence (中)
0x6002    B8           1011 1000    continuation byte
0x6003    AD           1010 1101    continuation byte
```
The leading bits (`0…` vs `1110…` vs `10…`) let a reader parse boundaries without any external length info — UTF-8 is **self-describing**.

Same string in **UTF-16LE** (little-endian):
```
Address   Byte   Meaning
0x6000    41     'A' low byte
0x6001    00     'A' high byte   (LE: low first)
0x6002    2D     '中' low byte
0x6003    4E     '中' high byte
```
Notice the byte-swapping — that's endianness in action.

---

# 9. Common Misconceptions

**❌ "ASCII and Unicode are competing / incompatible."**
✅ Unicode's first 128 code points **are** ASCII. UTF-8 encoding of any ASCII char is the *identical single byte*. Unicode extends ASCII, it doesn't replace it.

**❌ "1 character = 1 byte."**
✅ Only true for ASCII in UTF-8. `'中'` is 3 bytes, `'😀'` is 4. `len(bytes) ≠ len(text)` in general.

**❌ "UTF-8 uses more space than ASCII."**
✅ For English/ASCII text, UTF-8 is **byte-identical** to ASCII (1 byte each). It only costs more for non-ASCII characters.

**❌ "The number 5 and the character '5' are the same."**
✅ The character `'5'` is code point **53**. The number `5` is `5`. `'5' - '0' = 53 - 48 = 5` is how you convert a digit character to its value.

**❌ "Endianness affects text encoding in UTF-8."**
✅ UTF-8 has **no** endianness (byte order is fixed by the format). Endianness only bites UTF-16/UTF-32 and raw multi-byte integers.

**❌ "The CPU knows this byte is a letter."**
✅ Never. Meaning is imposed by the program's instructions/types, not by the byte or the CPU.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is the ASCII value of 'A'? Of '0'? *(65, 48)*
2. Convert `'z'` to its code point without a table. *(97+25 = 122)*
3. What's the difference between the character `'7'` and the integer `7`?

**Intermediate**
4. What is the difference between a character set and an encoding?
5. Why is UTF-8 backward-compatible with ASCII?
6. How many bytes does UTF-8 use for an emoji, and how does a reader know the length?

**Advanced**
7. Explain endianness. Is `0x12345678` stored as `12 34 56 78` or `78 56 34 12` on x86?
8. Why does `"😀".length === 2` in JavaScript?
9. Encode `'中'` (U+4E2D) into UTF-8 bytes, showing the bit manipulation.
10. What is a BOM and why do UTF-16/32 need one but UTF-8 doesn't?

---

# 11. Practice Questions

**Conceptual**
1. Explain the full chain from pressing 'A' on the keyboard to seeing it on screen.
2. Why did the world move from ASCII code pages to Unicode?

**Numerical**
3. What is `'M'`'s code point? *(77)* What character is code point 100? *('d')*

**Conversion**
4. Encode "Hé" in UTF-8 (hex bytes). *(48 C3 A9)*
5. What Unicode character is `U+0041`? What is `0x1F600`?

**Output Prediction**
6. Python: `print(len("café".encode("utf-8")))` → ?
7. JS: `console.log("a😀b".length)` → ?

**Reasoning**
8. Why can you jump into the middle of a UTF-8 stream and re-synchronize, but not a naive variable-length scheme?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write "OK" as ASCII decimal and as hex bytes. *(79 75 / 4F 4B)*
2. Convert the string "12" to bytes, then explain why it's different from the number 12.
3. Given bytes `E4 B8 AD`, count the leading 1s of the first byte to determine how many bytes this character spans.
4. Store `0xDEADBEEF` in memory in both big-endian and little-endian; write the 4 bytes for each.

---

# 13. Programming Exercises (Python)

**1 — Manual char↔code point (no ord/chr for the mapping logic):**
```python
def char_to_code(c):
    return ord(c)   # built-in for the base mapping
def digit_char_to_int(c):
    return ord(c) - ord('0')   # '7' -> 7
print(digit_char_to_int('7'))  # 7
```

**2 — Encode a code point to UTF-8 bytes by hand:**
```python
def utf8_encode(cp):
    if cp <= 0x7F:
        return [cp]
    elif cp <= 0x7FF:
        return [0xC0 | (cp >> 6), 0x80 | (cp & 0x3F)]
    elif cp <= 0xFFFF:
        return [0xE0 | (cp >> 12), 0x80 | ((cp >> 6) & 0x3F), 0x80 | (cp & 0x3F)]
    else:
        return [0xF0 | (cp >> 18), 0x80 | ((cp >> 12) & 0x3F),
                0x80 | ((cp >> 6) & 0x3F), 0x80 | (cp & 0x3F)]

print([hex(b) for b in utf8_encode(0x4E2D)])  # ['0xe4','0xb8','0xad']  中
```

**3 — Detect endianness of your machine:**
```python
import sys
print(sys.byteorder)   # 'little' on most PCs
```

---

# 14. Debugging Exercises

**1 — The classic encoding mismatch (mojibake):**
```python
data = "café".encode("utf-8")     # b'caf\xc3\xa9'
print(data.decode("latin-1"))     # ❌ 'cafÃ©' — wrong codebook!
print(data.decode("utf-8"))       # ✅ 'café'
```
✅ Lesson: always decode with the *same* encoding used to encode.

**2 — Treating a digit char as its value:**
```python
total = 0
for c in "123":
    total += c        # ❌ TypeError (can't add str)
    total += ord(c)   # ❌ wrong: adds 49,50,51
    total += int(c)   # ✅ correct: adds 1,2,3
```

**3 — Assuming byte length = char length:**
```python
name = "naïve"
print(len(name))                 # 5 characters
print(len(name.encode("utf-8"))) # 6 bytes (ï = 2 bytes)
# Truncating by bytes could split a character and corrupt it!
```

---

# 15. Summary

- Text → numbers (**code points**) → bytes (**encoding**) → bits. Two distinct layers.
- **ASCII:** 128 chars, 7 bits, English only. The original shared codebook.
- **Unicode:** one universal code point per character for *all* languages + emoji; ASCII-compatible for 0–127.
- **Encodings:** **UTF-32** (fixed 4B, simple/wasteful), **UTF-16** (2 or 4B, used by Windows/Java/JS), **UTF-8** (1–4B, ASCII-compatible, self-describing, endian-free — **the web standard**).
- **Endianness** = byte order of multi-byte values. **Little-endian** (x86) stores low byte first; **big-endian** (network order) stores high byte first. UTF-8 avoids the issue entirely.
- **The CPU never knows** if a byte is a letter or a number — the **program/type** decides.

---

# 16. Key Takeaways

1. **Character set ≠ encoding.** Unicode assigns numbers; UTF-8/16/32 store those numbers as bytes.
2. **UTF-8 won** because it's ASCII-compatible, compact, self-synchronizing, and endian-free.
3. **`len(text) ≠ len(bytes)`** in general — a lifelong source of bugs.
4. **Endianness** matters only when bytes cross machine/format boundaries.
5. The recurring theme returns: **bits are neutral; meaning comes from interpretation.**

---

# 17. Next Topic Connection

We've handled integers and text. But real programs also use **fractions and decimals** — `3.14`, `0.1`, huge and tiny scientific values. Integers can't express those. How does a computer store `3.14` in bits, and why does `0.1 + 0.2 != 0.3` in almost every language?

Next: **[05 - Floating Point (IEEE 754) & Boolean](./05%20-%20Floating%20Point%20and%20Boolean.md)** — the sign/exponent/mantissa format, why floats are *approximations*, precision limits, and the true meaning of *underflow*. We'll also cover the simplest data type of all: the **Boolean**.

---

## Answers to Section 11
- **Q3:** 'M'=77; code point 100 = 'd'.
- **Q4:** "Hé" → `48 C3 A9`.
- **Q5:** U+0041 = 'A'; 0x1F600 = 😀.
- **Q6:** 5 (café = c,a,f + é(2 bytes) = 5 bytes).
- **Q7:** 4 (😀 = 2 UTF-16 units + 'a' + 'b').
- **Q8:** UTF-8's continuation bytes start with `10`, distinct from any start byte, so you can scan forward/back to a boundary; a naive scheme with no markers can't tell payload from length.
