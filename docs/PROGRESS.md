# Project Progress Tracker

> **AI Agents**: Read this file before starting any task to understand project status.

**Last Updated**: [Date]
**Current Sprint**: Sprint 0 (Foundation)
**Phase**: [Current phase]

---

## Quick Status Dashboard

<!--
  ANNOTATION: Update this table as features progress.
  Legend: Complete | In Progress | Not Started | Blocked | N/A
-->

| Domain | Entities | API | Frontend | Tests | Overall |
|--------|----------|-----|----------|-------|---------|
| Auth | - | - | - | - | 0% |
| [Domain A] | - | - | - | - | 0% |
| [Domain B] | - | - | - | - | 0% |
| [Domain C] | - | - | - | - | 0% |

**Legend**: Done | In Progress | Not Started | Blocked | N/A

---

## Infrastructure Status

| Component | Status | Notes |
|-----------|--------|-------|
| Project Scaffold | Not Started | |
| CI/CD Pipeline | Not Started | |
| Database Setup | Not Started | |
| Authentication | Not Started | |
| Core API | Not Started | |
| Frontend Shell | Not Started | |

---

## Current Sprint: Sprint 0 (Foundation)

**Sprint Goal**: [Define the sprint goal]

### In Progress
- [ ] [Task currently being worked on]

### Not Started (This Sprint)
- [ ] [Task planned for this sprint]
- [ ] [Task planned for this sprint]

### Completed This Sprint
- [x] [Completed task]

### Blocked
- [ ] [Blocked task] - *Reason for block*

---

## Domain Implementation Details

### [Domain A]

```yaml
status: not_started
dependencies: [Auth]

entities:
  EntityA: not_started
  EntityB: not_started

api_endpoints:
  GET /resources: not_started
  POST /resources: not_started
  PUT /resources/:id: not_started
  DELETE /resources/:id: not_started

frontend:
  ListPage: not_started
  DetailPage: not_started
  CreateForm: not_started

tests:
  service.spec.ts: not_started
  controller.spec.ts: not_started
  e2e.spec.ts: not_started
```

### [Domain B]

```yaml
status: not_started
dependencies: [Auth, Domain A]

entities:
  EntityC: not_started

# ... continue pattern
```

---

## Dependency Graph

```
Auth (foundation)
  |
  +-- [Domain A]
  |     |
  |     +-- [Domain B]
  |
  +-- [Domain C]
        |
        +-- [Domain D]
```

---

## Next Priorities

After current sprint completes:

1. **Sprint 1**: [Goal]
   - [Task list]

2. **Sprint 2**: [Goal]
   - [Task list]

---

## How to Update This File

When completing work:

1. Update the **Quick Status Dashboard** (change - to appropriate status)
2. Update the relevant **Domain Implementation Details** section
3. Move items between **In Progress**, **Completed**, **Blocked** in current sprint
4. Update **Last Updated** date

Example status change:
```yaml
# Before
entities:
  EntityA: not_started

# After
entities:
  EntityA: complete  # Added YYYY-MM-DD
```

---

*This file is the source of truth for project status. Keep it updated.*
