---
name: "jira-integration"
description: "Jira integration patterns for querying, creating, and updating work items via the Atlassian MCP. Covers project hierarchy, sprint management, issue types, status workflows, JQL queries, and common automation patterns. Activate when querying Jira for sprint data, creating issues, or managing backlogs."
---

# Jira Integration Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides Jira integration patterns for querying, creating, and updating work items. Uses the **Atlassian MCP** installed in Kiro for direct Jira access.

---

## Atlassian MCP Integration

This project uses the **Atlassian MCP** for Jira operations. The MCP provides tools for:

- Searching issues with JQL
- Creating and updating issues
- Managing sprints and boards
- Querying project information
- Adding comments and attachments

**Use the Atlassian MCP tools directly** instead of raw API calls. The MCP handles authentication and connection management.

If the Atlassian MCP is not available or not configured, guide the user to:
1. Install the Atlassian MCP in Kiro (via Powers or MCP configuration)
2. Configure the connection with their Jira instance URL and API token

---

## Issue Hierarchy

```
Epic
  └── Story / Task / Bug
       └── Sub-task
```

| Type | Duration | Owner |
|------|----------|-------|
| Epic | Multi-sprint feature | Product Owner |
| Story | Within a sprint | Development Team |
| Task | Technical work within a sprint | Developer |
| Bug | Defect fix within a sprint | Developer |
| Sub-task | Part of a story/task | Individual |

---

## Sprint Management

### Sprint Cadence

2-week sprints. Ceremonies:
- Sprint Planning (Day 1)
- Daily Standup (15 min daily)
- Backlog Refinement (mid-sprint)
- Sprint Review (last day)
- Retrospective (last day)

### Capacity Planning

70-80% of squad capacity per sprint. Backlog should contain refined stories at 1.5-2x velocity.

---

## Common JQL Queries

| Purpose | JQL |
|---------|-----|
| Current sprint work | `project = PROJ AND sprint in openSprints()` |
| My open items | `assignee = currentUser() AND status != Done` |
| Blockers | `project = PROJ AND priority = Blocker AND status != Done` |
| Unestimated stories | `project = PROJ AND issuetype = Story AND story_points is EMPTY` |
| Carry-over candidates | `project = PROJ AND sprint in openSprints() AND status = "In Progress"` |
| Bugs this sprint | `project = PROJ AND issuetype = Bug AND sprint in openSprints()` |
| Items stuck >2 days | `project = PROJ AND status = "In Progress" AND updated <= -2d` |
| Epics in progress | `project = PROJ AND issuetype = Epic AND status = "In Progress"` |

---

## Issue Status Workflow

### Default Story/Task Statuses

```
To Do → In Progress → In Review → Done
```

Optional additional states: `Blocked`, `In QA`, `Ready for Deploy`

### Epic Statuses

```
Backlog → In Progress → Done
```

---

## Automation Recipes

### Sprint Summary Report

Use JQL: `project = PROJ AND sprint in openSprints()` and group results by status. Calculate:
- Velocity: story points in "Done" status
- Carry-over: items still "In Progress" at sprint end
- Completion rate: Done / Total planned

### Standup Preparation

Query: `project = PROJ AND sprint in openSprints() AND updated >= -1d`
Flag: items in "In Progress" for more than 2 days without updates.

### Backlog Health Check

Query: `project = PROJ AND status = "Ready for Dev" AND sprint is EMPTY`
Count should be 1.5-2x team velocity for healthy backlog.

### Sprint Planning Input

Query: `project = PROJ AND status = "Ready for Dev" AND sprint is EMPTY ORDER BY priority DESC, rank ASC`
Present top items by priority for the team to pull into the sprint.

---

## Branch Naming Convention

Link branches to Jira issues:

```
feature/PROJ-123-short-description
fix/PROJ-456-bug-description
```

Jira smart commits (auto-update issues from commit messages):
```
PROJ-123 #comment Fixed the validation logic
PROJ-123 #done
```
