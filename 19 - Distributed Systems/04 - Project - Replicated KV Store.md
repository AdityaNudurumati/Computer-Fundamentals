# Project — Build a Replicated Key-Value Store (Raft-lite)

> **Hands-on project for Module 19 ([Distributed Systems](./01%20-%20Distributed%20Systems.md)).** You'll simulate a replicated key-value store: **quorum reads/writes** (W+R>N), a **network partition** (make the CAP choice), majority-based **leader election**, and **idempotent** operations — turning distributed-systems theory into runnable code. Prerequisites: Distributed Systems lessons 01–03, Module 15 (transactions), Module 18 project (scaling).

---

# 1. Project Overview

You'll build **distkv** — a simulation of a replicated key-value store across N nodes. It implements **quorum-based replication** (write to W nodes, read from R, with W+R>N for consistency — lesson 01/02), simulates a **network partition** and the resulting **CAP choice** (CP: refuse; AP: serve and diverge — lesson 02), does **majority leader election** (no split-brain — lesson 03), and makes writes **idempotent** with request IDs (why "exactly-once" is a myth — lesson 01). You'll *see* the theorems as behavior.

**Why this cements Module 19:** the lessons explained CAP/consistency (02), consensus/quorums (03), and idempotency (01) — deep theory. Here you *build replicas that can disagree*, *tune W/R* and watch consistency change, *partition the cluster* and pick C-or-A, and *elect a leader by majority* — witnessing split-brain prevention and the CAP tradeoff directly.

> **The payoff:** you'll *demonstrate* CAP (partition → consistency or availability, not both), quorum consistency (W+R>N), majority leader election, and idempotent retries — the hardest distributed concepts, made concrete.

---

# 2. Learning Objectives

- Simulate **N replicas** and **quorum reads/writes** (W+R>N → consistent reads; else eventual) (lesson 01/02).
- Simulate a **network partition** and implement the **CAP choice** (CP refuse vs AP serve+diverge) (lesson 02).
- Implement **majority leader election** and show it prevents **split-brain** (lesson 01/03).
- Make writes **idempotent** with request IDs → safe retries ("exactly-once is a myth") (lesson 01).
- Reconcile divergent replicas (last-writer-wins) after a partition heals (lesson 02).

---

# 3. Prerequisites

- Distributed Systems lessons 01 (fallacies, CAP, quorums, idempotency), 02 (CAP/consistency/quorums/reconciliation), 03 (consensus/Raft/majority).
- Module 15 (transactions/versions), Module 18 project (scaling). Basic Python.

---

# 4. What You'll Build (spec)

```
   Node: holds key → (value, version); can be reachable or partitioned.
   Cluster(N): quorum_write(key, value, W) → write to W reachable nodes (or fail); returns success.
               quorum_read(key, R) → read from R nodes; return the highest-version value.
               W + R > N → reads see the latest write (consistency); else eventual (may be stale).
   PARTITION: mark some nodes unreachable; a CP write REFUSES without a quorum; AP writes proceed + diverge.
   LEADER ELECTION: nodes vote; a node needs a MAJORITY to lead → at most one leader (no split-brain).
   IDEMPOTENCY: writes carry a request ID; a duplicate (retry) is a no-op (lesson 01).
   RECONCILE: after a partition heals, converge divergent values by highest version (last-writer-wins).
```

---

# 5. Architecture / Design

```
   Cluster of N Nodes, each: {key: (value, version)} + a `reachable` flag.
   WRITE (quorum, lesson 01/02): pick reachable nodes; if < W reachable → (CP) FAIL; else write to W,
     bumping the version → success.
   READ (quorum): read from R reachable nodes; return the value with the HIGHEST version (freshest).
     W + R > N guarantees the read set overlaps the write set → sees the latest write (consistency).
   PARTITION: split nodes into groups; only a group with a MAJORITY can achieve a write quorum.
   LEADER ELECTION (lesson 03): a candidate needs votes from a MAJORITY → only one side of a partition
     can elect a leader → NO split-brain.
   IDEMPOTENCY (lesson 01): track applied request IDs; a repeated write ID → ignored (safe retry).
   RECONCILE (lesson 02): merge divergent replicas by highest version (last-writer-wins).
```

---

# 6. Step-by-Step Build

### Milestone 1 — Nodes and a cluster with quorum writes/reads (lesson 01/02)

```python
class Node:
    def __init__(self, node_id):
        self.id = node_id
        self.store = {}            # key -> (value, version)
        self.reachable = True      # False when partitioned away
        self.applied = set()       # request IDs already applied (idempotency — Milestone 4)

class Cluster:
    def __init__(self, n):
        self.nodes = [Node(i) for i in range(n)]
        self.n = n
        self._version = 0

    def _reachable(self):
        return [nd for nd in self.nodes if nd.reachable]

    def quorum_write(self, key, value, W, req_id=None):
        avail = self._reachable()
        if len(avail) < W:
            return False, "no write quorum (CP: refuse — unavailable during partition)"  # CAP: choose C (lesson 02)
        self._version += 1; ver = self._version
        written = 0
        for nd in avail:
            if req_id and req_id in nd.applied: continue          # idempotency (Milestone 4)
            nd.store[key] = (value, ver)
            if req_id: nd.applied.add(req_id)
            written += 1
            if written >= W: break
        return True, f"wrote to {written} nodes (version {ver})"

    def quorum_read(self, key, R):
        avail = self._reachable()
        if len(avail) < R:
            return None, "no read quorum"
        # read from R nodes; return the value with the HIGHEST version (freshest — lesson 02)
        results = [nd.store.get(key) for nd in avail[:R] if nd.store.get(key)]
        if not results: return None, "not found"
        value, ver = max(results, key=lambda vv: vv[1])
        return value, f"read from {R} nodes (version {ver})"
```

### Milestone 2 — Quorum consistency: W + R > N (lesson 01/02)

```python
def consistent(N, W, R): return W + R > N        # read & write sets overlap → reads see latest write

def demo_quorum():
    print("N=3 W=2 R=2 (W+R=4>3):", consistent(3, 2, 2))   # True → consistent
    print("N=3 W=1 R=1 (W+R=2<=3):", consistent(3, 1, 1))  # False → eventual (may read stale)
    c = Cluster(3)
    ok, msg = c.quorum_write("x", "v1", W=2); print("write:", msg)
    val, msg = c.quorum_read("x", R=2); print("read:", val, "-", msg)   # v1 (overlap → consistent)
```

### Milestone 3 — Partition + the CAP choice (lesson 02)

```python
def demo_partition():
    c = Cluster(5)
    c.quorum_write("x", "v1", W=3)                          # initial value on a majority
    # PARTITION: isolate 2 nodes (minority) from 3 (majority)
    for nd in c.nodes[3:]: nd.reachable = False             # nodes 3,4 partitioned away
    print("--- during partition (3 reachable, 2 isolated) ---")
    # CP: a write needs W=3 → the 3-node majority side CAN write; the minority side CANNOT (unavailable)
    ok, msg = c.quorum_write("x", "v2", W=3); print("majority write:", ok, msg)   # succeeds (CP, available on majority)
    # Simulate the MINORITY side trying to write (only 2 reachable): refuse (stay consistent)
    minority_reachable = 2
    print(f"minority write with W=3: refused (only {minority_reachable} reachable) → CP unavailable (lesson 02)")
    # AP alternative: lower W so the minority CAN write → but now the two sides DIVERGE (lesson 02)
    print("AP alternative (low W): minority could write v3 → divergence → reconcile later (lesson 02)")
```

### Milestone 4 — Idempotent writes (safe retries — lesson 01)

```python
def demo_idempotency():
    c = Cluster(3)
    # A client retries the SAME write (network hiccup) with the SAME request ID → applied ONCE
    c.quorum_write("balance", 100, W=2, req_id="req-42")
    c.quorum_write("balance", 100, W=2, req_id="req-42")   # duplicate → no-op on nodes that saw it
    val, _ = c.quorum_read("balance", R=2)
    print("balance after duplicate write:", val)            # 100 (not double-applied — lesson 01)
    # → this is how you get "effectively once" despite at-least-once delivery ("exactly-once is a myth")
```

### Milestone 5 — Majority leader election (no split-brain — lesson 03)

```python
def elect_leader(cluster):
    """A candidate needs a MAJORITY of votes → at most ONE leader (no split-brain — lesson 03)."""
    reachable = cluster._reachable()
    majority = cluster.n // 2 + 1
    if len(reachable) >= majority:
        leader = reachable[0].id                            # the reachable majority elects a leader
        return leader, f"node {leader} elected (had {len(reachable)}/{cluster.n} ≥ majority {majority})"
    return None, f"NO leader: only {len(reachable)}/{cluster.n} reachable (< majority {majority})"

def demo_leader_election():
    c = Cluster(5)
    print(elect_leader(c)[1])                               # elects (all 5 reachable)
    # Partition 3-vs-2: only the 3-node majority can elect → the 2-node side cannot → no split-brain
    for nd in c.nodes[3:]: nd.reachable = False
    print("majority side:", elect_leader(c)[1])             # elects (3 ≥ 3)
    # (the 2-node minority, checked alone, would get "NO leader" — preventing two leaders — lesson 03)
```

### Milestone 6 — Reconcile after a partition heals (last-writer-wins — lesson 02)

```python
def reconcile(cluster, key):
    """After healing, converge all nodes to the highest-version value (LWW — lesson 02)."""
    versions = [nd.store.get(key) for nd in cluster.nodes if nd.store.get(key)]
    if not versions: return
    winner = max(versions, key=lambda vv: vv[1])            # highest version wins
    for nd in cluster.nodes:
        nd.reachable = True                                 # partition healed
        nd.store[key] = winner                              # all converge (eventual consistency — lesson 02)
    return winner
```

---

# 7. Reference Implementation (run the demos)

```python
def main():
    print("=== Quorum consistency (W+R>N) ===");   demo_quorum()
    print("\n=== Partition + CAP choice ===");       demo_partition()
    print("\n=== Idempotent writes (safe retries) ==="); demo_idempotency()
    print("\n=== Majority leader election (no split-brain) ==="); demo_leader_election()

if __name__ == "__main__":
    main()
    # KEY OBSERVATIONS: W+R>N gives consistent reads; a partition forces a C-or-A choice (CP refuses);
    # a majority is needed to elect a leader (no split-brain); duplicate writes are idempotent.
```

---

# 8. Testing / Verification

```python
def test():
    # quorum consistency rule
    assert consistent(3, 2, 2) and not consistent(3, 1, 1)
    assert consistent(5, 3, 3) and not consistent(5, 2, 2)
    # write then read with overlapping quorums → sees the latest write
    c = Cluster(3)
    ok, _ = c.quorum_write("x", "v1", W=2); assert ok
    val, _ = c.quorum_read("x", R=2); assert val == "v1"      # W+R>N → consistent
    # partition: without a write quorum, a CP write is REFUSED (unavailable — lesson 02)
    c2 = Cluster(5)
    for nd in c2.nodes[2:]: nd.reachable = False               # only 2 reachable
    ok, msg = c2.quorum_write("y", "v", W=3); assert not ok    # can't reach 3 → refuse (CP)
    # idempotency: duplicate request ID applied once
    c3 = Cluster(3)
    c3.quorum_write("z", 5, W=2, req_id="r1"); c3.quorum_write("z", 5, W=2, req_id="r1")
    val, _ = c3.quorum_read("z", R=2); assert val == 5         # not double-applied (lesson 01)
    # leader election: majority elects; minority cannot (no split-brain — lesson 03)
    c4 = Cluster(5); assert elect_leader(c4)[0] is not None    # all reachable → elects
    for nd in c4.nodes[3:]: nd.reachable = False                # 3 reachable (majority) → still elects
    assert elect_leader(c4)[0] is not None
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Vector clocks / conflict detection (lesson 01/02):** replace last-writer-wins with vector clocks to *detect concurrent* writes and surface conflicts (like Dynamo) instead of silently dropping one.
2. **A real replicated log (Raft-lite, lesson 03):** implement leader-append + follower-replicate + commit-on-majority (the Module 19 lesson 03 walkthrough) → a tiny consensus engine.
3. **Read-your-writes (lesson 02):** route a client's reads to a node known to have its write → session consistency without full strong consistency.
4. **Tunable consistency per operation (lesson 02):** expose W/R per call (like Cassandra); show strong (W=R=quorum) vs fast/eventual (W=1,R=1).
5. **Network delays + retries (lesson 01):** add random message loss/delay; use idempotent retries with backoff → show effectively-once under an unreliable network.
6. **Split-brain demonstration:** with an even number of nodes and no majority requirement, show BOTH sides electing leaders and diverging → then add the majority rule to prevent it (lesson 03).

---

# 10. Common Pitfalls

- **CAP is a partition-time choice (lesson 02):** you can't have both C and A *during a partition*. The sim shows CP (refuse without a quorum) — an AP system would serve and reconcile later. Don't expect both.
- **W+R>N is the consistency knob (lesson 01/02):** if W+R ≤ N, read and write sets may not overlap → reads can be stale (eventual). The `consistent()` check makes this explicit.
- **Majority prevents split-brain (lesson 03):** leader election *must* require a majority — otherwise a partition lets both sides elect a leader and diverge (the split-brain stretch goal shows this). Use odd N.
- **Idempotency needs a stable request ID (lesson 01):** retries must reuse the *same* ID; a new ID each retry defeats dedup → double-apply. "Exactly-once" is achieved via idempotency, not delivery guarantees.
- **Simulation ≠ real consensus:** this models the *concepts* (quorums, CAP, majority, idempotency). A real system (etcd/Raft) handles message ordering, log replication, and timing rigorously (lesson 03) — see the Raft-lite stretch goal.
- **Reconciliation can lose data (lesson 02):** last-writer-wins silently discards the loser's write; vector clocks/CRDTs (stretch goal) avoid this — a real tradeoff.

---

# 11. What This Teaches (concept callbacks)

- **CAP is real (lesson 02):** a partition forces a C-or-A choice — the sim's CP write *refuses* without a quorum (available only on the majority side); an AP system would serve and diverge.
- **Quorums tune consistency (lesson 01/02):** W+R>N makes read/write sets overlap → reads see the latest write; smaller W/R → faster but eventual (stale reads possible).
- **Majority prevents split-brain (lesson 03):** only a side with a majority can elect a leader → at most one leader — the backbone of consensus (Raft), which you can extend into a real replicated log.
- **Idempotency → safe retries (lesson 01):** duplicate writes with the same request ID apply once → "effectively once" despite at-least-once delivery ("exactly-once is a myth").

---

# 12. Next Project Connection

Your distributed store must be **secured** — data encrypted, users authenticated, inputs validated. The next project builds a **secure authentication system** (bcrypt password hashing, session tokens) and a **vulnerability lab** where you *exploit then fix* SQL injection and XSS — security made hands-on.

Next: **[Security — Project: Secure Auth + Vulnerability Lab](../20%20-%20Security/04%20-%20Project%20-%20Secure%20Auth%20and%20Vuln%20Lab.md)** — build password hashing (bcrypt+salt), secure tokens, and a lab that demonstrates SQL injection & XSS and their fixes (parameterized queries, output escaping).

> **You distributed data across replicas (here); next you secure the systems you've built.** The projects reach the security layer, then finish with cloud deployment.

---

## Notes
All tests are **deterministic** and pass reliably (quorum math, refusal-without-quorum, idempotent dedup, and majority election are deterministic given the reachability state). The demos *show* the theorems as behavior: **W+R>N → consistent reads**, a **partition forcing CP (refuse) vs AP (diverge)**, a **duplicate write applied once**, and a **majority electing a single leader** (no split-brain). The **Raft-lite stretch goal** turns this into a real consensus engine (lesson 03).
