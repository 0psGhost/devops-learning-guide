# 03. State & Backends

[⬅ Previous: HCL, Variables & Loops](02-hcl-variables-and-loops.md) | [Back to README](../README.md) | [Next: Lifecycle & Modules ➡](04-lifecycle-and-modules.md)

---

### What is Terraform State?
By default, Terraform creates `terraform.tfstate` (a JSON file). It acts as Terraform's **memory**—mapping your code to the real cloud resource IDs.
> **Warning:** State files can contain passwords and secret keys. **Never commit `.tfstate` files to Git.**

### Remote Backends & State Locking
For teams, store your state in the cloud (S3, Azure Blob, GCS, HCP Terraform) and turn on **state locking** so two people cannot run `apply` at the exact same time.

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### Migrating Local State to S3
1. Add the `backend "s3"` block above to your code.
2. Run `terraform init`.
3. Terraform will ask to copy your local state to S3—type `yes`.

### Workspaces
Workspaces let you have multiple separate states (e.g., `dev`, `staging`) for one code folder.
- **CLI Workspaces:** Simple state separation (`terraform workspace new staging`).
- **HCP Terraform Workspaces:** Full environments with separate variables, run history, and permissions.

### Sharing Outputs Between States
Use `terraform_remote_state` to read outputs from another team's state file:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-terraform-state"
    key    = "network/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_instance" "app" {
  subnet_id = data.terraform_remote_state.network.outputs.public_subnet_id
}
```

### Useful `terraform state` Commands
```bash
terraform state list                  # See all tracked resources
terraform state show aws_instance.web # See details of one resource
terraform state mv old_name new_name  # Rename in state
terraform state rm aws_instance.old   # Stop managing without deleting in cloud
```