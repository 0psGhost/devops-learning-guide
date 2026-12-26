# 9. CI/CD & Packaging (Helm) (Q76 – Q80)

[← Back to README](../README.md)

---

## Q76: What is Helm?
- Helm is the package manager for Kubernetes — like `apt` for Ubuntu or `npm` for Node.js.
- Bundles K8s manifests (Deployment, Service, Ingress, etc.) into reusable, versioned packages called **Charts**.
- Manages the full lifecycle: install, upgrade, rollback, uninstall of applications.
- Helm uses Go templating — `values.yaml` provides defaults, and you override at deploy time.
- A **Helm Release** is one installed instance of a chart in the cluster.
- Helm keeps release history — you can rollback to any previous revision in seconds.

### Example — YAML / Commands
```bash
# Install Helm (if not installed)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add a chart repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Search for charts
helm search repo nginx

# Install a release
helm install my-nginx bitnami/nginx \
  --namespace production \
  --create-namespace

# List all releases
helm list -A
```

> **Key Insight:** Helm is the de facto K8s deployment tool. If your team isn't using Helm, you're manually managing YAML chaos.

---

## Q77: What are Helm charts?
- A Helm chart is a directory of files that describe a K8s application — like a package/module.
- `Chart.yaml`: chart metadata — name, version, appVersion, description.
- `values.yaml`: default configuration values that users can override at install time.
- `templates/`: K8s YAML templates using Go template syntax with `{{ .Values.xxx }}` placeholders.
- `_helpers.tpl`: shared template functions and name helpers.
- `charts/`: sub-charts (chart dependencies) — e.g. your app chart depends on a PostgreSQL chart.

### Example — YAML / Commands
```bash
# Create a new chart scaffold
helm create my-app

# Chart structure
# my-app/
#   Chart.yaml       # metadata
#   values.yaml      # default values
#   templates/
#     deployment.yaml # uses {{ .Values.image.tag }}
#     service.yaml
#     ingress.yaml
#     _helpers.tpl    # shared helpers
#   charts/           # dependencies

# Render templates locally (no cluster needed)
helm template my-release ./my-app -f prod-values.yaml

# Lint the chart
helm lint ./my-app
```

> **Key Insight:** Always `helm lint` + `helm template` in CI before merging chart changes. Catch errors before they hit production.

---

## Q78: What is a Helm release?
- A Helm release is a named, deployed instance of a chart in the cluster.
- Same chart can be deployed multiple times as different releases: `my-app-dev`, `my-app-staging`, `my-app-prod`.
- Each release has a revision history — every install, upgrade, or rollback is a new revision.
- Release state is stored as Secrets in the target namespace — Helm reads them to manage the release.
- `helm list` shows all releases: name, namespace, revision, status, chart version, app version.
- `helm history` shows all revisions of a release — useful before rollback.

### Example — YAML / Commands
```bash
# List all releases across all namespaces
helm list -A

# Show detailed release info
helm status my-app -n production

# Show full revision history of a release
helm history my-app -n production

# Get the values used in the current release
helm get values my-app -n production

# Get all Kubernetes manifests of a release
helm get manifest my-app -n production

# Release state is stored as secrets
kubectl get secrets -n production | grep helm
```

> **Key Insight:** `helm history` is your friend before any rollback. Always check what changed between revisions before reverting.

---

## Q79: How do you deploy an app using Helm?
- Step 1: `helm repo add` — add the chart repository.
- Step 2: `helm repo update` — refresh the local chart cache.
- Step 3: `helm show values <chart>` — inspect default values to know what to override.
- Step 4: create your own values file (`prod-values.yaml`) with environment-specific overrides.
- Step 5: `helm install` (first time) or `helm upgrade --install` (idempotent — works for both).
- Step 6: `helm status` to verify, `kubectl get pods` to watch pods start.

### Example — YAML / Commands
```bash
# Full deploy workflow
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Inspect defaults
helm show values ingress-nginx/ingress-nginx > defaults.yaml

# Install with custom values
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  -f prod-values.yaml \
  --atomic \
  --timeout 5m

# Verify
helm status ingress-nginx -n ingress-nginx
kubectl get pods -n ingress-nginx
```

> **Key Insight:** Use `--atomic` in CI/CD — if any pod fails to become ready, Helm automatically rolls back to the previous release.

---

## Q80: How do you rollback a Helm release?
- `helm rollback` reverts a release to a previous revision — fast because K8s manifests are re-applied.
- Check `helm history` before rolling back — find the revision you want to go back to.
- `helm rollback` without a revision number goes back to the previous revision (one step back).
- Rollback creates a new revision number — does not erase history.
- After rollback: `helm status` and `kubectl get pods` to confirm the previous version is running.
- For failed releases: if `--atomic` was used, rollback happens automatically on failure.

### Example — YAML / Commands
```bash
# See revision history
helm history my-app -n production

# Rollback to previous revision
helm rollback my-app -n production

# Rollback to specific revision
helm rollback my-app 3 -n production

# Watch rollback progress
helm status my-app -n production
kubectl rollout status deployment/my-app -n production

# After rollback, verify
kubectl get pods -n production
kubectl describe deployment my-app -n production | grep Image
```

> **Key Insight:** Helm rollback is faster than re-deploying. Keep at least 10 revisions (`--history-max=10`) so you can always roll back.