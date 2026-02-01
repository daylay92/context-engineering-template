# Orders Domain - Full Context

> **Quick reference**: `docs/quickref/ORDERS.qr.md`

<!--
  ANNOTATION: This is an example domain file showing the format.
  Domain files contain full business logic, state machines, workflows,
  and validation rules. Keep them 200-400 lines.

  Load this file when working on complex features, state transitions,
  or business logic. For quick lookups, use the quickref file instead.
-->

## Overview

The Orders domain manages the complete order lifecycle from creation through delivery or cancellation. It includes an 8-state machine governing order status, payment integration, inventory management, and shipping coordination.

---

## State Machine

### States

```typescript
enum OrderStatus {
  DRAFT = 'DRAFT',           // Order being created, not yet placed
  PENDING = 'PENDING',       // Awaiting payment confirmation
  CONFIRMED = 'CONFIRMED',   // Payment received, ready to process
  PROCESSING = 'PROCESSING', // Being prepared/packed
  SHIPPED = 'SHIPPED',       // Handed to carrier
  DELIVERED = 'DELIVERED',   // Received by customer
  CANCELLED = 'CANCELLED',   // Cancelled before delivery
  REFUNDED = 'REFUNDED'      // Money returned after delivery
}
```

### State Diagram

```
                    ┌──────────────┐
                    │    DRAFT     │
                    └──────┬───────┘
                           │ place()
                           ▼
            ┌──────────────────────────────┐
            │          PENDING             │
            └──────┬────────────┬──────────┘
                   │            │
          confirm()│            │cancel()
                   ▼            ▼
            ┌──────────┐  ┌───────────┐
            │ CONFIRMED│  │ CANCELLED │
            └────┬─────┘  └───────────┘
                 │ process()
                 ▼
            ┌──────────────┐
            │  PROCESSING  │
            └──────┬───────┘
                   │ ship()
                   ▼
            ┌──────────────┐
            │   SHIPPED    │
            └──────┬───────┘
                   │ deliver()
                   ▼
            ┌──────────────┐
            │  DELIVERED   │──────┐
            └──────────────┘      │ refund()
                                  ▼
                           ┌──────────┐
                           │ REFUNDED │
                           └──────────┘
```

### Transition Rules

```typescript
const ORDER_TRANSITIONS: Record<OrderStatus, OrderStatus[]> = {
  [OrderStatus.DRAFT]: [
    OrderStatus.PENDING,
    OrderStatus.CANCELLED,
  ],
  [OrderStatus.PENDING]: [
    OrderStatus.CONFIRMED,
    OrderStatus.CANCELLED,
  ],
  [OrderStatus.CONFIRMED]: [
    OrderStatus.PROCESSING,
    OrderStatus.CANCELLED,
    OrderStatus.REFUNDED,
  ],
  [OrderStatus.PROCESSING]: [
    OrderStatus.SHIPPED,
    OrderStatus.CANCELLED,
  ],
  [OrderStatus.SHIPPED]: [
    OrderStatus.DELIVERED,
    OrderStatus.REFUNDED,
  ],
  [OrderStatus.DELIVERED]: [
    OrderStatus.REFUNDED,
  ],
  [OrderStatus.CANCELLED]: [],   // Terminal
  [OrderStatus.REFUNDED]: [],    // Terminal
};
```

---

## Order Placement Workflow

```typescript
async placeOrder(ctx: Context, orderId: string): Promise<Order> {
  return this.dataSource.transaction(async (manager) => {
    const order = await manager.findOne(Order, {
      where: { id: orderId, organization_id: ctx.organizationId },
      relations: ['items', 'customer'],
    });

    if (!order) {
      throw new NotFoundException('Order not found');
    }

    // Validate transition
    if (order.status !== OrderStatus.DRAFT) {
      throw new BusinessRuleException('INVALID_STATUS',
        `Cannot place order in ${order.status} status`);
    }

    // Validate order has items
    if (!order.items || order.items.length === 0) {
      throw new BusinessRuleException('EMPTY_ORDER',
        'Cannot place order with no items');
    }

    // Check inventory availability
    for (const item of order.items) {
      const available = await this.inventoryService.checkAvailability(
        item.product_id,
        item.quantity
      );
      if (!available) {
        throw new BusinessRuleException('INSUFFICIENT_INVENTORY',
          `Insufficient inventory for ${item.product_name}`);
      }
    }

    // Calculate totals
    order.total_amount = this.calculateOrderTotal(order.items);

    // Update status
    order.status = OrderStatus.PENDING;
    order.placed_at = new Date();
    await manager.save(order);

    // Reserve inventory
    for (const item of order.items) {
      await this.inventoryService.reserve(
        item.product_id,
        item.quantity,
        order.id,
        manager
      );
    }

    // Send notification
    await this.notificationService.send({
      type: 'ORDER_PLACED',
      recipient_id: order.customer_id,
      data: { order_number: order.order_number },
    });

    // Log activity
    await this.activityService.log({
      entity_type: 'order',
      entity_id: order.id,
      action: 'PLACED',
      metadata: { order_number: order.order_number },
    });

    return order;
  });
}
```

---

## Order Confirmation Workflow

```typescript
async confirmOrder(ctx: Context, orderId: string, paymentRef: string): Promise<Order> {
  return this.dataSource.transaction(async (manager) => {
    const order = await manager.findOne(Order, {
      where: { id: orderId, organization_id: ctx.organizationId },
    });

    if (!order) {
      throw new NotFoundException('Order not found');
    }

    if (order.status !== OrderStatus.PENDING) {
      throw new BusinessRuleException('INVALID_STATUS',
        'Only pending orders can be confirmed');
    }

    // Verify payment
    const payment = await this.paymentService.verify(paymentRef);
    if (payment.amount < order.total_amount) {
      throw new BusinessRuleException('INSUFFICIENT_PAYMENT',
        'Payment amount is less than order total');
    }

    // Update order
    order.status = OrderStatus.CONFIRMED;
    order.payment_reference = paymentRef;
    await manager.save(order);

    // Commit inventory reservation
    await this.inventoryService.commit(order.id, manager);

    // Log activity
    await this.activityService.log({
      entity_type: 'order',
      entity_id: order.id,
      action: 'CONFIRMED',
      metadata: { payment_reference: paymentRef },
    });

    return order;
  });
}
```

---

## Order Cancellation Workflow

```typescript
async cancelOrder(
  ctx: Context,
  orderId: string,
  reason: string
): Promise<Order> {
  return this.dataSource.transaction(async (manager) => {
    const order = await manager.findOne(Order, {
      where: { id: orderId, organization_id: ctx.organizationId },
    });

    if (!order) {
      throw new NotFoundException('Order not found');
    }

    // Can only cancel orders that haven't shipped
    const cancellableStatuses = [
      OrderStatus.DRAFT,
      OrderStatus.PENDING,
      OrderStatus.CONFIRMED,
      OrderStatus.PROCESSING,
    ];

    if (!cancellableStatuses.includes(order.status)) {
      throw new BusinessRuleException('INVALID_STATUS',
        `Cannot cancel order in ${order.status} status`);
    }

    // Update order
    order.status = OrderStatus.CANCELLED;
    order.cancelled_at = new Date();
    order.cancellation_reason = reason;
    await manager.save(order);

    // Release inventory
    await this.inventoryService.release(order.id, manager);

    // Process refund if payment was made
    if (order.payment_reference) {
      await this.paymentService.refund(order.payment_reference);
    }

    // Send notification
    await this.notificationService.send({
      type: 'ORDER_CANCELLED',
      recipient_id: order.customer_id,
      data: { order_number: order.order_number, reason },
    });

    // Log activity
    await this.activityService.log({
      entity_type: 'order',
      entity_id: order.id,
      action: 'CANCELLED',
      metadata: { reason },
    });

    return order;
  });
}
```

---

## Order Total Calculation

```typescript
function calculateOrderTotal(items: OrderItem[]): number {
  let subtotal = 0;

  for (const item of items) {
    const itemTotal = item.unit_price * item.quantity;
    const discount = item.discount_amount || 0;
    subtotal += itemTotal - discount;
  }

  // Round to 2 decimal places
  return Math.round(subtotal * 100) / 100;
}
```

---

## Order Number Generation

```typescript
async generateOrderNumber(orgId: string, manager: EntityManager): Promise<string> {
  const year = new Date().getFullYear();

  const lastOrder = await manager
    .createQueryBuilder(Order, 'order')
    .where('order.organization_id = :orgId', { orgId })
    .andWhere('order.order_number LIKE :pattern', {
      pattern: `ORD-${year}-%`,
    })
    .orderBy('order.order_number', 'DESC')
    .getOne();

  let sequence = 1;
  if (lastOrder) {
    const lastSeq = parseInt(lastOrder.order_number.split('-')[2]);
    sequence = lastSeq + 1;
  }

  return `ORD-${year}-${sequence.toString().padStart(5, '0')}`;
}

// Example: ORD-2026-00001
```

---

## Scheduled Jobs

### Mark Stale Pending Orders

```typescript
// Run daily
async markStalePendingOrders(): Promise<void> {
  const staleDate = new Date();
  staleDate.setDate(staleDate.getDate() - 7); // 7 days old

  const staleOrders = await this.orderRepo.find({
    where: {
      status: OrderStatus.PENDING,
      placed_at: LessThan(staleDate),
    },
  });

  for (const order of staleOrders) {
    await this.cancelOrder(
      { organizationId: order.organization_id },
      order.id,
      'Automatic cancellation - payment not received'
    );
  }
}
```

---

## Implementation Status

See `docs/PROGRESS.md` for current implementation status.

---

*~350 lines | Quick reference: `docs/quickref/ORDERS.qr.md`*
