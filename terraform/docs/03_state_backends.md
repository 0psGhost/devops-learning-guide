# 03. State & Backends

[⬅ Previous: HCL, Variables & Loops](02-hcl-variables-and-loops.md) | [Back to README](../README.md) | [Next: Lifecycle & Modules ➡](04-lifecycle-and-modules.md)

---

### 1. What is Terraform State?
When Terraform creates a cloud resource, it writes the resource's real ID, attributes, and metadata into a JSON file called **`terraform.tfstate`**.
- It is Terraform's **source of truth**—without it, Terraform wouldn't know which cloud servers belong to your code.
- **Security Warning:** State files often contain passwords and sensitive attributes in plain text. **Never commit `.tfstate` files to Git.**

### 2. Remote Backends & State Locking
If state lives on one engineer's laptop, nobody else on the team can run Terraform. In real projects, you store state in a **remote backend** (like S3, Azure Blob, GCS, or HCP Terraform) and enable **state locking**.

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/app/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock" # Prevents simultaneous runs
    encrypt        = true                   # Encrypts state at rest
  }
}
```

### 3. Workspaces
Workspaces allow one Terraform configuration to manage multiple independent state files (for example, `dev` and `staging`).
- **CLI Workspaces:** Lightweight (`terraform workspace new staging`, `terraform workspace select dev`).
- **HCP Terraform Workspaces:** Full environments with separate variables, run history, and permissions.

### 4. Sharing Data Across States (`terraform_remote_state`)
Large teams split infrastructure into small state files (e.g., `network` state, `database` state, `app` state). The `app` team can read outputs from the `network` state without touching the network code:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "company-terraform-state"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "app" {
  subnet_id = data.terraform_remote_state.network.outputs.public_subnet_id
}
```

### 5. Inspecting & Editing State (`terraform state`)
```bash
terraform state list                  # List every resource tracked in state
terraform state show aws_instance.web # Show all attributes of one resource
terraform state mv old_addr new_addr  # Rename a resource in state
terraform state rm aws_instance.old   # Stop managing a resource (does NOT delete it in cloud)
```

---

## Real-Time Scenarios & Solutions

### Scenario 1: Two engineers run `terraform apply` at the exact same time
**Situation:** Alice adds an S3 bucket and runs `terraform apply`. At the exact same moment, Bob adds a database and runs `terraform apply` against the same project.

**What happens without locking:** Both read the old state file, make conflicting changes, and overwrite each other's state—potentially corrupting it or losing track of resources.

**What happens WITH S3 + DynamoDB locking:**
1. Alice's run acquires a lock row in DynamoDB.
2. When Bob's run starts 2 seconds later, Terraform checks DynamoDB, sees the lock, and **stops immediately** with a `Lock Error` showing who holds the lock.
3. Bob waits for Alice to finish, pulls the latest changes, and safely runs `apply`.

---

### Scenario 2: Moving from local state to S3 with zero downtime
**Situation:** You built a small project on your laptop using local `terraform.tfstate`. Now 3 more engineers are joining, so you need to move the state to S3 without recreating any cloud servers.

**Step-by-step solution:**
1. Create an encrypted, versioned S3 bucket and a DynamoDB table (with primary key `LockID`).
2. Add the `backend "s3" { ... }` block to your Terraform code.
3. Run `terraform init`.
4. Terraform detects the existing local state and asks: *"Do you want to copy existing state to the new backend?"* Type **`yes`**.
5. Run `terraform plan` to confirm it says **"No changes. Your infrastructure matches the configuration."**
6. Delete the old local `terraform.tfstate` backup once everything is verified and commit the backend block to Git.