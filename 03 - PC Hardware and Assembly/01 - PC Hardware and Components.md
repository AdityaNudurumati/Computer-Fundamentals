# PC Hardware & Components — The Physical Machine

> **How to read this document:** In Module 1 you learned *what a computer is* — CPU, RAM, storage, I/O, all abstract boxes. This lesson opens the case and shows you the **real, physical parts** those boxes are made of: the ones you can buy, hold, and plug together. It assumes you know Module 1's model. We answer, for every part: *what is it, why does it exist, how does it physically connect, and how do you read its spec?*

---

# 1. Definition

### What is "PC hardware"?

**PC hardware** is the set of **physical components** that, when assembled and powered, form a working computer. Each component is a discrete part you can purchase separately, and each maps to a role you already met in the von Neumann model:

| Physical part | Von Neumann role (Module 1) | One-line job |
|---|---|---|
| **Case (chassis)** | (the box) | Houses and protects everything; controls airflow |
| **Motherboard** | the **bus** + all connections | The backbone every other part plugs into |
| **CPU** | the processor (Control Unit + ALU) | Executes instructions |
| **RAM (memory modules)** | main memory | Fast, volatile working memory |
| **Storage (SSD/HDD)** | storage | Permanent, non-volatile files |
| **GPU (graphics card)** | a specialized processor | Draws pixels; parallel math |
| **PSU (power supply)** | (not in the model) | Converts wall AC → clean DC for the parts |
| **Cooling (fans/heatsinks)** | (not in the model) | Removes heat so parts don't overheat |

> **New word — "component":** a self-contained physical part with a defined connector. You can swap most components independently — that modularity is what makes a PC a *build*, not a single sealed object.

> **The key realization:** The von Neumann diagram has 4 boxes. A real PC has ~7 core components because two of them — **power** and **cooling** — are *physical necessities* the abstract model ignores. Electricity must be converted and delivered; heat must be removed. Ignore either and the machine dies. **Concepts don't overheat; hardware does.**

### Why does each component exist as a *separate* part?

Because they have wildly different jobs, upgrade cycles, and failure rates. Keeping them modular lets you upgrade RAM without replacing the CPU, swap a dead PSU without touching storage, or add a GPU years later. This **modularity** is the entire reason "building a PC" is a thing.

---

# 2. Real-world Analogy

### The "workshop" analogy

Extend Module 1's kitchen into a full workshop building:

- **The building itself (walls, doors, ventilation)** = the **case** — holds everything, lets air flow through.
- **The workbench with all the wiring and outlets** = the **motherboard** — everything else bolts onto it and connects through it.
- **The master craftsman** = the **CPU** — does the actual work, one task at a time (very fast).
- **The workbench surface where current materials sit** = the **RAM** — instant reach, cleared at day's end.
- **The storeroom** = the **storage (SSD/HDD)** — keeps everything overnight.
- **A specialist hired just for one repetitive task (e.g., painting thousands of tiny parts at once)** = the **GPU** — thousands of simple workers in parallel.
- **The building's electrical transformer** = the **PSU** — turns the city's high voltage into the exact voltages each tool needs.
- **The ventilation and AC system** = the **cooling** — without it, the hard-working craftsman and machines overheat and stop.

> **Why this matters:** Notice the PSU and ventilation aren't "workers" — they're **infrastructure**. A workshop with the best craftsman but no power or no ventilation produces nothing. Same for a PC.

---

# 3. Internal Working

### The physical layout inside a desktop case

```
   ┌───────────────────────── CASE (chassis) ──────────────────────────┐
   │                                                                    │
   │   ┌──────── MOTHERBOARD ─────────┐        ┌────────────────────┐   │
   │   │   ┌────────┐   ┌───────────┐ │        │   PSU (power        │   │
   │   │   │  CPU   │   │ RAM slots │ │        │   supply unit)      │   │
   │   │   │(socket)│   │ (DIMM x4) │ │        │  AC in ──▶ DC out   │   │
   │   │   │  + fan │   │ ▓ ▓ ▓ ▓   │ │        └───────┬─────────────┘   │
   │   │   └────────┘   └───────────┘ │                │ power cables    │
   │   │                              │◀───────────────┘ to every part   │
   │   │   PCIe slot ──▶ ┌──────────┐ │                                  │
   │   │                 │   GPU    │ │        ┌─────────────────────┐   │
   │   │                 │ (+ fans) │ │        │  STORAGE            │   │
   │   │   M.2 slot ▓    └──────────┘ │        │  SSD (SATA/NVMe)    │   │
   │   │   SATA ports ═══════════════════════▶ │  HDD                │   │
   │   └──────────────────────────────┘        └─────────────────────┘   │
   │                                                                      │
   │   Rear I/O panel:  [USB] [HDMI] [Ethernet] [audio] ...  (external)   │
   │   Case fans: ▶▶▶ intake ......... exhaust ▶▶▶  (airflow front→back)  │
   └──────────────────────────────────────────────────────────────────────┘
```

Now let's go part by part — what it is, how it connects, and how to read its spec.

### 1) The Motherboard — the backbone

The **motherboard** (or "mobo/board") is a large printed circuit board (PCB) with **etched copper traces** — the physical wires of the **buses** you met in Module 1's von Neumann diagram. Every other component connects *to* or *through* it.

Key parts on the board:
- **CPU socket** — where the CPU sits. Comes in specific types (e.g., Intel **LGA 1700**, AMD **AM5**). A CPU only fits its matching socket — this is the #1 compatibility rule.
- **RAM slots (DIMM slots)** — long slots (usually 2 or 4) for memory modules. Keyed to a generation (DDR4 vs DDR5 — *not* interchangeable).
- **PCIe slots** — long expansion slots for the GPU and other cards (**PCI Express**).
- **M.2 slots** — small slots for modern NVMe SSDs (a stick, no cable).
- **SATA ports** — connectors for older SSDs/HDDs (via a cable).
- **Chipset** — a support chip that manages communication between the CPU and slower parts (USB, SATA, extra PCIe lanes).
- **Power connectors** — where the PSU plugs in (a 24-pin main + an 8-pin CPU connector).
- **Rear I/O panel** — the row of ports facing outside the case (USB, HDMI, Ethernet, audio).

> **New word — "socket":** a physical mount with hundreds/thousands of pins that a chip drops into and clamps down. The socket type determines which CPUs fit — **CPU and motherboard must share a socket.**

> **New word — "bus" (revisited):** those copper traces *are* the address/data/control buses from Module 1. On a real board you can literally see them as thin lines snaking between the CPU socket and the RAM slots.

**How to read a motherboard spec:** *"AM5, DDR5, PCIe 5.0, 4× DIMM, 2× M.2, ATX."* → It takes AMD AM5 CPUs, DDR5 memory, has fast PCIe 5.0 slots, four RAM slots, two M.2 SSD slots, and is full **ATX** size (must fit an ATX case).

### 2) The CPU — the worker (physical view)

You met the CPU conceptually in Modules 1, 5, 6. Physically it's a small square chip (~4×4 cm) that drops into the socket. On its underside (or the socket's) are hundreds–thousands of tiny **pins/pads** carrying power and signals.

It **cannot run without a cooler on top** — it turns almost all its electrical power into heat. A **heatsink + fan** (or liquid cooler) presses onto it through a thin layer of **thermal paste** (fills microscopic gaps so heat transfers well).

**How to read a CPU spec:** *"6 cores / 12 threads, 3.5 GHz base / 4.9 GHz boost, 65 W TDP, AM5."*
- **cores/threads** → how many things it runs truly-parallel / with hyper-threading (Module 6).
- **base/boost GHz** → clock speed, calm vs turbo (Module 1's "heartbeat").
- **TDP (Thermal Design Power, watts)** → roughly how much heat the cooler must remove and how much power it draws. Higher TDP → beefier cooler + PSU needed.
- **socket (AM5)** → must match the motherboard.

### 3) RAM — physical modules

RAM comes as **DIMM sticks** (Dual In-line Memory Module) that clip into the DIMM slots. Installing two matched sticks enables **dual-channel** (two lanes to memory → more bandwidth).

**How to read a RAM spec:** *"32 GB (2×16 GB) DDR5-6000, CL30."*
- **32 GB** total capacity; **2×16 GB** = two sticks (dual-channel).
- **DDR5** generation — must match what the motherboard/CPU support (a DDR5 stick physically will not fit a DDR4 slot — the notch is in a different place).
- **6000** = data rate (MT/s, mega-transfers/sec) — higher = faster.
- **CL30** = CAS latency — lower = snappier response. (Bandwidth vs latency, echoing Module 7.)

### 4) Storage — SSD & HDD (physical view)

- **HDD (Hard Disk Drive):** spinning magnetic platters + a moving read/write head. Cheap, huge, **mechanically slow** (moving parts). Connects via a **SATA** data cable + power cable.
- **SATA SSD:** flash memory (no moving parts) in a 2.5" case; still limited by the older SATA cable's speed (~550 MB/s).
- **NVMe SSD (M.2):** flash on a gumstick-sized board that plugs directly into an **M.2 slot** on the motherboard and talks over **PCIe** — *no cable*, and **many times faster** than SATA (several GB/s).

> **New word — "NVMe":** Non-Volatile Memory Express — the modern protocol that lets SSDs talk to the CPU over the fast PCIe bus instead of the old SATA cable. This is why a new laptop feels instant: NVMe storage. (Full internals in `10 - File Systems/03`.)

### 5) The GPU — the parallel specialist

The **GPU (Graphics Processing Unit)** is a whole second processor specialized for doing *thousands of simple math operations at once* — perfect for drawing millions of pixels, and (as it turns out) for AI, video, and scientific computing.

Physically it's a large card that plugs into the **PCIe x16** slot and usually needs its **own power cables** from the PSU (it's often the hungriest part in the machine). It has its own **VRAM** (video memory) and its own cooling fans.

- **Integrated GPU (iGPU):** built into many CPUs — enough for desktop use and video, no separate card needed.
- **Discrete GPU (dGPU):** a separate card — needed for gaming, 3D, heavy AI/ML.

**How to read a GPU spec:** *"8 GB GDDR6, PCIe 4.0, 200 W, needs 1× 8-pin."* → 8 GB of fast video memory, plugs into PCIe, draws 200 W, and requires one 8-pin power cable from the PSU (so your PSU must have that cable and the wattage headroom).

### 6) The PSU — the power supply (the part the model forgets)

Your wall gives **alternating current (AC)** at a high voltage (120 V or 230 V). Computer chips need **low-voltage direct current (DC)** — mainly **+12 V, +5 V, +3.3 V**. The **PSU (Power Supply Unit)** converts wall AC into those clean, steady DC voltages and delivers them via a bundle of cables to the motherboard, CPU, GPU, and drives.

**How to read a PSU spec:** *"650 W, 80+ Gold, ATX."*
- **650 W** — the maximum total power it can deliver. Your build's total draw (CPU TDP + GPU + rest) must sit comfortably *below* this (leave ~30% headroom).
- **80+ Gold** — an efficiency rating: how little energy it wastes as heat (Bronze < Gold < Platinum).
- **ATX** — physical size/standard so it fits the case and has the right connectors.

> **Why the PSU matters more than beginners think:** An undersized or low-quality PSU causes the most baffling bugs — random reboots, crashes only under load, a PC that won't turn on. It's the *heart* pumping power; everything downstream depends on it being healthy.

### 7) Cooling — the other part the model forgets

Every watt of electricity a chip uses becomes **heat**. Too hot, and the CPU/GPU **thermal-throttle** (deliberately slow down to protect themselves) or shut off. Cooling moves that heat out of the case:

- **CPU cooler:** a **heatsink** (metal fins that spread heat) + a **fan**, or a **liquid cooler** (AIO) that pumps coolant to a radiator.
- **Case fans:** create **airflow** — cool air in the front, hot air out the back/top.
- **Thermal paste:** the grey goo between CPU and cooler that fills microscopic air gaps (air is a terrible heat conductor).
- **GPU cooler:** built onto the graphics card.

> **The airflow principle:** cool intake (front/bottom) → over the hot parts → hot exhaust (rear/top). Good cable management and unblocked fans keep this flowing. This is why case design and fan placement genuinely affect performance.

### 8) The Case — the enclosure

The **case (chassis)** is the metal/plastic box that mounts the motherboard, holds drives, positions fans for airflow, and protects everything from dust and knocks. Cases come in sizes matched to motherboard sizes: **ATX** (full), **microATX** (smaller), **Mini-ITX** (tiny). A board must fit its case size.

---

# 4. Step-by-Step Explanation

### How the components connect — the "everything plugs into the motherboard" tour

```
1. CASE is the foundation. The MOTHERBOARD screws into standoffs inside it.

2. CPU drops into the motherboard's SOCKET (align the triangle marker,
   lower the retention arm). Thermal paste on top, then the COOLER clamps on.

3. RAM sticks click into the DIMM SLOTS (press until the clips snap up).
   Use the slots the manual says for dual-channel (usually slots 2 & 4).

4. NVMe SSD slides into the M.2 SLOT and is held by one screw.
   (Or a SATA SSD/HDD mounts in the case and connects by two cables:
    SATA data → motherboard, power → PSU.)

5. GPU slides into the PCIe x16 SLOT (clip snaps), screws to the case.

6. PSU mounts in its bay. Its cables run to:
      • Motherboard 24-pin (main power)
      • CPU 8-pin (near the socket)
      • GPU 6/8-pin (if the GPU needs it)
      • SATA power (to any SATA drives)

7. CASE FANS and the front-panel wires (power button, USB, audio)
   connect to labeled headers on the motherboard.

8. Close it up. Plug the PSU into the wall. Press power →
   the boot process from Module 1 begins (firmware → OS).
```

### The "who talks to whom" data path

```
                        ┌───────── CPU ─────────┐
                        │  (cores, cache)        │
     fast, direct  ─────┤                        ├───── PCIe lanes ────▶ GPU
     (memory bus)       │                        │                     (x16)
        ┌───────────────┤                        ├───── PCIe lane ────▶ NVMe SSD
        ▼               └───────────┬────────────┘
      RAM                           │ (to chipset)
   (DIMM slots)                     ▼
                            ┌──── CHIPSET ────┐
                            │ manages slower   │──▶ SATA drives
                            │ I/O              │──▶ USB ports
                            └──────────────────┘──▶ Ethernet, audio, extra slots
```

> **The key insight:** the fastest, most-used links (CPU↔RAM, CPU↔GPU, CPU↔NVMe) connect **directly** to the CPU. Slower peripherals (USB, SATA, network) route through the **chipset** — a "traffic manager" so the CPU isn't bothered with every slow device. This mirrors the memory hierarchy idea: keep the fast, hot paths short.

---

# 5. Visual Diagrams

### Component → role → how it connects

```
   COMPONENT        ROLE (Module 1)      CONNECTS VIA           MUST MATCH
   ─────────────────────────────────────────────────────────────────────────
   Motherboard      the bus/backbone     screws into case        case size (ATX…)
   CPU              processor            socket (LGA/AM5)         socket + generation
   RAM              main memory          DIMM slot                DDR4 vs DDR5
   GPU              parallel processor   PCIe x16 slot            PSU wattage/cable
   NVMe SSD         storage              M.2 slot (PCIe)          M.2 key/length
   SATA SSD/HDD     storage              SATA cable + power       a free SATA port
   PSU              power delivery       cables to all parts      total wattage
   Cooler           heat removal         mounts on CPU/case       CPU socket + TDP
```

### The four compatibility "gates" of a build

```
   ┌─ GATE 1: SOCKET ─┐   CPU socket  ==  motherboard socket?
   ┌─ GATE 2: MEMORY ─┐   RAM type    ==  board/CPU support (DDR4/DDR5)?
   ┌─ GATE 3: POWER  ─┐   Σ(watts)    <   PSU wattage (with headroom)?
   ┌─ GATE 4: SIZE   ─┐   board + GPU + cooler  fit inside the case?
   ─────────────────────────────────────────────────────────────────
   Pass all four → the parts are compatible. Fail one → it won't work.
```

---

# 6. Examples

**Example — a real budget build and its compatibility check:**
- CPU: AMD Ryzen 5 (AM5, 65 W) — Gate 1 ✔ matches an AM5 board.
- Board: B650 (AM5, DDR5) — Gate 1 ✔.
- RAM: 32 GB DDR5-6000 — Gate 2 ✔ (board supports DDR5).
- GPU: 200 W card needing 1× 8-pin.
- PSU: 650 W — Gate 3: 65 (CPU) + 200 (GPU) + ~100 (rest) ≈ 365 W, well under 650 ✔.
- Case: ATX mid-tower fits the ATX board and the GPU length — Gate 4 ✔.

**Example — the classic beginner mistake:** buying a DDR5 kit for a board that only takes DDR4. The stick **physically won't seat** — the notch is in a different position. That notch is a deliberate *keying* so you can't fry incompatible memory.

**Example — the "won't POST" symptom:** a build powers on (fans spin) but shows nothing. Extremely often it's **RAM not fully clicked in** or **in the wrong slots**. Re-seating RAM fixes a huge share of first-boot failures.

**Example — where the heat goes:** a 65 W CPU + 200 W GPU under load dump ~265 W of heat into the case — about the same as a small space heater running. That's *why* airflow and cooling are not optional.

---

# 7. Programming Connection

Even though this is hardware, software constantly *reflects* it. Python can read your real components:

### Python — inspect the actual hardware you're on
```python
import os, shutil, platform

print("CPU cores:", os.cpu_count())                 # physical/logical cores
print("Machine:", platform.machine())               # e.g. 'AMD64' or 'ARM64'
print("Processor:", platform.processor())

total, used, free = shutil.disk_usage("/")           # your STORAGE device
print(f"Disk: {total // 10**9} GB total, {free // 10**9} GB free")
```

### Python — richer detail with `psutil` (used in Lesson 04's project)
```python
# pip install psutil
import psutil
print("Logical CPUs:", psutil.cpu_count(logical=True))
print("Physical cores:", psutil.cpu_count(logical=False))
print("RAM total (GB):", round(psutil.virtual_memory().total / 10**9, 1))
```

### C — how close software gets to the metal
```c
#include <stdio.h>
int main() {
    // A pointer holds a physical-ish memory ADDRESS — a location in RAM,
    // one of the DIMM sticks you just installed.
    int x = 42;
    printf("value=%d  address=%p\n", x, (void*)&x);
    return 0;
}
```

> **The unifying idea:** the OS (Module 8) reads component info from the hardware and firmware and exposes it to programs. When Python says "8 cores," it's reporting the *physical CPU you socketed*. Software and hardware meet exactly here — and this is what Lesson 04's monitoring project explores hands-on.

---

# 8. Memory Representation

Where do the components live in the CPU's view of memory? Not everything is RAM — devices are mapped into the **address space** too (**memory-mapped I/O**):

```
Address range (conceptual)   Maps to                    Meaning
──────────────────────────────────────────────────────────────────────
0x0000_0000 – 0x7FFF_FFFF    RAM (your DIMM sticks)      normal program + data
0xC000_0000 – 0xDFFF_FFFF    GPU VRAM / registers        talking to the GPU
0xFEC0_0000 – 0xFEC0_FFFF    device controllers          USB, SATA, network chips
0xFFFF_0000 – 0xFFFF_FFFF    firmware (BIOS/UEFI) ROM     boot code (Module 1)
```

> **The profound point (recurring theme):** to the CPU, "write to the GPU" and "write to RAM" look *identical* — both are just "store this number at this address." The **motherboard's wiring** decides whether an address lands on a RAM stick, the GPU, or a device chip. **Bits are neutral; the hardware imposes what an address *means*.** This is the same lesson as Module 1's "instructions vs data," now at the level of *which physical chip* an address reaches.

---

# 9. Common Misconceptions

**❌ "The CPU is the computer."**
✅ The CPU is one component. Without a motherboard to connect it, RAM to feed it, a PSU to power it, and cooling to keep it alive, it does nothing. A PC is a *team* of components.

**❌ "More RAM makes the CPU faster."**
✅ More RAM lets you run *more/bigger* programs without slowing down (less swapping to disk — Module 7). It doesn't raise the CPU's speed. Different bottlenecks (Module 1's debugging exercise).

**❌ "The GPU is only for gaming."**
✅ The GPU is a massively parallel processor. It draws pixels, yes, but it also powers video editing, 3D, scientific computing, and modern **AI/ML** training and inference. Gaming is just its most visible job.

**❌ "A bigger-wattage PSU makes the PC faster / uses more power."**
✅ A PSU only *supplies up to* its rating; the PC draws only what it needs. A 650 W PSU in a 365 W build draws ~365 W. Higher wattage = headroom and stability, not speed or waste (efficiency rating governs waste).

**❌ "Thermal paste / cooling is optional for a quick test."**
✅ Modern CPUs can hit dangerous temps in *seconds* with no cooler. They'll throttle or shut off to survive — but never run one bare "just to test." Cooling is mandatory, not a nicety.

**❌ "DDR4 and DDR5 are interchangeable if they're both RAM."**
✅ They are physically keyed differently and electrically incompatible. The board dictates exactly one. Same story for CPU sockets — matching is the first rule of building.

**❌ "SSD and RAM are similar because both are 'fast memory.'"**
✅ RAM is **volatile** working memory (erased on power-off); an SSD is **non-volatile** storage (keeps data). An NVMe SSD is fast *for storage*, but still vastly slower than RAM (Module 7's hierarchy).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Name the core components inside a PC and state each one's job.
2. What is a motherboard and why does everything connect to it?
3. What is the difference between an SSD and an HDD?
4. What does a power supply (PSU) do?

**Intermediate**
5. What determines whether a CPU is compatible with a motherboard?
6. Why does a CPU need a cooler and thermal paste?
7. Integrated vs discrete GPU — when do you need a discrete one?
8. What is the difference between a SATA SSD and an NVMe (M.2) SSD, and why is NVMe faster?

**Advanced**
9. Why do the CPU, RAM, and GPU connect directly to the CPU while USB/SATA go through the chipset?
10. What is memory-mapped I/O, and how can the CPU "talk to" a GPU using the same instructions it uses for RAM?
11. How would you size a PSU for a given build, and why leave headroom?
12. What is thermal throttling, and how do case airflow and cooler choice prevent it?

---

# 11. Practice Questions

**Conceptual**
1. Explain, using the "four gates," how you'd check whether a random CPU + motherboard + RAM + case + PSU are compatible.
2. Which two core PC components have *no* box in the von Neumann model, and why are they nonetheless essential?
3. Why is the motherboard called the "backbone"? What role from Module 1 does it physically embody?

**Reasoning**
4. A friend's PC randomly reboots only when gaming. Which component is the prime suspect, and why?
5. You want a small, quiet PC for office work and video. Do you need a discrete GPU? Justify.
6. Why can you upgrade your RAM or storage easily but *not* just drop any new CPU into an old board?

**Numerical**
7. A build has a 105 W CPU, a 250 W GPU, and ~120 W for everything else. What's the minimum sensible PSU wattage if you want ~30% headroom? *(≈ 620 W → pick 650 W+)*
8. A SATA SSD does ~550 MB/s; an NVMe SSD does ~5,000 MB/s. Roughly how many times faster is the NVMe? *(≈ 9×)*

**Identification**
9. Match the connector to the component: [M.2 slot], [DIMM slot], [PCIe x16], [SATA port], [CPU socket] → GPU, RAM, CPU, HDD, NVMe SSD.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a desktop case from memory and label: motherboard, CPU+cooler, RAM, GPU, PSU, storage, and the airflow direction.
2. Find the spec sheet of any laptop or prebuilt PC online. Identify its CPU model, RAM amount + type, storage type/size, and whether it has a discrete GPU.
3. For your own machine, write down its "four gates" info you *can* find: CPU model, RAM type, storage type. (Lesson 04 shows how to read these live.)
4. List which components you could realistically upgrade in 3 years and which are effectively fixed (hint: RAM/storage easy; CPU depends on socket; motherboard = a rebuild).

---

# 13. Programming Exercises (Python)

**1 — Print a hardware summary of your machine:**
```python
import os, shutil, platform
print("=== My Machine ===")
print("Arch:", platform.machine())          # AMD64 / ARM64 → foreshadows Lesson 03
print("CPU cores:", os.cpu_count())
t, u, f = shutil.disk_usage("/")
print(f"Storage: {t//10**9} GB total, {f//10**9} GB free")
```

**2 — A compatibility checker (the "four gates" in code):**
```python
def compatible(cpu_socket, board_socket, ram_type, board_ram,
               total_watts, psu_watts):
    checks = {
        "socket": cpu_socket == board_socket,
        "memory": ram_type == board_ram,
        "power":  total_watts <= psu_watts * 0.7,   # 30% headroom
    }
    for gate, ok in checks.items():
        print(f"{gate:8}: {'PASS' if ok else 'FAIL'}")
    return all(checks.values())

print("Build OK?", compatible("AM5", "AM5", "DDR5", "DDR5", 365, 650))
```

**3 — Estimate a build's power draw and recommend a PSU:**
```python
def recommend_psu(cpu_tdp, gpu_watts, rest=100, headroom=0.3):
    total = cpu_tdp + gpu_watts + rest
    needed = total / (1 - headroom)          # leave headroom
    # round up to a common PSU size
    for size in (450, 550, 650, 750, 850, 1000):
        if size >= needed:
            return total, round(needed), size
print(recommend_psu(65, 200))   # -> (365, 521, 550)
```

---

# 14. Debugging Exercises (spot the mistake)

**1 — Wrong memory generation:**
> "I bought DDR5 RAM but it won't fit my board — the slot rejects it. Defective RAM?"
✅ The board almost certainly takes **DDR4**. DDR4/DDR5 are keyed differently and *cannot* mix. Not defective — incompatible. Check the board's spec before buying.

**2 — Under-spec PSU:**
```
CPU 105 W + GPU 300 W + rest 120 W = 525 W actual draw
PSU installed: 500 W
```
✅ The build can momentarily exceed the PSU under load → random shutdowns/reboots. Fix: a 750 W PSU (headroom). This is the answer to Practice Q4's gaming-reboot symptom.

**3 — "It won't POST" after a build:**
> "Fans spin, lights on, but no display and no beep."
✅ Most common causes, in order: **RAM not fully seated / wrong slots**, GPU not seated, forgot the **8-pin CPU power** cable, or monitor plugged into the motherboard's video port instead of the GPU. Re-seat RAM first — it fixes most cases.

---

# 15. Summary

- A real PC is **~7 core components**: **case, motherboard, CPU, RAM, storage, GPU, PSU**, plus **cooling** — the last two being physical necessities the von Neumann model ignores.
- The **motherboard** is the backbone; it *is* the bus, and every part plugs into it via a specific connector: **socket** (CPU), **DIMM** (RAM), **PCIe** (GPU), **M.2/SATA** (storage), **PSU cables** (power).
- **Compatibility = four gates:** matching **socket**, matching **memory generation**, enough **PSU wattage** (with headroom), and physical **size** fit.
- Fast, hot paths (CPU↔RAM/GPU/NVMe) connect **directly** to the CPU; slower devices route through the **chipset**.
- The **PSU** converts wall AC → clean DC; **cooling** removes the heat every watt becomes. Neglect either and you get crashes, throttling, or a dead machine.
- Reading a spec sheet ("AM5, DDR5, 650 W, 8 GB GDDR6…") is just decoding these roles and constraints.

---

# 16. Key Takeaways

1. **A PC is a team of modular components**, each with a role, a connector, and a spec — not a single sealed object.
2. **Match before you buy:** socket, memory type, wattage, and size are the four compatibility gates.
3. **Power and cooling are first-class parts**, not afterthoughts — most mysterious hardware bugs trace back to them.
4. **The motherboard is the bus made physical**; everything connects through it, fast paths to the CPU, slow paths through the chipset.
5. **Software reflects hardware:** the OS reports your real cores, RAM, and storage to programs — the exact link you'll exploit in Lesson 04.

---

# 17. Next Topic Connection

You now know the parts *inside* the box. But a computer is useless in a sealed box — it must **take input from you and show output back**. The devices that do that — **keyboards, mice, monitors, printers, and everything you plug into those rear-panel ports** — are the subject of the next lesson.

> *"When I press a key, how does that keypress physically travel through a USB port, into the motherboard, to the CPU, and become a letter on the monitor?"*

That is **Lesson 02 — Peripherals: Input, Output & External Devices**, where the I/O box of the von Neumann model finally opens up into real cables, ports, and signals — and you'll trace a keypress end-to-end.

> **The through-line:** *what a computer is* (Module 1) → *the physical parts it's built from* (here) → *the devices that connect it to the world* (Lesson 02) → *how software matches the machine's bit-width and instruction set* (Lesson 03) → *building and monitoring it yourself* (Lesson 04). You've opened the case; now let's wire it to the world. 🔌

---

## Answers to Section 11
- **Q7:** (105 + 250 + 120) / 0.7 ≈ 679 W → choose a **750 W** PSU (next common size with headroom). *(≈620 W was for the smaller example; recompute for these numbers.)* Actual draw 475 W; /0.7 ≈ 679 → 750 W.
- **Q8:** 5000 / 550 ≈ **9× faster**.
- **Q9:** M.2 → NVMe SSD; DIMM → RAM; PCIe x16 → GPU; SATA port → HDD; CPU socket → CPU.
- **Q2:** **PSU** and **cooling** — the model assumes ideal power and no heat, but real chips need converted power and heat removal.
- **Q4:** The **PSU** — under gaming load the GPU spikes power draw; an undersized/failing PSU can't keep up → reboot.
