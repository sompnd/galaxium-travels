---
inclusion: always
---

# Secure Coding Rules

All rules below are mandatory. Apply when generating, reviewing, or modifying code.

## Input Validation

| Rule |
|------|
| Allowlist validation server-side for all input. Validate type, range, and length. |
| Reject invalid input outright -- do not sanitize or silently strip. |
| Validate HTTP headers contain only ASCII. Reject control characters and CRLF. |

## Output Encoding

| Rule |
|------|
| Context-specific encoding: HTML-encode for HTML, percent-encode for URLs, JS-escape for script contexts, CSS-encode for styles, LDAP-escape for LDAP filters. |
| Always use parameterized queries for SQL/NoSQL. Never concatenate user input into query strings. |

## Authentication and Password Management

| Rule |
|------|
| All auth logic must run server-side. Never trust client-side auth checks. |
| Use bcrypt, scrypt, or Argon2 with unique salt per credential. Never plaintext or MD5/SHA-1. |
| Require MFA for admin access and sensitive operations. |
| Minimum 8 chars (prefer 12+). Check against breached password lists. Lockout after 5-10 failed attempts. |
| Secure password reset: time-limited single-use tokens. Same response for valid/invalid accounts. |

## Session Management

| Rule |
|------|
| New session ID on login. Set Secure, HttpOnly, SameSite on cookies. |
| Enforce inactivity timeout. Full session invalidation on logout. |

## Access Control

| Rule |
|------|
| Deny by default. Every request must pass server-side authorization. |
| Centralized RBAC/ABAC model. No scattered if-user-is-admin checks. |
| Server-side rate limits on sensitive endpoints. Return 429 when exceeded. |
| Log all access control failures as security events. |

## Cryptographic Practices

| Rule |
|------|
| Use managed libraries only (AES-256, RSA-2048+, SHA-256+). Never roll custom crypto. |
| Generate keys using CSPRNG only. Keys stored in KMS/HSM, not in code. |
| Require TLS 1.2+ for all external communications. Never disable certificate validation in production. |

## Error Handling and Logging

| Rule |
|------|
| Never log credentials, tokens, PII, or keys. Sanitize before logging. |
| Log all auth failures, access denials, validation failures. Include timestamp, user, resource, outcome. |
| On error, deny access and close connections. Never fail open. |
| Use specific error handling -- no generic catch-all. Never expose stack traces to users. |
| Release resources in all code paths including errors. Use try-finally/context managers/RAII. |

## Data Protection

| Rule |
|------|
| Encrypt sensitive data at rest with AES-256. |
| HTTPS everywhere. Encrypted DB connections. Validate TLS certs. |
| Never put credentials, tokens, or PII in URL query parameters. Use request body or headers. |
| Collect and retain only what's needed. Purge when no longer required. |
| Clear passwords/keys from memory after use with secure zeroing functions. |
| Disable browser autocomplete on sensitive form fields. |

## System Configuration

| Rule |
|------|
| Remove all default/sample credentials before deployment. |
| Disable debug mode, verbose errors, and diagnostic endpoints in production. |
| Service accounts get minimum required permissions. Never run as root/admin. |
| Log all security-relevant configuration changes (who, what, when). Redact secrets. |
| Ship restrictive defaults. Require explicit opt-in to relax security. |
| Never use ngrok, localtunnel, Cloudflare Tunnel, or any other tunneling options. Local servers are not permitted to be exposed to the world. |

## Database Security

| Rule |
|------|
| Parameterized queries for all database access. Never string-concatenate. |
| Validate all input used in queries even with parameterization (defense in depth). |

## File Management

| Rule |
|------|
| Validate file paths to prevent path traversal. Never use user input directly in file paths. |
| Release file handles in all code paths including errors. |

## Memory Management

| Rule |
|------|
| Bounds-check all buffer reads/writes. Use safe string functions (strncpy, snprintf). |
| Use safe memory functions over deprecated/unsafe alternatives. |

## General Coding Practices

| Rule |
|------|
| Use managed, maintained libraries for security functions. No custom crypto, auth, or sanitization. |
| Security-focused code review required for all changes. |
| Multiple overlapping controls (defense in depth) -- never rely on a single layer. |
| Critical operations require multi-party approval (separation of duties). |
| Separate infra, credentials, and data between dev/test/prod. |
| Fail-safe defaults for all error conditions. |

## Dependency Management

| Rule |
|------|
| Check for CVEs before adoption. SCA scanning in CI/CD. |
| Pin exact versions. Use lock files for production. Reject open-ended ranges. |
| Use managed, actively maintained libraries only. Remove unused dependencies. |
| Verify package name spelling before install -- reject typosquatting variants. |
| Review changelogs and diffs on major version upgrades before merging. |
| Never auto-update dependencies in production without review. Use automated PRs with human approval. |
