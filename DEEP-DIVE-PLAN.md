# Deep-Dive Expansion Plan — Extra Lessons Per Module

> Each module currently has **one broad lesson (01)**. This plan adds **focused deep-dive lessons (02, 03, …)** to each — the way [Understanding Binary](./02%20-%20Understanding%20Binary/) already has 7. Same strict 17-section teaching format, same "explain WHY + how the computer actually does it" style.
>
> Built in roadmap order, a batch per session. ✅ = written, ⚪ = planned.

| Module | Deep-dive lessons planned | Status |
|--------|---------------------------|--------|
| **1. Computer Fundamentals** | 02 Boot Process & Firmware in depth · 03 Inside the von Neumann machine (buses, clock, data flow) | ✅ |
| **2. Understanding Binary** | *(already 7 lessons — deepest module)* | ✅ |
| **4. Digital Logic** | 02 Building an ALU from gates · 03 Sequential circuits, clocks & state machines | ✅ |
| **5. Computer Architecture** | 02 Assembly language hands-on (a real ISA) · 03 The stack, calling conventions & function calls | ✅ |
| **6. CPU Internals** | 02 Pipelining & hazards deep dive · 03 Caches, prefetching & cache-aware code | ✅ |
| **7. Memory Hierarchy** | 02 Virtual memory, paging & the TLB in depth · 03 Cache design & performance engineering | ✅ |
| **8. Operating Systems** | 02 System calls & the kernel boundary · 03 CPU scheduling algorithms in depth | ✅ |
| **9. Processes & Threads** | 02 Synchronization primitives in depth · 03 Deadlock, async & the event loop | ✅ |
| **10. File Systems** | 02 Inodes, journaling & crash consistency · 03 Storage devices (HDD/SSD) & durability | ✅ |
| **11. Compilers** | 02 Lexing & parsing deep dive (build a parser) · 03 Optimization & code generation | ✅ |
| **12. Interpreters** | 02 Build a bytecode VM · 03 Garbage collection algorithms in depth | ✅ |
| **13. Programming Languages** | 02 Type systems in depth · 03 Memory models: manual vs GC vs ownership | ✅ |
| **14. Networking** | 02 TCP deep dive (handshake, flow/congestion) · 03 HTTP, DNS & TLS in depth | ✅ |
| **15. Databases** | 02 Indexing & B-trees deep dive · 03 Transactions, ACID, isolation & MVCC | ✅ |
| **16. Algorithms** | 02 Dynamic programming mastery · 03 Graph algorithms in depth | ✅ |
| **17. Data Structures** | 02 Hash tables in depth · 03 Trees, heaps & balancing | ✅ |
| **18. System Design** | 02 Caching & scaling patterns · 03 Case studies (URL shortener, feed, chat) | ✅ |
| **19. Distributed Systems** | 02 CAP & consistency models in depth · 03 Consensus (Raft) step by step | ✅ |
| **20. Security** | 02 Cryptography in depth · 03 Web vulnerabilities & secure coding | ✅ |
| **21. Cloud Fundamentals** | 02 Containers & Kubernetes in depth · 03 CI/CD, IaC & cloud-native operations | ✅ |

> 🎉🎉 **ALL DEEP-DIVES COMPLETE.** Every module now has its focused deep-dive lessons (Binary had 7 from the start; every other module gained 2–3). The library spans the transistor to planet-scale cloud operations — one connected, cross-referenced story.

## How to use this
- Each deep-dive assumes the module's lesson 01 and goes further into internals, with more worked examples and harder exercises.
- Ask to **"continue"** and the next module's deep-dives get written; the module folder README and this table are updated as each is finished.
