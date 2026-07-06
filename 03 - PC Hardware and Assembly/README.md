# PC Hardware & Assembly (Supplementary Module)

The **physical machine** you can actually hold, open, and build. The core roadmap (Modules 1–21) teaches what a computer *is* and *does* — conceptually, from transistors to the cloud. This companion module answers the parallel, hands-on question:

> **"If I opened the case, what are all these parts, why does each exist, and how would I choose and assemble them into a working PC?"**

It fills the practical, build-a-PC gaps that the conceptual roadmap intentionally skips — **motherboard, GPU, power supply, cooling, peripherals, ports**, the **32-bit vs 64-bit / x86 vs ARM** decision, and a **virtual PC-build + hardware-monitoring** lab.

> **Where this sits:** This is a *supplementary* module, not a replacement for roadmap **Module 3 (Data Representation)** — that content lives in `02 - Understanding Binary/` lessons 04–06. This folder occupies the `03` slot only because a physical-hardware primer belongs right after the Fundamentals. Read it any time after Module 1; it pairs naturally with Modules 5–7 (Architecture, CPU, Memory).

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [PC Hardware & Components](./01%20-%20PC%20Hardware%20and%20Components.md) | Every part inside the case — **case, motherboard, CPU + socket, RAM slots, GPU, storage, PSU, cooling** — what each does, how they physically connect (sockets, slots, buses, cables), and how to read a spec sheet |
| 02 | [Peripherals — Input, Output & External Devices](./02%20-%20Peripherals%20-%20Input%20Output%20and%20External%20Devices.md) | **Input** (keyboard/mouse/mic), **output** (monitor/speakers/printer), and **external** devices; the **ports** that connect them (USB, HDMI, Ethernet…); and how a keypress physically becomes a character on screen |
| 03 | [System Architecture — 32-bit, 64-bit, x86 & ARM](./03%20-%20System%20Architecture%20-%2032-bit%2064-bit%20x86%20ARM.md) | What "**64-bit**" really means (registers, address space, the 4 GB wall), **x86 vs ARM** (CISC vs RISC in the real world), why your phone is ARM and your laptop might be either, and how software matches the machine |
| 04 | 🛠️ [Project — Build a PC Virtually & Monitor Your Hardware](./04%20-%20Project%20-%20Build%20a%20PC%20Virtually%20and%20Monitor%20Hardware.md) | **Do it:** spec a compatible PC on paper (checking every socket/wattage/clearance), then use **Task Manager, `psutil`, and BIOS/UEFI** to inspect the real machine you're on — CPU, RAM, disk, and boot settings |

## Where this sits in the roadmap

```
   MODULE 1: Computer Fundamentals    (what a computer is — conceptual)
   MODULE 2: Binary Understanding
 ▶ 03 - PC Hardware & Assembly        ← YOU ARE HERE (the physical machine + build)
   MODULE 4: Digital Logic
   MODULE 5-7: Architecture · CPU · Memory  (how the hardware works, deeply)
```

> **The one idea to carry forward:** Every abstract box in Module 1's diagrams — "CPU," "RAM," "I/O" — is a **physical component you can buy, hold, and plug in**, constrained by real sockets, wattage, heat, and physical dimensions. Understanding the hardware makes the concept concrete, and understanding the concept makes you a better buyer, builder, and debugger of the hardware.
