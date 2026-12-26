# 04. Lifecycle & Modules

[⬅ Previous: State & Backends](03-state-and-backends.md) | [Back to README](../README.md) | [Next: Security, HCP & Scenarios ➡](05-security-hcp-and-scenarios.md)

---

### 1. Implicit vs. Explicit Dependencies
Terraform builds a dependency graph to create resources in the right order (and destroy them in reverse order).
- **Implicit (Preferred):** Happens automatically when one resource references another (e.g., `subnet_id = aws_subnet.main.id`).
- **Explicit (`depends_on`):** Only use when there is a hidden dependency Terraform cannot see from code references (e.g., an EC2 instance needing an IAM policy to exist before starting up).

### 2. The `lifecycle` Meta-Argument
Customize how Terraform handles create, update, and destroy operations:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true   # Build replacement first, then delete old one
    prevent_destroy       = true   # Block any plan that tries to delete this resource
    ignore_changes        = [tags] # Ignore external changes made to tags
  }
}
```
> **Note:** To force Terraform to rebuild a broken server without changing code, use `terraform apply -replace=aws_instance.web`.

### 3. Importing Existing Resources
If a resource was created manually in AWS before you adopted Terraform, you can bring it under management without recreating it using the declarative **`import` block** (Terraform 1.5+):

```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}
```
Run `terraform plan` and `terraform apply` to record it in state.

### 4. Provisioners (Use as a Last Resort!)
Provisioners (`local-exec`, `remote-exec`, `file`) run scripts on a machine during creation or destruction. HashiCorp recommends **avoiding them** whenever possible because they can fail halfway and break declarative tracking. Prefer `user_data` (cloud-init), Packer images, or Ansible instead.

### 5. Modules
Any directory containing `.tf` files is a **module**. Using modules keeps your code reusable, organized, and easy to share.
- **Parent → Child:** Pass values in using `variables`.
- **Child → Parent:** Share values back out using `outputs`.
- **Always pin versions** when using remote modules from the [Terraform Registry](https://registry.terraform.io) or Git.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = "my-vpc"
  cidr    = "10.0.0.0/16"
}
```

### 6. Multi-Region & Multi-Account Setup
Use multiple `provider` blocks with `alias` (and `assume_role` for different AWS accounts):

```hcl
provider "aws" {
  region = "us-east-1" # Default provider
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_instance" "west_web" {
  provider      = aws.west
  ami           = "ami-xyz"
  instance_type = "t3.micro"
}
```

---

## Real-Time Scenarios & Solutions

### Scenario 1: Renaming a production database resource without downtime
**Situation:** Your code has a production database named `resource "aws_db_instance" "db1"`. A teammate wants to rename it to `resource "aws_db_instance" "orders_db"` for better readability.

**What happens if you just rename the block:** Terraform thinks you *deleted* `db1` and *created* a brand-new `orders_db`. It will propose **destroying your production database!**

**The Safe Fix (`moved` block, Terraform 1.1+):**
1. Rename the resource block in your `.tf` file to `orders_db`.
2. Add a `moved` block right next to it:
   ```hcl
   moved {
     from = aws_db_instance.db1
     to   = aws_db_instance.orders_db
   }
   ```
3. Run `terraform plan`. Terraform recognizes the rename and updates **only the address in the state file**—zero downtime, zero data loss!

---

### Scenario 2: Auto Scaling Group fighting with Terraform
**Situation:** You manage an AWS Auto Scaling Group (ASG) with Terraform and set `desired_capacity = 2`. During peak traffic, AWS Auto Scaling automatically scales it up to `6` servers.

Later that afternoon, someone runs `terraform apply` for an unrelated change. Terraform sees `6` servers instead of `2` and **immediately terminates 4 live servers** during peak traffic!

**The Fix (`ignore_changes`):**
```hcl
resource "aws_autoscaling_group" "app" {
  min_size         = 2
  max_size         = 10
  desired_capacity = 2

  lifecycle {
    ignore_changes = [desired_capacity]
  }
}
```
Now AWS Auto Scaling can freely scale the servers up and down without Terraform fighting it on the next run.