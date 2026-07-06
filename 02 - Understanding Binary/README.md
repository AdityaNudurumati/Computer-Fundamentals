# Understanding Binary

This folder covers the **language of the machine** — how computers represent *everything* (numbers, text, images, sound, video, instructions) using only two symbols: **0** and **1** — and how the physical machine stores and processes those bits.

## Lessons (read in order — each builds on the last)

| # | Lesson | What You'll Understand | Key "Why?"s answered |
|---|--------|------------------------|----------------------|
| 01 | [Understanding Binary — The Complete Guide](./01%20-%20Understanding%20Binary.md) | Why binary exists, bits, bytes, voltage, place value, basic conversions | Why binary? Why not decimal? |
| 02 | [Number Systems & Conversions](./02%20-%20Number%20Systems%20and%20Conversions.md) | Bits, nibbles, bytes, words; decimal, binary, octal, hex; all conversions | Why 8 bits/byte? Why hex? |
| 03 | [Binary Arithmetic & Signed Numbers](./03%20-%20Binary%20Arithmetic%20and%20Signed%20Numbers.md) | Binary math, signed/unsigned, sign bit, 1's/2's complement, overflow/underflow | Why 2's complement? Why is the first bit sometimes the sign? |
| 04 | [Character Encoding](./04%20-%20Character%20Encoding.md) | ASCII, Unicode, UTF-8/16/32, endianness | Why ASCII? Why Unicode? Why UTF-8? How does the CPU know 65 vs 'A'? |
| 05 | [Floating Point (IEEE 754) & Boolean](./05%20-%20Floating%20Point%20and%20Boolean.md) | Sign/exponent/mantissa, why 0.1+0.2≠0.3, precision, true underflow, booleans | Why are floats approximate? Why biased exponent? |
| 06 | [Media as Binary — Images, Audio, Video](./06%20-%20Media%20as%20Binary%20-%20Images%20Audio%20Video.md) | Pixels, RGB, RGBA, color depth, resolution, audio sampling, video frames, compression | Why RGB? Why 8 bits/channel? Why 44,100 Hz? |
| 07 | [Memory, the Machine & Languages](./07%20-%20Memory%20the%20Machine%20and%20Languages.md) | Variables in memory, bitwise ops, fetch-decode-execute, compilers, Python vs C, the OS | How does RAM store bits? How does the CPU fetch? How does Python know a var is int? How does C differ? How does the OS interact with binary? |
| 08 | 🛠️ [Project — Number-Systems & Bitwise Toolkit](./08%20-%20Project%20-%20Number%20Systems%20and%20Bitwise%20Toolkit.md) | **Build it:** from-scratch base converters, two's-complement encode/decode, a 32-bit IEEE-754 float decoder, UTF-8 encoder, and a bitwise toolkit — the whole Binary module as runnable code |

## The One Big Idea (repeated in every lesson)

> **Bits are neutral. Meaning is imposed from above.**
> The same byte `01000001` is the number 65, the letter 'A', part of a color, or a CPU instruction — depending *entirely* on how the program interprets it. The CPU itself never "knows." Hold onto this and everything else clicks.

## Why start the whole journey here?

Everything a computer does — running Python, rendering a webpage, storing a photo — eventually becomes **binary flowing through wires as electricity**. Understand binary deeply and every higher layer (hardware, OS, processes, threads) becomes far easier.

> **Foundational truth:** A computer does not "understand" numbers or letters. It only detects **voltage: high or low**. Binary is how we humans agree on what those voltages *mean*.

## Suggested study method

1. Read a lesson top-to-bottom (don't skip the "Why").
2. Do the **Mini Exercises** (Section 12) *by hand* — no computer.
3. Run the **Programming Exercises** (Section 13) in Python to see it live.
4. Test yourself with the **Interview Questions** (Section 10) and **Practice Questions** (Section 11); answers are at the bottom of each file.
5. Move to the next lesson only when Section 16 (Key Takeaways) feels obvious.
