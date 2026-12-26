# 01. Basics & Core CLI

[⬅ Back to README](../README.md) | [Next: HCL, Variables & Loops ➡](02-hcl-variables-and-loops.md)

---

### 1. What is Infrastructure as Code (IaC)?
Traditionally, setting up cloud servers meant logging into the AWS/Azure/GCP web console and clicking through dozens of menus. This is slow, hard to repeat, and easy to mess up.

**Infrastructure as Code (IaC)** means writing machine-readable code files to create and manage your servers, networks, and databases instead of clicking buttons. Because your infrastructure is now just code, you can:
- Store it in **Git** to track who changed what and when.
- Review changes with **Pull Requests** before they hit production.
- Reuse the exact same blueprint for `dev`, `staging`, and `prod`.

### 2. What is Terraform?
**Terraform** is an open-source IaC tool created by HashiCorp. It uses a **declarative** approach: you describe the *end result* you want (e.g., "I want 2 web servers in `us-east-1`"), and Terraform figures out the exact steps needed to build, update, or delete resources to match.

### 3. Terraform vs. Ansible / Puppet
Teams often get confused about which tool to use:
- **Terraform (Provisioning):** Creates, updates, and destroys cloud infrastructure (VPCs, EC2 servers, RDS databases, load balancers).
- **Ansible / Puppet (Configuration Management):** Connects to servers that *already exist* to install software, update OS packages, and configure application files.

> **In real jobs:** Companies often use **both**—Terraform builds the empty servers, and Ansible installs Nginx/Docker/apps on them.

### 4. The Core Workflow & Essential Commands
Every Terraform task follows the **Write → Plan → Apply** loop:

```bash
# 1. Initialize the directory (downloads cloud plugins & sets up state)
terraform init

# 2. Format code neatly & check for syntax mistakes
terraform fmt -recursive
terraform validate

# 3. Dry-run: preview exactly what will be created, changed, or destroyed
terraform plan -out=tfplan

# 4. Execute the saved plan to build real cloud resources
terraform apply tfplan

# 5. Destroy all resources managed by this folder (use with extreme caution!)
terraform destroy
```

Other helpful commands:
- `terraform console` — Opens an interactive terminal to test expressions and functions.
- `terraform graph` — Generates a dependency diagram in DOT format.

---

## Real-Time Scenarios & Solutions

### Scenario 1: Spinning up an identical Staging environment in minutes
**Situation:** Your company's production app runs on AWS (a VPC, 2 subnets, 1 load balancer, and 3 web servers). A client asks for a separate **Staging** environment by tomorrow to test a major release.

**Without Terraform:** An engineer spends hours manually clicking through AWS, forgets one security group rule, and staging doesn't match production.

**With Terraform:**
1. You copy your environment variable file: `cp prod.tfvars staging.tfvars`.
2. You change just the environment name and server size inside `staging.tfvars`.
3. You run:
   ```bash
   terraform plan -var-file="staging.tfvars" -out=staging.plan
   terraform apply staging.plan
   ```
4. Within minutes, you have an exact, error-free clone of production.

---

### Scenario 2: Reviewing changes safely before a Friday deploy
**Situation:** You need to update a firewall rule in production. You are worried that your change might accidentally delete and recreate the production web server.

**Solution:** Never run `terraform apply` blindly! First run:
```bash
terraform plan -out=fw.tfplan
```
Look at the symbols in the output:
- `+` (green) = **create**
- `~` (yellow) = **update in-place** (safe, no downtime)
- `-` (red) = **destroy**
- `-/+` (red/green) = **destroy and recreate** (danger! investigate first)

Because you saved the plan with `-out=fw.tfplan`, running `terraform apply fw.tfplan` guarantees Terraform executes *only* the exact changes you reviewed.