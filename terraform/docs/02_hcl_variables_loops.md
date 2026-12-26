# 02. HCL, Variables & Loops

[⬅ Previous: Basics & CLI](01-basics-and-cli.md) | [Back to README](../README.md) | [Next: State & Backends ➡](03-state-and-backends.md)

---

### Providers & `required_version`
A **provider** is a plugin that lets Terraform talk to a cloud API (like AWS, Azure, or Google Cloud). Pinning versions ensures everyone on your team uses the same setup.

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

### `resource` vs. `data` Source
- **`resource`:** Creates, updates, and manages a **new** object.
- **`data`:** Only **reads** existing information (never modifies anything).

```hcl
# Read an existing Ubuntu image ID
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

# Create a new server using that image
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

### Variables, Outputs, and Locals
- **`variable`:** Inputs that let you reuse code across environments (`dev`, `prod`). Can include validation rules.
- **`output`:** Displays useful values after `apply` (like a server's IP).
- **`locals`:** Gives a short name to a repeated expression.

```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Must be dev, staging, or prod."
  }
}

locals {
  name_prefix = "myapp-${var.environment}"
}

output "server_ip" {
  value = aws_instance.web.public_ip
}
```
> **Passing variables:** Use `.tfvars` files (`terraform apply -var-file="prod.tfvars"`), CLI flags (`-var`), or environment variables (`TF_VAR_name`).

### Loops: `count` vs. `for_each`
- **`count`:** Uses numbers (`[0]`, `[1]`). Good for identical copies, **risky** if you remove an item from the middle of a list.
- **`for_each`:** Uses stable names/keys. **Preferred** because deleting one item only deletes that exact item.

```hcl
resource "aws_instance" "web" {
  for_each      = toset(["web1", "web2", "web3"])
  ami           = "ami-123456"
  instance_type = "t3.micro"
  tags = {
    Name = each.key
  }
}
```

### Dynamic Blocks
Use `dynamic` blocks to automatically generate repeated nested blocks (like multiple firewall rules) from a list.

### Useful Local Files & Paths
- **`.terraform.lock.hcl`** — Pins exact provider versions. **Commit this to Git.**
- **`.terraform/`** — Temporary plugin cache. **Add to `.gitignore`.**
- **`path.module`** — Path to the current module folder (use this most often for templates/scripts).