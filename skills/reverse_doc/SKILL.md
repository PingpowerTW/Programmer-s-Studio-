---
name: reverse-doc
description: >-
  逆向文件產生 — 從既有 codebase 自動生成架構文件、API 文件、資料模型文件、
  資料流程圖（mermaid）。掃描專案結構、識別模組職責、映射相依關係、
  標記未文件化區域。適用於：接手新專案需快速理解架構、legacy code 補文件、
  onboarding 新成員前準備文件、技術債盤點前的現狀文件化。
  不適用於：設計新架構（用 architect skill）、設計新 API（用 api-design skill）、
  或首次專案啟動（用 kickoff skill）。
---

# 逆向文件產生

## 適用時機

- 接手既有專案，需快速理解架構
- Legacy code 補文件
- Onboarding 新成員前準備技術文件
- 技術債盤點 — 先文件化現狀再評估改進

## 不適用時機

- 設計新架構 → 用 `architect` skill
- 設計新 API → 用 `api-design` skill
- 專案初次啟動 → 用 `kickoff` skill（kickoff 做初步掃描，reverse-doc 做深度文件化）

---

## 執行流程

### Step 1: 掃描專案結構

```bash
# List top-level structure
find . -maxdepth 2 -type d | head -50

# Identify entry points
find . -name "index.*" -o -name "main.*" -o -name "app.*" -o -name "server.*"

# Identify config files
find . -name "*.config.*" -o -name ".env*" -o -name "tsconfig*"

# Identify route/API files
find . -path "*/routes/*" -o -path "*/api/*" -o -path "*/controllers/*"

# Identify schema/model files
find . -path "*/models/*" -o -path "*/schema*" -o -path "*/entities/*"
```

產出：專案目錄樹 + 技術棧識別

### Step 2: 識別模組與職責

對每個主要目錄/模組，記錄：

```markdown
## Module: auth/

**職責**: 使用者認證與授權
**主要檔案**:
- `auth.service.ts` — JWT token 生成/驗證
- `auth.controller.ts` — Login/Register/Refresh endpoints
- `auth.guard.ts` — Route protection middleware
- `strategies/` — Passport strategies (local, google, github)

**對外介面**: AuthService.validateToken(), AuthGuard
**依賴**: UserModule, ConfigModule
**被依賴**: OrderModule, AdminModule
```

### Step 3: 映射模組相依關係

產出 dependency graph：

```mermaid
graph TD
    subgraph "Frontend"
        A[Pages/Routes]
        B[Components]
        C[Stores/State]
    end

    subgraph "API Layer"
        D[Controllers]
        E[Middleware]
    end

    subgraph "Business Logic"
        F[Services]
        G[Validators]
    end

    subgraph "Data Layer"
        H[Repositories]
        I[Models/Entities]
    end

    subgraph "Infrastructure"
        J[Database]
        K[Cache]
        L[External APIs]
    end

    A --> C --> D
    D --> E --> F
    F --> G
    F --> H --> I --> J
    F --> K
    F --> L
```

標記：
- 🔴 Circular dependencies
- 🟡 Tight coupling（模組間直接引用 internal implementation）
- 🟢 Clean boundaries（透過 interface/contract 溝通）

### Step 4: 生成架構總覽

```markdown
## Architecture Overview

**Pattern**: {Monolith | Microservices | Modular Monolith | Serverless}
**Framework**: {Next.js | Express | FastAPI | ...}
**Database**: {PostgreSQL | Firestore | MongoDB | ...}
**Auth**: {JWT | Session | Firebase Auth | ...}
**Deployment**: {Vercel | GCP | AWS | Firebase Hosting | ...}

### System Architecture
{mermaid diagram}

### Key Design Decisions
- Why {pattern}? {reasoning from code evidence}
- Why {database}? {evidence: schema complexity, query patterns}
```

### Step 5: 文件化 API Endpoints

從 route files 擷取所有 endpoints：

```markdown
## API Endpoints

### Auth
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | /api/v1/auth/login | ❌ | User login |
| POST | /api/v1/auth/register | ❌ | User registration |
| POST | /api/v1/auth/refresh | 🔑 | Refresh token |

### Users
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | /api/v1/users | 🔑 Admin | List users |
| GET | /api/v1/users/:id | 🔑 | Get user by ID |
| PATCH | /api/v1/users/:id | 🔑 Owner | Update user |
```

標記：
- ⚠️ 無 authentication 的敏感 endpoint
- ⚠️ 無 rate limiting 的 public endpoint
- ⚠️ 無 input validation 的 endpoint

### Step 6: 文件化 Data Models

從 schema/model files 擷取：

```markdown
## Data Models

### User
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto | Primary key |
| email | varchar(255) | UNIQUE, NOT NULL | Login email |
| passwordHash | varchar(255) | NOT NULL | Bcrypt hash |
| role | enum | DEFAULT 'user' | user, admin |
| createdAt | timestamp | NOT NULL | Creation time |

### Indexes
- `idx_users_email` — UNIQUE on email (case-insensitive)
- `idx_users_role` — on role (for admin queries)
```

### Step 7: 生成資料流程圖

識別關鍵 user flow 並產出 sequence diagram：

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as API Server
    participant Auth as Auth Service
    participant DB as Database

    User->>FE: Click "Place Order"
    FE->>API: POST /api/v1/orders
    API->>Auth: Validate JWT
    Auth-->>API: User context
    API->>API: Validate order data
    API->>DB: BEGIN TRANSACTION
    API->>DB: INSERT order
    API->>DB: UPDATE product stock
    API->>DB: COMMIT
    API-->>FE: 201 Created
    FE-->>User: Order confirmation
```

### Step 8: 識別未文件化區域

產出 gap analysis：

```markdown
## Documentation Gaps

### 🔴 Critical (影響 onboarding)
- [ ] No README with setup instructions
- [ ] Auth flow undocumented
- [ ] Database migration process unknown

### 🟡 Important (影響維護)
- [ ] No API documentation / OpenAPI spec
- [ ] Environment variables not documented
- [ ] Error codes not standardized

### 🟢 Nice to Have
- [ ] No architecture decision records (ADRs)
- [ ] No deployment runbook
- [ ] No monitoring/alerting documentation
```

---

## 產出檔案

所有文件存放於 `.studio/docs/`：

```
.studio/docs/
├── architecture-overview.md      # 架構總覽 + diagrams
├── api-endpoints.md              # API endpoint 清單
├── data-models.md                # 資料模型定義
├── module-map.md                 # 模組職責 + 相依圖
├── data-flows/                   # 資料流程圖
│   ├── auth-flow.md
│   └── order-flow.md
└── documentation-gaps.md         # 未文件化區域清單
```

---

## 跨 Stack 注意事項

| Stack | 掃描重點 |
|-------|---------|
| **Next.js** | `app/` or `pages/` routes, API routes, middleware |
| **Express/Fastify** | Route files, middleware chain, error handlers |
| **FastAPI/Django** | URL patterns, serializers, models |
| **Firebase** | Firestore rules, Cloud Functions triggers, hosting config |
| **Go** | Handler registration, middleware, struct definitions |

---

## 相關 Skills

- `kickoff` — 初步專案掃描（reverse-doc 做更深度的文件化）
- `architect` — 設計新架構（reverse-doc 文件化既有架構）
- `api-design` — 設計新 API（reverse-doc 文件化既有 API）
- `db-design` — 設計新 schema（reverse-doc 文件化既有 schema）
