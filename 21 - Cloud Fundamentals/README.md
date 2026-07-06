# Cloud Fundamentals (Module 21) — The Final Module

Running software at scale — where everything you've built becomes real, deployed, operated infrastructure. **The capstone of the entire roadmap.**

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Cloud Fundamentals](./01%20-%20Cloud%20Fundamentals.md) | Service models (IaaS/PaaS/SaaS), regions & availability zones, compute (VMs/containers/serverless), VMs vs containers (OS namespaces/cgroups), storage types, Kubernetes, autoscaling, managed services, CI/CD, Infrastructure as Code, and IAM |
| 02 | [Containers & Kubernetes in Depth](./02%20-%20Containers%20and%20Kubernetes%20in%20Depth.md) | How containers work (namespaces + cgroups = OS processes), image layers, the Kubernetes control plane (API/etcd/scheduler/controllers), the reconciliation loop, Pods/Deployments/Services, self-healing & rolling updates |
| 03 | [CI/CD, IaC & Cloud-Native Operations](./03%20-%20CICD%20IaC%20and%20Cloud%20Native%20Operations.md) | The CI/CD pipeline (build→test→deploy), deployment strategies, Infrastructure as Code (declarative/versioned), observability (logs/metrics/traces), SLIs/SLOs/error budgets, and cloud-native operational practices |
| 04 | 🛠️ [Project — Containerize + Deploy (Docker, k8s, CI/CD, IaC)](./04%20-%20Project%20-%20Containerize%20and%20Deploy.md) | **Build it (the roadmap capstone):** a cloud-native app + Dockerfile + Kubernetes manifests (Deployment/Service/HPA) + a CI/CD pipeline + Terraform IaC — ship and operate everything you've built |

## Where this sits in the roadmap

```
   Security (done)
   →  MODULE 21: Cloud Fundamentals   ← you are here (COMPLETES the roadmap 🎉)
```

> **The one idea to carry forward:** *The cloud is where every layer you learned runs in production.* Containers are OS processes (Module 8), not mini-VMs; cloud-native apps are stateless + disposable + config-from-env + observable (Modules 18–19); automate everything (CI/CD, IaC) and secure everything (IAM, Module 20).

---

## 🎉 Roadmap Complete

Finishing this module completes the full journey: **transistors → gates → CPU → memory → OS → processes → files → compilers → interpreters → languages → networking → databases → algorithms → data structures → system design → distributed systems → security → cloud.** See [ROADMAP.md](../ROADMAP.md) for the whole map and suggested next steps.
