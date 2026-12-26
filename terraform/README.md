# Terraform Associate Study Guide & Interview Q&A 🚀

A simple, beginner-friendly guide to **HashiCorp Terraform**. Every concept is explained in plain English with easy examples, split into bite-sized files so you can learn step by step.

> **Disclaimer:** Terraform and the certification exam change over time. Always double-check the latest commands and best practices in the [Official HashiCorp Documentation](https://developer.hashicorp.com/terraform/docs). This guide is for learning and interview prep only.

---

## 📚 Step-by-Step Learning Files

Click any link below to jump into a short, easy lesson with real code examples:

| # | Topic File | What You Will Learn |
| :--- | :--- | :--- |
| **01** | [Basics & Core CLI](docs/01_basics_core_cli.md) | IaC, Terraform vs Ansible, core workflow (`init`, `plan`, `apply`), and essential CLI commands. |
| **02** | [HCL, Variables & Loops](docs/02_hcl_variables_and_loops.md) | Providers, `resource` vs `data`, variables, outputs, locals, functions, `count` vs `for_each`, and `dynamic` blocks. |
| **03** | [State & Backends](docs/03_state_and_backends.md) | What state is, remote S3 + DynamoDB locking, workspaces, `terraform_remote_state`, and `terraform state` commands. |
| **04** | [Lifecycle & Modules](docs/04_lifecycle_and_modules.md) | Dependencies, `lifecycle` rules, `import`, `moved` blocks, reusable modules, and multi-account setups. |
| **05** | [Security, HCP & Scenarios](docs/05_security_hcp_and_scenarios.md) | HCP Terraform, secrets, tagging, testing, debugging (`TF_LOG`), drift recovery, and GitOps CI/CD. |

---

## ⚡ Quick Decision Guide

| When you need to... | Use this |
| :--- | :--- |
| Create multiple similar resources safely | `for_each` |
| Create N simple identical copies | `count` |
| Rename a resource without deleting it | `moved` block |
| Accept manual/external changes to an attribute | `ignore_changes` |
| Replace a resource with zero downtime | `create_before_destroy` |
| Force rebuild a broken resource | `terraform apply -replace=ADDRESS` |
| Share outputs across separate state files | `terraform_remote_state` |
| Update state file to match reality (no cloud changes) | `terraform apply -refresh-only` |
| Stop managing a resource without deleting it | `terraform state rm` |
| Bring an existing cloud resource into Terraform | `terraform import` or `import {}` block |

---

## 🏆 Golden Rules to Remember

1. **Commit** `.terraform.lock.hcl` to Git.
2. **Never commit** `.terraform/` or `*.tfstate*` files to Git.
3. **Always** use remote state with locking when working in a team.
4. **Always** pin provider and module versions.
5. **Always** review `terraform plan` before running `apply`.

*Good luck with your Terraform Associate certification and interviews!* 🎉
