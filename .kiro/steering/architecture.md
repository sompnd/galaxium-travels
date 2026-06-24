---
inclusion: auto
name: architecture
description: Architecture patterns including serverless-first with Lambda, containers for long-running processes, CDK constructs, API Gateway conventions, DynamoDB patterns, and multi-region failover. Use when designing services or generating infrastructure code.
---

# Architecture Standards

> **Steering file -- loaded on every Kiro interaction.**
> These are the platform's architecture patterns and conventions. Kiro must follow these patterns when generating infrastructure code, designing services, or advising on architecture decisions.

---

## Architecture Philosophy

Follow a **serverless-first** approach. Prefer Lambda and managed AWS services over containers unless the workload requires long-running processes, persistent connections, or specific runtime capabilities. When containers are needed, use managed Kubernetes (EKS/ECS).

All architecture decisions must account for **application criticality tiers** (Tier 0 through Tier 4), which determine availability targets, multi-region requirements, RTO/RPO, and automation expectations.

---

## Compute Patterns

### Serverless (Lambda) -- Primary

Lambda is the primary compute platform. Use CDK constructs for all Lambda deployments:

- Language-specific constructs handle bundling, security, tagging, and monitoring automatically
- Deploy via CI/CD with CDK synth
- Multi-region deployments follow **primary-then-secondary** ordering with tests after each region

### Containers (ROSA) -- When Needed

Use **ROSA (Red Hat OpenShift on AWS)** for workloads that need long-running processes, persistent connections, WebSockets, or specific runtime environments.

- Container images build once in CI, push to private registry, promote via tag
- Scan all images for vulnerabilities before promotion
- Use IAM roles for service accounts (IRSA) for secrets and AWS access
- Deploy via GitOps (ArgoCD) for continuous deployment
- Use Secrets Store CSI Driver for secrets management in ROSA
- Follow OpenShift Security Context Constraints (SCC) and Network Policies

---

## API Patterns

### API Gateway

Use AWS API Gateway for all API exposure:

- REST APIs for standard CRUD operations
- HTTP APIs for lightweight proxy patterns
- WebSocket APIs for real-time communication

### Authentication Patterns

- **Internal APIs:** IAM roles or centralized authorizer (OAuth 2.0 / OIDC)
- **Customer-facing APIs:** OAuth 2.0 with token validation at the gateway
- **System-to-system:** IAM roles (same account) or mutual TLS (cross-account)
- **Public APIs (no auth):** Rate limiting, WAF protection, bot mitigation

### API Design Conventions

- All APIs must have dedicated **health check endpoints** returning HTTP 200 with JSON body when healthy
- Health checks must verify owned dependencies (databases, messaging systems)
- Health endpoints must not require authentication
- Enable API throttling to prevent abuse
- Implement **circuit breaker** patterns for downstream service calls

### API Failover

- Tier 0/1 applications require multi-region active-active or active-passive failover
- Use Route 53 health checks for automated DNS failover
- Private APIs use NLB-based failover with API Gateway VPC links

---

## Infrastructure as Code

Use AWS CDK (TypeScript) for all infrastructure. Prefer higher-level constructs that enforce security, tagging, and monitoring by default.

### Key Patterns

| Resource | Pattern |
|---|---|
| Lambda functions | Language-specific CDK constructs with bundling |
| API Gateway | OpenAPI spec-driven or code-first with CDK |
| DynamoDB | Single-table design, encryption at rest, PITR enabled |
| IAM roles | Least privilege, scoped resources, permissions boundaries |
| KMS | Customer-managed keys for sensitive data |
| S3 | Encryption required, no public access, SSL-only |

---

## Data Patterns

### DynamoDB -- Primary for Serverless

Use DynamoDB for serverless workloads. Encryption, point-in-time recovery, and tagging are auto-configured via CDK constructs.

### RDS -- When Relational is Required

Use RDS for relational data needs. Require encryption at rest (KMS), deletion protection, automatic minor version upgrades, and non-public access.

### S3

Use S3 for object storage, static assets, CDK artifacts, and reports. Enforce encryption, no public access, and SSL-only requests.

## ROSA Patterns

### When to Use ROSA

- Long-running services (REST APIs, streaming consumers)
- WebSocket or persistent connection workloads
- Services requiring custom runtimes or native compilation (Quarkus native)
- Multi-container deployments with sidecar patterns

### ROSA Conventions

- Use Helm charts for deployment configuration
- Deploy via ArgoCD (GitOps) -- pipeline updates image tag, ArgoCD syncs
- Use OpenShift User Workload Monitoring (Prometheus-based) for custom metrics
- Use ADOT auto-instrumentation for distributed tracing
- Expose custom metrics via Prometheus endpoints with `ServiceMonitor` resources

---

## Messaging Patterns

| Tool | Best For |
|---|---|
| **AWS MSK (Kafka)** | High-throughput event streaming, complex event processing |
| **SQS** | Asynchronous decoupling, basic queuing with ordering (FIFO) |
| **SNS** | Fan-out pub/sub, broadcasting to multiple subscribers |
| **EventBridge** | Event-driven architectures, cross-service orchestration |
| **Kinesis** | Real-time analytics, telemetry, scalable event streaming |

---

## Web Patterns

### Static Sites and SPAs

- Use **CloudFront** for CDN with S3 origin
- Use **Origin Access Control (OAC)** for S3 access (OAI is deprecated)
- Internal sites use Authentication via Lambda@Edge
- External sites route through **Akamai** for WAF and DDoS protection
- Use WAF rules on CloudFront or ALB for bot protection and common threats

---

## Application Criticality Tiers

| Tier | Availability | RTO | RPO | Architecture |
|---|---|---|---|---|
| 0 -- Mission Vital | 99.999% | Near zero | Near zero | Multi-region active/active, fully automated |
| 1 -- Mission Critical | 99.95% | Near zero | Up to 4 hrs | Multi-AZ active/passive + standby region |
| 2 -- Business Critical | 99.75% | 0-4 hrs | Less than 24 hrs | Multi-AZ with backups |
| 3 -- Business Essential | 99.0% | >24 hrs | Days | Multi-AZ, manual failover |
| 4 -- Business Support | 97.5% | >72 hrs | Undefined | Backup only, manual restore |

Architecture decisions (multi-region, failover automation, messaging tier) must align with the application's assigned criticality tier.

---

## Cross-Cutting Concerns

- **Multi-region:** Primary-then-secondary deployment ordering for all multi-region applications
- **VPC Endpoints:** Required for all AWS service access from within a VPC
- **Tagging:** All resources must include required organizational tags (enforced via SCP)
- **Encryption:** At rest (KMS minimum) and in transit (TLS 1.2 minimum) for all data
- **IaC scanning:** cfn-lint, cfn-guard, and checkov for all CDK/CloudFormation templates
