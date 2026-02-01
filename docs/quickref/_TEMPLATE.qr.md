# [Domain Name] Quick Reference

> **Full details**: `docs/domains/[DOMAIN].md`

## Entity: [EntityName]

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | UUID | auto | PK |
| organization_id | UUID | yes | FK, tenant isolation |
| name | string(255) | yes | |
| status | enum | yes | [EnumName] |
| created_at | timestamp | auto | |
| updated_at | timestamp | auto | |

## Enums

```typescript
enum [StatusEnum] {
  DRAFT = 'DRAFT',
  ACTIVE = 'ACTIVE',
  ARCHIVED = 'ARCHIVED'
}
```

## State Transitions

```
DRAFT → ACTIVE, ARCHIVED
ACTIVE → ARCHIVED
ARCHIVED → (terminal)
```

## API Endpoints

| Method | Path | Description | Permission |
|--------|------|-------------|------------|
| GET | /[resources] | List all | [resource]:view |
| GET | /[resources]/:id | Get by ID | [resource]:view |
| POST | /[resources] | Create new | [resource]:create |
| PUT | /[resources]/:id | Update | [resource]:update |
| DELETE | /[resources]/:id | Archive | [resource]:delete |

## Key Relationships

```
[Entity] → [RelatedEntity] (many-to-one)
[Entity] → [OtherEntity] (one-to-many)
```

## Cross-Domain Triggers

| Action | Triggers |
|--------|----------|
| create() | [What happens in other domains] |
| archive() | [What happens in other domains] |

---
*~50-100 lines | For business rules → `docs/domains/[DOMAIN].md`*
