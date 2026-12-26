# Kubernetes Complete Interview Q&A (100 Questions)

A comprehensive, topic-wise guide covering **100 Kubernetes interview questions** with concise bullet points, YAML manifests, `kubectl` commands, and key insights—tailored for **DevOps, SRE, and Cloud Engineers (3–5 years experience)**.

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── 01-basics-and-architecture.md          (Q01 – Q10)
    ├── 02-pods-and-workloads.md               (Q11 – Q22)
    ├── 03-services-and-networking.md          (Q23 – Q34)
    ├── 04-configuration-and-storage.md        (Q35 – Q44)
    ├── 05-scheduling-and-resource-mgmt.md     (Q45 – Q54)
    ├── 06-scaling-and-availability.md         (Q55 – Q62)
    ├── 07-security.md                         (Q63 – Q70)
    ├── 08-observability.md                    (Q71 – Q75)
    ├── 09-cicd-and-packaging-helm.md          (Q76 – Q80)
    ├── 10-troubleshooting.md                  (Q81 – Q90)
    └── 11-scenario-based-questions.md         (Q91 – Q100)
```

## Table of Contents

| # | Topic | Questions | File |
|---|-------|-----------|------|
| 1 | Basics & Architecture | Q01 – Q10 | [docs/01-basics-and-architecture.md](docs/01_basics_architecture.md) |
| 2 | Pods & Workloads | Q11 – Q22 | [docs/02-pods-and-workloads.md](docs/02_pods_workloads.md) |
| 3 | Services & Networking | Q23 – Q34 | [docs/03-services-and-networking.md](docs/03_services_networking.md) |
| 4 | Configuration & Storage | Q35 – Q44 | [docs/04-configuration-and-storage.md](docs/04_configuration_storage.md) |
| 5 | Scheduling & Resource Management | Q45 – Q54 | [docs/05-scheduling-and-resource-mgmt.md](docs/05_scheduling_resource_management.md) |
| 6 | Scaling & Availability | Q55 – Q62 | [docs/06-scaling-and-availability.md](docs/06_scaling_availability.md) |
| 7 | Security | Q63 – Q70 | [docs/07-security.md](docs/07_security.md) |
| 8 | Observability | Q71 – Q75 | [docs/08-observability.md](docs/08_observability.md) |
| 9 | CI/CD & Packaging (Helm) | Q76 – Q80 | [docs/09-cicd-and-packaging-helm.md](docs/09_ci_cd_packaging_helm.md) |
| 10 | Troubleshooting | Q81 – Q90 | [docs/10-troubleshooting.md](docs/10_troubleshooting.md) |
| 11 | Scenario-Based Questions | Q91 – Q100 | [docs/11-scenario-based-questions.md](docs/11_scenario_based_questions.md) |

## Quick Index by Question

### 1. [Basics & Architecture](docs/01_basics_architecture.md)
- Q01: What is Kubernetes and why is it used?
- Q02: Explain Kubernetes architecture: control plane vs worker nodes.
- Q03: What are the core components of the control plane?
- Q04: What is `kube-apiserver`?
- Q05: What is `etcd` and how does it store data?
- Q06: What is `kube-scheduler` and how does it work?
- Q07: What is `kube-controller-manager`?
- Q08: What is `kubelet`?
- Q09: What is `kube-proxy`?
- Q10: What happens if the control plane node goes down?

### 2. [Pods & Workloads](docs/02_pods_workloads.md)
- Q11: What is a Pod?
- Q12: Can a Pod have multiple containers? When and why?
- Q13: What are init containers?
- Q14: What are sidecar containers?
- Q15: What are ephemeral containers?
- Q16: What is a Deployment?
- Q17: How does ReplicaSet work?
- Q18: Difference between Deployment and StatefulSet?
- Q19: What is a DaemonSet?
- Q20: What is Job vs CronJob?
- Q21: What is a rollout in Deployment?
- Q22: How does rollback work in Deployment?

### 3. [Services & Networking](docs/03_services_networking.md)
- Q23: What is a Kubernetes Service?
- Q24: What are the types of Kubernetes Services?
- Q25: What is ClusterIP?
- Q26: What is NodePort?
- Q27: What is LoadBalancer service?
- Q28: What is a Headless Service?
- Q29: What is Ingress?
- Q30: Difference between Ingress and Service?
- Q31: How does `kube-proxy` work internally?
- Q32: What is CNI?
- Q33: How does DNS work inside Kubernetes?
- Q34: How do Pods communicate across nodes?

### 4. [Configuration & Storage](docs/04_configuration_storage.md)
- Q35: What are ConfigMaps?
- Q36: What are Secrets?
- Q37: Difference between ConfigMap and Secret?
- Q38: How to inject environment variables into Pods?
- Q39: What is Persistent Volume (PV)?
- Q40: What is Persistent Volume Claim (PVC)?
- Q41: Difference between PV and PVC?
- Q42: What is StorageClass?
- Q43: What is dynamic provisioning?
- Q44: How do you mount storage in Pods?

### 5. [Scheduling & Resource Management](docs/05_scheduling_resource_management.md)
- Q45: What are resource requests and limits?
- Q46: What is QoS class in Kubernetes?
- Q47: What are taints and tolerations?
- Q48: What is `nodeSelector`?
- Q49: What is node affinity?
- Q50: What is pod affinity and anti-affinity?
- Q51: How does the scheduler select a node?
- Q52: Why do Pods remain in Pending state?
- Q53: What is Pod Disruption Budget?
- Q54: What is PriorityClass?

### 6. [Scaling & Availability](docs/06_scaling_availability.md)
- Q55: What is HPA?
- Q56: How does HPA work internally?
- Q57: What is VPA?
- Q58: Difference between HPA and VPA?
- Q59: What is Cluster Autoscaler?
- Q60: How do you scale manually?
- Q61: What is a rolling update?
- Q62: What is zero-downtime deployment?

### 7. [Security](docs/07_security.md)
- Q63: What is RBAC?
- Q64: Difference between Role and ClusterRole?
- Q65: What is a Service Account?
- Q66: How do Pods authenticate to the API server?
- Q67: What are Network Policies?
- Q68: How do you secure Secrets?
- Q69: What is Pod Security Policy / Pod Security Standards?
- Q70: How do you secure `etcd`?

### 8. [Observability](docs/08_observability.md)
- Q71: How do you monitor Kubernetes?
- Q72: How do you collect logs?
- Q73: What is `metrics-server`?
- Q74: What monitoring tools have you used — Prometheus, Grafana, others?
- Q75: How do you debug cluster-level issues?

### 9. [CI/CD & Packaging (Helm)](docs/09_ci_cd_packaging_helm.md)
- Q76: What is Helm?
- Q77: What are Helm charts?
- Q78: What is a Helm release?
- Q79: How do you deploy an app using Helm?
- Q80: How do you rollback a Helm release?

### 10. [Troubleshooting](docs/10_troubleshooting.md)
- Q81: Pod in CrashLoopBackOff — step-by-step debug.
- Q82: Pod stuck in Pending — why and how to fix?
- Q83: Service not accessible — debugging steps.
- Q84: Ingress not routing traffic — what to check?
- Q85: Node NotReady — how to diagnose and fix?
- Q86: ImagePullBackOff — causes and fixes.
- Q87: High CPU/memory usage — how to debug?
- Q88: Logs not showing — what to do?
- Q89: Deployment stuck — reasons and fixes.
- Q90: ConfigMap updated but not reflected in pods — why?

### 11. [Scenario-Based Questions](docs/11_scenario_based_questions.md)
- Q91: Your app is not accessible externally — end-to-end debug.
- Q92: Pods are restarting continuously in production — what to check?
- Q93: One node is overloaded — how to redistribute workloads?
- Q94: Deployment failed after rollout — how do you rollback?
- Q95: You updated ConfigMap but app not picking changes — fix?
- Q96: Traffic not reaching Pod via Ingress — possible issues?
- Q97: Cluster running out of memory — what steps?
- Q98: Need to run one Pod per node — how?
- Q99: Need to isolate workloads between teams — how?
- Q100: How to secure communication between services — mTLS and service mesh?