# Distributed Systems — When Many Machines Must Agree

> **Module 19 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [System Design](../18%20-%20System%20Design/) (replicas, sharding), [Networking](../14%20-%20Networking/) (unreliable networks), [Databases](../15%20-%20Databases/) (ACID, transactions), [Processes and Threads](../09%20-%20Processes%20and%20Threads/) (concurrency). This is the deepest theory in software — what separates senior engineers.

---

# 1. Definition

### What is a distributed system?

A **distributed system** is a collection of independent computers that appear to users as a single coherent system, cooperating over a network to achieve a common goal.

> **New word — "node":** one machine (or process) participating in the distributed system. Nodes communicate only by **passing messages** over the network — they share **no memory** and **no clock**.

The defining challenge: the network is **unreliable** (messages can be lost, delayed, duplicated, reordered), nodes **fail independently** (one crashes while others run), and there's **no global clock** (nodes can't agree on "now"). Getting many such machines to agree on data is genuinely hard.

### Why do distributed systems exist? Why not one big machine?

Because a single machine can't:
1. **Scale beyond its limits** — no machine has enough CPU/RAM/disk for Google-scale data (horizontal scaling, Module 18).
2. **Survive failure** — one machine is a single point of failure; distribution provides **fault tolerance** via redundancy.
3. **Serve users globally with low latency** — you need servers near users worldwide (Module 14).

So we distribute. But distribution introduces coordination problems that don't exist on one machine — this module is about those problems and their solutions.

> **Why a Software Engineer needs this:** every large system (cloud services, databases, microservices, blockchains) is distributed. The concepts here — CAP, consistency, consensus, idempotency — explain why "exactly-once delivery" is a myth, why distributed data can be temporarily inconsistent, and how to build systems that stay correct despite partial failure. It's heavily tested for senior roles.

---

# 2. Real-world Analogy

### The "group planning a party by text message" analogy

Five friends plan a party, coordinating **only by text** (no calls, messages can be delayed/lost):

- **No shared memory:** each friend knows only what they've been told; there's no single whiteboard everyone sees instantly.
- **No global clock:** "let's meet at the usual time" is ambiguous — whose clock? Messages arrive out of order.
- **Network partition:** two friends lose signal and can't reach the group. Do the other three decide *without* them (stay available, risk conflict) or **wait** until everyone's reachable (stay consistent, but stuck)? **This is the CAP dilemma.**
- **Consensus:** to agree on the venue despite delays and dropouts, they need a protocol — e.g., pick a leader who proposes, others confirm a majority (**quorum**), and that decision sticks. That's essentially **Raft/Paxos**.
- **Idempotency:** if a friend re-sends "book table for 8" because they weren't sure it went through, the restaurant must not book *two* tables. The operation must be safe to repeat.

This captures the whole module: **agreeing is hard when you can't see everything, trust the network, or share a clock.**

---

# 3. Internal Working

### The 8 fallacies of distributed computing (what naive code assumes wrongly)

Engineers repeatedly build broken systems by *assuming*:
```
   1. The network is reliable.        (it drops/delays messages)
   2. Latency is zero.                (round trips cost real time — Module 14)
   3. Bandwidth is infinite.
   4. The network is secure.          (Module 20)
   5. Topology doesn't change.        (nodes come and go)
   6. There is one administrator.
   7. Transport cost is zero.
   8. The network is homogeneous.
   → Robust distributed code assumes the OPPOSITE of every one of these.
```

### The CAP theorem (the central tradeoff)

> **CAP theorem:** in the presence of a network **P**artition, a distributed system can guarantee **at most one** of **C**onsistency or **A**vailability — not both.
```
   C (Consistency):  every read sees the latest write (all nodes agree).
   A (Availability): every request gets a (non-error) response.
   P (Partition tolerance): the system keeps working despite dropped messages
                            between nodes. ← NOT optional in the real world.
```
Since network partitions *will* happen, you must choose **CP or AP** when one occurs:
```
   CP (choose Consistency): during a partition, REFUSE requests that can't be made
        consistent (return errors / wait). Example: a bank ledger, etcd, ZooKeeper.
   AP (choose Availability): keep answering, accept that nodes may temporarily
        disagree (reconcile later). Example: a shopping cart, DNS, Cassandra.
```
> **Extension — PACELC:** even when there's no partition (**E**lse), you trade **L**atency vs **C**onsistency. Waiting for all nodes to agree is slower; answering from one node is faster but may be stale.

### Consistency models (the spectrum)

"Consistency" isn't binary — it's a spectrum from strict to loose:
```
   STRONG consistency:  every read returns the most recent write. Simple to reason
        about, but slow (must coordinate across nodes) and less available (CP).
   EVENTUAL consistency: if writes stop, all replicas EVENTUALLY converge to the same
        value. Fast and available (AP), but a read may return stale data briefly.
   CAUSAL consistency:  operations that are causally related are seen in order by all
        (a middle ground).
   → Choose based on the app: bank balance needs strong; a "like" count can be eventual.
```

### Replication and quorums

To survive failures, data is **replicated** across nodes. How do you keep replicas in sync?
```
   LEADER-FOLLOWER (primary-replica): one leader accepts writes, replicates to followers.
        Reads can be served by followers (may be slightly stale — Module 15 read replicas).
   QUORUM (used by Dynamo/Cassandra): with N replicas, require W to acknowledge a write
        and R to answer a read. If W + R > N, reads and writes overlap on ≥1 node →
        you can guarantee reading the latest write. Tune W/R for consistency vs speed.
```

### Consensus — how nodes agree despite failures

> **New word — "consensus":** getting multiple nodes to **agree on a single value** (e.g., "who is the leader?", "what's the next log entry?") even when some nodes fail or messages are lost. Algorithms: **Paxos** (foundational, hard to understand) and **Raft** (designed to be understandable).
```
   Raft in a nutshell:
   1. Nodes elect a LEADER (by majority vote — a quorum).
   2. The leader accepts writes, appends them to a replicated LOG, and replicates
      to followers. A write COMMITS once a MAJORITY have stored it.
   3. If the leader crashes, a new election picks a new leader (that has the latest log).
   → Requires a MAJORITY alive (e.g., 3 of 5). This tolerates a minority failing.
```
> Consensus underlies leader election, distributed locks, and strongly-consistent databases (etcd, ZooKeeper, Spanner). It's the backbone of reliable coordination.

### Time and ordering (no global clock)

Because clocks drift and messages delay, nodes can't agree on real-time order. Solutions:
```
   LOGICAL CLOCKS (Lamport): a counter that captures "happened-before" ordering
        without real time.
   VECTOR CLOCKS: track causality across nodes (detect concurrent vs ordered events).
   → Never rely on wall-clock timestamps to order events across machines.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Why partial failure is the core difficulty

On one machine, a component either works or the whole thing crashes. In a distributed system, **one node can fail while others keep running** — and worse, you often **can't tell** if a node crashed or is just slow/unreachable (the network hides the difference). Designing for this ambiguity is the essence of distributed systems.

### Step 2 — Applying CAP to a real decision

```
   Scenario: two datacenters, network link between them drops (partition).
   BANK BALANCE (choose CP): refuse writes that can't be confirmed across both →
        never show wrong balance, even if temporarily unavailable.
   SHOPPING CART (choose AP): let users keep adding items on each side → merge later
        (maybe an item appears twice → reconcile). Availability > perfect consistency.
```

### Step 3 — Idempotency (the practical must-have)

> **New word — "idempotent":** an operation that has the **same effect whether applied once or many times**. `set balance = 100` is idempotent; `add 100 to balance` is NOT.
Because the network may cause **retries** and **duplicates** (Module 14), operations must be idempotent to stay correct:
```
   Non-idempotent: "charge $50"  → a retry double-charges! ❌
   Idempotent:     "charge $50 for order #123 (idempotency key)" → the server records
        the key; a duplicate request with the same key is ignored. ✅
```
> **This is why "exactly-once delivery" is essentially a myth.** Networks give you "at-least-once" (may duplicate) or "at-most-once" (may lose). You achieve *effectively*-once by making operations **idempotent** + deduplicating with keys.

### Step 4 — Distributed transactions (and why they're hard)

A transaction spanning multiple services/DBs (Module 15's ACID across machines):
```
   TWO-PHASE COMMIT (2PC): a coordinator asks all participants "can you commit?"
        (prepare), then "commit!" if all say yes. Problem: if the coordinator crashes
        mid-way, participants are stuck holding locks (blocking). Fragile at scale.
   SAGA pattern: break the transaction into local steps, each with a COMPENSATING
        action to undo it. If step 3 fails, run compensations for steps 1–2.
        Preferred in microservices (Module 18) — no global lock, eventual consistency.
```

### Step 5 — Failure detection and recovery

```
   HEARTBEATS: nodes periodically ping each other; a missed heartbeat suggests failure
        (but could be a slow network — the ambiguity of Step 1).
   TIMEOUTS: bound how long to wait (too short → false failures; too long → slow recovery).
   LEADER ELECTION: when the leader is presumed dead, elect a new one (consensus, Raft).
   SPLIT-BRAIN: a partition makes BOTH sides think they're the leader → data corruption.
        Prevented by requiring a MAJORITY quorum (only one side can have the majority).
```

### Step 6 — Distributed system patterns you'll use

```
   Sharding/partitioning: split data by key across nodes (Module 18) — scale writes/storage.
   Replication: copies for fault tolerance + read scaling.
   Consistent hashing: distribute keys to nodes so adding/removing a node moves minimal data.
   Event-driven / message logs (Kafka): durable, ordered event streams for decoupling.
   Eventual-consistency-friendly data (CRDTs): structures that merge without conflict.
```

---

# 5. Visual Diagrams

### CAP during a partition

```
   Normal:   [Node A] ←──sync──→ [Node B]   both consistent + available

   PARTITION (link down):  [Node A]  ✂  [Node B]
        CP choice: A and B REFUSE conflicting writes → consistent but some unavailability
        AP choice: A and B keep serving independently → available but may diverge (reconcile later)
   You must pick one behavior; you cannot have both during the partition.
```

### Raft leader + replicated log

```
   [Leader] ──append entry──▶ [Follower 1]  ✔ stored
        │  ──append entry──▶ [Follower 2]  ✔ stored
        │                     [Follower 3]  (slow/down)
   Entry COMMITS once a MAJORITY (3 of 5 incl. leader) have it. Leader dies → re-elect.
```

### Idempotency with keys

```
   Client: POST /charge {order:123, key:"abc"}  ──▶ Server: records key "abc", charges once
   (retry) POST /charge {order:123, key:"abc"}  ──▶ Server: sees "abc" already done → no-op
   → duplicate network delivery does NOT double-charge.
```

---

# 6. Examples

**Real-world CAP:** Your bank app sometimes says "try again later" during issues (CP — it won't risk a wrong balance). Amazon's cart historically stayed available during failures, occasionally resurrecting a deleted item (AP — availability chosen, reconcile later).

**Consensus in practice:** Kubernetes, etcd, and ZooKeeper use Raft/Paxos to agree on cluster state; a distributed lock or leader is elected by majority so there's never two leaders.

**Idempotency:** Stripe requires an "idempotency key" on payment requests so a retried request (network hiccup) never charges the customer twice — a direct application of Step 3.

**Split-brain avoided:** a 5-node database cluster partitioned 3-vs-2 → only the 3-node side has a majority and keeps accepting writes; the 2-node side steps down → no divergence.

---

# 7. Programming Connection

### Idempotency key (make retries safe)
```python
processed = set()   # in reality a durable store (DB/Redis), shared across servers
def charge(order_id, amount, idem_key):
    if idem_key in processed:           # duplicate request (retry) → ignore
        return "already processed"
    do_charge(order_id, amount)         # the real, non-idempotent action
    processed.add(idem_key)
    return "charged"
```

### Retries with backoff + jitter (assume the network fails — Module 14)
```python
import time, random
def call_with_retry(fn, retries=5):
    for i in range(retries):
        try:
            return fn()
        except Exception:
            time.sleep((2 ** i) + random.random())  # exponential backoff + jitter
    raise RuntimeError("gave up after retries")
```

### Quorum read/write concept
```python
# With N=3 replicas, require W=2 acks on write and R=2 on read → W+R>N → strong-ish read
def write_quorum(replicas, key, value, W=2):
    acks = sum(r.store(key, value) for r in replicas)   # simplified
    if acks < W: raise RuntimeError("write failed to reach quorum")
```

### The reality across languages/tools
```
   You rarely implement Raft yourself — you USE distributed systems:
   - Databases: Cassandra (AP), Spanner/CockroachDB (CP), PostgreSQL replication
   - Coordination: etcd, ZooKeeper, Consul (consensus-backed)
   - Messaging: Kafka (replicated, ordered logs)
   Your job: understand their guarantees (consistency model, failure behavior) and
   write idempotent, retry-safe, partition-aware client code.
```

> **Unifying idea:** distributed systems build on unreliable networking (Module 14), extend database consistency (Module 15) across machines, and apply concurrency reasoning (Module 9) where the "shared state" is now spread over a network with no locks or clock.

---

# 8. Conceptual Representation

State across replicas during and after a partition (eventual consistency):
```
   Before:   A: x=5    B: x=5    C: x=5     (all agree)
   Partition + writes:  A: x=8         (A,B side)      C: x=9   (C isolated)
                        B: x=8
   Heals + reconciles:  A: x=?    B: x=?    C: x=?
        → conflict! resolve by rule: last-writer-wins (by version/vector clock),
          or merge (CRDT), or app-specific logic. Then all converge → eventual consistency.
```
> There is no shared memory here (contrast Module 9's threads) — only messages and per-node copies that must be reconciled. That's the fundamental difference from single-machine concurrency.

---

# 9. Common Misconceptions

**❌ "The network is reliable enough to ignore failures."**
✅ The #1 fallacy. Messages drop, delay, duplicate, reorder. Assume failure everywhere (timeouts, retries, idempotency).

**❌ "CAP means pick 2 of 3 permanently."**
✅ Partition tolerance isn't optional in real networks — so during a partition you choose **C or A**. When there's no partition, you can have both (but still trade latency vs consistency — PACELC).

**❌ "Exactly-once delivery is achievable."**
✅ Networks give at-least-once or at-most-once. You get *effectively* once by making operations **idempotent** + deduplicating — not by magic delivery guarantees.

**❌ "Timestamps order events across machines."**
✅ Clocks drift and messages delay; wall-clock ordering across nodes is unreliable. Use logical/vector clocks or consensus for ordering.

**❌ "Strong consistency is always best."**
✅ It's slower and less available (CP). Many systems correctly choose **eventual consistency** (AP) for scale/availability — a "like" count needn't be instantly globally exact.

**❌ "Two-phase commit solves distributed transactions cleanly."**
✅ 2PC blocks if the coordinator fails (holding locks) and scales poorly. Sagas (compensating actions) are usually preferred in large systems.

**❌ "More nodes always means more reliable/faster."**
✅ More nodes add coordination overhead and more failure points. Consensus needs a **majority** alive; beyond a point, adding nodes slows agreement.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a distributed system and why use one?
2. What are the challenges that don't exist on a single machine?
3. What does the CAP theorem state?

**Intermediate**
4. Strong vs eventual consistency — define and give a use case for each.
5. What is idempotency and why does it matter in distributed systems?
6. Why is "exactly-once delivery" considered impossible/misleading?

**Advanced**
7. Explain how a consensus algorithm like Raft works (leader, log, majority).
8. What is a network partition and split-brain? How do quorums prevent split-brain?
9. Two-phase commit vs saga — tradeoffs.
10. Why can't you rely on wall-clock timestamps to order events? (Logical/vector clocks.)
11. Explain quorum reads/writes (W + R > N).

---

# 11. Practice Questions

**Conceptual**
1. Explain, with the party analogy, why you must choose C or A during a partition.
2. Why is partial failure the defining difficulty of distributed systems?

**Reasoning**
3. Classify as CP or AP: (a) bank ledger, (b) social media likes, (c) DNS, (d) inventory for a flash sale.
4. A payment API might receive duplicate requests due to retries. How do you prevent double-charging?

**Design**
5. You have 5 replicas. Choose W and R for strong reads and justify with W+R>N.
6. A microservice transaction spans 3 services; one step fails. Which pattern handles rollback and how?

**Prediction**
7. A 5-node cluster splits 3-vs-2. Which side keeps accepting writes and why?

**Tradeoff**
8. Give one cost of choosing strong consistency and one cost of choosing eventual consistency.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write out the 8 fallacies and, for each, what a robust design does instead.
2. Draw the CAP decision for a partitioned 2-datacenter bank vs shopping cart.
3. Sketch Raft: leader replicating a log entry to 4 followers; mark when it commits.
4. Rewrite "add $50 to balance" into an idempotent operation using a request key.

---

# 13. Programming Exercises (Python)

**1 — Idempotent operation with dedup store:**
```python
class PaymentService:
    def __init__(self): self.done = {}          # idem_key -> result (durable in reality)
    def charge(self, order, amount, key):
        if key in self.done: return self.done[key]   # duplicate → return prior result
        result = f"charged {amount} for {order}"
        self.done[key] = result
        return result
p = PaymentService()
print(p.charge("o1", 50, "k1"))
print(p.charge("o1", 50, "k1"))   # same key → NOT charged again
```

**2 — Retry with exponential backoff + jitter:**
```python
import random, time
def reliable_call(fn, attempts=5):
    for i in range(attempts):
        try: return fn()
        except Exception as e:
            wait = (2 ** i) + random.random()
            print(f"attempt {i} failed ({e}); retry in {wait:.1f}s")
            time.sleep(wait)
    raise RuntimeError("all attempts failed")
```

**3 — Simulate quorum write:**
```python
def quorum_write(n_replicas, acks_received, W):
    return "committed" if acks_received >= W else "failed (no quorum)"
print(quorum_write(3, 2, W=2))   # committed
print(quorum_write(3, 1, W=2))   # failed
```

**4 — Last-writer-wins reconciliation (eventual consistency):**
```python
def reconcile(replicas):   # replicas: list of (value, version)
    return max(replicas, key=lambda vv: vv[1])[0]   # highest version wins
print(reconcile([("x=8", 3), ("x=9", 4), ("x=5", 1)]))   # x=9
```

---

# 14. Debugging Exercises

**1 — Non-idempotent retry double-charges:**
```python
# ❌ client retries on timeout; server processes both → user charged twice
def charge(order, amt): do_charge(order, amt)
# ✅ require an idempotency key; ignore duplicates (Step 3)
```

**2 — Relying on wall-clock ordering:**
```python
# ❌ ordering events across servers by their local timestamps (clocks drift!)
events.sort(key=lambda e: e.local_timestamp)
# ✅ use logical/vector clocks or a single ordering authority (leader/log)
```

**3 — No majority → split-brain:**
```
# ❌ a 2-node cluster: on partition, BOTH nodes think they're leader → divergent writes
# ✅ use an ODD number (3/5) and require majority quorum so only one side proceeds
```

**4 — Treating a slow node as a dead node too eagerly:**
```python
# ❌ short timeout → healthy-but-slow node declared dead → needless failovers/instability
# ✅ tune timeouts; use heartbeats + hysteresis; remember you can't distinguish slow vs dead
```

---

# 15. Summary

- A **distributed system** is many independent nodes cooperating over a network to look like one system — enabling scale, fault tolerance, and low global latency beyond a single machine.
- The hard part is **partial failure** + an **unreliable network** + **no global clock**. The **8 fallacies** name the wrong assumptions to avoid.
- **CAP:** during a **partition**, choose **Consistency** or **Availability** (not both). **PACELC** adds the latency-vs-consistency trade even without partitions. Consistency is a **spectrum** (strong → causal → eventual).
- **Replication** (leader-follower, **quorums** with W+R>N) provides fault tolerance; **consensus** (Raft/Paxos) lets nodes agree via a **majority**, powering leader election and strongly-consistent stores.
- **Idempotency + dedup keys** make retries safe — the practical answer to why **exactly-once delivery is a myth**. **Distributed transactions** use **2PC** (blocking) or **sagas** (compensations, preferred).
- **Split-brain** is prevented by majority quorums; **ordering** uses logical/vector clocks, never wall clocks.

---

# 16. Key Takeaways

1. **Assume the network fails and nodes die** — design with timeouts, retries, idempotency, and majority quorums.
2. **CAP forces a C-or-A choice during partitions** — pick per use case (bank = CP, cart = AP); most scale systems accept eventual consistency.
3. **Exactly-once is achieved via idempotency, not delivery guarantees** — the single most practical distributed-systems lesson.
4. **Consensus (majority) is the backbone of coordination** — leader election, locks, and consistent data all rely on it; avoid split-brain with odd-sized quorums.
5. **You'll mostly *use* distributed systems** (Kafka, etcd, Cassandra, Spanner) — your job is understanding their guarantees and writing partition-aware, retry-safe clients.

---

# 17. Next Topic Connection

You can now build and scale systems across many machines. But every component — networks, servers, databases, user data — must be **secure**. A single vulnerability can compromise the entire distributed system you just designed (recall the "network is secure" fallacy).

Next: **Module 20 — Security** — the CIA triad, common vulnerabilities (OWASP Top 10, SQL injection, XSS), cryptography basics, authentication/authorization, and how the memory/CPU internals you learned (buffer overflows, Spectre) become attack surfaces. Security is cross-cutting — it touches every module.

> **The through-line:** system design → **the theory of distributed systems (here)** → securing all of it (Security) → running it in the cloud (Cloud). Two modules from completing the entire roadmap. 🔗

---

## Answers to Section 11
- **Q3:** (a) CP, (b) AP, (c) AP (DNS favors availability, caches, eventually consistent), (d) CP (flash-sale inventory must not oversell).
- **Q4:** Require an **idempotency key** per payment; record processed keys and treat duplicate requests as no-ops.
- **Q5:** With N=5, pick W=3 and R=3 (W+R=6>5) so read and write sets always overlap on ≥1 node → reads see the latest write.
- **Q6:** The **saga** pattern — run compensating actions to undo the completed steps 1–2 when step 3 fails.
- **Q7:** The **3-node side** — it holds the majority (quorum) of 5, so only it can commit writes; the 2-node side steps down, preventing split-brain.
- **Q8:** Strong: higher latency + lower availability (must coordinate). Eventual: reads may be stale/temporarily inconsistent.
