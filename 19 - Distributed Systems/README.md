# Distributed Systems (Module 19)

When many machines must agree despite unreliable networks, independent failures, and no shared clock. The deepest theory in software.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Distributed Systems](./01%20-%20Distributed%20Systems.md) | The 8 fallacies, CAP theorem & PACELC, consistency models (strong/eventual/causal), replication & quorums, consensus (Raft), idempotency (why "exactly-once" is a myth), 2PC vs sagas, split-brain, and logical clocks |
| 02 | [CAP & Consistency Models](./02%20-%20CAP%20and%20Consistency%20Models.md) | Why the CAP tradeoff is unavoidable, "pick 2 of 3" debunked, PACELC, the full consistency spectrum, replication lag, quorum tuning, and conflict resolution (LWW/version vectors/CRDTs) |
| 03 | [Consensus & Raft](./03%20-%20Consensus%20and%20Raft.md) | The consensus problem, Raft leader election & log replication step by step, why majority quorums prevent split-brain & preserve committed entries, odd cluster sizes, and where consensus is used vs avoided |
| 04 | 🛠️ [Project — Replicated Key-Value Store (Raft-lite)](./04%20-%20Project%20-%20Replicated%20KV%20Store.md) | **Build it:** quorum reads/writes (W+R>N), a network partition + the CAP choice (CP refuse vs AP diverge), majority leader election (no split-brain), and idempotent writes |

## Where this sits in the roadmap

```
   System Design (done)
   →  MODULE 19: Distributed Systems   ← you are here
      MODULE 20: Security ...
```

> **The one idea to carry forward:** *Assume the network fails and nodes die.* CAP forces a Consistency-or-Availability choice during partitions; **exactly-once is achieved via idempotency, not delivery guarantees**; consensus (majority quorum) is the backbone of coordination and prevents split-brain.
