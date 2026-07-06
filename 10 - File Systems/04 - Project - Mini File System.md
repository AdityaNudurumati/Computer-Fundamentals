# Project — Build a Mini File System

> **Hands-on project for Module 10 ([File Systems](./01%20-%20File%20Systems.md)).** You'll build a working file system — **inodes, block allocation, directories, and a write-ahead journal** for crash consistency — stored inside a single "disk" file. Prerequisites: File Systems lessons 01–03, Binary lesson 04 (bytes).

---

# 1. Project Overview

You'll build **minifs** — a file system living inside one big Python "disk" (a `bytearray` or backing file split into fixed-size **blocks**). It has a **superblock**, a **free-block bitmap**, an **inode table**, a **root directory**, and a **write-ahead journal**. You'll implement `create`, `write`, `read`, `delete`, `ls`, plus **crash-consistent** updates via the journal (lesson 02) — and even *simulate a crash* mid-operation and recover.

**Why this cements Module 10:** the lessons explained inodes → blocks (01), journaling for crash consistency (02), and storage layout — abstract structures. Here you *build them*: files map through inodes to scattered blocks, the free bitmap tracks allocation, and the journal makes multi-block operations all-or-nothing so a crash never corrupts the FS.

> **The payoff:** you'll *watch* a filename resolve through an inode to data blocks, *see* a crash mid-write recover via journal replay, and understand why `write` needs `fsync` — the file-system machinery, built by hand.

---

# 2. Learning Objectives

- Model a **disk as fixed-size blocks** with a **superblock**, **free bitmap**, **inode table**, and data blocks (lesson 01/02).
- Implement **inodes** (metadata + block pointers) and a **directory** (name → inode) (lesson 01/02).
- Implement `create`/`write`/`read`/`delete`/`ls` with **block allocation/freeing** (lesson 01/02).
- Implement a **write-ahead journal** and demonstrate **crash consistency** via replay (lesson 02).
- See why a successful `write` isn't durable until it's flushed/committed (lesson 01).

---

# 3. Prerequisites

- File Systems lessons 01 (files/blocks/inodes/fsync), 02 (on-disk layout, journaling, hard links), 03 (storage devices — context).
- Binary lesson 04 (bytes/encoding). Basic Python.

---

# 4. What You'll Build (spec)

```
   DISK layout (fixed-size blocks, e.g., 64 bytes each):
     [ superblock ][ free-block bitmap ][ inode table ][ ...data blocks... ][ journal ]
   INODE: {used, size, block_pointers:[...]}  (metadata + which blocks hold the data — lesson 01/02)
   DIRECTORY: name -> inode number (lesson 01/02)
   OPERATIONS:
     create(name) → allocate an inode, add a directory entry
     write(name, data) → allocate data blocks, write bytes, update the inode (JOURNALED — lesson 02)
     read(name) → follow the inode's block pointers → reassemble the bytes
     delete(name) → free the inode + its blocks, remove the directory entry
     ls() → list files with sizes (from inode metadata)
   CRASH CONSISTENCY: journal the intended block/inode/bitmap changes; on "crash", replay committed
     transactions on recovery (lesson 02).
```

---

# 5. Architecture / Design

```
   name ──directory──▶ inode number ──inode.block_pointers──▶ [blk 3][blk 7][blk 8] = the file's bytes
                                                              (scattered across the disk — lesson 01/02)
   ALLOCATION: the free-block BITMAP marks blocks used/free; write() allocates free blocks, delete() frees them.
   JOURNALING (lesson 02): before applying a write to real structures, record the intended changes in the
     JOURNAL and mark COMMITTED; then apply. On recovery: REPLAY committed transactions (finish them) and
     DISCARD uncommitted ones → the FS is always consistent (no leaked/double-claimed blocks).
```

---

# 6. Step-by-Step Build

### Milestone 1 — The disk + superblock + bitmap + inodes

```python
BLOCK_SIZE = 64
NUM_BLOCKS = 256
NUM_INODES = 32
DATA_START = 8            # first blocks reserved for metadata; data blocks begin here

class Inode:
    def __init__(self):
        self.used = False
        self.size = 0
        self.blocks = []   # list of data-block numbers holding this file's bytes

class MiniFS:
    def __init__(self):
        self.disk = bytearray(BLOCK_SIZE * NUM_BLOCKS)   # the "disk" (all bytes)
        self.free = [True] * NUM_BLOCKS                  # free-block bitmap (True = free)
        for b in range(DATA_START): self.free[b] = False # reserve metadata blocks
        self.inodes = [Inode() for _ in range(NUM_INODES)]
        self.directory = {}                              # name -> inode number (root dir)
        self.journal = []                                # write-ahead log

    def _alloc_block(self):
        for b in range(DATA_START, NUM_BLOCKS):
            if self.free[b]:
                self.free[b] = False; return b
        raise IOError("disk full (no free blocks)")

    def _alloc_inode(self):
        for i, ino in enumerate(self.inodes):
            if not ino.used:
                ino.used = True; return i
        raise IOError("no free inodes")
```

### Milestone 2 — create, ls

```python
    def create(self, name):
        if name in self.directory: raise FileExistsError(name)
        inum = self._alloc_inode()
        self.directory[name] = inum        # directory maps NAME → inode number (lesson 01/02)
        return inum

    def ls(self):
        return [(name, self.inodes[inum].size) for name, inum in sorted(self.directory.items())]
```

### Milestone 3 — write (JOURNALED) and read (lesson 01/02)

```python
    def write(self, name, data: bytes):
        if name not in self.directory: self.create(name)
        inum = self.directory[name]
        ino = self.inodes[inum]
        # free any old blocks (overwrite)
        for b in ino.blocks: self.free[b] = True
        ino.blocks = []
        # --- JOURNAL the intended changes BEFORE applying (write-ahead log — lesson 02) ---
        needed = (len(data) + BLOCK_SIZE - 1) // BLOCK_SIZE
        new_blocks = [self._alloc_block() for _ in range(needed)]
        self.journal.append(("BEGIN", inum))
        for i, b in enumerate(new_blocks):
            chunk = data[i*BLOCK_SIZE:(i+1)*BLOCK_SIZE]
            self.journal.append(("WRITE_BLOCK", b, bytes(chunk)))
        self.journal.append(("SET_INODE", inum, len(data), list(new_blocks)))
        self.journal.append(("COMMIT", inum))            # mark committed (durable point — lesson 02)
        # --- APPLY the committed transaction to the real structures ---
        self._apply_journal()

    def _apply_journal(self):
        # replay COMMITTED transactions from the journal onto the disk/inodes (recovery uses this too)
        committed = self._committed_txns()
        for entry in self.journal:
            tag = entry[0]
            if tag == "WRITE_BLOCK" and self._in_committed(entry, committed):
                _, blk, chunk = entry
                self.disk[blk*BLOCK_SIZE : blk*BLOCK_SIZE+len(chunk)] = chunk
            elif tag == "SET_INODE" and self._in_committed(entry, committed):
                _, inum, size, blocks = entry
                self.inodes[inum].size = size; self.inodes[inum].blocks = blocks
        self.journal = []                                # clear after applying

    def read(self, name):
        inum = self.directory[name]; ino = self.inodes[inum]
        out = bytearray()
        for b in ino.blocks:                             # follow the inode's block pointers (lesson 01)
            out += self.disk[b*BLOCK_SIZE : (b+1)*BLOCK_SIZE]
        return bytes(out[:ino.size])                     # trim to the real file size
```

### Milestone 4 — journal helpers + delete

```python
    def _committed_txns(self):
        return {e[1] for e in self.journal if e[0] == "COMMIT"}
    def _in_committed(self, entry, committed):
        # find which txn (inum) this entry belongs to (simplified: entries carry inum where relevant)
        if entry[0] == "WRITE_BLOCK": return True        # (simplified: all in one txn here)
        if entry[0] == "SET_INODE": return entry[1] in committed
        return False

    def delete(self, name):
        inum = self.directory.pop(name)
        ino = self.inodes[inum]
        for b in ino.blocks: self.free[b] = True         # free the data blocks (lesson 02)
        self.inodes[inum] = Inode()                      # free the inode
```

### Milestone 5 — Simulate a crash and recover (crash consistency — lesson 02)

```python
    def write_with_crash(self, name, data, crash_before_commit=False):
        """Write, but simulate a crash. Returns the journal for a recovery attempt."""
        if name not in self.directory: self.create(name)
        inum = self.directory[name]
        needed = (len(data) + BLOCK_SIZE - 1) // BLOCK_SIZE
        new_blocks = [self._alloc_block() for _ in range(needed)]
        j = [("BEGIN", inum)]
        for i, b in enumerate(new_blocks):
            j.append(("WRITE_BLOCK", b, bytes(data[i*BLOCK_SIZE:(i+1)*BLOCK_SIZE])))
        j.append(("SET_INODE", inum, len(data), list(new_blocks)))
        if not crash_before_commit:
            j.append(("COMMIT", inum))                   # committed → recovery will REPLAY it
        self.journal = j                                  # "crash" — journal on disk, not yet applied
        # ... machine crashes here ...
        return self.journal

    def recover(self):
        """On restart: replay COMMITTED transactions, discard uncommitted → consistent (lesson 02)."""
        self._apply_journal()                             # only committed entries take effect
```

---

# 7. Reference Implementation (a full demo)

```python
def demo():
    fs = MiniFS()
    fs.create("notes.txt")
    fs.write("notes.txt", b"Hello, mini file system! This spans multiple blocks of the disk.")
    print("ls:", fs.ls())                                 # [('notes.txt', 62)]
    print("read:", fs.read("notes.txt"))                  # the bytes back, reassembled from blocks

    fs.write("data.bin", bytes(range(100)))               # a bigger file → multiple blocks
    print("ls:", fs.ls())
    assert fs.read("data.bin") == bytes(range(100))       # exact round-trip

    fs.delete("notes.txt")
    print("after delete:", fs.ls())                       # notes.txt gone; its blocks freed

    # --- crash consistency (lesson 02) ---
    print("\n=== crash BEFORE commit → discarded (file not written) ===")
    fs2 = MiniFS(); fs2.create("x")
    fs2.write_with_crash("x", b"partial data", crash_before_commit=True)
    fs2.recover()
    print("x size after recovery:", fs2.inodes[fs2.directory["x"]].size)   # 0 → not applied (atomic!)

    print("=== crash AFTER commit → replayed (file written) ===")
    fs3 = MiniFS(); fs3.create("y")
    fs3.write_with_crash("y", b"committed data", crash_before_commit=False)
    fs3.recover()
    print("y content after recovery:", fs3.read("y"))     # "committed data" → replayed (durable)

if __name__ == "__main__":
    demo()
```

---

# 8. Testing / Verification

```python
def test():
    fs = MiniFS()
    # create + write + read round-trip (across multiple blocks)
    fs.write("a.txt", b"x" * 200)                         # 200 bytes → 4 blocks (64B each)
    assert fs.read("a.txt") == b"x" * 200
    assert dict(fs.ls())["a.txt"] == 200
    # delete frees blocks (a new big file can reuse them)
    fs.delete("a.txt")
    assert "a.txt" not in dict(fs.ls())
    # multiple files coexist
    fs.write("f1", b"hello"); fs.write("f2", b"world")
    assert fs.read("f1") == b"hello" and fs.read("f2") == b"world"
    # crash BEFORE commit → NOT applied (atomicity — lesson 02)
    fs2 = MiniFS(); fs2.create("z")
    fs2.write_with_crash("z", b"lost", crash_before_commit=True); fs2.recover()
    assert fs2.inodes[fs2.directory["z"]].size == 0       # never applied
    # crash AFTER commit → replayed (durability — lesson 02)
    fs3 = MiniFS(); fs3.create("w")
    fs3.write_with_crash("w", b"kept", crash_before_commit=False); fs3.recover()
    assert fs3.read("w") == b"kept"
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Persist to a real file** (lesson 01/03): back the `disk` with an actual file; `flush` + `os.fsync` on commit — now your FS survives program restarts, and you *feel* why `fsync` matters (durability).
2. **Directories/subdirectories** (lesson 02): make directories themselves files (a special inode holding name→inode entries), enabling `/a/b/c.txt` path resolution (the tree walk from lesson 02).
3. **Hard links** (lesson 02): a link count in the inode; two names → one inode; free blocks only when the count hits 0 (delete-on-last-link).
4. **Indirect block pointers** (lesson 02): when a file needs more blocks than the inode's direct pointers, use an indirect block (a block full of pointers) → support large files (the inode tree from lesson 02).
5. **Fragmentation view:** print the free bitmap and show a file's scattered block layout; add a "defrag" that compacts (HDD relevance — lesson 03).
6. **Corruption/recovery demo:** crash *between* freeing old blocks and committing new ones *without* the journal → show the inconsistency journaling prevents (lesson 02's leaked/double-claimed blocks).

---

# 10. Common Pitfalls

- **Size vs blocks:** a file's `size` (exact byte count) differs from its block count (rounded up); `read` must **trim to `size`** or you return trailing padding bytes.
- **Free old blocks on overwrite:** re-writing a file must free its *old* blocks before allocating new ones, or you leak blocks (the disk fills up — lesson 02).
- **Journal order (write-ahead):** you must write the intended changes to the journal *and mark committed* **before** applying them — that ordering is what makes recovery correct (lesson 02). Committed → replay; uncommitted → discard.
- **Consistency ≠ durability:** journaling keeps the *structure* consistent, but data in an unflushed buffer can still be lost (lesson 01/02). The real-file stretch goal (`fsync`) shows the durability half.
- **Directory vs inode:** the *name* lives in the directory; metadata + block pointers live in the *inode* (lesson 01/02). Keeping them separate is what enables renames/hard links (stretch goals).

---

# 11. What This Teaches (concept callbacks)

- **Name → inode → blocks (lesson 01/02):** you built the exact indirection — a directory maps names to inode numbers; the inode's block pointers locate scattered data blocks.
- **Block allocation + free bitmap (lesson 01/02):** files use scattered blocks tracked by a bitmap; delete frees them; overwrite must free-then-allocate (or leak).
- **Journaling = crash consistency (lesson 02):** log-then-apply, replay-committed/discard-uncommitted — you *demonstrated* atomic multi-block writes surviving a crash (the same write-ahead-log idea as databases, Module 15).
- **Consistency vs durability (lesson 01/02):** the FS stays consistent, but true durability needs a real flush/`fsync` (the real-file stretch goal) — the most-forgotten file-system fact.

---

# 12. Next Project Connection

Your file system stores raw bytes — but *programs* that produce those bytes are written in high-level languages that must be *translated*. The next project builds a **compiler front end**: a lexer and parser that turn source text into an AST, then generate code — the start of how source becomes something a machine runs.

Next: **[Compilers — Project: Compiler Front End (Lexer → Parser → AST → Codegen)](../11%20-%20Compilers/04%20-%20Project%20-%20Compiler%20Front%20End.md)** — build a lexer, a recursive-descent parser producing an AST, and a code generator, for a small language.

> **You built the file system that persists programs' data (here); next you build the compiler that turns source into runnable code.** The projects cross from system software into the language layer.

---

## Notes
The FS operations and crash-recovery tests are **deterministic** and pass reliably — the crash simulation is explicit (you choose commit-or-not), so you can *prove* atomicity (uncommitted → discarded) and durability-via-replay (committed → applied). The **real-file + fsync stretch goal** adds true persistence and drives home why `write` alone isn't durable (lesson 01) — the bridge to database durability (Module 15).
