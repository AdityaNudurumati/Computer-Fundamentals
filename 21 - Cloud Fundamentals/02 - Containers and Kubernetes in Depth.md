# Containers & Kubernetes in Depth — Packaging and Orchestrating Software

> **Deep-dive 02 of Module 21 ([Cloud Fundamentals](./01%20-%20Cloud%20Fundamentals.md)).** Lesson 01 introduced containers vs VMs and Kubernetes; here we go deep on *how* containers work (OS features), images/layers, and how Kubernetes orchestrates them. Prerequisites: Module 21 lesson 01, Module 8 (OS/processes/namespaces), Module 19 (consensus — etcd), Module 18 (scaling).

---

# 1. Definition

### What are containers and Kubernetes?

- A **container** packages an application with all its dependencies into a lightweight, portable, isolated unit that shares the host OS kernel — running as **isolated processes**, not a separate machine.
- **Kubernetes (k8s)** is a container **orchestrator**: it runs, scales, heals, load-balances, and updates containers across a cluster of machines, continuously driving reality toward a **declared desired state**.

> **Recall (lesson 01):** containers use OS features (**namespaces + cgroups**, Module 8) to isolate processes sharing one kernel — far lighter than VMs (which each run a full guest OS). Kubernetes schedules containers to a desired state. This lesson opens *how*.

> **New words:**
> - **Image:** an immutable, layered template (app + dependencies + config) built from a `Dockerfile`.
> - **Container:** a running instance of an image (isolated processes).
> - **Namespace (Linux):** isolates *what a process can see* (its own filesystem, network, process list).
> - **cgroup (control group):** limits *what a process can use* (CPU, memory).
> - **Pod / Deployment / Service:** Kubernetes's units for a container group / desired replica set / stable network endpoint.

### Why do containers and orchestration exist?

**Containers** solve "it works on my machine": by packaging the app *with* its exact dependencies into a portable image, the *same artifact* runs identically in dev, test, and prod (lesson 01). They're lightweight (share the kernel → MBs, boot in ms — vs VMs' GBs/seconds), so you can pack many per machine and start them instantly.

**Orchestration (Kubernetes)** solves running containers *at scale*: one container is easy, but hundreds across many machines — with health checks, autoscaling, failover, rolling updates, and networking — is not. Kubernetes automates all of that from a declarative spec (lesson 01, Module 18).

> **Why a Software Engineer needs this:** most modern software ships in containers and deploys to Kubernetes (or similar). Understanding that containers are OS processes (not mini-VMs), how images/layers work, and how k8s reconciles desired state explains deployment behavior, resource limits, stateless design (Module 18), and debugging production. It's essential to ship and operate real systems (lesson 01).

---

# 2. Real-world Analogy

### Containers: the "shipping container" analogy (the industry's namesake)

Before standardized shipping containers, cargo was loaded piece by piece — slow, and every ship/truck/crane needed custom handling. The **standard container** changed everything: pack goods once, and *any* ship, truck, or crane handles the identical box. Software containers do the same — **package the app + dependencies once**, and it runs identically on any machine with a container runtime (lesson 01's portability). And unlike renting a whole separate ship per shipment (a VM with its own OS), containers share the same ship (host kernel) — many boxes, one vessel, lightweight.

### Kubernetes: the "shipping port control tower" analogy

A busy port (cluster) has many containers arriving, and a **control tower (Kubernetes)** manages them: it decides *which berth (node)* each container goes to (scheduling), replaces any container that falls overboard (self-healing/restart), adds more when traffic surges (autoscaling), and reroutes trucks when a berth closes (load balancing/failover). You tell the tower *what you want* ("keep 5 of these running, reachable here") — the **desired state** — and it continuously makes reality match, reacting to failures automatically. You declare the goal; the tower handles the how.

---

# 3. Internal Working

### How containers work: namespaces + cgroups (OS features — Module 8)

A container is **not a VM** — it's isolated processes on the host kernel, using two Linux kernel features:
```
   NAMESPACES — isolate WHAT a process SEES (Module 8's isolation, made granular):
     • PID namespace: its own process tree (thinks it's PID 1; can't see host processes).
     • Mount namespace: its own filesystem view (the image's files, not the host's).
     • Network namespace: its own network interfaces/IP.
     • UTS/IPC/user namespaces: own hostname, IPC, user mapping.
   CGROUPS (control groups) — limit WHAT a process can USE:
     • CPU shares/quota, memory limits, I/O limits (so one container can't starve others).
   → A container = a normal process (Module 8) wrapped in namespaces (isolation) + cgroups (limits).
     No guest OS, no hypervisor → lightweight (lesson 01). This is why containers are OS-level, not VMs.
```

### Images and layers (build once, run anywhere)

```
   An IMAGE is built from a Dockerfile as a stack of read-only LAYERS (one per instruction):
     FROM python:3.12-slim   → base layer (minimal OS files + Python)
     COPY requirements.txt   → a layer
     RUN pip install ...     → a layer (cached! unchanged layers are reused across builds)
     COPY . .                → a layer
   • Layers are CACHED and SHARED: rebuilding only re-runs changed layers (and layers below); multiple
     images sharing a base layer store it once → efficient (Module 7-style reuse, on disk).
   • A running CONTAINER adds a thin WRITABLE layer on top (changes there are lost when it's removed —
     containers are DISPOSABLE, Module 18: keep state in DBs/volumes, not the container).
   → The immutable image is the portable artifact; the same image runs in dev/test/prod (lesson 01).
```

### Kubernetes architecture: control plane + worker nodes

```
   CONTROL PLANE (the "brain"):
     • API SERVER: the front door — you submit desired state (YAML) here.
     • etcd: a strongly-consistent, Raft-backed store (Module 19!) holding the cluster's desired + actual state.
     • SCHEDULER: decides WHICH node runs each new pod (based on resources, constraints).
     • CONTROLLER MANAGER: the reconciliation loops that drive actual state → desired state.
   WORKER NODES (run the containers):
     • kubelet: the agent that starts/monitors containers on its node (talks to the container runtime).
     • kube-proxy: sets up networking/load-balancing for services on the node.
   → You declare intent to the API server (stored in etcd via consensus); controllers + scheduler + kubelets
     make it real. Losing a node? The controllers notice (actual ≠ desired) and reschedule its pods elsewhere.
```

### The reconciliation loop (the core idea — declarative, not imperative)

```
   You DECLARE desired state: "run 5 replicas of image X, reachable at service Y."
   Kubernetes runs a LOOP forever:  observe ACTUAL state → compare to DESIRED → take action to close the gap.
   • A pod crashes → actual (4) < desired (5) → start a new one.  • A node dies → reschedule its pods.
   • You change desired to 10 → scale up.  • You update the image → roll out gradually (rolling update).
   → This DECLARATIVE, self-healing reconciliation is Kubernetes's essence — and it's distributed-systems
     consensus (Module 19) applied to running your apps (etcd stores the agreed state).
```

### Core Kubernetes objects

```
   POD: the smallest unit — one (or a few tightly-coupled) containers sharing network/storage. Ephemeral.
   DEPLOYMENT: declares a desired number of identical pod REPLICAS + the update strategy (rolling/canary).
        The controller keeps that many running and handles rollouts/rollbacks.
   SERVICE: a STABLE network endpoint + load balancer for a set of pods (pods come and go with changing
        IPs; the Service gives a fixed name/IP — Module 18's load balancer + statelessness).
   Plus: ConfigMap/Secret (config — Module 20), Volume/PersistentVolume (storage — Module 10),
        Ingress (external HTTP routing — Module 14), HorizontalPodAutoscaler (autoscaling — Module 18).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Build an image (Dockerfile → layered artifact)

```
   Dockerfile → `docker build` → IMAGE (stack of read-only layers) → push to a REGISTRY.
   Best practices: small base image (slim/alpine), order layers so rarely-changing ones (deps) are
   cached above frequently-changing ones (your code) → fast rebuilds; multi-stage builds to keep the
   final image small (build tools stay out of the runtime image).
```

### Step 2 — Run a container (image → isolated process)

```
   `docker run image` → the runtime creates NAMESPACES (isolation) + CGROUPS (limits) around the process
   (Section 3), mounts the image's filesystem, and starts the app. It's a normal OS process (Module 8),
   isolated and resource-limited — not a VM.
   → Set resource limits (cgroups): `--memory=512m --cpus=1` so a container can't hog the host.
```

### Step 3 — Deploy to Kubernetes (declare desired state)

```
   Write a Deployment YAML: image, replicas: 5, resource limits, health checks. `kubectl apply -f deploy.yaml`.
   → API server stores it in etcd (consensus — Module 19); the scheduler places 5 pods across nodes; kubelets
     start the containers; the Deployment controller keeps 5 running. You declared WHAT; k8s did HOW.
```

### Step 4 — Self-healing and scaling (the reconciliation loop in action)

```
   POD CRASHES: controller sees actual (4) < desired (5) → starts a replacement automatically.
   NODE DIES: its pods vanish → controller reschedules them onto healthy nodes → service continues.
   TRAFFIC SPIKE: a HorizontalPodAutoscaler watches CPU/metrics → increases desired replicas → more pods
        (needs STATELESS apps + a Service load balancer — Module 18). Traffic falls → scale back down.
   → All from the observe→compare→act loop (Section 3). No manual intervention.
```

### Step 5 — Rolling updates and rollbacks (zero-downtime deploys — Module 18)

```
   Update the image in the Deployment → k8s does a ROLLING UPDATE: gradually replace old pods with new
   ones (start a new pod, wait for it to be healthy, kill an old one, repeat) → no downtime.
   • CANARY: send a small % of traffic to the new version first, watch metrics, then ramp up (Module 18).
   • ROLLBACK: if the new version is unhealthy (failing health checks), k8s stops and can revert to the
     previous version. → Deploys are frequent, safe, and reversible (Module 18/lesson 01 CI-CD).
```

### Step 6 — Networking, storage, and config (the surrounding pieces)

```
   NETWORKING: each pod gets its own IP; a SERVICE gives a stable endpoint + load-balances across pods
        (Module 14/18); an INGRESS routes external HTTP(S) to services.
   STORAGE: containers are DISPOSABLE (Section 3, Module 18) → persistent data goes in VOLUMES /
        PersistentVolumes (backed by cloud block/file storage — Module 10, lesson 01), NOT the container.
   CONFIG/SECRETS: ConfigMaps (config) and Secrets (credentials) injected as env vars/files — keep
        config out of the image and secrets out of code (Module 20, lesson 01's 12-factor).
   → Stateless pods + external state + config-from-environment = cloud-native (lesson 01).
```

---

# 5. Visual Diagrams

### Containers vs VMs (lesson 01, mechanism)

```
   VMs:                                    CONTAINERS:
   [App][App][App]                         [App][App][App]
   [Guest OS][Guest OS][Guest OS] ← heavy  (share the host kernel via namespaces/cgroups) ← light
   [    HYPERVISOR    ]                     [   container runtime (Docker)   ]
   [   HOST OS + HW   ]                     [        HOST OS + HW            ]
   full OS per VM (GBs, slow boot)          isolated PROCESSES (MBs, ms boot) — Module 8
```

### Image layers (cached, shared)

```
   Dockerfile → layers (bottom = base):
   [ COPY . . ]            ← changes often (rebuilt each code change)
   [ RUN pip install ]     ← cached if requirements.txt unchanged (reused → fast builds)
   [ COPY requirements ]
   [ FROM python:slim ]    ← base, shared across many images (stored once)
   running container adds a thin WRITABLE layer on top (lost on removal — disposable)
```

### Kubernetes reconciliation loop

```
   you: kubectl apply (DESIRED: 5 replicas) → API server → etcd (consensus, Module 19)
   controllers loop:  observe ACTUAL → compare to DESIRED → act
       pod died? actual 4 < desired 5 → start one.  node died? reschedule.  spike? autoscale.
   → self-healing, declarative: you state the goal; k8s continuously makes it true.
```

---

# 6. Examples

**"Works on my machine" solved:** an app packaged as a Docker image (with its exact Python/Node version and libraries) runs identically on a colleague's laptop, CI, and production — because the image *is* the environment (Section 3, lesson 01).

**Self-healing in production:** a pod crashes at 3am; Kubernetes notices actual < desired and restarts it automatically — no page, no human (Step 4). A whole node fails; its pods are rescheduled elsewhere and the Service keeps routing traffic.

**Zero-downtime deploy:** pushing a new version triggers a rolling update — new pods start, pass health checks, and gradually replace old ones with no user-visible downtime; a failing version auto-rolls-back (Step 5, Module 18).

**etcd = consensus in the wild (Module 19):** Kubernetes stores its entire cluster state in **etcd** (Raft-backed, strongly consistent) across 3/5 control-plane nodes — so the cluster has one agreed source of truth even if a control-plane node fails (Section 3).

---

# 7. Programming Connection

### A Dockerfile (layered, cache-friendly — Step 1)
```dockerfile
FROM python:3.12-slim                 # small base layer (shared across images)
WORKDIR /app
COPY requirements.txt .               # copy deps FIRST (rarely changes → cached layer)
RUN pip install -r requirements.txt   # cached unless requirements.txt changes
COPY . .                              # copy code LAST (changes often → only this layer rebuilds)
EXPOSE 8000
CMD ["python", "app.py"]
```
```bash
docker build -t myapp .               # build the layered image
docker run -p 8000:8000 --memory=512m --cpus=1 myapp   # run w/ cgroup limits (Step 2)
```

### A Kubernetes Deployment + Service (declare desired state — Step 3)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: myapp }
spec:
  replicas: 5                         # DESIRED state: keep 5 running (k8s reconciles — Step 4)
  selector: { matchLabels: { app: myapp } }
  template:
    metadata: { labels: { app: myapp } }
    spec:
      containers:
        - name: myapp
          image: myregistry/myapp:1.2.0
          resources: { limits: { memory: "512Mi", cpu: "1" } }   # cgroups (Section 3)
          livenessProbe: { httpGet: { path: /health, port: 8000 } }  # self-healing (Step 4)
---
apiVersion: v1
kind: Service
metadata: { name: myapp }
spec:
  selector: { app: myapp }
  ports: [{ port: 80, targetPort: 8000 }]   # stable endpoint + load-balances across the 5 pods (Module 18)
```
```bash
kubectl apply -f deploy.yaml          # submit desired state → k8s makes it real
kubectl get pods                      # watch 5 pods running; kill one → k8s restarts it (Step 4)
kubectl set image deploy/myapp myapp=myregistry/myapp:1.3.0   # rolling update (Step 5)
```

### Cloud-native app requirements (lesson 01 / Module 18 / Module 20)
```python
import os
# STATELESS: no session in local memory (Module 18) — use a shared cache/DB so any pod serves any request
config = {
    "db_url": os.environ["DATABASE_URL"],   # config from ENV (12-factor, Module 20 — no hardcoded secrets)
    "port": int(os.environ.get("PORT", 8000)),
}
# HEALTH CHECK so k8s can detect and heal (Step 4):
# GET /health → 200 OK  ; graceful shutdown on SIGTERM so k8s can drain/replace the pod cleanly
```

> **Unifying idea:** containers are **OS processes** isolated by namespaces + limited by cgroups (Module 8) — not VMs — packaged as portable **layered images**; Kubernetes **orchestrates** them by continuously reconciling actual state to your **declared desired state** (self-healing, scaling, rolling updates), storing that state in **etcd** (consensus — Module 19). Cloud-native apps must be **stateless + config-from-env + health-checked** (Module 18/20).

---

# 8. Representation

A container's isolation and a k8s deployment's state:
```
   CONTAINER (an OS process, Module 8, wrapped in namespaces + cgroups):
   ┌───────────────────────────────────────────────┐
   │ process (PID 1 in ITS namespace)                │  ← PID namespace: can't see host processes
   │ filesystem = image layers (read-only) + writable │  ← mount namespace: own FS view
   │ own network interface + IP                       │  ← network namespace
   │ CPU ≤ 1 core, memory ≤ 512Mi                     │  ← cgroups: resource limits
   └───────────────────────────────────────────────┘
   shares the HOST KERNEL (no guest OS) → lightweight (lesson 01)

   KUBERNETES DESIRED vs ACTUAL (reconciliation, stored in etcd — Module 19):
   DESIRED: replicas=5, image=myapp:1.2.0
   ACTUAL:  4 pods running (one crashed) → controller acts → starts a 5th → ACTUAL=5 (matches DESIRED)
```

---

# 9. Common Misconceptions

**❌ "Containers are lightweight virtual machines."**
✅ Containers are **isolated OS processes** sharing the host kernel (namespaces + cgroups — Module 8); VMs each run a **full guest OS** on a hypervisor. Containers are far lighter (MBs/ms vs GBs/seconds) — Section 3, lesson 01.

**❌ "Data in a container is persistent."**
✅ Containers are **disposable** — the writable layer is lost on removal/reschedule (Section 3, Module 18). Persist data in **volumes/databases**, not the container.

**❌ "Kubernetes runs my containers directly / it's just a fancy Docker."**
✅ Kubernetes **orchestrates** containers across many machines via a **declarative reconciliation loop** (scheduling, self-healing, scaling, rollouts) — a distributed-systems control plane (etcd/consensus — Module 19), not just a container runtime.

**❌ "You tell Kubernetes the exact steps to run (imperative)."**
✅ You declare the **desired state** (5 replicas, this image); k8s figures out *how* and continuously maintains it (Section 3). Declarative, self-healing — not step-by-step commands.

**❌ "Stateful apps run in Kubernetes the same as stateless ones."**
✅ Stateless apps scale/reschedule freely (Module 18). Stateful ones need special handling (StatefulSets + persistent volumes) because pods are ephemeral and can move — keep state external where possible (Section 6).

**❌ "A bigger image is fine."**
✅ Large images are slow to build/pull/start and waste storage. Use small base images, layer caching, and multi-stage builds to keep images lean (Step 1).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a container, and how does it differ from a VM? (Namespaces/cgroups vs hypervisor — Module 8.)
2. What is a Docker image (and layers)? What's the difference between an image and a container?
3. What is Kubernetes and what problem does it solve?

**Intermediate**
4. How do namespaces and cgroups provide isolation and limits? (Module 8.)
5. What are Pods, Deployments, and Services in Kubernetes?
6. What is the reconciliation loop / desired-state model?

**Advanced**
7. How does Kubernetes self-heal and scale? (Controllers, HPA — Module 18.)
8. How do rolling updates / canary / rollback work? (Module 18.)
9. Why must apps be stateless for easy scaling, and where does state go? (Module 18/Section 6.)
10. What role does etcd play, and why does it need consensus? (Module 19.)

---

# 11. Practice Questions

**Conceptual**
1. Explain why a container is an OS process, not a VM, and why that makes it lightweight.
2. What does "declarative desired state" mean, and how does reconciliation use it?

**Reasoning**
3. A pod's data disappears after it restarts. Why, and how do you persist it? (Module 18/Section 6.)
4. Your app can't scale to more pods without users getting logged out. Diagnose and fix. (Module 18.)

**Design**
5. Sketch a Dockerfile ordered for good layer caching, and explain the order.
6. Write a Deployment with 3 replicas + a health check; how does k8s use the health check?

**Prediction**
7. You kill a running pod in a Deployment of 5. What does Kubernetes do?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw containers-vs-VMs, labeling the hypervisor/guest OS vs the shared kernel/namespaces/cgroups.
2. Order a Dockerfile's instructions for maximum layer-cache reuse, and explain.
3. Describe the reconciliation loop for a Deployment when a node dies.
4. List which of these belong in the container vs external: app code, session data, config, uploaded files.

---

# 13. Programming/DevOps Exercises

**1 — Containerize an app (Dockerfile — Step 1) and run it:**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```
```bash
# docker build -t hello . && docker run -p 5000:5000 --memory=256m hello
```

**2 — Add a health check + graceful shutdown (cloud-native — Step 4/6):**
```python
from flask import Flask
import signal, sys
app = Flask(__name__)
@app.route("/health")
def health(): return {"status": "ok"}, 200        # k8s livenessProbe hits this to self-heal
def shutdown(*_): print("draining..."); sys.exit(0)
signal.signal(signal.SIGTERM, shutdown)            # graceful shutdown so k8s can replace the pod cleanly
@app.route("/")
def home(): return "Hello, cloud!"
```

**3 — A minimal Kubernetes Deployment (Section 7) — apply and observe:**
```bash
# kubectl apply -f deploy.yaml
# kubectl get pods                    # 5 pods
# kubectl delete pod <one-pod>        # k8s starts a replacement (self-healing — Step 4)
# kubectl scale deploy/myapp --replicas=10   # change desired state → k8s scales up
# kubectl rollout undo deploy/myapp   # roll back a bad deploy (Step 5)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Storing state in the container:**
```python
# ❌ saving uploads to the container's local filesystem → lost when the pod restarts/reschedules
save("/app/uploads/" + name)
# ✅ use object storage (S3) or a persistent volume — containers are disposable (Module 18/Section 6)
```

**2 — Stateful app breaking autoscaling:**
```python
# ❌ session in a pod's local memory → scaling to more pods logs users out randomly (Module 18)
# ✅ move sessions to a shared cache/DB (Redis) → any pod serves any request (stateless)
```

**3 — No health check → k8s can't heal:**
```
# ❌ no livenessProbe → a hung pod stays "running" but serves errors; k8s won't restart it
# ✅ add a /health probe so k8s detects and restarts unhealthy pods (Step 4)
```

**4 — Hardcoded secrets in the image:**
```dockerfile
# ❌ ENV API_KEY=sk_live_abc  → the secret is baked into the image (leaks via the registry — Module 20)
# ✅ inject via a Kubernetes Secret / env var at runtime (Section 6, Module 20)
```

---

# 15. Summary

- A **container** packages an app + dependencies into a portable, **layered image**; running it is an **isolated OS process** using **namespaces** (isolate what it *sees*) + **cgroups** (limit what it *uses*) — Module 8 — sharing the host kernel (no guest OS), so it's far lighter than a VM (lesson 01). Containers are **disposable** — persist state externally.
- **Images** are cached, shared layers built from a Dockerfile (order layers for cache reuse); the same image runs identically everywhere (portability, lesson 01).
- **Kubernetes** orchestrates containers via a **declarative reconciliation loop**: you declare **desired state** (replicas, image), and controllers continuously make actual state match — **self-healing**, **autoscaling** (HPA — Module 18), and **rolling updates/rollbacks** (Module 18). Core objects: **Pod, Deployment, Service** (+ ConfigMap/Secret/Volume/Ingress).
- The **control plane** (API server, **etcd** — a Raft-backed consensus store, Module 19, scheduler, controllers) drives **worker nodes** (kubelet, kube-proxy). Losing a pod/node → automatic reschedule.
- **Cloud-native apps** must be **stateless + config-from-environment + health-checked + gracefully shutdown** (Module 18/20, lesson 01's 12-factor) to scale and heal.

---

# 16. Key Takeaways

1. **Containers are OS processes, not mini-VMs** — namespaces + cgroups (Module 8) make them light and portable; the layered image is the "works everywhere" artifact.
2. **Containers are disposable** — keep state in databases/volumes, config in environment/secrets (Module 18/20).
3. **Kubernetes is declarative + self-healing** — you state the desired end state; the reconciliation loop maintains it (distributed-systems control plane; etcd = consensus, Module 19).
4. **Pod / Deployment / Service** are the core abstractions (a group of containers / desired replicas / stable load-balanced endpoint — Module 18).
5. **Cloud-native = stateless + config-from-env + health checks + graceful shutdown** — the properties that let k8s scale, heal, and update your app automatically.

---

# 17. Next Deep-Dive Connection

You can now package apps as containers and orchestrate them with Kubernetes. The final piece is **operating** them in production over time: automating the build→test→deploy pipeline (**CI/CD**), defining infrastructure as versioned code (**IaC**), and running reliably (monitoring, secrets, cloud-native practices).

Next: **[03 - CI/CD, Infrastructure as Code & Cloud-Native Operations](./03%20-%20CICD%20IaC%20and%20Cloud%20Native%20Operations.md)** — the automation and operational practices that ship and run everything you've built — the **final lesson** of the entire deep-dive expansion.

> **Containers + Kubernetes (here) package and orchestrate software; CI/CD + IaC + operations (next) automate shipping and running it reliably.** One lesson from completing the entire 21-module deep-dive expansion — the finish line.

---

## Answers to Section 11
- **Q3:** A container's writable layer is **ephemeral** — lost on restart/reschedule (containers are disposable — Section 3). Persist data in a **volume/PersistentVolume** or external storage (object/DB), not the container filesystem (Module 18/Section 6).
- **Q4:** The app is **stateful** — it keeps sessions in a pod's local memory, so scaling to more pods (or rescheduling) loses them (Module 18). Fix: store sessions in a **shared store (Redis/DB)** so any pod serves any request (stateless).
- **Q5:** Put rarely-changing instructions first: `FROM` → `COPY requirements.txt` → `RUN pip install` → `COPY . .` last. Because layers are cached, changing only your code rebuilds just the final layer, reusing the (expensive) dependency layer (Step 1).
- **Q6:** A Deployment with `replicas: 3` and a `livenessProbe` (e.g., `GET /health`); k8s periodically calls the probe — if a pod fails it, k8s **restarts** that pod (self-healing — Step 4).
- **Q7:** Kubernetes detects actual (4) < desired (5) and **starts a replacement pod** automatically — the reconciliation loop maintaining the desired state (Step 4).
