# File Systems (Module 10)

How data **survives** after a program exits and the power goes off. Completes the System Software layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [File Systems](./01%20-%20File%20Systems.md) | Files/directories/blocks, inodes & path resolution, the page cache & why `write()` isn't durable (`fsync`), journaling & crash recovery, HDD vs SSD internals, permissions, and RAID |
| 02 | [Inodes, Journaling & Crash Consistency](./02%20-%20Inodes%20Journaling%20and%20Crash%20Consistency.md) | On-disk layout (superblock/bitmaps/inode table/journal), inode direct/indirect pointers, the consistency problem, write-ahead journaling & recovery, hard links, COW, and the atomic-rename pattern |
| 03 | [Storage Devices & Durability](./03%20-%20Storage%20Devices%20and%20Durability.md) | HDD seeks vs SSD flash (erase-before-write), the FTL, wear leveling & garbage collection, write amplification & TRIM, the durability chain (why fsync must reach stable media), and RAID |
| 04 | 🛠️ [Project — Mini File System](./04%20-%20Project%20-%20Mini%20File%20System.md) | **Build it:** a file system in one "disk" — superblock, free bitmap, inodes, directory, create/write/read/delete, and a write-ahead journal with a crash-and-recover demo (atomicity + durability) |

## Where this sits in the roadmap

```
   Processes and Threads (done)
   →  MODULE 10: File Systems   ← you are here (completes System Software)
      MODULE 11: Compilers ...
```

> **The one idea to carry forward:** *`write()` is not durable — `fsync()` is.* Files are an abstraction over dumb blocks: directories map names → **inodes** → data blocks; journaling protects consistency across crashes; access patterns and durability guarantees are the root of real data-loss bugs.
