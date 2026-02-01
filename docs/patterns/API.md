# API Patterns

> Implementation guide for REST API endpoints, request/response handling, and error management.

<!--
  ANNOTATION: This is a framework-agnostic API pattern guide.
  Adapt the code examples to your specific framework (Express, NestJS, FastAPI, etc.)
-->

## Endpoint Structure

### RESTful Resource Naming

```
GET    /resources           → List all (paginated)
GET    /resources/:id       → Get single resource
POST   /resources           → Create new resource
PUT    /resources/:id       → Update resource (full replace)
PATCH  /resources/:id       → Partial update
DELETE /resources/:id       → Delete/archive resource
```

### Action Endpoints (State Transitions)

```
POST   /resources/:id/submit    → Trigger state change
POST   /resources/:id/approve   → Approval action
POST   /resources/:id/cancel    → Cancellation action
```

### Nested Resources

```
GET    /resources/:id/children      → List children
POST   /resources/:id/children      → Create child
GET    /resources/:id/children/:cid → Get specific child
```

---

## Request Handling

### Query Parameters for Lists

```typescript
interface ListQueryParams {
  // Pagination
  page?: number;        // Page number (1-indexed)
  limit?: number;       // Items per page (default: 20, max: 100)

  // Sorting
  sort_by?: string;     // Field to sort by
  sort_order?: 'asc' | 'desc';

  // Filtering
  status?: string;      // Filter by status
  search?: string;      // Full-text search
  created_after?: Date; // Date range filters
  created_before?: Date;
}
```

### Request Body Validation

```typescript
// Always validate required fields
interface CreateResourceRequest {
  name: string;           // Required, max 255 chars
  description?: string;   // Optional, max 2000 chars
  type: ResourceType;     // Required, must be valid enum
  metadata?: Record<string, unknown>; // Optional JSON
}

// Validation rules
const validationRules = {
  name: { required: true, maxLength: 255, trim: true },
  description: { maxLength: 2000 },
  type: { required: true, enum: Object.values(ResourceType) },
};
```

---

## Response Formats

### Single Resource Response

```typescript
interface ResourceResponse {
  id: string;
  name: string;
  status: string;
  created_at: string;  // ISO 8601 format
  updated_at: string;
  // ... other fields
}
```

### Paginated List Response

```typescript
interface PaginatedResponse<T> {
  data: T[];
  meta: {
    total: number;       // Total items matching query
    page: number;        // Current page
    limit: number;       // Items per page
    total_pages: number; // Total pages
    has_next: boolean;   // Has next page
    has_prev: boolean;   // Has previous page
  };
}
```

### Success Response Wrapper (Optional)

```typescript
interface ApiResponse<T> {
  success: true;
  data: T;
  timestamp: string;
}
```

---

## Error Handling

### Error Response Format

```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string;        // Machine-readable error code
    message: string;     // Human-readable message
    details?: unknown;   // Additional error details
  };
  timestamp: string;
}
```

### Standard HTTP Status Codes

```
200 OK           → Successful GET, PUT, PATCH
201 Created      → Successful POST (resource created)
204 No Content   → Successful DELETE
400 Bad Request  → Validation error, malformed request
401 Unauthorized → Missing or invalid authentication
403 Forbidden    → Authenticated but not authorized
404 Not Found    → Resource doesn't exist
409 Conflict     → Business rule violation (e.g., duplicate)
422 Unprocessable→ Semantic validation error
500 Internal     → Unexpected server error
```

### Error Code Conventions

```typescript
// Format: DOMAIN_ERROR_TYPE
const ERROR_CODES = {
  // Validation errors
  VALIDATION_REQUIRED: 'Field is required',
  VALIDATION_INVALID_FORMAT: 'Invalid format',

  // Business rule errors
  ORDER_ALREADY_SHIPPED: 'Order has already been shipped',
  ORDER_INSUFFICIENT_INVENTORY: 'Insufficient inventory',

  // Authorization errors
  AUTH_TOKEN_EXPIRED: 'Authentication token has expired',
  AUTH_INSUFFICIENT_PERMISSIONS: 'Insufficient permissions',
};
```

---

## Authentication & Authorization

### Auth Header

```
Authorization: Bearer <jwt_token>
```

### Permission Checking Pattern

```typescript
// Before processing request
function checkPermission(user: User, resource: string, action: string): void {
  const permission = `${resource}:${action}`; // e.g., "order:create"

  if (!user.permissions.includes(permission) && !user.permissions.includes('*:*')) {
    throw new ForbiddenError('Insufficient permissions');
  }
}
```

### Tenant Isolation (Multi-tenancy)

```typescript
// CRITICAL: Always filter by organization_id
async function findResources(orgId: string, query: QueryParams) {
  return db.resources.find({
    where: {
      organization_id: orgId,  // Always include this!
      ...buildFilters(query),
    },
  });
}
```

---

## Pagination Implementation

```typescript
async function paginate<T>(
  query: SelectQuery<T>,
  page: number,
  limit: number
): Promise<PaginatedResponse<T>> {
  // Enforce limits
  page = Math.max(1, page);
  limit = Math.min(100, Math.max(1, limit));

  const offset = (page - 1) * limit;

  const [data, total] = await Promise.all([
    query.skip(offset).take(limit).getMany(),
    query.getCount(),
  ]);

  const total_pages = Math.ceil(total / limit);

  return {
    data,
    meta: {
      total,
      page,
      limit,
      total_pages,
      has_next: page < total_pages,
      has_prev: page > 1,
    },
  };
}
```

---

## API Versioning

### URI Versioning (Recommended)

```
/api/v1/resources
/api/v2/resources
```

### Header Versioning (Alternative)

```
Accept: application/vnd.myapi.v1+json
```

---

## Rate Limiting

### Response Headers

```
X-RateLimit-Limit: 100         # Max requests per window
X-RateLimit-Remaining: 95      # Remaining requests
X-RateLimit-Reset: 1640995200  # Window reset timestamp
```

### 429 Response

```typescript
{
  success: false,
  error: {
    code: 'RATE_LIMIT_EXCEEDED',
    message: 'Too many requests. Please retry after 60 seconds.',
    retry_after: 60
  }
}
```

---

## Common Pitfalls

```typescript
// DON'T: Return internal error details in production
catch (error) {
  res.status(500).json({ error: error.stack }); // Exposes internals!
}

// DO: Return safe error messages
catch (error) {
  logger.error('Request failed', { error, requestId });
  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'An unexpected error occurred',
    }
  });
}

// DON'T: Skip tenant isolation
async function getAllOrders() {
  return db.orders.find(); // Security vulnerability!
}

// DO: Always filter by organization
async function getAllOrders(orgId: string) {
  return db.orders.find({ where: { organization_id: orgId } });
}
```

---

*~280 lines | Use with: Domain quickref files for entity schemas*
