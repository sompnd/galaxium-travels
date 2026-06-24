---
name: "documentation"
description: "Documentation templates, conventions, and quality standards for READMEs, runbooks, changelogs, API docs, and architecture decisions. Activate when writing, reviewing, or generating any documentation artifact."
---

# Documentation Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides documentation templates, conventions, and quality standards.

---

## Document Types

| Type | When to Use | Where It Lives |
|------|-------------|----------------|
| Application Architecture Document | Architecture design for an application | `docs/architecture/` directory |
| README | Project overview and setup | Repo root (`README.md`) |
| Runbook | Operational procedure for production | Repo or team wiki |
| Changelog | Release history | Repo root (`CHANGELOG.md`) |
| API Documentation | Endpoint reference | OpenAPI spec in repo |
| ADR | Architecture decision record | `docs/adr/` directory |
| Sprint Summary | Status update for stakeholders | Team wiki or email |

---

## Application Architecture Document

The Application Architecture Document is the mandated architecture design document for any application. One per application. Required before production deployment.

### Required Sections

Every Application Architecture Document must include all of these sections. If a section does not apply, enter "N/A":

1. **Application Overview** -- Name, description, domain/capability mapping
2. **Application Details** -- Criticality tier, data classification, AWS account(s), repository links
3. **Source Code Management** -- Links to all repositories
4. **Integrations** -- Upstream and downstream interfaces with names, locations, and criticality
5. **Data Management** -- Schema design, access patterns, retention and archival
6. **Process Flows** -- Each use case flow including data streams
7. **Business Logic/Rules** -- What rules exist and where they are implemented
8. **Security** -- API Gateway config, authentication patterns, security groups
9. **Architectural Decisions** -- Decision table (see ADR section below)
10. **Logical Architecture** -- Diagram showing components and interfaces
11. **Deployment Architecture** -- Diagram showing actual deployed components with accounts, services, protocols
12. **Performance and Capacity** -- Targeted metrics, transaction volumes, capacity constraints
13. **Logging, Monitoring, and Alerting** -- Log locations, monitoring config, alert thresholds
14. **Resilience Measures** -- Failover capabilities, deployment strategy

### Architecture Diagram Standards

**AWS Boundary Boxes** -- nest in logical order: AWS Cloud > Account > VPC or Non-VPC > Availability Zone.

**Entry Points** -- users or upstream systems must always be included.

**Connection Lines** -- arrows follow standard directions. Lines must be complete and connect to correct components.

**Color Coding** -- consistent colors. Highlight new components. Use red slash for removed components.

**Component Legend** -- include a legend containing only icons used in the diagram.

**Multi-Region** -- when secondary region shares the same architecture, note it is identical. If different, depict fully.

---

## README Structure

Every repository must have a README with these sections:

```markdown
# [Project Name]

[One-line description]

## Getting Started

### Prerequisites
- [Runtime version]
- [Build tool]

### Setup
1. Clone: `git clone <repo-url>`
2. Install: [command]
3. Configure: [env vars or config files]
4. Run: [command]

## Architecture
[Brief component description. Link to ADRs for detail.]

## API Documentation
[Link to OpenAPI spec or endpoint summary.]

## Testing
[How to run tests, frameworks used, coverage expectations.]

## Deployment
[How deployed. Reference CI pipeline.]

## Team
- **Owning team:** [name]
- **Contact:** [channel or email]
```

---

## Runbook Structure

```markdown
# Runbook: [Service] -- [Scenario]

## Overview
What this covers. When to use it.

## Symptoms
How to identify this situation (alerts, errors, dashboards).

## Diagnosis Steps
1. [What to check and where]
2. [How to interpret results]

## Resolution Steps
1. [What to do]
   **Expected outcome:** [what should happen after]
2. [Next step]
   **Expected outcome:** [verification]

## Rollback
How to revert if resolution causes issues.

## Escalation
Who to contact if unresolved. Include channel/method.
```

### Runbook Quality Rules
- Every resolution step must include expected outcome
- Include actual commands, URLs, and log queries
- Diagnosis narrows the problem before resolution begins
- Escalation includes specific contacts and methods

---

## Changelog Convention

```markdown
## [1.2.0] - 2025-06-15

### Added
- Pagination support for flight search endpoint

### Changed
- Increased connection pool size from 10 to 25

### Fixed
- Hold confirmation failing on expired quotes

### Security
- Updated dependency to address CVE-2025-XXXXX
```

Categories: Added, Changed, Deprecated, Removed, Fixed, Security.

---

## Architecture Decision Record (ADR)

```markdown
# ADR-[number]: [Title]

## Status
[Proposed | Accepted | Deprecated | Superseded]

## Context
[What is the problem or situation requiring a decision?]

## Decision
[What was decided and why.]

## Consequences
[What are the positive and negative effects of this decision?]
```

---

## API Documentation (OpenAPI)

```yaml
openapi: "3.0.3"
info:
  title: "[Service Name] API"
  version: "1.0.0"
  description: "[What this API does]"
paths:
  /[resource]:
    get:
      summary: "[What this endpoint does]"
      responses:
        "200":
          description: "Success"
        "400":
          description: "Bad Request"
        "500":
          description: "Internal Server Error"
```

---

## Writing Standards

- **Active voice** preferred over passive
- **Short paragraphs** (3-4 sentences max)
- **Code examples** with actual commands, not placeholders
- **Links** to related docs instead of duplicating content
- **Keep current** -- update docs when code changes
