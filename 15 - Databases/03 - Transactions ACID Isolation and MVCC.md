# Transactions, ACID, Isolation & MVCC in Depth — Keeping Data Correct

> **Deep-dive 03 of Module 15 ([Databases](./01%20-%20Databases.md)).** Lesson 01 introduced ACID; here we go deep on how databases keep data correct under concurrency and crashes — the write-ahead log, isolation levels, the anomalies they prevent, and MVCC. Prerequisites: Module 15 lessons 01–02, Module 9 (race conditions, lesson 02 primitives), Module 10 lesson 02 (journaling/WAL).

---

# 1. Definition

### What is a transaction?

A **transaction** is a group of database operations treated as a single, indivisible unit that either **fully completes or fully reverts** — even under concurrent access and crashes. The canonical example: transferring money = *debit account A* **and** *credit account B* — both must happen, or neither.

> **Recall (lesson 01):** databases guarantee **ACID** — Atomicity, Consistency, Isolation, Durability. Lesson 01 named them; this lesson opens *how each is implemented* and the subtle **isolation** tradeoffs.

> **New words:**
> - **Commit:** finalize a transaction — its changes become permanent and visible.
> - **Rollback / abort:** undo a transaction — as if it never happened.
> - **Isolation level:** how strongly concurrent transactions are shielded from each other's in-progress changes.
> - **Anomaly:** an incorrect result caused by concurrent transactions interfering (a database-level race — Module 9).

### Why do transactions exist?

Two hard realities make raw reads/writes unsafe:
1. **Concurrency (Module 9):** many clients read/write simultaneously. Without coordination, interleaved operations corrupt data — the same **race conditions** you saw with threads (Module 9), now across database clients (e.g., two withdrawals both seeing the old balance → overdraft).
2. **Failures (Module 10):** crashes/power loss can strike mid-operation, leaving data half-updated (a transfer that debited A but never credited B → money vanishes).

Transactions + ACID solve both: **atomicity** (all-or-nothing survives crashes) and **isolation** (concurrent transactions don't corrupt each other) turn unsafe interleavings and partial failures into correct, predictable behavior. This is *the* thing that makes a database more than a file (lesson 01).

> **Why a Software Engineer needs this:** you write transactional code constantly (payments, inventory, bookings). Understanding ACID prevents data-corruption bugs; understanding **isolation levels** lets you pick the right correctness-vs-performance tradeoff and avoid subtle anomalies (lost updates, phantom reads) that cause real money/inventory bugs. It's core backend correctness.

---

# 2. Real-world Analogy

### The "bank transfer with a ledger" analogy (ACID)

Transferring $100 from Alice to Bob at a bank:
- **Atomicity:** the teller records the debit *and* credit as one entry — if interrupted after debiting Alice but before crediting Bob, the whole thing is **voided** (rolled back). Money never half-disappears.
- **Consistency:** the bank's invariant ("total money is conserved; no negative balances") holds before and after — a transaction can't leave the books in an invalid state.
- **Isolation:** if two tellers process transfers on the same accounts at once, they don't see each other's *half-finished* work — it's as if the transfers happened one after another (no reading Alice's balance mid-transfer).
- **Durability:** once the teller says "done" (commit), it's written in permanent ink in the ledger — a power outage or crash can't erase a confirmed transfer.

The **ledger written before acting** (a journal) is how the bank recovers after an interruption — exactly the database **write-ahead log** (and Module 10 lesson 02's file-system journaling).

---

# 3. Internal Working

### Atomicity + Durability: the Write-Ahead Log (WAL) — ties to Module 10 lesson 02

The **same idea as file-system journaling** (Module 10 lesson 02): log the intended changes *before* applying them.
```
   BEGIN → write intended changes to the WAL (a sequential log) → fsync the WAL (durable, Module 10) →
           mark COMMITTED → then apply to the actual data pages.
   Recovery after a crash (Module 10 lesson 01 durability):
   • Committed-in-WAL but not fully applied → REDO (replay) → finish it → ATOMICITY + DURABILITY.
   • Not committed → UNDO/discard → as if it never happened → ATOMICITY.
   → Sequential WAL writes are fast (Module 10 lesson 03) and fsync makes commits durable.
```

### Isolation: the concurrency problem (Module 9 at the DB level)

Concurrent transactions can interfere, producing **anomalies** — database-level race conditions (Module 9):
```
   DIRTY READ:          T1 reads data T2 wrote but hasn't COMMITTED (T2 might roll back → T1 read garbage).
   NON-REPEATABLE READ: T1 reads a row twice; T2 commits an UPDATE in between → T1 sees different values.
   PHANTOM READ:        T1 runs a range query twice; T2 commits an INSERT matching the range in between
                        → new "phantom" rows appear.
   LOST UPDATE:         T1 and T2 both read X, both update based on the old value → one update is lost
                        (exactly Module 9's lost-update race — e.g., two withdrawals → overdraft).
   → Isolation LEVELS control which anomalies are prevented (stronger = fewer anomalies, slower).
```

### Isolation levels (the correctness-vs-performance dial)

```
   READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE
   (weaker/faster, more anomalies)                    (stronger/slower, fewer anomalies)

   Level             │ dirty read │ non-repeatable │ phantom │ notes
   ──────────────────┼────────────┼────────────────┼─────────┼───────────────────────────
   READ UNCOMMITTED  │ possible   │ possible       │ possible│ rarely used (unsafe)
   READ COMMITTED    │ prevented  │ possible       │ possible│ common default (Postgres, Oracle)
   REPEATABLE READ   │ prevented  │ prevented      │ possible*│ MySQL/InnoDB default (*MVCC blocks most)
   SERIALIZABLE      │ prevented  │ prevented      │ prevented│ as if transactions ran one-at-a-time (safest, slowest)
   → Choose the level that prevents the anomalies YOUR app actually cares about. Higher = more
     locking/conflict = lower concurrency (the tradeoff).
```

### How isolation is enforced: locking vs MVCC

```
   LOCKING: a transaction locks rows/ranges it reads/writes so others wait → strict isolation, but
        readers can BLOCK writers and vice versa → lower concurrency. Risk of DEADLOCK (Module 9!) —
        databases DETECT deadlock cycles and abort a victim (Module 9 lesson 03).
   MVCC (Multi-Version Concurrency Control): instead of locking for reads, keep MULTIPLE VERSIONS of
        each row. Each transaction sees a consistent SNAPSHOT (the versions committed as of its start).
        → READERS DON'T BLOCK WRITERS and writers don't block readers → high concurrency.
        Used by PostgreSQL, Oracle, MySQL/InnoDB. Old versions are cleaned up later (vacuum/GC-like).
   → MVCC is why modern databases scale well under mixed read/write load (lesson 01).
```

### Consistency: constraints + application invariants

```
   ACID's "Consistency" = the DB moves from one VALID state to another. Enforced by:
   • CONSTRAINTS: primary/foreign keys, UNIQUE, CHECK, NOT NULL (the DB rejects invalid data).
   • The APPLICATION's transaction logic (e.g., "don't allow a negative balance").
   → Atomicity + isolation + constraints together preserve invariants across concurrent, crash-prone use.
```

---

# 4. Step-by-Step Explanation

### Step 1 — A transaction, correctly (the money transfer)

```sql
   BEGIN;                                                   -- start transaction
     UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- debit Alice
     UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- credit Bob
   COMMIT;                                                   -- both apply, durably (WAL)
   -- If ANYTHING fails between BEGIN and COMMIT → ROLLBACK → neither change persists (atomicity).
   -- Isolation ensures no other transaction sees a state where Alice is debited but Bob isn't.
```

### Step 2 — Crash recovery via the WAL (atomicity + durability)

```
   Crash right after COMMIT (WAL says committed) but before data pages updated:
     → recovery REDOes the WAL entry → the transfer completes → durable + atomic. ✔
   Crash mid-transaction (no COMMIT in WAL):
     → recovery UNDOes/discards partial changes → as if it never happened → atomic. ✔
   → This is Module 10 lesson 02's journaling applied to database transactions.
```

### Step 3 — The lost-update anomaly (Module 9's race at the DB level)

```
   Two ATMs withdraw $100 from the same account (balance 100), no proper isolation:
   T1 reads balance=100 ─┐
   T2 reads balance=100 ─┤ both saw 100
   T1 writes 0           │
   T2 writes 0           ┘  → final balance 0, but TWO withdrawals happened → bank lost $100.
   → Identical to Module 9's lost-update race. Fix: use a transaction with sufficient isolation,
     or an atomic `UPDATE ... SET balance = balance - 100 WHERE balance >= 100` (single statement).
```

### Step 4 — Choosing an isolation level

```
   READ COMMITTED (common default): fine for most apps; prevents dirty reads. Non-repeatable/phantoms possible.
   REPEATABLE READ: use when a transaction reads the same data multiple times and needs stability.
   SERIALIZABLE: use for critical invariants (financial, inventory) where NO anomaly is acceptable —
        the DB guarantees results equivalent to running transactions one-at-a-time (may abort/retry on conflict).
   → Higher isolation = safer but more conflicts/aborts/locking → lower throughput. Pick per use case.
```

### Step 5 — Handling conflicts and retries (SERIALIZABLE / optimistic)

```
   Under SERIALIZABLE (or optimistic concurrency), the DB may ABORT a transaction that would violate
   isolation → your app gets a "serialization failure" → you RETRY the transaction.
   → Write transaction code to be RETRYABLE (idempotent-ish — Module 19): wrap in a retry loop.
   OPTIMISTIC concurrency: assume no conflict, check at commit (e.g., a version column); if changed,
   abort + retry. Great for low-contention workloads (fewer locks).
```

### Step 6 — Transactions across services (distributed — bridge to Module 19)

```
   A single-DB transaction is ACID. But a transaction spanning MULTIPLE services/databases can't
   easily be atomic (Module 19):
   • TWO-PHASE COMMIT (2PC): coordinator asks all to "prepare", then "commit" — but blocks if the
     coordinator crashes (fragile at scale).
   • SAGA: a sequence of local transactions, each with a COMPENSATING action to undo on failure —
     preferred in microservices (Module 18/19); gives eventual consistency, not strict ACID.
   → Within one database: ACID. Across services: sagas/2PC + idempotency (Module 19).
```

---

# 5. Visual Diagrams

### ACID at a glance

```
   ATOMICITY:   all steps happen or NONE (rollback on failure) — via WAL undo/redo (Module 10 l.02)
   CONSISTENCY: valid state → valid state (constraints + app logic)
   ISOLATION:   concurrent txns don't corrupt each other (locking or MVCC) — Module 9's races solved
   DURABILITY:  once committed, survives crashes — via WAL + fsync (Module 10 l.01/03)
```

### The lost-update race (Module 9) and its fix

```
   ❌ (no isolation):  T1 read 100 ─┐              ✅ atomic single statement:
                       T2 read 100 ─┤                UPDATE accounts
                       T1 write 0   │                SET balance = balance - 100
                       T2 write 0   ┘  → lost!       WHERE id=1 AND balance >= 100;
   both withdrawals succeeded, balance wrong        (the DB serializes the read-modify-write)
```

### MVCC: readers don't block writers

```
   Row X versions:  [v1: 100 (committed t=1)]  [v2: 50 (committed t=5)]
   Transaction A (started t=3): sees v1 (100) — a consistent SNAPSHOT, even as a writer creates v2.
   Transaction B (writer): creates v2 without blocking A's reads.
   → high concurrency: reads and writes proceed together; old versions cleaned up later (vacuum).
```

---

# 6. Examples

**E-commerce checkout:** a transaction decrements inventory, creates an order, and charges payment — all atomic (WAL), so a crash never sells stock without recording the order or charges without an order (Step 1/2).

**Overselling the last ticket:** two buyers hit "buy" on the last concert seat simultaneously; without proper isolation both succeed (lost-update, Step 3) → oversold. Fixed with SERIALIZABLE, a row lock, or an atomic conditional `UPDATE` (Step 3).

**Serialization failure retry:** under SERIALIZABLE, a conflicting transaction is aborted with a "could not serialize access" error; the app retries it and succeeds (Step 5) — normal, expected behavior at high isolation.

**MVCC keeps reports fast:** a long analytics query reads a consistent snapshot while thousands of writes proceed concurrently — no reader-writer blocking (Section 3) — a key reason PostgreSQL handles mixed workloads well.

---

# 7. Programming Connection

### Transactions in code (commit/rollback)
```python
import sqlite3
conn = sqlite3.connect("bank.db")
try:
    conn.execute("BEGIN")
    conn.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
    conn.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")
    conn.commit()          # both apply, durably (atomicity + durability)
except Exception:
    conn.rollback()        # any failure → undo everything (atomicity)
    raise
```

### Avoid the lost-update race — atomic conditional update (Step 3)
```python
# ❌ read-modify-write in the app races (Module 9): two clients both read the old balance
bal = conn.execute("SELECT balance FROM accounts WHERE id=1").fetchone()[0]
if bal >= 100:
    conn.execute("UPDATE accounts SET balance=? WHERE id=1", (bal - 100,))  # racy!
# ✅ let the DB do it atomically in ONE statement (the check + update can't interleave)
conn.execute("UPDATE accounts SET balance = balance - 100 WHERE id=1 AND balance >= 100")
```

### Set an isolation level (Postgres example)
```python
# import psycopg2
# conn.set_isolation_level(psycopg2.extensions.ISOLATION_LEVEL_SERIALIZABLE)
# On a serialization failure, catch it and RETRY the whole transaction (Step 5):
def run_txn_with_retry(fn, retries=3):
    for _ in range(retries):
        try:
            return fn()          # a function that does BEGIN...COMMIT
        except SerializationError:   # DB says "couldn't serialize" → retry
            continue
    raise RuntimeError("transaction failed after retries")
```

### Optimistic concurrency (version column — Step 5)
```sql
-- read version, then update only if it hasn't changed (no locks; abort+retry on conflict)
UPDATE items SET stock = stock - 1, version = version + 1
WHERE id = 5 AND version = 12;     -- 0 rows updated → someone else changed it → retry
```

> **Unifying idea:** transactions bring **atomicity/durability** (via the WAL — the same journaling as Module 10 lesson 02) and **isolation** (solving Module 9's races at the DB level, via locking or MVCC) — turning concurrent, crash-prone access into correct behavior. Choose the isolation level for your correctness needs, and write retryable transactions.

---

# 8. Representation

A transaction through the WAL, and MVCC row versions:
```
   WRITE-AHEAD LOG (sequential, fsync'd — Module 10 l.02/03):
     [txn 7 BEGIN][txn 7: acct1 -=100][txn 7: acct2 +=100][txn 7 COMMIT]
     ↑ crash after COMMIT → REDO to finish;  crash before → UNDO/discard (atomicity+durability)

   MVCC row versions for account #1 (readers see a consistent snapshot):
     [ version A: balance=100, committed by txn 3 ]
     [ version B: balance=0,   committed by txn 7 ]
     A transaction started before txn 7 committed still reads version A (100) — no blocking.
     Old versions garbage-collected later (vacuum) once no transaction needs them.
```

---

# 9. Common Misconceptions

**❌ "A successful INSERT/UPDATE is immediately permanent."**
✅ Only after **COMMIT** (durably, via WAL + fsync — Module 10). Uncommitted changes roll back on failure; an unsynced write can be lost on crash (lesson 01 / Module 10 lesson 01).

**❌ "Higher isolation is always better."**
✅ SERIALIZABLE is safest but slowest (more locking/conflicts/aborts → lower throughput). Pick the level that prevents the anomalies **your app** cares about (Step 4) — often READ COMMITTED suffices.

**❌ "Transactions eliminate all concurrency bugs automatically."**
✅ They eliminate them *at the isolation level you choose*. Read-modify-write in the **application** can still race (lost update) unless you use sufficient isolation or an **atomic single statement** (Step 3, Module 9).

**❌ "MVCC uses locks for reads."**
✅ MVCC lets readers see a **consistent snapshot** via multiple row versions — **readers don't block writers** (and vice versa). That's its whole advantage over pure locking (Section 3).

**❌ "ACID scales to transactions across many services."**
✅ Full ACID is a **single-database** guarantee. Across services you use **sagas** (compensating actions) or 2PC — accepting eventual consistency and needing idempotency (Module 19). Distributed transactions are hard (Step 6).

**❌ "Deadlocks can't happen with transactions."**
✅ Locking-based isolation can **deadlock** (transactions locking rows in opposite orders — Module 9 lesson 03). Databases **detect** the cycle and abort a victim; your app should **retry** (Step 5).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a transaction? What are commit and rollback?
2. What does ACID stand for? Explain each. (Lesson 01.)
3. Why do databases need transactions? (Concurrency + failures.)

**Intermediate**
4. How are atomicity and durability implemented? (Write-ahead log — Module 10 lesson 02.)
5. What are isolation levels, and what anomalies does each prevent?
6. What is the lost-update anomaly, and how do you prevent it? (Module 9.)

**Advanced**
7. What is MVCC and why does it improve concurrency (readers not blocking writers)?
8. Locking vs MVCC — tradeoffs; how do deadlocks arise and get resolved? (Module 9 lesson 03.)
9. What is a serialization failure, and how should application code handle it? (Retry.)
10. How do transactions work across multiple services? (2PC vs sagas — Module 19.)

---

# 11. Practice Questions

**Conceptual**
1. Explain how the WAL provides both atomicity and durability. (Module 10 lesson 02.)
2. Why is isolation a spectrum (levels) rather than on/off?

**Reasoning**
3. Two transactions read balance=100 and each subtract 100 with no isolation. Final balance and why it's wrong? (Module 9.)
4. Give the anomaly: T1 reads a row twice and gets different values because T2 committed an update between. *(non-repeatable read)*

**Design**
5. For a "buy the last ticket" operation, how do you prevent overselling? Give two approaches.
6. Under SERIALIZABLE your transaction gets a serialization error. What should your code do?

**Prediction**
7. Which isolation level prevents dirty reads but allows non-repeatable reads? *(READ COMMITTED)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write a money-transfer transaction with BEGIN/COMMIT/ROLLBACK and explain atomicity.
2. Draw the lost-update interleaving of two withdrawals and the atomic-statement fix.
3. Match each anomaly (dirty/non-repeatable/phantom/lost update) to the isolation level that prevents it.
4. Explain via WAL what recovery does for a crash (a) after COMMIT, (b) mid-transaction.

---

# 13. Programming Exercises (Python, sqlite3)

**1 — Transaction with rollback:**
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE acct(id INT, bal INT)")
db.execute("INSERT INTO acct VALUES (1,500),(2,0)")
try:
    db.execute("BEGIN")
    db.execute("UPDATE acct SET bal=bal-100 WHERE id=1")
    db.execute("UPDATE acct SET bal=bal+100 WHERE id=2")
    db.commit()
except Exception:
    db.rollback()
print(list(db.execute("SELECT * FROM acct")))   # [(1,400),(2,100)]
```

**2 — Prevent lost update with an atomic conditional statement:**
```python
db.execute("UPDATE acct SET bal = bal - 100 WHERE id=1 AND bal >= 100")
print("rows affected:", db.total_changes)   # the check+update happen atomically (no app-level race)
```

**3 — Simulate a retry loop for serialization failures:**
```python
class SerializationError(Exception): pass
def transfer():                     # imagine this runs BEGIN...COMMIT under SERIALIZABLE
    ...                             # may raise SerializationError on conflict
def run_with_retry(fn, retries=3):
    for attempt in range(retries):
        try: return fn()
        except SerializationError:
            print("conflict, retrying", attempt)
    raise RuntimeError("gave up")
```

---

# 14. Debugging Exercises (conceptual)

**1 — Read-modify-write race (lost update):**
```python
# ❌ read balance in the app, decide, then write → two clients race (Module 9)
bal = get_balance(id)
if bal >= amt: set_balance(id, bal - amt)
# ✅ atomic single statement OR a transaction with sufficient isolation (Step 3)
db.execute("UPDATE acct SET bal = bal - ? WHERE id=? AND bal >= ?", (amt, id, amt))
```

**2 — Assuming write = committed/durable:**
```python
db.execute("INSERT INTO orders ...")   # ❌ not durable until commit (and fsync — Module 10)
db.commit()                            # ✅ commit to make it atomic + durable
```

**3 — Ignoring serialization failures under high isolation:**
```python
# ❌ SERIALIZABLE transaction fails with a serialization error and the app crashes/gives up
# ✅ catch it and RETRY the whole transaction (Step 5) — these are expected at high isolation
```

**4 — Cross-service "transaction" that isn't atomic:**
```python
# ❌ charge_payment(); create_order()  across two services with no coordination → partial failure
# ✅ use a SAGA with compensating actions (refund on failure) + idempotency (Module 19)
```

---

# 15. Summary

- A **transaction** groups operations into an all-or-nothing unit with **ACID** guarantees — the thing that makes a database safe under **concurrency (Module 9)** and **crashes (Module 10)**.
- **Atomicity + Durability** come from the **Write-Ahead Log** (log intent → commit → apply; recover by REDO/UNDO) — the same journaling idea as Module 10 lesson 02, made durable with fsync (Module 10).
- **Isolation** prevents concurrency **anomalies** (dirty read, non-repeatable read, phantom, **lost update** — Module 9's races at the DB level). **Isolation levels** (READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE) trade correctness for performance — pick per app.
- Isolation is enforced by **locking** (strict but can block/deadlock — Module 9 lesson 03) or **MVCC** (multiple row versions → **readers don't block writers** → high concurrency; the modern default).
- **Consistency** = constraints + app logic keeping invariants valid. Write **retryable** transactions (serialization failures); across services use **sagas/2PC + idempotency** (Module 19), not single-DB ACID.

---

# 16. Key Takeaways

1. **Transactions + ACID keep data correct under concurrency and failure** — the core of what a database is (lesson 01).
2. **The WAL implements atomicity + durability** — the same "log before applying" idea as file-system journaling (Module 10 lesson 02).
3. **Isolation levels are a correctness-vs-performance dial** — prevent the anomalies your app cares about; don't default to SERIALIZABLE everywhere.
4. **App-level read-modify-write still races** (lost update — Module 9) — use atomic statements or sufficient isolation.
5. **MVCC (readers don't block writers) powers modern DB concurrency**; distributed transactions need sagas/2PC + idempotency (Module 19).

---

# 17. Next Deep-Dive Connection

🎉 **Module 15 is now deep** — you understand how databases *find* data fast (indexing/B-trees, lesson 02) and keep it *correct* under concurrency and crashes (transactions/ACID/MVCC, this lesson). That's the heart of persistent, reliable data storage.

The efficiency ideas here — B-trees (Module 17), and the concurrency correctness (Module 9) — connect to the algorithmic foundations. The next deep-dives sharpen those: the algorithms and data structures that power databases and everything else.

Next: **Module 16 — [Algorithms](../16%20-%20Algorithms/)** deep-dives (dynamic programming mastery; graph algorithms in depth), then **Module 17 — Data Structures** — the algorithmic core behind indexes (B-trees), query planning, and technical interviews.

> **Databases (Module 15) rely on B-trees (Module 17) and concurrency control (Module 9); algorithms & data structures (Modules 16-17) are the foundations beneath them all.** The Application layer's deep-dives continue toward the algorithmic core.

---

## Answers to Section 11
- **Q3:** Both read 100, both write 0 → final **0**, but two $100 withdrawals occurred (should be −100 total / one rejected). It's a **lost update** (Module 9): the interleaved read-modify-write lost one update. Fix: atomic conditional statement or sufficient isolation.
- **Q4:** **Non-repeatable read** — the same row read twice returns different values because another transaction committed an update in between (prevented by REPEATABLE READ and above).
- **Q5:** (1) SERIALIZABLE isolation (or a row lock: `SELECT ... FOR UPDATE`); (2) an atomic conditional statement `UPDATE tickets SET sold=sold+1 WHERE id=? AND sold < capacity` — the DB serializes the check+update so only one buyer succeeds.
- **Q6:** Catch the serialization failure and **retry the entire transaction** (Step 5) — these are expected at high isolation; make the transaction retryable.
- **Q7:** **READ COMMITTED** — prevents dirty reads but still allows non-repeatable reads and phantoms.
