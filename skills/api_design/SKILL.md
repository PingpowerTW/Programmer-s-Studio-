---
name: api-design
description: >-
  API 設計技能 — 涵蓋 RESTful 與 GraphQL API 的命名慣例、HTTP method 對應、
  response format、error handling、versioning、authentication、rate limiting、
  OpenAPI 文件規範。產出標準化 API specification 文件。
  適用於：新 API 設計、既有 API 重構、API 設計審查、前後端契約定義。
  不適用於：純前端 UI 開發（用 frontend-lead skill）、database schema 設計（用 db-design skill）、
  或第三方 API 串接（用 api-connector skill）。
---

# API 設計

## 適用時機

- 設計新的 API endpoints
- 重構既有 API（版本升級）
- 前後端契約定義（API contract first）
- API 設計審查

## 不適用時機

- 純 database schema → 用 `db-design` skill
- 第三方 API 串接 → 用 `api-connector` skill
- 純前端開發 → 用 `frontend-lead` skill

---

## 執行流程

### Step 1: 確認需求

- 使用者角色與權限模型
- 資料實體與關係
- 預期 QPS / 流量模式
- RESTful vs GraphQL 決策

### Step 2: URL 命名慣例

```
# 基本規則
✅ /api/v1/users              (plural nouns)
✅ /api/v1/user-profiles       (kebab-case)
✅ /api/v1/users/123/orders    (nested resources, max 2 levels)
❌ /api/v1/getUsers            (no verbs)
❌ /api/v1/user_profiles       (no snake_case)
❌ /api/v1/users/123/orders/456/items/789  (too deep)
```

Resource 命名規則：
- 用**複數名詞**表示 collection：`/users`, `/orders`
- 用 **ID** 表示單一資源：`/users/123`
- 巢狀最多 2 層，超過用 query parameter 或獨立 endpoint
- Action endpoints（非 CRUD）用動詞：`POST /users/123/activate`

### Step 3: HTTP Methods 對應

| Operation | HTTP Method | URL | Success Code |
|-----------|-------------|-----|-------------|
| List | `GET` | `/users` | 200 |
| Read | `GET` | `/users/123` | 200 |
| Create | `POST` | `/users` | 201 |
| Full Update | `PUT` | `/users/123` | 200 |
| Partial Update | `PATCH` | `/users/123` | 200 |
| Delete | `DELETE` | `/users/123` | 204 |
| Action | `POST` | `/users/123/deactivate` | 200 |

**Idempotency**: GET, PUT, DELETE 必須 idempotent。POST 非 idempotent，用 `Idempotency-Key` header 處理重試。

### Step 4: Response Format

#### 成功 Response（Envelope 格式）

```json
{
  "data": {
    "id": "usr_abc123",
    "email": "user@example.com",
    "name": "Alice",
    "createdAt": "2025-01-15T08:30:00Z"
  },
  "meta": {
    "requestId": "req_xyz789"
  }
}
```

#### 分頁 Response

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "perPage": 20,
    "totalPages": 5,
    "totalItems": 98
  }
}
```

Cursor-based pagination（推薦用於大資料集）：

```json
{
  "data": [...],
  "pagination": {
    "nextCursor": "eyJpZCI6MTAwfQ==",
    "hasMore": true
  }
}
```

#### 篩選與排序

```
GET /users?status=active&role=admin        # filtering
GET /users?sort=-createdAt,name            # sorting (- = desc)
GET /users?fields=id,name,email            # sparse fields
GET /users?search=alice                    # full-text search
```

### Step 5: Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "must be a valid email address",
        "code": "INVALID_FORMAT"
      }
    ],
    "requestId": "req_xyz789"
  }
}
```

標準 Error Codes：

| HTTP Status | Error Code | 用途 |
|-------------|-----------|------|
| 400 | `VALIDATION_ERROR` | 輸入驗證失敗 |
| 401 | `UNAUTHORIZED` | 未認證 |
| 403 | `FORBIDDEN` | 無權限 |
| 404 | `NOT_FOUND` | 資源不存在 |
| 409 | `CONFLICT` | 資源衝突（重複建立） |
| 422 | `UNPROCESSABLE_ENTITY` | 語義錯誤（格式正確但邏輯不對） |
| 429 | `RATE_LIMITED` | 超過請求限制 |
| 500 | `INTERNAL_ERROR` | 伺服器內部錯誤 |

### Step 6: Versioning Strategy

| 策略 | 範例 | 優點 | 缺點 |
|------|------|------|------|
| URL Path | `/api/v1/users` | 明確、好 cache | URL 變更 |
| Header | `Accept: application/vnd.api+json;version=1` | URL 不變 | 不直觀 |
| Query | `/api/users?version=1` | 簡單 | 不建議 |

**推薦**: URL Path versioning（`/api/v1/`），最直觀且易於路由。

### Step 7: Authentication & Rate Limiting

```
# Bearer Token (JWT)
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

# API Key (for server-to-server)
X-API-Key: sk_live_abc123...
```

Rate Limiting Headers：

```
X-RateLimit-Limit: 1000          # Max requests per window
X-RateLimit-Remaining: 742       # Remaining requests
X-RateLimit-Reset: 1640000000    # Window reset timestamp (Unix)
Retry-After: 60                  # Seconds to wait (when 429)
```

### Step 8: OpenAPI Documentation

每個 endpoint 必須有 OpenAPI spec：

```yaml
paths:
  /api/v1/users:
    get:
      summary: List users
      operationId: listUsers
      tags: [Users]
      parameters:
        - name: page
          in: query
          schema: { type: integer, default: 1 }
        - name: perPage
          in: query
          schema: { type: integer, default: 20, maximum: 100 }
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserListResponse'
```

### Step 9: GraphQL 設計（如適用）

```graphql
type Query {
  user(id: ID!): User
  users(filter: UserFilter, pagination: PaginationInput): UserConnection!
}

type User {
  id: ID!
  email: String!
  profile: UserProfile!
  orders(first: Int, after: String): OrderConnection!
}

# Relay-style pagination
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

# Input validation
input CreateUserInput {
  email: String! @constraint(format: "email")
  name: String! @constraint(minLength: 1, maxLength: 100)
}
```

GraphQL 設計原則：
- 用 Relay Connection spec 做分頁
- Input types 用 `Input` suffix
- 避免過度巢狀（N+1 問題）
- 實作 DataLoader 做 batching

---

## Endpoint 設計範例

```markdown
## POST /api/v1/orders

建立新訂單。

**Auth**: Bearer Token (role: customer)
**Rate Limit**: 10 req/min per user

### Request Body
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| items | OrderItem[] | ✅ | 訂單項目 |
| shippingAddressId | string | ✅ | 配送地址 ID |
| couponCode | string | ❌ | 折扣碼 |

### Response (201)
{ "data": { "id": "ord_abc", "status": "pending", ... } }

### Error Codes
| Code | When |
|------|------|
| VALIDATION_ERROR | items 為空 |
| NOT_FOUND | shippingAddressId 無效 |
| CONFLICT | couponCode 已使用 |
```

---

## 產出

存放於 `.studio/designs/api-design-{feature}-{date}.md`

---

## 相關 Skills

- `db-design` — 資料庫 schema 設計
- `arch-review` — API 架構層級審查
- `code-review` — API 實作程式碼審查
