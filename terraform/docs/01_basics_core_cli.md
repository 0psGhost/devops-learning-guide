# 01. Basics & Core CLI

[⬅ Back to README](../README.md) | [Next: HCL, Variables & Loops ➡](02-hcl-variables-and-loops.md)

---

### What is Infrastructure as Code (IaC)?
Instead of clicking buttons in a cloud console (like AWS or Azure) to create servers, you write code files that describe what you want.
- **Why it's great:** Fewer human mistakes, version control in Git, easy to copy setups (`dev` → `prod`), and easy team reviews.

### What is Terraform?
Terraform is an open-source IaC tool by HashiCorp. You describe your **desired end state** (declarative style), and Terraform figures out how to build, update, or delete your cloud resources to match.

### Terraform vs. Ansible / Puppet
- **Terraform** = **Builds** infrastructure (servers, networks, databases).
- **Ansible / Puppet** = **Configures** software inside servers that already exist (installs apps, updates OS settings).

---

### The Core Workflow
1. **Write** your `.tf` files.
2. **Plan** to preview what Terraform will do.
3. **Apply** to actually build or change the cloud resources.

```bash
# 1. Prepare the folder (download plugins & set up state)
terraform init

# 2. Format code neatly & check for typos
terraform fmt -recursive
terraform validate

# 3. Preview changes safely (dry run)
terraform plan -out=tfplan

# 4. Build the infrastructure
terraform apply tfplan

# 5. Delete everything Terraform built (be careful!)
terraform destroy
```

### Bonus Helpful Commands
- `terraform console` — Opens an interactive shell to test functions and inspect values.
- `terraform graph` — Outputs a visual map of how your resources depend on each other.
- `terraform apply -auto-approve` — Skips the "yes" confirmation prompt (use only in automated CI/CD pipelines).