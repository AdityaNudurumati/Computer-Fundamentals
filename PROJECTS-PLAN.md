# Hands-On Projects Plan — One Capstone Build Per Module

> Each module gets a **project lesson** (numbered after its existing lessons — `04` for most, `08` for Binary) that turns the module's exercises into a **substantial, runnable build**. Learning by doing: you *build the thing* the module explains.
>
> Built in roadmap order, a batch per session. ✅ = written, ⚪ = planned.

| Module | Project (what you build) | File | Status |
|--------|--------------------------|------|--------|
| **1. Computer Fundamentals** | A stored-program machine simulator (fetch-decode-execute) | `04` | ✅ |
| **2. Understanding Binary** | A complete number-systems & bitwise toolkit | `08` | ✅ |
| **4. Digital Logic** | A logic simulator: gates → adder → ALU → flip-flop/register | `04` | ✅ |
| **5. Computer Architecture** | An assembler + VM for a small custom ISA | `04` | ✅ |
| **6. CPU Internals** | A pipeline + branch-predictor + cache-effect benchmark | `04` | ✅ |
| **7. Memory Hierarchy** | A cache simulator + virtual-memory/page-table + TLB | `04` | ✅ |
| **8. Operating Systems** | A CPU scheduler simulator (FCFS/RR/priority/MLFQ) | `04` | ✅ |
| **9. Processes & Threads** | Thread-safe producer/consumer, deadlock demo, async scraper | `04` | ✅ |
| **10. File Systems** | A mini file system (inodes, blocks, journaling) | `04` | ✅ |
| **11. Compilers** | A compiler front end: lexer → parser → AST → codegen | `04` | ✅ |
| **12. Interpreters** | A bytecode VM + garbage collector | `04` | ✅ |
| **13. Programming Languages** | A small interpreted language (types, value/ref semantics) | `04` | ✅ |
| **14. Networking** | A TCP server/client + minimal HTTP server + DNS lookup | `04` | ✅ |
| **15. Databases** | A mini database: B-tree index + WAL transactions | `04` | ✅ |
| **16. Algorithms** | An algorithm benchmark/visualizer suite (DP, graph, sort) | `04` | ✅ |
| **17. Data Structures** | A data-structure library (hash map, AVL, heap, trie, LRU) | `04` | ✅ |
| **18. System Design** | A scalable-service simulation (LB + cache + workers) | `04` | ✅ |
| **19. Distributed Systems** | A Raft-lite replicated key-value store with quorum | `04` | ✅ |
| **20. Security** | A secure auth system + a vulnerability lab (fix SQLi/XSS) | `04` | ✅ |
| **21. Cloud Fundamentals** | Containerize + k8s manifests + CI/CD pipeline + IaC | `04` | ✅ |

> 🎉🎉🎉 **ALL 21 PROJECTS COMPLETE.** Every module now has a runnable hands-on capstone. The projects chain into one story — the compiler (M11) emits bytecode the VM (M12) runs; the assembler (M5) targets a CPU built from the logic simulator (M4); the database (M15) uses the B-tree (M17) + WAL (M10); the scalable service (M18) uses the LRU cache (M17) + queues (M9); and M21 deploys it all. Transistor → cloud, built by hand.

## Project lesson structure (each file)
1. Project Overview & why it cements the module → 2. Learning Objectives → 3. Prerequisites → 4. What You'll Build (spec) → 5. Architecture/Design → 6. Step-by-Step Build (milestones + code) → 7. Reference Implementation → 8. Testing/Verification → 9. Stretch Goals → 10. Common Pitfalls → 11. What This Teaches (concept callbacks) → 12. Next Project Connection

## How to use this
- Each project is **self-contained and runnable** (mostly Python; module 21 uses Docker/k8s/CI configs).
- Do the project *after* the module's lessons; it makes the concepts concrete.
- Ask **"continue"** to build the next module's project; this table + folder READMEs update as each is finished.
