# Testing Patterns

> Implementation guide for unit tests, integration tests, and end-to-end tests.

<!--
  ANNOTATION: This is a framework-agnostic testing pattern guide.
  Adapt to your specific testing framework (Jest, Vitest, Mocha, pytest, etc.)
-->

## Test Structure

```
src/
├── services/
│   ├── order.service.ts
│   └── order.service.spec.ts      # Unit tests (same folder)
├── controllers/
│   ├── order.controller.ts
│   └── order.controller.spec.ts   # Integration tests
└── test/
    ├── e2e/
    │   └── orders.e2e.spec.ts     # End-to-end tests
    ├── fixtures/
    │   └── order.fixtures.ts      # Test data factories
    └── helpers/
        └── test-utils.ts          # Test utilities
```

---

## Unit Tests (Services)

### Basic Service Test

```typescript
describe('OrderService', () => {
  let service: OrderService;
  let mockRepo: MockRepository<Order>;
  let mockInventory: MockService;
  const mockContext = createMockContext();

  beforeEach(() => {
    mockRepo = createMockRepository();
    mockInventory = createMockService();

    service = new OrderService(mockRepo, mockInventory);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('findAll', () => {
    it('should return paginated orders for organization', async () => {
      // Arrange
      const orders = [orderFixtures.confirmed()];
      mockRepo.findAndCount.mockResolvedValue([orders, 1]);

      // Act
      const result = await service.findAll(mockContext, { page: 1, limit: 10 });

      // Assert
      expect(result.data).toEqual(orders);
      expect(result.meta.total).toBe(1);
      expect(mockRepo.findAndCount).toHaveBeenCalledWith(
        expect.objectContaining({
          where: { organization_id: mockContext.organizationId },
        })
      );
    });

    it('should filter by status when provided', async () => {
      mockRepo.findAndCount.mockResolvedValue([[], 0]);

      await service.findAll(mockContext, { status: 'PENDING' });

      expect(mockRepo.findAndCount).toHaveBeenCalledWith(
        expect.objectContaining({
          where: expect.objectContaining({ status: 'PENDING' }),
        })
      );
    });
  });

  describe('create', () => {
    it('should create order with generated number', async () => {
      const dto = { customer_id: 'cust-1', items: [{ product_id: 'prod-1', quantity: 2 }] };
      const expected = { ...dto, order_number: 'ORD-2026-00001', id: 'order-1' };

      mockRepo.create.mockReturnValue(expected);
      mockRepo.save.mockResolvedValue(expected);

      const result = await service.create(mockContext, dto);

      expect(result.order_number).toMatch(/^ORD-\d{4}-\d{5}$/);
      expect(mockRepo.save).toHaveBeenCalled();
    });

    it('should throw on empty items', async () => {
      const dto = { customer_id: 'cust-1', items: [] };

      await expect(service.create(mockContext, dto))
        .rejects.toThrow('Order must have at least one item');
    });
  });
});
```

### Testing State Machines

```typescript
describe('OrderService - State Transitions', () => {
  describe('confirm', () => {
    it('should transition PENDING -> CONFIRMED', async () => {
      const order = orderFixtures.pending();
      mockRepo.findOne.mockResolvedValue(order);
      mockRepo.save.mockImplementation(o => Promise.resolve(o));

      const result = await service.confirm(mockContext, order.id, 'PAY-123');

      expect(result.status).toBe('CONFIRMED');
      expect(result.payment_reference).toBe('PAY-123');
    });

    it('should reject invalid transition DRAFT -> CONFIRMED', async () => {
      const order = orderFixtures.draft();
      mockRepo.findOne.mockResolvedValue(order);

      await expect(service.confirm(mockContext, order.id, 'PAY-123'))
        .rejects.toThrow('Cannot confirm order in DRAFT status');
    });

    it('should commit inventory reservation on confirmation', async () => {
      const order = orderFixtures.pending();
      mockRepo.findOne.mockResolvedValue(order);

      await service.confirm(mockContext, order.id, 'PAY-123');

      expect(mockInventory.commit).toHaveBeenCalledWith(order.id);
    });
  });

  // Test all valid transitions systematically
  const validTransitions = [
    ['DRAFT', 'PENDING', 'place'],
    ['PENDING', 'CONFIRMED', 'confirm'],
    ['CONFIRMED', 'PROCESSING', 'process'],
    ['PROCESSING', 'SHIPPED', 'ship'],
    ['SHIPPED', 'DELIVERED', 'deliver'],
  ];

  it.each(validTransitions)(
    'should allow %s -> %s via %s()',
    async (from, to, method) => {
      const order = { ...orderFixtures.base(), status: from };
      mockRepo.findOne.mockResolvedValue(order);
      mockRepo.save.mockImplementation(o => Promise.resolve(o));

      const result = await service[method](mockContext, order.id);

      expect(result.status).toBe(to);
    }
  );

  // Test invalid transitions
  const invalidTransitions = [
    ['DRAFT', 'CONFIRMED'],
    ['PENDING', 'SHIPPED'],
    ['CANCELLED', 'ACTIVE'],
  ];

  it.each(invalidTransitions)(
    'should reject %s -> %s transition',
    async (from, to) => {
      const order = { ...orderFixtures.base(), status: from };
      mockRepo.findOne.mockResolvedValue(order);

      // Try all methods that would result in 'to' status
      await expect(service.transitionTo(mockContext, order.id, to))
        .rejects.toThrow(/Cannot transition/);
    }
  );
});
```

---

## Integration Tests (Controllers)

```typescript
describe('OrderController (Integration)', () => {
  let app: Application;
  let authToken: string;

  beforeAll(async () => {
    app = await createTestApp();
    authToken = await createAuthToken(app, { role: 'ADMIN' });
  });

  afterAll(async () => {
    await app.close();
  });

  describe('GET /orders', () => {
    it('should return 401 without auth token', async () => {
      await request(app)
        .get('/orders')
        .expect(401);
    });

    it('should return orders for authenticated user', async () => {
      const response = await request(app)
        .get('/orders')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      expect(response.body).toHaveProperty('data');
      expect(response.body).toHaveProperty('meta');
      expect(Array.isArray(response.body.data)).toBe(true);
    });

    it('should filter by status', async () => {
      const response = await request(app)
        .get('/orders?status=PENDING')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      response.body.data.forEach(order => {
        expect(order.status).toBe('PENDING');
      });
    });

    it('should paginate results', async () => {
      const response = await request(app)
        .get('/orders?page=1&limit=5')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      expect(response.body.data.length).toBeLessThanOrEqual(5);
      expect(response.body.meta.page).toBe(1);
      expect(response.body.meta.limit).toBe(5);
    });
  });

  describe('POST /orders', () => {
    it('should create order with valid data', async () => {
      const dto = {
        customer_id: 'cust-123',
        items: [{ product_id: 'prod-1', quantity: 2, unit_price: 29.99 }],
      };

      const response = await request(app)
        .post('/orders')
        .set('Authorization', `Bearer ${authToken}`)
        .send(dto)
        .expect(201);

      expect(response.body.order_number).toBeDefined();
      expect(response.body.status).toBe('DRAFT');
    });

    it('should return 400 for invalid data', async () => {
      const response = await request(app)
        .post('/orders')
        .set('Authorization', `Bearer ${authToken}`)
        .send({ customer_id: '' })
        .expect(400);

      expect(response.body.error.code).toBe('VALIDATION_ERROR');
    });

    it('should return 403 without create permission', async () => {
      const viewerToken = await createAuthToken(app, { role: 'VIEWER' });

      await request(app)
        .post('/orders')
        .set('Authorization', `Bearer ${viewerToken}`)
        .send({ customer_id: 'cust-123', items: [] })
        .expect(403);
    });
  });
});
```

---

## End-to-End Tests (Browser)

```typescript
// Using Playwright or Cypress
describe('Orders Page', () => {
  beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
  });

  test('should display order list', async ({ page }) => {
    await page.goto('/orders');

    await expect(page.locator('h1')).toContainText('Orders');
    await expect(page.locator('[data-testid="order-row"]').first()).toBeVisible();
  });

  test('should create new order', async ({ page }) => {
    await page.goto('/orders');
    await page.click('[data-testid="new-order-btn"]');

    // Fill form
    await page.selectOption('[name="customer_id"]', 'cust-123');
    await page.click('[data-testid="add-item"]');
    await page.selectOption('[name="items.0.product_id"]', 'prod-1');
    await page.fill('[name="items.0.quantity"]', '2');

    await page.click('button[type="submit"]');

    // Verify success
    await expect(page.locator('[data-testid="toast-success"]')).toBeVisible();
    await expect(page.locator('text=ORD-')).toBeVisible();
  });

  test('should filter orders by status', async ({ page }) => {
    await page.goto('/orders');

    await page.selectOption('[data-testid="status-filter"]', 'PENDING');
    await page.waitForResponse(resp => resp.url().includes('/orders'));

    const statuses = await page.locator('[data-testid="order-status"]').allTextContents();
    statuses.forEach(status => expect(status).toBe('Pending'));
  });
});
```

---

## Test Fixtures

```typescript
// test/fixtures/order.fixtures.ts
export const orderFixtures = {
  base: (): Partial<Order> => ({
    id: 'order-uuid-1',
    organization_id: 'org-uuid-1',
    order_number: 'ORD-2026-00001',
    customer_id: 'cust-uuid-1',
    status: OrderStatus.DRAFT,
    total_amount: 59.98,
    currency: 'USD',
    created_at: new Date('2026-01-15'),
    updated_at: new Date('2026-01-15'),
  }),

  draft: () => ({
    ...orderFixtures.base(),
    status: OrderStatus.DRAFT,
  }),

  pending: () => ({
    ...orderFixtures.base(),
    id: 'order-uuid-2',
    status: OrderStatus.PENDING,
    placed_at: new Date('2026-01-15'),
  }),

  confirmed: () => ({
    ...orderFixtures.base(),
    id: 'order-uuid-3',
    status: OrderStatus.CONFIRMED,
    payment_reference: 'PAY-123',
  }),

  withItems: () => ({
    ...orderFixtures.base(),
    items: [
      { product_id: 'prod-1', quantity: 2, unit_price: 29.99 },
    ],
  }),
};
```

---

## Test Helpers

```typescript
// test/helpers/test-utils.ts
export function createMockRepository<T>() {
  return {
    find: jest.fn(),
    findOne: jest.fn(),
    findAndCount: jest.fn(),
    create: jest.fn(entity => entity),
    save: jest.fn(entity => Promise.resolve(entity)),
    update: jest.fn(),
    delete: jest.fn(),
    softDelete: jest.fn(),
  };
}

export function createMockContext(): Context {
  return {
    userId: 'user-uuid-1',
    organizationId: 'org-uuid-1',
    role: 'ADMIN',
    permissions: ['*:*'],
  };
}

export async function createTestApp() {
  // Initialize test database
  // Create application instance
  // Return configured app
}

export async function createAuthToken(app: Application, options: { role: string }) {
  // Create test user with role
  // Generate and return JWT token
}
```

---

## Coverage Requirements

| Code Type | Minimum | Notes |
|-----------|---------|-------|
| Services | 80% | All business logic |
| Utils | 90% | Pure functions |
| Controllers | 70% | Integration tests |
| Components | 70% | Renders + interactions |
| State machines | 100% | All transitions |

---

*~300 lines | Run: `npm test` (unit), `npm run test:e2e` (e2e)*
