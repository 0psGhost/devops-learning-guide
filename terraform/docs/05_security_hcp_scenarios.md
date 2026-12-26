# 05. Security, HCP & Real-World Scenarios

[⬅ Previous: Lifecycle & Modules](04-lifecycle-and-modules.md) | [Back to README](../README.md)

---

### 1. HCP Terraform (formerly Terraform Cloud)
When a team grows, running Terraform from individual laptops becomes risky (different CLI versions, lost plans, unapproved changes, exposed credentials). **HCP Terraform** is HashiCorp's managed platform that solves this by providing:
- **Remote state & locking** out of the box (no need to manually set up S3 + DynamoDB).
- **Remote execution:** `plan` and `apply` run in isolated cloud runners instead of on a developer's laptop.
- **VCS integration:** Automatically runs `terraform plan` whenever someone opens a Pull Request on GitHub/GitLab.
- **Policy as Code (Sentinel / OPA):** Automated guardrails that run *after* the plan and *before* apply to block bad changes (like public S3 buckets or missing cost tags).
- **Variable sets & RBAC:** Share cloud credentials safely across workspaces and control who can approve production applies.

### 2. Handling Secrets Safely
Putting passwords in `.tf` or `.tfvars` files committed to Git is a major security risk.
- Mark sensitive variables and outputs with `sensitive = true` so Terraform hides them from terminal output and CI logs.
- **Important:** Even with `sensitive = true`, the secret value is **still stored in plain text inside the `.tfstate` file**. Always encrypt your remote backend and restrict who can read the state file.
- **Best practice:** Generate passwords dynamically with `random_password` and immediately save them to AWS Secrets Manager / Vault, or read existing secrets using a `data` source.

```hcl
resource "random_password" "db" {
  length  = 24
  special = true
}

resource "aws_db_instance" "main" {
  allocated_storage = 20
  engine            = "postgres"
  instance_class    = "db.t3.micro"
  username          = "admin"
  password          = random_password.db.result
}

output "db_password" {
  value     = random_password.db.result
  sensitive = true
}
```

### 3. Testing, Validation & `check` Blocks
You can test Terraform at three levels:
1. **Static checks:** `terraform validate` (syntax/types) and `tflint` (cloud-specific best practices).
2. **`check` blocks (Terraform 1.5+):** Assertions that run after a plan to verify live infrastructure conditions without blocking everything like a hard error.
3. **Automated tests:** Native `terraform test` (1.6+) with mock providers, or **Terratest** (Go) to spin up and verify real test resources.

```hcl
check "health_check_configured" {
  assert {
    condition     = length(data.aws_lb_target_group.app.health_check) > 0
    error_message = "Target group must have a health check configured!"
  }
}
```

### 4. Debugging Terraform
When a run fails or behaves unexpectedly, enable detailed logging with environment variables:
```bash
export TF_LOG=TRACE          # Most detailed (also: DEBUG, INFO, WARN, ERROR)
export TF_LOG_PATH=tf.log    # Save logs to a file instead of flooding the screen
terraform plan
```

---

## Real-Time Scenarios & Solutions

### Scenario 1: A teammate manually changed a Security Group in AWS
**Situation:** A developer couldn't connect to a server in production, so they logged into the AWS Console and added an inbound rule allowing SSH (`port 22`) from `0.0.0.0/0`. They didn't tell anyone.

**What happens:**
1. The next time you run `terraform plan` (or your CI pipeline runs), Terraform queries the AWS API, compares reality to your `.tf` code, and **detects drift**.
2. Terraform will propose to **remove** that unauthorized `0.0.0.0/0` rule so the cloud matches your code again.

**How to handle it cleanly:**
- **If the manual change was a mistake (most cases):** Run `terraform apply` to revert it back to the secure configuration defined in Git.
- **If the manual change was actually needed:** Update your `.tf` file to match the change, get it reviewed in a Pull Request, and run `terraform apply` (or `terraform apply -refresh-only` to sync state without changing cloud resources).
- **Long-term fix:** Restrict manual console write access in production and run scheduled drift-detection plans in CI/CD.

---

### Scenario 2: `terraform apply` fails halfway through creating 10 resources
**Situation:** You are creating a VPC, subnets, an RDS database, and 7 EC2 instances. Terraform successfully creates the VPC, subnets, and 4 servers, but fails on the RDS database because the chosen database password didn't meet AWS complexity rules.

**What happens:**
- **There is NO automatic rollback in Terraform.**
- The VPC, subnets, and 4 servers stay alive in AWS and are safely recorded in your `terraform.tfstate` file.
- The RDS database and the remaining 3 servers were not created.

**How to recover:**
1. Do not delete the state file or manually delete resources in AWS.
2. Fix the password issue in your configuration (or secrets store).
3. Run `terraform plan` to confirm Terraform only wants to create the missing RDS database and 3 remaining servers.
4. Run `terraform apply` to finish the job.

---

### Bonus: What a GitOps CI/CD Pipeline Looks Like
1. Engineer opens a **Pull Request (PR)** with Terraform changes.
2. CI automatically runs `terraform fmt -check`, `terraform validate`, security scans (`Checkov` / `tfsec`), and `terraform plan`.
3. The plan output is posted as a comment on the PR so the team can review every create/update/destroy line.
4. After approval and **merge to `main`**, CI runs `terraform apply` (with a manual approval gate for production).