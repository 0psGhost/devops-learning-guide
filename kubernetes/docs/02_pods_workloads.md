# 2. Pods & Workloads (Q11 – Q22)

[← Back to README](../README.md)

---

## Q11: What is a Pod?
- A Pod is the smallest deployable unit in Kubernetes — K8s never manages containers directly.
- A Pod wraps one or more containers that share the same network namespace (same IP) and storage volumes.
- Containers inside a Pod talk to each other over `localhost` — they share one IP address.
- Pods are ephemeral — they can be killed and replaced at any time. Never treat pod IPs as stable.
- A pod that is killed is NOT restarted in place — a new pod with a new IP is created by the controller.
- Always use a Deployment or StatefulSet to manage pods — never create bare pods in production.

### Example — YAML / Commands
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
    - name: app
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
```
```bash
kubectl apply -f pod.yaml
kubectl get pod my-app
```

> **Key Insight:** Pods are cattle, not pets. Design apps so any pod can die and be replaced without data loss or downtime.

---

## Q12: Can a Pod have multiple containers? When and why?
- Yes — a pod can run multiple containers that share network and storage.
- All containers in the pod share one IP. They communicate via `localhost` on different ports.
- **Sidecar pattern**: a helper container runs alongside the main app — e.g. Fluent Bit for log shipping.
- **Ambassador pattern**: a proxy container handles external communication — e.g. Envoy for service mesh.
- **Adapter pattern**: normalises the output of the main container into a standard format.
- Rule of thumb: use multi-container pods only for tightly coupled helpers. One container per pod 90% of the time.

### Example — YAML / Commands
```yaml
# Multi-container pod: app + log sidecar
spec:
  volumes:
    - name: shared-logs
      emptyDir: {}
  containers:
    - name: app
      image: my-app:v1
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
    - name: log-shipper
      image: fluent/fluent-bit:2.1
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
```

> **Key Insight:** Containers in a pod live and die together. If one crashes, the pod restarts. Design sidecars to be robust.

---

## Q13: What are init containers?
- Init containers run BEFORE the main app containers start — they must complete successfully first.
- They run sequentially — if one fails, K8s retries it until it succeeds before moving on.
- Separate image from main containers — can use `busybox` for simple checks without bloating your app image.
- Use cases: wait for a database to be ready, run DB migrations, download config files, set file permissions.
- If an init container loops forever, the main app never starts — very common cause of pod stuck in `Init` state.
- Since K8s 1.29 there are native sidecar init containers that start before other containers and keep running.

### Example — YAML / Commands
```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.35
      command: ['sh', '-c', 'until nc -z postgres 5432; do echo waiting for db; sleep 3; done']
    - name: run-migrations
      image: my-app:v2
      command: ['python', 'manage.py', 'migrate']
  containers:
    - name: app
      image: my-app:v2
```

> **Key Insight:** Init containers are perfect for dependency checks. A stuck init container is always visible in `kubectl describe` Events.

---

## Q14: What are sidecar containers?
- Sidecar containers run alongside the main container in the same pod, extending its functionality.
- They share the same network (`localhost`) and can share volumes with the main container.
- Common sidecars: Fluent Bit (log shipping), Envoy (service mesh proxy), Prometheus exporter.
- Key benefit: you enhance the main app without changing its code or image.
- In K8s 1.29+, sidecar containers can be declared as init containers with `restartPolicy: Always`.
- They start before the main container and are kept alive for the pod's lifetime.

### Example — YAML / Commands
```yaml
# Manual sidecar example: Envoy proxy
containers:
  - name: app
    image: my-app:v1
  - name: envoy-proxy
    image: envoyproxy/envoy:v1.28
    ports:
      - containerPort: 9901
    args: ['-c', '/etc/envoy/envoy.yaml']
```
```bash
# Check sidecar is running
kubectl get pod my-pod -o jsonpath='{.spec.containers[*].name}'
```

> **Key Insight:** Service mesh (Istio/Linkerd) works by auto-injecting a sidecar proxy into every pod. Zero code changes needed.

---

## Q15: What are ephemeral containers?
- Ephemeral containers are temporary containers injected into a RUNNING pod for live debugging.
- They are NOT in the original pod spec and cannot be restarted after they exit.
- Primary use: debug distroless or scratch images that have no shell or debugging tools.
- They share the same network namespace as the target container — you can curl `localhost` services.
- Use `--target` to share the process namespace of a specific container for full visibility.
- Available since K8s 1.23 stable. No need to restart the pod to debug it.

### Example — YAML / Commands
```bash
# Add ephemeral container to a running pod
kubectl debug -it my-pod \
  --image=busybox:1.35 \
  --target=app \
  -- /bin/sh

# Or use nicolaka/netshoot for network debugging
kubectl debug -it my-pod \
  --image=nicolaka/netshoot \
  --target=app

# Check ephemeral containers in a pod
kubectl get pod my-pod -o jsonpath='{.spec.ephemeralContainers}'
```

> **Key Insight:** Ephemeral containers are the right tool for debugging minimal images. No pod restart needed. Available in K8s 1.23+.

---

## Q16: What is a Deployment?
- A Deployment manages a ReplicaSet to ensure a desired number of pod replicas run at all times.
- Adds rolling updates, rollbacks, and revision history on top of a basic ReplicaSet.
- You describe desired state in YAML — the Deployment controller makes it happen and keeps it that way.
- When you update the image, Deployment creates a new ReplicaSet and gradually scales it up.
- Old ReplicaSets stay at 0 replicas for rollback — K8s keeps the last 10 by default.
- Use Deployment for stateless apps. Use StatefulSet for databases and stateful workloads.

### Example — YAML / Commands
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-app:v2
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
```
```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/my-app
```

> **Key Insight:** Always use Deployment, never bare pods in production. Deployment gives you rollout, rollback, and self-healing for free.

---

## Q17: How does ReplicaSet work?
- ReplicaSet ensures a specified number of pod replicas are running at all times.
- Uses a label selector to identify which pods it owns and manages.
- If a pod is deleted or crashes, ReplicaSet immediately creates a new one to maintain replica count.
- If too many pods exist matching its selector, ReplicaSet deletes the extras.
- You rarely create a ReplicaSet directly — Deployments create and manage ReplicaSets for you.
- Multiple ReplicaSets per Deployment: during rollout, old RS scales down while new RS scales up.

### Example — YAML / Commands
```bash
# List ReplicaSets (see old and new during rollout)
kubectl get replicasets
kubectl get rs -o wide

# Describe a ReplicaSet to see events
kubectl describe rs <rs-name>

# Manually scale a ReplicaSet (not recommended — use Deployment)
kubectl scale rs my-rs --replicas=5

# See which Deployment owns a RS
kubectl get rs -o jsonpath='{.items[*].metadata.ownerReferences}'
```

> **Key Insight:** Never create bare ReplicaSets — Deployments manage them. Scaling a RS directly is overridden by the Deployment controller.

---

## Q18: Difference between Deployment and StatefulSet?
- **Deployment**: for stateless apps. Pods are interchangeable and get random names (`my-app-7f8d-xkp2`).
- **StatefulSet**: for stateful apps. Pods get stable, ordered names: `my-db-0`, `my-db-1`, `my-db-2`.
- StatefulSet gives each pod a stable network identity (DNS) and its own persistent storage (PVC).
- Deployment pods start in parallel. StatefulSet pods start in order (0 then 1 then 2).
- StatefulSet pods stop in reverse order (2, 1, 0) for graceful shutdown of clustered DBs.
- Use StatefulSet for: MySQL, PostgreSQL, Kafka, ZooKeeper, Elasticsearch, Redis Cluster.

### Example — YAML / Commands
```bash
# Deployment: pod names are random
# nginx-deploy-7d8f9-xkp2n
# nginx-deploy-7d8f9-m3qz1

# StatefulSet: pod names are stable and ordered
# postgres-0
# postgres-1
# postgres-2

# StatefulSet DNS per pod:
# postgres-0.postgres.default.svc.cluster.local
# postgres-1.postgres.default.svc.cluster.local

kubectl get statefulset
kubectl get pods -l app=postgres
```

> **Key Insight:** Rule: stateless app = Deployment. Has its own disk or cluster identity = StatefulSet. Use the wrong one and pain follows.

---

## Q19: What is a DaemonSet?
- DaemonSet ensures exactly ONE pod runs on every node in the cluster.
- When a new node joins, DaemonSet automatically schedules a pod on it. When a node leaves, pod is garbage collected.
- Can use `nodeSelector` or affinity to run on a subset of nodes instead of all nodes.
- By default, DaemonSet pods also run on control plane nodes if you add the right toleration.
- Common use cases: log collectors (Fluent Bit), node metrics (Node Exporter), CNI plugins (Calico), security agents.
- You cannot scale a DaemonSet replicas manually — count equals number of matching nodes.

### Example — YAML / Commands
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          effect: NoSchedule
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:2.1
```
```bash
kubectl get daemonset -n logging
kubectl get pods -n logging -o wide # one pod per node
```

> **Key Insight:** DaemonSets are perfect for infrastructure agents. If a DS pod is Pending, 99% chance it is a taint/toleration mismatch.

---

## Q20: What is Job vs CronJob?
- **Job**: runs one or more pods to COMPLETION then stops — for batch tasks, migrations, one-off reports.
- **CronJob**: creates a Job on a schedule using standard cron syntax — for nightly backups, hourly reports.
- Deployment keeps pods running forever. Job runs until the task is done and exits successfully.
- Job retries on failure up to `backoffLimit` (default 6). Set `restartPolicy: Never` or `OnFailure`.
- Always set `ttlSecondsAfterFinished` to auto-clean completed Jobs — they accumulate fast otherwise.
- Set `activeDeadlineSeconds` to kill Jobs that hang forever.

### Example — YAML / Commands
```yaml
# One-off Job: DB migration
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      containers:
        - name: migrate
          image: my-app:v2
          command: ['python', 'manage.py', 'migrate']
      restartPolicy: Never
---
# CronJob: nightly backup at 2am
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-backup
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup-tool:v1
          restartPolicy: OnFailure
```

> **Key Insight:** Always set `ttlSecondsAfterFinished`. Without it, old Job pods pile up in the cluster and consume `etcd` storage.

---

## Q21: What is a rollout in Deployment?
- A rollout is the process of updating a Deployment to a new version with zero downtime.
- K8s creates a new ReplicaSet with the new image and scales it up while scaling the old one down.
- Rolling strategy (default): `maxSurge` controls extra pods during update, `maxUnavailable` controls pods that can be down.
- Rollout only progresses once new pods pass their readiness probe — critical for zero-downtime.
- `kubectl rollout status` streams the progress in real time.
- Rollout pauses if pods fail to become ready — preventing a bad version from fully rolling out.

### Example — YAML / Commands
```bash
# Trigger a rollout by updating the image
kubectl set image deployment/my-app app=my-app:v3

# Watch rollout progress
kubectl rollout status deployment/my-app

# See rollout history (revisions)
kubectl rollout history deployment/my-app
```
```yaml
# Configure rolling update strategy in YAML
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1        # 1 extra pod above desired
    maxUnavailable: 0  # zero downtime
```

> **Key Insight:** `maxUnavailable: 0` + a readiness probe = true zero-downtime rollout. Without the probe, traffic hits unhealthy pods.

---

## Q22: How does rollback work in Deployment?
- K8s keeps old ReplicaSets with 0 replicas — these are your rollback points.
- Rolling back just scales up the previous ReplicaSet and scales down the current one — very fast.
- By default stores last 10 revisions (`revisionHistoryLimit`). Increase for more rollback options.
- `kubectl rollout undo` rolls back to the previous revision in seconds.
- You can rollback to a specific revision using `--to-revision` flag.
- After rollback, check pod status and logs to confirm the previous version is healthy.

### Example — YAML / Commands
```bash
# Quick rollback to previous version
kubectl rollout undo deployment/my-app

# Check revision history first
kubectl rollout history deployment/my-app

# Rollback to a specific revision
kubectl rollout undo deployment/my-app --to-revision=3

# Verify rollback succeeded
kubectl rollout status deployment/my-app
kubectl get pods -l app=my-app
kubectl describe deployment my-app | grep Image
```

> **Key Insight:** Rollback is instant because K8s just re-scales an old ReplicaSet. Keep `revisionHistoryLimit` at 10+ in production.