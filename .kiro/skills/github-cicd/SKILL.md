---
name: "github-cicd"
description: "GitHub Actions CI/CD workflow patterns including job definitions, deployment workflows, secret management, container builds, security scanning, and reusable workflows. Activate when creating, editing, or troubleshooting GitHub Actions workflows."
---

# GitHub CI/CD Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides GitHub Actions workflow patterns with production-ready YAML examples.

---

## Workflow Types

- **PR Workflow** -- triggered on `pull_request`. Fast quality gates: lint, build, test.
- **CI Workflow** -- triggered on `push` to main. Extends PR checks, adds deploy and security scans.
- **Release Workflow** -- triggered on tag/release. Deploys to staging/production with approvals.

---

## Standard Workflow Structure

```yaml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
```

---

## Secret Management

Never put secrets in workflow files. Use GitHub Secrets:

```yaml
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

For OIDC-based AWS auth (preferred):

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789:role/deploy-role
      aws-region: us-east-1
```

---

## Multi-Language Workflows

### Python

```yaml
  test-python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      - run: pip install -r requirements.txt
      - run: pytest --tb=short -v
```

### Java (Maven)

```yaml
  test-java:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
          cache: 'maven'
      - run: mvn test
```

### TypeScript

```yaml
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: booking_system_frontend/package-lock.json
      - run: cd booking_system_frontend && npm ci
      - run: cd booking_system_frontend && npm run lint
      - run: cd booking_system_frontend && npm run build
```

---

## Container Build and Push

```yaml
  build-image:
    runs-on: ubuntu-latest
    permissions:
      packages: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

## Deployment with Environments

```yaml
  deploy-staging:
    needs: build-image
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploying to staging..."

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - run: echo "Deploying to production..."
```

---

## Security Scanning

```yaml
  security:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: python, javascript
      - uses: github/codeql-action/analyze@v3
```

---

## Reusable Workflows

```yaml
# .github/workflows/reusable-deploy.yml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
    secrets:
      deploy-token:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: echo "Deploying to ${{ inputs.environment }}"
```

Call with:
```yaml
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
    secrets:
      deploy-token: ${{ secrets.DEPLOY_TOKEN }}
```

---

## Best Practices

- Pin action versions to full SHA or major version (`@v4`, not `@main`)
- Use `npm ci` not `npm install` in CI
- Cache dependencies (actions/cache or built-in setup-* caching)
- Use `needs` for job dependencies
- Use `concurrency` to prevent duplicate runs
- Use `permissions` to limit GITHUB_TOKEN scope
- Use environments with protection rules for production deploys
