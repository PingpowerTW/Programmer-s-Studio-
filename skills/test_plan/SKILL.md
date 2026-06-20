---
name: test-plan
description: >-
  制定測試計畫：測試策略、Test Pyramid 比例、Critical Path 識別、覆蓋率目標、測試環境、測試資料策略、CI 整合。
  適用於新專案啟動、大功能開發前、測試債務清理。不適用於單一 bug 修復或已有完整測試計畫的小改動。
  輸出結構化測試計畫文件。
---

# 測試計畫 — Test Plan Skill

## 適用時機

- **When to Use**: 新專案 bootstrap、大功能開發前規劃、測試覆蓋率不足需要補齊、CI pipeline 建設
- **When NOT to Use**: 單一 bug fix（直接寫測試）、已有健全測試計畫的微小改動

## 工作流程

### Step 1 — 理解專案背景

收集以下資訊再制定計畫：

- Tech stack（前端/後端/DB/infra）
- 專案類型（SaaS / API service / library / CLI）
- 現有測試狀態（有無測試？覆蓋率？CI？）
- 團隊規模與測試經驗
- 部署頻率與 release cadence

### Step 2 — 測試策略概覽

根據專案類型選擇策略：

| 專案類型 | 重點策略 |
|---------|---------|
| SaaS Web App | E2E critical paths + component tests + API contract tests |
| API Service | Integration tests (request/response) + unit for business logic |
| Library/SDK | Unit tests 為主 + integration for public API surface |
| CLI Tool | Integration tests (stdin/stdout) + unit for parsers/logic |
| Firebase App | Rules unit tests + Emulator integration + E2E for auth flows |

### Step 3 — Test Pyramid 配比

Standard ratio — adjust per project:

```
        ┌───────┐
        │  E2E  │  ~10% — Critical user journeys only
        │ (few) │
       ┌┴───────┴┐
       │ Integr. │  ~20% — API boundaries, DB queries, service interactions
       │  (some) │
      ┌┴─────────┴┐
      │   Unit    │  ~70% — Pure functions, business logic, utilities
      │  (many)   │
      └───────────┘
```

**Ratio justification**:
- Unit: fast, cheap, high signal — cover all branching logic here
- Integration: validates boundaries — DB, HTTP, auth, file I/O
- E2E: expensive, slow, flaky-prone — only for revenue-critical paths

**Anti-patterns to avoid**:
- Ice cream cone（E2E > Unit）→ slow CI, flaky hell
- Hourglass（no integration）→ unit passes but integration fails

### Step 4 — Stack-Specific 測試框架

| Stack | Unit | Integration | E2E |
|-------|------|-------------|-----|
| React/Next.js | Vitest / Jest | React Testing Library | Playwright / Cypress |
| Vue/Nuxt | Vitest | Vue Test Utils + MSW | Playwright / Cypress |
| Node.js (Express/Fastify) | Vitest / Jest | Supertest | Playwright |
| Python (FastAPI/Django) | pytest | pytest + httpx / TestClient | pytest + Playwright |
| Go | `testing` + testify | `httptest` | external (Playwright) |
| Rust | `cargo test` | actix-web `test` module | external (Playwright) |
| Firebase | Jest + `@firebase/rules-unit-testing` | Emulator Suite | Cypress |

### Step 5 — Critical Path Identification

Map user flows that **MUST** have E2E coverage:

```markdown
## Critical Paths (example)
1. 🔴 Sign Up → Email Verify → First Login → Onboarding
2. 🔴 Login → Create Resource → Save → Verify Persisted
3. 🔴 Payment Flow → Checkout → Webhook → Subscription Active
4. 🟡 Settings → Update Profile → Verify Changes
5. 🟡 Search → Filter → Paginate → Detail View
```

**Priority rules**:
- 🔴 **P0**: Revenue-impacting, auth, data mutation — always tested
- 🟡 **P1**: Core UX flows — tested when capacity allows
- 🟢 **P2**: Edge cases, admin — manual or deferred

### Step 6 — Coverage Targets

Set per-module, not project-wide:

| Module | Target | Rationale |
|--------|--------|-----------|
| Business logic / domain | ≥90% | Core value, pure functions, easy to test |
| API routes / controllers | ≥80% | Integration tests cover request→response |
| UI components | ≥70% | Component tests, skip pure layout |
| Utilities / helpers | ≥95% | Pure functions, no excuse |
| Config / bootstrap | ≥50% | Low value, high churn |
| Generated code | skip | Don't test what you don't own |

**Coverage tool config** (example vitest):
```ts
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      thresholds: { statements: 80, branches: 75, functions: 80, lines: 80 },
      exclude: ['**/*.d.ts', '**/types/**', '**/generated/**', '**/*.config.*'],
    },
  },
});
```

### Step 7 — Test Naming Conventions

Use `describe` / `it` pattern with behavior-driven names:

```ts
// ✅ Good — describes behavior
describe('CartService', () => {
  describe('addItem', () => {
    it('should add item to empty cart', () => { /* ... */ });
    it('should increment quantity for existing item', () => { /* ... */ });
    it('should throw when item is out of stock', () => { /* ... */ });
  });
});

// ❌ Bad — vague, no context
test('test1', () => { /* ... */ });
test('cart works', () => { /* ... */ });
```

**File naming**: `*.test.ts` or `*.spec.ts` — pick one per project, stay consistent.

### Step 8 — Mock/Stub Guidelines

| Scenario | Approach |
|----------|----------|
| External API (Stripe, SendGrid) | **Mock** — unreliable, rate-limited, costs money |
| Database queries | **Real** (test DB or in-memory) for integration; mock for unit |
| File system | **Mock** for unit; real temp dir for integration |
| Time / Date | **Mock** — `vi.useFakeTimers()` or `freezegun` |
| Internal modules | **Don't mock** — test through the real code path |
| Firebase Auth / Firestore | **Emulator** for integration; mock for unit |

**Rule of thumb**: Mock at the boundary, never mock what you own.

### Step 9 — Snapshot Testing Policy

- ✅ **Use for**: serialized output (API responses, config generation, AST transforms)
- ❌ **Avoid for**: UI components (fragile, noisy diffs, low signal)
- ⚠️ **If used**: review snapshot diffs carefully in PR — never blindly update

### Step 10 — Test Data Strategy

| Approach | When to Use |
|----------|-------------|
| **Factories** (fishery, factory-boy) | Complex objects with relationships |
| **Fixtures** (JSON/YAML files) | Stable reference data, seed data |
| **Builders** (custom builder pattern) | Tests needing specific field variations |
| **faker** (faker.js, Faker) | Randomized data for property-based feel |

```ts
// Factory example (fishery)
import { Factory } from 'fishery';

const userFactory = Factory.define<User>(({ sequence }) => ({
  id: `user-${sequence}`,
  email: `user${sequence}@test.com`,
  role: 'member',
  createdAt: new Date('2024-01-01'),
}));

// Usage
const admin = userFactory.build({ role: 'admin' });
const users = userFactory.buildList(5);
```

### Step 11 — Flaky Test Management

1. **Detection**: CI marks tests that fail then pass on retry
2. **Quarantine**: Move flaky tests to `describe.skip` with `// FLAKY:` tag + issue link
3. **Budget**: Max 3 quarantined tests at any time — fix or delete
4. **Root causes to investigate**:
   - Shared mutable state between tests
   - Time-dependent assertions (`setTimeout`, animations)
   - Network calls not mocked
   - Race conditions in async setup/teardown
5. **Prevention**: Each test must be independently runnable (`it.only` must pass)

### Step 12 — Performance Test Baseline

Define baseline for critical operations:

```ts
// Vitest benchmark example
import { bench, describe } from 'vitest';

describe('SearchService', () => {
  bench('should search 10k records under 100ms', async () => {
    await searchService.search('query', { limit: 100 });
  }, { time: 1000, iterations: 10 });
});
```

**Baseline checklist**:
- API response time p95 < target (e.g., 200ms)
- Page load (LCP) < 2.5s
- DB query time for common queries < 50ms
- Bundle size delta per PR (tracked via `size-limit` or similar)

### Step 13 — CI Integration

| Stage | Tests | Blocking? | Trigger |
|-------|-------|-----------|---------|
| Pre-commit | Lint + type check | ✅ Yes | `husky` / `lefthook` |
| PR (push) | Unit + Integration | ✅ Yes | Every push to PR |
| PR (merge) | E2E (critical paths) | ✅ Yes | Before merge |
| Nightly | Full E2E + performance | ❌ No (alert) | Cron schedule |
| Release | Smoke tests on staging | ✅ Yes | Pre-deploy gate |

**CI config tips**:
- Parallelize test suites (`--shard` in vitest, `--split` in pytest)
- Cache dependencies aggressively
- Fail fast: `--bail 1` for PR checks
- Separate test DB per CI run (avoid shared state)

## 輸出格式

產出一份 `TEST_PLAN.md` 包含：

```markdown
# Test Plan — [Project Name]

## 1. 測試策略
## 2. Test Pyramid & 比例
## 3. Critical Paths (P0/P1/P2)
## 4. Coverage Targets (per module)
## 5. 測試框架 & 工具
## 6. Test Data Strategy
## 7. Mock/Stub Policy
## 8. Flaky Test Policy
## 9. CI Integration
## 10. Performance Baselines
```

## 相關 Skills

- Use `code-review` skill for reviewing test quality in PRs
- Use `defensive-coding-checker` skill for identifying untested error paths
- Use `release-checklist` skill for pre-release test gates
