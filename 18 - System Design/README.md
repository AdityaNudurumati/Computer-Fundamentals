# System Design (Module 18)

Building systems that scale — where *every* prior module combines. The core of senior-level interviews and real architecture. Begins the integrative Systems layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [System Design](./01%20-%20System%20Design.md) | Horizontal vs vertical scaling, load balancing, statelessness, caching (Module 7 at scale), read replicas & sharding (Module 15), message queues, the design process + back-of-envelope estimation, reliability/no-SPOF, monolith vs microservices, observability |
| 02 | [Caching & Scaling Patterns](./02%20-%20Caching%20and%20Scaling%20Patterns.md) | The caching hierarchy, cache-aside/write-through/write-back, invalidation (TTL/write/version), horizontal scaling & statelessness, replicas vs sharding, consistent hashing, hot keys, and queues |
| 03 | [System Design Case Studies](./03%20-%20System%20Design%20Case%20Studies.md) | End-to-end designs — URL shortener (ID gen + read scaling), news feed (fan-out write-vs-read hybrid + celebrity problem), chat (WebSockets + connection registry + ordering) |
| 04 | 🛠️ [Project — Scalable Service Simulation](./04%20-%20Project%20-%20Scalable%20Service%20Simulation.md) | **Build it:** simulate a load balancer + stateless workers + LRU cache + queue; measure throughput, p50/p99 latency, and DB-load reduction as you add workers and enable caching |

## Where this sits in the roadmap

```
   Algorithms + Data Structures (done)
   →  MODULE 18: System Design   ← you are here (starts the Systems layer)
      MODULE 19: Distributed Systems ...
```

> **The one idea to carry forward:** *System design is applied fundamentals composed at scale.* Statelessness + load balancing + caching enable horizontal scaling; design for failure (redundancy, timeouts, retries, circuit breakers); estimate before architecting; monolith first, microservices only when justified.
