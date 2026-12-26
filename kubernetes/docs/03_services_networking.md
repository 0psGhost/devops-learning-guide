# 3. Services & Networking (Q23 – Q34)

[← Back to README](../README.md)

---

## Q23: What is a Kubernetes Service?
- A Service provides a stable, permanent IP and DNS name for accessing a group of pods.
- Pods are ephemeral — they get new IPs when recreated. A Service gives you a fixed endpoint.
- Service routes traffic to pods using label selectors — any pod with matching labels gets traffic.
- ClusterDNS: every service gets a DNS record — `<name>.<namespace>.svc.cluster.local`.
- Services also load balance traffic across all healthy, ready pods behind them.
- Without a Service, pods can only be reached by their changing IP address — not practical.

### Example — YAML / Commands
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-svc
  namespace: production
spec:
  selector:
    app: my-app # matches pods with this label
  ports:
    - port: 80         # port the service listens on
      targetPort: 8080 # port your container listens on
```
```bash
# Verify endpoints are populated
kubectl get endpoints my-app-svc

# Test service from inside cluster
kubectl run test --image=busybox --rm -it -- wget -qO- http://my-app-svc
```

> **Key Insight:** If `kubectl get endpoints` shows no addresses, the Service selector does not match any pod label. That is the #1 Service bug.

---

## Q24: What are the types of Kubernetes Services?
- **ClusterIP** (default): internal-only virtual IP. Only reachable inside the cluster.
- **NodePort**: exposes service on a static port (30000–32767) on every node's external IP.
- **LoadBalancer**: provisions a cloud load balancer (AWS ELB, GCP LB). External traffic entry point.
- **ExternalName**: maps a service to an external DNS name (CNAME). No proxying, just DNS.
- **Headless** (`clusterIP: None`): no virtual IP. DNS returns individual pod IPs directly.
- Production best practice: ClusterIP for all internal services + one Ingress Controller for external HTTP/HTTPS.

### Example — YAML / Commands
```yaml
# ClusterIP: internal only (default)
spec:
  type: ClusterIP

# NodePort: accessible via <NodeIP>:31000
spec:
  type: NodePort
  ports:
    - port: 80
      nodePort: 31000

# LoadBalancer: cloud LB created automatically
spec:
  type: LoadBalancer

# Headless: DNS returns pod IPs
spec:
  clusterIP: None
```

> **Key Insight:** Use ClusterIP + Ingress in production. LoadBalancer per service gets expensive fast — one Ingress handles all of them.

---

## Q25: What is ClusterIP?
- ClusterIP is the default Service type — it gets a virtual IP that is only reachable inside the cluster.
- The IP comes from the cluster's Service CIDR range (e.g. `10.96.0.0/12`).
- `kube-proxy` creates `iptables`/`IPVS` rules on every node to forward ClusterIP traffic to pod IPs.
- DNS: `<service>.<namespace>.svc.cluster.local` always resolves to the ClusterIP.
- Perfect for service-to-service communication where external access is not needed.
- ClusterIP is completely firewalled from the outside — cannot be accessed without `kubectl proxy` or `port-forward`.

### Example — YAML / Commands
```bash
# Create ClusterIP service
kubectl expose deployment my-app --port=80 --target-port=8080

# Get the ClusterIP
kubectl get svc my-app -o jsonpath='{.spec.clusterIP}'

# Test from inside the cluster
kubectl exec -it my-pod -- curl http://my-app:80

# Port-forward for local testing (not production)
kubectl port-forward svc/my-app 8080:80
# Now access http://localhost:8080 from your laptop
```

> **Key Insight:** ClusterIP + Ingress is the production pattern. ClusterIP alone gives you fast, free internal load balancing between services.

---

## Q26: What is NodePort?
- NodePort opens a static port on EVERY node's IP — external traffic hits `<NodeIP>:<NodePort>`.
- Port range: 30000–32767 (default). Can be specified or auto-assigned by K8s.
- Traffic flow: external → `NodeIP:NodePort` → Service ClusterIP → Pod.
- Useful for on-prem clusters or quick testing where you don't have a cloud load balancer.
- Not recommended for production: no health check on the node IP, exposes all nodes, harder to manage.
- Every LoadBalancer service is also a NodePort service underneath.

### Example — YAML / Commands
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80         # ClusterIP port
      targetPort: 8080 # Pod port
      nodePort: 31080  # Node port (omit for auto-assign)
```
```bash
# Access from outside (replace with actual node IP)
curl http://<node-external-ip>:31080

# Get assigned NodePort
kubectl get svc my-app-nodeport -o jsonpath='{.spec.ports[0].nodePort}'
```

> **Key Insight:** NodePort is fine for dev/testing. In production use Ingress (for HTTP) or LoadBalancer (for TCP). Avoid NodePort at scale.

---

## Q27: What is LoadBalancer service?
- LoadBalancer extends NodePort — it also provisions a cloud load balancer automatically.
- Cloud LB gets a public IP/DNS and forwards traffic to the NodePort on each worker node.
- Works out-of-box on AWS (ELB/NLB), GCP, Azure. Needs MetalLB for on-prem bare metal.
- The LB IP is shown in `kubectl get svc` `EXTERNAL-IP` column after provisioning (can take 1–2 min).
- Cost: each LoadBalancer service = one cloud LB. At scale this gets expensive fast.
- Better pattern: one LoadBalancer for the Ingress Controller, then Ingress rules for all services.

### Example — YAML / Commands
```bash
# Create a LoadBalancer service
kubectl expose deployment my-app \
  --type=LoadBalancer --port=80 --target-port=8080

# Watch for external IP to be provisioned
kubectl get svc my-app -w
```
```yaml
# AWS: annotate for NLB instead of CLB
metadata:
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
    # AWS: internal LB (not internet-facing)
    service.beta.kubernetes.io/aws-load-balancer-internal: 'true'
```

> **Key Insight:** One LoadBalancer for the Ingress Controller + Ingress rules for all apps = massive cost saving vs one LB per service.

---

## Q28: What is a Headless Service?
- Headless Service has `clusterIP: None` — no virtual IP is assigned to the service.
- DNS query for a Headless Service returns ALL pod IPs directly instead of a single service IP.
- Essential for StatefulSets: each pod gets its own stable DNS entry `<pod>.<svc>.<ns>.svc.cluster.local`.
- The client decides how to use the pod IPs — e.g. DB driver connects to primary, not a random pod.
- Also used when the app handles its own service discovery or load balancing.
- Without a Headless Service, StatefulSet pods cannot address each other by stable DNS name.

### Example — YAML / Commands
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  clusterIP: None # This makes it headless
  selector:
    app: postgres
  ports:
    - port: 5432
```
```bash
# DNS entries created (one per pod):
# postgres-0.postgres.default.svc.cluster.local
# postgres-1.postgres.default.svc.cluster.local

# Verify DNS resolution from inside cluster
kubectl exec -it my-pod -- nslookup postgres-0.postgres
```

> **Key Insight:** Headless Service + StatefulSet = the foundation for running databases in K8s. Stable DNS per pod is everything.

---

## Q29: What is Ingress?
- Ingress is an API object that manages external HTTP/HTTPS access to multiple Services.
- Provides host-based routing (`api.example.com` vs `app.example.com`) and path-based routing (`/api`, `/web`).
- Requires an Ingress Controller to be installed — the Ingress resource alone does nothing without it.
- Common controllers: NGINX Ingress, AWS ALB Controller, Traefik, HAProxy.
- Supports TLS termination — you configure one SSL cert at the Ingress, not on every pod.
- Cost win: one cloud LB for all apps via Ingress vs one cloud LB per service.

### Example — YAML / Commands
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  tls:
    - hosts: [app.example.com]
      secretName: tls-cert
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
```

> **Key Insight:** Ingress = one LB for all HTTP/HTTPS apps. Service LoadBalancer = one LB per app. Use Ingress to save money at scale.

---

## Q30: Difference between Ingress and Service?
- **Service (L4)**: routes TCP/UDP traffic to pods. No URL routing, no hostname routing, no TLS termination.
- **Ingress (L7)**: routes HTTP/HTTPS traffic based on hostname and URL path. Handles TLS termination.
- A Service exposes ONE app and requires one cloud LB per LoadBalancer-type service.
- An Ingress sits in front of many Services — one cloud LB handles routing to all of them.
- Ingress supports redirects, rewrites, rate limiting, authentication — Service does not.
- In production: ClusterIP for all backend services + Ingress Controller for external access.

### Example — YAML / Commands
```bash
# Without Ingress: 3 LoadBalancer services = 3 cloud LBs $$$$
kubectl get svc | grep LoadBalancer

# With Ingress: 1 LB for the controller, unlimited services behind it
kubectl get svc -n ingress-nginx # only one external LB

# Debug ingress routing
kubectl describe ingress my-ingress
kubectl get endpoints api-svc
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller | tail -20
```

> **Key Insight:** Use Service for stable pod access inside the cluster. Use Ingress for external HTTP/HTTPS access to multiple apps.

---

## Q31: How does `kube-proxy` work internally?
- `kube-proxy` runs on every node as a DaemonSet and manages network rules for Services.
- It watches the API server for Service and Endpoint changes and updates kernel rules in real time.
- `iptables` mode (default): adds `PREROUTING` iptables rules that DNAT ClusterIP → pod IP randomly.
- `IPVS` mode: uses Linux Virtual Server kernel module — faster, more LB algorithms, O(1) rule lookup.
- Every node has identical rules — traffic is local, no extra hops to a centralised proxy.
- `kube-proxy` does NOT handle DNS. DNS is CoreDNS. Two separate systems.

### Example — YAML / Commands
```bash
# Verify kube-proxy mode
kubectl get configmap kube-proxy -n kube-system -o yaml | grep mode

# View iptables rules for all services (on the node)
iptables -t nat -L KUBE-SERVICES -n --line-numbers

# Switch to IPVS mode (edit configmap then restart kube-proxy)
kubectl edit configmap kube-proxy -n kube-system
# Change mode: "" to mode: "ipvs"

# View IPVS virtual servers
ipvsadm -Ln
```

> **Key Insight:** IPVS mode is better for clusters with 1000+ services. `iptables` becomes slow — rule count grows linearly with services.

---

## Q32: What is CNI?
- CNI (Container Network Interface) is the plugin system that handles pod networking in Kubernetes.
- K8s itself has no built-in networking — it calls a CNI plugin when pods start and stop.
- CNI plugin responsibilities: assign IP to pod, create network interface (`veth` pair), set up routes.
- **Calico**: BGP routing, full NetworkPolicy support. Most common in production.
- **Cilium**: eBPF-based, highest performance and observability. Growing fast for production use.
- **Flannel**: simple VXLAN overlay, easy to set up, but limited NetworkPolicy support.
- Without a CNI plugin, pods cannot communicate — cluster is completely broken.

### Example — YAML / Commands
```bash
# Install Calico CNI
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# Verify CNI pods are healthy
kubectl get pods -n kube-system | grep calico

# Check pod IPs are assigned (CNI working)
kubectl get pods -o wide

# NetworkPolicy only works with Calico/Cilium — NOT Flannel
kubectl get networkpolicies -A

# Debug CNI issues on node
ls /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist
```

> **Key Insight:** Always confirm your CNI supports NetworkPolicy before relying on it for security. Flannel does NOT. Calico and Cilium do.

---

## Q33: How does DNS work inside Kubernetes?
- K8s runs CoreDNS as the cluster DNS server — all pods are configured to use it via `/etc/resolv.conf`.
- Every Service gets a DNS entry automatically: `<svc>.<namespace>.svc.cluster.local`.
- StatefulSet pods get per-pod DNS: `<pod>.<svc>.<namespace>.svc.cluster.local`.
- Same-namespace access: just use the service name `curl http://my-svc`.
- Cross-namespace access: use full name `curl http://my-svc.other-ns.svc.cluster.local`.
- DNS lookup chain: pod → CoreDNS → resolves to ClusterIP → `kube-proxy` routes to pod IP.

### Example — YAML / Commands
```bash
# Debug DNS from inside a pod
kubectl exec -it my-pod -- nslookup my-svc
kubectl exec -it my-pod -- nslookup my-svc.prod.svc.cluster.local

# Check resolv.conf inside pod
kubectl exec -it my-pod -- cat /etc/resolv.conf

# Check CoreDNS is running
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Run one-shot DNS debug pod
kubectl run dns-test --image=busybox --rm -it \
  --restart=Never -- nslookup kubernetes.default
```

> **Key Insight:** Always use FQDN for cross-namespace calls. Short names only resolve in the same namespace — #1 DNS bug in production.

---

## Q34: How do Pods communicate across nodes?
- K8s networking rule: every pod can reach every other pod directly — no NAT, no port mapping.
- Each pod gets a unique cluster-wide IP from the pod CIDR range (e.g. `10.244.0.0/16`).
- CNI plugin creates the overlay or underlay network so pod IPs are routable across all nodes.
- **Flannel**: wraps pod traffic in VXLAN (UDP) packets tunnel between nodes. Easy but adds overhead.
- **Calico**: advertises pod CIDRs via BGP routing — no overlay, native routing, much lower latency.
- **Cilium**: uses eBPF for kernel-level routing — fastest option with best observability.

### Example — YAML / Commands
```bash
# Check pod IPs across different nodes
kubectl get pods -o wide -A

# Test cross-node pod connectivity
kubectl exec -it pod-on-node1 -- ping <ip-of-pod-on-node2>
kubectl exec -it pod-on-node1 -- curl http://<ip-of-pod-on-node2>:8080

# Check pod CIDR on a node
kubectl get node <node> -o jsonpath='{.spec.podCIDR}'

# Trace route between pods
kubectl exec -it my-pod -- traceroute <target-pod-ip>
```

> **Key Insight:** Pod-to-pod communication works the same way whether pods are on the same node or different nodes. CNI handles all of it.