---
name: smoke-check
description: >-
  Quick Smoke Test — 快速驗證 codebase 基本健康度：type check、lint、build、critical unit tests、
  smoke e2e tests。目標在 5 分鐘內完成，產出 pass/fail 摘要。適用於 commit 前快速驗證、
  PR merge 前最後檢查、deploy 前 sanity check、CI 失敗後本地重現。
  不適用於完整測試套件執行（用 CI/CD）、效能測試（用 `perf-audit`）、
  安全掃描（用 `security-audit`）。
---

# Quick Smoke Test (Smoke Check)

## When to Use
- Commit 前快速驗證「基本的東西沒壞」
- PR merge 前最後一道 sanity check
- Deploy 前的快速確認
- CI 失敗後在本地重現
- 大幅重構後驗證基本功能

## When NOT to Use
- 完整測試執行（跑 CI/CD pipeline）
- 效能測試（用 `perf-audit`）
- 安全掃描（用 `security-audit`）
- 需要完整 coverage 報告（用 `test-plan`）

---

## 工作流程

> ⏱️ 目標：全部在 5 分鐘內完成

### Step 1: Type Check

```bash
# TypeScript
npx tsc --noEmit
# Expected: 0 errors

# Python
mypy . --ignore-missing-imports
# Or: pyright

# Go
go vet ./...

# Rust
cargo check
```

**Pass criteria:** Zero type errors.
**On failure:** Report file:line with error, stop here if > 10 errors.

### Step 2: Lint

```bash
# TypeScript/JavaScript
npx eslint . --max-warnings=0
# Or with Biome:
npx biome check .

# Python
ruff check .

# Go
golangci-lint run

# Rust
cargo clippy -- -D warnings
```

**Pass criteria:** Zero errors, zero warnings (if `--max-warnings=0`).
**On failure:** Report count and top 5 issues. Continue to next step.

### Step 3: Build

```bash
# Next.js
npx next build

# Vite (React/Vue)
npx vite build

# Python (package check)
python -m py_compile $(find . -name "*.py" -not -path "./venv/*")

# Go
go build ./...

# Rust
cargo build --release 2>&1 | tail -20
```

**Pass criteria:** Build succeeds with exit code 0.
**On failure:** Report build error. This is a 🔴 blocker.

### Step 4: Critical Unit Tests

只跑標記為 critical 的測試，不跑全部：

```bash
# Vitest — run only critical tests
npx vitest run --reporter=verbose --testPathPattern="critical|smoke"

# Jest
npx jest --testPathPattern="critical|smoke" --bail

# pytest — run smoke-marked tests
pytest -m smoke --tb=short -q

# Go — run smoke tests
go test ./... -run "TestSmoke" -short -count=1

# Rust
cargo test smoke -- --test-threads=1
```

**如果沒有標記 critical/smoke tests：**
```bash
# 只跑最近修改檔案相關的測試
npx vitest run --changed HEAD~1
# Or
pytest --lf  # last failed
```

**Pass criteria:** All critical tests pass.
**On failure:** Report failed test names and assertion errors.

### Step 5: Smoke E2E (if configured)

```bash
# Playwright — smoke tag only
npx playwright test --grep @smoke --workers=1

# Cypress
npx cypress run --spec "cypress/e2e/smoke/**"

# If no E2E configured, skip this step
```

**Pass criteria:** All smoke E2E pass.
**On failure:** Report failed scenarios. Screenshot paths if available.

### Step 6: Report

---

## 產出格式

```markdown
# Smoke Check Report — {Date} {Time}

| Step | Status | Duration | Details |
|------|--------|----------|---------|
| Type Check | ✅ PASS | 12s | 0 errors |
| Lint | ✅ PASS | 8s | 0 warnings |
| Build | ✅ PASS | 45s | Bundle: 234KB |
| Unit Tests | ⚠️ WARN | 30s | 47/48 passed, 1 skipped |
| E2E Smoke | ✅ PASS | 90s | 5/5 scenarios |

## Overall: ✅ PASS (total: 3m 5s)
```

Failure report:
```markdown
# Smoke Check Report — {Date} {Time}

| Step | Status | Duration | Details |
|------|--------|----------|---------|
| Type Check | ✅ PASS | 12s | 0 errors |
| Lint | ❌ FAIL | 8s | 3 errors |
| Build | ❌ FAIL | 15s | Build error |
| Unit Tests | ⏭️ SKIP | — | Blocked by build failure |
| E2E Smoke | ⏭️ SKIP | — | Blocked by build failure |

## Overall: ❌ FAIL (stopped at: Build)

### Failures
#### Lint (3 errors)
- `src/api/user.ts:42` — no-unused-vars: 'tempData'
- `src/utils/format.ts:15` — @typescript-eslint/no-explicit-any
- `src/components/Modal.tsx:8` — react-hooks/exhaustive-deps

#### Build
```
Error: src/api/user.ts(42,7): error TS2304: Cannot find name 'UserType'.
```
```

---

## 自動化腳本範例

```bash
#!/bin/bash
# smoke-check.sh — run all steps, exit on first failure
set -e

echo "🔍 Step 1: Type Check"
npx tsc --noEmit

echo "🔍 Step 2: Lint"
npx eslint . --max-warnings=0

echo "🔍 Step 3: Build"
npx next build

echo "🔍 Step 4: Critical Tests"
npx vitest run --reporter=verbose --bail 1

echo "🔍 Step 5: Smoke E2E"
npx playwright test --grep @smoke 2>/dev/null || echo "No E2E configured, skipping"

echo "✅ All smoke checks passed!"
```

---

## 相關 Skills
- `test-gen` — 生成缺少的 smoke/critical tests
- `test-plan` — 完整測試策略
- `dev-task` — 開發流程中的驗證環節
- `code-review` — 更深入的品質審查
