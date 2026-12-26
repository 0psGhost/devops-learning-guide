# 1. Basics & Architecture (Q01 – Q10)

[← Back to README](../README.md)

---

## Q01: What is Kubernetes and why is it used?
- Kubernetes (K8s) is an open-source container orchestration platform originally built by Google.
- It automates deployment, scaling, load balancing, and self-healing of containerised applications.
- Without K8s: you manually restart crashed containers, manage config on each server, scale by hand.
- With K8s: declare what you want (e.g. 3 replicas) — K8s makes it happen and keeps it that way forever.
- Works on any cloud (AWS EKS, GCP GKE, Azure AKS) or on-premises bare metal.
- Key features: automatic bin-packing, horizontal scaling, service discovery, rolling updates, secret management.

### Example — YAML / Commands
```bash
# Deploy nginx with 3 replicas in one command
kubectl create deployment nginx --image=nginx:1.25 --replicas=3

# Expose it so traffic can reach it
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Watch pods start up
kubectl get pods -w
```

> **Key Insight:** K8s doesn't just run containers — it watches them 24/7 and fixes anything that drifts from the desired state. That is self-healing.

---

## Q02: Explain Kubernetes architecture: control plane vs worker nodes.
- Kubernetes has two layers: Control Plane (the brain) and Worker Nodes (the muscle).
- Control Plane decides what should happen. Worker Nodes do the actual container work.
- Control Plane components: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`.
- Worker Node components: `kubelet`, `kube-proxy`, container runtime (`containerd`).
- Every `kubectl` command you run hits the `kube-apiserver` on the control plane first.
- Worker nodes can keep running even if the control plane temporarily goes down.

### Example — YAML / Commands
```bash
# List all nodes and their roles
kubectl get nodes -o wide

# Check control plane component health
kubectl get componentstatuses

# See all system pods (control plane components run here)
kubectl get pods -n kube-system
```

> **Key Insight:** Control plane = brain. Worker nodes = hands. Brain goes down → hands keep working but can't take new instructions.

---

## Q03: What are the core components of the control plane?
- `kube-apiserver`: the single entry point — every `kubectl` command, controller, and `kubelet` talks to it.
- `etcd`: distributed key-value store — holds ALL cluster state (pods, configs, secrets, RBAC rules).
- `kube-scheduler`: watches for new pods with no node assigned, picks the best node for them.
- `kube-controller-manager`: runs all control loops (ReplicaSet, Node, Job, Endpoint controllers).
- `cloud-controller-manager`: optional, integrates with cloud APIs (AWS, GCP, Azure) for LBs and disks.
- All components talk to `etcd` only through the `kube-apiserver` — never directly.

### Example — YAML / Commands
```bash
# Check control plane pods
kubectl get pods -n kube-system | grep -E 'api|etcd|scheduler|controller'

# Describe API server pod
kubectl describe pod kube-apiserver-<node> -n kube-system

# Check scheduler logs
kubectl logs -n kube-system kube-scheduler-<node> --tail=50
```

> **Key Insight:** Lose `kube-apiserver` → `kubectl` stops. Lose `etcd` without backup → lose ALL cluster state permanently. Protect both.

---

## Q04: What is `kube-apiserver`?
- `kube-apiserver` is the ONLY entry point to the cluster — everything goes through it.
- Exposes the Kubernetes REST API over HTTPS.
- Three gates every request passes: Authentication (who are you?), Authorization (RBAC check), Admission (policy check).
- After passing all gates, the request is written to `etcd` (the cluster's database).
- It is stateless — all state lives in `etcd`, so you can run multiple API server replicas for HA.
- Supports watch API — controllers and `kubectl` can subscribe to changes and get notified instantly.

### Example — YAML / Commands
```bash
# Every kubectl command is just an HTTP call to the API server
kubectl get pods
# GET https://<api-server>/api/v1/namespaces/default/pods

# Talk to API server directly with raw HTTP
kubectl get --raw /api/v1/namespaces

# List all available API resources
kubectl api-resources
kubectl api-versions
```

> **Key Insight:** Protect the API server: private endpoint, IP allowlist, audit logging, disable anonymous auth. It is the crown jewel.

---

## Q05: What is `etcd` and how does it store data?
- `etcd` is a distributed, consistent key-value store — it is the single source of truth for the cluster.
- Stores everything: pod specs, deployments, secrets, ConfigMaps, RBAC rules, service info.
- Uses Raft consensus algorithm — requires majority quorum for any write (3 nodes = tolerates 1 failure).
- Data is stored under `/registry/*` key prefix — e.g. `/registry/pods/default/my-pod`.
- Can get corrupted if disk is full, power loss during write, or storage quota exceeded (default 2 GB).
- ALWAYS take regular backups and TEST your restore — an untested backup is not a backup.

### Example — YAML / Commands
```bash
# Backup etcd snapshot
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/ca.crt \
  --cert=/etc/etcd/server.crt \
  --key=/etc/etcd/server.key

# Verify backup integrity
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-$(date +%F).db

# Check etcd cluster health
ETCDCTL_API=3 etcdctl endpoint health
```

> **Key Insight:** Lose `etcd` without a backup = cluster state is gone forever. Back up `etcd` daily and test restores monthly. Non-negotiable.

---

## Q06: What is `kube-scheduler` and how does it work?
- `kube-scheduler` watches for newly created pods that have no node assigned yet.
- Runs two phases for every unscheduled pod: **Filtering** then **Scoring**.
- Filtering: eliminates nodes that fail hard constraints — not enough CPU/memory, wrong taints, wrong affinity.
- Scoring: ranks remaining nodes by priority functions — least requested resources, image locality, spreading.
- Selects the highest scoring node and writes `nodeName` into the pod spec via `kube-apiserver`.
- `kubelet` on that node picks up the pod and starts the containers.

### Example — YAML / Commands
```bash
# See why a pod is not scheduled
kubectl describe pod <pending-pod> | grep -A10 Events

# View scheduler logs
kubectl logs -n kube-system kube-scheduler-<node>
```

```yaml
# Force a pod to a specific node (bypass scheduler - use only for debugging)
spec:
  nodeName: worker-node-1
```

> **Key Insight:** Scheduler only places new pods. It never moves running pods. Use `drain` + `uncordon` to force rescheduling if needed.

---

## Q07: What is `kube-controller-manager`?
- Runs multiple controller loops in a single process — each controller watches one resource type.
- All controllers follow the same reconcile loop: observe current state → compare to desired → act to fix diff.
- ReplicaSet Controller: ensures correct pod replica count at all times.
- Node Controller: monitors node heartbeats, marks `NotReady` after timeout, evicts pods.
- Job Controller: creates pods for Jobs and tracks successful completions.
- Endpoint Controller: keeps the Endpoints object updated as pods start and stop.
- Deployment Controller: manages ReplicaSets, handles rolling updates and revision history.

### Example — YAML / Commands
```bash
# See controller manager running in kube-system
kubectl get pods -n kube-system | grep controller-manager

# Check controller manager logs
kubectl logs -n kube-system kube-controller-manager-<node> --tail=50

# Watch ReplicaSet react to a deleted pod
kubectl delete pod <pod-name>
kubectl get pods -w # watch new pod appear immediately
```

> **Key Insight:** Every controller is a forever-running reconcile loop. This is what makes Kubernetes self-healing without any human help.

---

## Q08: What is `kubelet`?
- `kubelet` is the node agent — runs on EVERY worker node as a system service.
- Watches `kube-apiserver` for pods assigned to its node.
- Calls the container runtime (`containerd`) to start, stop, and manage containers.
- Runs liveness probes (restart on failure) and readiness probes (remove from service on failure).
- Reports node capacity, node status, and pod status back to the control plane every few seconds.
- If `kubelet` dies, the node goes `NotReady` and the Node Controller eventually evicts pods to healthy nodes.

### Example — YAML / Commands
```bash
# Check kubelet service status on a node
systemctl status kubelet

# Follow kubelet logs live
journalctl -u kubelet -f

# Get last 100 kubelet log lines
journalctl -u kubelet -n 100 --no-pager

# Check kubelet config
cat /var/lib/kubelet/config.yaml
```

> **Key Insight:** `kubelet` is the bridge between the cluster brain and the containers on the node. If `kubelet` dies, the node goes dark.

---

## Q09: What is `kube-proxy`?
- `kube-proxy` runs on every node as a DaemonSet — it makes Services work at the network level.
- Watches `kube-apiserver` for Service and Endpoint changes, then updates kernel rules.
- `iptables` mode (default): creates `PREROUTING`/`OUTPUT` iptables rules that DNAT ClusterIP to a pod IP.
- `IPVS` mode: uses Linux Virtual Server — O(1) lookup, more LB algorithms, better above 1000 services.
- `kube-proxy` handles IP routing only. DNS resolution is handled by CoreDNS — a separate component.
- If `kube-proxy` crashes, new services stop routing but existing open connections often continue.

### Example — YAML / Commands
```bash
# Verify kube-proxy is running
kubectl get pods -n kube-system | grep kube-proxy

# Check current kube-proxy mode
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode

# View iptables rules for a service (on node)
iptables -t nat -L KUBE-SERVICES -n

# View IPVS rules (if IPVS mode enabled)
ipvsadm -Ln
```

> **Key Insight:** `kube-proxy` handles IP routing for Services. Network issues with Services? Always check `kube-proxy` is healthy first.

---

## Q10: What happens if the control plane node goes down?
- Running workloads (pods) continue working — `kubelet` and `kube-proxy` on each worker keep running.
- `kubectl` stops working immediately — no API server to receive commands.
- No new pods can be scheduled — scheduler is gone.
- Self-healing stops — controllers cannot replace crashed pods.
- Service endpoint updates stop — new pods not added to load balancing.
- Solution: run 3 control plane nodes in HA mode so one failure has zero impact.

### Example — YAML / Commands
```bash
# In EKS/GKE: control plane is managed HA — focus on worker node HA instead

# For kubeadm HA: join a second control plane node
kubeadm join <vip>:6443 --token <tok> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane

# Check etcd cluster members
ETCDCTL_API=3 etcdctl member list

# Check all control plane nodes
kubectl get nodes | grep master
```

> **Key Insight:** In production: always run 3 control plane nodes. In EKS/GKE, the cloud manages HA for you automatically.