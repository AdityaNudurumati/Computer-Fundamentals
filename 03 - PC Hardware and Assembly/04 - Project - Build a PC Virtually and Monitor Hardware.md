# 🛠️ Project — Build a PC Virtually & Monitor Your Hardware

> **How to read this document:** This is the hands-on capstone for the PC Hardware module. It has two halves. **Part A** is a *paper build* — you spec a real, compatible PC and prove it passes the four compatibility gates. **Part B** is *live inspection* — you write a Python "hardware monitor" and use built-in OS tools (Task Manager) and the BIOS/UEFI menu to observe the actual machine you're sitting at. No parts to buy, nothing to break: everything is a simulation or a read-only look at your own PC.

---

# 1. Project Overview

You will build two things:

1. **A PC Build Validator** — a small program (and a paper worksheet) that takes a list of chosen components and verifies compatibility using the **four gates** from Lesson 01 (socket, memory, power, size), then reports a verdict and a suggested PSU size.

2. **A Hardware Monitor** — a Python script (`hwmon.py`) that reports your machine's **CPU cores, architecture (bit-width + ISA), RAM usage, disk usage, and live CPU load** — cross-checked against **Task Manager / Activity Monitor** and your **BIOS/UEFI** screen.

Together they turn every concept from Lessons 01–03 into something you can run, see, and verify on real hardware.

> **Why this project:** reading about sockets and 64-bit addresses is abstract. *Specifying a build that must pass real constraints* and *watching your own CPU load spike in a script you wrote* makes it concrete — and gives you a genuinely useful skill (diagnosing and speccing machines).

---

# 2. Learning Objectives

By the end you will be able to:

- Apply the **four compatibility gates** to accept or reject a real parts list.
- Compute a build's **power draw** and recommend a correctly-sized PSU.
- Read your machine's **architecture** (bit-width + ISA) programmatically and explain it (Lesson 03).
- Inspect **CPU, RAM, and disk** usage with both a script and OS tools, and reconcile the numbers.
- Safely enter and read the **BIOS/UEFI** menu and identify boot order, RAM, and CPU info (ties to Module 1's boot process).

---

# 3. Prerequisites

- **This module's Lessons 01–03** (components, peripherals, architecture).
- **Module 1** (boot process, von Neumann model) and **Module 2** (binary, for the bit-width math).
- **Python 3** installed. One external package: `psutil` (`pip install psutil`). Everything else is standard library.
- Access to your own computer (any OS). BIOS/UEFI access is optional but recommended.

---

# 4. What You'll Build (Specification)

### Part A — PC Build Validator

Input: a set of components with the attributes needed for the gates.

```python
build = {
    "cpu":   {"name": "Ryzen 5 7600", "socket": "AM5", "tdp": 65},
    "board": {"name": "B650",         "socket": "AM5", "ram": "DDR5", "form": "ATX"},
    "ram":   {"name": "32GB DDR5-6000","type": "DDR5",  "gb": 32},
    "gpu":   {"name": "RTX 4060",      "watts": 115, "power_connectors": 1},
    "psu":   {"name": "Corsair 650",   "watts": 650, "pcie_8pin": 2},
    "case":  {"name": "NR200",         "form": "ATX"},   # supports ATX and smaller
}
```

Output: a per-gate PASS/FAIL report, a total power estimate, a recommended PSU size, and an overall **BUILD OK / REJECTED** verdict with reasons.

### Part B — Hardware Monitor (`hwmon.py`)

Output (example):

```
=== HARDWARE MONITOR ===
Architecture : 64-bit  |  ISA/machine: AMD64
Physical cores: 6   Logical CPUs: 12
RAM: 31.9 GB total | 12.3 GB used (38.6%)
Disk (/): 931 GB total | 402 GB free
CPU load (1s sample): 14.2%
```

Plus a written comparison of these numbers against Task Manager and your BIOS/UEFI.

---

# 5. Architecture / Design

```
   PART A: VALIDATOR                      PART B: MONITOR
   ┌───────────────────────┐             ┌────────────────────────┐
   │ components dict        │             │ platform / struct       │──▶ architecture
   │        │               │             │ (stdlib)               │    (bit-width+ISA)
   │        ▼               │             │ psutil                 │──▶ cores, RAM, disk,
   │  four gate checks      │             │                        │    live CPU load
   │  ┌─ socket             │             └───────────┬────────────┘
   │  ┌─ memory type        │                         │  reconcile with
   │  ┌─ power (Σw < psu)   │                         ▼
   │  ┌─ form-factor fit    │             ┌────────────────────────┐
   │        │               │             │ Task Manager / BIOS     │
   │        ▼               │             │ (eyeball verification)  │
   │  verdict + PSU advice  │             └────────────────────────┘
   └───────────────────────┘
```

The two parts mirror the module: the validator encodes **Lesson 01's compatibility rules**; the monitor reads the **architecture (Lesson 03)** and **components (Lesson 01)** off the real machine, verified against tools that themselves ride on **peripherals and the OS (Lesson 02, Module 8)**.

---

# 6. Step-by-Step Build

### Milestone 1 — The four-gate validator (Part A)

```python
# validator.py
FORM_FITS = {   # which board sizes each case accepts (bigger case fits smaller boards)
    "ATX":     {"ATX", "microATX", "Mini-ITX"},
    "microATX":{"microATX", "Mini-ITX"},
    "Mini-ITX":{"Mini-ITX"},
}

def validate(build, headroom=0.3, other_watts=100):
    cpu, board, ram = build["cpu"], build["board"], build["ram"]
    gpu, psu, case  = build["gpu"], build["psu"], build["case"]
    reasons = {}

    # GATE 1: socket
    reasons["socket"] = (cpu["socket"] == board["socket"],
                         f'{cpu["socket"]} vs board {board["socket"]}')
    # GATE 2: memory generation
    reasons["memory"] = (ram["type"] == board["ram"],
                         f'{ram["type"]} vs board {board["ram"]}')
    # GATE 3: power (with headroom) AND enough PCIe 8-pin connectors
    total = cpu["tdp"] + gpu["watts"] + other_watts
    power_ok = total <= psu["watts"] * (1 - headroom)
    conn_ok  = psu.get("pcie_8pin", 0) >= gpu.get("power_connectors", 0)
    reasons["power"] = (power_ok and conn_ok,
                        f'draw {total}W vs psu {psu["watts"]}W, '
                        f'8-pin need {gpu.get("power_connectors",0)} have {psu.get("pcie_8pin",0)}')
    # GATE 4: physical size (board fits case)
    reasons["size"]  = (board["form"] in FORM_FITS.get(case["form"], set()),
                        f'board {board["form"]} in case {case["form"]}')

    ok = all(passed for passed, _ in reasons.values())
    return ok, total, reasons
```

### Milestone 2 — PSU recommendation

```python
def recommend_psu(total_watts, headroom=0.3):
    needed = total_watts / (1 - headroom)
    for size in (450, 550, 650, 750, 850, 1000, 1200):
        if size >= needed:
            return round(needed), size
    return round(needed), None
```

### Milestone 3 — Pretty report

```python
def report(build):
    ok, total, reasons = validate(build)
    print("=== PC BUILD VALIDATOR ===")
    for gate, (passed, detail) in reasons.items():
        print(f"  {gate:7}: {'PASS' if passed else 'FAIL'}  ({detail})")
    need, psu_size = recommend_psu(total)
    print(f"  power draw ≈ {total} W  →  recommend ≥ {psu_size} W PSU")
    print("VERDICT:", "✅ BUILD OK" if ok else "❌ REJECTED")
```

### Milestone 4 — Architecture + core reporting (Part B, stdlib only)

```python
# hwmon.py  (part 1: no external deps)
import platform, struct, os
def architecture():
    bits = struct.calcsize("P") * 8         # pointer width → 32 or 64
    return bits, platform.machine()         # e.g. (64, 'AMD64') or (64, 'arm64')

bits, isa = architecture()
print("=== HARDWARE MONITOR ===")
print(f"Architecture : {bits}-bit  |  ISA/machine: {isa}")
print(f"Logical CPUs (os): {os.cpu_count()}")
```

### Milestone 5 — Live CPU/RAM/disk with `psutil`

```python
# hwmon.py  (part 2: pip install psutil)
import psutil
def snapshot():
    vm = psutil.virtual_memory()
    du = psutil.disk_usage("/")             # use "C:\\" on Windows if "/" errors
    return {
        "phys_cores": psutil.cpu_count(logical=False),
        "logical":    psutil.cpu_count(logical=True),
        "ram_total":  vm.total, "ram_used": vm.used, "ram_pct": vm.percent,
        "disk_total": du.total, "disk_free": du.free,
        "cpu_load":   psutil.cpu_percent(interval=1.0),   # 1-second sample
    }

s = snapshot()
gb = lambda b: b / 10**9
print(f"Physical cores: {s['phys_cores']}   Logical CPUs: {s['logical']}")
print(f"RAM: {gb(s['ram_total']):.1f} GB total | {gb(s['ram_used']):.1f} GB used ({s['ram_pct']}%)")
print(f"Disk (/): {gb(s['disk_total']):.0f} GB total | {gb(s['disk_free']):.0f} GB free")
print(f"CPU load (1s sample): {s['cpu_load']}%")
```

### Milestone 6 — Verify against OS tools & BIOS (do this by hand)

1. **Task Manager (Windows):** `Ctrl+Shift+Esc` → **Performance** tab. Compare its CPU core count, RAM total/used, and disk to your script's numbers. (macOS: **Activity Manager**; Linux: `htop` / `free -h` / `lscpu`.)
2. **Watch load move:** run your script, then open a heavy app / run a busy loop, and re-run — see `cpu_load` and RAM used rise. This is peripherals + OS + scheduler in action (Module 8).
3. **BIOS/UEFI:** reboot and tap the setup key (often `Del`, `F2`, or `F10` — watch the boot screen). **Read only** — find the **CPU model**, **installed RAM**, and **boot order**. This is the *firmware* from Module 1, live. Exit **without saving** (`Esc` / "Discard changes").

> ⚠️ **BIOS safety:** just look. Don't change settings unless you know what they do. Exit without saving to be safe.

---

# 7. Reference Implementation (complete, runnable)

```python
#!/usr/bin/env python3
"""PC Hardware capstone: build validator + hardware monitor."""
import platform, struct, os

# ---------- PART A: build validator ----------
FORM_FITS = {
    "ATX":      {"ATX", "microATX", "Mini-ITX"},
    "microATX": {"microATX", "Mini-ITX"},
    "Mini-ITX": {"Mini-ITX"},
}

def validate(build, headroom=0.3, other_watts=100):
    c, b, r = build["cpu"], build["board"], build["ram"]
    g, p, k = build["gpu"], build["psu"], build["case"]
    total = c["tdp"] + g["watts"] + other_watts
    reasons = {
        "socket": (c["socket"] == b["socket"], f'{c["socket"]} vs {b["socket"]}'),
        "memory": (r["type"] == b["ram"],      f'{r["type"]} vs {b["ram"]}'),
        "power":  (total <= p["watts"]*(1-headroom)
                   and p.get("pcie_8pin",0) >= g.get("power_connectors",0),
                   f'{total}W vs {p["watts"]}W'),
        "size":   (b["form"] in FORM_FITS.get(k["form"], set()),
                   f'{b["form"]} in {k["form"]}'),
    }
    return all(v for v,_ in reasons.values()), total, reasons

def recommend_psu(total, headroom=0.3):
    need = total/(1-headroom)
    for size in (450,550,650,750,850,1000,1200):
        if size >= need: return round(need), size
    return round(need), None

def report(build):
    ok, total, reasons = validate(build)
    print("=== PC BUILD VALIDATOR ===")
    for gate,(passed,detail) in reasons.items():
        print(f"  {gate:7}: {'PASS' if passed else 'FAIL'}  ({detail})")
    need, size = recommend_psu(total)
    print(f"  power ≈ {total}W → recommend ≥ {size}W PSU")
    print("VERDICT:", "BUILD OK" if ok else "REJECTED", "\n")

# ---------- PART B: hardware monitor ----------
def monitor():
    bits = struct.calcsize("P")*8
    print("=== HARDWARE MONITOR ===")
    print(f"Architecture : {bits}-bit | ISA: {platform.machine()}")
    print(f"OS: {platform.system()} {platform.release()}")
    try:
        import psutil
        vm, du = psutil.virtual_memory(), psutil.disk_usage(os.path.abspath(os.sep))
        gb = lambda x: x/10**9
        print(f"Cores: {psutil.cpu_count(logical=False)} physical / "
              f"{psutil.cpu_count(logical=True)} logical")
        print(f"RAM: {gb(vm.total):.1f} GB total | {gb(vm.used):.1f} GB used ({vm.percent}%)")
        print(f"Disk: {gb(du.total):.0f} GB total | {gb(du.free):.0f} GB free")
        print(f"CPU load (1s): {psutil.cpu_percent(interval=1.0)}%")
    except ImportError:
        print(f"Logical CPUs (stdlib): {os.cpu_count()}  (pip install psutil for more)")

if __name__ == "__main__":
    good = {
        "cpu":{"name":"Ryzen 5 7600","socket":"AM5","tdp":65},
        "board":{"name":"B650","socket":"AM5","ram":"DDR5","form":"microATX"},
        "ram":{"name":"32GB DDR5","type":"DDR5","gb":32},
        "gpu":{"name":"RTX 4060","watts":115,"power_connectors":1},
        "psu":{"name":"650W","watts":650,"pcie_8pin":2},
        "case":{"name":"mid-tower","form":"ATX"},
    }
    report(good)
    monitor()
```

---

# 8. Testing

Build a small suite of *deliberately broken* builds — each should fail exactly one gate:

```python
def clone(base, **changes):
    b = {k: dict(v) for k, v in base.items()}
    for path, val in changes.items():        # path like "board.socket"
        part, key = path.split("."); b[part][key] = val
    return b

BASE = good  # from the reference build (passes all gates)

tests = [
    ("socket mismatch", clone(BASE, **{"cpu.socket": "LGA1700"}), "socket"),
    ("wrong RAM gen",   clone(BASE, **{"ram.type": "DDR4"}),      "memory"),
    ("PSU too small",   clone(BASE, **{"psu.watts": 300}),        "power"),
    ("board too big",   {**BASE, "board": {**BASE["board"], "form": "ATX"},
                                 "case":  {**BASE["case"],  "form": "Mini-ITX"}}, "size"),
]
for name, build, expect_fail in tests:
    ok, _, reasons = validate(build)
    failed = [g for g,(passed,_) in reasons.items() if not passed]
    assert not ok and expect_fail in failed, f"{name}: expected {expect_fail} to fail, got {failed}"
    print(f"PASS: {name} correctly failed on '{expect_fail}'")
print("All validator tests passed ✅")
```

For **Part B**, testing is *reconciliation*: your script's core count, RAM total, and architecture must match Task Manager / `lscpu` / BIOS. If they disagree, investigate (e.g., a 32-bit Python on a 64-bit OS reports `struct.calcsize("P")==4` — a real Lesson 03 gotcha!).

---

# 9. Stretch Goals

1. **Continuous monitor:** loop the snapshot every second and print a tiny ASCII CPU-load bar (`█████░░░░░`) — a mini Task Manager.
2. **Per-core load:** `psutil.cpu_percent(percpu=True)` → show each core separately (see Module 6's cores in action).
3. **Temperature/fans:** on supported systems, read `psutil.sensors_temperatures()` / `sensors_fans()` — tie back to Lesson 01's cooling.
4. **Bottleneck hint:** flag builds where GPU wattage dwarfs the CPU or where RAM is only single-channel (one stick).
5. **Real-parts data:** load a CSV of real CPUs/boards/PSUs and let the user assemble a build interactively, validating as they pick.
6. **Address-space demo:** print `2**(struct.calcsize("P")*8)` in GB/EB to *show* your machine's theoretical addressable memory (Lesson 03's wall).

---

# 10. Common Pitfalls

- **`disk_usage("/")` errors on Windows** → use `os.path.abspath(os.sep)` or `"C:\\"` (the reference code handles this).
- **`cpu_percent()` returns 0.0 the first time** if called with `interval=None` — always pass `interval=1.0` for a real sample.
- **Confusing logical vs physical cores** → hyper-threading (Module 6) makes logical > physical; report both.
- **32-bit Python on a 64-bit OS** → your *interpreter's* bit-width (`struct.calcsize("P")`) may say 32 even though the machine is 64-bit. That's a feature, not a bug — it demonstrates that *software* has a bit-width too (Lesson 03).
- **GB vs GiB mismatch** → drive makers use 1 GB = 10⁹ bytes; Windows shows GiB (2³⁰). Your "931 GB" script vs "1 TB" label difference is this, not missing space.
- **Changing BIOS settings by accident** → only read; exit without saving.

---

# 11. What This Teaches (Connect Back to Theory)

- **Lesson 01 (components + four gates):** the validator *is* the four gates as code — socket, memory, power, size — plus real PSU sizing.
- **Lesson 02 (peripherals/OS):** Task Manager and your script read hardware via the OS and drivers; watching load change is the scheduler and devices at work.
- **Lesson 03 (architecture):** `struct.calcsize("P")` and `platform.machine()` report bit-width and ISA directly off your silicon; the address-space stretch goal makes the 4 GB wall tangible.
- **Module 1 (boot/firmware):** the BIOS/UEFI menu is the firmware from your very first lesson, now visited in person.
- **Module 2 (binary):** every "GB," core count, and 2ⁿ address-space figure is place-value math made physical.

> **The big realization:** the abstract von Neumann boxes, the binary place-value rules, and the spec sheets on shopping sites are all *the same thing viewed from different heights*. This project stitches them into one picture you built and measured yourself.

---

# 12. Next Project Connection

This capstone closes the **PC Hardware & Assembly** module — you can now spec, validate, and inspect real machines. From here the roadmap resumes its climb *into* those components:

- **Module 4 — Digital Logic:** zoom inside the CPU chip you just socketed — the gates and adders that make it compute.
- **Modules 5–7 — Architecture, CPU Internals, Memory Hierarchy:** how the CPU, cores, cache, and RAM you monitored actually execute instructions and move data at speed.
- **Module 8 — Operating Systems:** the software (Task Manager, drivers, scheduler) that let your monitor read the hardware in the first place.

> **The through-line:** you've now *held the machine in your hands* (parts, ports, architecture, a live monitor). The rest of the roadmap is the deep dive **inside** each part you just learned to name, choose, and measure. Onward and inward. 🔬

---

## Quick-start checklist
- ☐ `pip install psutil`
- ☐ Run the reference file → see a build verdict + your live hardware
- ☐ Break a build (wrong socket/RAM/PSU) and watch the validator catch it
- ☐ Open Task Manager / Activity Monitor and reconcile the numbers
- ☐ (Optional) Enter BIOS/UEFI, read CPU + RAM + boot order, exit without saving
