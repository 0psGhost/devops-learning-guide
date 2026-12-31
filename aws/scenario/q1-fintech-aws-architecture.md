# Question 1: Design a Highly Available AWS Architecture for a FinTech Application

## Problem Statement & Requirements

Your company is launching a financial technology platform with the following components:

- Angular frontend
- Java Spring Boot microservices
- PostgreSQL database
- Asynchronous processing
- Document storage
- AI-powered features using Amazon Bedrock

**Business Requirements:**

1. Support **100,000 concurrent users**.
2. Provide **99.99% availability**.
3. Encrypt financial information **at rest and in transit**.
4. Survive an **Availability Zone (AZ) failure**.
5. Support **database recovery and disaster recovery (DR)**.
6. **Scale automatically** during traffic spikes.
7. **Optimize infrastructure costs** without compromising security or availability.

---

## Layered Architecture Design

I would divide the application into independent layers so that each component can scale, recover, and evolve separately.

### 1. Frontend Architecture

Use **Amazon S3** and **Amazon CloudFront** to deliver the Angular application:

- Host Angular static files in a **private S3 bucket**.
- Use **CloudFront** as the CDN to serve content globally with low latency.
- Configure **Origin Access Control (OAC)** so users cannot access the S3 bucket directly.
- Attach **AWS WAF** to protect against common web attacks.
- Use **AWS Certificate Manager (ACM)** for SSL/TLS certificates.

*Benefit:* Reduces latency and eliminates the need to maintain frontend application servers.

### 2. Backend Architecture (ECS Fargate vs. EKS)

Evaluate **ECS Fargate** and **EKS** based on workload needs:

- Prefer **ECS Fargate** if the application mainly uses AWS services and consists of conventional Spring Boot microservices, as it reduces operational overhead.
- Consider **EKS** if you need Kubernetes-specific capabilities, GPU workload scheduling, a service mesh, or greater portability.

**If using EKS:**
- Deploy workloads across **three Availability Zones**.
- Use **Karpenter** for automatic node provisioning.
- Use separate **CPU and GPU node pools**.
- Apply **labels, taints, and tolerations** for workload isolation.
- Use **HPA (Horizontal Pod Autoscaler)** for pod-level scaling.
- Use **Cluster Autoscaler** or **Karpenter** for node-level scaling.

**If using ECS:**
- Deploy ECS services across **multiple AZs**.
- Use an **Application Load Balancer (ALB)** for traffic distribution.
- Configure **ECS Service Auto Scaling** based on CPU, memory, and request metrics.

### 3. Financial Transaction Reliability

In a financial application, preventing duplicate transactions is critical. For example, if a payment succeeds but the application crashes before acknowledging the request, a retry could cause duplicate processing.

To prevent this, implement:

- **Idempotency keys** for every transaction.
- **Database unique constraints**.
- **Atomic database transactions**.
- **Transactional outbox pattern** for reliable event publishing.
- **Retry mechanisms** with exponential backoff.
- **Dead-letter queues (DLQs)** for failed messages.

Additionally, configure **graceful application shutdown**, **connection draining**, and appropriate **termination grace periods** so retries never result in duplicate financial transactions.

### 4. Database Architecture

Use **Amazon RDS for PostgreSQL** with a **Multi-AZ deployment**:

- Deploy the database across **multiple AZs** for high availability.
- Enable **automatic backups** and **point-in-time recovery (PITR)**.
- Use **read replicas** for reporting and read-heavy workloads.
- Use **RDS Proxy** for efficient database connection management.
- Encrypt database storage using **AWS KMS**.
- Enforce **TLS** for database connections.

*Disaster Recovery:* Consider **cross-region replication** or an appropriate cross-region recovery strategy aligned with business **RPO** and **RTO** requirements.

### 5. Asynchronous Processing

Use **Amazon SQS** and **Amazon EventBridge**:

- **SQS** for background jobs and decoupling services.
- **SQS FIFO** where message ordering and deduplication within message groups are important.
- **Dead-letter queues (DLQs)** for messages that repeatedly fail.
- **EventBridge** for event routing between services.

*Alternative:* If the application requires high-volume event streaming, event replay, or long-term event retention, evaluate **Amazon MSK (Kafka)**.

### 6. Storage Architecture

Use **Amazon S3** for documents and application files:

- Enable **versioning**.
- Enable encryption at rest using **AWS KMS**.
- Configure **lifecycle policies**.
- Use **S3 Intelligent-Tiering** for data with changing access patterns.
- Move long-term archival data to **S3 Glacier** storage classes.
- Use **S3 Object Lock** where financial retention and immutability requirements apply.

### 7. AI / LLM Architecture

Evaluate **Amazon Bedrock** against self-hosted LLMs:

- **Amazon Bedrock** is a managed service, reducing the operational burden of managing GPU infrastructure.
- For open-source models requiring customization or specific performance characteristics, consider self-hosting on **GPU-backed EC2 instances**, **EKS**, or **Amazon SageMaker**.
- Implement a **model gateway** to handle authentication, authorization, rate limiting, and sensitive data filtering.
- Evaluate data residency, encryption, network connectivity, and model-specific data handling requirements.

### 8. Security Architecture

Apply defense-in-depth at every layer:

- **IAM roles** with least-privilege permissions.
- **AWS KMS** for encryption at rest.
- **TLS** for encryption in transit.
- **AWS Secrets Manager** for database credentials and API secrets.
- **AWS CloudTrail** for audit logging.
- **AWS WAF** for web application protection.
- **Security groups** and network segmentation.
- **Private subnets** for application and database workloads.

Pair these with regular **access reviews** and **vulnerability scanning**.

### 9. Monitoring & Observability

- **Amazon CloudWatch** for metrics, logs, and alarms.
- **AWS X-Ray** or **OpenTelemetry** for distributed tracing.
- **Prometheus and Grafana** for application and infrastructure monitoring.

*Key metrics to track:* application latency, error rates, CPU, memory, database connections, queue depth, and transaction failures.

### 10. Cost Optimization

- Right-size compute resources and autoscale application workloads.
- Use **Savings Plans** for predictable workloads.
- Use **Spot Instances** for fault-tolerant workloads.
- Configure **S3 lifecycle policies**.
- Reduce unnecessary **NAT Gateway** and data transfer costs.
- Monitor GPU utilization and select appropriately sized GPU capacity.
- Implement **AWS Cost Explorer**, budgets, and cost allocation tags.

---

## Final Architecture Principle

The goal is an architecture that is **highly available, secure, scalable, and cost-efficient**. Define **RTO** and **RPO** with the business team, and validate the design through **load testing**, **failure testing**, and **disaster recovery exercises**.

---

## Interview Quick-Reference Cheat Sheet

| Topic | Key Takeaway |
| :--- | :--- |
| **CloudFront** | CDN for low latency |
| **S3 OAC** | Prevent direct public bucket access |
| **ECS Fargate** | Simpler container orchestration |
| **EKS** | Greater flexibility and Kubernetes capabilities |
| **Karpenter** | Automatically provisions Kubernetes nodes |
| **HPA** | Scales Kubernetes pods |
| **RDS Multi-AZ** | High availability |
| **Read Replica** | Read scaling |
| **RDS Proxy** | Database connection management |
| **SQS FIFO** | Ordered processing within message groups and deduplication |
| **Transactional Outbox** | Reliable database-to-event publishing |
| **Idempotency** | Prevent duplicate business operations |
| **KMS** | Encryption key management |
| **Secrets Manager** | Secure secret storage and rotation |
| **CloudTrail** | API audit history |
| **Bedrock** | Managed foundation model service |
| **SageMaker** | Managed ML development and deployment |
| **S3 Glacier** | Long-term archival storage |