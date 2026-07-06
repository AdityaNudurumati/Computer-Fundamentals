# Project — Build a Scalable Service Simulation

> **Hands-on project for Module 18 ([System Design](./01%20-%20System%20Design.md)).** You'll simulate a scalable service — a **load balancer** across stateless workers, an **LRU cache** cutting DB load, and a **queue** absorbing spikes — then *measure* how caching and horizontal scaling change latency and throughput under load. Prerequisites: System Design lessons 01–03, Module 17 project (LRU cache), Module 9 project (queues).

---

# 1. Project Overview

You'll build **scalesim** — a discrete-event simulation of a web service under load. It models **requests** arriving over time, a **load balancer** distributing them across N **stateless workers**, an **LRU cache** (reuse your Module 17 cache!) that serves hot data without hitting the slow "database," and a **queue** for async work. You'll run experiments — *add workers*, *add a cache* — and measure **latency (p50/p99)** and **throughput**, seeing the scaling patterns from lessons 01–02 as numbers.

**Why this cements Module 18:** the lessons explained caching, horizontal scaling, statelessness, and queues (01–02) — architecture concepts. Here you *simulate them* and *measure the payoff*: adding workers raises throughput, adding a cache slashes latency and DB load, and a queue smooths spikes. You compose the data structures (LRU, queue) and concepts into a system and quantify the design decisions.

> **The payoff:** a working model where you *watch* caching and scaling improve latency/throughput — turning "cache aggressively, scale horizontally" from advice into measured results.

---

# 2. Learning Objectives

- Model **requests, a load balancer, and stateless workers**; measure **throughput** and **latency** (lesson 01/02).
- Add an **LRU cache** (Module 17) and measure the **hit rate** + DB-load reduction (lesson 02, Module 7).
- Add a **queue + workers** to absorb spikes (async decoupling — lesson 02, Module 9).
- *Observe* horizontal scaling (more workers → more throughput) and its limits (lesson 01/02).
- Compute **p50/p99 latency** and reason about tail latency (lesson 01/Module 18).

---

# 3. Prerequisites

- System Design lessons 01 (scaling/LB/statelessness/caching/queues/estimation), 02 (caching & scaling patterns), 03 (case studies).
- Module 17 project (LRU cache), Module 9 project (queues/concurrency). Basic Python.

---

# 4. What You'll Build (spec)

```
   REQUEST: arrives at a time; targets a key; needs "work" (a service time).
   LOAD BALANCER: distributes requests across N stateless WORKERS (round-robin / least-loaded).
   WORKER: processes a request in `service_time`; a CACHE HIT is fast, a MISS pays the "DB" cost.
   LRU CACHE (Module 17): shared cache of hot keys → hits skip the slow DB (lesson 02, Module 7).
   QUEUE: async work items processed by background workers → absorbs spikes (lesson 02, Module 9).
   METRICS: throughput (req/s completed), latency percentiles (p50/p99), cache hit rate, DB calls.
   EXPERIMENTS: vary #workers and cache on/off → measure the effect (the scaling payoff).
```

---

# 5. Architecture / Design

```
   requests (over time) → [ LOAD BALANCER ] → picks a WORKER (round-robin/least-loaded)
                                                   │ check [ LRU CACHE ] (Module 17)
                                                   │   HIT → fast (skip DB)
                                                   │   MISS → pay DB cost, then cache the result
                                                   ▼
                                            record latency; throughput = completed / total time
   spiky/slow work → [ QUEUE ] → background workers (async — lesson 02/Module 9)
   → a DISCRETE-EVENT sim: advance a clock, dispatch requests, track when each completes → metrics.
   → experiments (more workers, cache on/off) reveal the scaling/caching payoff (lessons 01-02).
```

---

# 6. Step-by-Step Build

### Milestone 1 — Requests, workers, and a simple load balancer (lesson 01)

```python
import random
from collections import deque

class Request:
    def __init__(self, rid, arrival, key):
        self.rid = rid; self.arrival = arrival; self.key = key
        self.start = None; self.completion = None

def simulate(requests, num_workers, use_cache=False, cache_size=100,
             db_cost=50, cache_cost=2, cache_hit_ratio_hint=None):
    """Discrete-event sim: process requests across workers; optionally use an LRU cache."""
    from collections import OrderedDict
    workers_free_at = [0] * num_workers        # when each worker becomes free (stateless — any worker, lesson 02)
    cache = OrderedDict()                       # LRU cache (Module 17) if use_cache
    db_calls = hits = 0
    latencies = []

    for req in sorted(requests, key=lambda r: r.arrival):
        # LOAD BALANCER: pick the worker that will be free soonest (least-loaded)
        w = min(range(num_workers), key=lambda i: workers_free_at[i])
        start = max(req.arrival, workers_free_at[w])   # worker may be busy → request waits (queuing)
        # CACHE lookup (lesson 02, Module 7)
        if use_cache and req.key in cache:
            cache.move_to_end(req.key); service = cache_cost; hits += 1    # HIT → fast
        else:
            service = db_cost; db_calls += 1                                # MISS → slow DB call
            if use_cache:
                cache[req.key] = True
                if len(cache) > cache_size: cache.popitem(last=False)       # LRU evict (Module 17)
        completion = start + service
        workers_free_at[w] = completion
        latencies.append(completion - req.arrival)      # end-to-end latency (wait + service)

    return {
        "throughput": round(len(requests) / (max(workers_free_at) / 1000), 1),   # req per "second"
        "p50": percentile(latencies, 50),
        "p99": percentile(latencies, 99),
        "cache_hit_rate": round(100 * hits / len(requests), 1) if use_cache else 0.0,
        "db_calls": db_calls,
    }

def percentile(data, p):
    if not data: return 0
    s = sorted(data); k = int(len(s) * p / 100)
    return s[min(k, len(s) - 1)]
```

### Milestone 2 — Generate a realistic workload (hot keys — lesson 02)

```python
def make_workload(n=10_000, hot_keys=20, hot_fraction=0.8):
    """Zipf-ish: most requests hit a few HOT keys (why caching works — lesson 02/Module 7)."""
    requests = []
    t = 0
    for i in range(n):
        t += random.expovariate(1/5)               # arrivals spread over time
        if random.random() < hot_fraction:
            key = random.randint(0, hot_keys - 1)  # a HOT key (cacheable)
        else:
            key = random.randint(hot_keys, 10_000) # a cold key (cache miss)
        requests.append(Request(i, t, key))
    return requests
```

### Milestone 3 — Experiment: horizontal scaling (more workers → more throughput, lesson 01)

```python
def experiment_scaling():
    reqs = make_workload()
    print("=== Horizontal scaling (no cache) ===")
    print(f"{'workers':>8} {'throughput':>12} {'p50':>6} {'p99':>6}")
    for w in (1, 2, 4, 8):
        m = simulate(reqs, num_workers=w, use_cache=False)
        print(f"{w:>8} {m['throughput']:>12} {m['p50']:>6} {m['p99']:>6}")
    # → more workers → higher throughput + lower latency (until other limits — lesson 01/02)
```

### Milestone 4 — Experiment: caching (slash latency + DB load, lesson 02)

```python
def experiment_caching():
    reqs = make_workload()
    print("=== Caching effect (4 workers) ===")
    no_cache = simulate(reqs, num_workers=4, use_cache=False)
    cached   = simulate(reqs, num_workers=4, use_cache=True, cache_size=100)
    print(f" no cache:  p50={no_cache['p50']:>4}  p99={no_cache['p99']:>4}  db_calls={no_cache['db_calls']}")
    print(f" cached:    p50={cached['p50']:>4}  p99={cached['p99']:>4}  db_calls={cached['db_calls']}"
          f"  hit_rate={cached['cache_hit_rate']}%")
    # → cache hits (hot keys) → far fewer DB calls → lower latency (lesson 02, Module 7 idea at scale)
```

### Milestone 5 — A queue for async work (absorb spikes — lesson 02, Module 9)

```python
def simulate_queue(spike_requests, workers=2, service_time=10):
    """Async work items dropped on a QUEUE, processed by background workers (decoupling — lesson 02)."""
    queue = deque(sorted(spike_requests, key=lambda r: r.arrival))
    workers_free_at = [0] * workers
    completions = []
    while queue:
        req = queue.popleft()
        w = min(range(workers), key=lambda i: workers_free_at[i])
        start = max(req.arrival, workers_free_at[w])     # queued if all workers busy (spike absorbed)
        workers_free_at[w] = start + service_time
        completions.append(workers_free_at[w] - req.arrival)
    return {"max_wait": max(completions), "avg_wait": round(sum(completions)/len(completions), 1)}
# → a burst of requests is BUFFERED in the queue and drained by workers → the front-end stays responsive
```

---

# 7. Reference Implementation (run the experiments)

```python
def main():
    experiment_scaling()     # more workers → more throughput (horizontal scaling — lesson 01)
    print()
    experiment_caching()     # cache → fewer DB calls + lower latency (lesson 02)
    print()
    # queue absorbing a spike:
    spike = [Request(i, arrival=0, key=i) for i in range(100)]   # 100 requests arrive at once
    print("=== Queue absorbing a spike (2 workers) ===")
    print(simulate_queue(spike))   # they QUEUE and drain over time instead of overwhelming (lesson 02)

if __name__ == "__main__":
    main()
    # KEY OBSERVATIONS: throughput rises with workers; caching cuts DB calls + latency; a queue
    # smooths spikes — the scaling/caching patterns (lessons 01-02) as measured results.
```

---

# 8. Testing / Verification

```python
def test():
    reqs = make_workload(n=2000, hot_keys=10, hot_fraction=0.8)
    # more workers → NOT slower (throughput non-decreasing)
    t1 = simulate(reqs, num_workers=1)["throughput"]
    t4 = simulate(reqs, num_workers=4)["throughput"]
    assert t4 >= t1                                   # horizontal scaling helps (lesson 01)
    # caching → FEWER db calls (hot keys are served from cache)
    no_cache = simulate(reqs, num_workers=4, use_cache=False)
    cached   = simulate(reqs, num_workers=4, use_cache=True, cache_size=50)
    assert cached["db_calls"] < no_cache["db_calls"]  # cache absorbs hot-key reads (lesson 02)
    assert cached["cache_hit_rate"] > 0
    # caching → lower or equal p99 latency (fewer slow DB calls)
    assert cached["p99"] <= no_cache["p99"]
    # queue drains a spike (all items eventually processed)
    spike = [Request(i, 0, i) for i in range(50)]
    r = simulate_queue(spike, workers=2, service_time=5)
    assert r["max_wait"] > 0                            # they queued (spike absorbed, not dropped)
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Statelessness demo (lesson 01/02):** add per-request "session affinity" (sticky to one worker) vs stateless (any worker); show sticky sessions limit load balancing and break when a worker dies.
2. **Cache invalidation (lesson 02):** add writes that must invalidate cache entries (TTL or write-invalidation); show stale reads if you skip invalidation — the "hard problem."
3. **Hot-key problem (lesson 02):** make ONE key extremely hot; show it overloads a single cache node; mitigate by replicating the hot key across nodes.
4. **Read replicas + primary (lesson 02, Module 15):** route reads to replicas (with lag → occasional staleness) and writes to a primary; measure read-scaling.
5. **Back-of-envelope estimation (lesson 01):** compute expected QPS/storage for your workload and check the sim matches; size the number of workers from the numbers.
6. **Failure + retries (lesson 01/Module 19):** randomly fail a fraction of requests; add timeouts + retries with backoff; measure the impact on p99 (tail latency).
7. **Plot it:** graph throughput-vs-workers and p99-vs-cache-size (matplotlib) — visualize the scaling curves and diminishing returns.

---

# 10. Common Pitfalls

- **Stateless is the enabler (lesson 01/02):** the load balancer can freely pick *any* worker only because workers hold no per-request state — the sticky-session stretch goal shows what breaks otherwise.
- **Diminishing returns (lesson 01):** more workers help until another resource (the DB, the cache, the network) becomes the bottleneck — throughput plateaus. Don't expect linear speedup forever (Amdahl's law — Module 9).
- **Cache hit rate depends on the workload (lesson 02):** caching only helps if there's locality (hot keys). A workload of all-unique keys gets ~0% hit rate — the sim's `hot_fraction` controls this.
- **p99, not just average (lesson 01):** the *average* can look fine while the p99 (tail) is terrible — measure percentiles, because users feel the tail (Module 18).
- **Simulation ≠ reality:** this models the *relationships* (workers/cache/queue affect latency/throughput), not real network/OS timings — use it to reason about *design tradeoffs*, not absolute numbers.
- **Invalidation matters (lesson 02):** a cache with no invalidation serves stale data after writes — the stretch goal makes this concrete (the "two hard things" quote).

---

# 11. What This Teaches (concept callbacks)

- **Horizontal scaling + statelessness (lesson 01/02):** more stateless workers behind a load balancer → higher throughput; you measured it (and saw the limits).
- **Caching (lesson 02, Module 7 at scale):** an LRU cache (your Module 17 project) serving hot keys slashes DB calls and latency — the top performance lever, quantified. Its effect depends on workload locality.
- **Queues absorb spikes (lesson 02, Module 9):** a burst is buffered and drained by workers instead of overwhelming the system — async decoupling.
- **Latency percentiles (lesson 01/Module 18):** p50 vs p99 reveals tail latency the average hides — the metric that matters for user experience.

---

# 12. Next Project Connection

Your simulation used a single logical cache/DB. Real systems **distribute** data across many machines that fail independently and can't share a clock — raising consistency and consensus. The next project builds a **replicated key-value store with quorum reads/writes and leader election** — a hands-on taste of distributed systems.

Next: **[Distributed Systems — Project: Replicated Key-Value Store (Raft-lite)](../19%20-%20Distributed%20Systems/04%20-%20Project%20-%20Replicated%20KV%20Store.md)** — simulate replicas, quorum reads/writes (W+R>N), a partition (CAP choice), and majority-based leader election — the theory made runnable.

> **You scaled a service with caching and workers (here); next you distribute its data across replicas and confront CAP + consensus.** The projects enter the distributed-systems layer.

---

## Notes
Correctness tests are **robust** (throughput non-decreasing with workers; caching reduces DB calls; queue drains a spike) — the workload is randomized but the *relationships* hold. The insight comes from the **experiment tables**: throughput rising with workers, DB calls dropping with caching, and a spike queuing rather than overwhelming. Wire in your **Module 17 LRU cache** (real eviction) and vary `hot_fraction`/`cache_size` to see caching's dependence on workload locality (lesson 02).
