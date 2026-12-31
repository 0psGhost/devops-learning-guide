# Question 3: Enterprise AWS Security Architecture for a FinTech Application

## Question

How would you design an enterprise AWS security architecture for a FinTech application?

---

## Answer: Defense-in-Depth Approach

Since this is a FinTech application handling sensitive financial information, I would follow a **defense-in-depth** security approach, dividing security into:

1. Identity Management
2. Secure CI/CD Authentication
3. Secret Management
4. Storage (S3) Security
5. Encryption
6. Audit Logging
7. Production Access Controls
8. DevSecOps

### 1. IAM and Access Management
- Implement **least-privilege access**.
- Integrate **AWS IAM Identity Center** with the company's identity provider (IdP).
- Create role-based groups with responsibilities aligned to their duties:
  - Developers
  - L1 Support
  - Administrators
  - Security Team
- Enforce **MFA** and **short-lived sessions**.
- For application workloads, assign **separate IAM roles** to individual services instead of sharing a single role across all services.

### 2. Secure CI/CD Authentication
- Eliminate permanent AWS access keys from **GitLab CI/CD**.
- Configure **GitLab OIDC integration with AWS STS**.
- GitLab requests a temporary token and exchanges it with AWS STS to assume a specific IAM role—removing the need to store AWS access keys in GitLab variables.

### 3. Secret Management
- Use **AWS Secrets Manager** to store database credentials, API keys, and application secrets.
- Grant each application permission to access **only the secrets it requires** (e.g., `customer-service` can only access its own database credentials).
- Configure **automatic secret rotation** wherever supported.
- Retrieve secrets securely at runtime rather than hardcoding them in deployment files or Docker images.

### 4. S3 Security
- Disable public access at both the **account and bucket levels**.
- Use **bucket policies** to restrict access to authorized services and IAM roles.
- Enable:
  - **KMS encryption**
  - **Versioning**
  - **TLS-only access**
  - **Object Lock** where required for financial records
- Use **VPC endpoints** for private access where appropriate.

### 5. Encryption
- Use **AWS KMS** for encryption at rest across:
  - RDS
  - S3
  - EBS
  - Secrets Manager
- Use **customer-managed KMS keys (CMKs)** where greater control over key policies and access is required.
- Enforce **TLS** for encryption in transit across application, database, and service-to-service communication.
- Restrict access to KMS keys using least-privilege policies.

### 6. Audit Logging
- Enable **organization-wide, multi-region CloudTrail**.
- Deliver CloudTrail logs from all AWS accounts to a centralized **Log Archive account** instead of storing them in the same account.
- Restrict deletion and modification permissions, and encrypt logs using **KMS**.
- Integrate security events with **Amazon CloudWatch** and a **SIEM** solution for monitoring and alerting.

### 7. Production Access
- Restrict direct production access; developers should not have `AdministratorAccess` in production.
- Route production changes through controlled **CI/CD pipelines** with approval mechanisms.
- Maintain a **break-glass process** for emergency access with strict auditing and alerts.

### 8. DevSecOps
Implement **shift-left security** in GitLab CI/CD:
- **SonarQube** for code quality and static security analysis (SAST).
- **Trivy** for container and dependency vulnerability scanning.
- **Checkov** for scanning Terraform configurations for security misconfigurations.
- Enforce **security gates** during deployment so critical vulnerabilities cannot reach production without an approved exception.

---

## Final Approach

The goal is to implement security at every layer, eliminate permanent credentials, enforce least privilege, protect sensitive data, maintain centralized audit logs, and automate security checks in CI/CD—meeting enterprise and BFSI security requirements without unnecessarily slowing down development teams.

---

## Five Important Concepts to Remember

| # | Area | Core Stack |
| :--- | :--- | :--- |
| 1 | **Human Access** | IAM Identity Center + SAML + MFA |
| 2 | **CI/CD Access** | GitLab OIDC + AWS STS + temporary credentials |
| 3 | **Application Secrets** | Secrets Manager + IAM roles + automatic rotation |
| 4 | **Audit Logging** | Organization CloudTrail + Centralized Log Archive account |
| 5 | **DevSecOps** | SonarQube + Trivy + Checkov + security gates |