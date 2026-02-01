# Feature 0: Example Feature

<!--
  ANNOTATION: This is an example task file showing the format.
  Each feature has its own task file with context slice at top
  and tasks broken down by implementation phase.
-->

## Context Slice

Load these files before starting any task in this feature:

```
@docs/domains/EXAMPLE.md           # Order state machine, workflows
@docs/quickref/EXAMPLE.qr.md       # Entity fields, endpoints
```

Additional context if needed:
```
@docs/patterns/API.md              # For controller/DTO tasks
@docs/patterns/DATABASE.md         # For entity/migration tasks
@docs/patterns/TESTING.md          # For test tasks
```

---

## 0.1 Backend Entities

- [ ] **0.1.1** Order entity
  - Fields: id, order_number, customer_id, status, total_amount, currency
  - Relations: belongsTo Customer, hasMany OrderItems
  - Indexes: organization_id, status, customer_id
  - **Done when**: Order entity with all fields, migration runs successfully

- [ ] **0.1.2** Order enums & types
  - OrderStatus: Draft, Pending, Confirmed, Processing, Shipped, Delivered, Cancelled, Refunded
  - PaymentMethod: CreditCard, BankTransfer, Cash
  - **Done when**: Types exported from shared package

- [ ] **0.1.3** OrderItem entity
  - Fields: id, order_id, product_id, quantity, unit_price, discount
  - Relations: belongsTo Order, belongsTo Product
  - **Done when**: OrderItem entity with relations

---

## 0.2 Backend Services

- [ ] **0.2.1** OrderService CRUD
  - Create order (draft status)
  - Auto-generate order number (ORD-YYYY-NNNNN)
  - List with pagination and filters
  - **Done when**: Create/read/update works, tests pass

- [ ] **0.2.2** Order state machine
  - Implement all state transitions from EXAMPLE.md
  - Validate transitions, throw on invalid
  - Side effects: inventory, notifications
  - **Done when**: All transitions work correctly, tests cover all states

- [ ] **0.2.3** Order placement workflow
  - Validate items exist and have inventory
  - Calculate totals
  - Reserve inventory
  - Transition to PENDING status
  - **Done when**: Place order works end-to-end

- [ ] **0.2.4** Order cancellation workflow
  - Validate order is cancellable
  - Release inventory
  - Process refund if applicable
  - Send notification
  - **Done when**: Cancel works for all valid source states

---

## 0.3 Backend API

- [ ] **0.3.1** Order DTOs
  - CreateOrderDto (with items)
  - UpdateOrderDto
  - OrderResponseDto
  - OrderQueryDto (filters, pagination)
  - **Done when**: DTOs validated, swagger documented

- [ ] **0.3.2** OrderController endpoints
  - CRUD endpoints
  - POST /orders/:id/place
  - POST /orders/:id/confirm
  - POST /orders/:id/ship
  - POST /orders/:id/deliver
  - POST /orders/:id/cancel
  - **Done when**: All endpoints functional, permissions applied

- [ ] **0.3.3** Order permissions
  - order:view, order:create, order:update, order:cancel
  - Role-based restrictions
  - **Done when**: RBAC tests pass

---

## 0.4 Frontend Pages

- [ ] **0.4.1** Orders list page
  - Route: /dashboard/orders
  - Status tabs: All, Pending, Confirmed, Shipped, Delivered
  - Filters: Date range, Customer
  - **Done when**: List page with tabs works

- [ ] **0.4.2** Order detail page
  - Route: /dashboard/orders/[id]
  - Header: Status badge, order number, customer info
  - Tabs: Overview, Items, Timeline
  - Action buttons: contextual based on status
  - **Done when**: Detail page complete

- [ ] **0.4.3** Order creation flow
  - Select customer
  - Add items
  - Review and submit
  - **Done when**: Can create order through UI

---

## 0.5 Frontend Components

- [ ] **0.5.1** OrderCard component
  - Order number, status, total, date
  - Status badge with colors
  - **Done when**: Card renders correctly

- [ ] **0.5.2** OrderTable component
  - Sortable columns
  - Status pills
  - Row click to navigate
  - **Done when**: Table works with mock data

- [ ] **0.5.3** OrderForm component
  - Customer selector
  - Item list with add/remove
  - Total calculation
  - **Done when**: Form validates and submits

- [ ] **0.5.4** OrderTimeline component
  - Shows status history
  - Timestamps for each transition
  - **Done when**: Timeline renders with test data

---

## Acceptance Criteria Summary

Before marking this feature complete:

- [ ] All 15 tasks checked off
- [ ] Unit tests for service (80%+ coverage)
- [ ] Integration tests for controller
- [ ] State machine tests (all transitions)
- [ ] E2E test for happy path
- [ ] Documentation updated
