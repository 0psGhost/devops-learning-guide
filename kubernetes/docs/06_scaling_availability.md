# 6. Scaling & Availability (Q55 – Q62)

[← Back to README](../README.md)

---

## Q55: What is HPA?
- HPA (Horizontal Pod Autoscaler) automatically scales the number of pod replicas based on metrics.
- Supported metrics: CPU utilisation, memory utilisation, custom metrics (via Prometheus Adapter), external metrics.
- Requires `metrics-server` installed for default CPU/memory metrics. No `metrics-server` = HPA won't work.
- Pods MUST have resource requests set — HPA calculates utilisation as actual/request percentage.
- Scale-up is fast (default 15s sync). Scale-down is slow (5 minute stabilisation) to prevent flapping.
- `minReplicas` and `maxReplicas` bound the scaling range — HPA never goes outside these limits.

### Example — YAML / Commands
```bash
# Quick HPA via CLI
kubectl autoscale deployment my-app \
  --cpu-percent=70 --min=2 --max=20

kubectl get hpa --watch
```
```yaml
# Or via YAML
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

> **Key Insight:** HPA without resource requests is broken — it cannot calculate utilisation %. Always set requests before enabling HPA.

---

## Q56: How does HPA work internally?
- HPA controller runs a sync loop every 15 seconds (configurable with `--horizontal-pod-autoscaler-sync-period`).
- Fetches current metrics from Metrics API (`metrics-server`) or Custom Metrics API (Prometheus Adapter).
- Calculates desired replicas: `ceil(currentReplicas * currentMetric / targetMetric)`.
- Example: 4 replicas at 90% CPU, target 70%: `ceil(4 * 90 / 70) = ceil(5.14) = 6` replicas.
- Scale-up: applies immediately (with `maxReplicas` cap).
- Scale-down: applies after stabilisation window (default 5 min) to prevent constant up-down flapping.

### Example — YAML / Commands
```bash
# Watch HPA make decisions in real time
kubectl get hpa my-app-hpa -w

# See current HPA metrics and targets
kubectl describe hpa my-app-hpa

# HPA logs (check if metrics are being fetched)
kubectl logs -n kube-system deploy/metrics-server

# Load test to trigger HPA scale-up
kubectl run load-gen --image=busybox --rm -it \
  -- /bin/sh -c 'while true; do wget -q -O- http://my-app; done'

# Metrics server must be installed
kubectl top pods
```

> **Key Insight:** HPA needs both `metrics-server` and resource requests. Missing either one and HPA shows `Unknown` in `kubectl get hpa`.

---

## Q57: What is VPA?
- VPA (Vertical Pod Autoscaler) automatically adjusts CPU/memory requests and limits based on actual usage.
- Analyses historical and real-time usage, recommends or applies better resource values.
- Three modes: `Off` (recommend only, no changes), `Initial` (set on pod creation only), `Auto` (recreate pods).
- In `Auto` mode, VPA kills pods and recreates them with new resource values — brief disruption.
- Best used for: right-sizing resources when you don't know correct values, batch workloads.
- Do NOT use HPA and VPA (CPU/memory) together on the same Deployment — they conflict with each other.

### Example — YAML / Commands
```bash
# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
./autoscaler/vertical-pod-autoscaler/hack/vpa-up.sh

# Read recommendations
kubectl describe vpa my-app-vpa
```
```yaml
# VPA in recommendation mode (safe start)
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: 'Off' # recommend only
```

> **Key Insight:** Start VPA in `Off` mode for 1–2 weeks, read recommendations, then set those as static requests. Use VPA data, not guesses.

---

## Q58: Difference between HPA and VPA?
- **HPA**: scales OUT — adds more pod replicas. Better for stateless apps with variable traffic.
- **VPA**: scales UP — gives each pod more CPU/memory. Better for right-sizing resource requests.
- HPA reacts fast to traffic spikes. VPA reacts slowly based on historical usage patterns.
- HPA needs `metrics-server` and resource requests. VPA needs VPA addon installed.
- Using both together on CPU/memory = conflict. HPA changes replica count, VPA changes per-pod resources.
- Safe combination: HPA on CPU (scale out), VPA on memory only (no CPU, just memory right-sizing).

### Example — YAML / Commands
```bash
# HPA: scales replicas
kubectl get hpa
# Shows: REPLICAS column changes

# VPA: shows recommended resources
kubectl describe vpa my-app-vpa
# Shows: Lower Bound, Target, Upper Bound, Uncapped Target

kubectl get hpa,vpa -n production
```
```yaml
# Safe combo: HPA for CPU, VPA for memory only
resourcePolicy:
  containerPolicies:
    - containerName: app
      controlledResources: ['memory'] # VPA manages memory only
```

> **Key Insight:** HPA = horizontal (more pods). VPA = vertical (bigger pods). They serve different purposes. Combine carefully.

---

## Q59: What is Cluster Autoscaler?
- Cluster Autoscaler (CA) automatically adds or removes nodes based on pod demand.
- **Scale UP**: triggered when pods are `Pending` because no node has enough resources for them.
- **Scale DOWN**: triggered when a node has been underutilised for 10+ minutes and all its pods can fit elsewhere.
- Works with cloud provider node groups: AWS Auto Scaling Groups, GCP Managed Instance Groups, Azure VMSS.
- CA respects PodDisruptionBudgets during scale-down — won't evict pods if PDB is violated.
- CA + HPA = fully elastic cluster: HPA scales pods, CA scales nodes. The optimal production setup.

### Example — YAML / Commands
```bash
# Install Cluster Autoscaler on EKS (via Helm)
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --set autoDiscovery.clusterName=my-cluster \
  --set awsRegion=us-east-1 \
  -n kube-system

# Check CA decisions in logs
kubectl logs -n kube-system \
  deploy/cluster-autoscaler | grep -E 'scale|node'

# Annotate node group for CA discovery (AWS)
# Tag the ASG with:
# k8s.io/cluster-autoscaler/enabled: 'true'
# k8s.io/cluster-autoscaler/<cluster-name>: owned
```

> **Key Insight:** CA scale-up is fast (1–2 min for new node). Scale-down takes 10+ min to avoid flapping. Size your min replicas accordingly.

---

## Q60: How do you scale manually?
- `kubectl scale`: directly sets replica count on a Deployment, ReplicaSet, or StatefulSet.
- `kubectl edit`: opens the resource in your editor — change replicas and save.
- `kubectl patch`: programmatic way to change a specific field — useful in scripts and CI/CD.
- If HPA is enabled, manual scaling is overridden by HPA on the next sync cycle (15s).
- To manual scale with HPA: update HPA `minReplicas` instead, or delete the HPA first.
- For node scaling: `aws eks update-nodegroup-config` or `kubectl-node-management` tool.

### Example — YAML / Commands
```bash
# Scale Deployment to 5 replicas
kubectl scale deployment my-app --replicas=5

# Scale StatefulSet
kubectl scale statefulset my-db --replicas=3

# Edit directly
kubectl edit deployment my-app
# Change spec.replicas and save

# Patch (good for scripts)
kubectl patch deployment my-app \
  -p '{"spec":{"replicas":5}}'

# Scale EKS node group
aws eks update-nodegroup-config \
  --cluster-name my-cluster \
  --nodegroup-name workers \
  --scaling-config desiredSize=6
```

> **Key Insight:** If HPA is enabled, manual `kubectl scale` is temporary — HPA will override it in 15 seconds. Update HPA min instead.

---

## Q61: What is a rolling update?
- Rolling update replaces old pods with new ones gradually — traffic is never completely interrupted.
- Old pods keep receiving traffic until new pods pass their readiness probe and are marked Ready.
- `maxSurge`: how many extra pods can exist ABOVE the desired replica count during update.
- `maxUnavailable`: how many pods can be BELOW the desired count during update.
- For zero downtime: `maxSurge: 1`, `maxUnavailable: 0` — always at least desired number of ready pods.
- If new pods fail readiness checks, the rollout stalls — old pods keep running, new version doesn't propagate.

### Example — YAML / Commands
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # allow 1 extra pod above desired
      maxUnavailable: 0  # never reduce below desired
  template:
    spec:
      containers:
        - name: app
          image: my-app:v3
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
```
```bash
# Trigger the rolling update
kubectl set image deployment/my-app app=my-app:v3
kubectl rollout status deployment/my-app
```

> **Key Insight:** A stalled rollout is a safety net — bad version can't progress. Fix the issue and the rollout automatically resumes.

---

## Q62: What is zero-downtime deployment?
- Zero-downtime means users experience no errors or interruptions during a deployment update.
- Requires: `maxUnavailable: 0` so pods are never terminated before replacements are ready.
- Requires: `readinessProbe` so K8s knows when a new pod is actually ready to serve traffic.
- Requires: `preStop` lifecycle hook with a sleep — lets in-flight requests complete before pod is killed.
- Requires: `terminationGracePeriodSeconds` long enough for the app to finish its shutdown gracefully.
- Requires: `PodDisruptionBudget` to prevent maintenance operations from breaking availability.

### Example — YAML / Commands
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: app
          image: my-app:v3
          lifecycle:
            preStop:
              exec:
                command: ['/bin/sh', '-c', 'sleep 5']
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            failureThreshold: 3
```

> **Key Insight:** Zero-downtime = `maxUnavailable: 0` + `readinessProbe` + `preStop` hook. All three together. Missing one and you'll get 502s.