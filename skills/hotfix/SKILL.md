---
name: hotfix
description: >-
  Hotfix 緊急修復流程 — 從 root cause analysis → minimal fix → regression test →
  fast-track review → staged deploy → postmortem 的完整工作流程。
  適用於：production 環境發生 P0/P1 bug 需緊急修復、critical security vulnerability、
  資料損壞或服務中斷。
  不適用於：非緊急 bug（走正常 dev-task 流程）、feature request 偽裝成 hotfix、
  或需要大範圍重構才能修復的問題（先做 workaround 再排入 sprint）。
---

# Hotfix 緊急修復流程

## 適用時機

- Production P0/P1 incident
- Critical security vulnerability
- 資料損壞或完整性問題
- 服務中斷影響核心功能

## 不適用時機

- 非緊急 bug → 用 `dev-task` skill 走正常流程
- 需要大範圍重構 → 先做 minimal workaround，再排 sprint
- Feature request → 不管多緊急，hotfix 不做 feature

---

## 執行流程

### Step 1: 建立 Hotfix Branch

```bash
# From main/production branch
git checkout main
git pull origin main
git checkout -b hotfix/PS-{id}-{short-description}
```

命名範例：
- `hotfix/PS-142-fix-payment-timeout`
- `hotfix/PS-143-patch-xss-vulnerability`

### Step 2: Root Cause Analysis (5 Whys)

在修 code 之前，先釐清根因：

```markdown
## 5 Whys Analysis

**Symptom**: Users cannot complete checkout

1. **Why?** Payment API returns 500 error
2. **Why?** Database connection pool exhausted
3. **Why?** Connections not being released after timeout
4. **Why?** Error handler missing `finally` block to release connection
5. **Why?** No code review checklist item for resource cleanup

**Root Cause**: Missing resource cleanup in error path
**Contributing Factor**: No connection pool monitoring alert
```

記錄於 `.studio/reviews/hotfix-PS-{id}-rca.md`

### Step 3: 實作 Minimal Fix

**原則：最小化變更**

- ✅ 只修復 root cause
- ✅ 加入防禦性檢查
- ❌ 不做 refactoring
- ❌ 不加新功能
- ❌ 不改不相關的程式碼

```
# Commit message format
fix({scope}): {description}

Root cause: {brief explanation}
Fixes: #{issue_number}
```

### Step 4: 撰寫 Regression Test

**必須**為 hotfix 撰寫測試，確保同一問題不再發生：

```typescript
// Example: regression test for the fix
describe('Payment - Connection Pool (regression PS-142)', () => {
  it('should release connection on timeout error', async () => {
    // Simulate the exact failure scenario
    const mockTimeout = simulateDbTimeout();
    await processPayment(mockOrder);
    
    // Verify connection was released
    expect(connectionPool.activeCount).toBe(0);
  });
});
```

測試命名慣例：包含 `regression` 和 issue ID。

### Step 5: Fast-Track Code Review

Hotfix review 精簡版，只檢查：

| # | 檢查項目 | 狀態 |
|---|---------|------|
| 1 | Fix addresses root cause (not just symptom) | |
| 2 | No unrelated changes | |
| 3 | Regression test covers the failure scenario | |
| 4 | No new security issues introduced | |
| 5 | Error handling is correct | |
| 6 | No data loss risk | |

### Step 6: Staged Deployment

```
1. Deploy to staging
   └─ Run smoke tests
   └─ Verify fix resolves the issue
   └─ Check no regression in related features

2. Deploy to production (with monitoring)
   └─ Canary deployment if available
   └─ Monitor error rates for 30 minutes
   └─ Verify fix in production
   └─ Confirm with reporter/stakeholders
```

配合 `release-check` skill 的 Fast Mode 執行精簡檢查清單。

### Step 7: 撰寫 Postmortem

```markdown
## Postmortem — PS-{id}: {title}

**Date**: {date}
**Duration**: {incident_start} → {resolved_at} ({total_duration})
**Severity**: P0 / P1
**Impact**: {affected_users_or_scope}

### Timeline
- HH:MM — Issue reported
- HH:MM — Investigation started
- HH:MM — Root cause identified
- HH:MM — Fix deployed to staging
- HH:MM — Fix deployed to production
- HH:MM — Confirmed resolved

### Root Cause
{5 Whys summary}

### Fix Applied
{Brief description of the fix}

### Action Items
| # | Action | Owner | Due | Status |
|---|--------|-------|-----|--------|
| 1 | Add connection pool monitoring alert | | | |
| 2 | Add resource cleanup to review checklist | | | |
| 3 | Refactor connection pool with proper timeout handling | | | |
```

存放於 `.studio/reviews/postmortem-PS-{id}-{date}.md`

### Step 8: Follow-up Tasks

如果 hotfix 是 workaround 而非完整修復：

1. 建立 follow-up task（走正常 `dev-task` 流程）
2. 標記 tech debt 等級（通常 🔴 或 🟡）
3. 排入下一個 sprint 的 backlog

---

## Git Flow 整合

```bash
# After production deploy is verified
git checkout main
git merge hotfix/PS-{id}-{desc}
git tag -a v{version} -m "Hotfix: {description}"

# Also merge back to develop
git checkout develop
git merge hotfix/PS-{id}-{desc}

# Cleanup
git branch -d hotfix/PS-{id}-{desc}
```

---

## 相關 Skills

- `release-check` — 使用 Fast Mode 做精簡發布檢查
- `changelog` — 生成 hotfix 版本的 changelog entry
- `code-review` — 完整 code review（非 hotfix 場景）
- `dev-task` — 正常開發流程（follow-up tasks）
