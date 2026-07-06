# Consensus & Raft Step by Step — How Nodes Agree Despite Failures

> **Deep-dive 03 of Module 19 ([Distributed Systems](./01%20-%20Distributed%20Systems.md)).** Lesson 01 introduced consensus; lesson 02 showed why strong consistency (CP) needs agreement. Here we go deep on *how* nodes agree — the consensus problem and Raft, step by step. Prerequisites: Module 19 lessons 01–02, Module 15 (write-ahead log/replication), Module 14 (unreliable networks).

---

# 1. Definition

### What is consensus?

**Consensus** is the problem of getting multiple nodes to **agree on a single value** (or a single ordered sequence of values) — even when some nodes crash, messages are lost/delayed, and the network partitions (Module 14). It's the foundation of strongly-consistent (CP — lesson 02) distributed systems.

> **Recall (lesson 01):** consensus underlies leader election, distributed locks, and strongly-consistent databases; algorithms include **Paxos** (foundational, hard) and **Raft** (designed for understandability). A majority (quorum) must agree; this tolerates a minority failing. This lesson walks through Raft concretely.

> **New words:**
> - **Consensus:** agreement on a value/order among nodes despite failures.
> - **Leader:** the node that coordinates decisions (accepts writes, orders them).
> - **Replicated log:** an ordered, identical sequence of entries (commands) kept on every node — the shared "source of truth."
> - **Commit:** an entry is committed once a **majority** of nodes have stored it (then it's durable/agreed).
> - **Term:** a logical time period with at most one leader (used to detect stale leaders).

### Why is consensus needed, and why is it hard?

Strongly-consistent systems (CP — lesson 02) must ensure all nodes agree on *what happened and in what order* — otherwise replicas diverge (lesson 02) and you can't guarantee "every read sees the latest write." Consensus provides that agreement.

It's **hard** because of the fundamental distributed-systems challenges (lesson 01):
```
   • Nodes CRASH (and you can't tell "crashed" from "slow/unreachable" — the network hides it).
   • Messages are LOST, DELAYED, DUPLICATED, REORDERED (Module 14).
   • The network PARTITIONS (lesson 02).
   • There is NO GLOBAL CLOCK (can't agree on "now" — lesson 01).
   Getting reliable agreement despite all this — while avoiding TWO leaders (split-brain, lesson 01) —
   is the core difficulty. Consensus algorithms solve it using MAJORITY QUORUMS.
```

> **Why a Software Engineer needs this:** consensus is the backbone of the infrastructure you rely on — **etcd/ZooKeeper** (Kubernetes cluster state, Module 21), **Spanner/CockroachDB** (strongly-consistent databases), distributed locks, and leader election. You rarely implement it, but understanding it explains how CP systems stay correct, why they need an odd number of nodes, and why they can tolerate a minority failing but not a majority. It's a hallmark of distributed-systems depth.

---

# 2. Real-world Analogy

### The "committee with a chairperson and a shared minute-book" analogy

A committee (the nodes) must agree on decisions despite members stepping out (crashes) and unreliable messengers (the network):

- **Electing a chairperson (leader election):** to avoid chaos, the committee elects **one chairperson** who proposes decisions. If members don't hear from the chair for a while (they've stepped out), someone stands for election and asks others to vote. You become chair only with a **majority** of votes — so there can't be two chairs at once (no split-brain, lesson 01).
- **Recording decisions in a shared minute-book (the replicated log):** the chair proposes a decision; it's officially adopted (**committed**) only once a **majority** of members have written it in their copy of the minute-book. Then everyone applies it in the same order.
- **A stale chair returns (partition heals):** if an old chairperson (who was cut off) comes back thinking they're still in charge, the **term number** (like "session 5" vs "session 6") reveals they're outdated, and they step down. Only the current, majority-elected chair is authoritative.
- **Tolerating absences:** with 5 members, decisions proceed as long as **3 (a majority)** are present. Up to 2 can be absent. But if 3+ are gone, no majority → no new decisions (stay consistent by refusing — the CP choice, lesson 02).

Elect one chair by majority, record decisions in the shared book once a majority confirms, and use term numbers to reject stale chairs — that's Raft.

---

# 3. Internal Working

### The two core Raft mechanisms

Raft (a consensus algorithm designed to be understandable — lesson 01) has two parts:
```
   1. LEADER ELECTION: elect a single leader; re-elect if the leader fails.
   2. LOG REPLICATION: the leader accepts commands, appends them to its log, and replicates them to
      followers; an entry COMMITS once a MAJORITY have stored it → then it's applied to the state machine.
   Plus SAFETY rules ensuring committed entries are never lost and only one leader per term.
```

### Node states and terms

```
   Every node is in one of three states:
   • FOLLOWER: passive; responds to the leader and to candidates' vote requests.
   • CANDIDATE: campaigning to become leader (during an election).
   • LEADER: handles all client requests; replicates log entries to followers.
   TERMS: logical time divided into numbered terms; each term has AT MOST ONE leader. A higher term
   always wins → a node seeing a higher term steps down (this is how STALE leaders are detected).
```

### Leader election (step by step)

```
   1. Followers expect periodic HEARTBEATS from the leader.
   2. If a follower's ELECTION TIMEOUT elapses with no heartbeat → it becomes a CANDIDATE, increments
      the term, votes for itself, and asks all nodes for votes (RequestVote).
   3. A node grants its vote if it hasn't voted this term and the candidate's log is at least as
      up-to-date as its own (a safety rule).
   4. If the candidate gets votes from a MAJORITY → it becomes LEADER and starts sending heartbeats.
   5. If two candidates split the vote (no majority) → randomized timeouts make one time out first
      next round → avoids repeated ties.
   → MAJORITY requirement ⇒ at most one leader per term ⇒ NO SPLIT-BRAIN (lesson 01).
```

### Log replication (step by step)

```
   1. Client sends a command to the LEADER.
   2. Leader APPENDS it to its own log (uncommitted) and sends AppendEntries to all followers.
   3. Followers append it to their logs and acknowledge.
   4. Once a MAJORITY have stored the entry → the leader marks it COMMITTED → applies it to its state
      machine → replies to the client. Followers apply committed entries too (in log order).
   → All nodes end up with the SAME log in the SAME order → they agree (consensus). This is essentially
     a distributed WRITE-AHEAD LOG (Module 15/10 lesson 02) replicated by majority.
```

### Why a majority (quorum) is the magic

```
   Requiring a MAJORITY (⌊N/2⌋+1) for both elections and commits guarantees:
   • At most ONE leader per term (two majorities of N always OVERLAP → can't both win). No split-brain.
   • A committed entry is on a majority → any future leader's majority OVERLAPS it → committed entries
     SURVIVE leader changes (safety).
   • Tolerates a MINORITY failing: N=3 tolerates 1 down; N=5 tolerates 2 down. (Need N nodes to tolerate
     ⌊(N-1)/2⌋ failures → use an ODD number for best fault tolerance per node.)
   → This is why CP systems (lesson 02) become UNAVAILABLE if a majority is lost (they refuse to proceed
     rather than risk divergence — the CP choice).
```

### Handling partitions & stale leaders (lesson 01/02)

```
   A partition splits nodes. Only the side with a MAJORITY can elect a leader and commit → it keeps
   working (consistently). The minority side CANNOT get a majority → it can't commit new entries →
   it refuses writes (unavailable) — the CP behavior (lesson 02).
   When the partition heals, the old (minority) leader sees a HIGHER TERM from the real leader → steps
   down and syncs its log. No divergence, no split-brain (lesson 01).
```

---

# 4. Step-by-Step Explanation

### Step 1 — The consensus problem, precisely

```
   Goal: N nodes agree on an ordered log of commands such that:
   • AGREEMENT: all nodes apply the same commands in the same order.
   • VALIDITY: only proposed commands are agreed.
   • TERMINATION: as long as a MAJORITY is alive and can communicate, progress is made.
   Despite crashes, message loss/delay, and partitions (Module 14). This is what Raft/Paxos solve.
```

### Step 2 — A normal write, end to end (Raft)

```
   client → LEADER: "set x = 5"
   leader: append (term=3, index=7, "x=5") to its log (uncommitted)
   leader → followers: AppendEntries(term=3, entry=7:"x=5")
   followers: append + ACK
   leader: got ACKs from a MAJORITY (incl. itself) → COMMIT index 7 → apply "x=5" → reply "ok" to client
   followers: learn index 7 is committed (next heartbeat) → apply "x=5" too
   → all nodes have "x=5" at log index 7 → consistent, agreed, durable (majority-replicated).
```

### Step 3 — Leader failure and re-election

```
   Leader crashes → followers stop getting heartbeats → an election timeout fires → a follower becomes
   CANDIDATE (term 4) → requests votes → gets a majority (its log is up-to-date) → becomes new LEADER →
   resumes replication. Committed entries from term 3 are preserved (they were on a majority → the new
   leader's majority overlaps them). Clients retry any unacknowledged request (idempotency — lesson 01).
   → The system self-heals leadership as long as a majority survives.
```

### Step 4 — Partition: majority side wins, minority refuses (lesson 02)

```
   5 nodes split 3 (with the leader) vs 2:
   • The 3-node side has a MAJORITY → keeps committing writes (consistent, available).
   • The 2-node side has NO majority → can't elect a leader / commit → refuses writes (unavailable).
   → CP behavior (lesson 02): the minority sacrifices availability to avoid divergence. When healed,
     the 2 nodes rejoin, see the higher term, and sync the missed entries. NO split-brain (lesson 01).
```

### Step 5 — Why odd numbers, and the failure tolerance

```
   N nodes tolerate ⌊(N-1)/2⌋ failures (need a majority alive):
     N=3 → tolerates 1 failure (majority = 2).   N=5 → tolerates 2 (majority = 3).   N=4 → tolerates only 1
     (majority = 3) — same as N=3 but more cost! So ODD numbers give the best tolerance per node.
   → Typical clusters use 3 or 5 nodes. More nodes = more fault tolerance but SLOWER (bigger quorums to
     coordinate → higher latency — the consistency-latency trade, lesson 02 PACELC).
```

### Step 6 — Where consensus is used (and where it isn't)

```
   USED for: cluster COORDINATION and STRONG consistency — etcd/ZooKeeper (Kubernetes state, config,
   locks, leader election — Module 21), Spanner/CockroachDB (CP databases, lesson 02), replicated
   state machines.
   NOT used for everything: consensus is EXPENSIVE (round trips to a majority → latency). High-scale,
   available-first (AP) systems (lesson 02) AVOID per-operation consensus, using eventual consistency
   instead (Cassandra/Dynamo). → Use consensus where you need agreement/strong consistency; avoid it on
   the hot path where availability/latency matter more (lesson 02).
```

---

# 5. Visual Diagrams

### Node states and transitions

```
   ┌──────────┐  election timeout   ┌───────────┐  wins majority   ┌────────┐
   │ FOLLOWER │────────────────────▶│ CANDIDATE │─────────────────▶│ LEADER │
   └──────────┘                     └───────────┘                  └────────┘
        ▲   ▲                             │ loses / sees higher term      │
        │   └─────────────────────────────┘                               │
        └──────────── sees higher term (steps down) ──────────────────────┘
   heartbeats from the leader keep followers as followers (reset their election timeout).
```

### Log replication + commit-on-majority

```
   LEADER log:  [1:a][2:b][3:c][4:d]      client: "e"
   append 5:e → replicate to followers:
      Leader:    ...[5:e]  ✔
      Follower1: ...[5:e]  ✔   ← majority (leader+F1+F2 of 5) have it → COMMIT index 5 → apply "e"
      Follower2: ...[5:e]  ✔
      Follower3: (lagging)     ← catches up later
   → committed once a MAJORITY store it; all nodes converge to the same ordered log.
```

### Partition: majority proceeds, minority refuses (CP)

```
   5 nodes:  [L][F][F]  ✂  [F][F]
             majority (3) → elects/keeps a leader, commits writes (consistent, available)
             minority (2) → no majority → cannot commit → REFUSES writes (unavailable) — CP (lesson 02)
   heal → the 2 rejoin, see higher term, sync missed entries. No split-brain.
```

---

# 6. Examples

**Kubernetes / etcd:** a Kubernetes cluster stores its state in **etcd**, which uses Raft to keep a strongly-consistent, replicated copy across (typically) 3 or 5 nodes — so the cluster has one agreed source of truth even if a node fails (Step 6, Module 21).

**Leader election for a job:** to ensure only one server runs a scheduled job (no duplicates), services use a consensus-backed lock (ZooKeeper/etcd) — the majority elects one leader; if it dies, another is elected (Step 3, lesson 01).

**Strongly-consistent database:** Spanner/CockroachDB use consensus (Paxos/Raft) per data range to provide CP guarantees — every read sees the latest write, tolerating minority failures (Step 6, lesson 02).

**Split-brain avoided:** a 5-node cluster partitioned 3-vs-2 — only the 3-node majority side commits; the 2-node side steps down (Step 4) — preventing the two-leaders/divergence disaster (lesson 01).

---

# 7. Programming Connection

### You USE consensus systems (rarely implement them)
```python
# etcd (Python client) — a strongly-consistent, Raft-backed key-value store:
# import etcd3
# client = etcd3.client()
# client.put('/config/feature_x', 'on')   # committed via Raft across the etcd cluster (majority)
# value, _ = client.get('/config/feature_x')  # strongly consistent read (lesson 02)
#
# Distributed lock / leader election (only ONE holder across the cluster):
# lock = client.lock('my-job-lock')
# with lock:
#     run_the_singleton_job()   # guaranteed single runner via consensus (Step 3/6)
```

### Majority-quorum logic (the heart of consensus)
```python
def has_majority(votes, total):
    return votes > total // 2          # strict majority = ⌊N/2⌋ + 1

# Leader election: become leader only with a majority (no split-brain)
print(has_majority(3, 5))   # True  → can lead (3 of 5)
print(has_majority(2, 5))   # False → minority side cannot lead (Step 4)

# Commit rule: an entry commits once a majority have stored it
def can_commit(acks, total):
    return acks > total // 2
print(can_commit(2, 3))     # True (2 of 3 → committed) — Step 2
```

### Simplified Raft-like state (leader election sketch)
```python
class Node:
    def __init__(self, id): self.id=id; self.term=0; self.state="follower"; self.voted_for=None
    def start_election(self, peers):
        self.term += 1; self.state="candidate"; self.voted_for=self.id
        votes = 1                                   # vote for self
        for p in peers:
            if p.request_vote(self.term, self.id): votes += 1
        if votes > (len(peers)+1)//2:               # MAJORITY → become leader
            self.state="leader"; return True
        self.state="follower"; return False
    def request_vote(self, term, cand):
        if term > self.term and self.voted_for is None:  # grant if newer term & not yet voted
            self.term=term; self.voted_for=cand; return True
        return False
```

> **Unifying idea:** consensus (Raft) makes N nodes agree on an ordered **replicated log** — a distributed write-ahead log (Module 15/10) committed by **majority quorum**, with **leader election** and **terms** to avoid split-brain (lesson 01). It's the mechanism behind strongly-consistent (CP — lesson 02) systems; you mostly *use* it (etcd/ZooKeeper/Spanner) rather than build it.

---

# 8. Representation

Raft's replicated log and cluster state (the agreed source of truth):
```
   Term 3, Leader = Node A. Cluster of 5 (A,B,C,D,E).
   Replicated LOG (identical order on a majority once committed):
     index:  1     2     3     4     5
     entry: x=1   y=2   x=5   z=9   w=7
     ✔committed (majority stored) up to index 4 ; index 5 replicating...
   NODE state:
     A: LEADER (term 3), log up to 5
     B,C: FOLLOWERS, log up to 5 (majority with A → index 5 will commit)
     D: FOLLOWER, log up to 4 (lagging, catching up)
     E: down
   → A majority (A,B,C) agree on the ordered log → consensus. E being down is tolerated (2 of 5 may fail).
     A partition isolating A,B,C from D,E: A,B,C (majority) keep committing; D,E cannot (CP — lesson 02).
```

---

# 9. Common Misconceptions

**❌ "Consensus lets all nodes stay available during any failure."**
✅ Consensus needs a **majority** alive to make progress. If a majority is lost (or partitioned away), the system **refuses to proceed** (unavailable) to stay consistent — the CP choice (lesson 02, Step 4). It tolerates a *minority* failing, not a majority.

**❌ "More nodes = more available."**
✅ More nodes = more fault tolerance but **slower** (bigger quorums → more coordination → higher latency, lesson 02 PACELC). And **even** counts waste a node (N=4 tolerates the same as N=3). Use small **odd** clusters (3 or 5) — Step 5.

**❌ "Two leaders can happen (split-brain)."**
✅ The **majority** requirement makes two leaders impossible in the same term (two majorities of N always overlap → can't both win). Terms detect and depose stale leaders (Sections 3–4, lesson 01).

**❌ "Consensus is just replication."**
✅ Replication copies data; **consensus** guarantees *agreement on order* and *safety* (committed entries survive leader changes) despite failures/partitions. It's replication + leader election + safety rules (Raft).

**❌ "You should use consensus for everything (it's the safe choice)."**
✅ Consensus is **expensive** (round trips to a majority → latency). Use it for coordination/strong consistency; **avoid it on the hot path** where availability/latency matter (AP systems use eventual consistency instead — Step 6, lesson 02).

**❌ "A returning stale leader causes chaos."**
✅ A stale leader (from a healed partition) sees a **higher term** and **steps down** (Section 4). Terms + majority guarantee only the current leader is authoritative — no divergence (lesson 01).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is consensus and why is it needed? (Agreement for strong consistency — lesson 02.)
2. What are the three node states in Raft?
3. Why does consensus require a majority?

**Intermediate**
4. Walk through Raft leader election.
5. Walk through log replication and when an entry commits.
6. Why do you use an odd number of nodes (3 or 5)? (Failure tolerance — Step 5.)

**Advanced**
7. How does Raft prevent split-brain (two leaders)? (Majority + terms — lesson 01.)
8. What happens during a partition, and how does it map to CAP/CP? (Lesson 02.)
9. How do committed entries survive a leader change (safety)?
10. Where is consensus used vs avoided, and why? (Coordination/CP vs hot-path AP — Step 6.)

---

# 11. Practice Questions

**Conceptual**
1. Why is consensus hard? List the distributed-systems challenges it must overcome (lesson 01).
2. Why does requiring a majority prevent split-brain and preserve committed entries?

**Reasoning**
3. A 5-node Raft cluster loses 2 nodes. Can it still commit writes? What if it loses 3?
4. During a 3-vs-2 partition, which side keeps working and why? (Lesson 02.)

**Numerical**
5. How many failures can a 7-node cluster tolerate? *(3 — majority = 4)*
6. Why is a 4-node cluster no more fault-tolerant than a 3-node one? *(both tolerate 1; majority is 3)*

**Design**
7. You need "exactly one instance runs this scheduled job across the fleet." What primitive and why? (Consensus-backed lock/leader election.)

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw Raft's state transitions (follower ↔ candidate ↔ leader) with the triggers.
2. Trace a write committing: client → leader → majority ACK → commit → apply.
3. Show a 5-node 3-vs-2 partition: which side commits, and what happens on heal.
4. Compute failure tolerance for N = 3, 5, 7 and explain why odd is preferred.

---

# 13. Programming Exercises (Python)

**1 — Majority/quorum helpers (the heart of consensus):**
```python
def majority(total): return total // 2 + 1
def can_elect_or_commit(count, total): return count >= majority(total)
for n in (3, 4, 5, 7):
    print(f"N={n}: majority={majority(n)}, tolerates {n - majority(n)} failures")
# N=3:maj2 tol1 ; N=4:maj3 tol1 ; N=5:maj3 tol2 ; N=7:maj4 tol3  → odd numbers best per node
```

**2 — Simplified leader election (Section 7) — run it:**
```python
class Node:
    def __init__(self, id): self.id=id; self.term=0; self.voted_for=None
    def request_vote(self, term, cand):
        if term > self.term and self.voted_for is None:
            self.term=term; self.voted_for=cand; return True
        return False
def elect(candidate, peers):
    candidate.term += 1; candidate.voted_for = candidate.id
    votes = 1 + sum(p.request_vote(candidate.term, candidate.id) for p in peers)
    return votes >= (len(peers)+1)//2 + 1     # majority?
a = Node("A"); peers = [Node("B"), Node("C"), Node("D"), Node("E")]
print("A becomes leader:", elect(a, peers))   # True (gets a majority of 5)
```

**3 — Commit-on-majority simulation:**
```python
def commit(entry, acks, total):
    return f"COMMIT {entry}" if acks >= total//2 + 1 else f"WAIT for majority ({acks}/{total})"
print(commit("x=5", acks=3, total=5))   # COMMIT (3 of 5)
print(commit("y=9", acks=2, total=5))   # WAIT (only 2 of 5)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Even-numbered cluster (wasted node):**
```
# ❌ running a 4-node consensus cluster thinking it's "more reliable" than 3
# ✅ both tolerate only 1 failure (majority=3); use 3 or 5 (odd) for best tolerance per node (Step 5)
```

**2 — Expecting availability when a majority is lost:**
```
# ❌ "3 of my 5 nodes died but the cluster should still accept writes"
# ✅ no majority (only 2 alive) → the cluster REFUSES writes to stay consistent (CP — lesson 02)
```

**3 — Rolling your own consensus:**
```
# ❌ hand-writing a "leader election" with timestamps/flags → subtle split-brain/data-loss bugs
# ✅ use a proven system (etcd/ZooKeeper) — consensus is notoriously easy to get wrong (Step 6)
```

**4 — Using consensus on the hot path:**
```
# ❌ requiring a Raft round-trip for every high-volume request → latency + availability suffer
# ✅ use consensus for coordination/strong-consistency needs; use eventual consistency (AP) for the
#    high-throughput hot path (lesson 02, Step 6)
```

---

# 15. Summary

- **Consensus** gets N nodes to **agree on an ordered log of commands** despite crashes, message loss, partitions, and no global clock (lesson 01) — the foundation of strongly-consistent (CP — lesson 02) systems.
- **Raft** (understandable consensus) has **leader election** (nodes are follower/candidate/leader; a candidate becomes leader with a **majority** of votes; **terms** detect stale leaders) and **log replication** (the leader appends commands and replicates; an entry **commits** once a **majority** store it → applied in order — essentially a majority-replicated write-ahead log, Module 15/10).
- The **majority (quorum)** requirement guarantees **one leader per term** (no split-brain — lesson 01) and that **committed entries survive** leader changes (overlapping majorities). It tolerates a **minority** failing; losing a majority → the system refuses writes (unavailable = the **CP** choice, lesson 02).
- Use an **odd** cluster (3 or 5) for best fault tolerance per node; more nodes = more tolerance but higher latency (lesson 02 PACELC). Consensus powers **etcd/ZooKeeper/Spanner** and leader election/locks — **use** proven systems; avoid consensus on the hot path (AP eventual consistency there — Step 6).

---

# 16. Key Takeaways

1. **Consensus = agreement on an ordered log despite failures** — the mechanism behind strongly-consistent (CP) systems (lesson 02).
2. **Majority quorums are the magic**: they prevent split-brain (one leader/term) and preserve committed entries — tolerating a minority failing but not a majority.
3. **Raft = leader election + log replication + terms** — a majority-replicated write-ahead log (Module 15/10) with safe leadership.
4. **Use odd, small clusters (3/5)**; more nodes trade latency for tolerance (lesson 02 PACELC).
5. **Use proven consensus systems (etcd/ZooKeeper/Spanner) for coordination/strong consistency; avoid consensus on the high-throughput hot path** — that's where AP/eventual consistency belongs (lesson 02).

---

# 17. Next Deep-Dive Connection

🎉 **Module 19 is now deep** — you understand the consistency tradeoffs (CAP/PACELC, lesson 02) and how CP systems actually **agree** despite failures (consensus/Raft, this lesson). That completes the distributed-systems theory beneath modern architectures.

Every system you've now designed — networked, databased, scaled, distributed — must be **secured**. A single vulnerability compromises it all, and security threads through every layer you've built.

Next: **Module 20 — [Security](../20%20-%20Security/)** deep-dives (cryptography in depth; web vulnerabilities & secure coding), where the crypto behind TLS (Module 14), the memory-safety attacks from the hardware layer (Module 5), and the injection defenses from databases (Module 15) come together as a discipline.

> **Distributed systems (Module 19) make multi-machine systems correct; security (Module 20) makes them safe.** Two modules from completing the entire deep-dive expansion.

---

## Answers to Section 11
- **Q3:** Losing 2 of 5 → 3 alive = a majority → **yes, it can still commit** (tolerates 2 failures). Losing 3 → only 2 alive, **no majority → it cannot commit** (refuses writes, unavailable — CP, lesson 02).
- **Q4:** The **3-node majority** side keeps electing a leader and committing (consistent + available); the **2-node minority** can't get a majority → refuses writes (unavailable) — CP (lesson 02). On heal, the 2 sync missed entries; no split-brain.
- **Q5:** 7 nodes → majority = 4 → tolerates **3** failures.
- **Q6:** N=4 majority = 3 → tolerates only **1** failure, same as N=3 (majority 2) — the extra node adds cost without more tolerance; that's why **odd** counts are preferred (Step 5).
- **Q7:** A **consensus-backed distributed lock / leader election** (etcd/ZooKeeper) — the majority elects a single holder, so exactly one instance runs the job; if it dies, another is elected (Step 3/6).
