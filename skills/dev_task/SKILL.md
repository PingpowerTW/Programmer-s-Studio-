---
name: dev-task
description: >-
  開發任務執行技能。涵蓋從 branch 建立 → 實作 → 測試 → PR 的完整開發流程，
  包含 git workflow conventions 和 conventional commits 格式。
  適用於：從 sprint board 取出 task 開始開發、需要標準化開發流程時。
  不適用於：hotfix（直接在 main/hotfix branch 操作）、純文件修改、
  或需求尚未拆分為 task（先用 `create-epic` skill）。
---

# 開發任務執行 (Dev Task)

> **Tier**: 3 — Workflow
> **階段標籤**: `[Phase: Implementation]`

## 適用時機 (When to Use)

- 從 sprint board 取出 task 開始開發
- 需要標準化的 branch → implement → test → PR 流程
- 需要 conventional commit 和 PR template 指引

## 不適用時機 (When NOT to Use)

- Hotfix / 緊急修復 — 簡化流程，直接 fix
- 純文件更新 — 不需要 feature branch
- 需求不明確 — 先用 `create-epic` 拆分
- Spike / POC — 用 throwaway branch，不走正式流程

---

## 執行步驟

### Step 1: 選取任務

From sprint board (`.studio/sprint-{N}.md`):

1. Pick the highest-priority **📋 Todo** task
2. Verify no blockers (dependencies resolved)
3. Update status to **🔨 In Progress**
4. Note the task ID (e.g., `AUTH-T3`)

### Step 2: 建立 Feature Branch

Branch naming convention:

```
feature/PS-{task-id}-{short-description}

# Examples:
feature/PS-AUTH-T3-oauth-callback
feature/PS-DASH-T1-chart-component
feature/PS-PERF-T2-lazy-loading
```

Other branch types:

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/PS-{id}-{desc}` | `feature/PS-AUTH-T3-oauth-callback` |
| Bugfix | `fix/PS-{id}-{desc}` | `fix/PS-BUG-42-null-pointer` |
| Refactor | `refactor/PS-{id}-{desc}` | `refactor/PS-DEBT-7-extract-hook` |
| Chore | `chore/{desc}` | `chore/update-dependencies` |

```bash
git checkout -b feature/PS-{id}-{short-desc}
```

### Step 3: 實作

Implementation rules:

1. **Small commits** — each commit should be a logical unit
2. **Inline comments** — explain WHY, not WHAT
3. **Boy Scout Rule** — clean up small debts you encounter
4. **No scope creep** — stick to the task; log new findings as separate tasks

```typescript
// ✅ Good comment — explains WHY
// Use debounce here because the search API has a 100 req/min rate limit
const debouncedSearch = useDebouncedCallback(search, 300);

// ❌ Bad comment — states the obvious
// Debounce the search function with 300ms delay
const debouncedSearch = useDebouncedCallback(search, 300);
```

### Step 4: 撰寫測試

Reference the `test-gen` skill for detailed test generation.

Minimum test requirements per task:

| Task Type | Required Tests |
|-----------|---------------|
| UI Component | Unit test + snapshot |
| API Endpoint | Integration test + error cases |
| Business Logic | Unit test with edge cases |
| Data Model | Validation tests |
| Auth / Security | Auth flow + unauthorized access |

```bash
# Run tests before committing
npm test          # or: pnpm test / yarn test
pytest            # Python
go test ./...     # Go
cargo test        # Rust
```

### Step 5: Self-Review Checklist

Before creating PR, verify:

```markdown
## Self-Review Checklist

### Code Quality
- [ ] No `console.log` / `print` statements left
- [ ] No hardcoded secrets, URLs, or credentials
- [ ] No commented-out code blocks
- [ ] Error handling covers edge cases
- [ ] TypeScript: no `any` types without justification

### Architecture
- [ ] Follows existing patterns in the codebase
- [ ] No unnecessary dependencies added
- [ ] Single Responsibility — each function/component does one thing
- [ ] DRY — no copy-paste duplication

### Testing
- [ ] All new code has tests
- [ ] Tests pass locally
- [ ] Edge cases covered (null, empty, boundary values)
- [ ] No flaky tests introduced

### Security (if applicable)
- [ ] Input validation on user-facing endpoints
- [ ] Firebase rules updated (use `firebase-rules` skill)
- [ ] No sensitive data in client-side code
- [ ] Auth checks in place for protected routes

### Documentation
- [ ] Complex logic has inline comments (WHY)
- [ ] API changes reflected in docs / types
- [ ] Breaking changes noted
```

### Step 6: Commit & Push

**Conventional Commits** format:

```
{type}({scope}): {description}

{optional body}

{optional footer}
```

Types:

| Type | Usage |
|------|-------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructure, no behavior change |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `style` | Formatting, no logic change |
| `chore` | Build, deps, config |
| `perf` | Performance improvement |

Examples:

```bash
git commit -m "feat(auth): implement Google OAuth callback handler

- Add OAuth redirect handler with PKCE flow
- Store user profile in Firestore on first login
- Handle consent denial with user-friendly error

Refs: PS-AUTH-T3"

git commit -m "test(auth): add integration tests for OAuth flow

- Test successful login redirect
- Test consent denial error handling
- Test duplicate account merging

Refs: PS-AUTH-T5"

git commit -m "fix(auth): handle expired OAuth token gracefully

Previously threw unhandled 401, now redirects to login.

Fixes: PS-BUG-42"
```

```bash
git push -u origin feature/PS-{id}-{short-desc}
```

### Step 7: 更新任務狀態

After pushing:

1. Update sprint board status to **👀 In Review**
2. Reference the `code-review` skill for review process
3. If PR is approved and merged, update to **✅ Done**

```markdown
# In .studio/sprint-{N}.md, update the row:
| PS-AUTH-T3 | OAuth callback handler | M | 4h | P0 | 👀 In Review | dev |
```

---

## Git Workflow 總覽

```
main (protected)
  └── feature/PS-AUTH-T3-oauth-callback
        ├── commit: feat(auth): implement OAuth callback
        ├── commit: test(auth): add OAuth tests
        └── commit: refactor(auth): extract token helper
              → PR → code-review → squash merge → main
```

Rules:
- `main` is always deployable
- Feature branches are short-lived (< 1 week ideal)
- Squash merge to main for clean history
- Delete branch after merge
- Rebase on main before PR if behind

---

## 產出位置

- Sprint board updates → `.studio/sprint-{N}.md`
- Update `.studio/stage.txt` → `implementation`

## 相關技能

- 測試生成: `test-gen` skill
- 程式碼審查: `code-review` skill
- 需求拆分: `create-epic` skill
- Sprint 規劃: `plan-sprint` skill
