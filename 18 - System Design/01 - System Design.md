# System Design — Building Systems That Scale

> **Module 18 of the [ROADMAP](../ROADMAP.md).** Prerequisites: **all prior modules** — this is where they combine. Especially [Networking](../14%20-%20Networking/), [Databases](../15%20-%20Databases/), [Memory Hierarchy](../07%20-%20Memory%20Hierarchy/), [Processes and Threads](../09%20-%20Processes%20and%20Threads/), and [Algorithms/Data Structures](../16%20-%20Algorithms/). Begins the integrative Systems layer.

---

# 1. Definition

### What is system design?

**System design** is the practice of architecting software systems — choosing and connecting components (servers, databases, caches, queues, load balancers) — to meet requirements for **scale, reliability, performance, and cost**.

Where earlier modules asked *"how does one machine work?"*, system design asks *"how do we make many machines serve millions of users reliably and affordably?"*

> **Key idea:** system design is about **tradeoffs at scale**. There's rarely one right answer — you balance latency vs throughput, consistency vs availability, simplicity vs flexibility, and cost vs performance, guided by the specific requirements.

### Why does system design matter?

A program that works for 10 users often collapses at 10 million: the database overloads, memory runs out, latency spikes, one crash takes everything down. Scaling isn't automatic — it requires deliberate architecture: spreading load across machines, caching hot data, handling failures gracefully, and keeping data consistent.

> **Why a Software Engineer needs this:** senior roles and interviews at top companies (Google, Amazon, Microsoft) center on system design. It's the skill of turning a feature idea into a real, scalable, reliable architecture — and it *integrates every fundamental you've learned*: CPU/memory limits (Modules 5–7), OS concurrency (8–9), networking (14), databases (15), and algorithms/structures (16–17).

---

# 2. Real-world Analogy

### The "growing restaurant" analogy

You open a tiny restaurant (one server + one database):
- **10 customers/night:** one chef, one waiter, one cash register — fine.
- **1,000 customers/night:** the single chef can't cope. You **scale**:
  - Hire more chefs (**horizontal scaling** — add machines) rather than one superhuman chef (**vertical scaling** — a bigger machine, which has limits).
  - Add a **host who seats people at free tables** (**load balancer** — distributes requests).
  - Pre-make popular dishes (**caching** — keep hot results ready).
  - Take orders on tickets processed in the kitchen asynchronously (**message queue** — decouple slow work).
  - Keep a **backup chef and register** so one sick chef doesn't close the restaurant (**redundancy / no single point of failure**).
  - Split the menu across specialized kitchens (**sharding / microservices**).

Every scaling technique in this module maps to running this busy restaurant. **Scaling is about removing bottlenecks and surviving failures.**

---

# 3. Internal Working

### Vertical vs horizontal scaling

```
   VERTICAL (scale up):   one bigger machine — more CPU/RAM (Modules 5–7).
        + simple, no code changes    − hard ceiling (biggest machine), single point of failure, costly
   HORIZONTAL (scale out): many machines working together.
        + near-unlimited, fault-tolerant   − needs load balancing, statelessness, coordination (Module 19)
   → Real large systems scale HORIZONTALLY. This is the central shift of system design.
```

### The building blocks of a scalable system

```
                          ┌──────────────┐
   users ───────────────▶ │ LOAD BALANCER │  distributes requests across servers
                          └──────┬────────┘
              ┌──────────────────┼──────────────────┐
         ┌────▼────┐        ┌────▼────┐        ┌────▼────┐
         │ Server 1│        │ Server 2│        │ Server 3│   ← STATELESS app servers
         └────┬────┘        └────┬────┘        └────┬────┘     (add more to scale)
              └──────────┬───────┴──────────────────┘
                    ┌────▼─────┐     ┌──────────────┐
                    │  CACHE   │     │ MESSAGE QUEUE │  async/slow work (email, video encode)
                    │ (Redis)  │     └──────┬────────┘
                    └────┬─────┘            ▼
                    ┌────▼──────────────────────────┐   ┌──────────┐
                    │  DATABASE (primary + replicas, │   │  WORKERS │  process queue jobs
                    │  maybe sharded — Module 15)     │   └──────────┘
                    └────────────────────────────────┘
```

### Why statelessness enables horizontal scaling

If an app server stores user session data **in its own memory**, requests must always return to that *same* server — you can't freely add/remove servers. **Stateless** servers keep no per-user state locally (session lives in a shared cache/DB), so *any* server can handle *any* request. This lets the load balancer spread traffic freely and lets you add/remove servers on demand (autoscaling — Module 21).

### Caching — the biggest performance lever (built on Module 7)

Caching is the **same idea as CPU cache (Module 7)**, applied at every layer: keep hot data close/fast to avoid slow recomputation or database hits.
```
   Client cache (browser) → CDN (edge, Module 14) → app in-memory cache →
   distributed cache (Redis) → database
   Each layer serves what it can so the slow layer (DB/disk) is hit rarely.
```
> **The hard part is invalidation:** when the underlying data changes, stale cache entries must be updated/expired. "There are only two hard things in CS: cache invalidation and naming things." Strategies: TTL (expire after N seconds), write-through, cache-aside.

### Databases at scale (built on Module 15)

```
   READ REPLICAS: copy data to extra DB servers to serve reads (most apps are read-heavy).
                  Writes go to the primary; reads spread across replicas.
   SHARDING:      split data across DBs by a key (users A–M / N–Z) to handle more
                  data/writes than one machine can. Adds cross-shard query complexity.
   DENORMALIZATION / caching: trade storage/consistency for read speed (Module 15).
```

### Message queues — decoupling and absorbing spikes

> **New word — "message queue" (Kafka, RabbitMQ, SQS):** a buffer between producers and consumers. A web request drops a job ("send this email", "encode this video") on the queue and returns immediately; **worker** processes handle it asynchronously.
```
   Benefits: decouples components, smooths traffic spikes (buffer), enables retries,
   lets slow work not block fast requests. (Concurrency at system scale — Module 9.)
```

---

# 4. Step-by-Step Explanation

### Step 1 — The system-design process (how to approach any design)

```
   1. CLARIFY REQUIREMENTS: functional (what it does) + non-functional (scale, latency,
      availability). Ask: how many users? reads vs writes? acceptable latency?
   2. ESTIMATE (back-of-envelope): QPS (queries/sec), storage, bandwidth. (Step 2)
   3. DEFINE the API and data model (Modules 14, 15).
   4. SKETCH a high-level architecture (the building blocks above).
   5. DEEP-DIVE bottlenecks: database, cache, hot keys, single points of failure.
   6. ADDRESS scale & reliability: replication, sharding, load balancing, failover.
   7. DISCUSS tradeoffs: consistency vs availability, cost, complexity.
```

### Step 2 — Back-of-envelope estimation (a core skill)

Rough numbers drive architecture. Example: a URL shortener with 100M new links/month:
```
   Writes: 100M/month ÷ (30×86400s) ≈ 40 writes/sec  → modest
   Reads:  assume 100:1 read:write → ~4,000 reads/sec → needs caching + replicas
   Storage: 100M links/month × 500 bytes × 12 months ≈ 600 GB/year → fits, plan growth
   → These numbers tell you: read-heavy → cache aggressively; writes are easy.
```
> **Useful latency numbers to memorize (from Module 7, extended):** memory ~100 ns, SSD ~100 µs, network round-trip within a datacenter ~0.5 ms, cross-continent ~150 ms. These drive every design decision.

### Step 3 — Reliability: no single point of failure

> **New word — "single point of failure (SPOF)":** any component whose failure takes down the whole system. Eliminate them via **redundancy** (multiple load balancers, replicated DBs, multiple servers) and **failover** (automatically switch to a backup).
```
   Availability targets ("nines"):
   99.9%  ("three nines") = ~8.8 hours downtime/year
   99.99% ("four nines")  = ~52 minutes/year
   99.999%("five nines")  = ~5 minutes/year
   → Each extra nine costs a lot more engineering (redundancy, testing, automation).
```

### Step 4 — Handling scale patterns

```
   RATE LIMITING: cap requests per user/IP to prevent abuse and overload
        (often a token-bucket algorithm + Redis counter).
   CDN: serve static content from edge servers near users (Module 14) → cut latency.
   ASYNC PROCESSING: push slow work to queues + workers so requests stay fast.
   RECOVERY patterns: timeouts, retries with backoff+jitter (Module 14), CIRCUIT BREAKER
        (stop calling a failing service to avoid cascading failure), graceful degradation.
```

### Step 5 — Monolith vs microservices

```
   MONOLITH: one deployable app. Simple to build/deploy/debug; scaling means cloning
        the whole thing; a bug can affect everything. Great to START with.
   MICROSERVICES: many small services (each own DB, deployed independently).
        + independent scaling/teams, fault isolation
        − network complexity, distributed transactions (Module 19), operational overhead
   → Don't start with microservices ("premature"). Split only when the monolith's
     scaling/organizational pain justifies the added complexity.
```

### Step 6 — Observability (you can't fix what you can't see)

> **New word — "observability":** the ability to understand a system's internal state from its outputs. Three pillars:
```
   LOGS:    discrete events ("user 42 placed order 100").
   METRICS: numeric time-series (requests/sec, error rate, p99 latency, CPU).
   TRACES:  follow one request across services (find where latency/failures occur).
   Plus ALERTS on SLOs (e.g., "page me if error rate > 1% for 5 min").
```

---

# 5. Visual Diagrams

### Scaling from one box to a scalable system

```
   START:        [ user ] → [ app + DB on one server ]   (fine for small scale)

   SCALED:       [ users ] → [ LB ] → [ app1 ][ app2 ][ app3 ]  (stateless, add more)
                                          │          │
                                       [ cache ]   [ queue → workers ]
                                          │
                                [ DB primary → read replicas / shards ]
                 + CDN for static assets, monitoring, redundant LBs
```

### The cache hierarchy (Module 7's idea, system-wide)

```
   browser cache → CDN edge → app memory → Redis → database → disk
   fast/close ────────────────────────────────────────────▶ slow/far
   Each layer absorbs load so the slow layer is rarely hit. (Same as CPU cache!)
```

### Async decoupling with a queue

```
   [web request] → drop job on QUEUE → return "accepted" instantly (fast!)
                        │
                        ▼
                   [workers] process at their own pace (email, encode, ML)
   Absorbs spikes; slow work never blocks the user-facing request. (Module 9 at scale)
```

---

# 6. Examples

**Design a URL shortener (classic):** hash/counter → short code; store `code → long URL` in a DB; **cache** hot codes in Redis (read-heavy); serve redirects via many stateless servers behind a load balancer; a CDN and read replicas handle global scale. Estimation (Step 2) shows it's read-dominated → cache aggressively.

**Design a news feed (Twitter-like):** the "fan-out" tradeoff — precompute each user's feed on write (fast reads, expensive for celebrities with millions of followers) vs compute on read (cheap writes, slower reads). Real systems **hybrid**: fan-out for normal users, fetch-on-read for celebrities.

**Design a chat app:** WebSockets (Module 14) for real-time delivery; a message queue for reliability; sharded DB by conversation; presence via a fast cache.

**Rate limiter:** token bucket per user stored in Redis; reject requests over the limit with HTTP 429 — protects the system from overload/abuse.

---

# 7. Programming Connection

### Caching pattern (cache-aside) in code
```python
import redis, json
cache = redis.Redis()
def get_user(uid):
    key = f"user:{uid}"
    cached = cache.get(key)
    if cached:                       # cache HIT → skip the DB (fast, Module 7 idea)
        return json.loads(cached)
    user = db.query("SELECT * FROM users WHERE id=%s", uid)  # cache MISS → DB (Module 15)
    cache.setex(key, 300, json.dumps(user))  # store with 300s TTL (invalidation!)
    return user
```

### Async work via a queue (decoupling)
```python
# Web request: enqueue slow work, return immediately (don't block the user)
def signup(email):
    create_user(email)                       # fast DB write
    queue.enqueue("send_welcome_email", email)  # slow work handled by a worker later
    return "OK"                               # respond fast
# A separate worker process consumes the queue and sends emails.
```

### Statelessness (why sessions go in a shared store)
```python
# ❌ storing session in server memory → requests must stick to one server (can't scale freely)
sessions = {}   # local dict — breaks horizontal scaling
# ✅ store session in shared Redis → ANY server can handle ANY request
cache.setex(f"session:{token}", 3600, user_id)
```

### Robust service calls (recovery patterns — Module 14)
```python
import requests
def call_service(url):
    for attempt in range(3):
        try:
            return requests.get(url, timeout=2)     # timeout — never wait forever
        except requests.RequestException:
            time.sleep(2 ** attempt)                # exponential backoff
    raise RuntimeError("service unavailable")        # (a circuit breaker would trip here)
```

> **Unifying idea:** system design is applied fundamentals — caching is Module 7, queues are Module 9 concurrency, replicas/sharding are Module 15, load balancing and latency are Module 14. You're composing everything you've learned.

---

# 8. Architecture Representation

A typical scalable web architecture, annotated with the modules it draws on:
```
   [Users]
      │  DNS + HTTPS (Module 14)
      ▼
   [CDN] ── static assets served near users (Module 14 latency)
      │
   [Load Balancer] ── redundant, no SPOF (Module 18 reliability)
      │  spreads across...
   [App servers ×N] ── STATELESS, autoscaled (Modules 8–9, 21)
      │           │
   [Redis cache]  [Message queue → Workers]  ── hot data (Module 7), async (Module 9)
      │
   [DB primary] → [read replicas] / [shards]  ── ACID + scale (Module 15)
      │
   [Object storage] ── files/media (Modules 6, 10, 21)
      │
   [Monitoring / logs / traces / alerts]  ── observability across all of it
```

---

# 9. Common Misconceptions

**❌ "Just add a bigger server to handle more load."**
✅ Vertical scaling hits a ceiling and is a single point of failure. Real scale is **horizontal** (many machines) — which requires statelessness and load balancing.

**❌ "Microservices are always better than a monolith."**
✅ Microservices add huge operational and distributed-systems complexity (Module 19). **Start with a monolith**; split only when justified. Premature microservices are a classic mistake.

**❌ "Caching is easy — just store everything."**
✅ The hard part is **invalidation** (stale data) and choosing what/how long to cache. A wrong cache serves incorrect data; unbounded caches run out of memory.

**❌ "The network/services are reliable, so I don't need timeouts/retries."**
✅ At scale, components fail constantly. You *must* design for failure: timeouts, retries with backoff, circuit breakers, redundancy (Modules 14, 19).

**❌ "Consistency is free — everyone always sees the latest data."**
✅ At scale (replicas, caches, distribution) you trade consistency vs availability (CAP — Module 19). Many systems accept **eventual consistency** for scale.

**❌ "Design the perfect scalable system upfront."**
✅ Over-engineering for scale you don't have wastes effort. Design for *current + near-future* needs; evolve. Estimate first (Step 2).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Vertical vs horizontal scaling — differences and tradeoffs?
2. What is a load balancer and why is it needed?
3. What is caching and why does it help? (Tie to Module 7.)

**Intermediate**
4. Why must app servers be stateless to scale horizontally?
5. What is a message queue and when do you use one?
6. Read replicas vs sharding — what problem does each solve?

**Advanced**
7. Design a URL shortener / news feed / rate limiter (walk the process + estimation).
8. What is a single point of failure and how do you eliminate it?
9. What is cache invalidation and why is it hard?
10. Monolith vs microservices — when to choose each?
11. How do you make a system resilient to failures? (Timeouts, retries, circuit breakers, redundancy.)

---

# 11. Practice Questions

**Conceptual**
1. Explain why horizontal scaling requires statelessness.
2. Why is "cache invalidation" considered one of the hard problems?

**Estimation**
3. A service has 10M daily active users each making 20 requests/day. Estimate average QPS. *(~2,300/sec)*
4. If reads are 100× writes and writes are 50/sec, how many reads/sec must you support? *(5,000)*

**Design/Reasoning**
5. Your DB is overloaded by reads. List three techniques to fix it.
6. A slow third-party API is causing your requests to hang and pile up. What patterns help?

**Tradeoff**
7. When would you choose a monolith over microservices?

**Prediction**
8. You store user sessions in each server's memory and add a second server; users randomly get logged out. Why, and what's the fix?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a scalable architecture for a photo-sharing app (LB, app servers, cache, DB, object storage, CDN).
2. Do back-of-envelope estimation for a service with 5M DAU, 10 requests each: QPS and rough storage if each request stores 1 KB.
3. List every single-point-of-failure in a "one LB, one app server, one DB" setup and how to remove each.
4. Decide what to cache (and TTL) for a news site's homepage vs a user's private inbox.

---

# 13. Programming Exercises (Python)

**1 — Implement a cache-aside layer with TTL and measure the win:**
```python
import time
_db = {i: f"user{i}" for i in range(1000)}
def slow_db_get(k): time.sleep(0.01); return _db[k]   # simulate slow DB
cache, TTL = {}, 5
def get(k):
    now = time.time()
    if k in cache and now - cache[k][1] < TTL:
        return cache[k][0]                # cache HIT
    v = slow_db_get(k)                    # cache MISS → DB
    cache[k] = (v, now)
    return v
t=time.time(); [get(1) for _ in range(100)]; print("with cache:", time.time()-t)
```

**2 — Token-bucket rate limiter:**
```python
import time
class RateLimiter:
    def __init__(self, rate, capacity):
        self.rate, self.cap = rate, capacity
        self.tokens, self.last = capacity, time.time()
    def allow(self):
        now = time.time()
        self.tokens = min(self.cap, self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= 1:
            self.tokens -= 1; return True
        return False                      # over the limit → reject (HTTP 429)
rl = RateLimiter(rate=5, capacity=5)
print([rl.allow() for _ in range(8)])     # first 5 True, then False...
```

**3 — Simple in-memory queue + worker (decoupling):**
```python
from collections import deque
queue = deque()
def enqueue(job): queue.append(job)       # web request drops work here (fast)
def worker():                              # separate process in reality
    while queue:
        job = queue.popleft()
        print("processing", job)           # slow work done asynchronously
enqueue("send_email:1"); enqueue("encode_video:2"); worker()
```

---

# 14. Debugging Exercises

**1 — Stateful server breaking horizontal scale:**
```python
# ❌ session stored locally → second server doesn't know the user → random logouts
local_sessions[token] = user
# ✅ shared store (Redis) → any server serves any request
redis.setex(f"session:{token}", 3600, user)
```

**2 — Missing timeout causing cascading failure:**
```python
# ❌ no timeout → a slow dependency ties up all your threads → whole service stalls
requests.get(dependency_url)
# ✅ timeout + circuit breaker so one slow service can't take you down
requests.get(dependency_url, timeout=2)
```

**3 — Cache serving stale data:**
```python
# ❌ cache with no expiry/invalidation → users see old data after updates
cache[key] = value            # never expires
# ✅ set a TTL and/or invalidate on write
cache.setex(key, 300, value)  # expire after 300s; also delete on update
```

**4 — Premature microservices:**
> "We're a 3-person startup; let's build 20 microservices."
✅ You'll drown in network/deploy/distributed-transaction complexity (Module 19). Start with a monolith; split when scale/team growth demands it.

---

# 15. Summary

- **System design** architects components to meet **scale, reliability, performance, and cost** goals — it's about **tradeoffs at scale**, integrating every prior module.
- **Scale horizontally** (many machines) not just vertically (bigger machine); this requires **stateless** app servers behind a **load balancer**.
- **Caching** (Module 7's idea at every layer) is the top performance lever; the hard part is **invalidation**. **Databases scale** via read replicas and sharding (Module 15). **Message queues** decouple and absorb spikes (Module 9 at scale).
- Follow a **process**: clarify requirements → **estimate** (QPS/storage) → API/data model → architecture → deep-dive bottlenecks → address scale/reliability → discuss tradeoffs.
- **Reliability** = eliminate single points of failure via redundancy/failover; design for failure (timeouts, retries+backoff, circuit breakers). Measure with **observability** (logs, metrics, traces, alerts).
- **Monolith first**, microservices only when justified. Don't over-engineer for scale you don't have.

---

# 16. Key Takeaways

1. **System design is applied fundamentals** — caching (M7), concurrency/queues (M9), networking/latency (M14), databases (M15), algorithms/structures (M16–17), all composed.
2. **Statelessness + load balancing + caching** are the core moves that let a system scale horizontally.
3. **Design for failure**: at scale, components fail constantly — redundancy and recovery patterns are mandatory.
4. **Estimate before architecting** — back-of-envelope numbers tell you where the real bottleneck is.
5. **Match complexity to need** — monolith first; avoid premature microservices and over-engineering.

---

# 17. Next Topic Connection

Scaling to many machines forces the hardest theory in software: those machines are separate, fail independently, and can't share a clock or memory. How do they agree on data and stay consistent when the network drops messages? System design *used* replicas and sharding; now we confront the *theory* that governs them.

Next: **Module 19 — [Distributed Systems](../19%20-%20Distributed%20Systems/)** — CAP theorem, consistency models, replication, consensus (Raft), and why "exactly-once" is hard. It's the deep foundation beneath the scaling patterns you just learned.

> **The through-line:** algorithms/structures → **combine into scalable systems (System Design, here)** → the theory of many-machine systems (Distributed Systems) → securing it all (Security) → running it (Cloud). The finish line is in sight. 🏗️

---

## Answers to Section 11
- **Q3:** 10M × 20 = 200M requests/day ÷ 86,400 s ≈ **2,300 QPS** average (peak is higher).
- **Q4:** 50 × 100 = **5,000 reads/sec** → needs caching + read replicas.
- **Q5:** Add read replicas, add a cache (Redis), and/or denormalize; also add indexes (Module 15).
- **Q6:** Timeouts, retries with backoff+jitter, and a **circuit breaker** (plus graceful degradation).
- **Q7:** Small team/early product, simple domain, need fast iteration and easy debugging — a monolith minimizes complexity.
- **Q8:** Sessions live in one server's memory (stateful); the second server doesn't have them. Fix: store sessions in a **shared** store (Redis/DB) so servers are stateless.
