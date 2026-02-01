# Context Routing Table

> **Cursor users**: Use `@` prefix (e.g., `@docs/domains/ORDERS.md`)
> **Claude Code users**: Use paths directly (e.g., `docs/domains/ORDERS.md`)

<!--
  ANNOTATION: This routing table helps you load the right context
  for each type of task. Load minimal context to stay under token budget.
-->

## How to Use

1. Identify your task type from the table below
2. Load the **minimal context** listed
3. If stuck, load additional files from the "Need more?" column
4. Visit full domain files only for complex business logic

---

## Quick Reference by Task Type

| Task Type | Load These | Need More? |
|-----------|-----------|------------|
| **Entity/Migration** | `@docs/patterns/DATABASE.md` + `@docs/quickref/{DOMAIN}.qr.md` | `@docs/domains/{DOMAIN}.md` |
| **Service** | `@docs/domains/{DOMAIN}.md` + `@docs/patterns/API.md` | Related domain files |
| **Controller/DTO** | `@docs/quickref/{DOMAIN}.qr.md` + `@docs/patterns/API.md` | Full domain file |
| **Frontend Page** | `@docs/quickref/{DOMAIN}.qr.md` | UI pattern file |
| **Frontend Component** | `@docs/patterns/TESTING.md` | Component library docs |
| **Test** | `@docs/patterns/TESTING.md` + `@docs/quickref/{DOMAIN}.qr.md` | Service code |
| **State Machine** | `@docs/domains/{DOMAIN}.md` (required!) | - |
| **Bug Fix** | `@docs/quickref/{DOMAIN}.qr.md` | Full domain if complex |

---

## Master Context Files

| File | When to Use | Tokens |
|------|-------------|--------|
| `CLAUDE.md` | Always loaded | ~3,500 |
| `docs/PROGRESS.md` | Check project status | ~2,000 |
| `docs/CONTEXT_INDEX.md` | Navigation help | ~1,000 |
| `docs/quickref/*.qr.md` | Quick lookups | ~1,000-1,500 |
| `docs/domains/*.md` | Full business rules | ~2,500-5,000 |
| `docs/patterns/*.md` | Implementation how-to | ~3,000-5,000 |
| `docs/decisions/*.md` | Architecture why's | ~700-1,200 |

---

## Token Budget Guidelines

**Target**: Keep total context under **15,000 tokens** to leave room for code.

| Scenario | Files | Est. Tokens |
|----------|-------|-------------|
| Simple CRUD | CLAUDE.md + 1 quickref | ~5,000 |
| Complex feature | CLAUDE.md + 1 domain + 1 pattern | ~11,000 |
| State machine | CLAUDE.md + 1 domain | ~8,500 |
| Cross-domain | CLAUDE.md + 2 domains | ~13,000 |

---

## Domain File Locations

| Domain | Quick Ref | Full Context |
|--------|-----------|--------------|
| [Domain A] | `@docs/quickref/DOMAIN_A.qr.md` | `@docs/domains/DOMAIN_A.md` |
| [Domain B] | `@docs/quickref/DOMAIN_B.qr.md` | `@docs/domains/DOMAIN_B.md` |
| Orders (Example) | `@docs/quickref/EXAMPLE.qr.md` | `@docs/domains/EXAMPLE.md` |

---

## Pattern Guides

| Pattern | File | Use When |
|---------|------|----------|
| API structure, DTOs, validation | `@docs/patterns/API.md` | Creating endpoints |
| Entities, migrations, queries | `@docs/patterns/DATABASE.md` | Database work |
| Test patterns, coverage | `@docs/patterns/TESTING.md` | Writing tests |

---

## When to Load More Context

1. **Task mentions state machine** → Always load full domain file
2. **Task crosses multiple domains** → Load quickrefs for all involved
3. **Implementing new entity** → Load DATABASE pattern + quickref
4. **Complex validation rules** → Load full domain file
5. **"Why" questions** → Check `docs/decisions/*.md`

---

## When to Escalate

If context slice + routing table isn't enough:

1. Check full domain file (`docs/domains/*.md`)
2. Review related pattern files
3. Check ADRs for architectural context
4. Ask for clarification before proceeding
