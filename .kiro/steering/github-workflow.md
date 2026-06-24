---
inclusion: auto
name: github-workflow
description: GitHub Actions CI/CD conventions including workflow structure, branch naming, PR templates, commit message format, security scanning, deployment workflows, and reusable patterns. Use when generating workflow configs or GitHub-related artifacts.
---

# GitHub Workflow Conventions

> **Steering file -- loaded on every Kiro interaction.**
> These are the GitHub CI/CD conventions. Kiro must follow these patterns when generating workflow configurations, PR descriptions, deployment scripts, or any GitHub-related artifacts.

---

## Workflow Architecture

### Workflow Types

- **PR Workflow** -- triggered on `pull_request`. Fast quality gates: lint, build, test. Jobs run in parallel where possible.
- **CI Workflow** -- triggered on `push` to main. Extends PR checks, adds deployment to dev, security scans, and artifact publishing.
- **Release Workflow** -- triggered on tag or release creation. Deploys to staging/production with environment protection rules.

### Standard Job Order

```yaml
jobs:
  lint:          # Code style checks
  build:         # Compile and install dependencies
  test:          # Unit and integration tests
  security-scan: # CodeQL, dependency audit
  deploy-dev:    # Deploy to development
  deploy-staging: # Deploy to staging (needs approval)
  deploy-prod:   # Deploy to production (needs approval)
```

---

## Branching and Commits

### Branch Naming

```
feature/<short-description>
fix/<short-description>
docs/<short-description>
```

### Commit Messages

```
<type>: <summary in imperative mood, max 72 chars>
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`, `perf`

### Pull Requests

Every PR must include:
- Summary of what changed and why
- How it was tested
- All checks passing

Use environment protection rules for production deployments (manual approval required).

---

## Secrets and Security

- Never put secrets in workflow YAML files
- Use GitHub Secrets (`${{ secrets.NAME }}`) for sensitive values
- Prefer OIDC-based authentication for AWS (no long-lived keys)
- Use `permissions` to restrict GITHUB_TOKEN scope to minimum needed
- Pin actions to full SHA or major version tag (never `@main`)

---

## Deployment Conventions

- Use GitHub Environments with protection rules
- Staging deploys automatically after CI passes
- Production deploys require manual approval
- Use concurrency groups to prevent duplicate deployments
- Run smoke tests after each deployment

---

## GitHub MCP Integration

The GitHub MCP provides tools for:
- Creating and managing Pull Requests
- Querying repository and workflow information
- Managing issues and labels
- Checking workflow run status and logs

Use the GitHub MCP tools directly instead of raw API calls when available.
