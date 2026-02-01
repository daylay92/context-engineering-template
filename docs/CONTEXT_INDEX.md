# Context Documentation Index

> **Quick navigation guide for AI agents and developers.**

<!--
  ANNOTATION: This file helps navigate the context system.
  It explains what each file type contains and when to use it.
-->

## Usage

| Tool | How to Reference Files |
|------|------------------------|
| **Cursor** | Use `@` prefix: `@docs/domains/EXAMPLE.md` |
| **Claude Code** | Use path directly: `docs/domains/EXAMPLE.md` |

---

## Document Hierarchy

```
CLAUDE.md / .cursorrules     <- START HERE (always loaded)
    |
    +-- docs/PROGRESS.md     <- Check before any task
    |
    +-- docs/quickref/       <- Quick lookups (entity fields, enums, endpoints)
    |   +-- {DOMAIN}.qr.md
    |
    +-- docs/domains/        <- Full context (business rules, state machines)
    |   +-- {DOMAIN}.md
    |
    +-- docs/patterns/       <- How-to guides (implementation patterns)
    |   +-- {PATTERN}.md
    |
    +-- docs/decisions/      <- Architecture Decision Records
    |   +-- NNN-{name}.md
    |
    +-- docs/tasks/          <- Task breakdown system
        +-- TASK_INDEX.md
        +-- {feature}/tasks.md
```

---

## Quick Reference Files

Fast lookups for entity structures, enums, and API signatures.

| Domain | File | Use When |
|--------|------|----------|
| Example | `quickref/EXAMPLE.qr.md` | Need order fields, statuses, endpoints |
| [Add your domains here] | | |

**Token cost**: ~80-120 lines (~1,000-1,500 tokens) each

---

## Domain Context Files

Full business logic, state machines, workflows, validation rules.

| Domain | File | Contains |
|--------|------|----------|
| Example | `domains/EXAMPLE.md` | 8-state machine, order workflows |
| [Add your domains here] | | |

**Token cost**: ~200-400 lines (~2,500-5,000 tokens) each

---

## Pattern Files

Implementation guides for specific technical tasks.

| Pattern | File | Use When |
|---------|------|----------|
| API | `patterns/API.md` | Creating endpoints, DTOs, validation, error handling |
| Database | `patterns/DATABASE.md` | Creating entities, migrations, queries, indexes |
| Testing | `patterns/TESTING.md` | Writing unit/integration/e2e tests |

**Token cost**: ~250-400 lines (~3,000-5,000 tokens) each

---

## Architecture Decision Records

Why we made specific technical choices.

| ADR | Topic | Key Decision |
|-----|-------|--------------|
| 001 | Example | Authentication strategy (JWT) |
| [Add your ADRs here] | | |

**Token cost**: ~50-100 lines (~700-1,200 tokens) each

---

## Common Task -> Context Mapping

| Task | Load These Files |
|------|------------------|
| "What are the order statuses?" | `quickref/EXAMPLE.qr.md` |
| "Create order entity" | `patterns/DATABASE.md` + `quickref/EXAMPLE.qr.md` |
| "Implement order cancellation" | `domains/EXAMPLE.md` + `patterns/API.md` |
| "Add API endpoint" | `patterns/API.md` + `quickref/{DOMAIN}.qr.md` |
| "Write tests for service" | `patterns/TESTING.md` + `quickref/{DOMAIN}.qr.md` |
| "What's left to build?" | `PROGRESS.md` |
| "Why did we choose X?" | `decisions/NNN-{topic}.md` |

---

## Token Budget Guidelines

| Context Load | Approximate Tokens | Use Case |
|--------------|-------------------|----------|
| CLAUDE.md only | ~3,500 | General guidance |
| + 1 quickref | ~5,000 | Simple CRUD |
| + 1 domain | ~8,500 | Complex feature |
| + 1 pattern | ~8,500 | New implementation |
| + 1 domain + 1 pattern | ~11,000 | Complex new feature |
| + PROGRESS.md | +2,000 | Status check |

**Target**: Keep context load under 15,000 tokens to leave room for code.

---

## File Naming Conventions

```
docs/
+-- quickref/
|   +-- {DOMAIN}.qr.md        # .qr.md = quick reference
+-- domains/
|   +-- {DOMAIN}.md           # Full domain context
+-- patterns/
|   +-- {PATTERN}.md          # Implementation pattern
+-- decisions/
|   +-- NNN-{kebab-name}.md   # ADR with number prefix
+-- tasks/
    +-- TASK_INDEX.md         # Master tracker
    +-- {feature}/tasks.md    # Feature tasks
```

---

*Navigate efficiently. Load only what you need.*
