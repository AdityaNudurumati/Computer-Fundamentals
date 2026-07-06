# Inodes, Journaling & Crash Consistency in Depth — How File Systems Stay Correct

> **Deep-dive 02 of Module 10 ([File Systems](./01%20-%20File%20Systems.md)).** Lesson 01 introduced inodes, blocks, and `fsync`; here we go deep on the on-disk structures and how file systems survive crashes without corruption. Prerequisites: Module 10 lesson 01, Module 8 lesson 02 (syscalls), Module 7 (caching/page cache).

---

# 1. Definition

### What is on-disk file-system structure, and what is crash consistency?

The **on-disk structure** is how a file system organizes raw blocks into files, directories, and metadata (via **inodes**, bitmaps, and directory entries). **Crash consistency** is the guarantee that, even if power fails mid-operation, the file system can recover to a **consistent** state (no corrupted metadata, no half-updated structures) — achieved primarily through **journaling**.

> **Recall (lesson 01):** an **inode** holds a file's metadata + pointers to its data blocks; a **directory** maps names → inode numbers; data lives in fixed-size **blocks**; a successful `write()` isn't durable until **`fsync()`** flushes it. This lesson opens those structures and the crash-safety machinery.

> **New words:**
> - **Metadata:** data *about* data — a file's size, permissions, timestamps, and block pointers (in the inode). Distinct from the file's actual content.
> - **Consistency:** the file system's internal invariants hold (e.g., every block a file claims is marked "in use"; no block is claimed by two files).
> - **Journal (write-ahead log):** a reserved area where intended changes are recorded *before* being applied, so a crash can be recovered by replaying/discarding them.

### Why does this matter? Why is crash consistency hard?

A single logical operation (create a file, append data) often requires **multiple** separate disk updates: allocate a block (update the free-space bitmap), write the data, update the inode's size and block pointers, update the directory entry. If power fails **between** these updates, the file system can be left **inconsistent** — e.g., a block marked "free" but referenced by a file, or a directory entry pointing to an uninitialized inode. That's corruption.

Because disks only guarantee *individual* block writes are atomic (not multi-block operations), the file system needs a scheme to make multi-step updates **all-or-nothing**. **Journaling** is that scheme.

> **Why a Software Engineer needs this:** this explains why crashes rarely corrupt modern file systems, what `fsync` really guarantees (data vs metadata), why databases and file systems share the same **write-ahead log** idea (Module 15), and the root of real data-loss/corruption bugs. It's the durability foundation your apps sit on.

---

# 2. Real-world Analogy

### The "library catalog + the ledger" analogy

A library (the file system) has books on shelves (data blocks), a card catalog mapping titles → shelf locations (directories → inodes → block pointers), and an inventory list of which shelves are occupied (the free-space bitmap).

- **Shelving a new book requires several coordinated updates:** put the book on a shelf, add a catalog card, mark the shelf occupied in the inventory. If the librarian is interrupted **mid-task** (a crash), the records can disagree — a catalog card pointing to an empty shelf, or a book on a shelf the inventory still calls "free."
- **The journal is a ledger the librarian writes FIRST:** *"About to: shelve book X at shelf 42, add card, mark 42 occupied."* Only after the full plan is safely in the ledger does the librarian carry it out.
- **After a power outage**, whoever reopens the library reads the ledger: if a task was fully recorded but maybe not finished, **replay it** to completion; if only partially recorded, **discard** it. Either way, the catalog and shelves end up **consistent**.

The ledger-before-action is journaling; it turns a risky multi-step task into a recoverable all-or-nothing one.

---

# 3. Internal Working

### The on-disk layout (a typical Unix-style file system)

```
   [ Superblock ][ Inode bitmap ][ Block bitmap ][ Inode table ][ ...data blocks... ][ Journal ]
     │              │               │               │                                  │
   FS metadata    which inodes    which data       array of inodes                   reserved log
   (size, block   are in use      blocks are       (one per file/dir)                area (below)
    size, counts)                 in use
```
> **New word — "superblock":** the file system's header — total size, block size, counts of inodes/blocks, and pointers to the other structures. Corrupting it can make the whole FS unreadable, so it's often replicated.

### The inode in detail (metadata + block map)

```
   Inode (fixed size, e.g., 256 bytes):
   • mode/permissions (rwx, file vs dir — Binary lesson 02 octal), owner/group
   • size, timestamps (created/modified/accessed), LINK COUNT (how many names point here)
   • BLOCK POINTERS:
       12 DIRECT pointers → 12 data blocks (small files stored directly).
       1 SINGLE-INDIRECT pointer → a block full of pointers → more data blocks.
       1 DOUBLE-INDIRECT → a block of pointers to blocks of pointers → ...
       1 TRIPLE-INDIRECT → for very large files.
   → This multi-level indexing lets a small inode address anything from a few KB to terabytes,
     efficiently for small files and scalably for huge ones. (Like multi-level page tables, Module 7 l.02!)
```

### How a file's data is found (path → bytes, deepened from lesson 01)

```
   /home/aditya/notes.txt:
   1. Root inode (known number) → read its data blocks (a directory) → find "home" → inode #.
   2. Read "home" inode → its directory blocks → find "aditya" → inode #.
   3. Read "aditya" inode → find "notes.txt" → inode #812.
   4. Read inode #812 → block pointers → read the data blocks = the file content.
   → Each step is inode-read + directory-scan; the OS CACHES these (dentry/inode cache, Module 7).
```

### The consistency problem, concretely

Appending data to a file requires (at least) these separate updates:
```
   (a) allocate a free data block → update the BLOCK BITMAP
   (b) write the file DATA into that block
   (c) update the INODE (new size + new block pointer)
   A crash BETWEEN any two → inconsistency:
     • crash after (a) but before (c): block marked used but no file references it → LEAKED block.
     • crash after (c) but before (a): inode points to a block still marked free → could be
       reallocated to another file → CORRUPTION (two files sharing a block!).
   → Multi-block updates aren't atomic on disk. This is what journaling fixes.
```

### Journaling (write-ahead logging) — the fix

```
   Before touching the real structures, write the intended updates to the JOURNAL and mark
   the transaction COMMITTED (with a checksum). Only then apply them to their real locations.
   Recovery after a crash (at mount time):
     • Transaction fully committed in the journal → REPLAY it (finish applying) → consistent.
     • Transaction not fully committed → DISCARD it → the operation simply didn't happen → consistent.
   → Either the whole operation took effect or none of it did: ATOMICITY for multi-block updates.
```

### Journaling modes (a data-vs-speed tradeoff)

```
   METADATA-only (ordered) journaling (common default, e.g. ext4): journals only METADATA
        changes (bitmaps, inodes), writing data blocks first. Fast; guarantees the FS structure
        is consistent — but the FILE CONTENTS of an in-flight write may still be lost/partial.
   FULL data journaling: journals data too → stronger (content consistent) but slower (data
        written twice: once to journal, once to final location).
   → This is why a crash rarely corrupts the FS *structure* (metadata journaled) but recently
     written *data* can still be lost unless fsync'd (lesson 01). Consistency ≠ durability of last write.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Creating a file, journaled

```
   create /dir/f.txt:
   1. Journal: record "allocate inode N; add dir entry f.txt→N; update dir inode; update bitmaps".
   2. Mark the journal transaction COMMITTED (fsync the journal).
   3. Apply the changes to the real inode table, directory blocks, and bitmaps.
   4. (Later) free the journal entry once applied.
   Crash before step 2 → discard (file never existed). Crash after step 2 → replay (file exists, consistent).
```

### Step 2 — The write path with the page cache (Module 7)

```
   write(fd, data):
   • data goes into the PAGE CACHE in RAM (fast; not yet durable — lesson 01).
   • the OS later flushes dirty pages to disk (or on fsync).
   fsync(fd):
   • forces the file's data blocks AND the metadata (via the journal) to stable storage.
   → A successful write() ≠ on disk; fsync() (which drives the journal for metadata) makes it durable.
```

### Step 3 — Recovery at mount time (fsck vs journal replay)

```
   OLD (no journal): after a crash, run FSCK — scan the ENTIRE file system to find and fix
        inconsistencies. Slow (minutes–hours on big disks) and can lose data.
   MODERN (journaled): on mount, just REPLAY/DISCARD the small journal → consistent in seconds.
   → Journaling is why modern machines boot fast after a crash instead of doing a long disk check.
```

### Step 4 — Hard links, the link count, and deletion

```
   A file's identity is its INODE, not its name (lesson 01). Multiple directory entries (names)
   can point to the SAME inode — a HARD LINK. The inode's LINK COUNT tracks how many names refer to it.
   • ln original alias → link count 2; both names access the same data.
   • Deleting a name (unlink) → decrement link count; free the inode+blocks ONLY when it hits 0.
   → This is why "deleting" a file with other hard links doesn't remove the data. Also why a
     process holding an open file keeps the data alive even after all names are unlinked (a
     "delete on close" trick: unlink now, data freed when the last handle closes).
```

### Step 5 — Copy-on-write file systems (a different approach)

```
   Journaling file systems UPDATE data/metadata in place (after logging intent).
   COPY-ON-WRITE (COW) file systems (ZFS, Btrfs, APFS): never overwrite in place — they write
        new versions to FREE space and atomically switch a pointer to the new version.
   + Crash-consistent by design (the old version stays intact until the switch commits).
   + Enables cheap SNAPSHOTS (keep the old pointers) and checksummed integrity.
   → Two families solving crash consistency: journaling (log-then-apply) vs COW (write-new-then-switch).
```

### Step 6 — Fragmentation and allocation (ties to Module 7 locality)

```
   The block allocator tries to place a file's blocks CONTIGUOUSLY (for sequential-read speed —
   Module 7 locality). Over time, free space fragments → files scatter → more seeks (slow on HDD).
   Extents (ext4): instead of listing every block, an inode records "start block + length" ranges
        (an extent), which is compact and encourages contiguous allocation.
   → On SSDs, fragmentation matters far less (no seeks — lesson 03), so don't defrag SSDs.
```

---

# 5. Visual Diagrams

### On-disk layout and the name→inode→data path

```
   [Superblock][Inode bitmap][Block bitmap][Inode table][ data blocks ][ Journal ]

   "notes.txt" (dir entry) → inode #812 ──block pointers──▶ [blk 4051][blk 4052]... = file bytes
                                │ direct(×12), single/double/triple-indirect → scales to huge files
```

### Journaling: log-then-apply, replay-or-discard

```
   Normal:  [ write intent to JOURNAL ]→[ mark COMMITTED (fsync) ]→[ apply to real FS ]→[ free journal ]
   Crash after COMMITTED, before apply  → on mount: REPLAY journal → operation completes → consistent ✔
   Crash before COMMITTED               → on mount: DISCARD → operation never happened → consistent ✔
```

### The inconsistency journaling prevents

```
   Append needs: (a) mark block used   (b) write data   (c) update inode
   Crash between (a) and (c) WITHOUT journal → block used but unreferenced (leak), or
   inode points to a "free" block (corruption). WITH journal → all-or-nothing → no inconsistency.
```

---

# 6. Examples

**Fast reboot after a crash:** pull the plug during heavy file activity; on restart the OS **replays the journal** in seconds and the file system is consistent — vs the old days of a long `fsck` scan (Step 3).

**"Deleted but disk still full":** a large log file is `rm`'d, but a running process still has it open → the inode's link count isn't zero (the open handle counts) → space isn't freed until the process closes it (Step 4). `lsof` reveals the culprit.

**Metadata-consistent but data lost:** a crash during an unsynced write leaves the file system *structurally* fine (metadata journaled) but the last few writes are gone because they were only in the page cache (Step 2) — hence databases `fsync` at commit (Module 15).

**Snapshots on COW:** APFS/ZFS take instant snapshots by preserving old block pointers (Step 5) — the basis of Time Machine-style backups and container image layers.

---

# 7. Programming Connection

### Durable writes drive the journal (lesson 01, deepened)
```python
import os
with open("critical.dat", "w") as f:
    f.write("must survive a crash")
    f.flush()                 # Python buffer → OS page cache (still not durable)
    os.fsync(f.fileno())      # force DATA + metadata (via the journal) to stable storage
# For a create/rename to be durable, also fsync the DIRECTORY (its metadata must reach disk).
```

### The atomic-rename pattern (crash-safe file updates)
```python
import os, tempfile
# ❌ writing directly to config.json risks a half-written file on crash.
# ✅ write to a temp file, fsync it, then atomically RENAME over the target:
def atomic_write(path, data):
    d = os.path.dirname(path) or "."
    fd, tmp = tempfile.mkstemp(dir=d)          # temp in same dir (same FS → rename is atomic)
    with os.fdopen(fd, "w") as f:
        f.write(data); f.flush(); os.fsync(f.fileno())
    os.replace(tmp, path)                       # atomic rename (a single metadata op, journaled)
# Readers always see either the OLD or the NEW file, never a half-written one.
```

### Inspect inode metadata and links
```python
import os
st = os.stat("notes.txt")
print("inode:", st.st_ino, "links:", st.st_nlink, "size:", st.st_size)
os.link("notes.txt", "alias.txt")              # hard link → same inode, link count +1
print("links now:", os.stat("notes.txt").st_nlink)
```

> **Unifying idea:** journaling is the file-system version of a **write-ahead log** — the exact same "log intent, then apply, replay on recovery" idea databases use for ACID (Module 15). The atomic-rename pattern lets *your* app get crash-safe file updates by leveraging the FS's atomic metadata operations.

---

# 8. On-Disk Representation

Appending "hi" to a file, showing the journal then the applied state:
```
   BEFORE:  inode #812: size=0, blocks=[]   block bitmap: blk 4051 = FREE

   JOURNAL (write-ahead):
     [txn 7 begin][alloc blk 4051][inode 812: size=2, block[0]=4051][txn 7 COMMIT + checksum]

   THEN APPLY to real structures:
     block bitmap: blk 4051 = USED
     data block 4051: 68 69              ← 'h','i' (ASCII, Binary lesson 04)
     inode #812: size=2, block[0]=4051

   Crash after COMMIT but before apply → replay txn 7 → same end state (consistent).
   Crash before COMMIT → discard → file unchanged (consistent).
```

---

# 9. Common Misconceptions

**❌ "Journaling means no data can ever be lost after a crash."**
✅ Metadata journaling guarantees the FS **structure** stays consistent, but recently written **data** still in the page cache can be lost unless `fsync`'d (Step 2, lesson 01). **Consistency ≠ durability of the last write.**

**❌ "The filename is stored in the file/inode."**
✅ The name is in the **directory** (mapping name → inode number); the inode holds metadata + block pointers. That's why hard links and cheap renames work (Step 4, lesson 01).

**❌ "Deleting a file with `rm` immediately frees the space."**
✅ Only when the inode's **link count** hits 0 *and* no process has it open. A held-open deleted file keeps its blocks until the last handle closes (Step 4).

**❌ "fsck is needed after every crash."**
✅ On **journaled** file systems, the OS just replays the small journal at mount (seconds). Full `fsck` scans are the old, slow, non-journaled approach (Step 3).

**❌ "A large file's inode stores all its block pointers directly."**
✅ Inodes have a few **direct** pointers plus **single/double/triple indirect** pointers (a tree, like multi-level page tables — Module 7 l.02) to scale to huge files without bloating the inode (Section 3).

**❌ "Rename can leave a half-written file."**
✅ `rename`/`os.replace` within a file system is an **atomic** metadata operation — readers see either the old or new file, never a partial one. That's why the atomic-rename pattern is crash-safe (Step 7).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What does an inode store, and where is the filename kept? (Lesson 01.)
2. What is metadata vs data in a file system?
3. What is journaling and what problem does it solve?

**Intermediate**
4. Why can a multi-block file operation leave the FS inconsistent after a crash?
5. How does journaling recovery work (replay vs discard)?
6. What's the difference between consistency and durability (fsync)?

**Advanced**
7. Explain the inode's direct/indirect pointer scheme and how it scales (vs Module 7 page tables).
8. Metadata-only vs full-data journaling — the tradeoff.
9. How do copy-on-write file systems achieve crash consistency and snapshots?
10. How does the atomic-rename pattern give crash-safe file updates? Why fsync the directory too?

---

# 11. Practice Questions

**Conceptual**
1. Why isn't a multi-block file update atomic on disk, and how does journaling make it so?
2. Explain why "journaled" doesn't mean "your last write survives a crash."

**Reasoning**
3. A file is deleted but `df` shows no freed space; a process is still running. Explain and how to confirm.
4. Give the exact inconsistency that could occur if a block is written and referenced by an inode but the crash happened before the block bitmap update.

**Trace**
5. List the journaled steps to create a new empty file, and what recovery does if the crash is before vs after commit.

**Numerical**
6. With 12 direct + 1 single-indirect pointer, 4 KB blocks, and 4-byte block pointers, how much data can be addressed before needing double-indirect? *(12×4KB + (4KB/4)×4KB = 48KB + 1024×4KB = ~4.05 MB)*

**Design**
7. Design a crash-safe way to overwrite a config file. (Atomic rename + fsync.)

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the on-disk layout (superblock, bitmaps, inode table, data, journal) and label each.
2. Show the inconsistency that journaling prevents for an append (bitmap vs inode ordering).
3. Trace journaling recovery for a transaction that crashed (a) before commit, (b) after commit.
4. Explain, via link count, why deleting one hard link doesn't remove the data.

---

# 13. Programming Exercises (Python)

**1 — Crash-safe atomic file update:**
```python
import os, tempfile
def atomic_write(path, data: str):
    d = os.path.dirname(os.path.abspath(path))
    fd, tmp = tempfile.mkstemp(dir=d)
    try:
        with os.fdopen(fd, "w") as f:
            f.write(data); f.flush(); os.fsync(f.fileno())   # durable temp file
        os.replace(tmp, path)                                 # atomic rename (journaled metadata op)
    except Exception:
        os.unlink(tmp); raise
atomic_write("config.json", '{"ok": true}')
```

**2 — Explore inodes and hard links:**
```python
import os
open("orig.txt", "w").write("data")
os.link("orig.txt", "hardlink.txt")                 # same inode
s1, s2 = os.stat("orig.txt"), os.stat("hardlink.txt")
print("same inode?", s1.st_ino == s2.st_ino, "link count:", s1.st_nlink)  # True, 2
os.unlink("orig.txt")                                # remove one name
print("links after unlink:", os.stat("hardlink.txt").st_nlink)            # 1 (data still there)
```

**3 — Simulate journaling (log-then-apply, replay on crash):**
```python
class JournaledFS:
    def __init__(self): self.fs = {}; self.journal = []
    def write_txn(self, changes, crash_after_commit=False, crash_before_commit=False):
        self.journal.append(("BEGIN", changes))
        if crash_before_commit: return self.recover()      # crash → discard
        self.journal.append(("COMMIT", changes))
        if crash_after_commit: return self.recover()       # crash → replay
        self.fs.update(changes); self.journal.clear()      # apply + clear
        return self.fs
    def recover(self):
        # replay only COMMITTED transactions; discard uncommitted
        committed = [c for tag, c in self.journal if tag == "COMMIT"]
        for c in committed: self.fs.update(c)
        self.journal.clear(); return self.fs
j = JournaledFS()
print(j.write_txn({"inode812.size": 2}, crash_after_commit=True))   # replayed → consistent
print(j.write_txn({"inode999.size": 5}, crash_before_commit=True))  # discarded → consistent
```

---

# 14. Debugging Exercises (conceptual)

**1 — Assuming write = durable/consistent:**
```python
open("data.txt", "w").write(important)   # ❌ crash can lose this (page cache, no fsync)
# ✅ flush + fsync; for updates use atomic-rename so a crash never leaves a half file
```

**2 — Non-atomic overwrite leaving a corrupt file:**
```python
with open("config.json", "w") as f:      # ❌ truncates then writes; crash midway = corrupt/empty file
    f.write(new_json)
# ✅ atomic_write() above: write temp + fsync + os.replace
```

**3 — Puzzled by unfreed space after delete:**
```
# ❌ "I rm'd the huge log but disk is still full" — a process holds it open (link count>0 via handle)
# ✅ restart/close the process, or use `lsof | grep deleted` to find and stop it
```

---

# 15. Summary

- A file system organizes raw blocks via a **superblock**, **bitmaps** (free inodes/blocks), an **inode table**, **data blocks**, and a **journal**. **Inodes** hold metadata + a **direct/indirect** block-pointer tree (scaling from tiny to huge files, like multi-level page tables — Module 7 l.02); **directories** map names → inode numbers.
- A single logical operation needs **multiple** block updates; a crash between them causes **inconsistency** (leaked blocks, double-claimed blocks). **Journaling (write-ahead logging)** fixes this: log intent → commit → apply; on recovery, **replay committed / discard uncommitted** → all-or-nothing consistency.
- **Metadata journaling** (fast, common) keeps the FS *structure* consistent but recently written *data* can still be lost unless `fsync`'d — **consistency ≠ durability** (lesson 01). Full-data journaling is stronger but slower.
- Journaling makes crash recovery a fast **journal replay** (vs slow `fsck`). **Hard links** share an inode (link count); space frees only at count 0 + no open handles. **Copy-on-write** file systems (ZFS/Btrfs/APFS) achieve consistency + snapshots differently.
- Apps get crash-safe updates via the **atomic-rename pattern** (write temp + fsync + `os.replace`) — leveraging the FS's atomic metadata operations.

---

# 16. Key Takeaways

1. **Journaling = write-ahead logging for the file system** — the same idea databases use for ACID (Module 15): log intent, then apply, recover by replay/discard.
2. **Consistency (structure) ≠ durability (your last write)** — fsync is still required for data you must not lose (lesson 01).
3. **Inodes use a direct/indirect pointer tree** — efficient for small files, scalable to huge ones (mirrors Module 7's page tables).
4. **Names are separate from data (inodes)** — enabling hard links, cheap renames, and delete-on-last-close semantics.
5. **Atomic rename gives your app crash-safe file updates** — write-temp-then-replace, a pattern worth reflexively using for important files.

---

# 17. Next Deep-Dive Connection

Journaling and inodes describe the *logical* structure and crash safety — but the **physical device** underneath (spinning platters vs flash) profoundly shapes performance, durability guarantees, and best practices (why fsync's cost varies, why you don't defrag an SSD, how flash wears out).

Next: **[03 - Storage Devices & Durability](./03%20-%20Storage%20Devices%20and%20Durability.md)** — HDD vs SSD internals (seeks, flash pages/blocks, wear leveling, the FTL), write amplification, RAID, and what "durable" really means at the hardware level (write caches, power-loss protection) — grounding lesson 01's HDD/SSD contrast in the physics.

> **Inodes + journaling (here) are the logical guarantee of correctness; storage devices (next) are the physical reality that determines speed and true durability.** Together they complete the file-systems picture — and the System Software layer's deep-dives.

---

## Answers to Section 11
- **Q3:** The file's inode still has a positive **link count** because an open file handle (in a running process) keeps a reference; blocks free only when the last name *and* the last open handle are gone. Confirm with `lsof | grep deleted`.
- **Q4:** The inode references a data block that the **block bitmap still marks free** → the allocator could hand that block to another file → two files sharing/overwriting the same block (corruption). Journaling makes bitmap+inode updates atomic together.
- **Q5:** Journal: begin → allocate inode N, add dir entry, update dir inode + bitmaps → COMMIT. Crash **before** commit → discard (no file). Crash **after** commit → replay (file exists, consistent).
- **Q6:** 12×4KB (direct) + (4096/4)=1024 pointers × 4KB (single-indirect) = 48 KB + 4 MB ≈ **4.05 MB** before double-indirect is needed.
- **Q7:** Write the new content to a temp file in the same directory, `flush` + `fsync` it, then `os.replace(tmp, target)` (atomic rename); optionally fsync the directory so the rename itself is durable.
