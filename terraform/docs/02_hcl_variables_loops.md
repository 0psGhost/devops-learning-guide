# 02. HCL, Variables & Loops

[⬅ Previous: Basics & CLI](01-basics-and-cli.md) | [Back to README](../README.md) | [Next: State & Backends ➡](03-state-and-backends.md)

---

### 1. Providers & Version Pinning
A **provider** is a plugin that translates your Terraform code into API calls for AWS, Azure, Google Cloud, Kubernetes, etc. Always pin your Terraform CLI version (`required_version`) and provider versions so your team doesn't get surprised by breaking updates.

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0" # Allows 5.x updates, blocks breaking 6.0
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```
> **Note:** Running `terraform init` creates **`.terraform.lock.hcl`** (pins exact versions—**commit this to Git**) and **`.terraform/`** (local plugin cache—**add to `.gitignore`**).

### 2. `resource` vs. `data` Source
- **`resource`:** Creates, updates, and deletes a **new** cloud object.
- **`data`:** Only **reads** information about something that already exists in the cloud.

```hcl
# Read the latest Ubuntu AMI ID from AWS (read-only)
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

# Create a new server using that AMI
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

### 3. Variables, Validation, Outputs & Locals
- **`variable`:** Inputs that make your code reusable. You can add `validation` rules to catch bad inputs early.
- **`locals`:** Gives a short, reusable name to a repeated expression (keeps code DRY).
- **`output`:** Prints useful values after `apply` (like an IP address or database endpoint).

```hcl
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

locals {
  name_prefix = "myapp-${var.environment}"
}

output "server_public_ip" {
  value = aws_instance.web.public_ip
}
```
**How to pass variables:** `.tfvars` files (`-var-file="prod.tfvars"`), CLI flag (`-var="environment=prod"`), or environment variable (`export TF_VAR_environment=prod`).

### 4. `count` vs. `for_each`
- **`count`:** Creates resources indexed by numbers (`[0]`, `[1]`, `[2]`). Best only for simple, identical copies.
- **`for_each`:** Creates resources indexed by stable names/keys (`["api"]`, `["worker"]`). **Preferred** in real projects.

### 5. Dynamic Blocks
Use `dynamic` blocks when you need to generate repeated nested blocks (like multiple firewall `ingress` rules) from a list or map instead of copy-pasting the block 10 times.

---

## Real-Time Scenarios & Solutions

### Scenario 1: Why `count` can accidentally destroy production servers
**Situation:** You created 3 EC2 servers using `count` and a list: `["alpha", "beta", "gamma"]`.
- `aws_instance.app[0]` = `alpha`
- `aws_instance.app[1]` = `beta`
- `aws_instance.app[2]` = `gamma`

Later, your team retires **`alpha`** and removes it from the list, leaving `["beta", "gamma"]`.

**What goes wrong with `count`:**
The list shifts! Terraform now thinks `[0]` should be `beta`, `[1]` should be `gamma`, and `[2]` should be deleted. It ends up modifying/recreating **all three servers** instead of just deleting `alpha`.

**The Fix (`for_each`):**
```hcl
variable "servers" {
  type    = set(string)
  default = ["alpha", "beta", "gamma"]
}

resource "aws_instance" "app" {
  for_each      = var.servers
  ami           = "ami-123456"
  instance_type = "t3.micro"

  tags = {
    Name = each.key
  }
}
```
Now each server has a permanent key (`aws_instance.app["alpha"]`). Removing `"alpha"` only destroys `"alpha"`—`beta` and `gamma` are completely untouched!

---

### Scenario 2: Managing 10 firewall ports without copy-pasting
**Situation:** Security gives you a list of ports (`80`, `443`, `8080`, etc.) to open on a Security Group. Instead of writing 10 identical `ingress {}` blocks, you use a `dynamic` block:

```hcl
variable "allowed_ports" {
  type    = list(number)
  default = [80, 443, 8080]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.allowed_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```
Whenever a new port is needed, you just add one number to `allowed_ports`.