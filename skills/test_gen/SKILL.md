---
name: test-gen
description: >-
  自動測試生成 — 分析目標檔案/模組的 public API surface，產生 unit / integration / e2e test
  scaffolding，涵蓋 happy path、edge cases、error cases。支援 Vitest、Jest、pytest、go test、
  cargo test 等框架，含 mock setup 與 describe/it 結構。適用於新功能開發後補測試、
  提升 test coverage、重構前建立 safety net。不適用於已有完整測試只需更新時（直接改）、
  測試策略規劃（用 `test-plan`）、E2E 測試流程設計（用 `test-plan`）。
---

# 自動測試生成 (Test Generation)

## When to Use
- 新功能開發完成，需要補充測試
- Coverage gap — 已識別缺少測試的模組
- 重構前建立 regression safety net
- Sprint planning 分配測試任務時產生 scaffold
- 新人 onboarding 需要測試範例

## When NOT to Use
- 測試策略規劃（用 `test-plan`）
- 已有完整測試只需微調（直接修改）
- E2E 測試流程設計（用 `test-plan` 先規劃再生成）
- 效能測試 / benchmark（用 `perf-audit`）

---

## 工作流程

### Step 1: 分析目標檔案

確認：
1. **語言 & 框架** → 決定測試工具
2. **檔案類型** → util / service / component / API handler / model
3. **Dependencies** → 需要 mock 的外部依賴

| File Type | Test Focus | Mock Strategy |
|-----------|-----------|---------------|
| Pure utility | Input/output correctness | No mocks needed |
| Service layer | Business logic, error handling | Mock DB/API clients |
| API handler | Request/response contract, status codes | Mock service layer |
| React component | Rendering, user interactions, state | Mock hooks/context |
| Vue component | Template rendering, events, computed | Mock composables/store |
| DB model | CRUD operations, validations | Use test DB or mock |

### Step 2: 識別 Public API Surface

```
For each exported function/class/component:
  - Function signature (params + return type)
  - Side effects (DB writes, API calls, file I/O)
  - Error conditions (throws, rejects, error returns)
  - Edge cases (empty input, boundary values, null/undefined)
```

### Step 3: 生成 Test Cases

每個 public API 至少包含：

| Category | 數量 | 目標 |
|----------|------|------|
| ✅ Happy Path | 1-3 | 正常情境下的預期行為 |
| 🔲 Edge Cases | 2-5 | 邊界值、空值、極端輸入 |
| ❌ Error Cases | 1-3 | 錯誤處理、異常情境 |

### Step 4: Stack-specific 框架模板

**Vitest / Jest (TypeScript):**
```typescript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { createUser, type CreateUserInput } from '../services/user.service';
import { prisma } from '../lib/prisma';

// Mock setup
vi.mock('../lib/prisma', () => ({
  prisma: {
    user: {
      create: vi.fn(),
      findUnique: vi.fn(),
    },
  },
}));

describe('createUser', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  // ✅ Happy path
  it('should create a user with valid input', async () => {
    const input: CreateUserInput = { email: 'test@example.com', name: 'Test' };
    const expected = { id: '1', ...input, createdAt: new Date() };
    vi.mocked(prisma.user.create).mockResolvedValue(expected);

    const result = await createUser(input);

    expect(result).toEqual(expected);
    expect(prisma.user.create).toHaveBeenCalledWith({ data: input });
  });

  // 🔲 Edge case
  it('should trim whitespace from email', async () => {
    const input = { email: '  test@example.com  ', name: 'Test' };
    await createUser(input);
    expect(prisma.user.create).toHaveBeenCalledWith({
      data: expect.objectContaining({ email: 'test@example.com' }),
    });
  });

  // ❌ Error case
  it('should throw on duplicate email', async () => {
    vi.mocked(prisma.user.create).mockRejectedValue(
      new Error('Unique constraint failed on field: email')
    );
    await expect(createUser({ email: 'dup@test.com', name: 'Test' }))
      .rejects.toThrow('email already exists');
  });
});
```

**pytest (Python):**
```python
import pytest
from unittest.mock import AsyncMock, patch
from app.services.user_service import create_user, UserInput

@pytest.fixture
def mock_db():
    with patch("app.services.user_service.db") as mock:
        yield mock

class TestCreateUser:
    """Tests for create_user service function."""

    # ✅ Happy path
    async def test_create_user_success(self, mock_db):
        mock_db.users.insert_one = AsyncMock(return_value={"id": "1"})
        result = await create_user(UserInput(email="test@example.com", name="Test"))
        assert result["id"] == "1"
        mock_db.users.insert_one.assert_called_once()

    # 🔲 Edge case
    async def test_create_user_strips_whitespace(self, mock_db):
        mock_db.users.insert_one = AsyncMock(return_value={"id": "1"})
        await create_user(UserInput(email="  test@example.com  ", name="Test"))
        call_args = mock_db.users.insert_one.call_args[0][0]
        assert call_args["email"] == "test@example.com"

    # ❌ Error case
    async def test_create_user_duplicate_email(self, mock_db):
        mock_db.users.insert_one = AsyncMock(side_effect=DuplicateKeyError("email"))
        with pytest.raises(ValueError, match="email already exists"):
            await create_user(UserInput(email="dup@test.com", name="Test"))
```

**Go:**
```go
func TestCreateUser(t *testing.T) {
    t.Run("success", func(t *testing.T) {
        repo := &MockUserRepo{
            CreateFunc: func(ctx context.Context, u *User) error { return nil },
        }
        svc := NewUserService(repo)
        err := svc.CreateUser(context.Background(), &User{Email: "test@test.com"})
        assert.NoError(t, err)
    })

    t.Run("duplicate email", func(t *testing.T) {
        repo := &MockUserRepo{
            CreateFunc: func(ctx context.Context, u *User) error {
                return ErrDuplicateEmail
            },
        }
        svc := NewUserService(repo)
        err := svc.CreateUser(context.Background(), &User{Email: "dup@test.com"})
        assert.ErrorIs(t, err, ErrDuplicateEmail)
    })
}
```

**Rust:**
```rust
#[cfg(test)]
mod tests {
    use super::*;
    use mockall::predicate::*;

    #[tokio::test]
    async fn test_create_user_success() {
        let mut mock_repo = MockUserRepo::new();
        mock_repo.expect_create()
            .with(eq("test@test.com"))
            .returning(|_| Ok(User { id: 1, email: "test@test.com".into() }));

        let svc = UserService::new(mock_repo);
        let result = svc.create_user("test@test.com").await;
        assert!(result.is_ok());
    }

    #[tokio::test]
    async fn test_create_user_duplicate() {
        let mut mock_repo = MockUserRepo::new();
        mock_repo.expect_create()
            .returning(|_| Err(AppError::DuplicateEmail));

        let svc = UserService::new(mock_repo);
        let result = svc.create_user("dup@test.com").await;
        assert!(matches!(result, Err(AppError::DuplicateEmail)));
    }
}
```

### Step 5: Mock Setup 指南

| Dependency | Mock Strategy |
|-----------|---------------|
| Database | Mock client/repo (Vitest vi.mock, Go interface, Rust mockall) |
| HTTP API | MSW (frontend), nock/httptest (backend), wiremock |
| File system | memfs (Node), tmp dirs (Go/Rust/Python) |
| Time/Date | vi.useFakeTimers(), freezegun (Python) |
| Auth | Mock JWT/session middleware |
| Firebase | @firebase/rules-unit-testing, firebase-admin mock |

### Step 6: 測試命名慣例

```
Pattern: should {expected behavior} when {condition}

Examples:
- "should return 404 when user not found"
- "should trim whitespace from email"
- "should throw ValidationError when name is empty"
- "should retry 3 times on network failure"
```

---

## 產出格式

生成的測試檔案放在對應的測試目錄：
```
src/services/user.service.ts  →  src/services/__tests__/user.service.test.ts
app/services/user_service.py  →  tests/services/test_user_service.py
internal/service/user.go      →  internal/service/user_test.go
src/service/user.rs           →  (inline #[cfg(test)] mod tests)
```

---

## 相關 Skills
- `test-plan` — 整體測試策略規劃
- `smoke-check` — 快速執行已生成的測試
- `code-review` — 確認測試品質
- `dev-task` — 開發流程中的測試環節
