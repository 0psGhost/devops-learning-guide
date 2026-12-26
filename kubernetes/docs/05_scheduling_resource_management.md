# 5. Scheduling & Resource Management (Q45 – Q54)

[← Back to README](../README.md)

---

## Q45: What are resource requests and limits?
- **Request**: minimum resources guaranteed to the container. Scheduler uses this to pick a node.
- **Limit**: maximum resources the container can use. Enforced at runtime by the Linux kernel.
- **CPU limit**: container is CPU-throttled (slowed down) if it exceeds the limit. NOT killed.
- **Memory limit**: container is `OOMKilled` (killed immediately) if it exceeds the limit.
- Without requests: scheduler cannot make good decisions — pods land on overloaded nodes.
- Without limits: one runaway pod can starve all other pods on the same node.

### Example — YAML / Commands
```yaml
containers:
  - name: app
    resources:
      requests:
        cpu: 250m      # 0.25 core guaranteed
        memory: 256Mi  # 256MB guaranteed
      limits:
        cpu: 500m      # throttled above 0.5 core
        memory: 512Mi  # OOMKilled above 512MB
```
```bash
# Check actual resource usage
kubectl top pod my-pod
kubectl top node

# See allocated resources on a node
kubectl describe node <node> | grep -A10 'Allocated resources'
```

> **Key Insight:** Always set both requests and limits. Pods without limits are time bombs. Use VPA recommendations to rightsize them.

---

## Q46: What is QoS class in Kubernetes?
- K8s assigns a QoS (Quality of Service) class to every pod based on resource configuration.
- **Guaranteed**: ALL containers have `requests == limits` for both CPU and memory. Highest priority. Last to be evicted.
- **Burstable**: at least one container has requests set but not equal to limits. Medium priority.
- **BestEffort**: NO containers have requests or limits set. Lowest priority. First to be evicted under pressure.
- When a node runs out of memory, K8s evicts BestEffort pods first, then Burstable, then Guaranteed last.
- Check QoS class: `kubectl get pod <n> -o jsonpath='{.status.qosClass}'`

### Example — YAML / Commands
```yaml
# Guaranteed QoS: requests == limits
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 500m      # same as request
    memory: 512Mi  # same as request
```
```bash
# Check QoS class of a pod
kubectl get pod my-pod -o jsonpath='{.status.qosClass}'

# Find all BestEffort pods (high eviction risk)
kubectl get pods -A -o json | \
  jq '.items[] | select(.status.qosClass=="BestEffort") | .metadata.name'
```

> **Key Insight:** For critical production pods: set `requests == limits` to get Guaranteed QoS. They survive memory pressure events.

---

## Q47: What are taints and tolerations?
- **Taint**: applied to a node — repels pods that don't explicitly tolerate it.
- **Toleration**: applied to a pod — allows it to be scheduled on a tainted node.
- Three taint effects: `NoSchedule` (no new pods), `PreferNoSchedule` (try not to), `NoExecute` (evict existing pods).
- Use taints to dedicate nodes: GPU nodes for ML, spot instances for batch, system nodes for infra pods.
- Adding `NoExecute` taint to a node evicts all existing pods that don't tolerate it.
- Control plane nodes have a taint by default — that's why your app pods don't land there.

### Example — YAML / Commands
```bash
# Taint a node for GPU workloads only
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule

# Remove a taint (add - at end)
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule-

# View taints on all nodes
kubectl describe nodes | grep -A2 Taints
```
```yaml
# Pod with matching toleration
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: gpu
      effect: NoSchedule
```

> **Key Insight:** Taint + toleration + `nodeAffinity` together = fine-grained node targeting. Use all three for dedicated GPU/batch nodes.

---

## Q48: What is `nodeSelector`?
- `nodeSelector` is the simplest node targeting method — schedules pods only on nodes with matching labels.
- The pod will only be scheduled on nodes that have ALL the labels specified in `nodeSelector`.
- It is a hard constraint — if no matching node exists, the pod stays `Pending` forever.
- Use case: target SSD nodes for database pods, specific AZ for data locality.
- Limitation: only supports exact label match — use `nodeAffinity` for more complex expressions.
- Label your nodes descriptively: `disktype=ssd`, `zone=us-east-1a`, `instance-type=memory-optimised`.

### Example — YAML / Commands
```bash
# Label a node
kubectl label nodes node-1 disktype=ssd
kubectl label nodes node-1 zone=us-east-1a

# List node labels
kubectl get nodes --show-labels
```
```yaml
# Use nodeSelector in pod spec
spec:
  nodeSelector:
    disktype: ssd
    zone: us-east-1a
# If no node matches, pod stays Pending:
# 0/3 nodes available: 3 node(s) didn't match node selector
```

> **Key Insight:** `nodeSelector` is a hard constraint. If label changes on all nodes, all pods using that selector go Pending. Use carefully.

---

## Q49: What is node affinity?
- Node affinity is the more expressive version of `nodeSelector` — supports operators and soft preferences.
- `requiredDuringSchedulingIgnoredDuringExecution`: HARD rule — pod won't schedule if not met.
- `preferredDuringSchedulingIgnoredDuringExecution`: SOFT rule — tries to satisfy but schedules anyway.
- Supports operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt` (greater than), `Lt` (less than).
- `IgnoredDuringExecution` means: if a node label changes after the pod is running, the pod is NOT evicted.
- Combine required + preferred: hard constraint on region, soft preference for AZ.

### Example — YAML / Commands
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values:
                - us-east-1a
                - us-east-1b
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
            - key: disktype
              operator: In
              values: [ssd]
```

> **Key Insight:** Use `required` for hard zone constraints, `preferred` for soft disk preferences. Combine both for production placement control.

---

## Q50: What is pod affinity and anti-affinity?
- **Pod affinity**: schedule a pod ON nodes where specific other pods are running (co-location).
- **Pod anti-affinity**: schedule a pod AWAY FROM nodes where specific pods are running (spreading).
- `topologyKey` defines the scope: `kubernetes.io/hostname` (per node) or `topology.kubernetes.io/zone` (per AZ).
- Use anti-affinity to spread replicas across nodes/AZs — prevents all replicas dying on one node failure.
- `required` anti-affinity: pod will not schedule if a matching pod is on the node — hard guarantee.
- `preferred` anti-affinity: tries to spread but schedules anyway if no other option.

### Example — YAML / Commands
```yaml
# Anti-affinity: spread replicas across different nodes
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: my-app
        topologyKey: kubernetes.io/hostname
    # Preferred anti-affinity: spread across AZs (soft)
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: my-app
          topologyKey: topology.kubernetes.io/zone
```

> **Key Insight:** Always add pod anti-affinity to production Deployments. Without it, all 3 replicas can land on one node and die together.

---

## Q51: How does the scheduler select a node?
- **Step 1 — Filtering**: eliminate nodes that fail hard constraints. Results in a list of feasible nodes.
- Filters include: resource fit (CPU/memory), taint tolerations, node affinity, hostPort conflicts, volume topology.
- **Step 2 — Scoring**: rank feasible nodes using priority functions. Each function returns a score 0–100.
- Scoring functions: `LeastAllocated` (prefer nodes with most free resources), `ImageLocality`, `NodeAffinity` weight.
- **Step 3 — Binding**: scheduler writes the selected `nodeName` to the pod spec via `kube-apiserver`.
- `kubelet` on the winning node picks up the pod and starts the containers.

### Example — YAML / Commands
```bash
# Why did the scheduler pick this node?
kubectl get events --field-selector reason=Scheduled | grep my-pod

# See scheduling failures
kubectl describe pod <pending-pod> | grep -A20 Events

# Check scheduler logs for decisions
kubectl logs -n kube-system kube-scheduler-<node> | grep my-pod

# Temporarily prevent scheduling on a node (cordon)
kubectl cordon node-2

# Allow scheduling again
kubectl uncordon node-2
```

> **Key Insight:** The scheduler only makes decisions once per pod. After placement, it never moves running pods unless evicted or drained.

---

## Q52: Why do Pods remain in Pending state?
- Insufficient CPU or memory: no node has enough resources for the pod's requests.
- Taint without matching toleration: all nodes are tainted and the pod has no matching toleration.
- Node selector or affinity mismatch: pod requires labels no current node has.
- PVC not bound: pod requires storage that hasn't been provisioned yet.
- All nodes are `NotReady`: cluster-wide problem — check node status.
- ResourceQuota exceeded: namespace quota full — pod would exceed namespace limit.
- PodSecurity Admission blocking: pod spec violates the namespace security policy.

### Example — YAML / Commands
```bash
# FIRST: read the scheduling failure reason
kubectl describe pod <pending-pod>
# Scroll to Events section — it says exactly why

# Check node capacity
kubectl describe nodes | grep -A6 'Allocated resources'

# Check namespace quota
kubectl describe quota -n my-namespace

# Check if nodes have taints
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# Check PVC status
kubectl get pvc -n my-namespace
```

> **Key Insight:** `kubectl describe pod <pending-pod>` Events section always tells you WHY. Read it first before guessing.

---

## Q53: What is Pod Disruption Budget?
- PDB sets the minimum number of pods that must be available during voluntary disruptions.
- Voluntary disruptions: node drain, cluster upgrade, rolling update, manual pod deletion.
- `minAvailable`: at least N pods must remain running. Can be an absolute number or percentage.
- `maxUnavailable`: at most N pods can be simultaneously down. Also absolute or percentage.
- Cluster operations (drain/upgrade) wait for PDB constraints before evicting pods.
- PDB protects against accidental complete outage during maintenance. Essential for stateful apps.

### Example — YAML / Commands
```yaml
# PDB: always keep at least 2 pods running
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app
---
# Or using maxUnavailable
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb-alt
  namespace: production
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```
```bash
# Check PDB status
kubectl get pdb -n production
kubectl describe pdb my-app-pdb
```

> **Key Insight:** Always create PDBs for production Deployments. Without them, a node drain can take all replicas offline simultaneously.

---

## Q54: What is PriorityClass?
- PriorityClass assigns an integer priority to pods — higher value = higher scheduling priority.
- When cluster is under resource pressure, higher-priority pods preempt (evict) lower-priority ones.
- Built-in system classes: `system-cluster-critical` (`2000000000`), `system-node-critical` (`2000001000`).
- Custom classes: define your own tiers — critical (`1000000`), high (`100000`), default (`0`).
- Preemption: scheduler evicts lower-priority pods to make room for high-priority ones.
- Use carefully — high priority classes can cause churn by continuously evicting other workloads.

### Example — YAML / Commands
```yaml
# Create a PriorityClass
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: critical-apps
value: 1000000
globalDefault: false
description: 'For critical production services'
---
# Use in pod spec
spec:
  priorityClassName: critical-apps
```
```bash
# List all priority classes
kubectl get priorityclass

# Check pod priority
kubectl get pod my-pod -o jsonpath='{.spec.priority}'
```

> **Key Insight:** Assign high priority only to truly critical services. Over-using priority classes causes eviction storms in clusters.