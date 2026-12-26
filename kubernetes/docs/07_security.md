# 7. Security (Q63 – Q70)

[← Back to README](../README.md)

---

## Q63: What is RBAC?
- RBAC (Role-Based Access Control) controls who can do what with which resources in the cluster.
- Key objects: `Role`/`ClusterRole` (define allowed actions), `RoleBinding`/`ClusterRoleBinding` (who gets them).
- Verbs: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`, `exec`.
- Deny by default: if there is no RBAC rule allowing an action, it is denied.
- RBAC applies to: human users, service accounts (pod identities), external tools (Helm, ArgoCD).
- Audit regularly: over-permissive service accounts are the #1 Kubernetes attack vector.

### Example — YAML / Commands
```bash
# Check what permissions you have
kubectl auth can-i list pods
kubectl auth can-i delete nodes

# Check permissions as another user
kubectl auth can-i list secrets \
  --as dev-user -n production

# Check SA permissions
kubectl auth can-i get pods \
  --as system:serviceaccount:default:my-sa

# List all ClusterRoleBindings
kubectl get clusterrolebindings

# Find who has cluster-admin
kubectl get clusterrolebindings -o json | \
  jq '.items[] | select(.roleRef.name=="cluster-admin")'
```

> **Key Insight:** Least privilege: every user and service account gets the minimum permissions needed. Audit RBAC quarterly.

---

## Q64: Difference between Role and ClusterRole?
- **Role**: namespace-scoped — grants access to resources within ONE namespace only.
- **ClusterRole**: cluster-scoped — grants access across ALL namespaces or to cluster-level resources.
- Cluster-level resources (nodes, PVs, namespaces) can ONLY be granted via ClusterRole.
- **RoleBinding**: binds a Role or ClusterRole to a subject within ONE namespace.
- **ClusterRoleBinding**: binds a ClusterRole to a subject across ALL namespaces.
- Common pattern: one ClusterRole with read access, then RoleBindings per namespace for scoped access.

### Example — YAML / Commands
```yaml
# Role: read pods in 'dev' namespace only
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: ['']
    resources: ['pods', 'pods/log']
    verbs: ['get', 'list', 'watch']
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-pod-reader
  namespace: dev
subjects:
  - kind: User
    name: alice
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

> **Key Insight:** If you need to grant access to nodes, PVs, or all namespaces use `ClusterRole`. For team namespace access use `Role`.

---

## Q65: What is a Service Account?
- Service Account is an identity for pods to authenticate to the Kubernetes API server.
- Every namespace has a `default` service account — pods use it unless you specify another.
- SA credentials are auto-mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token` inside the pod.
- The token is a JWT — `kube-apiserver` validates it. RBAC then checks what the SA is allowed to do.
- K8s 1.22+: tokens are short-lived (1 hour) and auto-rotated via the TokenRequest API.
- IRSA (in EKS): annotate a SA with an IAM role ARN — pods get AWS credentials without any stored keys.

### Example — YAML / Commands
```bash
# Create a dedicated service account
kubectl create serviceaccount my-app-sa -n production

# IRSA: link SA to AWS IAM role
kubectl annotate serviceaccount my-app-sa \
  eks.amazonaws.com/role-arn=arn:aws:iam::123:role/MyAppRole \
  -n production

# Check what SA a pod is using
kubectl get pod my-pod -o jsonpath='{.spec.serviceAccountName}'
```
```yaml
# Use it in a deployment
spec:
  serviceAccountName: my-app-sa
  automountServiceAccountToken: false # disable if not using K8s API
```

> **Key Insight:** Always create dedicated SAs per app with minimal RBAC. Disable `automountServiceAccountToken` if the app doesn't call the K8s API.

---

## Q66: How do Pods authenticate to the API server?
- Pods use their Service Account JWT token — auto-mounted at `/var/run/secrets/kubernetes.io/serviceaccount/`.
- The token is presented as a Bearer token in the `Authorization` HTTP header to the API server.
- `kube-apiserver` validates the token using its signing keys. Then RBAC checks if the action is allowed.
- From K8s 1.22+: tokens are bound to specific pod, namespace, and SA — expire after 1 hour, auto-rotated.
- External tools (`kubectl`, Helm, ArgoCD) use kubeconfig with user certificates or cloud provider tokens.
- For AWS: IRSA links a SA to an IAM role — pods get AWS SDK credentials without storing any access keys.

### Example — YAML / Commands
```bash
# Inspect the mounted token inside a pod
kubectl exec -it my-pod -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/token

# Decode the JWT to see claims
TOKEN=$(kubectl exec my-pod -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/token)
echo $TOKEN | cut -d. -f2 | base64 -d | python3 -m json.tool

# Check token expiry
kubectl get pod my-pod -o yaml | grep expirationSeconds

# Manually create a token for a SA (debugging)
kubectl create token my-sa -n production --duration=1h
```

> **Key Insight:** Short-lived tokens (1h) are much safer than old static long-lived tokens. K8s 1.22+ does this automatically.

---

## Q67: What are Network Policies?
- NetworkPolicy controls which pods can communicate with which other pods and external endpoints.
- Default: all traffic is allowed. Apply a NetworkPolicy to start restricting ingress and/or egress.
- Requires a CNI that enforces them — Calico or Cilium. Flannel does NOT enforce NetworkPolicies.
- `podSelector` selects which pods the policy applies to. Empty `podSelector` = applies to all pods in namespace.
- Best practice: start with a default deny-all policy, then whitelist only necessary traffic flows.
- Policy is namespace-scoped — you need policies in each namespace.

### Example — YAML / Commands
```yaml
# Default deny-all for a namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# Allow frontend to reach backend on port 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
```

> **Key Insight:** Apply deny-all first, then whitelist. If you apply only allow policies without deny-all, everything else stays open.

---

## Q68: How do you secure Secrets?
- Default K8s Secrets are base64 only — NOT encrypted. Anyone with `etcd` access can decode them.
- Enable Encryption at Rest: configure `EncryptionConfiguration` on the API server for AES-GCM or AES-CBC.
- Use External Secrets Operator (ESO) + AWS Secrets Manager or HashiCorp Vault for real secret management.
- ESO syncs secrets from external vaults into K8s Secrets automatically — no manual handling.
- RBAC: restrict who can get/list Secrets. Developers should not need to read production credentials.
- Never commit secrets to git. Use `git-crypt`, SOPS, or Sealed Secrets for GitOps workflows.

### Example — YAML / Commands
```bash
# Install External Secrets Operator
helm install external-secrets external-secrets/external-secrets -n external-secrets
```
```yaml
# SecretStore: point to AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-sm
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
---
# ExternalSecret: pull and sync a secret
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-creds
spec:
  secretStoreRef:
    name: aws-sm
  target:
    name: db-secret
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/db/password
```

> **Key Insight:** ESO + AWS Secrets Manager = secrets never stored in git, auto-rotated, RBAC controlled. The production standard.

---

## Q69: What is Pod Security Policy / Pod Security Standards?
- PSP (PodSecurityPolicy) was deprecated in K8s 1.21 and removed in 1.25 — do not use it.
- Pod Security Admission (PSA) is the replacement — built into K8s 1.25+, no extra install needed.
- Three security levels: **Privileged** (no restrictions), **Baseline** (prevents known privilege escalation), **Restricted** (hardened).
- Applied per namespace via labels — each namespace can have `enforce`, `audit`, or `warn` modes.
- `enforce`: pod is rejected if it violates the policy. `audit`: logged but allowed. `warn`: warning shown.
- Start with `baseline`, move to `restricted` for internet-facing workloads.

### Example — YAML / Commands
```bash
# Label namespace to enforce restricted policy
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest

# Warn on baseline violations in dev namespace
kubectl label namespace dev \
  pod-security.kubernetes.io/warn=baseline

# Test if a pod would pass a policy
kubectl apply --dry-run=server -f pod.yaml

# Check what policy a namespace has
kubectl get namespace production -o yaml | grep pod-security
```

> **Key Insight:** Move all production namespaces to `baseline` minimum. Apply `restricted` for internet-facing services. No privileged containers ever.

---

## Q70: How do you secure `etcd`?
- Enable TLS: `etcd` must only accept TLS connections. Configure `--cert-file`, `--key-file`, `--trusted-ca-file`.
- Mutual TLS: enable `--client-cert-auth` so `etcd` rejects clients without a valid certificate.
- Restrict access: firewall `etcd` port (`2379`) — only `kube-apiserver` should reach `etcd`. No other services.
- Encryption at rest: use `EncryptionConfiguration` on the API server — AES-GCM for `etcd` Secrets.
- Regular backups: snapshot daily, store in an encrypted S3 bucket, test restores monthly.
- Dedicated nodes: run `etcd` on separate nodes, not co-located with application workloads.

### Example — YAML / Commands
```yaml
# Enable etcd encryption at rest (API server flag)
# --encryption-provider-config=/etc/kubernetes/encryption.yaml

# encryption.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: [secrets]
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-32-byte-key>
      - identity: {}
```
```bash
# Verify secrets are encrypted in etcd
ETCDCTL_API=3 etcdctl get /registry/secrets/default/my-secret \
  --print-value-only | hexdump -C | head
# Should show garbled (encrypted) data
```

> **Key Insight:** `etcd` contains ALL cluster secrets. Encrypt it at rest. Firewall it. Back it up. These are non-negotiable in production.