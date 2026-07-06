# File Systems — How Bytes Persist on Disk

> **Module 10 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Operating Systems](../08%20-%20Operating%20Systems/) (syscalls, the OS as manager), [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) (disk vs RAM). This module completes the System Software layer: how data **survives** after a program exits and the power goes off.

---

# 1. Definition

### What is a file system?

A **file system** is the part of the OS that organizes raw storage (a flat sea of numbered blocks on a disk/SSD) into a structured hierarchy of **files** and **directories** with names, sizes, permissions, and timestamps.

> **New words:**
> - **File:** a named, ordered sequence of bytes stored persistently. To a program it's a stream of bytes; the file system tracks where those bytes physically live.
> - **Directory (folder):** a special file that maps names → files/other directories, forming a tree.
> - **Block (or sector):** the smallest chunk of storage the device reads/writes at once (e.g., 512 B or 4 KB). Files are stored as sets of blocks.

Examples: **ext4** (Linux), **NTFS** (Windows), **APFS** (macOS), **FAT32/exFAT** (USB drives).

### Why do file systems exist? Why not use raw disk blocks?

A bare disk is just billions of numbered blocks — no names, no structure, no protection. Without a file system:
- You'd have to remember *"my resume is in blocks 4,500,102 through 4,500,180"* — unusable.
- Nothing would stop two programs from overwriting each other's data.
- There'd be no way to grow a file, delete one and reuse its space, or organize data into folders.

The file system provides the **abstraction of a named, growable, protected byte-stream** on top of dumb blocks — just as the OS abstracts hardware in general (Module 8). It also tracks **free space**, enforces **permissions**, and (in modern designs) protects against **corruption** after crashes.

> **Why a Software Engineer needs this:** nearly all software reads/writes files, databases, logs, or config. Understanding file systems explains durability guarantees (why `write()` isn't safe until `fsync()`), performance (sequential vs random I/O), and failure modes (corruption, partial writes) — the root of real data-loss bugs.

---

# 2. Real-world Analogy

### The "library" analogy

A library has millions of pages (disk blocks), but you never ask for "page 4,500,102." Instead:

- The **card catalog / index (inode + directory)** maps a book's *title* (filename) to *where its pages physically are* (block locations).
- A **book (file)** may not be one contiguous run of shelves — its chapters can be scattered, with the catalog listing each location (like a file split across non-adjacent blocks).
- **Folders (directories)** are like sections ("Science", "History") that organize the catalog hierarchically.
- The **librarian (file system code in the OS)** enforces who can read/edit which books (permissions) and reshelves returned books (frees blocks) for reuse.

You ask for a title; the librarian consults the catalog and fetches the right pages. You never touch the raw shelf-numbering. That indirection *is* the file system.

### The "receipt vs. money in the bank" analogy (for durability)

When you `write()`, the OS often just hands you a **receipt** ("noted!") and keeps the data in a fast in-memory **buffer** — it hasn't actually hit the disk yet. If the power dies now, the data is gone despite the receipt. **`fsync()`** is like insisting the teller *actually deposits the money in the vault* before you leave. Durability = data truly on the platter/flash, not just promised.

---

# 3. Internal Working

### The inode — the heart of Unix-style file systems

> **New word — "inode":** a data structure storing a file's **metadata** (size, permissions, owner, timestamps) and, crucially, **pointers to the disk blocks** holding the file's actual bytes. The inode does *not* store the filename — that's in the directory.

```
   Directory entry:   "resume.pdf"  → inode #7734
                                          │
                                          ▼
   Inode #7734:  size=48KB, owner=aditya, perms=rw-r--r--, times...,
                 block pointers → [block 210][block 211][block 890][block 891]...
                                          │
                                          ▼
   Disk blocks:  the actual PDF bytes, possibly scattered across the disk.
```

> **Key insight — names and data are separate.** The filename lives in the *directory*; the file's identity and data live in the *inode*. This separation enables **hard links** (two names → same inode) and is why renaming a file is cheap (just change the directory entry, not the data).

### How a path is resolved (name → bytes)

Opening `/home/aditya/resume.pdf` walks the tree:
```
   1. Start at the root directory "/" (a known inode).
   2. Look up "home" in / → get home's inode → read it (it's a directory).
   3. Look up "aditya" in /home → get its inode → read it.
   4. Look up "resume.pdf" in /home/aditya → get inode #7734.
   5. Read inode #7734's block pointers → fetch the data blocks.
```
Each step is a directory lookup + inode read. This is why deeply nested paths cost slightly more, and why the OS **caches** these lookups (the dentry/inode cache — an application of Module 7's caching idea).

### Buffering, the page cache, and why writes aren't instantly durable

The OS keeps a **page cache** in RAM (Module 7 again): recently read/written file data lives in fast memory. On `write()`:
```
   write() → data copied into the OS page cache (RAM), marked "dirty" → returns "done"
             (FAST, but NOT yet on disk!)
   Later, the OS flushes dirty pages to disk in the background (or on fsync).
```
> **This is the single most important file-system fact for engineers:** a successful `write()` means "the OS accepted your data," **not** "it's safely on disk." A crash/power-loss before the flush loses it. To force durability you must call **`fsync()`** (or `fdatasync`). Databases (Module 15) call `fsync` at critical moments precisely for this reason.

### Journaling — surviving crashes without corruption

If power fails *mid-write* (e.g., after updating a file's data but before updating its size in the inode), the file system could be left **inconsistent/corrupt**. **Journaling** prevents this:
```
   1. Before changing the real structures, write the intended changes to a JOURNAL
      (a reserved log area) and mark it committed.
   2. Then apply the changes to the real file system.
   3. On reboot after a crash: replay the journal → either finish or discard the
      half-done operation → the file system is always consistent.
```
> Journaling (ext4, NTFS, APFS) is why modern computers rarely need long "disk check/repair" after a crash — the journal lets the FS recover to a consistent state quickly. It's the same **write-ahead log** idea databases use (Module 15).

### How storage devices differ (HDD vs SSD)

```
   HDD (Hard Disk Drive): spinning platters + a moving head. RANDOM access is slow
        (the head must physically seek). SEQUENTIAL access is much faster.
        → Layout matters a lot; fragmentation hurts.
   SSD (Solid State Drive): flash memory, no moving parts. Random access is fast
        (no seek). But flash wears out with writes → the controller does WEAR
        LEVELING (spreading writes) and can't overwrite in place (erase-then-write).
```
> **New word — "wear leveling":** SSD firmware spreads writes across all flash cells so no single cell wears out prematurely (flash cells survive a limited number of writes). This is why an SSD's logical block → physical cell mapping constantly changes underneath the file system.

---

# 4. Step-by-Step Explanation

### Step 1 — The layers from filename to platter

```
   Your program:  open("notes.txt")  →  file DESCRIPTOR (int, Module 8)
        │  syscalls: open/read/write/close
        ▼
   File system (in the kernel): filename → directory → inode → block numbers
        │
        ▼
   Block layer / device driver: read/write those blocks
        │
        ▼
   Physical device (SSD/HDD): the actual bytes
```

### Step 2 — Reading a file, end to end

```
   fd = open("notes.txt")   → FS resolves path to inode, returns a descriptor
   read(fd, buf, 100)       → FS finds the right blocks (via inode), copies bytes
                              from page cache (or disk if not cached) into buf
   close(fd)                → release the descriptor
```

### Step 3 — Writing durably (the correct pattern)

```
   fd = open("data", O_WRONLY)
   write(fd, bytes)   → into page cache (fast, not durable)
   fsync(fd)          → FORCE flush to physical storage (now durable)
   close(fd)
   ⚠ For true safety of a rename-replace, also fsync the DIRECTORY.
```

### Step 4 — Blocks, fragmentation, and free space

- Files are stored in **blocks**; a big file uses many. If free blocks are scattered, a file becomes **fragmented** (its blocks are non-contiguous) → slower on HDDs (more seeks), largely irrelevant on SSDs (no seek).
- The FS tracks **free blocks** (via bitmaps or free lists) so it can allocate space for new/growing files and reclaim deleted ones.
- **Deleting a file** usually just removes the directory entry and marks blocks free — the data often lingers until overwritten (basis of file-recovery tools *and* a security concern — Module 20).

### Step 5 — Metadata, permissions, and special files

Each file carries metadata in its inode: size, timestamps (created/modified/accessed), owner, and **permissions** (e.g., Unix `rwx` for owner/group/others — recall octal from Binary lesson 02: `chmod 755`). The OS checks permissions on every access — a security boundary (Module 20). Directories, symbolic links, and devices are all represented as files ("everything is a file" in Unix).

### Step 6 — RAID and redundancy (intro)

> **New word — "RAID":** combining multiple physical disks to act as one, for **speed** (striping data across disks) and/or **redundancy** (mirroring/parity so data survives a disk failure). E.g., RAID 1 mirrors; RAID 5 uses parity. This is a storage-reliability building block that scales up into distributed storage (Module 19).

---

# 5. Visual Diagrams

### Name → inode → data (the core indirection)

```
   /home/aditya/resume.pdf
        │  (directory lookups)
        ▼
   directory entry:  "resume.pdf" → inode #7734
        │
        ▼
   inode #7734  [ size, perms, owner, timestamps, block pointers ]
        │  block pointers
        ▼
   [blk 210][blk 211] [blk 890][blk 891]   ← actual file bytes (maybe scattered)
```

### The write path (why fsync matters)

```
   write(fd, data)
        │
        ▼
   ┌──────────── RAM ────────────┐        returns "success" HERE (fast, not durable)
   │  Page cache (dirty pages)    │
   └──────────────┬───────────────┘
                  │  background flush ... OR forced by fsync()
                  ▼
   ┌──────────── DISK ───────────┐        data is durable only AFTER it lands here
   │  physical blocks             │
   └──────────────────────────────┘
```

### Journaling recovery

```
   Normal:  [write intent to JOURNAL] → [commit] → [apply to real FS] → [clear journal]
   Crash after commit but before apply → on reboot: REPLAY journal → consistent ✔
   Crash before commit → on reboot: DISCARD incomplete journal entry → consistent ✔
```

---

# 6. Examples

**Real-world:** You save a document; it "saves instantly." Behind the scenes the bytes went to the page cache; the OS flushed them to SSD moments later. Pulling the plug in that window (rare) could lose the last save — which is why apps that care (databases, editors) fsync.

**Hard link example:** `ln original.txt alias.txt` — two names, one inode, one copy of data. Editing either changes the same bytes; deleting one name leaves the data until the last name is removed (inode link count hits 0).

**Permission example:** `chmod 644 notes.txt` → owner read/write, others read-only. `6=110=rw-`, `4=100=r--` (octal from Binary lesson 02). Trying to write it as another user → the OS denies with a permission error.

**Fragmentation example:** On an old HDD, a large video edited many times gets scattered → playback stutters from seeks; "defragmenting" rearranges blocks contiguously. On an SSD, defrag is unnecessary (and discouraged — it wastes write cycles).

---

# 7. Programming Connection

### Python — files, buffering, and durability
```python
# Normal buffered write (fast, not immediately durable):
with open("notes.txt", "w") as f:
    f.write("hello")
# 'with' closes (and flushes to the OS) automatically.

# Force true durability to disk:
import os
with open("critical.dat", "w") as f:
    f.write("must survive a crash")
    f.flush()            # push Python's buffer → OS page cache
    os.fsync(f.fileno()) # force OS page cache → physical disk
```

### Text vs binary mode (and encoding — Binary lesson 04)
```python
open("f.txt", "w")   # text mode: str, encoded (usually UTF-8), newline translation
open("f.bin", "wb")  # binary mode: raw bytes, no encoding/newline changes
# Reading an image/audio (Binary lesson 06) MUST use binary mode.
```

### C — the raw syscalls
```c
int fd = open("data", O_WRONLY | O_CREAT, 0644);  // 0644 = octal permissions!
write(fd, buf, n);
fsync(fd);        // durability
close(fd);
```

### Walking the tree / metadata (any language)
```python
import os
for root, dirs, files in os.walk("."):       # traverse the directory tree
    for name in files:
        p = os.path.join(root, name)
        print(p, os.path.getsize(p))          # size comes from the inode metadata
```

> **Unifying idea:** high-level file APIs across languages are wrappers over the same syscalls (`open/read/write/close/fsync`) hitting the same file-system machinery. Durability, buffering, and permissions behave the same underneath.

---

# 8. Memory Representation

Conceptual on-disk view of a small file plus a program's open-file state:
```
   DIRECTORY block (contains name→inode entries):
   "resume.pdf" → 7734   "notes.txt" → 812   "photos" → 900(dir)

   INODE 812 (notes.txt):
   ┌────────────────────────────────────────────────┐
   │ size=11 bytes  perms=644  owner=aditya           │
   │ mtime=...  link_count=1                           │
   │ block pointers → [ block 4051 ]                   │
   └────────────────────────────────────────────────┘

   BLOCK 4051 (the data, "hello world"):
   68 65 6C 6C 6F 20 77 6F 72 6C 64      ← ASCII bytes (Binary lesson 04)

   In the PROCESS (Module 8), the open file is a descriptor:
   fd 3 → offset 0 → inode 812   (kernel's open-file table)
```
> Notice the layers stack: bytes (Binary) → blocks → inode → directory name → file descriptor in a process. Every layer you've studied reappears here.

---

# 9. Common Misconceptions

**❌ "A successful `write()` means my data is safely on disk."**
✅ It usually means the data is in the **OS page cache (RAM)**. Only `fsync()` (and closing/flushing correctly) forces it to physical storage. Crash before flush = data lost.

**❌ "Deleting a file erases its data immediately."**
✅ Delete typically just removes the directory entry and frees blocks; the bytes remain until overwritten — hence file-recovery tools work (and why secure deletion needs overwriting/encryption — Module 20).

**❌ "The filename is stored in the file."**
✅ The name is in the **directory**; the file's data + metadata are in the **inode**. That's why renaming is cheap and hard links exist.

**❌ "SSDs and HDDs behave the same, just different speeds."**
✅ HDDs punish random access (physical seeks) and benefit from defrag; SSDs have fast random access, do wear leveling, and should *not* be defragmented. Access-pattern advice differs.

**❌ "Bigger blocks are always better."**
✅ Large blocks waste space for many small files (internal fragmentation) but improve throughput for large files. It's a tradeoff the FS balances.

**❌ "Journaling means no data can ever be lost."**
✅ Journaling protects **file-system consistency** (no corruption), but recently-written data still in cache can be lost on a crash unless fsync'd. Consistency ≠ durability of the last write.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a file? A directory? A block?
2. What does a file system do that raw disk blocks don't?
3. What is a file descriptor?

**Intermediate**
4. What is an inode and what does it store? Where is the filename kept?
5. How does the OS resolve a path like `/a/b/c.txt` to data?
6. Why isn't `write()` immediately durable, and what does `fsync()` do?

**Advanced**
7. What is journaling and what problem does it solve? How does recovery work?
8. HDD vs SSD internals — how do they change performance and maintenance (defrag, wear leveling)?
9. What happens on disk when you delete a file? Security implications?
10. Explain hard links vs symbolic links in terms of inodes.

---

# 11. Practice Questions

**Conceptual**
1. Explain the name→inode→blocks indirection and one benefit it enables.
2. Why do databases call `fsync` at commit time?

**Reasoning**
3. A program writes 1M small records and crashes; some are missing though `write` returned success. Explain and fix.
4. Why is defragmentation useful on HDDs but harmful on SSDs?

**Numerical**
5. With 4 KB blocks, how many blocks does a 10 KB file need? *(3 — the last is partly used)*
6. Convert permission `750` to `rwx` notation. *(rwxr-x---)*

**Prediction**
7. You `write()` then immediately pull the power (no fsync). Is the data guaranteed present on reboot? Why or why not?

**Trace**
8. List the syscalls to safely and durably write a config file.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the path `/etc/hosts` resolving through root → etc → inode → blocks.
2. Given `chmod 640`, write the rwx string and say who can do what. *(rw-r----- : owner rw, group r, others none)*
3. Explain why renaming a 4 GB file is instant but copying it isn't.
4. Sketch the journaling steps and show recovery after a crash between "commit" and "apply."

---

# 13. Programming Exercises (Python)

**1 — Durable write helper:**
```python
import os
def write_durable(path, data: bytes):
    with open(path, "wb") as f:
        f.write(data)
        f.flush()
        os.fsync(f.fileno())     # guarantee it's on disk
write_durable("safe.dat", b"important")
```

**2 — Directory tree size (reads metadata from inodes):**
```python
import os
def tree_size(root):
    total = 0
    for dirpath, _, files in os.walk(root):
        for name in files:
            total += os.path.getsize(os.path.join(dirpath, name))
    return total
print(tree_size("."), "bytes")
```

**3 — Tiny key-value store backed by a file (preview of databases):**
```python
import json, os
class KV:
    def __init__(self, path): self.path = path; self.d = {}
        # (load if exists — omitted for brevity)
    def set(self, k, v):
        self.d[k] = v
        with open(self.path, "w") as f:
            json.dump(self.d, f); f.flush(); os.fsync(f.fileno())  # durable
    def get(self, k): return self.d.get(k)
kv = KV("store.json"); kv.set("name", "aditya"); print(kv.get("name"))
```

**4 — Inspect file metadata:**
```python
import os, time
st = os.stat("safe.dat")
print("size:", st.st_size)
print("modified:", time.ctime(st.st_mtime))
print("permission bits (octal):", oct(st.st_mode & 0o777))
```

---

# 14. Debugging Exercises

**1 — Assuming write = durable (data-loss bug):**
```python
# ❌ crash right after this can lose the data — no fsync
open("log.txt", "a").write(entry)
# ✅ flush + fsync when durability matters (and close properly)
```

**2 — Corrupting binary files by opening in text mode:**
```python
# ❌ text mode mangles bytes (encoding + newline translation) → corrupt image
data = open("photo.jpg").read()
# ✅ binary mode for non-text
data = open("photo.jpg", "rb").read()
```

**3 — Leaking file descriptors:**
```python
# ❌ opening in a loop without closing → runs out of descriptors (OS limit)
for p in paths: data = open(p).read()
# ✅ use 'with' so each file is closed promptly
for p in paths:
    with open(p) as f: data = f.read()
```

**4 — Path assumptions across OSes:**
```python
# ❌ hardcoded separators break on Windows/Unix
path = folder + "/" + name
# ✅ let the OS layer handle it
import os; path = os.path.join(folder, name)
```

---

# 15. Summary

- A **file system** turns raw numbered **blocks** into named **files** and **directories** with metadata and permissions — the OS's storage abstraction (Module 8).
- **Inodes** hold a file's metadata + block pointers; **directories** map names → inodes. Names and data are **separate**, enabling cheap renames and hard links.
- Path resolution walks the directory tree (cached for speed — Module 7). Programs use **file descriptors** (from `open`) and the `read/write/close` syscalls.
- **Writes go to the page cache first** (fast, not durable); only **`fsync()`** forces data to physical storage. A successful `write()` ≠ durable.
- **Journaling** keeps the FS **consistent** across crashes by logging intended changes before applying them; recovery replays/discards the journal.
- **HDD vs SSD** differ fundamentally: HDD random access is slow (seeks, defrag helps); SSD random access is fast (no defrag; uses **wear leveling**). **RAID** combines disks for speed/redundancy.

---

# 16. Key Takeaways

1. **`write()` is not durable — `fsync()` is.** The most important, most-forgotten file-system fact; the source of real data-loss bugs.
2. **The inode/name separation** (directory → inode → blocks) is the elegant indirection at the core of Unix file systems.
3. **Journaling protects consistency, not the last unsaved write** — know the difference.
4. **Access patterns matter** (sequential vs random) and differ by device (HDD vs SSD) — a continuation of Module 7's locality lessons.
5. Every layer you've learned reappears: **bytes (Binary) → blocks → inode → path → descriptor in a process (OS)** — the stack is coherent.

---

# 17. Next Topic Connection

🎉 **You've completed the System Software layer** (Modules 8–10): the OS manages the machine, processes/threads run the work, and file systems persist the results. You now understand how programs run and store data on a real computer.

So far we've *used* programming languages. The next layer opens them up: **how is human-written source code turned into the machine instructions (Module 5) that run on this OS?**

Next: **Module 11 — Compilers** (then **Module 12 — Interpreters**) — lexing, parsing, ASTs, optimization, and linking; then bytecode VMs, JIT, and garbage collection. This is where your everyday tools (gcc, the Python interpreter, V8) are demystified — and it ties straight back to the ISA and instructions from the hardware layer.

> **The through-line:** hardware → **system software (complete)** → how languages are built (11%20-%2011 - Compilers/Interpreters) → the languages themselves → then networks, databases, and large-scale systems. Halfway up the ladder. 🪜

---

## Answers to Section 11
- **Q5:** 3 blocks (2 full + 1 partly used; block allocation rounds up).
- **Q6:** `750` = `rwxr-x---` (owner rwx, group r-x, others none).
- **Q7:** Not guaranteed — without `fsync`, the data may still be in the RAM page cache and lost on power loss; only a flushed/synced write is durable.
- **Q8:** `open(...O_CREAT/O_WRONLY, 0644)` → `write(...)` → `fsync(fd)` → `close(fd)` (and ideally fsync the directory for a create/rename).
- **Q3:** The writes sat in the page cache and weren't flushed before the crash; call `fsync()` (or `fdatasync`) after critical writes / batch-and-sync, as databases do.
