# Caching & Scaling Patterns in Depth — Making Systems Fast and Big

> **Deep-dive 02 of Module 18 ([System Design](./01%20-%20System%20Design.md)).** Lesson 01 surveyed the building blocks; here we go deep on the two most important levers — **caching** (make it fast) and **scaling** (make it big) — as concrete patterns. Prerequisites: Module 18 lesson 01, Module 7 (caching/locality), Module 15 (databases/replicas/sharding), Module 14 (networking/latency).

---

# 1. Definition

### What are caching and scaling patterns?

- **Caching patterns** are standard ways to store copies of hot data closer/faster so most requests avoid the slow path (recompute or database hit). Recall the cache idea from Module 7 (CPU cache) — the *same principle* applied at every layer of a system.
- **Scaling patterns** are standard ways to handle more load/data than one machine can: **horizontal scaling** (add machines), **load balancing**, **stateless services**, **read replicas**, and **sharding** (Module 15).

> **Recall (lesson 01):** caching is the top performance lever (the hard part is invalidation); scale **horizontally** (needs statelessness + a load balancer); databases scale via **replicas** and **sharding** (Module 15). This lesson opens the concrete patterns and their tradeoffs.

> **New words:**
> - **Cache hit/miss:** whether the requested data was in the cache (Module 7).
> - **Cache invalidation:** removing/updating stale cache entries when the source changes.
> - **Shard:** a partition of data living on its own server (Module 15).
> - **Hot key/partition:** a single item/shard receiving disproportionate traffic.

### Why do these patterns matter?

A design that works for 100 users collapses at 10 million: the database saturates, latency spikes, one machine can't hold the data or the traffic (lesson 01). **Caching** cuts latency and offloads the database (most reads are repeats); **scaling** spreads load and data across machines so the system grows with demand. These are *the* two levers that turn a prototype into a system serving millions — and both are heavily tested in system-design interviews.

> **Why a Software Engineer needs this:** almost every performance/scaling problem is solved with a caching or scaling pattern. Knowing the patterns (cache-aside, write-through, CDN; replicas, sharding, consistent hashing) and their tradeoffs (staleness, hot keys, rebalancing) lets you design systems that are fast, big, and reliable — the core of senior system design (lesson 01) and real backend work.

---

# 2. Real-world Analogy

### Caching: the "barista's pre-made popular drinks" analogy

A busy café (your service) gets the same orders constantly (hot data). Instead of brewing each from scratch (hitting the slow database), the barista **pre-makes the popular drinks and keeps them on the counter** (a cache) — most customers get served instantly (cache hit). Only unusual orders go to the full brewing process (cache miss → database). The catch: if the recipe changes, the pre-made batch is now **stale** (cache invalidation) — the café must discard/refresh it, or customers get the old drink. And the counter is small (limited cache), so old drinks are cleared to make room (eviction — LRU, Module 7/17).

### Scaling: the "one cashier → many checkout lanes" analogy

One cashier (a single server) handles a few customers, but a crowd forms a huge line. You **add more checkout lanes** (horizontal scaling) and a **greeter directing customers to the shortest lane** (load balancer). For this to work, any lane must handle any customer — no lane keeps a customer's private cart behind the counter (**stateless**; the cart lives in a shared locker = shared cache/DB). If one store isn't enough, you open **branches by neighborhood** (sharding by key), and a **directory** tells customers which branch has their account (consistent hashing / routing).

---

# 3. Internal Working

### The caching hierarchy (Module 7's idea, system-wide)

Caching appears at *every* layer — each absorbs load so the slow layer (DB/disk) is rarely hit:
```
   Browser cache → CDN (edge, near users — Module 14) → app in-memory cache → distributed cache
   (Redis/Memcached) → database → disk
   fast/close ─────────────────────────────────────────────────────────────▶ slow/far
   → Each layer serves what it can; a request only falls through to the next on a miss. This is
     literally Module 7's CPU-cache hierarchy applied to a whole distributed system.
```

### Caching patterns (how the app and cache interact)

```
   CACHE-ASIDE (lazy loading — most common): app checks cache; on MISS, reads DB, then STORES in cache.
        + simple, only caches what's used.  − first request is slow (miss); risk of stale data.
   READ-THROUGH: the cache itself loads from the DB on a miss (app talks only to the cache).
   WRITE-THROUGH: writes go to cache AND DB synchronously → cache always fresh, but writes slower.
   WRITE-BACK (write-behind): write to cache, flush to DB later → fast writes, risk of data loss on crash.
   → Cache-aside is the default; choose write-through/back based on freshness vs write-latency needs.
```

### Cache invalidation (the hard problem)

> "There are only two hard things in CS: cache invalidation and naming things." When the source data changes, cached copies become **stale**. Strategies:
```
   TTL (time-to-live): entries expire after N seconds → simple, bounded staleness (eventual freshness).
   WRITE INVALIDATION: on a DB write, delete/update the affected cache entry → fresher, more complex.
   VERSIONING: cache keys include a version; a new version means old entries are naturally bypassed.
   → Tradeoff: aggressive caching = faster but staler; strict invalidation = fresher but more work.
   → A stale cache serves WRONG data; an unbounded cache runs out of memory (evict via LRU — Module 17).
```

### Horizontal scaling + statelessness (lesson 01, deepened)

```
   HORIZONTAL: add identical app-server instances behind a LOAD BALANCER (round-robin/least-connections).
   For ANY server to handle ANY request, servers must be STATELESS: no per-user state in local memory
   (session/cart lives in a shared cache/DB — lesson 01). Then you can add/remove servers freely
   (autoscaling — Module 21) and one server's crash doesn't lose a user's session.
   → Statelessness is the ENABLER of horizontal scaling — the single most important design property.
```

### Database scaling: replicas & sharding (Module 15, deepened)

```
   READ REPLICAS: copy data to extra DB servers; writes → primary, reads → replicas (most apps are
        read-heavy). Replicas lag slightly (replication lag → eventual consistency — Module 19).
   SHARDING (partitioning): split data across servers by a SHARD KEY (e.g., user_id).
        + handles more data/writes than one machine.  − cross-shard queries/joins are hard; rebalancing
          on adding a shard is painful; a bad key → HOT SHARD (uneven load).
   CONSISTENT HASHING: map keys to shards on a ring so adding/removing a shard moves MINIMAL data
        (vs naive `hash % N` which remaps almost everything when N changes). Used by caches/DBs at scale.
```

### Message queues & async (decouple + absorb spikes — lesson 01)

```
   Put slow/bursty work (emails, video encode, notifications) on a QUEUE (Kafka/RabbitMQ/SQS); WORKERS
   process it asynchronously. Benefits: smooth traffic spikes (buffer), decouple components, retries,
   keep user-facing requests fast (Module 9's concurrency at system scale).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Cache-aside, the workhorse pattern

```
   get(key):
     value = cache.get(key)
     if value is not None: return value              # CACHE HIT (fast — skip the DB)
     value = db.query(key)                            # CACHE MISS → slow path
     cache.set(key, value, ttl=300)                   # populate cache (with TTL invalidation)
     return value
   → Most reads become hits; the DB is hit only on misses. First access per key is slow (miss).
```

### Step 2 — Choosing an invalidation strategy

```
   Data that tolerates slight staleness (product listings, feeds) → TTL (e.g., 60-300s). Simple.
   Data that must be fresh after a change (a user's own profile) → WRITE INVALIDATION (delete the
        cache entry on update).
   Read-mostly, rarely changing (config) → long TTL or version the key.
   → Match staleness tolerance to the invalidation strategy (Section 3). No caching → slow; wrong
     invalidation → users see stale/incorrect data (a real, subtle bug class).
```

### Step 3 — Scaling reads (the common case)

```
   Most systems are READ-HEAVY (e.g., 100:1 reads:writes — lesson 01 estimation). Scale reads by:
   1. CACHING (cache-aside + Redis + CDN for static — Module 14) → serve most reads from cache.
   2. READ REPLICAS (Module 15) → spread remaining reads across DB copies.
   → Writes still go to the primary; if writes also exceed one machine → shard (Step 4).
```

### Step 4 — Scaling writes/data (sharding)

```
   When data or write volume exceeds one DB: SHARD by a key (e.g., user_id).
   • Choose a shard key that spreads load EVENLY (avoid hot shards — e.g., don't shard by "country"
     if one country dominates).
   • Use CONSISTENT HASHING so adding a shard moves minimal data (Section 3).
   • Accept that cross-shard queries/joins are hard → denormalize or query per-shard and merge.
   → Sharding adds significant complexity — do it only when replicas + caching aren't enough (lesson 01).
```

### Step 5 — Handling hot keys/partitions

```
   A single viral item (a celebrity's post, a flash-sale product) gets disproportionate traffic → a
   HOT KEY overwhelms one cache node or shard.
   Fixes: replicate the hot key across nodes; add an extra local cache layer; split the key
   (e.g., counter sharding: keep N sub-counters and sum them); rate-limit (lesson 01).
   → Hot spots break naive even-distribution assumptions — a classic scaling gotcha.
```

### Step 6 — Reliability while scaling (no single point of failure — lesson 01)

```
   Scaling out also improves reliability IF there's no SPOF: redundant load balancers, replicated
   caches/DBs, multiple app instances, multi-AZ (Module 21/19). Add recovery patterns: timeouts,
   retries with backoff (Module 14), circuit breakers, graceful degradation (serve stale cache if the
   DB is down). → Scale AND survive failure together (lesson 01's reliability + Module 19).
```

---

# 5. Visual Diagrams

### The caching hierarchy (request falls through on misses)

```
   request → [browser cache] → [CDN] → [app cache] → [Redis] → [database] → [disk]
                  hit? serve      hit? serve   hit? serve  hit? serve   (slow path)
   → each layer absorbs load; only misses fall through. (Module 7's hierarchy, system-wide.)
```

### Horizontal scaling with a load balancer

```
   [users] → [LOAD BALANCER] → [app1][app2][app3]  (STATELESS → add/remove freely, autoscale)
                                   │      │
                              [Redis cache]   [primary DB → read replicas / shards]
                                              [queue → workers] (async slow work)
```

### Sharding + consistent hashing

```
   NAIVE hash % N:  add a shard (N→N+1) → almost ALL keys remap → massive data movement. Bad.
   CONSISTENT HASHING (ring): keys and shards placed on a ring; a key goes to the next shard clockwise.
        Adding/removing a shard only moves the keys between it and its neighbor → MINIMAL movement.
```

---

# 6. Examples

**Cache-aside cutting DB load:** a product page hit 10,000×/sec reads from Redis (cache hit) instead of the database; only cache misses (rare, after a TTL expiry) query the DB — the DB load drops ~100× (Step 1). The top real-world scaling win (lesson 01).

**CDN for static assets:** images/CSS/JS served from a CDN edge near users (Module 14) — cutting latency and offloading origin servers (Section 3). Netflix/YouTube depend on this.

**Read replicas for a read-heavy app:** a social feed sends writes to the primary and spreads the 100× reads across replicas (Step 3) — replicas lag slightly (eventual consistency, Module 19), acceptable for a feed.

**Hot-key flash sale:** everyone hits the same product at 10am; that key is replicated across cache nodes and inventory uses counter-sharding to avoid one node melting down (Step 5).

---

# 7. Programming Connection

### Cache-aside with TTL (the workhorse — Step 1)
```python
import redis, json, time
cache = redis.Redis()
def get_user(uid):
    key = f"user:{uid}"
    cached = cache.get(key)
    if cached:                                   # CACHE HIT → skip DB (fast, Module 7 idea)
        return json.loads(cached)
    user = db_query("SELECT * FROM users WHERE id=%s", uid)   # MISS → DB (Module 15)
    cache.setex(key, 300, json.dumps(user))      # store with 300s TTL (invalidation)
    return user
```

### Write invalidation (keep the cache fresh — Step 2)
```python
def update_user(uid, data):
    db_execute("UPDATE users SET ... WHERE id=%s", uid)   # write to source of truth
    cache.delete(f"user:{uid}")                            # ✅ invalidate stale cache entry
    # next read repopulates the cache with fresh data (cache-aside)
```

### Statelessness enables scaling (lesson 01 — Section 3)
```python
# ❌ session in local server memory → requests must stick to one server (breaks horizontal scaling)
sessions = {}
# ✅ session in shared Redis → ANY server handles ANY request → add/remove servers freely
cache.setex(f"session:{token}", 3600, user_id)
```

### Consistent hashing (minimal data movement on resize — Section 3)
```python
import hashlib, bisect
class ConsistentHash:
    def __init__(self, nodes, replicas=100):
        self.ring = {}; self.keys = []
        for node in nodes:
            for r in range(replicas):                        # virtual nodes for even spread
                h = int(hashlib.md5(f"{node}:{r}".encode()).hexdigest(), 16)
                self.ring[h] = node; bisect.insort(self.keys, h)
    def get_node(self, key):
        h = int(hashlib.md5(key.encode()).hexdigest(), 16)
        i = bisect.bisect(self.keys, h) % len(self.keys)      # next node clockwise on the ring
        return self.ring[self.keys[i]]
ch = ConsistentHash(["cache1", "cache2", "cache3"])
print(ch.get_node("user:42"))   # adding a 4th node later moves only ~1/4 of keys, not all
```

> **Unifying idea:** caching (Module 7's principle at every layer) makes systems fast by serving hot data from close/fast stores; scaling (stateless horizontal + load balancing + replicas/sharding + consistent hashing) makes them big by spreading load and data. Together — plus async queues and no-SPOF reliability — they turn a prototype into a system serving millions (lesson 01).

---

# 8. Representation

A request's path through caching and scaling layers (annotated with the module each draws on):
```
   [User] → DNS + CDN (Module 14: static assets served near the user)
      │
   [Load Balancer] (redundant — no SPOF, lesson 01) → picks a STATELESS app server
      │
   app checks [Redis cache] ── HIT → return fast (Module 7 idea)
      │ MISS
   [DB primary] ← writes ;  [read replicas] ← reads (Module 15) ;  [shards] for huge data
      │
   slow/bursty work → [message queue] → [workers] (async, Module 9)
   Every layer either serves the request or spreads/absorbs load. Caching + scaling patterns throughout.
```

---

# 9. Common Misconceptions

**❌ "Just add a bigger server (vertical scaling)."**
✅ Vertical scaling hits a ceiling and is a single point of failure. Real scale is **horizontal** (many stateless servers + load balancer — Section 3, lesson 01).

**❌ "Caching is easy — cache everything."**
✅ The hard part is **invalidation** (stale data serves wrong results) and eviction (unbounded caches run out of memory — LRU, Module 17). Match caching/TTL to how stale the data may safely be (Step 2).

**❌ "Sharding is the first thing to do when the DB is slow."**
✅ Try **caching** and **read replicas** first (Step 3) — most systems are read-heavy. Sharding adds major complexity (cross-shard queries, hot shards, rebalancing) — do it only when needed (Step 4, lesson 01).

**❌ "Data is spread evenly across shards automatically."**
✅ A bad **shard key** creates **hot shards/keys** (uneven load — Step 5). Choose a key that distributes evenly; use consistent hashing + hot-key mitigation.

**❌ "`hash % N` is fine for distributing keys across N cache nodes."**
✅ When N changes (add/remove a node), `hash % N` remaps almost **all** keys → cache stampede. **Consistent hashing** moves minimal data (Section 3).

**❌ "Scaling out automatically makes the system reliable."**
✅ Only if there's **no single point of failure** and you add recovery patterns (redundancy, timeouts, retries, circuit breakers — Step 6, lesson 01/Module 19). Otherwise a shared component still takes everything down.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is caching and why does it help? (Module 7 idea at system scale.)
2. Vertical vs horizontal scaling — differences and why horizontal wins for scale.
3. Why must app servers be stateless to scale horizontally?

**Intermediate**
4. Explain cache-aside, write-through, and write-back — tradeoffs.
5. Why is cache invalidation hard? Name strategies (TTL, write invalidation, versioning).
6. Read replicas vs sharding — what problem does each solve? (Module 15.)

**Advanced**
7. What is consistent hashing and why is it better than `hash % N`?
8. What is a hot key/shard and how do you mitigate it?
9. How do message queues help scale (decoupling, spike absorption)? (Module 9.)
10. How do you scale AND stay reliable (no SPOF, recovery patterns)? (Module 19.)

---

# 11. Practice Questions

**Conceptual**
1. Explain the caching hierarchy and how it mirrors Module 7's CPU cache.
2. Why is statelessness the enabler of horizontal scaling?

**Reasoning**
3. Your DB is overloaded by reads. List three techniques, in the order you'd try them.
4. After adding a cache node, your hit rate collapses. What likely happened and the fix?

**Design**
5. Design caching + scaling for a read-heavy product-catalog service (100:1 reads:writes).
6. A viral post overwhelms one cache node. How do you handle the hot key?

**Tradeoff**
7. When would you shard, and what complexity does it introduce?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the caching hierarchy (browser → CDN → app → Redis → DB) and mark where a miss falls through.
2. Write pseudocode for cache-aside read + write invalidation.
3. Explain why `hash % N` remaps most keys when N changes, and how consistent hashing fixes it.
4. Give a good and a bad shard key for a social app, and why.

---

# 13. Programming Exercises (Python)

**1 — Cache-aside with hit/miss counting + TTL:**
```python
import time
_db = {i: f"user{i}" for i in range(1000)}
def slow_db_get(k): time.sleep(0.005); return _db[k]   # simulate slow DB
cache, TTL, hits, misses = {}, 5, 0, 0
def get(k):
    global hits, misses
    now = time.time()
    if k in cache and now - cache[k][1] < TTL:
        hits += 1; return cache[k][0]                  # HIT
    misses += 1
    v = slow_db_get(k); cache[k] = (v, now); return v   # MISS → DB → populate
for _ in range(100): get(1)
print("hits:", hits, "misses:", misses)                 # 1 miss, 99 hits (cache-aside win)
```

**2 — Consistent hashing (Section 7) — observe minimal remapping:**
```python
# (use ConsistentHash from Section 7)
ch3 = ConsistentHash(["c1","c2","c3"])
keys = [f"user:{i}" for i in range(1000)]
before = {k: ch3.get_node(k) for k in keys}
ch4 = ConsistentHash(["c1","c2","c3","c4"])              # add a node
moved = sum(1 for k in keys if before[k] != ch4.get_node(k))
print(f"{moved}/1000 keys moved")                        # ~1/4, NOT ~all (vs hash % N)
```

**3 — LRU eviction (bounded cache — Module 17):**
```python
from collections import OrderedDict
class LRUCache:
    def __init__(self, cap): self.cap = cap; self.d = OrderedDict()
    def get(self, k):
        if k not in self.d: return None
        self.d.move_to_end(k); return self.d[k]
    def put(self, k, v):
        self.d[k] = v; self.d.move_to_end(k)
        if len(self.d) > self.cap: self.d.popitem(last=False)   # evict least-recently-used
c = LRUCache(2); c.put(1,"a"); c.put(2,"b"); c.get(1); c.put(3,"c")   # evicts key 2
print(c.get(2))   # None (evicted)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Stateful server breaks scaling:**
```python
# ❌ session in local memory → second server doesn't have it → random logouts (lesson 01)
# ✅ store sessions in shared Redis → any server serves any request (Section 3)
```

**2 — Stale cache serving wrong data:**
```python
# ❌ cache with no TTL/invalidation → users see old data after an update
cache.set(key, value)                 # never expires, never invalidated
# ✅ set a TTL and/or delete the key on write (Step 2)
cache.setex(key, 300, value)           # and cache.delete(key) on update
```

**3 — `hash % N` cache stampede on resize:**
```python
# ❌ mapping keys with hash % N; adding a node remaps ~all keys → mass misses → DB overload
# ✅ consistent hashing → only ~1/N keys move on resize (Section 3)
```

**4 — Premature sharding:**
```
# ❌ sharding a modest DB from day one → huge complexity (cross-shard queries, rebalancing) for no gain
# ✅ cache + read replicas first; shard only when a single primary truly can't cope (Step 3-4, lesson 01)
```

---

# 15. Summary

- **Caching** applies Module 7's principle at every layer (browser → CDN → app → Redis → DB): serve hot data from close/fast stores so the slow path (DB/disk) is rarely hit. **Cache-aside** is the default; write-through/write-back trade freshness vs write latency. **Invalidation** (TTL / write-invalidation / versioning) is the hard part — stale caches serve wrong data.
- **Scaling** is **horizontal** (add stateless app servers behind a load balancer — statelessness is the key enabler), plus **read replicas** and **sharding** for the database (Module 15). **Consistent hashing** moves minimal data on resize (vs `hash % N`).
- **Hot keys/shards** break even-distribution assumptions → replicate/split/rate-limit. **Message queues** decouple and absorb spikes (Module 9). Scaling must pair with **no-SPOF reliability** + recovery patterns (timeouts/retries/circuit breakers — Module 14/19).
- Order of attack: **cache → read replicas → shard** (most systems are read-heavy; shard last, it's the most complex).

---

# 16. Key Takeaways

1. **Caching is the top performance lever** — but **invalidation** (and eviction/LRU) is what makes it hard; match TTL/strategy to staleness tolerance.
2. **Statelessness enables horizontal scaling** — keep session/state in a shared cache/DB so any server handles any request.
3. **Scale reads with caching + replicas; scale writes/data with sharding** — and shard *last* (it's the most complex).
4. **Consistent hashing** avoids mass key remapping on resize; **hot keys** need special mitigation.
5. **Scaling ≠ reliability** — combine with no-SPOF redundancy and recovery patterns (Module 19).

---

# 17. Next Deep-Dive Connection

You now have the patterns to make a system fast (caching) and big (scaling). The best way to cement them is to **apply them end-to-end** to concrete systems — the classic system-design interview questions — reasoning through requirements, estimation, data model, caching, and scaling together.

Next: **[03 - Case Studies: URL Shortener, News Feed, Chat](./03%20-%20System%20Design%20Case%20Studies.md)** — walking three canonical designs through the full process (lesson 01's steps), applying the caching and scaling patterns from this lesson, plus databases (Module 15), networking (Module 14), and the reliability/estimation from lesson 01.

> **This lesson gave the patterns (caching, scaling); the next applies them to real systems.** The System Design deep-dives conclude with case studies — the heart of senior interviews.

---

## Answers to Section 11
- **Q3:** (1) **Cache** hot reads (cache-aside + Redis + CDN — biggest win, Module 7 idea); (2) add **read replicas** (Module 15) to spread remaining reads; (3) as a last resort, **shard** if writes/data also exceed one machine (Step 3-4).
- **Q4:** You likely used **`hash % N`** — adding a node changed N, remapping almost all keys → cache misses everywhere (stampede). Fix: **consistent hashing** so only ~1/N keys move (Section 3).
- **Q5:** CDN + browser cache for static; cache-aside in Redis for catalog reads (long-ish TTL since catalogs change slowly); read replicas for the rest; write invalidation on product updates; stateless app servers behind a load balancer; queue for slow work.
- **Q6:** Replicate the hot key across multiple cache nodes; add a local (in-process) cache layer; split the key (counter sharding for counts); optionally rate-limit — so one node isn't overwhelmed (Step 5).
- **Q7:** Shard when data volume or write throughput exceeds one machine (after caching + replicas aren't enough). Complexity: cross-shard queries/joins, choosing a good shard key (avoid hot shards), and rebalancing on adding shards (use consistent hashing) — Step 4.
