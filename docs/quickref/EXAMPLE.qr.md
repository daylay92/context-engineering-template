# Orders Quick Reference

> **Full details**: `docs/domains/ORDERS.md`

<!--
  ANNOTATION: This is an example quickref file showing the format.
  Quick reference files are optimized for fast lookups - entity fields,
  enums, endpoints, and basic relationships. Keep them under 120 lines.

  For business logic, state machines, and workflows, see the full
  domain file in docs/domains/.
-->

## Entity: Order

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | UUID | auto | PK |
| organization_id | UUID | yes | FK → organizations, tenant isolation |
| order_number | string(50) | auto | Format: ORD-{YYYY}-{SEQ} |
| customer_id | UUID | yes | FK → customers |
| status | enum | yes | OrderStatus |
| total_amount | decimal(12,2) | yes | |
| currency | string(3) | yes | Default: USD |
| shipping_address | jsonb | no | Address object |
| notes | text | no | |
| placed_at | timestamp | no | When order was placed |
| shipped_at | timestamp | no | When order was shipped |
| delivered_at | timestamp | no | When order was delivered |
| cancelled_at | timestamp | no | When order was cancelled |
| created_at | timestamp | auto | |
| created_by | UUID | yes | |
| updated_at | timestamp | auto | |

## Enums

```typescript
enum OrderStatus {
  DRAFT = 'DRAFT',           // Being created
  PENDING = 'PENDING',       // Awaiting payment
  CONFIRMED = 'CONFIRMED',   // Payment received
  PROCESSING = 'PROCESSING', // Being prepared
  SHIPPED = 'SHIPPED',       // In transit
  DELIVERED = 'DELIVERED',   // Received by customer
  CANCELLED = 'CANCELLED',   // Cancelled
  REFUNDED = 'REFUNDED'      // Money returned
}

enum PaymentMethod {
  CREDIT_CARD = 'CREDIT_CARD',
  BANK_TRANSFER = 'BANK_TRANSFER',
  CASH = 'CASH'
}
```

## State Transitions

```
DRAFT → PENDING, CANCELLED
PENDING → CONFIRMED, CANCELLED
CONFIRMED → PROCESSING, CANCELLED, REFUNDED
PROCESSING → SHIPPED, CANCELLED
SHIPPED → DELIVERED, REFUNDED
DELIVERED → REFUNDED
CANCELLED → (terminal)
REFUNDED → (terminal)
```

## API Endpoints

| Method | Path | Description | Permission |
|--------|------|-------------|------------|
| GET | /orders | List orders | order:view |
| GET | /orders/:id | Get order details | order:view |
| POST | /orders | Create order (draft) | order:create |
| PUT | /orders/:id | Update order | order:update |
| DELETE | /orders/:id | Cancel draft order | order:delete |
| POST | /orders/:id/place | Place order | order:update |
| POST | /orders/:id/confirm | Confirm payment | order:confirm |
| POST | /orders/:id/ship | Mark as shipped | order:ship |
| POST | /orders/:id/deliver | Mark as delivered | order:deliver |
| POST | /orders/:id/cancel | Cancel order | order:cancel |
| POST | /orders/:id/refund | Refund order | order:refund |
| GET | /orders/:id/items | Get order items | order:view |

## Key Relationships

```
Order → Customer (many-to-one)
Order → Organization (many-to-one)
Order → OrderItem (one-to-many)
Order → Payment (one-to-many)
Order → Shipment (one-to-one)
```

## Cross-Domain Triggers

| Action | Triggers |
|--------|----------|
| confirm() | Inventory.reserve(), Payment.capture() |
| ship() | Shipment.create(), Notification.send() |
| cancel() | Inventory.release(), Payment.refund() |
| refund() | Payment.refund(), Notification.send() |

---
*~95 lines | For business rules, workflows → `docs/domains/ORDERS.md`*
