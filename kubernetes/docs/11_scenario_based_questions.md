# 11. Scenario-Based Questions (Q91 – Q100)

[← Back to README](../README.md)

---

## Q91: Your app is not accessible externally — end-to-end debug.
- Step 1: check pods — `kubectl get pods`. All Running and Ready? Readiness probe passing?
- Step 2: check Service — `kubectl get svc`. Correct type? `EXTERNAL-IP` assigned? Endpoints populated?
- Step 3: check Ingress — `kubectl describe ingress`. Correct host and path? Backend Service correct?
- Step 4: check DNS — does the domain resolve to the Ingress Controller external IP? (`nslookup app.example.com`).
- Step 5: check Ingress Controller logs — looking for upstream errors (`502`, connection refused).
- Step 6: check cloud firewall/security groups — is port 443/80 open to the internet?

### Example — YAML / Commands
```bash
# Layer-by-layer debug
kubectl get pods -n production               # pods healthy?
kubectl get svc -n production                # service exists?
kubectl get endpoints my-svc -n production   # endpoints populated?
kubectl get ingress -n production            # ingress exists?
kubectl describe ingress my-ingress          # any errors?
nslookup app.example.com                     # resolves to Ingress LB IP?

kubectl logs -n ingress-nginx \
  deploy/ingress-nginx-controller | grep -E '502|504|refused'

# Test directly via ClusterIP (bypass ingress)
kubectl run test --image=curlimages/curl --rm -it \
  -- curl http://my-svc.production:80
```

> **Key Insight:** Work layer by layer: pod → service → endpoints → ingress → DNS → firewall. Most issues are at endpoints or DNS.

---

## Q92: Pods are restarting continuously in production — what to check?
- Step 1: `kubectl get pods` — check restart count column. How many restarts and how often?
- Step 2: `kubectl describe pod` — check `Last State.terminated.reason`. `OOMKilled` = memory issue. `Error` = app crash.
- Step 3: `kubectl logs <pod> --previous` — read what the app said before it died.
- Step 4: if `OOMKilled` — increase memory limit or find the memory leak. Check pod memory trends in Prometheus.
- Step 5: if app crash — check external dependencies. Is the DB down? Is the upstream API returning errors?
- Step 6: check liveness probe — too aggressive settings kill the pod before it's warm. Increase `initialDelaySeconds`.

### Example — YAML / Commands
```bash
# Full restart investigation
kubectl get pods -n prod # RESTARTS column high = recurring crash
kubectl describe pod my-pod -n prod
# Last State: Terminated | Reason: OOMKilled or Error
# Exit Code: 137=OOM, 1=crash, 0=clean exit

kubectl logs my-pod --previous -n prod

# Check memory over time (Prometheus)
# container_memory_working_set_bytes{pod='my-pod'}

# Temporarily increase limits
kubectl set resources deployment/my-app \
  --limits=memory=1Gi
```

> **Key Insight:** `OOMKilled` = raise the limit. App crash = read previous logs. Always fix root cause, not just raise limits blindly.

---

## Q93: One node is overloaded — how to redistribute workloads?
- Step 1: `kubectl top nodes` — confirm which node is overloaded (CPU or memory).
- Step 2: `kubectl top pods --field-selector spec.nodeName=<node>` — find the heavy pods on that node.
- Step 3: `kubectl drain <node> --ignore-daemonsets` — safely evict all pods to other nodes.
- Step 4: K8s reschedules evicted pods on healthy nodes with capacity.
- Step 5: root cause analysis — why did pods pile up? Missing pod anti-affinity? No resource limits?
- Step 6: add pod anti-affinity to spread replicas across nodes. Enable Cluster Autoscaler for auto-rebalancing.

### Example — YAML / Commands
```bash
# Identify overloaded node
kubectl top nodes

# Find heavy pods on that node
kubectl top pods -A --sort-by=cpu | grep <node-name>

# Drain the node (safe eviction)
kubectl drain <overloaded-node> \
  --ignore-daemonsets \
  --delete-emptydir-data

# Pods reschedule automatically
kubectl get pods -A -o wide | grep -v <node-name>

# After fixing root cause, uncordon the node
kubectl uncordon <overloaded-node>

# Add anti-affinity to prevent future pileup:
# topologyKey: kubernetes.io/hostname
```

> **Key Insight:** Drain redistributes workloads safely. Then add anti-affinity to prevent future pile-ups on a single node.

---

## Q94: Deployment failed after rollout — how do you rollback?
- Step 1: confirm the rollout is failing — `kubectl rollout status deployment/my-app` shows error or stall.
- Step 2: check what went wrong — `kubectl describe pod <new-pod>` and `kubectl logs <new-pod> --previous`.
- Step 3: rollback immediately — `kubectl rollout undo deployment/my-app`. Old ReplicaSet scales back up.
- Step 4: verify rollback succeeded — `kubectl rollout status` and `kubectl get pods` show stable state.
- Step 5: check the image version running after rollback — `kubectl describe deployment | grep Image`.
- Step 6: investigate root cause before re-deploying — fix the bug/config, test in staging, then re-push.

### Example — YAML / Commands
```bash
# See that rollout is failing
kubectl rollout status deployment/my-app
kubectl get pods -l app=my-app

# Read the failure reason
kubectl describe pod <failing-new-pod>
kubectl logs <failing-new-pod> --previous

# ROLLBACK NOW
kubectl rollout undo deployment/my-app

# Watch it stabilise
kubectl rollout status deployment/my-app

# Verify old version is back
kubectl describe deployment my-app | grep Image

# Check rollout history
kubectl rollout history deployment/my-app
```

> **Key Insight:** Rollback first, investigate second. Every minute a broken version runs is more user impact. Undo now, fix and redeploy later.

---

## Q95: You updated ConfigMap but app not picking changes — fix?
- Diagnosis: how is the ConfigMap consumed? As env vars (never auto-updates) or volume mount (updates slowly)?
- Env vars from ConfigMap: NEVER hot-reload. Pod must be restarted to pick up new values.
- Volume-mounted ConfigMap: syncs automatically in ~60 seconds, but app must actively re-read the file.
- Quick fix: `kubectl rollout restart deployment/my-app` — rolling restart picks up new values.
- Automated fix (Helm): add `sha256sum` annotation to pod template. CM change = annotation change = auto-rollout.
- Automated fix (operator): Stakater Reloader watches CM changes and triggers restart automatically.

### Example — YAML / Commands
```bash
# Immediate fix: rolling restart
kubectl rollout restart deployment/my-app -n production
kubectl rollout status deployment/my-app -n production

# Verify inside new pod
kubectl exec -it $(kubectl get pod -l app=my-app \
  -o jsonpath='{.items[0].metadata.name}') \
  -- env | grep MY_CONFIG

helm upgrade my-app ./chart -f values.yaml
```
```yaml
# Helm automation: checksum annotation in deployment.yaml template
annotations:
  checksum/config: {{ include (print $.Template.BasePath '/configmap.yaml') | sha256sum }}
```

> **Key Insight:** `rollout restart` is the safe, universal fix. Automate it with checksum annotations in Helm so it happens automatically.

---

## Q96: Traffic not reaching Pod via Ingress — possible issues?
- Issue 1: Ingress Controller not running or crashed — check pods in `ingress-nginx` namespace.
- Issue 2: Ingress rule host mismatch — `spec.rules.host` must match the request's `Host` header exactly.
- Issue 3: Backend Service doesn't exist or selector doesn't match pod labels → empty Endpoints.
- Issue 4: Pod not Ready — failing readiness probe removes pod from Endpoints → 502 from Ingress.
- Issue 5: NetworkPolicy blocking traffic between Ingress Controller namespace and pod namespace.
- Issue 6: TLS secret missing or expired — HTTPS requests fail before reaching the backend.

### Example — YAML / Commands
```bash
# Full Ingress traffic debug
kubectl get pods -n ingress-nginx
kubectl describe ingress my-ingress -n production
kubectl get svc my-svc -n production
kubectl get endpoints my-svc -n production
kubectl get pods -l app=my-app -n production

# Check readiness
kubectl get pod <pod> -o jsonpath=\
  '{.status.containerStatuses[0].ready}'

# Ingress controller logs
kubectl logs -n ingress-nginx \
  deploy/ingress-nginx-controller | grep -E 'error|502|refused'

# Check NetworkPolicy
kubectl get networkpolicy -n production

# Check TLS cert expiry
kubectl get secret tls-cert -n production -o yaml | \
  grep 'tls.crt' | awk '{print $2}' | base64 -d | openssl x509 -noout -dates
```

> **Key Insight:** Work in order: controller running? → rule correct? → endpoints populated? → pod ready? → NetworkPolicy? → TLS valid?

---

## Q97: Cluster running out of memory — what steps?
- Step 1: `kubectl top nodes` — identify which nodes are at or near 100% memory.
- Step 2: `kubectl top pods -A --sort-by=memory` — identify memory hogs.
- Step 3: check for pods without memory limits — they can consume unlimited memory.
- Step 4: apply `LimitRange` to namespaces — sets default limits on all pods going forward.
- Step 5: evict `BestEffort` pods — they have no limits and get evicted first anyway.
- Step 6: scale out — add more nodes via Cluster Autoscaler or manually scale node group.

### Example — YAML / Commands
```bash
# Find memory pressure
kubectl top nodes
kubectl top pods -A --sort-by=memory | head -20

# Find pods with no limits
kubectl get pods -A -o json | \
  jq '.items[] | select(.spec.containers[].resources.limits==null) | .metadata.name'
```
```yaml
# Apply LimitRange to cap unlimited pods
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
    - type: Container
      default:
        memory: 512Mi
        cpu: 500m
      defaultRequest:
        memory: 256Mi
        cpu: 100m
```

> **Key Insight:** `LimitRange` prevents future unlimited pods. Clean up existing ones. Scale nodes. Then enable Cluster Autoscaler permanently.

---

## Q98: Need to run one Pod per node — how?
- Use a `DaemonSet` — it automatically places exactly one pod on every node.
- When a new node joins, DaemonSet adds a pod. When a node leaves, the pod is cleaned up.
- Can use `nodeSelector` or affinity to target only specific nodes (e.g. only worker nodes, not control plane).
- DaemonSet ignores replica count — you cannot set replicas. Count = number of matching nodes.
- Use cases: log agents, node monitoring (Node Exporter), security scanners, CNI plugins.
- If you only want it on some nodes: use `nodeSelector` with a label, and add tolerations for tainted nodes.

### Example — YAML / Commands
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-monitor
  template:
    metadata:
      labels:
        app: node-monitor
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          effect: NoSchedule
      containers:
        - name: monitor
          image: datadog/agent:7
```
```bash
kubectl get daemonset node-monitor -n monitoring
kubectl get pods -n monitoring -o wide # one per node
```

> **Key Insight:** DaemonSet = one pod per node, always. It self-manages — adding nodes automatically gets a pod. Removing nodes cleans up.

---

## Q99: Need to isolate workloads between teams — how?
- **Namespaces**: create one per team (`team-a`, `team-b`). Separates resources, allows scoped controls.
- **ResourceQuota**: limit total CPU/memory/pods per namespace — one team can't starve another.
- **RBAC**: each team can only access their own namespace — RoleBindings scoped per namespace.
- **NetworkPolicy**: deny all cross-namespace traffic by default, whitelist only what is needed.
- **PodSecurity Admission**: enforce `baseline` or `restricted` per namespace — no privileged containers.
- **LimitRange**: set default resource limits so pods without explicit limits still get capped.

### Example — YAML / Commands
```bash
kubectl create namespace team-a
kubectl create namespace team-b

# RBAC: team-a members can only access team-a
kubectl create rolebinding team-a-access \
  --clusterrole=edit \
  --group=team-a \
  -n team-a

# PodSecurity for the namespace
kubectl label namespace team-a \
  pod-security.kubernetes.io/enforce=baseline
```
```yaml
# ResourceQuota for team-a
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: '8'
    requests.memory: 16Gi
    limits.cpu: '16'
    limits.memory: 32Gi
    pods: '50'
```

> **Key Insight:** Namespaces alone don't isolate. You need all four: ResourceQuota + RBAC + NetworkPolicy + PodSecurity together.

---

## Q100: How to secure communication between services — mTLS and service mesh?
- **mTLS (Mutual TLS)**: both client and server verify each other's certificates — proves identity + encrypts traffic.
- Without mTLS: any pod in the cluster can call any other pod — no identity verification.
- **Istio**: injects Envoy sidecar into every pod automatically. Handles mTLS transparent to the app.
- Enable strict mTLS with `PeerAuthentication` — all service-to-service traffic is encrypted and mutually verified.
- **DestinationRule**: configure how traffic goes to a service — TLS mode, load balancing, circuit breaking.
- Alternative: **Linkerd** — lighter weight than Istio, also auto-injects mTLS sidecars. Simpler but less features.

### Example — YAML / Commands
```bash
# Install Istio
istioctl install --set profile=production

# Label namespace for auto sidecar injection
kubectl label namespace production istio-injection=enabled
```
```yaml
# Enable strict mTLS for entire namespace
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
---
# DestinationRule: enforce TLS on outbound
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: default
  namespace: production
spec:
  host: '*.production.svc.cluster.local'
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

> **Key Insight:** mTLS with Istio = zero-trust networking inside your cluster. Every service connection is encrypted and identity-verified.