# 05. Security, HCP & Scenarios

[⬅ Previous: Lifecycle & Modules](04-lifecycle-and-modules.md) | [Back to README](../README.md)

---

### HCP Terraform (formerly Terraform Cloud)
HashiCorp's managed platform for teams. Key benefits:
- Remote state + locking out of the box.
- Remote runs (`plan`/`apply` run in the cloud, not on laptops).
- Git integration (auto-plan on Pull Requests).
- **Policy as Code (Sentinel / OPA):** Automatically enforce rules like *"no public S3 buckets"* or *"must have cost tags"*.

### Handling Secrets Safely
- Mark variables and outputs with `sensitive = true` so Terraform hides them in terminal output.
- **Remember:** Values are *still* stored in plain text inside the state file! Always encrypt your backend and limit access.
- Never hard-code passwords in `.tf` files. Fetch them from AWS Secrets Manager, Vault, or SSM, or generate them with `random_password`.

### Enforcing Tags Everywhere
1. Add `default_tags` inside your AWS `provider` block.
2. Require a `tags` variable in your modules.
3. Enforce tags in CI/CD using Policy as Code (Sentinel/OPA).

### Testing & `check` Blocks
- **Static checks:** `terraform validate` and `tflint`.
- **`check` block (Terraform 1.5+):** Assertions that run after a plan to verify real resource attributes (e.g., checking health checks exist).
- **Automated tests:** `terraform test` (native, 1.6+) or Terratest (Go).

---

### Real-World Scenarios & Troubleshooting

- **How do I debug errors?**
  ```bash
  export TF_LOG=TRACE
  export TF_LOG_PATH=terraform.log
  terraform plan
  ```
- **What if someone changes a resource manually in the cloud (Drift)?**
  The next `terraform plan` detects it. Run `apply` to revert it, or update your code to accept the manual change.
- **What if `terraform apply` fails halfway?**
  There is **no automatic rollback**. What succeeded stays in the state file. Fix the error and run `apply` again.
- **How do I recover a lost/corrupted state file?**
  Restore a previous version from your remote backend's versioning/backups. If none exists, re-import resources with `terraform import`.
- **What if I get a circular dependency error?**
  Resource A depends on B, and B depends on A. Redesign the architecture to break the loop.
- **How does a GitOps CI/CD pipeline work?**
  1. Open a Pull Request → CI runs `fmt`, `validate`, security scans (Checkov/tfsec), and `plan`.
  2. Team reviews the plan on the PR.
  3. Merge to `main` → CI runs `apply` (with manual approval for production).