# Storage Devices & Durability in Depth — The Physics Beneath the File System

> **Deep-dive 03 of Module 10 ([File Systems](./01%20-%20File%20Systems.md)).** Lesson 01 contrasted HDD vs SSD; lesson 02 covered inodes & journaling. Here we open the *physical devices* — how they actually store bits, why their performance differs so sharply, and what "durable" truly means at the hardware level. Prerequisites: Module 10 lessons 01–02, Module 7 (the hierarchy), Binary lesson 01 (bits as physical state).

---

# 1. Definition

### What are storage devices, and what is durability?

**Storage devices** are the non-volatile hardware that persists data across power loss (lesson 01: unlike volatile RAM) — primarily **HDDs** (spinning magnetic disks) and **SSDs** (flash memory). **Durability** is the guarantee that once data is "written," it survives crashes and power loss — but *when* that guarantee actually holds depends on device internals (write caches, flush behavior).

> **Recall (lesson 01):** storage is **non-volatile** (survives power off), **large**, but **slow** relative to RAM (Module 7's hierarchy). HDD random access is slow (physical seeks); SSD random access is fast (no moving parts) but flash has quirks (wear, erase-before-write). This lesson opens *why*.

> **New words:**
> - **HDD (Hard Disk Drive):** stores bits as magnetic polarity on spinning platters; a moving head reads/writes.
> - **SSD (Solid State Drive):** stores bits as trapped electric charge in flash memory cells; no moving parts.
> - **FTL (Flash Translation Layer):** SSD firmware that maps logical block addresses (what the OS sees) to physical flash locations, handling wear leveling and garbage collection.

### Why does this matter? Why care about the physical device?

The file system (lessons 01–02) presents a clean abstraction of blocks, but the **physical device dictates real performance and true durability**:
- HDD vs SSD differ by ~100× in random-access speed — changing which algorithms/layouts are fast (Module 7 locality).
- "Durable" is subtle: a device may **acknowledge a write while it's still in a volatile cache** — so `fsync` (lesson 01) must actually reach stable media, and some devices lie or need power-loss protection.
- Flash **wears out** and can't overwrite in place, forcing wear leveling and garbage collection — which cause **write amplification** and background pauses that affect latency.

> **Why a Software Engineer needs this:** it explains why SSDs are fast (and why you don't defrag them), why databases need real fsync + power-loss-protected storage for ACID durability (Module 15), why write-heavy workloads wear SSDs, and how RAID trades disks for speed/reliability. It's the physical bedrock under every file, database, and log your systems write.

---

# 2. Real-world Analogy

### HDD: the "vinyl record player" analogy

An HDD is like a record player: data lives in circular **tracks** on a spinning platter, and a **needle (head)** on an arm must physically **move to the right track** (a **seek**) and **wait for the spot to rotate under it** (rotational latency) before reading. Playing songs in order (sequential) is smooth; jumping randomly between distant tracks means constant arm movement — slow. That physical motion is why HDD random access is ~1000× slower than sequential.

### SSD: the "grid of numbered mailboxes" analogy

An SSD is like a huge wall of numbered mailboxes (flash cells): you can open *any* box instantly — no walking, no waiting (fast random access). But there's a catch: a mailbox can only be *refilled* after being **completely emptied** (flash must be **erased** before rewritten), and erasing works on whole **rows of boxes at once** (erase blocks), not individual boxes. So updating one letter may require reading a row, erasing it, and rewriting it — extra work you don't see. And each box's hinge wears out after many open/close cycles (limited write endurance), so a clerk (the FTL) spreads usage evenly across all boxes.

---

# 3. Internal Working

### HDD internals: geometry and the cost of seeks

```
   Platters (spinning, ~5400–15000 RPM) → coated in magnetic material; each bit = magnetic polarity.
   Tracks (concentric circles) → divided into SECTORS (traditionally 512 B, now 4 KB).
   Head on an arm → must SEEK (move to the track) + wait for ROTATION → then read/write.
   Access time ≈ seek time (~5-10 ms) + rotational latency (~2-4 ms) + transfer.
   → RANDOM access pays seek+rotation every time (~milliseconds!). SEQUENTIAL access reads a
     whole track with no seeks (fast). This is the physical root of Module 7's locality lessons.
```

### SSD internals: cells, pages, blocks, and erase-before-write

```
   Flash cell → stores charge representing bits (SLC=1 bit/cell, MLC/TLC/QLC = more bits/cell,
        cheaper+denser but slower and less durable).
   PAGE (~4-16 KB) → the smallest unit you can READ or WRITE.
   ERASE BLOCK (~128 pages, e.g. 256 KB-4 MB) → the smallest unit you can ERASE.
   KEY CONSTRAINT: you can write a page only if it's ERASED first, and you can only erase a
        WHOLE BLOCK at once. You CANNOT overwrite a page in place.
   → To "update" data, the SSD writes a NEW page elsewhere and marks the old one stale;
     stale pages are reclaimed later by GARBAGE COLLECTION (erasing full blocks). (Section below.)
```

### The Flash Translation Layer (FTL) — the SSD's hidden brain

```
   The OS thinks in fixed LOGICAL block addresses (LBAs). But flash can't overwrite in place,
   so the FTL maintains a MAP: logical block → current physical page (which keeps changing).
   FTL responsibilities:
   • WEAR LEVELING: spread writes across all cells so none wears out early (flash cells survive
     a limited number of program/erase cycles — thousands to hundreds of thousands).
   • GARBAGE COLLECTION: consolidate valid pages and erase blocks full of stale pages to
     reclaim space (can cause latency spikes during heavy writes).
   • MAPPING: translate LBA → physical page (like virtual memory's page table, Module 7 l.02!).
   → This is why an SSD's logical→physical mapping constantly changes beneath the file system.
```

### Write amplification (why SSDs wear and sometimes stall)

> **New word — "write amplification":** the ratio of actual physical flash writes to the logical bytes the OS asked to write. Because updating data means write-new + later erase-whole-blocks + move valid pages during GC, one logical write can cause several physical writes.
```
   Consequences: SSDs wear faster under write-heavy workloads; GC can pause I/O; and TRIM
   (an OS command telling the SSD which blocks are unused/deleted) helps the FTL GC efficiently.
   → Databases/log systems tune for this (sequential writes, large batches) to reduce amplification.
```

### Durability: where "written" really means "safe"

```
   A write travels: app → OS page cache (RAM, lesson 01) → device WRITE CACHE (often volatile
        DRAM on the drive) → stable media (platter/flash).
   • Many drives ACK a write once it's in their volatile cache → FAST, but a power loss loses it!
   • fsync (lesson 01) must trigger a FLUSH/FUA that forces data to stable media.
   • Enterprise/data-center SSDs add POWER-LOSS PROTECTION (capacitors) so their cache survives
     a sudden outage → they can safely ACK from cache. Consumer drives may not.
   → True durability requires the whole chain to reach stable media. This is why databases
     (Module 15) demand fsync + trustworthy, power-loss-protected storage for ACID durability.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Why HDD random access is slow (the numbers)

```
   Sequential read of 1 MB on HDD: one seek, then stream → a few ms total.
   Random read of 1 MB in 4 KB pieces: ~256 seeks × ~8 ms each ≈ 2+ SECONDS.
   → ~1000× difference. This is WHY file systems try to allocate files contiguously (lesson 02
     extents) and WHY Module 7's sequential-vs-random lesson is so stark on HDDs.
```

### Step 2 — Why SSD random access is fast (but writes are complicated)

```
   READ any page: ~microseconds, no seek → random ≈ sequential for reads (huge win over HDD).
   WRITE: fast for fresh (erased) pages; but "overwrite" = write-new-page + eventual GC/erase
        → sustained random writes can slow down and amplify (Section: write amplification).
   → SSDs love reads and fresh writes; heavy random overwrites are their weak spot.
```

### Step 3 — Why you don't defragment an SSD (lesson 01, mechanism)

```
   Defrag rearranges blocks to be contiguous — pointless on SSDs (no seeks; random ≈ sequential)
   and HARMFUL (it's a massive write workload → wears the flash + increases write amplification).
   → Modern OSes disable defrag on SSDs and instead run TRIM to help the FTL's garbage collection.
```

### Step 4 — What fsync must guarantee (durability chain)

```
   write():  data in OS page cache (RAM) — NOT durable (lesson 01).
   fsync():  OS flushes page cache to the device AND issues a cache-flush so the device pushes
             it to STABLE media (platter/flash), not just the drive's volatile cache.
   → If the drive lies about flushing (some cheap consumer drives historically did) or lacks
     power-loss protection, a power cut can still lose "fsync'd" data. Databases care deeply (Module 15).
```

### Step 5 — RAID: combining disks for speed and/or reliability

> **New word — "RAID (Redundant Array of Independent Disks)":** combining multiple physical drives to act as one, for performance and/or fault tolerance.
```
   RAID 0 (striping): split data across N disks → N× throughput, but NO redundancy (any disk
        failure loses everything). Speed only.
   RAID 1 (mirroring): every disk holds a full copy → survives a disk failure; reads can be faster.
   RAID 5/6 (parity): stripe data + PARITY across disks → survive 1 (RAID 5) or 2 (RAID 6) disk
        failures with less storage overhead than mirroring.
   → RAID protects against DISK failure, not against corruption/deletion (still need backups).
     It's a building block that scales up into distributed/replicated storage (Module 19).
```

### Step 6 — Choosing and using storage well (practical)

```
   • SSD for latency-sensitive / random-access workloads (databases, OS, app data).
   • HDD for cheap bulk/sequential storage (archives, backups, media) where cost/GB matters.
   • Write SEQUENTIALLY and in LARGE BATCHES to reduce write amplification (SSD) and seeks (HDD).
   • For durability that matters (finance, DBs): fsync + power-loss-protected, trustworthy storage.
   • Use TRIM (SSD), avoid defrag (SSD), and RAID + BACKUPS for reliability (RAID ≠ backup).
```

---

# 5. Visual Diagrams

### HDD: seek + rotation (why random is slow)

```
   platter spinning →   (((  track 5  )))   head must MOVE to track 5 (seek ~8ms)
                        then WAIT for the sector to rotate under it (~4ms), then read.
   Sequential: head stays put, reads the whole track → fast.
   Random: seek + rotate for EVERY access → milliseconds each → ~1000× slower.
```

### SSD: erase-before-write and the FTL map

```
   OS writes LBA 100 → FTL: can't overwrite in place → write NEW physical page P, mark old page STALE,
                             update map: LBA 100 → P
   Later GC: block full of stale pages → copy any valid pages out → ERASE the whole block → reuse
   FTL map (like a page table, Module 7 l.02):  LBA → physical page (constantly changing)
```

### The durability chain (where power loss bites)

```
   app write → [ OS page cache (RAM) ] → [ device WRITE CACHE (volatile DRAM) ] → [ stable media ]
                      │ lost on crash            │ lost on power cut UNLESS power-loss protection
   fsync forces flush all the way to STABLE MEDIA. Only THEN is it truly durable.
```

---

# 6. Examples

**HDD random-write database → SSD upgrade:** a database doing lots of random I/O jumps from painful to fast when moved from HDD to SSD — because random access no longer pays seek+rotation (Steps 1–2). This is one of the most common real performance wins.

**SSD slowing under sustained writes:** a fresh SSD writes fast, but under continuous heavy writes it slows as garbage collection and write amplification kick in (Section: write amplification) — visible in benchmarks as a drop after the cache/spare area fills.

**"fsync'd but lost" data:** a cheap USB drive or a drive with a lying write cache ACKs an fsync but loses data on power cut — the classic reason databases require trusted, power-loss-protected storage for true ACID durability (Module 15).

**RAID saves the day (or doesn't):** RAID 1 mirroring lets a server keep running when one disk dies (Step 5) — but an accidental `rm -rf` is faithfully mirrored to both disks; RAID is **not a backup** (you still need backups for deletion/corruption).

---

# 7. Programming Connection

### Durability in code (lesson 01/02, now understanding the chain)
```python
import os
with open("ledger.dat", "ab") as f:
    f.write(record)
    f.flush()                 # Python buffer → OS page cache
    os.fsync(f.fileno())      # OS page cache → device → (flush) → STABLE MEDIA
# Only after fsync + a trustworthy drive is the record truly durable (Section 4).
```

### Sequential vs random I/O (device physics → app design)
```python
import time, os
N, SIZE = 20000, 4096
data = os.urandom(SIZE)
# Sequential append: HDD-friendly (no seeks), SSD-friendly (low amplification)
with open("seq.dat", "wb") as f:
    t=time.time()
    for _ in range(N): f.write(data)
    f.flush(); os.fsync(f.fileno())
    print("sequential:", round(time.time()-t,3))
# Random writes across a large file thrash an HDD (seeks) and amplify on SSD — design to avoid.
```

### Detect device type / block size (Linux)
```bash
lsblk -d -o NAME,ROTA,SIZE      # ROTA=1 → rotational (HDD); ROTA=0 → SSD
cat /sys/block/sda/queue/rotational   # 1=HDD, 0=SSD
```

### Log-structured writes (the design pattern SSDs/HDDs both like)
```python
# Databases & log systems APPEND sequentially (a write-ahead log — lesson 02, Module 15) rather
# than updating in place, because sequential writes minimize HDD seeks AND SSD write amplification.
# → "Log-structured" storage aligns with device physics for max write throughput.
```

> **Unifying idea:** the file system's clean block abstraction (lessons 01–02) sits on physical devices with very different costs — HDD seeks vs SSD erase-before-write/wear. Writing **sequentially in large batches** and using **fsync + trustworthy storage** for real durability are the practical rules that fall out of the physics.

---

# 8. Physical Representation

The same 4 KB logical block, on two device types:
```
   HDD:  logical block → a fixed physical (cylinder, head, sector) location. To read it, the
         head SEEKS to that track and waits for rotation. Location is stable.

   SSD:  logical block 100 → FTL map → physical flash PAGE (changes on every write!).
         Update block 100 → write a NEW page, remap 100 → new page, old page becomes STALE.
         [ page: valid ][ page: STALE ][ page: valid ]... → GC later erases full stale blocks.

   Durability chain for that write:
   RAM page cache → drive DRAM cache (volatile) → NAND flash / platter (stable, survives power off)
   fsync must push it to the last stage.
```

---

# 9. Common Misconceptions

**❌ "SSDs are just faster HDDs."**
✅ They're fundamentally different: HDD = mechanical seeks (random ~1000× slower than sequential); SSD = flash with **erase-before-write**, **wear leveling**, **garbage collection**, and an **FTL**. This changes performance profiles and best practices (no defrag, use TRIM).

**❌ "A successful write/fsync means data is definitely safe."**
✅ Only if the whole chain reached **stable media** and the drive doesn't lie / has power-loss protection. A write ACK'd from a volatile drive cache can be lost on power cut (Section 4) — why DB durability needs trusted storage (Module 15).

**❌ "You should defragment your SSD regularly."**
✅ **Never** — SSDs have no seeks (random ≈ sequential), and defrag is a large write workload that **wears** the flash and raises write amplification. Use TRIM instead (Step 3).

**❌ "SSDs never wear out."**
✅ Flash cells survive a **limited** number of program/erase cycles; heavy writes + write amplification consume endurance. Wear leveling extends life, but write-heavy workloads still age SSDs (Section: write amplification).

**❌ "RAID is a backup."**
✅ RAID protects against **disk hardware failure**, not deletion, corruption, ransomware, or fire. Accidental deletes are mirrored too. You still need **backups** (Step 5).

**❌ "Random and sequential I/O cost about the same."**
✅ On HDDs random is ~1000× slower (seeks); on SSDs random reads are fine but random *writes* amplify. Sequential access wins on both — the device-level basis of Module 7's locality.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. HDD vs SSD — how does each physically store data?
2. Why is HDD random access slow but sequential fast?
3. What does "durable" mean, and how does `fsync` relate?

**Intermediate**
4. Why can't flash overwrite in place, and what is the erase-before-write constraint?
5. What is wear leveling and why is it needed?
6. Why shouldn't you defragment an SSD?

**Advanced**
7. What is the FTL and how is it analogous to virtual memory's page table? (Module 7 l.02.)
8. What is write amplification and how do TRIM and sequential writes help?
9. Explain the durability chain and why a drive's volatile cache can lose "fsync'd" data.
10. Compare RAID 0/1/5 and explain why RAID is not a backup.

---

# 11. Practice Questions

**Conceptual**
1. Explain, using device physics, why sequential I/O beats random on both HDD and SSD.
2. Why is true durability harder than "the write returned success"?

**Numerical**
3. HDD seek ~8 ms; reading 256 random 4 KB blocks (one seek each) takes ~how long? *(~2 s)*
4. If one logical write causes 4 physical flash writes, what's the write amplification factor? *(4×)*

**Reasoning**
5. A write-heavy logging service wears out SSDs quickly. Name two design changes that help.
6. A database claims ACID durability but loses committed data on power loss. What's likely wrong at the storage layer?

**Selection**
7. Choose HDD or SSD: (a) OS + database, (b) cold archive of old backups, (c) high-random-IO cache, (d) cheap bulk media storage.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw HDD access (seek + rotation) and explain why random is ~1000× slower than sequential.
2. Draw an SSD update: write-new-page + mark-stale + FTL remap + later GC/erase.
3. Draw the durability chain (page cache → drive cache → stable media) and mark where power loss bites.
4. Compare RAID 0 vs RAID 1 vs RAID 5 in one line each (speed/redundancy/overhead).

---

# 13. Programming Exercises (Python)

**1 — Sequential vs random write timing (feel the device):**
```python
import os, time, random
path = "test.bin"; N, SIZE = 10000, 4096
with open(path, "wb") as f: f.write(b"\0" * N * SIZE)   # preallocate
buf = os.urandom(SIZE)
# Sequential
with open(path, "r+b") as f:
    t=time.time()
    for i in range(N): f.write(buf)
    f.flush(); os.fsync(f.fileno())
    print("sequential:", round(time.time()-t,3))
# Random
with open(path, "r+b") as f:
    positions = [random.randrange(N)*SIZE for _ in range(N)]
    t=time.time()
    for p in positions: f.seek(p); f.write(buf)
    f.flush(); os.fsync(f.fileno())
    print("random:    ", round(time.time()-t,3))   # slower on HDD; amplifies on SSD
```

**2 — Durable append (the whole chain):**
```python
import os
def durable_append(path, record: bytes):
    with open(path, "ab") as f:
        f.write(record)
        f.flush()                  # → OS page cache
        os.fsync(f.fileno())       # → device → stable media (Section 4)
durable_append("wal.log", b"txn 42 commit\n")
```

**3 — Detect device type (Linux):**
```python
import subprocess
try:
    out = subprocess.check_output(["lsblk","-d","-o","NAME,ROTA,SIZE"]).decode()
    print(out)   # ROTA 1 = HDD (rotational), 0 = SSD
except Exception as e:
    print("run on Linux:", e)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Trusting write() for durability:**
```python
open("payment.log","a").write(record)   # ❌ in page cache; power loss loses it
# ✅ flush + fsync AND ensure the drive honors flush / has power-loss protection (Section 4)
```

**2 — Defragmenting an SSD:**
```
# ❌ scheduling regular defrag on an SSD → needless writes → wear + amplification
# ✅ disable defrag; rely on TRIM + the FTL's garbage collection (Step 3)
```

**3 — Relying on RAID as backup:**
```
# ❌ "we have RAID 1, so we don't need backups" — a bad deploy or rm -rf hits both mirrors
# ✅ RAID for hardware-failure tolerance; SEPARATE backups for deletion/corruption/disaster
```

**4 — Random-write-heavy design on flash:**
```
# ❌ updating tiny records in place all over a huge file → write amplification, SSD wear
# ✅ append sequentially (log-structured) + compact periodically (like a WAL/LSM — Module 15)
```

---

# 15. Summary

- **Storage devices** persist data (non-volatile, lesson 01). **HDDs** store bits magnetically on spinning platters — a moving head means **seeks** make random access ~1000× slower than sequential. **SSDs** store bits as flash charge — no seeks (fast random reads), but flash **can't overwrite in place** (erase-before-write, whole-block erases).
- The **FTL** (SSD firmware) maps logical→physical (like a page table, Module 7 l.02), does **wear leveling** (spread writes; flash has limited endurance) and **garbage collection** (reclaim stale pages) — causing **write amplification**. **TRIM** helps; **defrag hurts** SSDs.
- **Durability** requires the write to reach **stable media** through the chain (OS page cache → drive's volatile cache → flash/platter). A drive can ACK from its volatile cache and lose data on power cut unless it has **power-loss protection**. `fsync` must force a real flush — critical for database ACID (Module 15).
- **RAID** combines disks for speed (striping), redundancy (mirroring/parity), or both — but protects only against **disk failure**, not deletion/corruption (**not a backup**).
- Practical rules: write **sequentially in large batches** (minimizes HDD seeks and SSD amplification — log-structured design), use **SSD for random/latency-sensitive** and **HDD for cheap bulk**, and use **fsync + trustworthy storage** where durability matters.

---

# 16. Key Takeaways

1. **HDD = mechanical seeks; SSD = flash with erase-before-write + wear + FTL** — fundamentally different, dictating performance and best practices.
2. **"Written" ≠ durable** until it reaches **stable media**; fsync + power-loss-protected, honest drives are required for real durability (Module 15).
3. **Sequential, batched, log-structured writes** align with both device physics — minimizing HDD seeks and SSD write amplification.
4. **Don't defrag SSDs; do use TRIM; SSDs wear** under heavy writes — design write-light where you can.
5. **RAID tolerates disk failure but is not a backup** — always keep separate backups for deletion/corruption/disaster.

---

# 17. Next Deep-Dive Connection

🎉 **Module 10 is now deep — and the entire System Software layer (Modules 8–10) has deep-dives.** You understand the OS boundary and scheduling (Module 8), concurrency and its hazards (Module 9), and how data is structured, kept consistent, and physically stored (Module 10).

Everything so far has *run* programs. The next layer opens up *how programs are built* — how the source you write becomes the machine instructions (Module 5) these systems execute.

Next: **Module 11 — [Compilers](../11%20-%20Compilers/)** deep-dives (lexing & parsing — build a parser; optimization & code generation), beginning the Language layer's deep-dives — where the assembly you read in Module 5 lesson 02 gets *generated* from your source.

> **File systems (here) persist what programs produce, on real physical media; compilers (next) create the programs themselves.** The System Software layer's deep-dives are complete — the Language layer begins.

---

## Answers to Section 11
- **Q3:** 256 × ~8 ms ≈ **2 seconds** (each random 4 KB read pays a seek) — vs a few ms if sequential.
- **Q4:** Write amplification factor = **4×** (4 physical writes per 1 logical write).
- **Q5:** Append sequentially / use a log-structured design (batch writes) to cut amplification, and reduce write frequency (buffer/coalesce updates); also over-provision the SSD.
- **Q6:** The storage layer likely ACKs writes from a **volatile drive cache** without truly flushing to stable media (or ignores fsync/flush) and lacks **power-loss protection** — so "committed" data isn't actually on stable flash/platter at power loss.
- **Q7:** (a) SSD, (b) HDD, (c) SSD, (d) HDD.
