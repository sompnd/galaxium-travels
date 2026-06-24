---
inclusion: auto
name: security
description: Security requirements including OWASP Top 10, credential handling, secrets management with AWS Secrets Manager, PII protection, input validation, dependency scanning, and compliance rules. Use when generating or reviewing any code for security concerns.
---

# Security Standards

> **Steering file -- loaded on every Kiro interaction.**
> These are the platform's security requirements. All code Kiro generates or modifies must comply with these standards. The Security Credential Scan hook enforces credential detection automatically on every file save.

---

## Secrets Management

Never hardcode secrets, API keys, tokens, passwords, or connection strings in source code, configuration files, or environment files. Use **AWS Secrets Manager** for all secret storage.

### Integration Patterns

- **Lambda:** Retrieve secrets at runtime using the AWS SDK or Secrets Manager Lambda extension
- **Containers (ECS/EKS):** Use the Secrets Store CSI Driver or ECS secret injection
- **CI/CD pipelines:** Retrieve secrets at build/deploy time from Secrets Manager

### Credential Security Rules

- Never put secrets in CI config files, environment files committed to source control, or IaC templates
- Base64-encoded credentials are not secure and must not be used as obfuscation
- Private keys, certificates, and PGP keys must never be committed to source control
- Internal hostnames, IP addresses, and URLs should not appear in source code

---

## Encryption

### At Rest

All data must be encrypted at rest using at minimum an **AWS managed KMS key**, regardless of data classification. Customer-managed keys (CMKs) are required for sensitive or regulated data.

### In Transit

All data must be encrypted in transit using **TLS 1.2 minimum**, regardless of data classification:

- Internet-facing endpoints must use certificates from a trusted CA (ACM or enterprise PKI)
- Internal endpoints may use AWS Certificate Manager (ACM) certificates
- No exceptions for "internal only" traffic -- encrypt everything

---

## Input Validation

- Validate all input server-side. Never rely on client-side validation alone.
- Use framework-native validation (Pydantic for Python, Bean Validation for Java, Zod for TypeScript).
- Reject invalid input outright -- do not sanitize or silently strip.
- Validate type, length, range, and format before processing.
- URL parameters used in proxying must be validated against expected patterns.

---

## IAM Best Practices

- Follow **least privilege** for all IAM roles and policies
- No wildcard actions (`s3:*`, `ec2:*`). Always scope the `Resource` field to specific ARNs
- Use permissions boundaries on all developer-created roles
- No IAM users for application workloads -- use roles exclusively
- Rotate any access keys every 90 days

---

## Dependency Security

- **Pin all dependency versions.** Lock files must be committed to the repository.
- Use `npm ci --ignore-scripts` instead of `npm install` for Node.js projects
- Verify package name spelling before installation (typosquatting prevention)
- Review changelogs on major version upgrades
- Remove unused dependencies promptly
- Run dependency scanning (SCA) in CI before merging

---

## Application Security Scanning

All applications must have:

- **SAST** -- static application security testing (source code analysis)
- **Dependency Scanning** -- third-party library vulnerabilities (requires lock files)
- **Secret Detection** -- hardcoded credentials in source code
- **Container Image Scanning** -- for all container images before deployment
- **IaC Scanning** -- cfn-lint, cfn-guard, checkov for all infrastructure code

---

## OWASP Top 10

When generating or reviewing code, scan for:

1. **Injection** -- SQL, command, NoSQL, template, log injection. Always use parameterized queries.
2. **Broken Authentication** -- missing auth on endpoints, insecure session management, missing CSRF.
3. **Sensitive Data Exposure** -- PII in responses, secrets in logs, verbose error messages.
4. **Broken Access Control** -- missing authorization checks, IDOR vulnerabilities.
5. **Security Misconfiguration** -- insecure defaults, debug mode in production, missing security headers.
6. **XSS** -- missing output encoding in rendered content.
7. **Insecure Deserialization** -- deserialization of untrusted data.
8. **Vulnerable Components** -- outdated dependencies, unpinned versions.
9. **Insufficient Logging** -- missing audit trails, sensitive data in logs.
10. **SSRF** -- unvalidated URLs in server-side requests.

---

## Security Groups and Networking

- Create separate security groups per application tier (app, database, etc.)
- Use least privilege -- only open required ports
- Ports 22 and 3389 are prohibited in ingress rules
- Source IP `0.0.0.0/0` is prohibited in ingress rules
- VPC endpoints required for AWS service access from within a VPC
