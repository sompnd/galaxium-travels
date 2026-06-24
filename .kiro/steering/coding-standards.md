---
inclusion: auto
name: coding-standards
description: Enterprise-wide coding standards including naming conventions, branching strategy, commit message format, MR expectations, code review process, language version requirements, and dependency management. Use when generating or reviewing any code.
---

# Coding Standards

> **Steering file -- loaded on every Kiro interaction.**
> These are the enterprise-wide coding standards. All code Kiro generates or modifies must follow these conventions.

---

## Languages and Runtimes

Primary languages are Java, Python, and TypeScript. When generating code, default to the language already in use in the project. If starting a new project, ask which language the team uses.

---

## Source Control

### Branching

Trunk-based development is the default strategy:

- `main` -- stable, deployable at all times
- Feature branches created from `main`, merged back via Merge Request
- Protected branches never receive direct commits

### Branch Naming

```
feature/<short-description>
fix/<short-description>
docs/<short-description>
```

### Commit Messages

```
<type>: <summary in imperative mood, max 72 chars>

[optional body -- explain WHY, not WHAT]
```

**Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`, `perf`

Examples:
- `feat: add seat class filter to flight search endpoint`
- `fix: prevent double seat decrement on idempotent hold confirm`
- `test: add E2E coverage for hold expiration flow`

### Merge Requests

Every MR must include:
1. Description of what changed and why
2. How it was tested
3. All pipeline checks passing (lint, test, security scan)

Minimum **2 approvals** before merging.

---

## CI/CD Pipeline

### Recommended Pipeline Stages

- **build** -- compile and install dependencies
- **lint/format** -- run language-appropriate linters
- **test** -- run unit, integration, and functional tests
- **security scanning** -- SAST, dependency scanning, secret detection
- **deploy** -- CDK deploy or container push

### CDK Deployment

- CDK output (`cdk.out`) published as artifact
- Multi-region deployments follow primary-then-secondary ordering with tests after each region
- Run CI validation (at minimum: compile + synth) on every MR

---

## Dependency Management

- **Pin all dependency versions.** Lock files must be committed.
- Use `npm ci --ignore-scripts` instead of `npm install` for Node.js
- Keep package managers updated
- Remove unused dependencies promptly
- Verify package names before adding (prevent typosquatting)

### Lock Files by Language

- **Java:** `pom.xml` with explicit versions
- **Python:** `requirements.txt` with exact pins or `poetry.lock`
- **TypeScript/JavaScript:** `package-lock.json`

---

## Code Style

### Java
- Style: Google Java Format
- Naming: `camelCase` methods/fields, `PascalCase` classes, `UPPER_SNAKE_CASE` constants
- Use Lombok annotations where appropriate
- All service methods annotated with `@Transactional`

### Python
- Style: PEP 8, enforced by `ruff` or `black`
- Naming: `snake_case` functions/variables, `PascalCase` classes
- Type hints required on all function signatures
- Google-style docstrings on public functions

### TypeScript
- Style: ESLint + Prettier
- Naming: `camelCase` variables/functions, `PascalCase` components/types
- `strict: true` in `tsconfig.json`
- `const` and `let`, never `var`
- `unknown` instead of `any`

---

## Testing

TDD is the expected practice. Test pyramid: many unit tests, fewer integration tests, minimal E2E tests.

### Frameworks by Language

- **Java:** JUnit 5, Mockito
- **Python:** pytest
- **TypeScript:** Jest or Vitest, Playwright for E2E

### BDD

Use **Cucumber** for Behavior-Driven Development. Feature files use Gherkin syntax (Given/When/Then). Step definitions are written in the project's primary language.

### Requirements

- Unit tests run on every MR pipeline
- Integration tests run after deployment to dev
- Security scans (SAST, dependency scanning) run in every pipeline
- Smoke tests after every deployment including production

---

## Documentation

- Every repository must have a `README.md` explaining purpose, setup, and usage
- API changes reflected in OpenAPI documentation
- Keep documentation in sync with code changes
