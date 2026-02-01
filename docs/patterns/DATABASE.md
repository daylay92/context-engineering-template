# Database Patterns

> Implementation guide for database entities, migrations, queries, and data access patterns.

<!--
  ANNOTATION: This is a framework-agnostic database pattern guide.
  Adapt to your specific ORM (TypeORM, Prisma, Sequelize, SQLAlchemy, etc.)
-->

## Entity Structure

### Base Entity Pattern

```typescript
// Every entity should extend a base with common fields
abstract class BaseEntity {
  id: string;           // UUID primary key
  created_at: Date;     // Auto-set on creation
  updated_at: Date;     // Auto-updated on changes
}

// For multi-tenant applications
abstract class TenantEntity extends BaseEntity {
  organization_id: string;  // FK to organizations table
}

// For entities that track who made changes
abstract class AuditableEntity extends TenantEntity {
  created_by: string;       // User ID who created
  updated_by?: string;      // User ID who last updated
}

// For entities that support soft delete
abstract class SoftDeletableEntity extends AuditableEntity {
  deleted_at?: Date;        // Null = not deleted
}
```

### Entity Example

```typescript
// products table
class Product extends SoftDeletableEntity {
  name: string;             // varchar(255), required
  description?: string;     // text, optional
  sku: string;              // varchar(50), unique per org
  type: ProductType;        // enum
  status: ProductStatus;    // enum, default: DRAFT
  price: number;            // decimal(12,2)
  metadata?: object;        // jsonb

  // Relationships
  category_id: string;      // FK to categories
  category: Category;       // Relation object
  variants: ProductVariant[]; // One-to-many
}
```

---

## Column Type Reference

| Data Type | Database Type | Notes |
|-----------|---------------|-------|
| Short string | `varchar(N)` | Always specify length |
| Long text | `text` | For descriptions, notes |
| Integer | `int` or `bigint` | Use bigint for IDs |
| Decimal/Money | `decimal(12,2)` | Precision for currency |
| Boolean | `boolean` | Default should be explicit |
| Date only | `date` | No time component |
| Timestamp | `timestamptz` | Always use timezone-aware |
| Enum | `enum` or `varchar` | Depends on DB support |
| JSON | `jsonb` | For flexible data |
| UUID | `uuid` | For primary/foreign keys |

---

## Relationship Patterns

### Many-to-One (Most Common)

```typescript
// Product belongs to Category
class Product {
  category_id: string;      // Foreign key column
  category: Category;       // Relation for eager loading

  // Index on FK for query performance
  // @Index(['organization_id', 'category_id'])
}
```

### One-to-Many

```typescript
// Category has many Products
class Category {
  products: Product[];      // Array of related entities
}
```

### Many-to-Many (via Join Table)

```typescript
// Products can be in multiple Collections
// Collections can have multiple Products

// Join table: product_collections
class ProductCollection {
  product_id: string;       // Composite PK part 1
  collection_id: string;    // Composite PK part 2
  added_at: Date;           // Extra metadata
  position: number;         // Ordering

  product: Product;
  collection: Collection;
}

// Index: (collection_id, product_id) UNIQUE
```

### Self-Referential

```typescript
// Categories can have parent categories
class Category {
  parent_id?: string;       // FK to same table
  parent?: Category;        // Parent relation
  children: Category[];     // Child relations
}
```

---

## Index Strategy

### When to Add Indexes

```typescript
// 1. Foreign keys (always)
// @Index(['organization_id'])
// @Index(['category_id'])

// 2. Columns in WHERE clauses
// @Index(['organization_id', 'status'])

// 3. Unique constraints
// @Index(['organization_id', 'sku'], { unique: true })

// 4. Composite for common queries
// @Index(['organization_id', 'status', 'created_at'])

// 5. Partial indexes for filtered queries
// CREATE INDEX idx_active_products ON products(organization_id)
//   WHERE status = 'ACTIVE' AND deleted_at IS NULL;
```

### Index Naming Convention

```
idx_{table}_{columns}
idx_products_org_status
idx_products_sku_unique
```

---

## Migration Patterns

### Migration Structure

```typescript
// Format: YYYYMMDDHHMMSS_description.ts
// Example: 20260115143000_add_product_sku.ts

class AddProductSku {
  async up(queryRunner): Promise<void> {
    // Step 1: Add column as nullable
    await queryRunner.query(`
      ALTER TABLE products ADD COLUMN sku varchar(50)
    `);

    // Step 2: Backfill data
    await queryRunner.query(`
      UPDATE products SET sku = CONCAT('SKU-', id::text)
      WHERE sku IS NULL
    `);

    // Step 3: Add NOT NULL constraint
    await queryRunner.query(`
      ALTER TABLE products ALTER COLUMN sku SET NOT NULL
    `);

    // Step 4: Add unique index
    await queryRunner.query(`
      CREATE UNIQUE INDEX idx_products_org_sku
      ON products(organization_id, sku)
    `);
  }

  async down(queryRunner): Promise<void> {
    await queryRunner.query(`DROP INDEX idx_products_org_sku`);
    await queryRunner.query(`ALTER TABLE products DROP COLUMN sku`);
  }
}
```

### Migration Best Practices

```typescript
// DO: Create indexes concurrently for large tables
await queryRunner.query(`
  CREATE INDEX CONCURRENTLY idx_orders_status
  ON orders(organization_id, status)
`);

// DO: Break large data migrations into batches
let processed = 0;
while (true) {
  const result = await queryRunner.query(`
    UPDATE orders SET new_field = calculate(old_field)
    WHERE new_field IS NULL
    LIMIT 1000
  `);
  if (result.affected === 0) break;
  processed += result.affected;
}

// DON'T: Lock tables for too long
// Avoid: ALTER TABLE orders ADD COLUMN ... DEFAULT ...
// Instead: Add nullable, backfill, then set NOT NULL
```

---

## Query Patterns

### Basic Queries with Tenant Isolation

```typescript
// CRITICAL: Always include organization_id
async function findByStatus(orgId: string, status: Status): Promise<Product[]> {
  return db.products.find({
    where: {
      organization_id: orgId,  // Always include!
      status,
      deleted_at: null,        // Respect soft deletes
    },
    order: { created_at: 'DESC' },
  });
}
```

### Query Builder for Complex Queries

```typescript
async function findWithStats(orgId: string, filters: Filters): Promise<ProductStats[]> {
  const query = db.products
    .createQueryBuilder('p')
    .leftJoin('p.order_items', 'oi')
    .select([
      'p.id',
      'p.name',
      'COUNT(oi.id) as order_count',
      'SUM(oi.quantity) as total_sold',
    ])
    .where('p.organization_id = :orgId', { orgId })
    .andWhere('p.deleted_at IS NULL')
    .groupBy('p.id');

  if (filters.status) {
    query.andWhere('p.status = :status', { status: filters.status });
  }

  if (filters.category_id) {
    query.andWhere('p.category_id = :categoryId', { categoryId: filters.category_id });
  }

  return query.getRawMany();
}
```

### Avoiding N+1 Queries

```typescript
// DON'T: N+1 query problem
const products = await db.products.find();
for (const product of products) {
  product.category = await db.categories.findOne(product.category_id);
}

// DO: Eager load relations
const products = await db.products.find({
  relations: ['category'],
});

// OR: Use query builder with joins
const products = await db.products
  .createQueryBuilder('p')
  .leftJoinAndSelect('p.category', 'c')
  .where('p.organization_id = :orgId', { orgId })
  .getMany();
```

---

## Transaction Patterns

```typescript
async function transferInventory(
  fromWarehouse: string,
  toWarehouse: string,
  productId: string,
  quantity: number
): Promise<void> {
  await db.transaction(async (manager) => {
    // Lock the inventory rows
    const fromInventory = await manager.findOne(Inventory, {
      where: { warehouse_id: fromWarehouse, product_id: productId },
      lock: { mode: 'pessimistic_write' },
    });

    if (!fromInventory || fromInventory.quantity < quantity) {
      throw new Error('Insufficient inventory');
    }

    // Decrease source
    fromInventory.quantity -= quantity;
    await manager.save(fromInventory);

    // Increase destination (upsert)
    await manager.upsert(Inventory, {
      warehouse_id: toWarehouse,
      product_id: productId,
      quantity: quantity,
    }, ['warehouse_id', 'product_id']);

    // Log the transfer
    await manager.insert(InventoryTransfer, {
      from_warehouse_id: fromWarehouse,
      to_warehouse_id: toWarehouse,
      product_id: productId,
      quantity,
      transferred_at: new Date(),
    });
  });
}
```

---

## Common Pitfalls

```typescript
// DON'T: Forget tenant isolation
async function findAll() {
  return db.products.find();  // SECURITY BUG!
}

// DO: Always filter by organization_id
async function findAll(orgId: string) {
  return db.products.find({ where: { organization_id: orgId } });
}

// DON'T: Select everything when you only need some fields
const products = await db.products.find({ relations: ['category', 'variants', 'images'] });

// DO: Select only what you need
const products = await db.products.find({
  select: ['id', 'name', 'price'],
  relations: ['category'],
});

// DON'T: Use varchar without length
// type: 'varchar'  // Will use max length!

// DO: Always specify length
// type: 'varchar', length: 255
```

---

*~280 lines | Use with: Entity schemas from quickref files*
