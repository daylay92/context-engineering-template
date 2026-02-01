# [Domain Name] - Full Context

> **Quick reference**: `docs/quickref/[DOMAIN].qr.md`

## Overview

[Brief description of what this domain handles and its role in the system.]

---

## State Machine

### States

```typescript
enum [EntityStatus] {
  STATE_ONE = 'STATE_ONE',
  STATE_TWO = 'STATE_TWO',
  STATE_THREE = 'STATE_THREE',
  TERMINAL = 'TERMINAL'
}
```

### State Diagram

```
                    ┌──────────────┐
                    │  STATE_ONE   │
                    └──────┬───────┘
                           │ action()
                           ▼
            ┌──────────────────────────────┐
            │         STATE_TWO            │
            └──────┬────────────┬──────────┘
                   │            │
          action1()│            │action2()
                   ▼            ▼
            ┌──────────┐  ┌──────────┐
            │STATE_THREE│  │ TERMINAL │
            └──────────┘  └──────────┘
```

### Transition Rules

```typescript
const TRANSITIONS: Record<Status, Status[]> = {
  [Status.STATE_ONE]: [Status.STATE_TWO],
  [Status.STATE_TWO]: [Status.STATE_THREE, Status.TERMINAL],
  [Status.STATE_THREE]: [Status.TERMINAL],
  [Status.TERMINAL]: [], // Terminal state
};
```

---

## Core Workflow: [Workflow Name]

```typescript
async performAction(context: Context, entityId: string): Promise<Entity> {
  return this.dataSource.transaction(async (manager) => {
    // 1. Fetch entity with tenant isolation
    const entity = await manager.findOne(Entity, {
      where: { id: entityId, organization_id: context.organizationId },
      relations: ['related'],
    });

    if (!entity) {
      throw new NotFoundException('Entity not found');
    }

    // 2. Validate state transition
    if (entity.status !== Status.STATE_ONE) {
      throw new BusinessRuleException('INVALID_STATUS',
        `Cannot perform action in ${entity.status} status`);
    }

    // 3. Apply business rules
    // [Add validation logic here]

    // 4. Update entity
    entity.status = Status.STATE_TWO;
    entity.updated_at = new Date();
    await manager.save(entity);

    // 5. Side effects
    // [Update related entities, send notifications, etc.]

    // 6. Log activity
    await this.activityService.log({
      entity_type: 'entity',
      entity_id: entity.id,
      action: 'ACTION_PERFORMED',
    });

    return entity;
  });
}
```

---

## Business Rules

### Rule 1: [Rule Name]

[Description of the rule and when it applies]

```typescript
// Implementation example
function validateRule(entity: Entity): void {
  if (!condition) {
    throw new BusinessRuleException('RULE_CODE', 'Rule violation message');
  }
}
```

### Rule 2: [Rule Name]

[Description]

---

## Calculations

### [Calculation Name]

```typescript
function calculate(input: Input): number {
  // Step 1: [description]
  // Step 2: [description]
  return result;
}
```

---

## Scheduled Jobs

### [Job Name]

```typescript
// Run [frequency]
async runJob(): Promise<void> {
  // Find entities matching criteria
  const entities = await this.repo.find({
    where: { /* criteria */ },
  });

  for (const entity of entities) {
    // Process each entity
  }
}
```

---

## Implementation Status

See `docs/PROGRESS.md` for current implementation status.

---

*~200-400 lines | Quick reference: `docs/quickref/[DOMAIN].qr.md`*
