# CI/CD, Infrastructure as Code & Cloud-Native Operations — Shipping and Running Reliably

> **Deep-dive 03 of Module 21 ([Cloud Fundamentals](./01%20-%20Cloud%20Fundamentals.md)) — the FINAL lesson of the entire deep-dive expansion.** Lesson 02 packaged & orchestrated apps (containers/Kubernetes); here we automate *shipping* them (CI/CD), *defining* infrastructure (IaC), and *operating* them reliably. Prerequisites: Module 21 lessons 01–02, Module 11 (build/test), Module 18 (deploy strategies), Module 20 (secrets), Module 19 (reliability).

---

# 1. Definition

### What are CI/CD, IaC, and cloud-native operations?

- **CI/CD** automates the path from code change to production: **CI (Continuous Integration)** = automatically build and **test** every change; **CD (Continuous Deployment/Delivery)** = automatically **deploy** passing changes.
- **IaC (Infrastructure as Code)** = defining your infrastructure (servers, networks, databases, clusters) in **version-controlled code/config** instead of manual console clicking.
- **Cloud-native operations** = running systems reliably in production: monitoring, logging, alerting, secrets management, and the operational practices that keep services healthy.

> **Recall (lesson 01):** CI/CD automates build→test→deploy (rolling/blue-green/canary — Module 18); IaC (Terraform) makes infrastructure reproducible; cloud-native apps are stateless + config-from-env + observable. This lesson opens *how* and *why*.

> **New words:**
> - **Pipeline:** an automated sequence of stages (build → test → deploy) triggered by a code change.
> - **Deployment strategy:** how new code replaces old (rolling / blue-green / canary — Module 18).
> - **Observability:** understanding a system's internal state from its outputs (logs, metrics, traces — lesson 01).
> - **Declarative infrastructure:** you describe the desired infrastructure; the tool makes reality match (like Kubernetes — lesson 02).

### Why do these exist / matter?

Manual building, testing, deploying, and provisioning is **slow, error-prone, and unrepeatable** — the source of "works on my machine," botched deploys, config drift, and 3am outages nobody can reproduce. **CI/CD** makes shipping frequent, safe, and reversible (catch bugs early — Module 11; deploy without downtime — Module 18). **IaC** makes infrastructure reproducible, reviewable, and version-controlled (rebuild an identical environment from code). **Operations practices** make failures detectable and recoverable (Module 19's design-for-failure, in production).

> **Why a Software Engineer needs this:** shipping and operating software *is the job* beyond writing it. CI/CD, IaC, and observability are how modern teams deploy many times a day safely, reproduce environments, and keep services up. Understanding them is essential to work on real production systems — the culmination of everything you've built.

---

# 2. Real-world Analogy

### The "modern automated factory" analogy

Compare a chaotic workshop to a modern factory:
- **CI/CD = the automated assembly line with quality gates.** Raw material (a code change) enters; each station **tests** it (unit tests, integration tests); a defective part is **rejected before shipping** (a failing test blocks the deploy). Passing products roll automatically to shipping (deploy) — no manual hand-carrying, no "forgot to test" mistakes.
- **IaC = the factory blueprint (versioned).** The entire factory layout is documented as a precise, version-controlled blueprint. Burn it down? Rebuild an *identical* factory from the blueprint. Want to change the layout? Edit the blueprint, review the change, apply it — no undocumented ad-hoc tinkering (config drift).
- **Operations = the control room with dashboards and alarms.** Sensors everywhere (monitoring) show throughput, temperature, and errors (metrics/logs/traces); alarms fire when something's wrong (alerts), so operators react *before* customers notice — and can trace exactly which station failed (distributed tracing).

Automated line with quality gates (CI/CD) + versioned blueprint (IaC) + control room (observability) = a factory that ships reliably and rarely breaks — the goal of cloud-native operations.

---

# 3. Internal Working

### The CI/CD pipeline (build → test → deploy)

```
   TRIGGER: a git push / merge → the pipeline runs automatically.
   CI stages:
     1. BUILD: compile / build the container image (Module 11 / lesson 02).
     2. TEST: run unit + integration tests (Module 16's algorithms tested here); lint; security scans.
        → A FAILING test STOPS the pipeline — bad code never reaches production (catch early — Module 11).
   CD stages (only if CI passes):
     3. PUSH the image to a registry.
     4. DEPLOY to staging → run smoke/integration tests.
     5. DEPLOY to production using a safe STRATEGY (rolling / blue-green / canary — Module 18).
     6. MONITOR; auto-ROLLBACK if health checks fail (lesson 02, Module 18).
   → Every change flows through the same automated, tested, reversible path. Deploy many times a day, safely.
```

### Deployment strategies (Module 18, in the pipeline)

```
   ROLLING (default in k8s — lesson 02): gradually replace old pods with new ones (health-checked) →
        zero downtime; slow, gradual rollout.
   BLUE-GREEN: run TWO full environments (blue=old, green=new); switch all traffic to green at once →
        instant cutover + instant rollback (switch back to blue) — but needs double the resources.
   CANARY: send a SMALL % of traffic to the new version, watch metrics, then ramp up (or roll back) →
        limits blast radius; catches problems on real traffic before full rollout (Module 18).
   → CD picks a strategy by risk tolerance; all pair with health checks + auto-rollback (lesson 02).
```

### Infrastructure as Code (declarative, versioned)

```
   Instead of clicking in a cloud console, DECLARE infrastructure in code (e.g., Terraform):
     resource "aws_instance" "web" { ... }   resource "aws_db_instance" "db" { ... }
   `terraform apply` → the tool computes the DIFF between declared and actual state and makes reality match
   (declarative, like Kubernetes — lesson 02). Benefits:
     • REPRODUCIBLE: rebuild an identical environment from code (dev = staging = prod).
     • VERSION-CONTROLLED + REVIEWED: infra changes go through git + code review (auditable, revertible).
     • NO CONFIG DRIFT: the code is the source of truth; no undocumented manual changes.
   → IaC applies the "declarative desired state" idea (lesson 02) to the whole cloud, not just containers.
```

### Observability: the three pillars (lesson 01, deepened)

```
   LOGS: discrete, timestamped events ("user 42 placed order 100", "DB timeout"). For debugging specifics.
   METRICS: numeric time-series (requests/sec, error rate, p50/p99 LATENCY, CPU/memory). For dashboards
        + alerting on trends/thresholds.
   TRACES: follow ONE request across many services (Module 18/19) → find WHERE latency/failures occur in a
        distributed call chain (distributed tracing).
   ALERTS: fire on SLO violations ("page me if error rate > 1% for 5 min") → react before users notice.
   → You can't operate what you can't see. Observability is how you detect, diagnose, and recover (Module 19).
```

### SLIs, SLOs, and error budgets (measuring reliability)

```
   SLI (Service Level Indicator): a measured signal — e.g., "% of requests < 200ms", "% successful".
   SLO (Service Level Objective): the target — e.g., "99.9% of requests succeed" (the "nines", lesson 01).
   ERROR BUDGET: 100% − SLO = allowed failure (99.9% → ~43 min/month of downtime budget). Spend it on
        risk (faster deploys) or protect it (freeze risky changes) → data-driven reliability decisions.
   → Reliability is measured and budgeted, not just hoped for (lesson 01's availability nines).
```

---

# 4. Step-by-Step Explanation

### Step 1 — A change flows through CI/CD

```
   developer pushes code → PIPELINE triggers:
   BUILD (image) → TEST (unit/integration/lint/security) → [fail? STOP + notify] →
   push image → deploy to STAGING → smoke tests → deploy to PROD (canary/rolling) → monitor →
   [health checks fail? AUTO-ROLLBACK]. 
   → Frequent, small, tested, reversible deploys (vs rare, large, risky manual ones — lesson 01).
```

### Step 2 — Test early, fail fast (CI — Module 11/16)

```
   CI runs your test suite on EVERY change so bugs are caught in minutes, not in production:
   • unit tests (functions/algorithms — Module 16), integration tests (services + DB — Module 15),
     linting/formatting, security/dependency scans (Module 20).
   → A failing test BLOCKS the merge/deploy → broken code never ships. "Shift left": find bugs early
     (cheapest to fix at CI, catastrophic to fix in production).
```

### Step 3 — Deploy safely (CD + strategy — Module 18)

```
   Choose by risk: rolling (default, zero-downtime), blue-green (instant cutover/rollback), canary
   (test on real traffic first). ALL rely on HEALTH CHECKS (lesson 02) so a bad version is detected and
   AUTO-ROLLED-BACK. Deploys become routine and low-risk → teams ship many times a day.
```

### Step 4 — Define infrastructure as code (IaC — Terraform)

```
   Write the desired infra in code → review in git → `terraform plan` (preview the diff) → `terraform apply`.
   • Spin up an identical staging env from the same code. • Recover from disaster by re-applying.
   • Every infra change is reviewed, versioned, and revertible — no manual console drift.
   → Declarative (lesson 02): describe the goal; the tool reconciles reality to it.
```

### Step 5 — Operate reliably (observability + on-call)

```
   INSTRUMENT: emit logs, metrics, traces (Section 3). BUILD dashboards (latency, error rate, saturation).
   ALERT on SLO violations (Section 3) → on-call engineer is paged → uses traces/logs to diagnose →
   recovers (rollback, scale, failover — Module 18/19). Afterward: a blameless POSTMORTEM → fix root cause.
   → Design-for-failure (Module 19) in practice: assume failures happen; detect and recover fast.
```

### Step 6 — Cloud-native operational practices (tying it together)

```
   • 12-FACTOR apps (lesson 01): stateless, config-from-env, logs to stdout, disposable (lesson 02).
   • SECRETS from a secrets manager / env, never in code or images (Module 20).
   • IMMUTABLE infrastructure: don't patch running servers — rebuild from a new image/IaC (no drift).
   • AUTOSCALING (Module 18/lesson 02) + health checks + graceful shutdown (lesson 02).
   • DISASTER RECOVERY: backups (Module 10 — RAID is not a backup!), multi-AZ/region (Module 19), tested restores.
   → The culmination: everything you've built (OS, networking, DBs, distributed systems, security)
     shipped and run as automated, observable, reproducible, resilient production infrastructure.
```

---

# 5. Visual Diagrams

### The CI/CD pipeline

```
   git push → [BUILD image] → [TEST: unit/integration/lint/security] ──fail──▶ STOP + notify
                                          │ pass
                              [push to registry] → [deploy STAGING → smoke tests]
                                          │
                              [deploy PROD: rolling/blue-green/canary] → [monitor] ──unhealthy──▶ AUTO-ROLLBACK
   → automated, tested, reversible: deploy many times a day safely (vs rare risky manual deploys).
```

### IaC: declarative infrastructure (like k8s — lesson 02)

```
   infra.tf (DESIRED: 1 web server, 1 DB, a load balancer)
        │ terraform plan (show diff) → terraform apply
        ▼
   cloud provider creates/updates resources to MATCH the code → reproducible, versioned, no drift
   (same declarative reconciliation idea as Kubernetes — lesson 02)
```

### Observability pillars → recovery

```
   LOGS (what happened) + METRICS (how much/how fast) + TRACES (where, across services)
        │ ALERT on SLO violation
        ▼
   on-call paged → diagnose (traces/logs) → recover (rollback/scale/failover — Module 18/19) → postmortem
```

---

# 6. Examples

**Ship-many-times-a-day:** a team merges a small change; CI runs tests in minutes, and if green, CD canary-deploys it to 5% of traffic, watches error rates, then rolls out fully — dozens of safe deploys daily instead of a scary monthly "release night" (Steps 1/3, lesson 01).

**IaC disaster recovery:** a region outage takes down the environment; the team re-runs `terraform apply` in another region and rebuilds the identical infrastructure from code in minutes (Step 4) — impossible with manually-clicked infra.

**Observability catches a regression:** after a deploy, p99 latency metrics spike and an alert fires; a distributed trace shows the new version's DB query is slow (a missing index — Module 15); the team auto-rolls-back and fixes the query (Step 5).

**Error budget decision:** a service is at 99.95% (SLO 99.9%) with budget to spare, so the team ships a risky feature; another service has burned its budget, so risky deploys are frozen until reliability recovers (Section 3) — data-driven, not gut-feel.

---

# 7. Programming Connection

### A CI pipeline (GitHub Actions — build + test on every push — Steps 1–2)
```yaml
name: ci-cd
on: [push]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest                       # TEST — a failure STOPS the pipeline (Module 16, Step 2)
      - run: ruff check .                 # lint / static analysis
      - run: pip-audit                    # dependency security scan (Module 20)
      - run: docker build -t myapp:${{ github.sha }} .   # build the image (lesson 02)
  deploy:
    needs: build-test                     # only runs if CI passed (Step 1)
    runs-on: ubuntu-latest
    steps:
      - run: echo "push image + kubectl rollout (canary/rolling — Module 18) here"
```

### Infrastructure as Code (Terraform — declarative — Step 4)
```hcl
resource "aws_s3_bucket" "uploads" {
  bucket = "myapp-user-uploads"          # this FILE, in git, IS your infrastructure
}
resource "aws_db_instance" "db" {
  engine = "postgres"                     # a managed DB (Module 15/lesson 01)
  instance_class = "db.t3.micro"
}
# `terraform plan` previews the diff; `terraform apply` reconciles reality to this code (like k8s — lesson 02).
```

### Cloud-native app: metrics + health + graceful shutdown (Steps 5–6)
```python
from flask import Flask
import signal, sys, time
app = Flask(__name__)
_requests = 0
@app.route("/health")
def health(): return {"status": "ok"}, 200        # k8s/LB probe → self-healing (lesson 02)
@app.route("/metrics")
def metrics(): return f"requests_total {_requests}\n"   # metrics scraped by monitoring (Section 3)
@app.route("/")
def home():
    global _requests; _requests += 1
    return "ok"
def shutdown(*_): print("draining connections..."); sys.exit(0)
signal.signal(signal.SIGTERM, shutdown)            # graceful shutdown on deploy/scale-down (lesson 02)
import os
DB_URL = os.environ["DATABASE_URL"]                # config from ENV; secrets from a manager (Module 20)
```

> **Unifying idea:** CI/CD automates the tested, reversible path from commit to production (Modules 11/16/18); IaC applies declarative desired-state (lesson 02) to the whole cloud for reproducible, drift-free infrastructure; observability + SLOs + on-call make reliability measurable and recoverable (Module 19). Together they *ship and run* everything you've built — the operational culmination of the whole roadmap.

---

# 8. Representation

The lifecycle of a change, and infra as code:
```
   CODE CHANGE lifecycle (CI/CD):
   commit → BUILD image → TEST (unit/integ/lint/security; fail → STOP) → push → STAGING (smoke tests) →
   PROD (canary → rolling — Module 18) → MONITOR (metrics/logs/traces) → [unhealthy → AUTO-ROLLBACK] → postmortem

   INFRASTRUCTURE as code (versioned, declarative):
   infra.tf (in git):  [ load balancer ][ 3 app servers ][ managed DB ][ object storage ]
        terraform apply → cloud matches the code → reproducible, reviewable, revertible (no drift)

   OBSERVABILITY:  metrics (p99 latency, error rate) → dashboard → alert on SLO breach → page on-call
```

---

# 9. Common Misconceptions

**❌ "CI/CD is just automated deployment."**
✅ **CI** is automated **build + test** (catching bugs early — the safety net); **CD** is automated **deploy**. The *testing* is what makes frequent deploys *safe* — deployment without CI is just faster ways to ship bugs (Steps 1–2).

**❌ "Manual infrastructure setup is fine / faster."**
✅ Manual setup causes **config drift**, is unrepeatable, and can't be reviewed/reverted. **IaC** makes infra reproducible, version-controlled, and disaster-recoverable — the same declarative idea as Kubernetes (Step 4, lesson 02).

**❌ "Deploy = done; monitoring is optional."**
✅ You can't operate what you can't see. **Observability** (logs/metrics/traces) + alerting is how you detect and recover from the failures that *will* happen (Module 19). Deploying blind is operating blind (Step 5).

**❌ "More deploys = more risk."**
✅ **Small, frequent, tested, auto-rollback-able** deploys are *lower* risk than rare, large manual releases (smaller blast radius, faster diagnosis). CI/CD makes frequent deploys the *safe* option (Steps 1/3, lesson 01).

**❌ "Patch the running servers to fix issues."**
✅ Prefer **immutable infrastructure**: rebuild from a new image/IaC rather than patching live servers (which causes drift and un-reproducible state). Replace, don't mutate (Step 6).

**❌ "100% uptime is the goal."**
✅ 100% is impossible and prohibitively expensive; you target an **SLO** (e.g., 99.9%) with an **error budget** to balance reliability vs feature velocity (Section 3, lesson 01).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is CI/CD? What does each part do?
2. What is Infrastructure as Code and why use it over manual setup?
3. What are the three pillars of observability? (Lesson 01.)

**Intermediate**
4. Describe rolling vs blue-green vs canary deployments. (Module 18.)
5. Why does CI (testing) make frequent deploys safe? (Shift-left.)
6. What is config drift and how does IaC prevent it?

**Advanced**
7. What are SLIs/SLOs/error budgets and how do they guide decisions? (Lesson 01.)
8. How does IaC's declarative model relate to Kubernetes's? (Lesson 02.)
9. How do you detect and recover from a bad deploy in production? (Health checks, rollback, traces — Module 18/19.)
10. What are cloud-native operational practices (12-factor, immutable infra, secrets, DR)?

---

# 11. Practice Questions

**Conceptual**
1. Why is CI (automated testing) the part that makes CD (frequent deploys) safe?
2. How is IaC the same idea as Kubernetes's desired-state model? (Lesson 02.)

**Reasoning**
3. A deploy breaks production. What in the pipeline should have caught it, and what limits the damage? (Tests, canary, health checks, auto-rollback.)
4. Your infra was set up by clicking in a console; a new hire can't reproduce staging. Diagnose and fix.

**Design**
5. Sketch a CI/CD pipeline for a containerized web app (stages + gates).
6. What SLIs/SLOs would you set for an API, and how does the error budget guide deploys?

**Prediction**
7. You ship 20 small tested deploys/day vs 1 large manual deploy/month. Which is riskier and why?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. List the stages of a CI/CD pipeline and mark which are CI vs CD.
2. Compare rolling/blue-green/canary in one line each (resource cost, rollback speed, blast radius).
3. Write (in words) an IaC change workflow: edit → plan → review → apply.
4. Define SLI, SLO, and error budget with an example for a web API.

---

# 13. Programming/DevOps Exercises

**1 — A CI workflow with a quality gate (GitHub Actions — Steps 1–2):**
```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest --maxfail=1        # fail fast → blocks merge on any test failure (Module 16)
      - run: ruff check .              # lint gate
```

**2 — Terraform IaC (declarative infra — Step 4):**
```hcl
resource "aws_s3_bucket" "assets" { bucket = "myapp-assets" }
# terraform init → terraform plan (preview) → terraform apply (reconcile) — reproducible + versioned
```

**3 — Expose metrics + health for operations (Steps 5–6):**
```python
from flask import Flask
app = Flask(__name__); errors = 0; total = 0
@app.route("/health")
def health(): return {"status": "ok"}, 200          # liveness (k8s self-heals — lesson 02)
@app.route("/metrics")
def metrics(): return f"http_requests_total {total}\nhttp_errors_total {errors}\n"  # scraped by monitoring
@app.route("/work")
def work():
    global total; total += 1
    return "done"
```

---

# 14. Debugging Exercises (conceptual)

**1 — CD without CI (deploying untested code):**
```
# ❌ auto-deploying every push with no tests → ships bugs faster
# ✅ gate deploys behind a passing CI test suite (Step 1-2) — testing is what makes CD safe
```

**2 — Manual infra causing drift:**
```
# ❌ hotfixing production by clicking in the console → staging ≠ prod, unreproducible, no audit
# ✅ change infrastructure via IaC (edit → plan → review → apply) so it's versioned + reproducible (Step 4)
```

**3 — No monitoring/alerting (operating blind):**
```
# ❌ finding out about an outage from angry users, hours later
# ✅ metrics + alerts on SLOs → paged in minutes → diagnose with traces/logs → recover (Step 5, Module 19)
```

**4 — Patching live servers (mutable infra):**
```
# ❌ SSH into prod and edit config/install packages → drift; the next rebuild loses the change
# ✅ immutable infra: bake changes into a new image/IaC and redeploy (Step 6)
```

---

# 15. Summary

- **CI/CD** automates the path from commit to production: **CI** builds and **tests** every change (catching bugs early — Module 11/16; a failing test blocks the deploy), **CD** deploys passing changes using safe **strategies** (rolling/blue-green/canary — Module 18) with health checks + **auto-rollback** (lesson 02). Result: frequent, small, tested, reversible deploys (lower risk than rare manual ones).
- **IaC** (Terraform) defines infrastructure as **version-controlled, declarative code** — reproducible, reviewable, revertible, drift-free — applying Kubernetes's desired-state idea (lesson 02) to the whole cloud.
- **Observability** (logs, metrics, traces + alerts on **SLOs**) makes systems' internal state visible so you detect and recover from failures (Module 19); **SLIs/SLOs/error budgets** make reliability measurable and guide the reliability-vs-velocity tradeoff (lesson 01).
- **Cloud-native operations**: 12-factor apps (stateless, config-from-env — lesson 01/02), **secrets** from a manager (Module 20), **immutable infrastructure** (rebuild, don't patch), autoscaling + graceful shutdown (Module 18/lesson 02), and tested **disaster recovery** (backups, multi-AZ — Modules 10/19).
- These *ship and run* everything you've built (OS, networking, DBs, distributed systems, security) as automated, observable, reproducible, resilient production infrastructure.

---

# 16. Key Takeaways

1. **CI (testing) is what makes CD (frequent deploys) safe** — automate build→test→deploy so shipping is routine, fast, and reversible.
2. **IaC = declarative, versioned infrastructure** — reproducible and drift-free (the same desired-state idea as Kubernetes, lesson 02).
3. **You can't operate what you can't see** — logs/metrics/traces + SLO-based alerting are mandatory for detecting and recovering from failures (Module 19).
4. **Small, frequent, auto-rollback-able deploys are lower risk** than rare large ones; **immutable infrastructure** beats patching live servers.
5. **Reliability is measured and budgeted** (SLOs/error budgets), not hoped for — the operational maturity that runs everything you've built.

---

# 17. Journey Complete — Every Module, Fully Deep-Dived 🎉🎉

**This is the final lesson of the entire deep-dive expansion.** You now have, for every module of the roadmap, both a broad lesson *and* focused deep-dives — a complete, interconnected library from the transistor to planet-scale operations:

```
   PHYSICAL/LOGIC:   Computer Fundamentals · Binary (7 lessons) · Data Rep · Digital Logic
   HARDWARE:         Computer Architecture · CPU Internals · Memory Hierarchy
   SYSTEM SOFTWARE:  Operating Systems · Processes & Threads · File Systems
   LANGUAGE:         Compilers · Interpreters · Programming Languages
   APPLICATION/CORE: Networking · Databases · Algorithms · Data Structures
   SYSTEMS:          System Design · Distributed Systems · Security · Cloud Fundamentals
```

Every deep-dive cross-references the others — the ALU's adder is Binary's two's complement; the OS's page tables are the Memory Hierarchy's virtual memory; the database's B-tree is a Data Structures tree tuned for File Systems' disk blocks; Kubernetes's etcd is Distributed Systems' consensus; CI/CD tests the Algorithms you wrote. **The whole stack is one connected story.**

### Where to go from here (from the roadmap's closing)
```
   1. BUILD the hands-on projects in each lesson's Section 13 (write an interpreter, a VM, deploy to k8s).
   2. BUILD & DEPLOY a real end-to-end system — it will touch nearly every module.
   3. INTERVIEW PREP: Sections 10 across all modules; Modules 16-19 are the core.
   4. SECOND PASS on the hardware/foundation deep-dives (1-7) now that you've seen the top —
      everything clicks deeper the second time.
```

> **The whole journey, complete:** transistors switch → gates compute → CPUs execute → caches/memory feed them → the OS shares them → processes/threads run the work → file systems persist it → compilers/interpreters run our languages → networks connect machines → databases store truth → algorithms & structures make it efficient → design & distribution make it scale → security protects it → **CI/CD, IaC, and the cloud ship and run it all.** You understand computers from the transistor up to large-scale, production software operations. 🚀

---

## Answers to Section 11
- **Q3:** **Tests in CI** should have caught the bug before deploy (Step 2); if it slipped through, a **canary** deploy limits exposure to a small % of traffic, and **health checks + auto-rollback** (Module 18/lesson 02) revert it quickly — minimizing the blast radius.
- **Q4:** The infra was set up **manually** (config drift, unreproducible). Fix: define it as **Infrastructure as Code** (Terraform) in git so anyone can `terraform apply` to reproduce an identical staging environment (Step 4).
- **Q5:** git push → build image → run tests (unit/integration/lint/security; fail → stop) → push to registry → deploy to staging + smoke tests → deploy to prod (canary/rolling) → monitor → auto-rollback on failure (Steps 1–3).
- **Q6:** SLIs like "% of requests < 200ms" and "% successful"; SLO e.g. "99.9% success"; the **error budget** (0.1% ≈ 43 min/month) governs whether you ship risky changes (budget remaining) or freeze (budget spent) — Section 3.
- **Q7:** The **1 large monthly manual deploy** is riskier: a big untested batch has a large blast radius and is hard to diagnose/roll back. **20 small tested deploys/day** each change little, are auto-tested and auto-rollback-able → smaller blast radius, faster recovery (Steps 1/3, lesson 01).
