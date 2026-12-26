# 4. Configuration & Storage (Q35 – Q44)

[← Back to README](../README.md)

---

## Q35: What are ConfigMaps?
- ConfigMap stores non-sensitive configuration data as key-value pairs or files.
- Decouples config from the container image — change config without rebuilding and redeploying the image.
- Can store: simple key-value pairs, entire config files (`nginx.conf`, `application.yaml`), feature flags.
- Inject into pods as: environment variables, command-line arguments, or volume-mounted files.
- Changing a ConfigMap does NOT automatically update running pods using env vars — requires pod restart.
- Volume-mounted ConfigMaps auto-update inside running pods after ~1 minute (but app must re-read the file).

### Example — YAML / Commands
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  LOG_LEVEL: info
  config.yaml: |
    database:
      host: postgres-svc
      port: 5432
    cache:
      ttl: 300
---
# Use as env vars
envFrom:
  - configMapRef:
      name: app-config

# Use as mounted file
volumes:
  - name: config
    configMap:
      name: app-config
```

> **Key Insight:** ConfigMap change + `kubectl rollout restart deployment/my-app` = safest way to apply config changes to all pods.

---

## Q36: What are Secrets?
- Secrets store sensitive data: passwords, API keys, TLS certificates, tokens.
- Stored base64-encoded in `etcd` — base64 is NOT encryption. Enable encryption at rest for real security.
- Types: `Opaque` (generic), `kubernetes.io/dockerconfigjson` (image pull secret), `kubernetes.io/tls` (TLS certs).
- Like ConfigMaps but: not shown in `kubectl describe` by default, can be encrypted at rest, RBAC restricted.
- Inject as env vars or volume-mounted files — volume mounts are safer (less likely to appear in logs).
- For production: use External Secrets Operator + AWS Secrets Manager or HashiCorp Vault.

### Example — YAML / Commands
```bash
# Create secret from CLI
kubectl create secret generic db-secret \
  --from-literal=DB_PASSWORD=mysecretpass \
  --from-literal=DB_USER=admin

# Image pull secret for private registry
kubectl create secret docker-registry my-registry \
  --docker-server=myrepo.io \
  --docker-username=user \
  --docker-password=pass
```
```yaml
# Use in pod as env var
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: DB_PASSWORD
```

> **Key Insight:** Secrets in plain K8s are just base64. Use External Secrets Operator + Vault or AWS SM for real secret management.

---

## Q37: Difference between ConfigMap and Secret?
- **ConfigMap**: for non-sensitive data — feature flags, URLs, log levels, config files. Stored as plain text.
- **Secret**: for sensitive data — passwords, tokens, certs. Stored base64-encoded in `etcd`.
- Secrets are redacted in `kubectl describe` output. ConfigMap values are visible.
- Secrets can be encrypted at rest using `EncryptionConfiguration`. ConfigMaps cannot.
- Both can be used as env vars or volume mounts. The API is nearly identical.
- RBAC tip: restrict Secret read access to only the pods/humans that need them. ConfigMaps are usually open.

### Example — YAML / Commands
```bash
# ConfigMap: visible in plain text
kubectl get configmap app-config -o yaml

# Secret: value is base64 encoded (not encrypted!)
kubectl get secret db-secret -o yaml

# Decode a secret value
kubectl get secret db-secret \
  -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode

# Enable encryption at rest (add to API server)
# --encryption-provider-config=/etc/kubernetes/encryption.yaml

# Who can read secrets? (audit RBAC)
kubectl auth can-i get secrets --as dev-user -n prod
```

> **Key Insight:** Golden rule: ConfigMap = config. Secret = credentials. Never put passwords in ConfigMaps. Never commit secrets to git.

---

## Q38: How to inject environment variables into Pods?
- Method 1 — Direct value: hardcode in `env: - name: KEY value: VALUE` (for static non-sensitive values).
- Method 2 — From ConfigMap key: use `valueFrom.configMapKeyRef` to pull a specific key.
- Method 3 — From Secret key: use `valueFrom.secretKeyRef` to pull a specific secret key.
- Method 4 — Entire ConfigMap as env: use `envFrom.configMapRef` to inject all keys as env vars.
- Method 5 — Entire Secret as env: use `envFrom.secretRef` to inject all secret keys as env vars.
- Downward API: inject pod's own metadata name, namespace, node, resource limits as env vars.

### Example — YAML / Commands
```yaml
containers:
  - name: app
    image: my-app:v1
    env:
      - name: APP_ENV
        value: production # direct value
      - name: DB_HOST
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: DB_HOST # from ConfigMap
      - name: DB_PASS
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: password # from Secret
      - name: POD_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.name # Downward API
    envFrom:
      - configMapRef:
          name: feature-flags # all CM keys as env
```

> **Key Insight:** Env var changes require pod restart. Volume-mounted ConfigMaps auto-update. Prefer mounts for frequently changing config.

---

## Q39: What is Persistent Volume (PV)?
- A PV is a piece of storage in the cluster — provisioned by an admin or dynamically by a StorageClass.
- It is a cluster-scoped resource with its own lifecycle independent of any pod.
- Backed by real storage: AWS EBS, GCP PD, Azure Disk, NFS, Ceph, iSCSI, local disk.
- Access modes: `ReadWriteOnce` (RWO — one node), `ReadOnlyMany` (ROX), `ReadWriteMany` (RWX — needs NFS/EFS).
- Reclaim policy: `Delete` (PV deleted when PVC deleted), `Retain` (PV kept for manual recovery).
- Phase states: `Available` → `Bound` (when a PVC claims it) → `Released` → `Deleted`.

### Example — YAML / Commands
```yaml
# Manual PV (rarely needed — use dynamic provisioning instead)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: fast-ssd
  awsElasticBlockStore:
    volumeID: vol-0123456789
    fsType: ext4
```
```bash
# Check PV status
kubectl get pv
kubectl describe pv my-pv
```

> **Key Insight:** Never create PVs manually in cloud environments — use StorageClass with dynamic provisioning. Manual PVs are admin burden.

---

## Q40: What is Persistent Volume Claim (PVC)?
- A PVC is a request for storage by a user or pod — like ordering a disk from a catalog.
- Namespace-scoped: a PVC belongs to a namespace, a PV is cluster-scoped.
- User specifies: size (`10Gi`), access mode (`RWO`), and optionally a `StorageClass`.
- K8s finds a matching PV and binds the PVC to it. The pod then uses the PVC as a volume.
- Once bound, the PVC and PV are locked together — no other pod can claim the same PV (for RWO).
- StatefulSet uses `volumeClaimTemplates` to create one PVC per pod automatically.

### Example — YAML / Commands
```yaml
# PVC requesting 10Gi from gp3 StorageClass
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```
```bash
# Check PVC binding status
kubectl get pvc -n production
# STATUS should be Bound
kubectl describe pvc db-data # Pending means no matching PV
```

> **Key Insight:** PVC stuck in Pending: StorageClass doesn't exist, or provisioner has no permission, or wrong access mode.

---

## Q41: Difference between PV and PVC?
- **PV**: the actual storage resource — cluster-scoped, created by admin or dynamic provisioner.
- **PVC**: a claim/request for storage — namespace-scoped, created by developers or StatefulSets.
- Analogy: PV is a physical disk drive in a server rack. PVC is the ticket to mount that drive.
- K8s binds a PVC to a suitable PV based on: requested size, access mode, and StorageClass.
- A PV can only be bound to ONE PVC at a time (for RWO mode).
- Relationship is permanent until the PVC is deleted — even if the pod is deleted, PVC and PV stay.

### Example — YAML / Commands
```bash
# See PVs and their binding status
kubectl get pv
# CLAIM column shows which PVC is bound

# See PVCs and their status
kubectl get pvc -A
# STATUS: Bound = good, Pending = problem

kubectl describe pvc db-data | grep 'Volume:'
kubectl get pv $(kubectl get pvc db-data -o jsonpath='{.spec.volumeName}')
```

> **Key Insight:** Always use dynamic provisioning. Create a PVC and let StorageClass handle the PV. Never manually create PVs in the cloud.

---

## Q42: What is StorageClass?
- StorageClass defines the type of storage — disk tier, provisioner, replication, reclaim policy.
- Enables dynamic provisioning: a PV is automatically created when a PVC is submitted.
- Each cloud has its own provisioner: `ebs.csi.aws.com` (AWS), `pd.csi.storage.gke.io` (GCP).
- Parameters control disk options: type (`gp2`, `gp3`, `io1` for AWS EBS), encrypted, throughput.
- `reclaimPolicy`: `Delete` (disk auto-deleted on PVC delete) or `Retain` (disk kept for recovery).
- `volumeBindingMode: WaitForFirstConsumer` waits for a pod to be scheduled before provisioning disk in the right AZ.

### Example — YAML / Commands
```yaml
# AWS EBS gp3 StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
  annotations:
    storageclass.kubernetes.io/is-default-class: 'true'
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: 'true'
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```
```bash
# List available StorageClasses
kubectl get storageclass
kubectl get sc
```

> **Key Insight:** Set `volumeBindingMode: WaitForFirstConsumer` — prevents EBS volumes being created in the wrong AZ and causing Pending PVCs.

---

## Q43: What is dynamic provisioning?
- Dynamic provisioning auto-creates PVs on-demand when a PVC is submitted — no admin pre-work.
- Before dynamic provisioning: admins had to manually create PVs in advance. Not scalable.
- The StorageClass provisioner (e.g. AWS EBS CSI Driver) calls the cloud API to create the actual disk.
- Flow: PVC created → StorageClass provisioner creates real disk → PV object created → PVC binds to PV.
- `reclaimPolicy`: `Delete` = disk is deleted when PVC is deleted. `Retain` = disk survives for manual recovery.
- Always use dynamic provisioning in cloud environments. Static PVs are for on-prem with NFS/Ceph.

### Example — YAML / Commands
```yaml
# Enable dynamic provisioning: just set the storageClassName
# and submit a PVC — no admin action needed
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: auto-pvc
spec:
  storageClassName: fast-ssd # triggers dynamic provisioning
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 50Gi
```
```bash
# Watch the PV appear automatically
kubectl get pvc auto-pvc -w
kubectl get pv # new PV appears after a few seconds
```

> **Key Insight:** Dynamic provisioning is cloud-native storage. Set a good default StorageClass and developers never think about disks again.

---

## Q44: How do you mount storage in Pods?
- Declare volumes in `spec.volumes` (what storage to use), mount them in `spec.containers.volumeMounts` (where).
- Volume types: `persistentVolumeClaim` (PVC), `configMap`, `secret`, `emptyDir` (temp), `hostPath` (node disk).
- `emptyDir`: created when pod starts, deleted when pod dies. Good for temp files, caches, shared memory.
- `hostPath`: mounts a path from the host node — avoid in production, breaks pod portability.
- Multiple containers in a pod can mount the same volume — used for sidecars to read app logs.
- `subPath`: mount a single file or subdirectory from a volume instead of the whole volume.

### Example — YAML / Commands
```yaml
spec:
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: db-data
    - name: config
      configMap:
        name: app-config
    - name: tmp
      emptyDir: {}
  containers:
    - name: app
      image: my-app:v1
      volumeMounts:
        - name: data
          mountPath: /var/data
        - name: config
          mountPath: /etc/app
          readOnly: true
        - name: tmp
          mountPath: /tmp/cache
```

> **Key Insight:** Always mark ConfigMap/Secret volume mounts as `readOnly: true`. No reason for apps to write to config files.