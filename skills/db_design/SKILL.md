---
name: db-design
description: >-
  Database Schema 設計技能 — 涵蓋實體識別、ERD 設計（mermaid）、正規化、索引策略、
  migration 計畫、seed data、constraints 與 triggers 文件化。
  包含 SQL vs NoSQL 決策指南與 Firestore collection 設計 patterns。
  適用於：新功能的資料模型設計、既有 schema 重構、效能調校的索引優化、database 選型。
  不適用於：API endpoint 設計（用 api-design skill）、查詢效能分析（用 performance-profiling skill）、
  或已有 schema 的純文件化（用 reverse-doc skill）。
---

# Database Schema 設計

## 適用時機

- 新功能需要新的資料表/collection
- 既有 schema 重構或正規化
- 效能問題需要索引優化
- 新專案的 database 技術選型

## 不適用時機

- API 設計 → 用 `api-design` skill
- 查詢效能調校 → 用 `performance-profiling` skill
- 從 code 產生既有 schema 文件 → 用 `reverse-doc` skill

---

## 執行流程

### Step 1: 識別 Entities 與 Relationships

從需求文件擷取：

```markdown
## Entities
- **User**: 系統使用者
- **Order**: 訂單
- **Product**: 商品
- **OrderItem**: 訂單明細（User 與 Product 的多對多中介）

## Relationships
- User 1:N Order (一個使用者多張訂單)
- Order N:M Product (透過 OrderItem)
- Product N:1 Category
```

### Step 2: 設計 ERD (Mermaid)

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    PRODUCT }o--|| CATEGORY : "belongs to"

    USER {
        uuid id PK
        varchar email UK
        varchar name
        timestamp created_at
        timestamp updated_at
    }

    ORDER {
        uuid id PK
        uuid user_id FK
        varchar status
        decimal total_amount
        timestamp created_at
    }

    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        decimal unit_price
    }

    PRODUCT {
        uuid id PK
        uuid category_id FK
        varchar name
        decimal price
        int stock
    }
```

### Step 3: 定義索引策略

| 類型 | 範例 | 用途 |
|------|------|------|
| **Primary Key** | `users.id` | 唯一識別 |
| **Unique** | `users.email` | 業務唯一性約束 |
| **Foreign Key** | `orders.user_id` | 參照完整性 |
| **Composite** | `(user_id, created_at)` | 常用查詢組合 |
| **Partial/Filtered** | `WHERE status = 'active'` | 只索引子集 |
| **Covering** | `INCLUDE (name, email)` | 避免 table lookup |

```sql
-- 索引設計範例
CREATE INDEX idx_orders_user_created 
  ON orders (user_id, created_at DESC);

CREATE INDEX idx_orders_status_active 
  ON orders (status) 
  WHERE status IN ('pending', 'processing');

CREATE UNIQUE INDEX idx_users_email 
  ON users (LOWER(email));
```

索引決策原則：
- 索引 WHERE 條件欄位 + ORDER BY 欄位
- 高選擇性 (cardinality) 欄位優先
- 寫入密集型表格少建索引
- 定期分析 slow query log 調整

### Step 4: Migration 計畫

```sql
-- migrations/20250115_001_create_users.up.sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_users_email UNIQUE (email)
);

-- migrations/20250115_001_create_users.down.sql
DROP TABLE IF EXISTS users;
```

**Zero-Downtime Migration 策略**：

| 操作 | 方法 |
|------|------|
| 加欄位 | `ALTER TABLE ADD COLUMN` (nullable or with default) |
| 刪欄位 | 1. 停止讀取 → 2. Deploy → 3. 移除欄位 |
| 改名 | 1. 加新欄位 → 2. 雙寫 → 3. 遷移資料 → 4. 切讀 → 5. 移除舊欄位 |
| 加索引 | `CREATE INDEX CONCURRENTLY` (PostgreSQL) |
| 改型別 | 同改名策略（雙欄位過渡） |

### Step 5: Seed Data 策略

```typescript
// seeds/development.ts
const seedUsers = [
  { email: 'admin@example.com', name: 'Admin', role: 'admin' },
  { email: 'user@example.com', name: 'Test User', role: 'user' },
];

// seeds/test.ts — deterministic data for tests
const seedTestOrders = Array.from({ length: 50 }, (_, i) => ({
  id: `test-order-${i}`,
  userId: 'test-user-1',
  status: i % 3 === 0 ? 'completed' : 'pending',
}));
```

### Step 6: Constraints 與 Triggers 文件化

```sql
-- Check constraints
ALTER TABLE orders 
  ADD CONSTRAINT chk_order_total CHECK (total_amount >= 0);

ALTER TABLE products 
  ADD CONSTRAINT chk_product_stock CHECK (stock >= 0);

-- Trigger: auto-update updated_at
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

---

## SQL vs NoSQL 決策指南

| 考量 | 選 SQL (PostgreSQL) | 選 NoSQL (Firestore/MongoDB) |
|------|---------------------|------------------------------|
| 資料關聯 | 複雜關聯、JOIN 頻繁 | 低關聯、denormalized |
| Schema | 固定 schema、強一致性 | Schema 彈性、快速迭代 |
| 交易 | 複雜跨表交易 | 單文件原子操作為主 |
| 規模 | 垂直 + 讀寫分離 | 水平擴展、auto-scaling |
| 查詢 | 複雜 aggregation | 簡單 key-value / 範圍查詢 |

## Firestore Collection 設計 Patterns

```
# Pattern 1: Root Collection (獨立查詢)
users/{userId}
orders/{orderId}      ← 有 userId field，用 where 查詢

# Pattern 2: Subcollection (巢狀資料)
users/{userId}/orders/{orderId}
users/{userId}/notifications/{notificationId}

# Pattern 3: Data Duplication (讀取優化)
orders/{orderId} → { userName: "Alice", ... }  ← 複製 user name 避免 join

# Pattern 4: Aggregation Document
users/{userId}/stats/orderStats → { totalOrders: 42, totalSpent: 9999 }
```

Firestore 限制注意：
- 單文件 ≤ 1MB
- 每秒每文件 ≤ 1 write
- 複合查詢需要建立 composite index
- 不支援 server-side JOIN — 在 schema 設計時就要考慮

---

## 產出

存放於 `.studio/designs/db-design-{feature}-{date}.md`，包含：
1. ERD diagram (mermaid)
2. Table/Collection 定義
3. Index 清單
4. Migration files 路徑
5. Seed data 策略
6. Constraints 文件

---

## 相關 Skills

- `api-design` — API endpoint 設計（與 schema 同步）
- `arch-review` — 資料庫選型的架構決策審查
- `reverse-doc` — 從既有 code 反向產生 schema 文件
