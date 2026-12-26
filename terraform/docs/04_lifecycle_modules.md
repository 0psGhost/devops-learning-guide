# 04. Lifecycle & Modules

[⬅ Previous: State & Backends](03-state-and-backends.md) | [Back to README](../README.md) | [Next: Security, HCP & Scenarios ➡](05-security-hcp-and-scenarios.md)

---

### Implicit vs. Explicit Dependencies
- **Implicit (Preferred):** Terraform automatically detects dependencies when one resource references another (e.g., `aws_instance.web.id`).
- **Explicit (`depends_on`):** Only use when there is a hidden dependency Terraform cannot see in your code.

### The `lifecycle` Block
Customize how Terraform creates, updates, or destroys a resource:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true      # Create new one before deleting old one
    prevent_destroy       = true      # Block accidental deletion
    ignore_changes        = [tags]    # Ignore external edits to tags
  }
}
```

### Importing & Renaming Without Deleting
- **Import existing resource (Terraform 1.5+):**
  ```hcl
  import {
    to = aws_instance.web
    id = "i-1234567890abcdef0"
  }
  ```
- **Rename a resource or move it to a module safely (Terraform 1.1+):**
  ```hcl
  moved {
    from = aws_instance.old_name
    to   = aws_instance.new_name
  }
  ```
- **Force rebuild a broken resource:** `terraform apply -replace=aws_instance.web`
- **Refresh state only (no cloud changes):** `terraform apply -refresh-only`

### Provisioners (Avoid if Possible!)
Provisioners (`local-exec`, `remote-exec`, `file`) run scripts on machines during creation. Use them only as a **last resort**—prefer `user_data`, Packer images, or Ansible instead.

### Modules
Any folder containing `.tf` files is a module. Modules keep your code clean and reusable (DRY).
- **Parent → Child:** Pass values in via `variables`.
- **Child → Parent:** Return values out via `outputs`.
- **Always pin versions** for remote modules from the [Terraform Registry](https://registry.terraform.io) or Git.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = "my-vpc"
  cidr    = "10.0.0.0/16"
}
```

### Multi-Region / Multi-Account Setup
Use provider `alias` blocks (and `assume_role` for different AWS accounts):

```hcl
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