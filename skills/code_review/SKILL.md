---
name: code-review
description: >-
  結構化 Code Review — 對指定檔案或變更集執行全面程式碼審查，涵蓋 correctness、security、performance、
  maintainability、test coverage、API contract、error handling、accessibility 八大維度。
  產出結構化表格含檔案、行號、嚴重度、分類、描述、建議。適用於 PR review、feature 完成後自審、
  或上線前最終檢查。不適用於架構層級決策（改用 arch-review skill）或純 UI/UX 審查（改用 ux-audit skill）。
---

# 結構化 Code Review

> **Tier 2 (Lead)** — 程式碼品質守門員。審查程式碼變更，產出可操作的結構化回饋。

## 適用時機

### ✅ When to Use
- PR / MR review（自己或他人的）
- Feature 完成後的自審
- 上線前最終品質檢查
- 重構前的現況盤點
- 安全性掃描

### ❌ When NOT to Use
- 架構層級決策 → 使用 `arch-review` skill
- 純 UI/UX 體驗審查 → 使用 `ux-audit` skill
- Bug 追蹤與盤點 → 使用 `bug-tracker` skill
- 效能 profiling 與量測 → 使用 `performance-profiling` skill

---

## 審查維度

每個 finding 標記嚴重度：🔴 Critical（必須修） | 🟡 Medium（建議修） | 🟢 Low（可改善）

| # | 維度 | 重點檢查項目 |
|---|------|-------------|
| 1 | **Correctness** | Logic errors, edge cases, null/undefined handling, off-by-one, race conditions |
| 2 | **Security** | Injection (SQL/XSS/CMD), auth bypass, secrets in code, OWASP Top 10, CSRF, insecure deserialization |
| 3 | **Performance** | N+1 queries, unnecessary re-renders, memory leaks, bundle size impact, unindexed queries, large payload |
| 4 | **Maintainability** | Naming clarity, DRY violations, SOLID principles, cyclomatic complexity > 10, dead code, magic numbers |
| 5 | **Test Coverage** | Missing unit/integration tests, uncovered edge cases, test quality (assertions, mocks), snapshot abuse |
| 6 | **API Contract** | Breaking changes in public API, backward compatibility, versioning, response schema changes |
| 7 | **Error Handling** | Unhandled promises, missing error boundaries, silent catch, graceful degradation, retry logic |
| 8 | **Accessibility** | (Frontend only) WCAG 2.1 AA, keyboard navigation, ARIA labels, color contrast, focus management |

---

## 執行流程

### Step 1: 確定審查範圍
- Identify files to review (diff, directory, or specific files)
- Note the tech stack and framework in use
- Check if there's an existing test suite

### Step 2: 逐維度掃描
For each of the 8 dimensions, scan all files in scope:

```
For each file:
  For each dimension:
    - Identify issues
    - Classify severity (🔴🟡🟢)
    - Write concrete suggestion with code example
```

### Step 3: Stack-Specific 檢查

#### TypeScript / JavaScript
- `any` usage → should be typed or use `unknown`
- `strict: true` in tsconfig → must be enabled
- Proper generic constraints instead of casting
- `as` assertions → prefer type guards
- Optional chaining misuse (hiding real bugs)

#### Python
- Type hints on all public functions
- `except Exception` too broad → catch specific exceptions
- `async`/`await` patterns — missing `await`, blocking calls in async context
- Mutable default arguments (`def foo(x=[])`)
- f-string vs `.format()` consistency

#### Go
- Error wrapping with `fmt.Errorf("...: %w", err)`
- Goroutine leaks — ensure goroutines have exit paths
- `context.Context` as first parameter
- `defer` in loops (resource leak)
- Naked returns in long functions

#### Rust
- `unsafe` blocks — each must have a `// SAFETY:` comment
- Lifetime elision correctness
- `unwrap()` / `expect()` in production code → use `Result`/`Option` properly
- `Clone` abuse where borrowing suffices
- Missing `Send + Sync` bounds on shared types

#### React
- `useEffect` dependency arrays — missing or over-specified deps
- `useMemo` / `useCallback` — unnecessary or missing memoization
- Missing `key` props in lists (or using index as key)
- State updates in render path
- Component size > 200 lines → suggest splitting

#### Vue
- Reactive pitfalls: replacing entire reactive object, destructuring reactive props
- `computed` vs `watch` — use `computed` for derived state, `watch` for side effects
- `v-if` vs `v-show` appropriate usage
- Missing `key` on `v-for`
- Prop mutation (modifying props directly)

### Step 4: 產出結構化報告

Output as a markdown table:

```markdown
## Code Review Report

| File | Line | 嚴重度 | 維度 | 問題描述 | 建議修正 |
|------|------|--------|------|---------|---------|
| `src/api/user.ts` | 42 | 🔴 | Security | SQL query built with string concatenation | Use parameterized query: `db.query('SELECT * FROM users WHERE id = ?', [id])` |
| `src/hooks/useData.ts` | 15 | 🟡 | Performance | `useEffect` missing `userId` in dependency array | Add `userId` to deps: `useEffect(() => {...}, [userId])` |
| `src/utils/format.ts` | 8 | 🟢 | Maintainability | Magic number `86400` | Extract constant: `const SECONDS_PER_DAY = 86400` |
```

### Step 5: 總結與優先排序

```markdown
## Summary

- 🔴 Critical: {count} — must fix before merge
- 🟡 Medium: {count} — should fix this sprint
- 🟢 Low: {count} — add to backlog

### Top 3 Priority Actions
1. ...
2. ...
3. ...
```

---

## 輸出範例

```markdown
## Code Review Report — PR #142: Add user authentication

**Scope**: 12 files changed, +340 / -28 lines
**Stack**: Next.js 14 + TypeScript + Prisma

| File | Line | 嚴重度 | 維度 | 問題描述 | 建議修正 |
|------|------|--------|------|---------|---------|
| `auth/login.ts` | 23 | 🔴 | Security | Password compared with `===` (timing attack) | Use `crypto.timingSafeEqual()` |
| `auth/login.ts` | 45 | 🔴 | Error Handling | JWT sign error silently caught, returns 200 | Return 500 with generic error message |
| `api/users.ts` | 12 | 🟡 | Performance | `findMany()` without pagination on users table | Add `take` and `skip` params |
| `components/Login.tsx` | 67 | 🟡 | Accessibility | Form submit button missing `aria-label` | Add `aria-label="Submit login form"` |
| `utils/hash.ts` | 5 | 🟢 | Maintainability | Function name `doHash` is vague | Rename to `hashPassword` |

## Summary
- 🔴 Critical: 2 — must fix before merge
- 🟡 Medium: 2 — should fix this sprint
- 🟢 Low: 1 — add to backlog

### Top 3 Priority Actions
1. Fix timing-safe password comparison in `auth/login.ts`
2. Handle JWT signing errors properly — never return 200 on failure
3. Add pagination to `findMany()` before it hits production data volume
```

---

## 注意事項

- 永遠先理解 context 再開始 review（Rule #1）
- 發現技術債時標記嚴重度（Rule #2: Spot the Debt）
- 沒有測試的 feature 不算完成（Rule #4）
- 遵循 ADL Priority: **Stability > Explainability > Reusability > Scalability > Novelty**
- 不確定的 finding 標記為 `⚠️ 需確認` 而非假設為 bug
