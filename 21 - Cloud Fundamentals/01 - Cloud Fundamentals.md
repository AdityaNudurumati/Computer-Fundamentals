# Cloud Fundamentals — Running Software at Scale

> **Module 21 of the [ROADMAP](../ROADMAP.md)** — the final module. Prerequisites: [Operating Systems](../08%20-%20Operating%20Systems/) (containers use OS features), [Networking](../14%20-%20Networking/), [System Design](../18%20-%20System%20Design/) & [Distributed Systems](../19%20-%20Distributed%20Systems/) (what you deploy), [Security](../20%20-%20Security/) (IAM). This is where everything you've built becomes something you actually **deploy and operate**.

---

# 1. Definition

### What is cloud computing?

**Cloud computing** is renting computing resources (servers, storage, databases, networking) on demand over the internet from a provider (AWS, Google Cloud, Azure), instead of buying and running your own physical hardware.

You pay for what you use, scale up or down in minutes, and let the provider handle the physical data centers, power, cooling, and hardware maintenance.

> **New words:**
> - **On-premises ("on-prem"):** you own and run physical servers in your own building. Full control, huge upfront cost, you handle everything.
> - **Cloud:** you rent virtualized resources from a provider's data centers. Elastic, pay-as-you-go, provider handles the physical layer.
> - **Elasticity:** the ability to automatically add/remove resources as demand changes (scale out during a traffic spike, scale in at night).

### Why does the cloud exist? Why not just buy servers?

Running your own servers is painful and wasteful:
1. **Upfront cost & risk:** buying enough hardware for peak load (Black Friday) means it sits idle 99% of the time. The cloud lets you rent exactly what you need, when you need it.
2. **Speed:** launching a server takes minutes in the cloud vs weeks to buy/rack physical hardware.
3. **Elasticity:** auto-scale with demand (System Design, Module 18) — impossible with fixed hardware.
4. **Managed services:** the provider runs databases, queues, and load balancers for you, so you don't operate them yourself.
5. **Global reach & reliability:** deploy near users worldwide (Module 14 latency) with built-in redundancy across data centers.

> **Why a Software Engineer needs this:** almost all modern software deploys to the cloud. Understanding compute, storage, networking, containers, and deployment is essential to ship and operate real systems — and it's where every fundamental you've learned (OS, networking, databases, distributed systems, security, scaling) becomes concrete production infrastructure.

---

# 2. Real-world Analogy

### The "electricity utility" analogy

Before public power grids, every factory ran its own generator (on-prem): expensive, maintained in-house, sized for peak, idle otherwise. Then utilities arrived — you just **plug into the grid and pay for the kilowatt-hours you use**. No generator to buy or maintain; the utility handles generation and reliability.

The cloud is the **utility model for computing**: plug in, use what you need, pay per use, and let the provider run the "power plant" (data centers). You focus on your product, not on generators.

### The "renting vs owning a home" analogy (service models)

- **On-prem = building your own house:** total control, you handle everything (foundation, plumbing, repairs).
- **IaaS = renting an unfurnished apartment:** you get the space (virtual machines); you bring and manage furniture (OS, software).
- **PaaS = a serviced apartment:** furnished and maintained; you just move in your belongings (your code) and the landlord handles the rest.
- **SaaS = a hotel:** everything done for you; you just use it (Gmail, Dropbox) — no management at all.

Higher up = less control but less work. You choose based on how much you want to manage.

---

# 3. Internal Working

### The service models (IaaS / PaaS / SaaS)

```
   Who manages what (you ▓ vs provider ░):
                        On-Prem   IaaS     PaaS     SaaS
   Application          ▓▓▓▓      ▓▓▓▓     ▓▓▓▓     ░░░░
   Runtime/Data         ▓▓▓▓      ▓▓▓▓     ▓▓▓▓     ░░░░
   OS                   ▓▓▓▓      ▓▓▓▓     ░░░░     ░░░░
   Virtualization       ▓▓▓▓      ░░░░     ░░░░     ░░░░
   Servers/Storage/Net  ▓▓▓▓      ░░░░     ░░░░     ░░░░
   ──────────────────────────────────────────────────────
   Examples:            —         EC2/VMs  Heroku/  Gmail/
                                           App Engine Salesforce
```
> As you move IaaS → PaaS → SaaS, you hand more responsibility to the provider and manage less. This is the **abstraction ladder** again (Module 1) — applied to infrastructure.

### Regions and availability zones (built on Distributed Systems)

```
   REGION: a geographic area (e.g., "US-East", "Asia-South") — deploy near users (latency, M14).
   AVAILABILITY ZONE (AZ): an isolated data center within a region. Spread across
        multiple AZs so one data-center failure doesn't take you down (fault tolerance, M19).
   → "Multi-AZ" / "multi-region" = the cloud implementation of no-single-point-of-failure.
```

### Compute options (three ways to run code)

```
   VIRTUAL MACHINES (IaaS, e.g. EC2): a full virtual computer with its own OS. Most
        control; you manage the OS, patching, scaling. Uses a HYPERVISOR (below).
   CONTAINERS (Docker): package your app + its dependencies into a lightweight, portable
        unit that shares the host OS kernel. Fast to start, efficient (below).
   SERVERLESS / FUNCTIONS (AWS Lambda): you upload a function; the provider runs it on
        demand, auto-scales it, and you pay per invocation. No server management at all.
```

### VMs vs containers (a key distinction — ties to Module 8)

```
   VIRTUAL MACHINE: a HYPERVISOR emulates hardware; each VM runs a FULL guest OS.
        Strong isolation, but heavy (GBs, slow boot — a whole OS per VM).

   CONTAINER: uses Linux kernel features — NAMESPACES (isolate what a process sees:
        its own filesystem, network, process list) and CGROUPS (limit CPU/memory) —
        to isolate apps that SHARE the host's OS kernel. Lightweight (MBs, boots in ms).

   ┌───────────── VMs ─────────────┐     ┌────────── Containers ──────────┐
   │ App A │ App B │ App C          │     │ App A │ App B │ App C            │
   │ OS    │ OS    │ OS   ← heavy!  │     │ (share the host OS kernel)      │
   │      HYPERVISOR                │     │      CONTAINER RUNTIME (Docker) │
   │      HOST OS + HARDWARE        │     │      HOST OS + HARDWARE         │
   └───────────────────────────────┘     └─────────────────────────────────┘
```
> **Containers are an OS feature (Module 8):** namespaces and cgroups are Linux kernel mechanisms. This is why understanding the OS makes cloud infrastructure click — a container is just isolated, resource-limited processes, not a separate machine.

### Storage types

```
   OBJECT STORAGE (S3): store files/blobs by key; massively scalable, accessed over
        HTTP (Module 14). Great for images, videos, backups, static sites. NOT a filesystem.
   BLOCK STORAGE (EBS): a virtual disk attached to a VM; behaves like a raw drive
        (Module 10) — you put a filesystem on it. For databases, OS disks.
   FILE STORAGE (EFS): a shared network filesystem multiple machines can mount.
   → Object storage differs from a file system (Module 10): flat key→blob, not a tree,
     optimized for scale and durability, not low-latency random access.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Containers and images (the modern deployment unit)

> **New words:**
> - **Image:** a read-only template with your app + dependencies + config (built from a `Dockerfile`). Portable — "works on my machine" becomes "works everywhere."
> - **Container:** a running instance of an image (isolated processes, Step above).
```
   Dockerfile (recipe) → docker build → IMAGE → docker run → CONTAINER (running app)
   The image is immutable and portable → run the SAME artifact in dev, test, and prod.
```

### Step 2 — Orchestration with Kubernetes (running many containers)

One container is easy; running hundreds across many machines, with health checks, scaling, and failover, needs **orchestration**.
```
   KUBERNETES (k8s): schedules containers across a cluster of machines, restarts crashed
        ones, scales them up/down, load-balances traffic, and does rolling updates.
   Core ideas: POD (one+ containers), DEPLOYMENT (desired state: "run 5 replicas"),
        SERVICE (stable network endpoint + load balancing), the scheduler places pods on nodes.
   → You declare the DESIRED state; k8s continuously reconciles reality to match it.
        This is distributed-systems consensus (Module 19) applied to running your apps.
```

### Step 3 — Autoscaling (elasticity in action — Module 18)

```
   Set rules: "keep CPU ~60%; between 2 and 20 servers."
   Traffic spikes → metrics rise → autoscaler ADDS servers → load spreads (Module 18).
   Traffic falls  → autoscaler REMOVES servers → you stop paying for idle capacity.
   → Requires STATELESS servers (Module 18) so any instance can be added/removed freely.
```

### Step 4 — Managed services (don't run it yourself)

The cloud offers ready-run versions of things you studied:
```
   Managed DATABASES (RDS, Cloud SQL): the provider runs PostgreSQL/MySQL — backups,
        replication, failover handled for you (Module 15).
   Managed QUEUES (SQS, Pub/Sub): message queues without operating Kafka (Module 18).
   Managed CACHES (ElastiCache): Redis/Memcached as a service (Module 7/18 caching).
   Load balancers, CDNs, object storage, monitoring — all managed.
   → Tradeoff: less operational burden + reliability, vs less control + provider lock-in.
```

### Step 5 — CI/CD (automated build, test, deploy)

> **New words:**
> - **CI (Continuous Integration):** automatically build and **test** every code change (catch bugs early — ties to Modules 11/16).
> - **CD (Continuous Deployment/Delivery):** automatically **deploy** passing changes to production.
```
   git push → CI runs tests/build → build container image → deploy to staging → (approve)
            → deploy to production (rolling/canary) → monitor.
   Deploy strategies: ROLLING (replace instances gradually), BLUE-GREEN (switch traffic
        to a new environment), CANARY (send 1% of traffic first, watch, then ramp up).
   → Automation makes deploys frequent, safe, and reversible (roll back on failure).
```

### Step 6 — Infrastructure as Code (IaC) and IAM

```
   INFRASTRUCTURE AS CODE (Terraform, CloudFormation): define your servers, networks,
        and databases in CODE/config files, version-controlled and repeatable. No manual
        clicking in a console → reproducible, auditable, reviewable infrastructure.
   IAM (Identity and Access Management): control WHO (users/services) can do WHAT on
        which resources — the cloud's authorization system (least privilege, Module 20!).
```

### Step 7 — The twelve-factor / cloud-native principles

Apps that thrive in the cloud follow patterns you've met:
```
   - STATELESS processes (state in managed DB/cache) → horizontal scale (Module 18).
   - Config via ENVIRONMENT variables / secrets manager (never hardcoded — Module 20).
   - Treat servers as DISPOSABLE ("cattle, not pets") → any instance can be replaced.
   - Health checks + graceful shutdown → orchestrators can manage lifecycle.
   - Observability: logs, metrics, traces, alerts (Module 18) — essential in the cloud.
```

---

# 5. Visual Diagrams

### The abstraction ladder (control vs convenience)

```
   more control ▲   On-Prem    (you run the data center)
                │   IaaS (VMs) (you run the OS + app)
                │   Containers (you run the app; share host OS)
                │   PaaS       (you run just the code)
                │   Serverless (you run just a function)
   less work    ▼   SaaS       (you just use the product)
```

### VMs vs containers (weight difference)

```
   VM:        [ App ][ full Guest OS (GBs) ] × each → heavy, slow boot
              on a HYPERVISOR
   Container: [ App ][ deps only (MBs) ] × each → light, boots in ms
              sharing ONE host OS kernel (namespaces + cgroups, Module 8)
```

### A cloud-native deployment (everything you've learned, deployed)

```
   [Users] → DNS + CDN (M14) → Load Balancer
                                   │
                        Kubernetes cluster (multi-AZ, M19)
                         ┌─── pod: app (container) ×N (autoscaled, M18) ───┐
                         │        │              │                          │
                    managed cache  managed queue → workers          managed DB
                    (Redis, M7/18) (SQS, M18)                       (RDS, M15, replicated)
                         │
                    object storage (S3) for files/media (M6/10)
   All defined in Terraform (IaC), deployed via CI/CD, secured by IAM (M20), monitored.
```

---

# 6. Examples

**Real-world:** a startup deploys its app as a Docker container to a managed Kubernetes service across 3 availability zones, uses a managed PostgreSQL (RDS) with read replicas, Redis for caching, S3 for user uploads, a CDN for static assets, and a CI/CD pipeline that tests and deploys on every merge. They wrote *zero* physical-infrastructure code — and can scale from 100 to 1M users by changing autoscaling limits.

**Serverless example:** an image-thumbnail generator runs as a Lambda function triggered whenever a file lands in object storage — no server to manage, scales to zero when idle (you pay nothing), scales up automatically under load.

**Elasticity example:** a ticketing site autoscales from 3 to 50 servers during an on-sale spike, then back to 3 — paying for peak capacity only during the peak (impossible with owned hardware).

**Blue-green deploy:** a new version is deployed to a parallel "green" environment; traffic switches from "blue" to "green" instantly; if errors spike, switch back — zero-downtime, instantly reversible.

---

# 7. Programming Connection

### A Dockerfile (package your app into a portable image)
```dockerfile
FROM python:3.12-slim          # base image (a minimal OS + Python)
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt   # install deps INTO the image
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]        # what runs when the container starts
```
```bash
docker build -t myapp .         # build the IMAGE (Step 1)
docker run -p 8000:8000 myapp   # run a CONTAINER from it
```

### Cloud-native config (Module 20 — no hardcoded secrets)
```python
import os
DATABASE_URL = os.environ["DATABASE_URL"]   # from env/secrets, not the source code
PORT = int(os.environ.get("PORT", 8000))    # provider tells you the port
# Health check endpoint so the orchestrator (k8s) knows the app is alive:
# GET /health → 200 OK
```

### CI pipeline (GitHub Actions — test on every push)
```yaml
name: CI
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest            # run tests automatically (CI) before any deploy
```

### Infrastructure as Code (Terraform — declare, don't click)
```hcl
resource "aws_s3_bucket" "uploads" {
  bucket = "myapp-user-uploads"     # this file, version-controlled, IS your infrastructure
}
# `terraform apply` creates/updates resources to match this declared state.
```

> **Unifying idea:** the cloud is where your architecture (Module 18), distributed guarantees (Module 19), and security (Module 20) become real, running infrastructure — containers are OS processes (Module 8), storage is Module 10 concepts as services, and orchestration is distributed consensus (Module 19) keeping your app in its desired state.

---

# 8. Representation: what a deployment actually consists of

The artifacts and layers of a cloud deployment:
```
   SOURCE CODE (git)
        │  CI/CD builds →
   CONTAINER IMAGE (immutable: app + deps + config template)  ← stored in a registry
        │  orchestrator runs →
   RUNNING CONTAINERS (pods) across NODES across AVAILABILITY ZONES
        │  fronted by →
   LOAD BALANCER + DNS + CDN  (Module 14)
        │  backed by →
   MANAGED DB / CACHE / QUEUE / OBJECT STORAGE  (Modules 15, 7, 18, 10)
        │  governed by →
   IAM policies (who can touch what — Module 20) + IaC definitions (Terraform)
        │  observed by →
   Metrics / logs / traces / alerts  (Module 18)
```

---

# 9. Common Misconceptions

**❌ "The cloud is just someone else's computer."**
✅ Technically yes, but the value is the **managed services, elasticity, global reach, and automation** — you rent capabilities (databases, queues, autoscaling), not just raw machines.

**❌ "Containers are lightweight virtual machines."**
✅ Containers **share the host OS kernel** (via namespaces/cgroups — Module 8) and run as isolated processes; VMs each run a **full guest OS** on a hypervisor. Containers are far lighter and faster.

**❌ "The cloud is always cheaper."**
✅ Pay-as-you-go is cheap for variable/spiky loads, but steady high-scale workloads can be *more* expensive than owned hardware. Cost engineering (right-sizing, autoscaling, reserved capacity) matters.

**❌ "Serverless means there are no servers."**
✅ There *are* servers — the **provider manages them** and runs your function on demand, scaling to zero when idle. You just don't provision or operate them.

**❌ "Moving to the cloud makes my app automatically scalable/reliable."**
✅ The cloud *enables* scale/reliability, but your app must be designed for it (stateless, multi-AZ, health checks — Modules 18–19). Lift-and-shift of a poorly-designed app stays poorly-designed.

**❌ "Stateful containers are fine."**
✅ Containers are **disposable** ("cattle, not pets") and can be killed/rescheduled anytime. Keep state in managed databases/storage, not inside the container (Module 18 statelessness).

**❌ "Hardcoding cloud credentials in code is convenient and fine."**
✅ It's a serious security hole (Module 20) — secrets in code leak via repos. Use environment variables, secrets managers, and IAM roles.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is cloud computing and why use it over on-prem?
2. What are IaaS, PaaS, and SaaS? Give an example of each.
3. What is elasticity/autoscaling?

**Intermediate**
4. Containers vs virtual machines — how do they differ and why are containers lighter?
5. What is Docker (image vs container)? What problem does it solve?
6. Object vs block storage — when to use each?

**Advanced**
7. What is Kubernetes and what problems does it solve? (Orchestration, desired state.)
8. What are availability zones and regions, and why deploy across multiple AZs? (Module 19.)
9. What is CI/CD? Describe rolling vs blue-green vs canary deploys.
10. What is Infrastructure as Code and why is it valuable? What is IAM? (Module 20.)
11. How do containers use OS features (namespaces, cgroups)? (Module 8.)

---

# 11. Practice Questions

**Conceptual**
1. Explain the IaaS/PaaS/SaaS ladder using the housing analogy.
2. Why does horizontal autoscaling require stateless apps? (Module 18.)

**Reasoning**
3. Choose VM, container, or serverless: (a) a rarely-triggered image resizer, (b) a legacy app needing a specific OS, (c) a microservice deployed 50×.
4. Your app stores uploaded user files locally on each container; files vanish when containers restart. Why, and what's the fix?

**Design**
5. Sketch a cloud deployment for a web app expecting variable traffic (LB, autoscaled containers, managed DB, cache, object storage, multi-AZ).

**Tradeoff**
6. Give one advantage and one disadvantage of managed services vs self-hosting.

**Prediction**
7. Why might a steady, predictable, high-scale workload be cheaper on-prem than in the cloud?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the IaaS/PaaS/SaaS "who manages what" table from memory.
2. Draw VMs vs containers, labeling the hypervisor, guest OSes, and the shared host kernel.
3. List which cloud service you'd use for: a database, a message queue, file storage, static assets, running a function on an event.
4. Write the steps of a CI/CD pipeline from `git push` to production with a canary deploy.

---

# 13. Programming/DevOps Exercises

**1 — Write a Dockerfile for a Python app and run it:**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install flask
EXPOSE 5000
CMD ["python", "app.py"]
```
```bash
# docker build -t hello .
# docker run -p 5000:5000 hello   → your app runs in an isolated container
```

**2 — Make an app cloud-native (config from environment):**
```python
import os
config = {
    "db_url": os.environ.get("DATABASE_URL", "sqlite:///local.db"),
    "port": int(os.environ.get("PORT", 5000)),
    "debug": os.environ.get("DEBUG", "false") == "true",
}
print(config)   # 12-factor: config from env, not hardcoded (Module 20)
```

**3 — Add a health check endpoint (for orchestrators):**
```python
from flask import Flask
app = Flask(__name__)
@app.route("/health")
def health():
    return {"status": "ok"}, 200   # k8s/load balancer pings this to know the app is alive
@app.route("/")
def home():
    return "Hello, cloud!"
```

**4 — A minimal CI workflow (GitHub Actions):**
```yaml
name: ci
on: [push]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest
      # next steps would build the Docker image and deploy on success
```

---

# 14. Debugging Exercises

**1 — Stateful container losing data on restart:**
```python
# ❌ writing uploads to the container's local disk → lost when the container is rescheduled
save_file("/app/uploads/" + name)
# ✅ store in OBJECT STORAGE (S3) or a managed volume — containers are disposable (Module 18)
upload_to_s3(bucket, name, data)
```

**2 — Hardcoded secrets (security + portability failure):**
```python
DB_PASSWORD = "supersecret123"          # ❌ leaks via git; can't change per environment
DB_PASSWORD = os.environ["DB_PASSWORD"] # ✅ from env/secrets manager (Module 20)
```

**3 — No health check → orchestrator can't manage the app:**
```
# ❌ no /health endpoint → k8s can't tell if the app is alive → won't restart a hung pod
# ✅ add a liveness/readiness endpoint so the orchestrator can heal and route correctly
```

**4 — Assuming autoscaling helps a stateful, single-instance app:**
```
# ❌ scaling out an app that keeps sessions in local memory → users randomly logged out
#    (same bug as Module 18) — autoscaling REQUIRES statelessness
# ✅ move state to a shared cache/DB, then autoscale freely
```

---

# 15. Summary

- **Cloud computing** = renting elastic, on-demand infrastructure from a provider instead of owning hardware — pay-as-you-go, fast, globally reachable, with **managed services**.
- **Service models** trade control for convenience: **IaaS** (VMs) → **PaaS** (just code) → **SaaS** (just use it). Deploy across **regions** and **availability zones** for low latency and fault tolerance (Module 19).
- **Compute:** VMs (full OS, hypervisor), **containers** (share the host kernel via **namespaces/cgroups** — OS features, Module 8; lightweight, portable), and **serverless** (functions, no server management). **Kubernetes** orchestrates containers to a **declared desired state**.
- **Storage:** object (S3, blobs by key), block (virtual disks), file (shared FS). **Autoscaling** delivers elasticity (needs stateless apps, Module 18). **Managed services** run your DB/queue/cache for you.
- **CI/CD** automates build→test→deploy (rolling/blue-green/canary); **Infrastructure as Code** (Terraform) makes infra reproducible; **IAM** enforces least-privilege access (Module 20).
- **Cloud-native apps** are stateless, config-from-environment, disposable, health-checked, and observable — every principle from earlier modules made concrete.

---

# 16. Key Takeaways

1. **The cloud is a utility** — rent capabilities (compute, storage, managed services) elastically instead of owning hardware.
2. **Containers are OS processes, not mini-VMs** — namespaces + cgroups (Module 8) make them light and portable; VMs run full guest OSes.
3. **Cloud-native = stateless + disposable + config-from-env + observable** — the deployment form of System Design (Module 18) and Distributed Systems (Module 19).
4. **Automate everything** (CI/CD, IaC) and **secure everything** (IAM, secrets, least privilege — Module 20).
5. **The cloud is where every layer you learned runs in production** — OS, networking, databases, distributed systems, security, and scaling become concrete infrastructure.

---

# 17. Journey Complete — and What's Next

🎉 **You've completed the entire 21-module roadmap** — from a single transistor switching voltage to planet-scale software running in the cloud. You now understand computers *and* the systems built on them, layer by connected layer:

```
   transistors → gates → CPU → memory → OS → processes/threads → file systems →
   compilers → interpreters → languages → networking → databases →
   algorithms → data structures → system design → distributed systems → security → cloud
```

Every layer built on the one below; every "how does the computer actually do this?" was answered down to the mechanism. **That depth is your edge** — most engineers know the top layers only.

### Where to go from here
```
   1. GO DEEPER: revisit any module and build the hands-on PROJECTS in its Section 13
      (build a CPU in a logic simulator, write an interpreter, deploy a real cloud app).
   2. BUILD REAL SYSTEMS: combine modules — build and deploy a scalable web service
      end-to-end (it will touch nearly every module).
   3. PRACTICE INTERVIEWS: Sections 10 (interview Qs) + Modules 16–18 are your prep core.
   4. SECOND PASS: re-read the HARDWARE modules (4–7) now that you've seen the top —
      everything clicks deeper the second time.
```

> **The whole journey in one sentence (now fully earned):** transistors switch → gates compute → CPUs execute → memory feeds them → the OS shares them → processes/threads do the work → file systems persist it → compilers/interpreters run our languages → networks connect machines → databases store truth → algorithms & structures make it efficient → design & distribution make it scale → security protects it → **the cloud runs it all.** You understand computers from the transistor up to large-scale software. 🚀

---

## Answers to Section 11
- **Q3:** (a) serverless (rare, event-driven, scale-to-zero); (b) VM (needs a specific full OS); (c) container (many identical lightweight instances, orchestrated).
- **Q4:** Containers are **disposable** and can be rescheduled/restarted, losing local disk. Store files in **object storage** (S3) or a managed persistent volume, not the container's filesystem.
- **Q6:** Advantage: no operational burden + built-in reliability/backups. Disadvantage: less control + potential provider lock-in (and sometimes higher cost).
- **Q7:** Cloud pay-as-you-go shines for **variable** load; a steady, predictable, always-high workload keeps rented resources fully utilized 24/7, where owned/reserved hardware can be cheaper over time (no per-hour premium).
