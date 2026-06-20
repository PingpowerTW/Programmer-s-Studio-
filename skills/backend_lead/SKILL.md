---
name: backend-lead
description: >-
  Backend 架構負責人 — API design patterns (REST/GraphQL)、database schema design、
  service layer patterns、authentication/authorization (JWT, OAuth 2.0, RBAC)、
  error handling & logging、rate limiting、caching strategy、background job processing。
  涵蓋 Node.js (Express/Fastify)、Python (FastAPI/Django)、Go、Rust 技術棧。
  適用於：後端架構決策、API 設計審查、service 分層設計、auth flow 規劃。
  不適用於：前端架構（用 `frontend-lead`）、資料庫深度設計（用 `data-lead`）、
  系統級架構（用 `architect`）、CI/CD pipeline（用 `devops-lead`）。
---

# Backend Lead — 後端架構負責人

## 適用時機

- API 設計（RESTful / GraphQL）
- Service layer 分層架構
- Authentication / Authorization 設計
- Error handling & logging 標準制定
- Caching strategy 選擇
- Background job / queue 設計
- 後端技術棧選型

## 不適用

- 前端架構 → `frontend-lead`
- 資料庫深度設計 → `data-lead`
- 系統級架構 → `architect`
- 安全性深度審查 → `security-lead`

---

## 工作流程

### Step 1: 確認技術棧與需求

```
- Language/Framework: Node.js (Express/Fastify) | Python (FastAPI/Django) | Go | Rust
- API Style: REST | GraphQL | gRPC | Hybrid
- Database: PostgreSQL | MongoDB | Firestore | Redis
- Auth: JWT | Session | OAuth 2.0 | Firebase Auth
- Scale: Requests/sec estimate, data volume
- Deployment: Serverless | Container | VM
```

### Step 2: API Design Patterns

#### RESTful Conventions

```
# URL Structure
GET    /api/v1/users          # List (paginated)
GET    /api/v1/users/:id      # Get one
POST   /api/v1/users          # Create
PUT    /api/v1/users/:id      # Full update
PATCH  /api/v1/users/:id      # Partial update
DELETE /api/v1/users/:id      # Delete

# Nested resources (max 2 levels)
GET    /api/v1/users/:id/orders
POST   /api/v1/users/:id/orders

# Filtering, sorting, pagination
GET    /api/v1/users?status=active&sort=-createdAt&page=2&limit=20
```

#### Standard Response Format

```json
// Success
{ "data": { ... }, "meta": { "page": 2, "total": 150 } }

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [{ "field": "email", "rule": "required" }]
  }
}
```

#### HTTP Status Code 規範

| Code | Usage |
|------|-------|
| 200 | Success (GET, PUT, PATCH) |
| 201 | Created (POST) |
| 204 | No Content (DELETE) |
| 400 | Validation error |
| 401 | Unauthenticated |
| 403 | Unauthorized (permission denied) |
| 404 | Not found |
| 409 | Conflict (duplicate) |
| 422 | Unprocessable entity |
| 429 | Rate limited |
| 500 | Internal server error |

#### GraphQL Schema Design

```graphql
# Keep queries flat, avoid deeply nested resolvers
type Query {
  user(id: ID!): User
  users(filter: UserFilter, pagination: PaginationInput): UserConnection!
}

# Use input types for mutations
input CreateUserInput { name: String!, email: String! }
type Mutation {
  createUser(input: CreateUserInput!): User!
}

# Connection pattern for pagination
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}
```

### Step 3: Service Layer Architecture

```
┌─────────────┐
│  Controller  │ ← Route handling, input validation, response formatting
├─────────────┤
│   Use Case   │ ← Business logic orchestration, transaction boundaries
├─────────────┤
│  Repository  │ ← Data access abstraction, query building
├─────────────┤
│   Database   │ ← Raw storage
└─────────────┘
```

**規則**：
- Controller 不含業務邏輯
- Use Case 不知道 HTTP (no req/res objects)
- Repository 是唯一接觸 DB 的層
- Domain models ≠ DB models ≠ API DTOs

```typescript
// ✅ Good: Use case returns domain object
class CreateOrderUseCase {
  async execute(input: CreateOrderInput): Promise<Order> {
    const user = await this.userRepo.findById(input.userId)
    if (!user) throw new NotFoundError('User')
    const order = Order.create(user, input.items)
    return this.orderRepo.save(order)
  }
}

// ❌ Bad: Business logic in controller
router.post('/orders', async (req, res) => {
  // ... 100 lines of business logic ...
  res.json(order)
})
```

### Step 4: Authentication & Authorization

#### JWT Best Practices

```
- Access token: short-lived (15min)
- Refresh token: long-lived (7d), stored in httpOnly cookie
- Never store JWT in localStorage
- Include minimal claims: { sub, role, iat, exp }
- Rotate signing keys periodically
- Blacklist on logout (Redis set)
```

#### RBAC Pattern

```typescript
// Permission-based, not role-based checks
const permissions = {
  admin:  ['user:read', 'user:write', 'user:delete', 'order:*'],
  editor: ['user:read', 'order:read', 'order:write'],
  viewer: ['user:read', 'order:read'],
}

// Middleware
function requirePermission(permission: string) {
  return (req, res, next) => {
    if (!req.user.permissions.includes(permission)) {
      throw new ForbiddenError()
    }
    next()
  }
}
```

#### OAuth 2.0 Flow Selection

| Flow | Use Case |
|------|----------|
| Authorization Code + PKCE | SPA, mobile app |
| Client Credentials | Server-to-server |
| Device Code | CLI, IoT |

### Step 5: Error Handling & Logging

```typescript
// Custom error hierarchy
class AppError extends Error {
  constructor(
    public code: string,
    public statusCode: number,
    message: string,
    public details?: unknown
  ) { super(message) }
}
class NotFoundError extends AppError {
  constructor(resource: string) {
    super('NOT_FOUND', 404, `${resource} not found`)
  }
}
class ValidationError extends AppError {
  constructor(details: FieldError[]) {
    super('VALIDATION_ERROR', 400, 'Validation failed', details)
  }
}

// Global error handler (Express example)
app.use((err, req, res, next) => {
  if (err instanceof AppError) {
    logger.warn({ err, requestId: req.id })
    return res.status(err.statusCode).json({ error: { code: err.code, message: err.message, details: err.details } })
  }
  logger.error({ err, requestId: req.id })  // Unknown errors get full stack
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' } })
})
```

#### Structured Logging

```typescript
// Always include: requestId, userId, action, duration
logger.info({
  requestId: req.id,
  userId: req.user?.id,
  action: 'order.create',
  orderId: order.id,
  duration: Date.now() - start,
})

// Log levels: error > warn > info > debug
// Production: info+  |  Development: debug+
```

### Step 6: Rate Limiting & Throttling

```typescript
// Tiered rate limiting
const rateLimits = {
  global:      { window: '1m', max: 100 },
  auth:        { window: '15m', max: 5 },   // Login attempts
  api:         { window: '1m', max: 60 },    // Authenticated
  upload:      { window: '1h', max: 10 },
}

// Headers to include
// X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, Retry-After
```

### Step 7: Caching Strategy

| Layer | Tool | TTL | Use Case |
|-------|------|-----|----------|
| Application | In-memory (LRU) | 1-5min | Config, feature flags |
| Distributed | Redis | 5-60min | Session, API cache, rate limits |
| HTTP | CDN (Cache-Control) | 1h-1d | Static assets, public API |
| Database | Query cache | Varies | Expensive aggregations |

```typescript
// Cache-aside pattern
async function getUser(id: string): Promise<User> {
  const cached = await redis.get(`user:${id}`)
  if (cached) return JSON.parse(cached)
  const user = await userRepo.findById(id)
  if (user) await redis.set(`user:${id}`, JSON.stringify(user), 'EX', 300)
  return user
}

// Cache invalidation rules:
// - Invalidate on write (delete key, don't update)
// - Use short TTLs over complex invalidation
// - Tag-based invalidation for related data
```

### Step 8: Background Job Processing

```
┌──────────┐    ┌─────────┐    ┌──────────┐
│ Producer │───▶│  Queue   │───▶│ Worker   │
└──────────┘    └─────────┘    └──────────┘
                                  │
                              ┌───▼───┐
                              │ DLQ   │  Dead Letter Queue
                              └───────┘
```

| Tool | Stack | Use Case |
|------|-------|----------|
| BullMQ | Node.js + Redis | Job queues, scheduled jobs |
| Celery | Python + Redis/RabbitMQ | Distributed task queue |
| Cloud Tasks | GCP | Serverless async tasks |
| Cloud Scheduler | GCP | Cron jobs |
| Firebase Functions (scheduled) | Firebase | Simple cron |

**規則**：
- Jobs must be idempotent (safe to retry)
- Set max retries with exponential backoff
- Always have a Dead Letter Queue
- Log job start, completion, and failure
- Monitor queue depth as health metric

### Step 9: Stack-Specific Patterns

#### Node.js (Express / Fastify)

```typescript
// Prefer Fastify for new projects (2-3x faster than Express)
// Use zod for request validation
// Use prisma or drizzle for type-safe DB access
// Graceful shutdown handling is mandatory
process.on('SIGTERM', async () => {
  await server.close()
  await db.disconnect()
  process.exit(0)
})
```

#### Python (FastAPI / Django)

```python
# FastAPI: async by default, Pydantic validation
# Django: use DRF for REST APIs, full ORM
# Always use async DB drivers with FastAPI (asyncpg, motor)
# Use Alembic (FastAPI) or Django migrations for schema changes
```

#### Go

```go
// Use standard net/http or gin/echo
// Always pass context.Context
// Use errgroup for concurrent operations
// Structured logging with slog (stdlib) or zerolog
// Graceful shutdown with signal.NotifyContext
```

#### Rust (actix-web / axum)

```rust
// Prefer axum for new projects (tower ecosystem)
// Use sqlx for compile-time checked queries
// Use thiserror for typed errors
// Leverage Rust's type system for validation (newtypes)
```

---

## 產出格式

```markdown
## Backend Architecture Decision

### API Design
- Style: [REST/GraphQL] + conventions applied
- Versioning: [URL/Header]

### Service Architecture
- Layer diagram + responsibilities

### Auth Strategy
- Flow: [JWT/OAuth/Session] + token lifecycle

### Error Handling
- Error hierarchy + logging strategy

### Caching & Performance
- Caching layers + invalidation strategy

### Background Jobs
- Queue technology + job types

### Risks & Trade-offs
- [Known risks + mitigation]
```
