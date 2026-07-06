# Peripherals — Input, Output & External Devices

> **How to read this document:** Module 1 drew "I/O" as two arrows pointing into and out of the computer. Lesson 01 opened the case. This lesson opens **those arrows**: the real keyboards, mice, monitors, printers, and the **ports** they plug into. The centerpiece is a full trace — *what physically happens between pressing a key and seeing the letter appear* — so "I/O" stops being magic.

---

# 1. Definition

### What is a peripheral?

A **peripheral** is any device that connects to the computer to **get data in, put data out, or both** — but is *not* one of the core internal components (CPU/RAM/motherboard) that do the computing itself. "Peripheral" literally means "on the edge" — these live at the boundary between the computer and the world.

Three categories:

| Category | Direction | Job | Examples |
|---|---|---|---|
| **Input devices** | world → computer | turn your actions/the environment into bits | keyboard, mouse, mic, webcam, scanner, touchscreen |
| **Output devices** | computer → world | turn bits into something you can sense | monitor, speakers, printer, headphones |
| **External / storage / hybrid** | both ways | store data or do both in+out | USB flash drive, external SSD, network, printer-scanner |

> **New word — "peripheral":** a device on the *periphery* (edge) of the system, attached via a **port** or wireless link. The CPU, RAM, and motherboard are the "core"; everything you plug in is peripheral.

> **New word — "port":** a physical connector on the computer (usually on the motherboard's rear I/O panel or the case) where a peripheral's cable plugs in — USB, HDMI, Ethernet, audio jack, etc.

### Why do peripherals exist? Why aren't they "inside"?

Because the **world is analog and human, but the computer is digital**. A keyboard exists to convert the *physical act of pressing a key* into a **number** the CPU understands. A monitor exists to convert **numbers in memory** back into *light your eyes can read*. Peripherals are **translators** between the human/analog world and the binary machine. They're separate so you can mix and match (any keyboard with any PC) and replace them independently.

---

# 2. Real-world Analogy

### The "office worker in a sealed room" analogy

Imagine a brilliant worker (the **CPU**) locked in a sealed, windowless room. They can think and calculate at superhuman speed — but they can't see, hear, or touch the outside world. To be useful, they need:

- **A mail slot for incoming letters** = **input devices**. Someone outside writes a note ("press K"), slips it through the slot; the worker reads it. Keyboard, mouse, mic all work this way — they *push notes in*.
- **A mail slot for outgoing letters** = **output devices**. The worker writes a result and pushes it out; outside, it's turned into something you can see or hear. Monitor, speakers, printer.
- **A filing cabinet just outside the door** = **external storage** (USB drive) — notes the worker can send out to keep, and pull back later.
- **The specific shape of each mail slot** = the **ports**. A round slot only takes round letters (a USB plug won't fit an HDMI port).

> **Why this analogy matters:** the CPU never "touches" the keyboard. It only ever receives and sends **notes (numbers)**. Every peripheral's entire job is converting *world ↔ notes*. Hold onto this — it's exactly what the keypress trace in Section 4 shows.

---

# 3. Internal Working

### The rear I/O panel — the computer's face to the world

On the back of a desktop (the edge of a laptop) is a row of **ports**. Each has a shape and a purpose:

```
   ┌──────────────── REAR I/O PANEL ────────────────┐
   │  ⬛ USB-A     ⬛ USB-A      keyboard, mouse,      │
   │  ▭ USB-C                   flash drives, most    │
   │                            peripherals           │
   │  ▬ HDMI      ▬ DisplayPort  → MONITOR (video out) │
   │  ▤ Ethernet (RJ45)          → NETWORK (wired)     │
   │  ◉ 3.5mm audio (green/pink) → speakers / mic      │
   └──────────────────────────────────────────────────┘
```

| Port | Carries | Typical device |
|---|---|---|
| **USB** (A / C) | general data + power, both directions | keyboard, mouse, flash drive, webcam, phone |
| **HDMI / DisplayPort** | video (+ audio) out | monitor, TV |
| **Ethernet (RJ45)** | network data | router/internet (wired) |
| **3.5 mm jack** | analog audio | speakers, headphones, mic |
| **Thunderbolt** (over USB-C) | very fast data + video + power | docks, external GPUs, fast drives |

> **New word — "USB" (Universal Serial Bus):** the near-universal port for peripherals. It carries data *and* delivers power (which is why it charges your phone), and it's **hot-pluggable** — you can connect/disconnect without rebooting.

### How a peripheral talks to the CPU: controllers, drivers, and interrupts

A peripheral can't just "talk CPU." Three things bridge the gap:

1. **Device controller** — a small chip (on the motherboard or in the device) that speaks the peripheral's language on one side and the computer's bus on the other. E.g., the **USB controller** manages all USB ports.
2. **Driver** — a piece of software (part of the OS, Module 8) that knows how to command a specific device. "How to tell *this* printer to print" lives in its driver.
3. **Interrupt** — instead of the CPU constantly asking "any key pressed? any key pressed?" (wasteful **polling**), the device **interrupts** the CPU only when something happens: "Hey! A key was pressed — handle it now." The CPU pauses, deals with it, and resumes.

> **New word — "interrupt":** a hardware signal that makes the CPU stop what it's doing, jump to a special routine to handle an event, then resume. It's how the computer reacts *instantly* to a keypress or mouse move without wasting time checking. (Full detail in `08 - Operating Systems`.)

> **New word — "driver":** software that translates the OS's generic commands ("draw," "print," "read key") into the exact signals a *specific* device model needs. This is why plugging in a new printer sometimes means "installing drivers."

---

# 4. Step-by-Step Explanation

### The full journey of a single keypress: "K" → letter on screen

This is the whole point of the lesson. Every arrow in Module 1's I/O diagram, made concrete:

```
1. YOU PRESS 'K'
   A physical switch under the key closes an electrical circuit.

2. KEYBOARD CONTROLLER DETECTS IT
   A tiny chip in the keyboard scans its grid of switches, finds K closed,
   and produces a "scancode" — a NUMBER identifying which key (not the letter!).

3. SIGNAL TRAVELS DOWN THE USB CABLE
   The scancode is sent as bits over the USB cable to the PC's USB controller.

4. USB CONTROLLER RAISES AN INTERRUPT
   The controller signals the CPU: "input ready!" The CPU pauses its current
   work and jumps to the keyboard interrupt handler (in the OS).

5. THE OS / DRIVER TRANSLATES SCANCODE → CHARACTER
   The keyboard driver maps scancode → the character 'K', applying your layout
   (QWERTY? shift held? → uppercase 'K', code 75 in ASCII/Unicode — Module 2!).

6. THE OS DELIVERS 'K' TO THE ACTIVE PROGRAM
   Whatever window has focus (your editor) receives the character in its input
   buffer — a spot in RAM.

7. THE PROGRAM DECIDES WHAT TO DO
   The editor appends 'K' to your document (data in RAM) and asks to redraw.

8. THE CPU/GPU RENDER THE LETTER
   The program computes which pixels form a 'K' in your font; the GPU writes
   those pixel values into the framebuffer (a region of VRAM — Lesson 01's
   memory map).

9. THE MONITOR DISPLAYS IT
   The GPU streams the framebuffer over HDMI/DisplayPort; the monitor lights
   the corresponding pixels. You SEE 'K'.
```

> **The astonishing part:** all nine steps happen in **a few milliseconds**, faster than you perceive. And notice steps 2 and 5: the keyboard sends a **scancode (a key ID)**, and the *software* decides it means 'K'. That's why the *same* keyboard types different letters under a French vs English layout — **the bits are neutral; the OS imposes the meaning.** (The recurring theme, now in your fingertips.)

### Input vs output, traced in one line each

```
INPUT  (mic):   sound waves → microphone → analog voltage → ADC chip →
                numbers (samples) → RAM → program.        [world → bits]

OUTPUT (speaker): numbers in RAM → DAC chip → analog voltage →
                speaker cone moves → sound waves → your ear.  [bits → world]
```

> **New words — "ADC / DAC":** Analog-to-Digital Converter (turns real-world signals like sound/light into numbers) and Digital-to-Analog Converter (turns numbers back into signals). Every mic, camera, and speaker has one. They are the literal border crossing between analog reality and the digital machine.

---

# 5. Visual Diagrams

### The three device categories around the CPU

```
        INPUT DEVICES                                OUTPUT DEVICES
   (world → bits)                                    (bits → world)
   keyboard  ─┐                                    ┌─ monitor
   mouse     ─┤                                    ├─ speakers
   mic       ─┤        ┌──────────────────┐        ├─ printer
   webcam    ─┼──ports─▶│  CPU + RAM       │─ports─▶├─ headphones
   scanner   ─┤        │  (the "core")    │        └─
   touchscr. ─┘        └────────┬─────────┘
                                │  both directions
                       ┌────────▼─────────┐
                       │ EXTERNAL / STORAGE │  USB flash drive, external SSD,
                       │ (in AND out)       │  network (Ethernet/Wi-Fi)
                       └────────────────────┘
```

### Polling vs interrupts (why your PC isn't wasting 100% CPU watching the keyboard)

```
   POLLING (wasteful):                 INTERRUPTS (efficient):
   CPU: "key? no. key? no. key?        CPU: (doing real work) ...
        no. key? no..."  ← forever          keyboard: "⚡ INTERRUPT: key K!"
   → CPU busy doing nothing useful      CPU: handle K, then resume work
```

### The ports at a glance

```
   PORT            SHAPE      DIRECTION        CARRIES
   ────────────────────────────────────────────────────────
   USB-A / USB-C   ▭ / ⬛      in + out + power  almost anything
   HDMI / DP       ▬          out               video (+audio)
   Ethernet        ▤          in + out          network data
   3.5mm audio     ◉          out or in         analog sound
   Thunderbolt     ▭(USB-C)   in + out + power  fast data + video
```

---

# 6. Examples

**Example — same keyboard, different letters:** Set your OS keyboard layout to French (AZERTY). Now the physical key that typed 'Q' types 'A'. The keyboard hardware sent the *identical scancode* both times; only Step 5 (the OS mapping) changed. Proof that meaning is imposed by software.

**Example — why a wireless mouse still "just works":** A Bluetooth/2.4 GHz mouse replaces the USB *cable* with radio, but the flow is identical: motion sensor → controller → number → (wireless) → receiver → USB-like interrupt → OS → moves the cursor (an output redraw).

**Example — a printer is output; a scanner is input; an all-in-one is both.** A multifunction printer contains *two* peripherals in one box, using two data paths — bits→paper (print) and paper→bits (scan, via a light sensor + ADC).

**Example — the USB flash drive is a hybrid:** it's storage you can read *and* write, hot-plugged over USB. To the OS it appears as a removable disk — input when you copy files off it, output when you copy files onto it.

**Example — a touchscreen is input and output stacked:** a display (output) with a transparent touch-sensing layer (input) glued on top — which is why a phone screen both shows and feels.

---

# 7. Programming Connection

Peripherals surface in code as **input/output operations** — which, underneath, are OS **system calls** (Module 8) driven by the interrupts above.

### Python — reading input (keyboard) and producing output (screen)
```python
name = input("Type your name: ")   # INPUT: keypresses → scancodes → OS → 'name'
print("Hello,", name)              # OUTPUT: string → OS → GPU → pixels on monitor
```
Every character you typed rode through all 9 steps of Section 4 before `input()` ever saw it.

### Python — writing to a *file on a USB drive* (external storage device)
```python
# Writing to external storage is output to a peripheral, via OS syscalls.
with open("E:/notes.txt", "w") as f:   # E: might be a USB flash drive
    f.write("saved to the peripheral\n")
```

### C — the raw truth: I/O is a call to the OS
```c
#include <unistd.h>
int main() {
    // write() is a SYSTEM CALL: it asks the OS to send bytes to an output
    // device (fd 1 = the screen). The OS + driver + controller do the rest.
    write(1, "Hi from an output device\n", 25);
    return 0;
}
```

### JavaScript & Dart — the same idea, higher up
```javascript
const name = prompt("Your name?");   // input peripheral
console.log("Hi " + name);           // output peripheral
```
```dart
import 'dart:io';
void main() {
  stdout.write("Your name? ");           // output
  final name = stdin.readLineSync();     // input
  print("Hi $name");
}
```

> **The unifying idea:** `input`/`print`/`read`/`write` in *every* language are thin wrappers over OS **system calls** that command peripherals through drivers, controllers, and interrupts. When you write `print(x)`, you are — five layers down — telling the GPU to light pixels. Lesson 04's monitoring project watches these devices live.

---

# 8. Memory Representation

Peripherals don't live in normal RAM — they're reached through **memory-mapped I/O** and dedicated buffers. What actually sits in memory for our keypress:

```
Address (conceptual)     Contents         Meaning
──────────────────────────────────────────────────────────────────────
0x1000 (kbd buffer)      0100 1011        the byte 75 = ASCII/Unicode 'K'
                                          (Module 2! bits → character)
0x2000 (input buffer)    ...4B...         the editor's text buffer gains 'K'
0xC010_0000 (framebuffer)[pixel bytes]    the pixels that draw a 'K' glyph
0xFEC0_0000 (kbd ctrlr)  status/interrupt the USB controller's registers
```

> **The profound point (recurring theme):** the number **`0100 1011` (75)** is just bits. In the keyboard buffer, the OS treats it as the *character* 'K'. If those same bits sat in the framebuffer, they'd be a *pixel's brightness*. In an instruction stream, they'd be an *opcode*. **Bits are neutral; the peripheral, the address, and the program decide the meaning.** A keypress is this theme made physical: your finger creates a number, and layers of software agree on what it means.

---

# 9. Common Misconceptions

**❌ "The keyboard sends the letter 'K' to the computer."**
✅ The keyboard sends a **scancode** — a number identifying the *key*, not the *letter*. The OS maps it to a character using your layout, shift state, etc. That's why layout settings change what you type.

**❌ "The CPU constantly watches the keyboard for keypresses."**
✅ That would waste the whole CPU (polling). Instead, the device raises an **interrupt** only when something happens, so the CPU does real work until needed.

**❌ "A monitor is part of the computer."**
✅ It's an **output peripheral** — a translator from framebuffer bits to light. You can swap it freely; the computation is unchanged.

**❌ "USB is just for data."**
✅ USB carries **data and power**, both directions, and is **hot-pluggable**. That combination is why one port charges your phone, runs a mouse, and reads a flash drive.

**❌ "Plugging in the device is enough; software isn't involved."**
✅ A **driver** must know how to command the specific device. New/unusual devices need drivers installed; standard ones (keyboard/mouse/flash drive) ship with the OS.

**❌ "Digital devices don't deal with analog."**
✅ Mics, cameras, and speakers straddle the border with **ADC/DAC** chips — the real world is analog, and *something* must convert it to/from numbers.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a peripheral? Give two input, two output, and one hybrid example.
2. What is a port? Name three common ports and what each connects.
3. What is the difference between an input and an output device?

**Intermediate**
4. Walk through what happens, step by step, when you press a key until the letter appears.
5. What is a device driver and why is it needed?
6. Why does the same physical keyboard type different characters under different layouts?

**Advanced**
7. Explain interrupts vs polling and why interrupts are used for input devices.
8. What is memory-mapped I/O and how does the CPU communicate with a device through it?
9. What role do ADC and DAC chips play, and which peripherals need them?
10. A keypress produces a *scancode*, not a character — where and how does it become a character?

---

# 11. Practice Questions

**Conceptual**
1. Classify each as input/output/hybrid: microphone, printer, touchscreen, USB SSD, webcam, speakers, Ethernet port.
2. In your own words, why is the CPU described as "sealed in a room" that only exchanges numbers?
3. Why are peripherals separate, swappable devices rather than built into the CPU?

**Reasoning**
4. Your keyboard suddenly types wrong symbols (`"` instead of `@`). No hardware changed. What's the likely cause?
5. Why would a game feel more responsive using interrupts than if the OS polled the mouse 60 times a second?
6. A friend says "my new drawing tablet won't work even though it's plugged in." What's the most likely missing piece?

**Trace**
7. Number these keypress steps in order: [OS maps scancode→char], [key switch closes], [interrupt fires], [GPU draws glyph], [scancode travels over USB], [program appends char].

**Identification**
8. Match port → device: HDMI, USB-A, Ethernet, 3.5mm → speakers, monitor, flash drive, router.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Look at your own computer's ports. Draw them and label each one's type and what you'd plug in.
2. Change your OS keyboard layout to another language for 30 seconds, type your name, and watch the letters differ — then switch back. Explain what changed (and what didn't).
3. Write the 9-step keypress journey from memory, then check it against Section 4.
4. List every peripheral you used in the last hour and tag each input/output/hybrid.

---

# 13. Programming Exercises (Python)

**1 — Prove input is just numbers becoming meaning:**
```python
ch = input("Press one key then Enter: ")[0]
print(f"You typed '{ch}', which is code {ord(ch)} in Unicode.")
# ord('K') -> 75  (the same 0100 1011 from Section 8)
```

**2 — Simulate a scancode → character map (like the OS driver does):**
```python
# A tiny 'keyboard driver': scancodes → characters, with a shift modifier.
SCANCODE = {30: 'a', 31: 's', 32: 'd'}          # made-up scancodes
def to_char(scancode, shift=False):
    ch = SCANCODE.get(scancode, '?')
    return ch.upper() if shift else ch

print(to_char(30))            # 'a'
print(to_char(30, shift=True))# 'A'  -> same key, different meaning (layout/shift)
```

**3 — Output to an external storage peripheral and read it back:**
```python
path = "peripheral_test.txt"          # use a USB drive path to target that device
with open(path, "w") as f:            # OUTPUT to storage peripheral
    f.write("hello device\n")
with open(path) as f:                 # INPUT from storage peripheral
    print("read back:", f.read().strip())
```

---

# 14. Debugging Exercises (spot the mistake)

**1 — Blaming hardware for a software mapping:**
> "My keyboard is broken — pressing @ gives me a quote mark!"
✅ Hardware is fine; the **OS keyboard layout** is set to a different region (e.g., UK vs US). The scancode is unchanged; the *mapping* differs. Fix: correct the layout in OS settings.

**2 — Expecting a device to work with no driver:**
```
Plugged in a specialty MIDI controller → nothing happens.
```
✅ Standard devices have built-in drivers; unusual ones don't. The OS can't command it until the **driver** is installed. Not a broken port.

**3 — Treating a scancode as a character:**
```python
# BUG: assuming the raw key number is the letter
scancode = 30
print("You typed:", scancode)   # prints 30, not 'a'
```
✅ A scancode identifies the *key*, not the character. You must **map** it (via a layout table) to get the character — exactly Step 5 of the journey.

---

# 15. Summary

- A **peripheral** is an edge device that gets data **in** (input), **out** (output), or **both** (hybrid/storage) — translating between the analog/human world and the digital machine.
- Peripherals connect through **ports** (USB, HDMI, Ethernet, audio, Thunderbolt), each with a shape and purpose; **USB** is the universal, powered, hot-pluggable one.
- The CPU talks to devices through a **controller** (chip), a **driver** (software), and **interrupts** (react instantly instead of wasteful polling), often via **memory-mapped I/O**.
- A **keypress** travels 9 steps: switch → scancode → USB → interrupt → OS maps scancode→char → program → GPU renders → monitor — in milliseconds.
- The keyboard sends a **key ID (scancode)**, and *software* decides the character — the "bits are neutral" theme, felt through your fingertips.
- Mics/cameras/speakers cross the analog↔digital border via **ADC/DAC** chips.

---

# 16. Key Takeaways

1. **Peripherals are translators** between the analog world and the binary CPU — input converts world→bits, output converts bits→world.
2. **The CPU only ever exchanges numbers**; it never "touches" a device — controllers, drivers, and interrupts bridge the gap.
3. **Interrupts, not polling**, let the machine react instantly to input without wasting the CPU.
4. **A scancode is not a character** — the OS imposes meaning, which is why layouts change what you type (the recurring theme, physical).
5. **All `input`/`print`/`read`/`write` in every language** are thin wrappers over OS calls that ultimately drive real peripherals.

---

# 17. Next Topic Connection

You can now put data in and get it out. But there's a deeper question about the machine *itself*: when you buy a CPU or install an OS, you see labels like **"64-bit," "x86," "ARM."** What do those mean, and why must your software *match* your machine?

> *"Why is there a 32-bit and a 64-bit version of a program? Why does my phone use ARM but my laptop uses x86 — and why can't I just run any app on any chip?"*

That is **Lesson 03 — System Architecture: 32-bit, 64-bit, x86 & ARM**, where you'll learn what a CPU's "bit-width" physically means (register size, how much RAM it can address, the famous 4 GB wall) and why the *instruction set* is a contract software must be built for.

> **The through-line:** *the parts* (Lesson 01) → *connecting them to the world* (here) → *the architecture those parts speak* (Lesson 03) → *building and measuring it all yourself* (Lesson 04). You've wired the machine to the world; next, learn the machine's own native language. 🧬

---

## Answers to Section 11
- **Q1:** input: microphone, webcam; output: printer, speakers; hybrid: touchscreen, USB SSD, Ethernet port.
- **Q4:** wrong **OS keyboard layout** — scancode unchanged, mapping differs.
- **Q6:** the device's **driver** isn't installed.
- **Q7:** key switch closes → scancode travels over USB → interrupt fires → OS maps scancode→char → program appends char → GPU draws glyph.
- **Q8:** HDMI→monitor, USB-A→flash drive, Ethernet→router, 3.5mm→speakers.
