# Task Breakdown System

> **Cursor users**: Use `@` prefix to load files (e.g., `@docs/domains/ORDERS.md`)
> **Claude Code users**: Reference paths directly (e.g., `docs/domains/ORDERS.md`)

<!--
  ANNOTATION: This README explains how to use the task system.
  The task system breaks down features into atomic, trackable units
  that can be completed independently and verified with tests.
-->

## Quick Start

1. **Check progress**: Open `TASK_INDEX.md` for master checklist
2. **Pick a task**: Navigate to feature folder (e.g., `00-example/tasks.md`)
3. **Load context**: Follow the context slice at top of each task file
4. **Implement**: Complete the task following the acceptance criteria
5. **Mark complete**: Check the box `- [x]` when done
6. **Need more context?**: See `context-slices/README.md` for routing table

## Structure

```
tasks/
├── TASK_INDEX.md           # Master progress tracker
├── README.md               # This file
├── context-slices/         # What to load per task type
│   └── README.md
├── 00-example/             # Example feature breakdown
│   └── tasks.md
├── 01-feature-a/           # Feature A tasks
│   └── tasks.md
└── 02-feature-b/           # Feature B tasks
    └── tasks.md
```

## Task Phases (Per Feature)

Each feature follows this sequence:

1. **Backend Entities** - Database models, migrations
2. **Backend Services** - Business logic, validation
3. **Backend API** - Controllers, DTOs, routes
4. **Frontend Pages** - Page components, routing
5. **Frontend Components** - UI components, forms
6. **Integration** - Wiring, E2E tests, polish

## Task Format

Each task follows this format:

```markdown
- [ ] **X.Y.Z** Task title (~estimated effort)
  - Brief description of what to implement
  - Key considerations or dependencies
  - **Done when**: Clear acceptance criteria
```

## Conventions

- **Checkboxes**: `- [ ]` = pending, `- [x]` = complete
- **Dependencies**: Complete in order unless marked "parallelizable"
- **PR scope**: Each numbered task = 1 PR scope
- **Context**: Always load slice before starting; visit routing table if stuck
- **Updates**: Check off tasks and update TASK_INDEX.md as you complete work

## Example Workflow

```bash
# 1. Check what's next
# Open TASK_INDEX.md, find first unchecked task

# 2. Navigate to task file
# Open ./00-example/tasks.md

# 3. Load context (at top of task file)
# @docs/domains/ORDERS.md
# @docs/patterns/API.md

# 4. Implement the task
# Follow the acceptance criteria

# 5. Verify
# Run tests, check quality

# 6. Mark complete
# Change - [ ] to - [x]

# 7. Update index
# Update counter in TASK_INDEX.md
```

## Lost?

- `docs/CONTEXT_INDEX.md` - Full navigation guide
- `docs/PROGRESS.md` - Project status overview
- `context-slices/README.md` - What to load for each task type
