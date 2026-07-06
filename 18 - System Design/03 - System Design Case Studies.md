# System Design Case Studies — URL Shortener, News Feed, Chat

> **Deep-dive 03 of Module 18 ([System Design](./01%20-%20System%20Design.md)).** Lesson 01 gave the process and building blocks; lesson 02 gave caching & scaling patterns. Here we *apply* them to three canonical designs — the heart of senior system-design interviews. Prerequisites: Module 18 lessons 01–02, Module 15 (databases), Module 14 (networking), Module 19 (consistency — studied alongside).

---

# 1. Definition

### What is a system design case study?

A **case study** is working a real system through the full design process end-to-end: clarify requirements → estimate scale → design the API & data model → sketch the architecture → apply caching/scaling patterns → address reliability and tradeoffs. It's how you *demonstrate* the concepts from lessons 01–02 on concrete problems.

> **Recall (lesson 01):** the design process is **clarify → estimate → API/data model → architecture → deep-dive bottlenecks → scale/reliability → tradeoffs**. Lesson 02 gave the patterns (caching, replicas, sharding, queues, consistent hashing). This lesson runs three canonical systems through that process.

> **Why these three?** They're the most common interview prompts and each teaches a distinct lesson:
> - **URL shortener** → simple CRUD at scale; read-heavy; caching + ID generation.
> - **News feed** → the fan-out tradeoff (write-time vs read-time); the celebrity problem.
> - **Chat** → real-time delivery; WebSockets; ordering and presence.

### Why practice case studies?

Knowing patterns isn't enough — you must **compose them under real constraints**. Case studies force you to make tradeoffs (consistency vs availability, write-time vs read-time work, cost vs latency) and reveal how databases, caching, networking, and reliability interlock. This is exactly what senior interviews test and what real architecture demands.

> **Why a Software Engineer needs this:** system-design interviews at top companies *are* case studies. Beyond interviews, this is how you actually architect features — estimating load, picking a data store, deciding what to cache, and choosing a scaling strategy. Practicing canonical designs builds the reusable judgment.

---

# 2. Real-world Analogy

### The "architect designing three buildings" analogy

An architect (you) uses the same materials (databases, caches, load balancers — lessons 01–02) but designs differently per building's *purpose*:
- **A parking garage (URL shortener):** simple, high-volume, mostly "look up a spot → go there." Optimize for fast lookups and huge read traffic; the structure is simple but must scale.
- **A newspaper distribution network (news feed):** the hard question is *when* to assemble each subscriber's paper — print personalized copies in advance (fan-out on write, fast delivery, expensive for popular content) or assemble on demand when they ask (fan-out on read, cheap to produce, slower delivery)? A hybrid for celebrities.
- **A telephone exchange (chat):** must connect two parties in **real time**, keep the line open (persistent connection), and deliver messages in order — a different problem from lookups or feeds.

Same toolkit, three different designs driven by the system's core challenge. That's the case-study skill.

---

# 3. Internal Working

Each case study follows lesson 01's process. Here's the shared skeleton, then the three designs.

### The design skeleton (apply to every case)

```
   1. CLARIFY: functional (what it does) + non-functional (scale, latency, consistency) requirements.
   2. ESTIMATE: QPS, storage, bandwidth (back-of-envelope — lesson 01).
   3. API + DATA MODEL (Module 15).
   4. ARCHITECTURE: load balancer → stateless app servers → cache → DB (+ queue) (lesson 02).
   5. DEEP-DIVE the bottleneck; apply caching/scaling patterns (lesson 02).
   6. RELIABILITY (no SPOF, redundancy) + TRADEOFFS (consistency vs availability — Module 19).
```

### Case 1 — URL shortener (read-heavy CRUD at scale)

```
   CLARIFY: shorten a long URL → short code; redirect short code → long URL. Mostly reads (redirects).
   ESTIMATE: 100M new links/month → ~40 writes/sec; reads 100× → ~4,000 reads/sec (read-heavy, lesson 01).
             Storage: 100M/mo × 500 B × 12 mo ≈ 600 GB/yr.
   API: POST /shorten {long_url} → {short_code} ;  GET /{short_code} → 301 redirect to long_url.
   ID GENERATION (the core design choice):
     • Base-62 encode an auto-increment counter → short, sequential codes (but reveals volume/order).
     • Hash the URL (take N chars) → handle collisions.
     • A distributed ID service (e.g., ranges handed to each server) to avoid a single counter bottleneck.
   DATA MODEL: table (short_code PK, long_url, created_at). Simple key-value → could use a KV store.
   SCALE: CACHE hot codes in Redis (cache-aside — lesson 02) since redirects are read-heavy; read
          replicas; CDN not needed (dynamic) but the lookup is tiny. Stateless app servers + LB.
   → Lesson: a simple system, but ID generation + caching + read scaling are the interesting parts.
```

### Case 2 — News feed (the fan-out tradeoff)

```
   CLARIFY: users follow others; show a feed of recent posts from people you follow. Read-heavy.
   THE CORE TRADEOFF — how to build each user's feed:
   • FAN-OUT ON WRITE (push): when a user posts, immediately WRITE that post into every follower's
     precomputed feed (in a cache). → FAST reads (feed is ready), but EXPENSIVE writes for users with
     millions of followers (a celebrity post = millions of writes = "fan-out storm").
   • FAN-OUT ON READ (pull): store posts once; when a user opens their feed, QUERY the posts of
     everyone they follow and merge. → CHEAP writes, but SLOW/expensive reads (query many timelines).
   • HYBRID (what real systems do — Twitter/Instagram): fan-out on WRITE for normal users (fast feeds);
     fan-out on READ for CELEBRITIES (avoid the write storm), merging at read time. Best of both.
   ARCHITECTURE: post service → queue → fan-out workers (async, lesson 02) → per-user feed cache (Redis);
     feed read = mostly from cache. Timeline/posts in a sharded DB (by user_id, Module 15).
   → Lesson: the write-time vs read-time tradeoff and the celebrity/hot-key problem (lesson 02, Step 5).
```

### Case 3 — Chat (real-time, stateful connections)

```
   CLARIFY: 1:1 (and group) messaging; real-time delivery; message history; online presence; ordering.
   REAL-TIME DELIVERY (the core challenge): HTTP request/response (Module 14) is pull-based — bad for
     "push a message instantly." Use WEBSOCKETS (persistent, bidirectional connection — Module 14) so
     the server can PUSH messages to online clients immediately.
   ARCHITECTURE: clients hold WebSocket connections to chat servers (these are STATEFUL — a connection
     lives on one server). A message: client → its chat server → look up the recipient's server (a
     connection registry, e.g., in Redis) → deliver over that server's WebSocket (or queue if offline).
   STORAGE: messages in a DB sharded by conversation_id (Module 15); ORDERING via per-conversation
     sequence numbers/timestamps (careful: no global clock — Module 19). PRESENCE (online/offline) in a
     fast cache with heartbeats/TTL.
   OFFLINE: if the recipient is offline, store the message; deliver + notify (push notification) later.
   → Lesson: real-time needs persistent connections (WebSockets), a connection registry, ordering, and
     handling the stateful-connection + offline cases — different from lookups/feeds.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Always start with requirements + estimation (lesson 01)

```
   Before designing, ASK: how many users? read vs write ratio? latency target? consistency needs?
   Then ESTIMATE QPS/storage (lesson 01). These numbers DRIVE the design:
   • read-heavy (URL shortener, feed) → cache aggressively + read replicas (lesson 02).
   • write-heavy fan-out (feed) → async workers + the hybrid strategy.
   • real-time (chat) → persistent connections, not request/response.
   → Never jump to architecture before requirements + estimates (a top interview mistake).
```

### Step 2 — URL shortener, end to end

```
   Write:  POST /shorten → generate a unique code (base-62 of a counter / distributed ID) → store
           (code → long_url) in DB → cache it → return the short URL.
   Read:   GET /abc123 → check Redis (HIT → redirect fast); MISS → DB → cache → 301 redirect.
   Scale:  read-heavy → cache-aside + read replicas + stateless servers behind an LB (lesson 02).
   Tradeoff: sequential IDs (short, but leak volume/order) vs hashed IDs (opaque, collisions to handle).
```

### Step 3 — News feed, end to end (the fan-out decision)

```
   Post:   user posts → post stored → a fan-out WORKER (via queue) pushes the post ID into each
           follower's feed cache (fan-out on write) — EXCEPT for celebrities (skip; handle at read).
   Read:   open feed → read precomputed feed from cache (fast); MERGE in fresh posts from any
           celebrities you follow (fan-out on read for them) → return the merged, ranked feed.
   Scale:  feed cache (Redis) per user; posts/timelines sharded by user_id; async fan-out absorbs
           write spikes (lesson 02). Ranking (recency/relevance) applied at read.
   Tradeoff: write-time work (fast reads, expensive celebrity writes) vs read-time work (cheap writes,
             slow reads) → HYBRID balances them (Section 3).
```

### Step 4 — Chat, end to end (real-time)

```
   Connect: client opens a WEBSOCKET to a chat server; register (user → server) in a shared registry (Redis).
   Send:    client → its chat server → find recipient's server via the registry → push over that
            WebSocket. If offline → store message + send a push notification (deliver on reconnect).
   Store:   messages in a DB sharded by conversation_id; ordered by per-conversation sequence/timestamp.
   Presence: heartbeats update an online status in cache with a TTL (miss a heartbeat → mark offline).
   Scale:   many chat servers (each holds a subset of connections); the registry routes between them.
   Tradeoff: stateful connections complicate scaling/failover (a server crash drops its connections →
             clients reconnect); ordering across servers needs care (no global clock — Module 19).
```

### Step 5 — Cross-cutting: reliability & tradeoffs (lesson 01 / Module 19)

```
   Every design needs: no SINGLE POINT OF FAILURE (redundant LBs, replicated cache/DB, multi-AZ —
   Module 21), recovery patterns (timeouts, retries, circuit breakers — Module 14), and a stated
   CONSISTENCY choice (Module 19): a URL shortener/feed tolerate slight staleness (AP/eventual);
   a chat needs ordered, reliable delivery (careful sequencing + idempotency — Module 19).
   → Always state your tradeoffs explicitly (consistency vs availability, cost vs latency) — lesson 01.
```

### Step 6 — The interview meta-skill

```
   Interviewers assess your PROCESS, not a "correct" answer:
   1. Clarify scope (don't design everything — ask what matters).  2. Estimate.  3. Start simple,
   then scale the BOTTLENECK.  4. Name tradeoffs out loud.  5. Handle failures.  6. Iterate.
   → Communicate reasoning; there's no single right architecture — only justified tradeoffs (lesson 01).
```

---

# 5. Visual Diagrams

### URL shortener (read-heavy CRUD)

```
   [client] → [LB] → [stateless app] → check [Redis] ─HIT→ 301 redirect (fast)
                                          │ MISS
                                       [DB (+ read replicas)] → cache → 301 redirect
   write: POST /shorten → generate code → store + cache → return short URL
```

### News feed (hybrid fan-out)

```
   POST → [queue] → [fan-out workers] → push into followers' FEED CACHES (fan-out on WRITE)
                                          (SKIP celebrities → handled at read)
   READ feed → read own feed cache (fast)  +  MERGE fresh celebrity posts (fan-out on READ) → ranked feed
```

### Chat (real-time via WebSockets)

```
   clientA ══WebSocket══ [chat server 1]        [connection registry: user → server (Redis)]
   clientB ══WebSocket══ [chat server 2]
   A sends → server1 → registry says B is on server2 → server2 pushes to B (or store + notify if offline)
   messages → DB sharded by conversation_id (ordered by sequence/timestamp)
```

---

# 6. Examples

**URL shortener at scale:** bit.ly-style services are overwhelmingly redirects (reads); caching short→long mappings in Redis serves most redirects without touching the DB (Step 2) — the read-heavy pattern from lesson 02.

**Feed fan-out in the real world:** Twitter/Instagram push posts to followers' feeds on write for normal users, but fetch-on-read for accounts with millions of followers (a celebrity posting would otherwise trigger millions of writes) — the hybrid (Section 3, Step 3).

**Chat real-time:** WhatsApp/Slack/Discord use persistent connections (WebSockets) so messages arrive instantly, a connection registry to route between servers, and offline storage + push notifications when you're away (Step 4).

**Estimation driving design:** for a URL shortener, the back-of-envelope (4,000 reads/sec, ~600 GB/yr — Section 3) immediately says "read-heavy → cache + replicas; storage fits easily" — the numbers shape the architecture (Step 1, lesson 01).

---

# 7. Programming Connection

### URL shortener core (ID generation + cache-aside)
```python
import string
ALPHABET = string.digits + string.ascii_letters   # base-62
def encode_base62(n):                              # counter → short code
    if n == 0: return ALPHABET[0]
    s = ""
    while n: s = ALPHABET[n % 62] + s; n //= 62
    return s
# write: code = encode_base62(next_id()); db.put(code, long_url); cache.setex(code, 3600, long_url)
# read (cache-aside — lesson 02):
def resolve(code, cache, db):
    url = cache.get(code)
    if url: return url                              # HIT → fast redirect
    url = db.get(code)                              # MISS → DB
    if url: cache.setex(code, 3600, url)
    return url
print(encode_base62(125))   # "21" (base-62) — short, from a counter
```

### Feed fan-out (hybrid, conceptual)
```python
CELEBRITY_THRESHOLD = 10000
def on_post(user, post_id, followers, feed_cache):
    if len(followers) < CELEBRITY_THRESHOLD:        # normal user → fan-out on WRITE
        for f in followers:
            feed_cache.push(f, post_id)             # precompute followers' feeds (fast reads)
    # else: celebrity → do NOTHING now; merge at read time (fan-out on READ)
def get_feed(user, following, feed_cache, posts_db):
    feed = feed_cache.get(user)                     # precomputed (fast)
    celebs = [u for u in following if is_celebrity(u)]
    for c in celebs:
        feed += posts_db.recent_posts(c)            # merge celebrity posts at read time
    return rank(feed)                               # by recency/relevance
```

### Chat delivery (WebSocket + registry, conceptual)
```python
# On connect: registry.set(user_id, this_server_id)   (shared Redis — routes between servers)
def send_message(sender, recipient, text, registry, servers, db):
    db.store(sender, recipient, text)               # persist (ordered by sequence, Module 15/19)
    server = registry.get(recipient)                # which server holds recipient's WebSocket?
    if server:
        servers[server].push(recipient, text)       # real-time push over the persistent connection
    else:
        queue_push_notification(recipient, text)    # offline → notify; deliver on reconnect
```

> **Unifying idea:** each case composes the same toolkit differently based on its core challenge — URL shortener (read scaling + ID gen), feed (write-vs-read fan-out tradeoff + celebrity hot-key), chat (real-time persistent connections + routing + ordering). The process (clarify → estimate → design → scale → tradeoffs) is constant; the *bottleneck* dictates the design.

---

# 8. Representation

The three designs side by side (core challenge → key decision):
```
   System         │ Core challenge        │ Key design decision              │ Main patterns used
   ───────────────┼───────────────────────┼──────────────────────────────────┼──────────────────────
   URL shortener  │ huge read volume       │ ID generation + caching redirects│ cache-aside, read replicas
   News feed      │ build each user's feed │ fan-out: write vs read (HYBRID)  │ async queues, feed cache, sharding
   Chat           │ real-time delivery     │ persistent WebSocket + registry  │ WebSockets, connection registry, sharded msg store
   Shared process: clarify → estimate → API/data model → architecture → scale bottleneck → reliability/tradeoffs (lesson 01)
```

---

# 9. Common Misconceptions

**❌ "Jump straight to the architecture diagram."**
✅ Start with **requirements + estimation** (lesson 01, Step 1) — the numbers (read/write ratio, QPS, scale) dictate the design. Designing before clarifying scope is the top interview mistake (Step 6).

**❌ "Fan-out on write is always best for feeds (fast reads)."**
✅ It causes a **write storm** for celebrities (millions of writes per post). Real systems use a **hybrid**: write for normal users, read for celebrities (Section 3, Step 3).

**❌ "Use HTTP request/response for chat."**
✅ HTTP is pull-based — bad for instant push. Real-time chat needs **WebSockets** (persistent, bidirectional) so the server can push messages immediately (Section 3, Step 4).

**❌ "There's one correct system design."**
✅ Design is about **justified tradeoffs** (consistency vs availability, write-time vs read-time, cost vs latency) — interviewers assess your *process and reasoning*, not a single answer (Step 6, lesson 01).

**❌ "Sharding/microservices from day one."**
✅ **Start simple**, then scale the actual bottleneck (lesson 01/02). Premature sharding or microservices adds huge complexity for no gain (lesson 01).

**❌ "Chat servers can be stateless like web servers."**
✅ A WebSocket connection is **stateful** — it lives on one server (Section 3). This complicates scaling/failover: a server crash drops its connections (clients must reconnect), and you need a registry to route between servers.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Walk through designing a URL shortener. (Estimate, ID generation, caching.)
2. Why is a URL shortener read-heavy, and how do you scale reads? (Lesson 02.)
3. What is fan-out in a news feed?

**Intermediate**
4. Fan-out on write vs read — tradeoffs, and why hybrid? (The celebrity problem.)
5. Why does chat need WebSockets instead of HTTP request/response? (Module 14.)
6. How do you generate unique short codes at scale? (Counter/base-62/distributed ID.)

**Advanced**
7. How do you handle the celebrity/hot-key problem in a feed? (Lesson 02, Step 5.)
8. How do you route messages between chat servers, and handle offline users?
9. What consistency model fits each system (feed vs chat vs shortener)? (Module 19.)
10. Describe your end-to-end design process and how you communicate tradeoffs. (Step 6.)

---

# 11. Practice Questions

**Conceptual**
1. Why do requirements + estimation come before architecture?
2. Why is "there's no single correct design" true — what are you actually evaluated on?

**Design (walk the process)**
3. Design a rate limiter (lesson 01) — API, data model, algorithm, scaling.
4. Design a "trending topics" system — what's read-heavy vs write-heavy, and what would you cache?

**Reasoning**
5. A celebrity with 50M followers posts. Why is pure fan-out-on-write a problem, and what's the fix?
6. Why can't you use plain HTTP polling for a low-latency chat, and what do you use?

**Tradeoff**
7. For each of the three systems, state a reasonable consistency choice and why (Module 19).

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Do back-of-envelope estimation for a URL shortener with 50M new links/month (QPS + yearly storage).
2. Draw the hybrid fan-out flow for a news feed (write path + read path, with celebrities).
3. Sketch the chat architecture (WebSockets + registry + sharded message store).
4. For each system, name the core challenge and the single most important design decision.

---

# 13. Programming Exercises (Python)

**1 — URL shortener with base-62 IDs + cache-aside (Section 7):**
```python
import string
ALPHABET = string.digits + string.ascii_letters
def encode_base62(n):
    if n == 0: return "0"
    s = ""
    while n: s = ALPHABET[n % 62] + s; n //= 62
    return s
store, cache, counter = {}, {}, [0]
def shorten(long_url):
    counter[0] += 1; code = encode_base62(counter[0])
    store[code] = long_url; return code
def resolve(code):
    if code in cache: return cache[code]      # HIT
    url = store.get(code)                     # MISS → "DB"
    if url: cache[code] = url
    return url
c = shorten("https://example.com/very/long"); print(c, resolve(c))
```

**2 — Rate limiter (token bucket — lesson 01):**
```python
import time
class RateLimiter:
    def __init__(self, rate, capacity):
        self.rate, self.cap, self.tokens, self.last = rate, capacity, capacity, time.time()
    def allow(self):
        now = time.time()
        self.tokens = min(self.cap, self.tokens + (now - self.last) * self.rate); self.last = now
        if self.tokens >= 1: self.tokens -= 1; return True
        return False
rl = RateLimiter(rate=5, capacity=5)
print([rl.allow() for _ in range(8)])   # first 5 True, then throttled
```

**3 — Feed fan-out (hybrid decision):**
```python
def fanout(post_id, followers, feed, threshold=10000):
    if len(followers) < threshold:            # normal user → write to followers' feeds
        for f in followers: feed.setdefault(f, []).append(post_id)
        return "fan-out on write"
    return "celebrity → merge at read time"    # skip write; handle at read
feed = {}
print(fanout("p1", ["u1","u2","u3"], feed)); print(feed)
print(fanout("p2", list(range(20000)), feed))   # celebrity path
```

---

# 14. Debugging Exercises (conceptual)

**1 — Designing before estimating:**
```
# ❌ jumping to "use microservices + sharding" without knowing the load
# ✅ estimate QPS/storage first; the numbers reveal the actual bottleneck (Step 1, lesson 01)
```

**2 — Celebrity fan-out storm:**
```
# ❌ pure fan-out-on-write: a 50M-follower post = 50M writes → overwhelms the system
# ✅ hybrid: fan-out-on-read for celebrities, merge at read time (Section 3, Step 3)
```

**3 — HTTP polling for chat (high latency + load):**
```python
# ❌ clients poll GET /messages every second → high latency + huge wasted load
# ✅ WebSockets: server pushes messages instantly over a persistent connection (Section 3)
```

**4 — Treating chat servers as stateless:**
```
# ❌ assuming any server can serve any WebSocket message → but the connection lives on ONE server
# ✅ use a connection registry to route to the server holding the recipient's connection (Step 4)
```

---

# 15. Summary

- A **case study** applies lesson 01's process (**clarify → estimate → API/data model → architecture → scale bottleneck → reliability/tradeoffs**) and lesson 02's patterns to a concrete system.
- **URL shortener:** read-heavy CRUD; the interesting parts are **ID generation** (base-62 counter / distributed ID) and **caching redirects** + read replicas (lesson 02).
- **News feed:** the **fan-out tradeoff** — write-time (fast reads, celebrity write storm) vs read-time (cheap writes, slow reads) → real systems use a **hybrid** (write for normal users, read for celebrities); async fan-out workers + per-user feed cache + sharding.
- **Chat:** **real-time** delivery needs **WebSockets** (persistent, server-push), a **connection registry** to route between (stateful) chat servers, a **sharded message store** with per-conversation ordering, and offline handling (store + push notification).
- Cross-cutting: **estimate first**, start simple and scale the **bottleneck**, ensure **no SPOF** + recovery, choose a **consistency model** (Module 19), and **communicate tradeoffs** — there's no single correct design.

---

# 16. Key Takeaways

1. **Requirements + estimation first** — the numbers (read/write ratio, QPS, scale) dictate the architecture (lesson 01).
2. **Each system's core challenge drives the design** — read scaling (shortener), fan-out tradeoff (feed), real-time delivery (chat) — same toolkit, different composition.
3. **The feed fan-out hybrid** (write for normal, read for celebrities) is the canonical answer to the celebrity/hot-key problem (lesson 02).
4. **Real-time needs persistent connections (WebSockets) + routing** — not HTTP request/response; and those connections are stateful.
5. **System design = justified tradeoffs, communicated clearly** — process and reasoning matter more than a single "right" answer (Step 6).

---

# 17. Next Deep-Dive Connection

🎉 **Module 18 is now deep** — you have the patterns (caching/scaling, lesson 02) and the practice applying them to real systems (this lesson). But every one of these designs spans **multiple machines that fail independently and can't share a clock** — the feed's replicas lag, chat's ordering has no global time, and consistency is a constant tradeoff. That's the deep theory beneath all of it.

Next: **Module 19 — [Distributed Systems](../19%20-%20Distributed%20Systems/)** deep-dives (CAP & consistency models in depth; consensus/Raft step by step), which formalize the consistency, replication, and coordination your case-study designs rely on.

> **System design (Module 18) assembles the patterns; distributed systems (Module 19) provide the theory that makes multi-machine designs correct.** The final systems layer continues toward the finish line.

---

## Answers to Section 11
- **Q3:** Rate limiter — API: `allow(user_id) → bool`; data model: per-user counter/tokens in Redis; algorithm: **token bucket** (refill at a rate, consume per request) or sliding window; scale: Redis (shared, fast — lesson 02), return HTTP 429 when over limit.
- **Q4:** "Trending" is **write-heavy** (counting events) + read-heavy (many view trends). Cache the computed trending list (short TTL); aggregate counts asynchronously (queue + workers, lesson 02); shard counters to avoid hot keys (lesson 02, Step 5).
- **Q5:** Pure fan-out-on-write means one celebrity post = 50M writes into 50M feeds → a **write storm** overwhelming the system. Fix: **fan-out on read** for celebrities — store the post once and merge it into followers' feeds at read time (hybrid, Section 3).
- **Q6:** HTTP polling has high latency (up to the poll interval) and wastes load (constant empty requests). Use **WebSockets** — a persistent connection so the server **pushes** messages instantly (Section 3, Module 14).
- **Q7:** URL shortener → eventual/read-your-writes is fine (a redirect appearing a moment late is OK) → AP. News feed → eventual consistency (slightly stale feed acceptable) → AP. Chat → needs reliable, **ordered** delivery per conversation (sequence numbers + idempotency) → stronger guarantees (Module 19).
