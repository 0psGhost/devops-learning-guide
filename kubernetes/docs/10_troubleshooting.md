# 10. Troubleshooting (Q81 – Q90)

[← Back to README](../README.md)

---

## Q81: Pod in CrashLoopBackOff — step-by-step debug.
- `CrashLoopBackOff`: container crashes immediately, K8s restarts with exponential backoff (10s, 20s, 40s… max 5min).
- Step 1: `kubectl describe pod` — read Events section. It shows last exit code and crash reason.
- Step 2: `kubectl logs <pod> --previous` — MOST USEFUL. Gets logs from the container before it crashed.
- Step 3: Check exit code in Last State. Code `137` = OOMKilled (memory limit hit). Code `1` = app crash.
- Step 4: Check liveness probe config — too-early `initialDelaySeconds` kills the pod before it's ready.
- Step 5: Run a debug pod with the same image and `sleep 3600`, then exec in.

### Example — YAML / Commands
```bash
# Step-by-step crash debug
kubectl get pods              # check status
kubectl describe pod my-pod   # events + last state
kubectl logs my-pod --previous # crash logs

# Check for OOMKill
kubectl get pod my-pod -o jsonpath=\
  '{.status.containerStatuses[0].lastState.terminated}'

# Exec into a briefly-alive pod
kubectl exec -it my-pod -- /bin/sh

# Debug with same image
kubectl run debug --image=my-app:v1 \
  --restart=Never --command -- sleep 3600
kubectl exec -it debug -- /bin/sh
```

> **Key Insight:** `kubectl logs --previous` is always the first command. The crash log tells you what the app said before dying.

---

## Q82: Pod stuck in Pending — why and how to fix?
- `Pending` = API server accepted the pod, but scheduler hasn't placed it on a node yet.
- Can't get logs from a Pending pod — no container is running. Use `kubectl describe` instead.
- Cause 1: Insufficient CPU/memory — no node has enough for the pod's resource requests.
- Cause 2: Taint/toleration mismatch — all nodes are tainted and pod has no matching toleration.
- Cause 3: Node affinity/selector — pod requires labels no node has.
- Cause 4: PVC not bound — StorageClass doesn't exist, or wrong access mode, or provisioner failing.
- Cause 5: ResourceQuota exceeded — namespace is at its CPU/memory limit.

### Example — YAML / Commands
```bash
# ALWAYS start here — events tell you exactly why
kubectl describe pod <pending-pod>

# Check node capacity
kubectl describe nodes | grep -A10 'Allocated resources'

# Check taints on all nodes
kubectl get nodes -o custom-columns=\
  'NAME:.metadata.name,TAINTS:.spec.taints'

# Check namespace quota
kubectl describe resourcequota -n my-namespace

# Check PVC status
kubectl get pvc -n my-namespace
kubectl describe pvc <pvc-name>
```

> **Key Insight:** `kubectl describe pod <pending>` Events section always tells you WHY in plain English. Read it before anything else.

---

## Q83: Service not accessible — debugging steps.
- Step 1: verify Service exists and has correct type, port, and targetPort.
- Step 2: check Endpoints — `kubectl get endpoints <svc>`. EMPTY = selector doesn't match any pod label.
- Step 3: verify pod labels EXACTLY match the Service selector — one typo = zero endpoints.
- Step 4: test from inside the cluster — exec into a pod and curl the ClusterIP or DNS name.
- Step 5: check if pods are actually Ready — not just Running. Failing readiness probe = removed from endpoints.
- Step 6: check NetworkPolicy — maybe traffic from the test pod is blocked.

### Example — YAML / Commands
```bash
# Full service debug flow
kubectl get svc my-svc                        # verify service exists
kubectl get endpoints my-svc                  # check if pods are connected
kubectl describe svc my-svc                   # see selector
kubectl get pods -l app=my-app --show-labels  # check pod labels

# Test from inside the cluster
kubectl run test --image=curlimages/curl --rm -it \
  --restart=Never -- curl http://my-svc:80

# Check if pod is Ready
kubectl get pod my-pod -o jsonpath=\
  '{.status.conditions[?(@.type=="Ready")].status}'

# Check NetworkPolicy
kubectl get networkpolicy -n my-namespace
```

> **Key Insight:** Empty Endpoints is the #1 Service bug. Selector mismatch between Service and pods. Check labels with `--show-labels`.

---

## Q84: Ingress not routing traffic — what to check?
- Step 1: verify Ingress Controller pods are running in the `ingress-nginx` namespace.
- Step 2: `kubectl describe ingress <n>` — look for backend errors or missing service.
- Step 3: verify the backend Service exists and has populated Endpoints.
- Step 4: check DNS — does the Ingress hostname resolve to the Ingress Controller's external IP?
- Step 5: check TLS secret exists and cert is valid — expired cert = HTTPS broken.
- Step 6: check Ingress Controller logs — they show the exact upstream error (502, connection refused).

### Example — YAML / Commands
```bash
# Debug Ingress step by step
kubectl get ingress -n production
kubectl describe ingress my-ingress -n production
kubectl get endpoints my-backend-svc -n production

# Check Ingress Controller is running
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx \
  deploy/ingress-nginx-controller | tail -50

# Check DNS resolution
nslookup app.example.com
curl -v https://app.example.com

# Check TLS secret
kubectl get secret tls-cert -n production
kubectl describe secret tls-cert -n production
```

> **Key Insight:** Ingress not routing? 9 out of 10 times: Ingress Controller not running, or backend Service Endpoints are empty.

---

## Q85: Node NotReady — how to diagnose and fix?
- `NotReady` = node has stopped sending heartbeats to `kube-apiserver` (every 10 seconds).
- `kubectl describe node <n>` — check Conditions block: `MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready`.
- SSH to the node and check `kubelet`: `systemctl status kubelet`, `journalctl -u kubelet -n 100`.
- Check container runtime: `systemctl status containerd` — if it crashes, `kubelet` can't manage containers.
- Check disk space: `df -h`. A full disk causes `DiskPressure` and prevents new pods from starting.
- Check network: can the node reach the API server? Firewall change or routing issue = `NotReady`.

### Example — YAML / Commands
```bash
# Diagnose NotReady from control plane
kubectl describe node <notready-node>
kubectl get events --field-selector involvedObject.name=<node>

# On the node itself (SSH)
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
systemctl status containerd
df -h
free -m

# Check API server connectivity from node
curl -k https://<api-server-ip>:6443/healthz

# If safe, drain and replace the node
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl delete node <node>
```

> **Key Insight:** Node `NotReady` = `kubelet` stopped reporting. SSH in immediately. Check `kubelet`, `containerd`, disk, and network in that order.

---

## Q86: ImagePullBackOff — causes and fixes.
- `ImagePullBackOff`: `kubelet` tried to pull the container image and failed. Retrying with exponential backoff.
- Cause 1: wrong image name or tag — typo in `spec.containers.image`. Check spelling carefully.
- Cause 2: image doesn't exist in the registry — tag was not pushed, or wrong registry URL.
- Cause 3: private registry: missing or wrong `imagePullSecret` on the pod.
- Cause 4: registry rate limiting — Docker Hub limits unauthenticated pulls (100/6h per IP).
- Cause 5: network issue — node can't reach the registry. Check firewall/security groups/proxies.

### Example — YAML / Commands
```bash
# Read the error message first
kubectl describe pod my-pod | grep -A10 Events

# Create image pull secret for private registry
kubectl create secret docker-registry my-pull-secret \
  --docker-server=myregistry.io \
  --docker-username=user \
  --docker-password=mypass \
  -n production

# Test pull manually on the node (SSH)
crictl pull myregistry.io/my-app:v2

# Check if image exists
docker manifest inspect myregistry.io/my-app:v2
```
```yaml
# Use it in pod spec
spec:
  imagePullSecrets:
    - name: my-pull-secret
```

> **Key Insight:** `ImagePullBackOff` fix: check the image name and tag first (typos are common), then check pull secret and network.

---

## Q87: High CPU/memory usage — how to debug?
- Step 1: `kubectl top nodes` — find which node is under pressure.
- Step 2: `kubectl top pods -A --sort-by=cpu` — find which pods are consuming most resources.
- Step 3: check if CPU limits are set — if not, one pod can consume an entire node.
- Step 4: check for CPU throttling — a pod at 10% CPU usage can still be throttled 80% of the time.
- Step 5: check for memory leaks — is pod memory growing continuously? Restart count increasing?
- Step 6: use Prometheus to see trends — sudden spike vs gradual growth requires different fixes.

### Example — YAML / Commands
```bash
# Find the top consumers
kubectl top nodes
kubectl top pods -A --sort-by=cpu | head -15
kubectl top pods -A --sort-by=memory | head -15

# Find pods WITHOUT resource limits (dangerous)
kubectl get pods -A -o json | \
  jq '.items[] | select(.spec.containers[].resources.limits==null) | .metadata.name'

# Check CPU throttling (on node)
cat /sys/fs/cgroup/cpu/docker/<container-id>/cpu.stat
# throttled_time near 0 = good

# Check memory growth over time (Prometheus)
# container_memory_working_set_bytes
# Look for a sawtooth pattern -> memory leak -> OOMKill loop
```

> **Key Insight:** CPU throttling is invisible to `kubectl top`. A pod shows 10% CPU but throttled 80% of the time. Check Prometheus metrics.

---

## Q88: Logs not showing — what to do?
- `kubectl logs` returns nothing: check if the pod is running and the container has started.
- `CrashLoopBackOff`: use `--previous` flag to get logs from the container before it crashed.
- Pod is `Pending`: no container is running, no logs exist. Use `kubectl describe` instead.
- App writes to a file not stdout: K8s only captures stdout/stderr. Exec in and cat the file.
- Pod was deleted: logs are gone forever unless you have centralised logging (Loki, ELK, CloudWatch).
- Multi-container pod: specify `-c <container-name>` to get logs from the right container.

### Example — YAML / Commands
```bash
# Try all these in order
kubectl get pod my-pod                    # check if Running
kubectl logs my-pod                       # current logs
kubectl logs my-pod --previous            # logs from crashed container
kubectl logs my-pod --tail=200 -f         # follow last 200 lines
kubectl logs my-pod -c my-container       # specific container
kubectl logs my-pod --all-containers=true # all containers

# If app writes to a file
kubectl exec -it my-pod -- cat /var/log/app/app.log
kubectl exec -it my-pod -- tail -f /var/log/app/app.log

# Logs disappeared (pod deleted)? Check centralised logging:
# Loki: {namespace='production', app='my-app'}
```

> **Key Insight:** Set up centralised logging on day 1. `kubectl logs` disappear when pods die. Production incidents need historical logs.

---

## Q89: Deployment stuck — reasons and fixes.
- Deployment stuck during rollout means: new pods are not becoming Ready.
- Reason 1: new pods failing readiness probe — wrong health path, wrong port, app startup takes too long.
- Reason 2: new image pull failing — `ImagePullBackOff` on new pods (check image name and registry).
- Reason 3: insufficient resources — new pods `Pending` because no node has room.
- Reason 4: `maxUnavailable: 0` + `maxSurge: 0` (misconfiguration) — nothing can change.
- Fix: rollback immediately, fix the root cause, then redeploy properly.

### Example — YAML / Commands
```bash
# Check rollout status
kubectl rollout status deployment/my-app
# If stuck: 'Waiting for deployment... to rollout'

# See new pods and why they're failing
kubectl get pods -l app=my-app
kubectl describe pod <new-failing-pod>
kubectl logs <new-failing-pod>

# Rollback immediately
kubectl rollout undo deployment/my-app

# Watch rollback complete
kubectl rollout status deployment/my-app

# Check current image after rollback
kubectl describe deployment my-app | grep Image
```

> **Key Insight:** Stuck rollout is a safety net. Old pods keep running. Rollback fast, fix the root cause, then redeploy properly.

---

## Q90: ConfigMap updated but not reflected in pods — why?
- Env var injection: env vars are set at pod startup. Updating the ConfigMap does NOT update running pods.
- Volume-mounted ConfigMap: K8s automatically syncs the file inside the pod (~60 second delay).
- But even with volume mounts: the app must re-read the file — most apps only read config at startup.
- The safest fix for both cases: `kubectl rollout restart` triggers a rolling pod restart.
- Automation (Helm): add a checksum annotation on the pod template. CM change = hash changes → rollout triggered.
- Reloader (3rd party): Stakater Reloader automatically restarts deployments when their ConfigMap/Secret changes.

### Example — YAML / Commands
```bash
# Force rolling restart to pick up new ConfigMap
kubectl rollout restart deployment/my-app -n production

# Watch restart progress
kubectl rollout status deployment/my-app

# Verify new config inside pod
kubectl exec -it <new-pod> -- env | grep MY_CONFIG_VAR

# Install Stakater Reloader (auto-restarts on CM change)
helm install reloader stakater/reloader
```
```yaml
# Helm: auto-restart on ConfigMap change (in deployment.yaml template)
metadata:
  annotations:
    checksum/config: {{ include (print $.Template.BasePath '/configmap.yaml') | sha256sum }}
```

> **Key Insight:** Env vars never hot-reload. Volume mounts sync slowly. Rollout restart is always the safe, reliable fix for CM changes.