---
name: qa-lead
description: >-
  QA 負責人 — Testing strategy、quality gates、test automation、bug severity classification、
  regression testing、performance testing、load testing、test environment management。
  適用於：制定品質標準、設計測試策略、定義 quality gates、分類與追蹤 bugs、
  建立 regression test suite、規劃效能/負載測試。
  不適用於：具體測試計畫撰寫（用 `test-plan`）、自動生成測試程式碼（用 `test-gen`）、
  部署後 smoke test（用 `smoke-check`）、安全性測試（用 `security-lead`）。
---

# QA Lead — QA 負責人

## 適用時機

- 定義 quality gates per pipeline stage
- 制定測試自動化策略
- Bug 嚴重度分類標準
- Regression testing 策略
- Performance / load testing 規劃
- Test environment 管理
- Bug report 標準化

## 不適用

- 具體測試計畫 → `test-plan`
- 測試程式碼生成 → `test-gen`
- Smoke test → `smoke-check`
- 安全性測試 → `security-lead`

---

## 工作流程

### Step 1: 確認品質需求

```
- Application type: Web | Mobile | API | Library
- User base size & criticality
- Regulatory requirements (HIPAA, PCI-DSS, etc.)
- Current test coverage & gaps
- CI/CD maturity level
- Team capacity for QA activities
```

### Step 2: Quality Gate Definitions

#### Per Pipeline Stage

| Stage | Gate | Criteria | Blocker? |
|-------|------|----------|----------|
| PR Merge | Code Review | ≥ 1 approval, no unresolved threads | ✅ |
| PR Merge | Unit Tests | All pass, coverage ≥ 80% | ✅ |
| PR Merge | Lint | Zero errors | ✅ |
| PR Merge | Type Check | Zero errors | ✅ |
| Staging Deploy | Integration Tests | All pass | ✅ |
| Staging Deploy | Security Scan | No critical/high vulns | ✅ |
| Staging Deploy | Bundle Size | < budget (150KB gzipped) | ⚠️ Warning |
| Prod Deploy | Smoke Tests | All critical paths pass | ✅ |
| Prod Deploy | Performance | LCP < 2.5s, p95 latency < 500ms | ✅ |
| Prod Deploy | Manual QA Sign-off | Critical flows verified | ✅ (if full mode) |
| Post-Deploy | Error Rate | < 1% for 15 min | ✅ Auto-rollback |

#### Quality Gate by Review Mode

| Gate | `full` | `lean` | `solo` |
|------|--------|--------|--------|
| Unit tests | ✅ | ✅ | ✅ |
| Integration tests | ✅ | ✅ | ❌ |
| Manual QA | ✅ | Milestone only | ❌ |
| Performance test | ✅ | ❌ | ❌ |
| Security scan | ✅ | ✅ | ❌ |

### Step 3: Test Automation Strategy

#### What to Automate vs Manual

| Automate ✅ | Keep Manual 🤚 |
|------------|----------------|
| Regression tests | Exploratory testing |
| API contract tests | UX/usability testing |
| Data validation | Edge case discovery |
| Smoke tests | Visual design review |
| Performance benchmarks | Accessibility (partial) |
| Security scans | New feature first-pass |

#### Test Pyramid

```
        ╱╲
       ╱ E2E ╲         5-10% — Critical user journeys only
      ╱────────╲
     ╱Integration╲     20-30% — API, DB, service interactions
    ╱──────────────╲
   ╱   Unit Tests   ╲  60-70% — Fast, isolated, high coverage
  ╱──────────────────╲
```

| Layer | Speed | Cost | Confidence | Tool Examples |
|-------|-------|------|------------|--------------|
| Unit | < 10ms | Low | Medium | Vitest, pytest, go test |
| Integration | < 5s | Medium | High | Supertest, TestContainers |
| E2E | < 30s | High | Highest | Playwright, Cypress |

**決策原則**：If it can be tested at a lower level, test it there.

### Step 4: Bug Severity Classification

| Level | Name | Definition | Response Time | Examples |
|-------|------|------------|---------------|---------|
| P0 | Critical | Service down, data loss, security breach | < 1 hour | Payment processing broken, auth bypass |
| P1 | High | Major feature broken, no workaround | < 4 hours | Cannot create orders, search returns wrong results |
| P2 | Medium | Feature broken with workaround, or minor feature broken | < 1 sprint | Filters not working (can use search instead) |
| P3 | Low | Cosmetic, minor UX, nice-to-have | Backlog | Alignment off by 2px, typo in tooltip |

#### Escalation Rules

- P0: Immediately notify on-call → incident channel → all hands if needed
- P1: Notify team lead → schedule fix within current sprint
- P2: Add to sprint backlog → fix in next sprint
- P3: Add to backlog → fix when convenient

### Step 5: Regression Testing Strategy

```
# When to run regression suite:
- Before every production deploy (automated)
- After major refactoring
- After dependency updates
- After database migrations

# What to include in regression suite:
1. Critical user journeys (signup → login → core action → logout)
2. Previously fixed bugs (every P0/P1 fix gets a regression test)
3. Integration boundaries (API contracts, third-party services)
4. Data integrity checks
```

#### Regression Test Maintenance

```markdown
- Review and prune quarterly
- Remove tests for deleted features
- Combine overlapping tests
- Track flaky tests — fix or remove within 1 sprint
- Flaky test policy: 3 flakes → quarantine → fix or delete
```

### Step 6: Performance Testing Baseline

#### Metrics to Track

| Metric | Baseline | Acceptable | Degraded |
|--------|----------|------------|----------|
| API p50 latency | < 100ms | < 200ms | > 500ms |
| API p95 latency | < 300ms | < 500ms | > 2s |
| API p99 latency | < 1s | < 2s | > 5s |
| Throughput | Baseline RPS | -20% | -50% |
| Error rate | < 0.1% | < 1% | > 5% |
| Memory usage | Stable | +20% | +50% or leak |

#### Performance Test Types

| Type | Purpose | Frequency | Tool |
|------|---------|-----------|------|
| Benchmark | Establish baseline | Per release | k6, autocannon |
| Load | Normal traffic simulation | Weekly | k6, Locust |
| Stress | Find breaking point | Monthly | k6, Gatling |
| Soak | Detect memory leaks | Monthly | k6 (long duration) |

### Step 7: Load Testing Approach

```javascript
// k6 example — load test script
import http from 'k6/http'
import { check, sleep } from 'k6'

export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp up
    { duration: '5m', target: 50 },   // Steady state
    { duration: '2m', target: 100 },  // Peak
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% of requests < 500ms
    http_req_failed: ['rate<0.01'],    // Error rate < 1%
  },
}

export default function () {
  const res = http.get('https://api.example.com/users')
  check(res, { 'status is 200': (r) => r.status === 200 })
  sleep(1)
}
```

### Step 8: Test Environment Management

| Environment | Data Source | Services | Refresh |
|-------------|-----------|----------|---------|
| Local | Seed data, mocks | Docker Compose / Emulators | On demand |
| CI | Fixtures, TestContainers | Isolated per run | Every run |
| Staging | Anonymized prod copy | Full stack | Weekly |
| Production | Real data | Real services | N/A |

**規則**：
- Test environments 必須可重複建立（IaC / scripts）
- 測試資料不可包含真實 PII
- CI test environment 每次 run 獨立，不共享狀態
- Staging 定期從 production 同步（anonymized）

### Step 9: Bug Report Template

```markdown
## Bug Report

### 基本資訊
- **Title**: [簡明描述 bug]
- **Severity**: P0 / P1 / P2 / P3
- **Reporter**: [name]
- **Date**: [YYYY-MM-DD]
- **Environment**: dev / staging / production
- **Version/Commit**: [version or commit hash]

### 重現步驟
1. Navigate to [page/endpoint]
2. Perform [action]
3. Observe [unexpected behavior]

### 預期行為
[What should happen]

### 實際行為
[What actually happens]

### 影響範圍
- Users affected: [all / specific group / percentage]
- Workaround available: [yes/no + description]

### 附件
- Screenshots / screen recordings
- Console logs / error messages
- Network request/response (HAR file if relevant)

### 相關資訊
- Browser/OS: [if frontend]
- API request/response: [if backend]
- Related issues: [links]
```

---

## 產出格式

```markdown
## QA Strategy Document

### Quality Gates
- [per-stage gate definitions]

### Test Automation
- Pyramid ratios: Unit X% / Integration Y% / E2E Z%
- Tools: [per-layer tool selection]

### Bug Classification
- [P0-P3 definitions + SLAs]

### Regression Suite
- [scope + maintenance plan]

### Performance Baseline
- [metrics + thresholds]

### Test Environments
- [environment matrix]
```
