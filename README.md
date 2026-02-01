# Context Engineering Template

> A reusable template for building AI-ready codebases that actually understand your project.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## What is Context Engineering?

Context Engineering is the practice of designing documentation systems that help AI coding assistants (Claude, Cursor, Copilot) understand your codebase deeply and generate accurate, consistent code.

Instead of repeating yourself every conversation, you build a structured context system that the AI can reference, resulting in:

- **Consistent code** that follows your patterns
- **Accurate implementations** that understand your business rules
- **Reduced repetition** - explain once, use everywhere
- **Faster development** - AI hits the ground running

## Quick Start

### 1. Fork This Repository

Click the "Use this template" button or fork this repo.

### 2. Customize CLAUDE.md

Edit `CLAUDE.md` with your project details:

```markdown
# [Your Project Name] - AI Development Context

## Project Identity
**[Your Project]** is a [description]...

## Tech Stack
| Layer | Technology | Version |
|-------|------------|---------|
| Backend | Express | 4.x |
...
```

### 3. Create Your Domain Files

For each major feature/domain in your project:

1. Copy `docs/quickref/_TEMPLATE.qr.md` to `docs/quickref/YOUR_DOMAIN.qr.md`
2. Copy `docs/domains/_TEMPLATE.md` to `docs/domains/YOUR_DOMAIN.md`
3. Fill in the entity fields, enums, endpoints, and business rules

### 4. Set Up Task Tracking

1. Copy `docs/tasks/00-example/` to `docs/tasks/01-your-feature/`
2. Update `docs/tasks/TASK_INDEX.md` with your features
3. Define tasks for each feature

### 5. Start Using It

Reference the files in your AI conversations:

**In Cursor:**
```
@CLAUDE.md @docs/quickref/YOUR_DOMAIN.qr.md

Create the User entity with the fields defined in the quickref
```

**In Claude Code:**
```
Read docs/domains/YOUR_DOMAIN.md and implement the state machine
```

## Template Structure

```
context-engineering-template/
├── CLAUDE.md                    # Main context file (always loaded)
├── .cursorrules                 # Cursor IDE variant
├── README.md                    # This file
├── LICENSE                      # MIT License
│
├── docs/
│   ├── PROGRESS.md              # Project status tracker
│   ├── CONTEXT_INDEX.md         # Navigation guide
│   │
│   ├── quickref/                # Tier 1: Quick lookups (~100 lines)
│   │   ├── _TEMPLATE.qr.md      # Blank template
│   │   └── EXAMPLE.qr.md        # Annotated example
│   │
│   ├── domains/                 # Tier 2: Full context (~400 lines)
│   │   ├── _TEMPLATE.md         # Blank template
│   │   └── EXAMPLE.md           # Example with state machine
│   │
│   ├── patterns/                # Tier 3: Implementation guides
│   │   ├── _TEMPLATE.md         # Blank template
│   │   ├── API.md               # REST API patterns
│   │   ├── DATABASE.md          # Database patterns
│   │   └── TESTING.md           # Testing patterns
│   │
│   ├── decisions/               # Architecture Decision Records
│   │   ├── _TEMPLATE.md         # ADR template
│   │   └── 001-example.md       # Example decision
│   │
│   └── tasks/                   # Task breakdown system
│       ├── TASK_INDEX.md        # Master tracker
│       ├── README.md            # How to use tasks
│       ├── context-slices/
│       │   └── README.md        # Context routing table
│       └── 00-example/
│           └── tasks.md         # Example feature tasks
│
└── examples/                    # Starter examples (coming soon)
    └── saas-app/
```

## The Three-Tier Architecture

Context is organized in three tiers, loaded based on task complexity:

### Tier 1: Quick Reference (~100 lines, ~1,500 tokens)
- Entity fields, types, enums
- API endpoint signatures
- Basic relationships
- **Use for:** Simple CRUD, quick lookups

### Tier 2: Domain Context (~400 lines, ~5,000 tokens)
- Full state machines with diagrams
- Business rules and validation
- Workflow implementations
- **Use for:** Complex features, state transitions

### Tier 3: Pattern Guides (~300 lines, ~4,000 tokens)
- Implementation patterns
- Code structure examples
- Best practices and anti-patterns
- **Use for:** New implementations, unfamiliar patterns

### Frontend Projects: UI Layer (Optional)

For projects with significant frontend work, add UI-specific context:

```
docs/patterns/ui/
├── FORM_PATTERNS.md      # Modal vs page vs wizard decisions
├── DETAIL_PAGES.md       # Full detail vs focused detail
├── EMPTY_STATES.md       # Empty state patterns
├── SKELETON_LOADERS.md   # Loading state patterns
└── MODALS_TOASTS.md      # Dialogs, notifications

docs/quickref/UI_PATTERNS.qr.md      # Quick UI decision tree
docs/patterns/COMPONENT_METHODOLOGY.md  # Where components live
```

## Token Budget

Keep total context under **15,000 tokens** to leave room for code generation:

| Scenario | Files | ~Tokens |
|----------|-------|---------|
| Simple CRUD | CLAUDE.md + 1 quickref | 5,000 |
| Complex feature | CLAUDE.md + 1 domain + 1 pattern | 11,000 |
| Cross-domain | CLAUDE.md + 2 quickrefs + 1 pattern | 12,000 |

## Key Features

### Context Routing
The system tells the AI exactly which files to load for each task type. See `docs/tasks/context-slices/README.md`.

### State Machine Documentation
Complex domains include visual state diagrams and transition rules that AI can understand and implement correctly.

### Task Breakdown
Features are broken into atomic tasks with clear acceptance criteria, making it easy to track progress and parallelize work.

### Architecture Decision Records
Document the "why" behind decisions so AI doesn't re-debate settled choices.

### Pre-Implementation Phase
For non-trivial tasks, the AI asks clarifying questions before writing code:
- User Value & UX concerns
- Edge cases and error handling
- Conflicts with existing patterns
- Security and performance implications

### Quality Verification
Require the AI to run and report quality checks after completing work:
- Type checking, linting, formatting
- Tests written and passing
- Build succeeds

## Best Practices

1. **Keep quickrefs under 120 lines** - They're for fast lookups
2. **Put business logic in domain files** - Don't duplicate between tiers
3. **Update PROGRESS.md regularly** - AI checks it before each task
4. **One domain = one file** - Don't combine unrelated features
5. **Include code examples** - AI learns from examples better than descriptions
6. **Document anti-patterns** - "DO NOT" sections prevent recurring mistakes
7. **Require quality reports** - AI verifies work when it knows it must report results

## Examples

### Before Context Engineering
```
User: Create a lease activation endpoint

AI: Sure, I'll create a POST /leases/:id/activate endpoint...
[Generates generic code that doesn't know about your state machine,
 tenant isolation, or side effects]
```

### After Context Engineering
```
User: Create a lease activation endpoint
       @docs/domains/LEASING.md @docs/patterns/API.md

AI: I see leases use an 8-state machine and activation requires:
    1. Current status must be APPROVED
    2. Unit availability check
    3. Transaction for lease + unit update
    4. Invoice generation
    5. Activity logging
    6. Notification queueing

    Here's the implementation following your patterns...
[Generates code that matches your exact requirements]
```

## Contributing

Contributions welcome! Please read our contributing guidelines before submitting PRs.

## License

MIT License - see [LICENSE](LICENSE) for details.

## Learn More

Read the full article explaining the methodology: [Context Engineering: Designing AI Systems That Actually Understand Your Codebase](https://dev.to/daylay92/context-engineering-designing-ai-systems-that-actually-understand-your-codebase-28bf)

## Acknowledgments

This template was developed while building [Qace Homes PMS](https://qacehomes.com), a property management system for the Nigerian and South African markets. The patterns emerged from real-world needs to maintain consistency across a complex codebase with AI assistance.

---

**Star this repo** if you find it useful!

Questions? Open an issue or reach out on [Twitter/X](https://twitter.com/daylaynos).
