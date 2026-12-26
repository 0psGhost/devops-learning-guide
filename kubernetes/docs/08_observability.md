# 8. Observability (Q71 – Q75)

[← Back to README](../README.md)

---

## Q71: How do you monitor Kubernetes?
- Prometheus + Grafana is the production standard — `kube-prometheus-stack` Helm chart installs everything.
- `metrics-server`: lightweight in-memory metrics for `kubectl top` and HPA. Not for long-term storage.
- `kube-state-metrics`: exports cluster state metrics — pod restarts, deployment replicas, PVC status.
- Node Exporter: OS-level metrics per node — CPU, memory, disk, network, filesystem.
- Alertmanager: routes alerts to PagerDuty (P1), Slack (P2/P3), email. Define SLO-based alerts.
- Grafana dashboards: import K8s community dashboards (ID 315, 6417) for instant cluster visibility.

### Example — YAML / Commands
```bash
# Install full observability stack
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring-values.yaml

# Quick checks
kubectl top nodes
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory

# Access Grafana (port-forward)
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

> **Key Insight:** Install monitoring before going live — not after the first incident. Grafana + Prometheus takes 10 min with Helm.

---

## Q72: How do you collect logs?
- `kubectl logs`: good for quick pod-level debugging. Not persistent — lost when pod is deleted.
- Fluent Bit (DaemonSet): lightweight log forwarder on every node. Collects from `/var/log/containers/`.
- Forward to: Elasticsearch + Kibana (ELK), Grafana Loki (lighter weight), CloudWatch, Splunk.
- Loki + Grafana: log aggregation without indexing — much cheaper than ELK at scale. Growing fast.
- Structured logging (JSON): makes log filtering and querying much more powerful.
- Never rely on `kubectl logs` in production — pods are ephemeral, logs disappear when pods die.

### Example — YAML / Commands
```bash
# Quick pod log commands
kubectl logs my-pod
kubectl logs my-pod -c my-container # multi-container pod
kubectl logs my-pod --previous      # last crashed container
kubectl logs my-pod -f --tail=100   # follow last 100 lines
kubectl logs -l app=my-app --all-containers=true

# Install Loki logging stack
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  -n monitoring \
  --set promtail.enabled=true \
  --set grafana.enabled=false
```

> **Key Insight:** Use `kubectl logs` for debugging, not monitoring. In production, logs must go to a centralised system — pods die, logs shouldn't.

---

## Q73: What is `metrics-server`?
- `metrics-server` is a cluster-wide aggregator of resource usage metrics — CPU and memory only.
- Collects metrics from `kubelet`'s Summary API on each node every 60 seconds.
- Stores metrics in memory only — no persistence. Use Prometheus for historical data.
- Required for: `kubectl top nodes`, `kubectl top pods`, HPA to work.
- If `metrics-server` is not installed: `kubectl top` returns error and HPA shows `Unknown`.
- Lightweight: single deployment, minimal resources. Should be installed in every cluster.

### Example — YAML / Commands
```bash
# Install metrics-server
kubectl apply -f \
  https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify it is running
kubectl get deployment metrics-server -n kube-system

# Use it
kubectl top nodes
kubectl top pods
kubectl top pods -A --sort-by=memory

# If in private cluster (no public API), add this flag:
# --kubelet-insecure-tls
kubectl edit deployment metrics-server -n kube-system
```

> **Key Insight:** `metrics-server` is the minimum monitoring requirement. Install it first. Without it, `kubectl top` and HPA are both broken.

---

## Q74: What monitoring tools have you used — Prometheus, Grafana, others?
- **Prometheus**: pull-based metrics collection with TSDB storage. PromQL for queries and alerting.
- **Grafana**: dashboards and visualisation. Connects to Prometheus, Loki, Tempo, CloudWatch.
- **Alertmanager**: handles Prometheus alerts — routes to Slack, PagerDuty, email by severity.
- **Loki**: log aggregation (like Prometheus but for logs). Cheap — indexes labels not log content.
- **Jaeger/Tempo**: distributed tracing — finds slow spans across microservices.
- **Datadog / New Relic**: all-in-one SaaS alternatives. Great out-of-box, expensive at scale.

### Example — YAML / Commands
```promql
# CPU throttling ratio (should be near 0)
rate(container_cpu_cfs_throttled_seconds_total[5m])
  / rate(container_cpu_cfs_periods_total[5m])

# Memory usage vs limit
container_memory_working_set_bytes
  / container_spec_memory_limit_bytes

# Pod restart rate
rate(kube_pod_container_status_restarts_total[1h]) > 0

# Nodes with >90% memory
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.1
```

> **Key Insight:** PromQL is the skill that separates senior DevOps from mid-level. Know the 5–10 most important cluster queries cold.

---

## Q75: How do you debug cluster-level issues?
- Start broad, then narrow: cluster → node → pod → container → application.
- Check node health first: `kubectl get nodes`. `NotReady` nodes cause widespread pod failures.
- Check system pods: `kubectl get pods -n kube-system`. CoreDNS down = all DNS fails. `kube-proxy` down = Service issues.
- Check events: `kubectl get events -A --sort-by='.lastTimestamp'` — see the most recent cluster-wide events.
- Check resource pressure: `kubectl top nodes`. Full nodes cause evictions and scheduling failures.
- Use `describe`: `kubectl describe node/pod/deployment` — Events section always tells you what is wrong.

### Example — YAML / Commands
```bash
# Golden debugging sequence
kubectl get nodes -o wide
kubectl get pods -A | grep -v Running
kubectl get events -A --sort-by='.lastTimestamp' | tail -30
kubectl top nodes
kubectl top pods -A --sort-by=cpu | head -15

# Describe a NotReady node (Check: Conditions, Capacity, Allocatable, Events)
kubectl describe node <node>

# Check system pod logs
kubectl logs -n kube-system <coredns-pod> --tail=50
kubectl logs -n kube-system <kube-proxy-pod> --tail=50

# Check kubelet on node (SSH required)
journalctl -u kubelet -n 100 --no-pager
```

> **Key Insight:** Start with `kubectl get nodes` and `kubectl get events`. 80% of cluster issues are visible in these two commands.