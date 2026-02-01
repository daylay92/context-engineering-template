# [Project Name] - AI Development Context

> **Read this file completely before any task. It's optimized for quick comprehension.**

## Project Identity

<!-- CUSTOMIZE: Replace with your project description -->
**[Project Name]** is a [brief description of what your project does]. It serves [target users/audience].

**Mission**: [One-line mission statement]

## Tech Stack

<!-- CUSTOMIZE: Replace with your actual tech stack -->
| Layer | Technology | Version |
|-------|------------|---------|
| **Backend** | [Framework] | [Version] |
| **Frontend** | [Framework] | [Version] |
| **Database** | [Database] | [Version] |
| **Language** | [Language] | [Version] |
| **Testing** | [Framework] | [Version] |

## Repository Structure

<!-- CUSTOMIZE: Replace with your actual structure -->
```
your-project/
├── src/                     # Source code
│   ├── api/                 # Backend API
│   ├── web/                 # Frontend application
│   └── shared/              # Shared code
├── docs/                    # Context documentation
│   ├── quickref/            # Quick reference files (~100 lines each)
│   ├── domains/             # Full domain context (~400 lines each)
│   ├── patterns/            # Implementation patterns (~300 lines each)
│   ├── decisions/           # Architecture Decision Records
│   └── tasks/               # Task breakdown system
├── CLAUDE.md                # This file
└── .cursorrules             # Cursor IDE equivalent
```

## Critical Conventions

### Naming

<!-- CUSTOMIZE: Define your naming conventions -->
| Item | Convention | Example |
|------|------------|---------|
| Files | kebab-case | `user-service.ts` |
| Components | PascalCase | `UserCard.tsx` |
| Functions | camelCase | `calculateTotal()` |
| Constants | SCREAMING_SNAKE | `MAX_RETRIES` |
| DB tables | snake_case plural | `user_sessions` |
| API routes | kebab-case | `/api/v1/user-profiles` |

### File Naming Patterns

<!-- CUSTOMIZE: Define your file naming patterns -->
```
*.service.ts      - Business logic
*.controller.ts   - HTTP handlers
*.repository.ts   - Data access
*.entity.ts       - Database models
*.dto.ts          - Data transfer objects
*.spec.ts         - Test files
```

### Import Order

<!-- CUSTOMIZE: Define your import order -->
```typescript
// 1. External packages
import { something } from 'external-package';

// 2. Internal packages/aliases
import { util } from '@/utils';

// 3. Local imports
import { helper } from './helper';
```

## Context Loading Guide

### Before ANY Task
1. Read `docs/PROGRESS.md` - Check what's done, in progress, blocked
2. Identify the domain(s) involved
3. Load appropriate context files per table below

### Context Selection Matrix

| Task Type | Load These Files |
|-----------|------------------|
| **Quick lookup** (fields, enums, endpoints) | `docs/quickref/{DOMAIN}.qr.md` |
| **Simple CRUD** | `docs/quickref/{DOMAIN}.qr.md` + `docs/patterns/API.md` |
| **New entity/migration** | `docs/patterns/DATABASE.md` + `docs/quickref/{DOMAIN}.qr.md` |
| **Complex business logic** | `docs/domains/{DOMAIN}.md` + `docs/patterns/API.md` |
| **State machine work** | `docs/domains/{DOMAIN}.md` (required - has full state machine) |
| **Writing tests** | `docs/patterns/TESTING.md` + relevant quickref |
| **Frontend page** | `docs/patterns/FRONTEND.md` + `docs/patterns/UI.md` |
| **Cross-domain feature** | Multiple `docs/domains/*.md` as needed |
| **Architecture decision** | `docs/decisions/XXX-*.md` |

### Domain Quick Reference

<!-- CUSTOMIZE: List your project's domains -->
| Domain | Quick Ref | Full Context | Complexity |
|--------|-----------|--------------|------------|
| Auth | `quickref/AUTH.qr.md` | `domains/AUTH.md` | Moderate |
| Users | `quickref/USERS.qr.md` | `domains/USERS.md` | Simple |
| [Domain] | `quickref/[DOMAIN].qr.md` | `domains/[DOMAIN].md` | [Level] |

## Task Implementation Rules

### Pre-Implementation Clarification Phase

**For non-trivial tasks** (features, complex changes, multi-file edits): After loading context but BEFORE writing any code, ask clarifying questions.

**Skip for trivial tasks**: Typo fixes, single-line changes, simple renames.

#### Question Categories

| Category | Questions to Consider |
|----------|----------------------|
| **User Value & UX** | Does this solve a real user problem? Is the UX optimal? |
| **Edge Cases & Errors** | What happens at boundaries? How should failures be handled? |
| **Conflicts & Coherence** | Does this contradict existing behavior? Fits existing patterns? |
| **Security & Performance** | Auth concerns? Data access controls? Will this scale? |

### Task Decomposition

**Break every feature into sub-tasks:**

1. **Atomic units** - Each sub-task should be independently testable
2. **Clear boundaries** - One responsibility per sub-task
3. **Dependency mapping** - Identify which sub-tasks block others

**Sub-task template:**
```
[TASK-X.Y] Brief description
- Input: What this receives
- Output: What this produces
- Tests: How to verify it works
- Blocks: [TASK-X.Z] (if any)
```

## Quality Checklist (MANDATORY)

**Before marking ANY task complete:**

<!-- CUSTOMIZE: Adjust commands to match your project -->
```
[ ] Type check     → npm run typecheck      → ZERO errors
[ ] Lint           → npm run lint           → ZERO errors
[ ] Format         → npm run format         → Applied
[ ] Tests pass     → npm run test           → ALL green
[ ] Tests written  → New code has tests     → See coverage rules
[ ] Build works    → npm run build          → Succeeds
```

### Test Coverage Requirements

| Code Type | Requirement |
|-----------|-------------|
| Service/utility | 80%+ coverage, test happy path + errors + edges |
| API endpoint | Test success + validation + auth errors |
| Component | Test renders + interactions + props |
| State machine | Test ALL transitions |

## Anti-Patterns (DO NOT)

<!-- CUSTOMIZE: Add your project-specific anti-patterns -->
```typescript
// Don't use `any`
const data: any = response;

// Don't skip error handling
const result = await riskyOperation(); // No try-catch

// Don't hardcode configuration
const apiUrl = 'https://api.example.com';

// Don't mutate parameters
function process(items: Item[]) { items.push(x); }
```

## Getting Help

| Need | Location |
|------|----------|
| What's implemented | `docs/PROGRESS.md` |
| Task breakdown | `docs/tasks/TASK_INDEX.md` |
| Navigation help | `docs/CONTEXT_INDEX.md` |
| Why decision was made | `docs/decisions/*.md` |

---
*Last updated: [Date] | [Team/Project Name]*
