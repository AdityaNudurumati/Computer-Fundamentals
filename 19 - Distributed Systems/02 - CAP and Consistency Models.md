# CAP & Consistency Models in Depth — The Unavoidable Tradeoffs

> **Deep-dive 02 of Module 19 ([Distributed Systems](./01%20-%20Distributed%20Systems.md)).** Lesson 01 introduced CAP and consistency; here we go deep on *why* the tradeoff is unavoidable, the full consistency spectrum, and how real systems choose. Prerequisites: Module 19 lesson 01, Module 15 (replicas/transactions), Module 18 (scaling patterns), Module 14 (unreliable networks).

---

# 1. Definition

### What is the CAP theorem, and what are consistency models?

- **CAP theorem:** in a distributed system, when a **network partition** occurs (nodes can't all communicate), you can guarantee **at most one** of **Consistency** or **Availability** — not both.
- **Consistency models** are the *spectrum* of guarantees about what a read can return relative to recent writes — from **strong** (always the latest) to **eventual** (converges over time), with useful points in between.

> **Recall (lesson 01):** CAP forces a **C-or-A choice during partitions** (bank = CP, shopping cart = AP); consistency is a spectrum (strong/eventual/causal); the network is unreliable (the 8 fallacies). This lesson opens *why* and *how to choose*.

> **New words:**
> - **Partition (P):** a network failure splitting nodes into groups that can't communicate.
> - **Consistency (C, in CAP):** every read sees the most recent write (all nodes agree) — *linearizability*.
> - **Availability (A):** every request gets a non-error response (even if possibly stale).
> - **Replica:** a copy of the data on another node (Module 15) — the reason consistency is even a question.

### Why does CAP matter? Why is the tradeoff unavoidable?

The moment you **replicate** data across machines (for fault tolerance and scale — Modules 15, 18), the copies can disagree. And networks **will** partition (the "network is reliable" fallacy is false — lesson 01, Module 14). During a partition, a node that can't reach the others faces an impossible choice:
```
   A write arrives, but I can't confirm it with the other nodes (partition). Do I...
   • ACCEPT it and answer reads → stay AVAILABLE, but I might now DISAGREE with the other side (not Consistent).
   • REFUSE (error/wait) until I can confirm → stay CONSISTENT, but I'm not AVAILABLE.
   → You cannot have both during a partition. This is CAP — a fundamental limit, not a design flaw.
```

> **Why a Software Engineer needs this:** every distributed database, cache, and service makes a CAP choice — and picking wrong causes either wrong data (a bank showing wrong balances) or outages (a cart refusing to work). Understanding CAP, PACELC, and the consistency spectrum lets you choose the right database (Cassandra vs Spanner), reason about replication lag, and design correct systems (Modules 15, 18). It's core senior/distributed knowledge and a top interview topic.

---

# 2. Real-world Analogy

### The "two shop branches with a phone line" analogy

A store has two branches (nodes/replicas) that stay in sync by phone. A customer's account balance must be consistent across both. Now the **phone line goes down** (a partition):

- A customer walks into Branch A wanting to withdraw. Branch A **can't check with Branch B**. It must choose:
  - **Consistency (CP): refuse service** — "sorry, our systems are down; try later." No wrong balances, but the customer is turned away (**not available**).
  - **Availability (AP): serve anyway** — allow the withdrawal based on its local copy. The customer is served (**available**), but if they *also* withdraw at Branch B, the branches now **disagree** (overdraft — **not consistent**), to be reconciled when the phone line returns.
- **You cannot do both** while the phone is down: either turn customers away (C) or risk disagreement (A). That's CAP.
- When the line comes back, the branches **reconcile** their differences (eventual consistency) — but that reconciliation may reveal conflicts (both allowed a withdrawal).

The phone outage is the partition; the branch's dilemma is the C-or-A choice; reconciliation-after is eventual consistency.

---

# 3. Internal Working

### Why "pick 2 of 3" is a misleading framing (the correct reading of CAP)

```
   Popular but WRONG: "choose 2 of Consistency, Availability, Partition-tolerance."
   CORRECT: Partition tolerance is NOT optional — real networks partition (lesson 01/Module 14).
   So the real choice is: WHEN A PARTITION HAPPENS, do you sacrifice C or A?
   • CP systems: sacrifice Availability during a partition (refuse/wait to stay consistent).
   • AP systems: sacrifice Consistency during a partition (serve, possibly stale/divergent).
   When there's NO partition, you can have both C and A. (This is where PACELC extends CAP — below.)
```

### PACELC — the fuller picture (even without partitions)

> **PACELC:** *if Partition (P) → choose Availability (A) or Consistency (C); Else (E) → choose Latency (L) or Consistency (C).*
```
   CAP only describes behavior DURING a partition. But even in NORMAL operation, guaranteeing strong
   consistency requires coordinating across nodes → higher LATENCY. Answering from one node is faster
   but may be stale. So there's ALWAYS a latency-vs-consistency trade, partition or not.
   • Spanner: PC/EC — consistent even at some latency cost.  • Cassandra/Dynamo: PA/EL — available + low
     latency, eventual consistency. → PACELC captures the everyday trade CAP alone misses.
```

### The consistency spectrum (from strong to eventual)

```
   STRONG (LINEARIZABLE): every read returns the most recent write; behaves as if there's ONE copy.
        Simple to reason about; requires coordination → higher latency, lower availability (CP).
   SEQUENTIAL: all nodes see operations in the same order (not necessarily real-time latest).
   CAUSAL: operations that are causally related are seen in order everywhere (e.g., a reply after its
        message); concurrent ops may differ. A practical middle ground.
   READ-YOUR-WRITES / MONOTONIC READS: session guarantees (you see your own writes; reads don't go
        backward) — useful UX guarantees without full strong consistency.
   EVENTUAL: if writes stop, all replicas EVENTUALLY converge to the same value. Fast, available (AP),
        but a read may return STALE data temporarily.
   → Stronger = easier to reason about but slower/less available; weaker = faster/more available but
     you must handle staleness/conflicts. Choose per data's tolerance (Module 18's feed vs bank).
```

### How replication creates the consistency question (Module 15)

```
   Data is replicated (Module 15 read replicas / Module 18 scaling) for fault tolerance + read scaling.
   • SYNCHRONOUS replication: a write waits until all replicas confirm → strong consistency, higher
     latency, lower availability (a slow/down replica blocks writes) → CP-leaning.
   • ASYNCHRONOUS replication: the write returns after the primary; replicas catch up later →
     REPLICATION LAG → reads from a replica may be stale (eventual) → AP-leaning, lower latency.
   → Replication lag is why "I updated my profile but a reload shows the old one" happens (reading a
     lagging replica) — a concrete eventual-consistency effect (Module 15).
```

### Quorums — tuning consistency (lesson 01, deepened)

```
   With N replicas, require W acks on write and R responses on read.
   If W + R > N → read and write sets OVERLAP on ≥1 node → reads see the latest write (strong-ish).
   Example N=3: W=2, R=2 (W+R=4>3) → consistent reads.  W=1, R=1 → fast but may be stale (eventual).
   → Quorums let you DIAL the consistency/availability/latency trade per operation (Cassandra/Dynamo).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Applying CAP to a real decision (lesson 01, deepened)

```
   Question to ask: "During a network partition, is it worse to be UNAVAILABLE or to serve STALE/wrong data?"
   • BANK LEDGER / inventory for a flash sale → wrong data is catastrophic → CP (refuse rather than err).
   • SHOPPING CART / social likes / DNS → availability matters more; slight staleness/divergence is OK
     (reconcile later) → AP.
   → There's no universally right answer — it depends on the data's cost of staleness vs downtime.
```

### Step 2 — Choosing a consistency level per operation

```
   Same system can use DIFFERENT levels for different data:
   • A user's bank balance → strong consistency.
   • The same app's "number of likes" → eventual (a slightly stale count is fine).
   • "Show me MY recent post" → read-your-writes (a session guarantee) so users see their own actions.
   → Don't default everything to strong (slow, less available) or everything to eventual (bugs where
     freshness matters). Match the level to each data type's tolerance (Section 3).
```

### Step 3 — The cost of strong consistency (why not always use it)

```
   Strong consistency requires COORDINATION (all replicas agree before responding) → 
   • higher LATENCY (wait for a quorum/consensus — Module 19 lesson 03),
   • lower AVAILABILITY (a partition or slow replica blocks progress),
   • harder to scale writes (coordination is a bottleneck).
   → That's why high-scale, always-on systems (shopping, social) often choose eventual consistency (AP)
     — availability + low latency at the cost of temporary staleness (PACELC's EL, Module 18).
```

### Step 4 — Living with eventual consistency (conflict resolution)

```
   If two partitioned nodes both accept writes, they DIVERGE → must reconcile when the partition heals:
   • LAST-WRITER-WINS (LWW): keep the write with the highest timestamp/version (simple, can lose data).
   • VERSION VECTORS: detect concurrent writes and surface conflicts to the app (Dynamo shopping cart:
     MERGE both carts rather than lose items).
   • CRDTs (Conflict-free Replicated Data Types): data structures that MERGE automatically without
     conflict (e.g., counters, sets) → used in collaborative editing, distributed caches.
   → Eventual consistency means you must DESIGN for reconciliation, not assume one true value at all times.
```

### Step 5 — Replication lag and session guarantees (Module 15)

```
   Async replicas lag → reads may be stale. Fix common UX problems with SESSION guarantees:
   • READ-YOUR-WRITES: route a user's reads to the primary (or a caught-up replica) right after they
     write → they always see their own change (no "I saved it but it's not there").
   • MONOTONIC READS: don't let a user's successive reads go backward in time (pin to one replica).
   → These give good UX without full strong consistency system-wide (Section 3).
```

### Step 6 — Picking a data store by its CAP/PACELC stance

```
   CP / strong (consistency-first): Spanner, etcd, ZooKeeper, HBase, single-node RDBMS (Module 15).
        Use for: financial ledgers, configuration/coordination, anything where correctness > uptime.
   AP / eventual (availability-first): Cassandra, DynamoDB, Riak, most caches (Module 18).
        Use for: high-scale, always-on, write-heavy, tolerant-of-staleness workloads (feeds, carts, metrics).
   → Match the store's stance to your data's needs. Many systems use BOTH (polyglot persistence, Module 15):
     e.g., Spanner for payments + Cassandra for activity feeds.
```

---

# 5. Visual Diagrams

### CAP during a partition (the C-or-A fork)

```
   Normal:  [Node A] ←sync→ [Node B]   consistent + available

   PARTITION:  [Node A]  ✂  [Node B]   (can't communicate)
      write arrives at A:
        CP choice → A REFUSES/waits (stay consistent, sacrifice availability)
        AP choice → A ACCEPTS (stay available, sacrifice consistency; reconcile later)
   You must pick ONE behavior. That's CAP.
```

### The consistency spectrum

```
   STRONG ───── SEQUENTIAL ───── CAUSAL ───── read-your-writes ───── EVENTUAL
   (latest,                                                         (converges,
    coordinated,                                                     fast/available,
    slower, CP)                                                      stale reads, AP)
   ◀── easier to reason about, slower/less available | faster/more available, handle staleness ──▶
```

### Quorum tuning (W + R > N → strong-ish)

```
   N=3 replicas:
   W=2, R=2 → W+R=4 > 3 → read & write sets overlap → reads see latest write (consistent)
   W=1, R=1 → W+R=2 ≤ 3 → no guaranteed overlap → fast but possibly STALE (eventual)
   → dial the trade per operation.
```

---

# 6. Examples

**Bank vs cart (lesson 01):** during an outage, a bank app says "try again later" (CP — won't risk a wrong balance), while Amazon's cart historically stayed available and occasionally resurrected a removed item (AP — availability chosen, reconcile later — Step 1/4).

**Replication lag in the wild:** you update your profile photo, reload, and briefly see the old one — your read hit a lagging async replica (Section 3). **Read-your-writes** (routing your reads to the primary) fixes it (Step 5).

**Cassandra quorum tuning:** a metrics system writes with W=1 (fast, available) and reads with R=1 (eventual — a slightly stale count is fine); a critical config uses W=quorum, R=quorum for consistency (Step: quorums) — the same DB, dialed per use case.

**CRDT collaboration:** Google Docs-style collaborative editing uses conflict-free merge (CRDT-like) so concurrent edits from partitioned clients combine without a central lock — eventual consistency done right (Step 4).

---

# 7. Programming Connection

### Simulate the CAP choice during a partition
```python
class Node:
    def __init__(self, name): self.name = name; self.value = None; self.reachable = True
    def write(self, v, mode):                 # mode: "CP" or "AP"
        if not self.reachable and mode == "CP":
            raise Exception("unavailable (CP: refuse write during partition)")   # sacrifice A
        self.value = v                          # AP: accept even if partitioned → may diverge
        return "ok"
a, b = Node("A"), Node("B")
a.reachable = b.reachable = False               # PARTITION
# CP: refuse to stay consistent
try: a.write(10, "CP")
except Exception as e: print("CP:", e)
# AP: accept (available) but A and B may now DIVERGE
a.write(10, "AP"); b.write(20, "AP")
print("AP divergence:", a.value, b.value)       # 10 vs 20 → reconcile when partition heals
```

### Quorum read/write (tune consistency — Section 3)
```python
def quorum_ok(N, W, R):
    return W + R > N        # overlap → strong-ish reads
print(quorum_ok(3, 2, 2))  # True  → consistent
print(quorum_ok(3, 1, 1))  # False → eventual (fast, may be stale)
```

### Conflict resolution: last-writer-wins vs merge (Step 4)
```python
def resolve_lww(replicas):                       # replicas: [(value, version)]
    return max(replicas, key=lambda vv: vv[1])[0]  # highest version wins (may lose data)
def resolve_merge_set(replicas):                 # CRDT-style: union (no data loss)
    result = set()
    for value_set, _ in replicas: result |= value_set
    return result
print(resolve_lww([("x=8", 3), ("x=9", 4)]))     # x=9
print(resolve_merge_set([({"a","b"}, 1), ({"b","c"}, 2)]))  # {'a','b','c'} (merged cart)
```

### Read-your-writes (session guarantee — Step 5)
```python
# After a user writes, route THEIR reads to the primary (or a caught-up replica) so they see it:
def get(user_id, key, just_wrote):
    if just_wrote:
        return primary.read(key)      # read-your-writes: avoid the lagging replica
    return replica.read(key)          # normal reads can use a (possibly stale) replica
```

> **Unifying idea:** replication (Modules 15, 18) makes copies that can disagree; the unreliable network (Module 14) guarantees partitions; so CAP forces a **C-or-A choice during partitions** and PACELC a **latency-or-consistency choice always**. Pick a point on the **consistency spectrum** per data type, tune with **quorums**, and **design for reconciliation** when you choose availability.

---

# 8. Representation

State across replicas during and after a partition (eventual consistency, lesson 01):
```
   Before:   A: x=5    B: x=5    C: x=5     (consistent)
   PARTITION + writes (AP choice):
             A: x=8  (A,B side accepts)      C: x=9  (C isolated, accepts)
             B: x=8
   Partition HEALS → reconcile:
             conflict! x=8 (A,B) vs x=9 (C)
             → LWW (highest version) → x=9 ; OR merge (CRDT) ; OR surface to the app
             → all converge → x = <resolved>  (EVENTUAL consistency achieved)
   CP alternative: during the partition, the minority side (C) would REFUSE writes → no divergence,
       but C is unavailable (only the majority A,B side serves).
```

---

# 9. Common Misconceptions

**❌ "CAP means pick 2 of 3."**
✅ Partition tolerance isn't optional (networks partition — lesson 01/Module 14). The real choice is **C or A *during a partition***; when there's no partition you can have both (and PACELC adds the latency-vs-consistency trade — Section 3).

**❌ "Strong consistency is always better/safer, so use it everywhere."**
✅ Strong consistency costs **latency and availability** (coordination — Step 3). High-scale, always-on systems often *correctly* choose eventual consistency (AP) for availability + low latency; match the level to the data (Step 2).

**❌ "Eventual consistency means data is unreliable/random."**
✅ It means replicas **converge** once writes stop; reads may be *temporarily* stale, not wrong forever. You design reconciliation (LWW/version vectors/CRDTs — Step 4). It's a deliberate, principled trade.

**❌ "A single database has no CAP concerns."**
✅ A single node is trivially consistent but not fault-tolerant/scalable. The moment you **replicate** (Modules 15, 18) for availability/scale, CAP applies (Section 3).

**❌ "Replication lag is a bug."**
✅ It's an inherent consequence of **async replication** (chosen for lower latency/higher availability). It causes stale reads; mitigate with session guarantees (read-your-writes — Step 5), not by "fixing a bug."

**❌ "CP means always consistent and available."**
✅ CP means consistent **at the cost of availability during partitions** (the minority side refuses/waits). No system is both perfectly consistent and available under partitions — that's the theorem.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. State the CAP theorem. What do C, A, P mean?
2. Give an example of a CP system and an AP system. (Lesson 01.)
3. What is eventual consistency?

**Intermediate**
4. Why is "pick 2 of 3" a misleading framing of CAP? (Partitions aren't optional.)
5. What is replication lag and how does it cause stale reads? (Module 15.)
6. Explain the consistency spectrum (strong → causal → eventual).

**Advanced**
7. What is PACELC and what does it add to CAP? (Latency vs consistency even without partitions.)
8. How do quorums (W + R > N) tune consistency? (Lesson 01.)
9. How do you resolve conflicts under eventual consistency? (LWW, version vectors, CRDTs.)
10. When would you choose strong vs eventual consistency, and why not always strong? (Step 2-3.)

---

# 11. Practice Questions

**Conceptual**
1. Explain why replication + unreliable networks make the CAP tradeoff unavoidable.
2. Why does strong consistency cost latency and availability?

**Reasoning**
3. Classify CP or AP: (a) bank ledger, (b) social likes count, (c) flash-sale inventory, (d) DNS.
4. A user updates their profile but a reload shows the old value. Diagnose and fix. (Module 15.)

**Design**
5. For N=5 replicas, choose W and R for consistent reads and justify (W+R>N).
6. Two partitioned nodes both accepted writes to a shopping cart. How do you reconcile without losing items?

**Prediction**
7. During a partition, a CP system receives a write it can't confirm with the majority. What does it do?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the CAP fork (partition → CP refuses vs AP accepts+diverges).
2. Place five data types on the consistency spectrum (balance, likes, cart, config, chat message).
3. For N=3, list W/R combinations and mark which give consistent reads (W+R>3).
4. Show a divergence + reconciliation (LWW vs merge) after a healed partition.

---

# 13. Programming Exercises (Python)

**1 — Quorum consistency checker + simulator:**
```python
def is_consistent(N, W, R): return W + R > N
for W, R in [(1,1),(2,2),(3,1),(1,3)]:
    print(f"N=3 W={W} R={R}: {'consistent' if is_consistent(3,W,R) else 'eventual (may be stale)'}")
```

**2 — Eventual consistency: diverge then reconcile:**
```python
def reconcile_lww(replicas): return max(replicas, key=lambda vv: vv[1])[0]
# partition: two nodes accept different writes with versions
replicas = [("value_A", 3), ("value_B", 5)]   # (value, version)
print("LWW result:", reconcile_lww(replicas))  # value_B (higher version wins)
```

**3 — A grow-only counter CRDT (conflict-free merge — Step 4):**
```python
class GCounter:                    # per-node counts; merge = max per node → conflict-free
    def __init__(self, node_ids): self.counts = {n: 0 for n in node_ids}
    def increment(self, node): self.counts[node] += 1
    def value(self): return sum(self.counts.values())
    def merge(self, other):        # take the max count seen per node from either replica
        for n in self.counts: self.counts[n] = max(self.counts[n], other.counts[n])
a = GCounter(["n1","n2"]); b = GCounter(["n1","n2"])
a.increment("n1"); a.increment("n1"); b.increment("n2")   # partitioned increments
a.merge(b); print(a.value())       # 3 — merged without conflict (no lost increments)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Assuming a replica is always up to date:**
```python
# ❌ reading a critical just-written value from an async replica → stale (replication lag, Module 15)
# ✅ read-your-writes: route the write's author's read to the primary/caught-up replica (Step 5)
```

**2 — Using strong consistency everywhere (needless latency/outages):**
```
# ❌ forcing strong consistency on a likes counter → slow + unavailable under partition for no benefit
# ✅ use eventual consistency where staleness is harmless (Step 2); reserve strong for correctness-critical data
```

**3 — Losing data with naive last-writer-wins:**
```python
# ❌ LWW on a shopping cart → a concurrent "add item" is overwritten and lost
# ✅ merge (union) carts or use version vectors/CRDTs so no items are lost (Step 4)
```

**4 — Believing partition tolerance is optional:**
```
# ❌ "we'll just have a reliable network so CAP doesn't apply" — networks WILL partition (lesson 01)
# ✅ design for partitions: choose CP or AP deliberately and handle the chosen failure mode
```

---

# 15. Summary

- The **CAP theorem**: during a network **partition**, you must choose **Consistency** (refuse/wait → sacrifice availability) or **Availability** (serve → risk divergence). Partition tolerance isn't optional — the real choice is **C or A during partitions** (not "pick 2 of 3").
- **PACELC** extends CAP: even without partitions (Else), you trade **Latency vs Consistency** — strong consistency requires coordination → higher latency.
- **Consistency is a spectrum**: strong (linearizable) → sequential → causal → read-your-writes → eventual. Stronger = easier to reason about but slower/less available; weaker = faster/more available but you handle staleness/conflicts.
- **Replication** (Modules 15, 18) creates the consistency question; **async** replication causes **replication lag** (stale reads), mitigated by **session guarantees** (read-your-writes). **Quorums** (W+R>N) let you dial the trade per operation.
- Under eventual consistency, **design for reconciliation** (last-writer-wins / version vectors / **CRDTs**). Choose data stores by their CAP/PACELC stance (Spanner CP vs Cassandra AP) — often both (polyglot, Module 15).

---

# 16. Key Takeaways

1. **CAP forces a C-or-A choice during partitions** — and partitions are inevitable (lesson 01). Choose per data: CP for correctness-critical (bank), AP for availability-critical (cart/feed).
2. **"Pick 2 of 3" is wrong** — partition tolerance is mandatory; PACELC captures the everyday latency-vs-consistency trade too.
3. **Consistency is a spectrum, not on/off** — match the level to each data type's staleness tolerance (Module 18's feed vs bank).
4. **Strong consistency costs latency and availability** (coordination) — that's why high-scale systems often choose eventual (AP).
5. **Eventual consistency requires reconciliation design** (LWW/version vectors/CRDTs) — and session guarantees (read-your-writes) fix common replication-lag UX bugs.

---

# 17. Next Deep-Dive Connection

To be **strongly consistent** (CP), a distributed system's nodes must **agree** on values (which write happened, who's the leader) despite failures and partitions. Achieving that agreement is the deepest algorithm in distributed systems: **consensus**.

Next: **[03 - Consensus & Raft Step by Step](./03%20-%20Consensus%20and%20Raft.md)** — why consensus is hard, the majority-quorum idea, and Raft (leader election + log replication + safety) walked through step by step — the mechanism behind strongly-consistent stores (etcd, Spanner) and leader election you saw in lesson 01.

> **CAP (here) defines the consistency tradeoffs; consensus (next) is how strongly-consistent (CP) systems actually agree despite failures.** The final systems layer nears completion.

---

## Answers to Section 11
- **Q3:** (a) CP (bank — correctness over uptime); (b) AP (likes — staleness is harmless); (c) CP (flash-sale inventory must not oversell); (d) AP (DNS favors availability + caching, eventually consistent).
- **Q4:** The read hit a **lagging async replica** (replication lag — Module 15). Fix: **read-your-writes** — route the user's reads to the primary (or a caught-up replica) right after they write (Step 5).
- **Q5:** N=5 → pick W=3, R=3 (W+R=6>5) so read and write sets overlap on ≥1 node → reads see the latest write (Section 3 quorums).
- **Q6:** **Merge** the carts (union of items) or use **version vectors/CRDTs** to combine both sides' additions without losing items — never naive last-writer-wins on a cart (Step 4).
- **Q7:** A CP system **refuses (or blocks/errors) the write** if it can't reach a majority/quorum — it stays consistent by sacrificing availability on the minority side (Section 3, Step 1).
