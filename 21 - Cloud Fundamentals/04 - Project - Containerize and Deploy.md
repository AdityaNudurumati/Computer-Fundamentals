# Project — Containerize + Deploy (Docker, Kubernetes, CI/CD, IaC)

> **The FINAL project — for Module 21 ([Cloud Fundamentals](./01%20-%20Cloud%20Fundamentals.md)) — and the capstone of the entire roadmap.** You'll take a real app, **containerize** it (Docker), write **Kubernetes manifests** to orchestrate it, set up a **CI/CD pipeline**, and define **Infrastructure as Code** — shipping and operating the software you've spent this whole journey building. Prerequisites: Cloud lessons 01–03, Module 8 (processes/namespaces), Module 20 (secrets), Module 18 (scaling).

---

# 1. Project Overview

You'll build **deploy-lab** — the deployment story for a small cloud-native web service: a **Dockerfile** packaging the app into a portable image (containers = OS processes, lesson 02), **Kubernetes manifests** (Deployment + Service + HPA) that orchestrate it with self-healing/autoscaling (lesson 02), a **CI/CD pipeline** (GitHub Actions: build → test → deploy, lesson 03), and **Terraform IaC** defining the infrastructure declaratively (lesson 03). You'll make the app **cloud-native** (stateless, config-from-env, health-checked — lesson 01/02).

**Why this cements Module 21 (and the whole roadmap):** the lessons covered containers/k8s (02) and CI/CD/IaC/ops (03) — the production layer. Here you *write the actual Dockerfile, manifests, pipeline, and IaC* to ship a service — the culmination where everything (OS, networking, databases, security, scaling) becomes running infrastructure.

> **The payoff:** you'll have deployment artifacts *you wrote* for a real app — the concrete skill of shipping and operating software, closing the transistor-to-cloud journey.

---

# 2. Learning Objectives

- Write a **cloud-native app** (stateless, config-from-env, health checks, graceful shutdown) (lesson 01/02).
- **Containerize** it with a layered, cache-friendly **Dockerfile** (lesson 02).
- Write **Kubernetes manifests**: Deployment (replicas + health probes), Service (load balancer), HPA (autoscaling) (lesson 02).
- Build a **CI/CD pipeline** (build → test → deploy) (lesson 03).
- Define **Infrastructure as Code** (Terraform) declaratively (lesson 03).

---

# 3. Prerequisites

- Cloud lessons 01 (service models/VMs-vs-containers/storage/IaC), 02 (containers/k8s), 03 (CI/CD/IaC/ops).
- Module 8 (containers use namespaces/cgroups), Module 20 (secrets/config), Module 18 (scaling/statelessness).
- (To *run* it: Docker + optionally a local k8s like `minikube`/`kind`. The artifacts themselves are the deliverable — you can build them without a cluster.)

---

# 4. What You'll Build (spec)

```
   1. THE APP: a tiny stateless Flask service — /, /health (liveness), /metrics; config from env (lesson 01/02).
   2. Dockerfile: layered image (deps cached above code), small base, exposes a port (lesson 02).
   3. Kubernetes manifests:
      • Deployment: N replicas, resource limits (cgroups), liveness/readiness probes (self-healing — lesson 02)
      • Service: stable endpoint + load balancing across pods (lesson 02/Module 18)
      • HorizontalPodAutoscaler: scale on CPU (autoscaling — lesson 02/Module 18)
   4. CI/CD (GitHub Actions): checkout → install → TEST → build image → (deploy) (lesson 03)
   5. IaC (Terraform): declare a bucket + managed DB + the cluster, declaratively (lesson 03)
```

---

# 5. Architecture / Design

```
   git push → CI/CD (build → TEST → image → deploy — lesson 03)
                              │
                              ▼  image pushed to a registry
   Kubernetes (declared desired state, lesson 02):
     [Deployment: 3 replicas + probes] → self-healing/autoscaling (HPA)
     [Service] → stable endpoint + load-balances across pods (Module 18)
     pods = CONTAINERS = isolated OS processes (namespaces/cgroups — Module 8/lesson 02)
   Infrastructure (Terraform IaC, lesson 03): bucket + managed DB + cluster, declared as code.
   App is CLOUD-NATIVE (lesson 01/02): stateless, config-from-env (Module 20 secrets), health-checked.
```

---

# 6. Step-by-Step Build

### Milestone 1 — A cloud-native app (stateless, health-checked — lesson 01/02)

```python
# app.py — a tiny stateless service (any pod can serve any request — Module 18)
import os, signal, sys
from flask import Flask, jsonify

app = Flask(__name__)
_requests = 0
# CONFIG FROM ENVIRONMENT (12-factor; secrets from a manager, not code — Module 20/lesson 01)
PORT = int(os.environ.get("PORT", 8000))
DB_URL = os.environ.get("DATABASE_URL", "sqlite:///local.db")   # injected at runtime, never hardcoded

@app.route("/")
def home():
    global _requests; _requests += 1
    return jsonify(message="Hello from deploy-lab", served=_requests)

@app.route("/health")           # LIVENESS/READINESS probe → k8s self-heals if this fails (lesson 02)
def health(): return jsonify(status="ok"), 200

@app.route("/metrics")          # scraped by monitoring (observability — lesson 03)
def metrics(): return f"http_requests_total {_requests}\n", 200, {"Content-Type": "text/plain"}

def shutdown(*_):               # GRACEFUL shutdown on SIGTERM → k8s can drain/replace the pod cleanly (lesson 02)
    print("draining connections, shutting down..."); sys.exit(0)
signal.signal(signal.SIGTERM, shutdown)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=PORT)   # 0.0.0.0 so it's reachable inside the container
```

### Milestone 2 — The Dockerfile (layered, cache-friendly — lesson 02)

```dockerfile
# Dockerfile
FROM python:3.12-slim                 # small base image (fewer bytes, less attack surface)
WORKDIR /app
COPY requirements.txt .               # copy deps FIRST → this layer is CACHED unless deps change (lesson 02)
RUN pip install --no-cache-dir -r requirements.txt
COPY . .                              # copy code LAST → code changes rebuild only this layer
EXPOSE 8000
# run as a non-root user (least privilege — Module 20):
RUN useradd -m appuser && chown -R appuser /app
USER appuser
CMD ["python", "app.py"]              # what runs when the container starts
```
```
# requirements.txt
flask==3.0.0
```
```bash
docker build -t deploy-lab:1.0 .                              # build the layered image
docker run -p 8000:8000 -e PORT=8000 --memory=256m deploy-lab:1.0   # run w/ cgroup limits (Module 8)
# → visit http://localhost:8000/ and http://localhost:8000/health
```

### Milestone 3 — Kubernetes manifests (Deployment + Service + HPA — lesson 02)

```yaml
# k8s/deployment.yaml — DESIRED STATE: k8s reconciles reality to this (lesson 02)
apiVersion: apps/v1
kind: Deployment
metadata: { name: deploy-lab }
spec:
  replicas: 3                                   # keep 3 pods running (self-healing — lesson 02)
  selector: { matchLabels: { app: deploy-lab } }
  template:
    metadata: { labels: { app: deploy-lab } }
    spec:
      containers:
        - name: web
          image: myregistry/deploy-lab:1.0
          ports: [{ containerPort: 8000 }]
          resources:                            # cgroup limits (Module 8/lesson 02)
            requests: { cpu: "100m", memory: "128Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
          env:
            - name: PORT
              value: "8000"
            - name: DATABASE_URL                # from a SECRET, not hardcoded (Module 20)
              valueFrom: { secretKeyRef: { name: app-secrets, key: database-url } }
          livenessProbe:                        # k8s restarts the pod if this fails (self-healing)
            httpGet: { path: /health, port: 8000 }
            initialDelaySeconds: 5
          readinessProbe:                       # k8s won't route traffic until this passes
            httpGet: { path: /health, port: 8000 }
---
# k8s/service.yaml — stable endpoint + load-balances across the pods (Module 18)
apiVersion: v1
kind: Service
metadata: { name: deploy-lab }
spec:
  selector: { app: deploy-lab }
  ports: [{ port: 80, targetPort: 8000 }]
  type: LoadBalancer
---
# k8s/hpa.yaml — AUTOSCALING: add pods when CPU is high (elasticity — lesson 02/Module 18)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: deploy-lab }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: deploy-lab }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
```
```bash
kubectl apply -f k8s/                     # submit desired state → k8s makes it real (lesson 02)
kubectl get pods                          # 3 pods; kill one → k8s restarts it (self-healing)
kubectl set image deploy/deploy-lab web=myregistry/deploy-lab:1.1   # rolling update (Module 18)
```

### Milestone 4 — CI/CD pipeline (build → test → deploy — lesson 03)

```yaml
# .github/workflows/ci-cd.yaml
name: ci-cd
on: [push]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt pytest
      - run: pytest                          # TEST — a failure STOPS the pipeline (lesson 03)
      - run: docker build -t deploy-lab:${{ github.sha }} .   # build image (lesson 02)
  deploy:
    needs: build-test                        # only if CI passed (lesson 03)
    runs-on: ubuntu-latest
    steps:
      - run: echo "push image to registry + kubectl rollout (rolling/canary — Module 18) here"
      # (in a real setup: docker push, then kubectl set image / apply → rolling update with auto-rollback)
```

### Milestone 5 — Infrastructure as Code (Terraform — lesson 03)

```hcl
# main.tf — declare infrastructure as VERSIONED, reviewable code (lesson 03)
resource "aws_s3_bucket" "uploads" {
  bucket = "deploy-lab-uploads"           # object storage for user files (Module 10/lesson 01)
}
resource "aws_db_instance" "db" {         # a MANAGED database (Module 15/lesson 01)
  engine         = "postgres"
  instance_class = "db.t3.micro"
  allocated_storage = 20
  multi_az       = true                   # fault tolerance across AZs (Module 19/lesson 01)
}
# `terraform plan` (preview the diff) → `terraform apply` (reconcile reality to this code — like k8s, lesson 02/03)
# → reproducible, version-controlled, drift-free infrastructure (rebuild identically from code)
```

---

# 7. Reference Implementation (the full artifact set)

```
   deploy-lab/
   ├── app.py                      # the cloud-native service (Milestone 1)
   ├── requirements.txt
   ├── Dockerfile                  # containerize (Milestone 2)
   ├── test_app.py                 # tests the CI pipeline runs (below)
   ├── k8s/
   │   ├── deployment.yaml         # replicas + probes + resource limits (Milestone 3)
   │   ├── service.yaml            # stable endpoint + load balancing
   │   └── hpa.yaml                # autoscaling
   ├── .github/workflows/ci-cd.yaml  # build → test → deploy (Milestone 4)
   └── main.tf                     # Infrastructure as Code (Milestone 5)
```
```python
# test_app.py — the tests CI runs (a failing test blocks deploy — lesson 03)
from app import app
def test_health():
    client = app.test_client()
    r = client.get("/health")
    assert r.status_code == 200 and r.get_json()["status"] == "ok"
def test_home():
    client = app.test_client()
    assert client.get("/").status_code == 200
```

---

# 8. Testing / Verification

```bash
# Locally (no cluster needed to verify most of it):
pytest                                      # app tests pass (what CI runs — lesson 03)
docker build -t deploy-lab:1.0 .            # image builds (layered — lesson 02)
docker run -p 8000:8000 deploy-lab:1.0      # then: curl localhost:8000/health → {"status":"ok"}
kubectl apply --dry-run=client -f k8s/      # manifests are valid (without a live cluster)
terraform validate                           # IaC syntax is valid (without applying)

# With a local cluster (minikube/kind):
kubectl apply -f k8s/ ; kubectl get pods    # 3 pods running
kubectl delete pod <one> ; kubectl get pods # k8s starts a replacement (self-healing — lesson 02)
```
> The **deliverable is the artifact set** (app + Dockerfile + manifests + pipeline + IaC). You can validate/build them without a cloud account; running on a cluster (minikube) shows self-healing live.

---

# 9. Stretch Goals

1. **Deploy on minikube/kind:** actually run it on a local Kubernetes; watch self-healing (kill a pod) and rolling updates (change the image) live (lesson 02).
2. **Deploy your Module 14 HTTP server or Module 15 mini-DB app** instead of the toy Flask app — ship something you built earlier.
3. **Canary/blue-green (Module 18):** configure a canary rollout (send 10% of traffic to a new version, watch metrics, ramp up); or blue-green with instant switch/rollback.
4. **Secrets management (Module 20):** use a real secrets store (Kubernetes Secrets / Vault) instead of env values; never bake secrets into the image.
5. **Observability (lesson 03):** add a Prometheus-format `/metrics` scrape + a dashboard + an alert on error rate (SLO-based — lesson 03).
6. **Multi-stage Docker build:** use a builder stage to keep the final image tiny; scan the image for vulnerabilities (Module 20 dependency hygiene).
7. **Full pipeline:** wire the CI/CD to actually `docker push` + `kubectl rollout` on a real (free-tier) cluster → end-to-end automated deploys.

---

# 10. Common Pitfalls

- **Containers are disposable — don't store state in them (lesson 02/Module 18):** uploads/session data must go to a volume/object storage/DB (the IaC bucket/DB), not the container filesystem (lost on restart/reschedule).
- **Stateless for scaling (lesson 01/02/Module 18):** the HPA/replicas only work because the app holds no per-request state locally — sessions in a shared store, config from env.
- **Health checks are required (lesson 02):** without a `livenessProbe`, k8s can't detect a hung pod to restart it; without `readinessProbe`, it routes traffic to a not-yet-ready pod.
- **Never hardcode secrets (Module 20/lesson 01):** secrets come from Kubernetes Secrets / a manager at runtime — never in the image or committed code (they leak via the registry/repo forever).
- **Layer ordering for cache (lesson 02):** copy `requirements.txt` and install deps *before* copying code, so a code change doesn't invalidate the (expensive) dependency layer.
- **CI without tests isn't safety (lesson 03):** the *test* step is what makes CD safe — auto-deploying untested code just ships bugs faster. Gate deploys on passing tests.
- **`--dry-run`/`validate` first:** validate manifests and IaC before applying to catch errors without touching real infrastructure.

---

# 11. What This Teaches (concept callbacks)

- **Containers = portable OS processes (lesson 02/Module 8):** the Dockerfile packages the app + deps into a layered image; running it is an isolated process (namespaces/cgroups) with resource limits — not a VM.
- **Kubernetes = declarative desired state (lesson 02):** you *declare* replicas/probes/autoscaling; k8s reconciles reality (self-healing, rolling updates) — distributed control (etcd/consensus, Module 19) applied to your app.
- **Cloud-native app (lesson 01/02):** stateless + config-from-env + health-checked + graceful shutdown — the properties that let k8s scale and heal it (Module 18).
- **CI/CD + IaC (lesson 03):** automated tested deploys (CI testing makes CD safe) and version-controlled, reproducible infrastructure (declarative, like k8s) — the operational maturity that ships and runs everything.

---

# 12. Journey Complete — All 21 Projects Built 🎉🎉🎉

**This is the final project of the entire roadmap.** You've now built a hands-on capstone for *every* module — a complete, runnable path from the transistor to planet-scale cloud operations:

```
   M1  Stored-Program Machine Simulator     M12 Bytecode VM + Garbage Collector
   M2  Number-Systems & Bitwise Toolkit     M13 Design a Small Language
   M4  Logic Simulator (gates → ALU)        M14 TCP + HTTP Server
   M5  Assembler + VM (custom ISA)          M15 Mini Database (B-tree + WAL)
   M6  Pipeline + Cache Benchmark            M16 Algorithm Suite
   M7  Cache & Virtual-Memory Simulator      M17 Data-Structure Library
   M8  CPU Scheduler Simulator               M18 Scalable Service Simulation
   M9  Concurrency Lab                       M19 Replicated KV Store (Raft-lite)
   M10 Mini File System                      M20 Secure Auth + Vulnerability Lab
   M11 Compiler Front End                    M21 Containerize + Deploy  ← YOU ARE HERE
```

The projects chain into one story — your **compiler (M11)** emits bytecode your **VM (M12)** runs; your **assembler (M5)** targets a CPU built from your **logic simulator (M4)**; your **database (M15)** uses the **B-tree (M17)** and the **WAL** idea from your **file system (M10)**; your **scalable service (M18)** uses the **LRU cache (M17)** and **queues (M9)**; and this final project **deploys** it all.

> **The whole journey, built by hand and now shipped:** transistors → gates → CPU → memory → OS → concurrency → files → compilers → interpreters → languages → networking → databases → algorithms → data structures → system design → distributed systems → security → **cloud deployment.** You didn't just learn how computers work — you *built* a working model of every layer, and deployed it. 🚀

---

## Answers / Notes
The **app tests** (`test_app.py`) are deterministic and pass with `pytest`. The **Dockerfile, k8s manifests, CI/CD workflow, and Terraform** are real, valid artifacts you can `docker build`, `kubectl apply --dry-run`, and `terraform validate` **without a cloud account** — the artifact set *is* the deliverable. To see it *live* (self-healing, autoscaling, rolling updates), run it on **minikube/kind** (stretch goal 1). Deploying an app you built earlier (Module 14 server or Module 15 mini-DB — stretch goal 2) makes this the true capstone: ship your own software.
