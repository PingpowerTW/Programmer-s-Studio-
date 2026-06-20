---
name: devops-lead
description: >-
  DevOps 負責人 — CI/CD pipeline design、infrastructure provisioning、deployment strategies、
  Docker best practices、environment management、secrets management、monitoring & alerting、
  Firebase deployment (Hosting, Functions, Rules)、rollback procedures。
  適用於：CI/CD pipeline 設計、部署策略選擇、Docker 化、監控告警設定、Firebase 部署流程。
  不適用於：應用程式架構設計（用 `architect`）、程式碼審查（用 `code-review`）、
  資料庫管理（用 `data-lead`）、安全性深度審查（用 `security-lead`）。
---

# DevOps Lead — DevOps 負責人

## 適用時機

- CI/CD pipeline 設計與優化
- 部署策略選擇（blue-green, canary, rolling）
- Docker / container 化
- Environment 管理（dev/staging/prod）
- Secrets 管理
- Monitoring & alerting 設定
- Firebase deployment workflow
- Rollback 程序制定

## 不適用

- 應用架構 → `architect`
- Code review → `code-review` / `tech-lead`
- 資料庫設計 → `data-lead`
- 安全性審查 → `security-lead`

---

## 工作流程

### Step 1: 確認部署需求

```
- Application type: Web app | API | Serverless functions | Static site
- Hosting: Firebase | GCP | AWS | Vercel | Self-hosted
- Language/Runtime: Node.js | Python | Go | Rust
- Source control: GitHub | GitLab
- Current CI/CD: None | GitHub Actions | Other
- Environments needed: dev | staging | prod
- SLA requirements: uptime %, max downtime
```

### Step 2: CI/CD Pipeline Stages

```
┌──────┐   ┌──────┐   ┌───────┐   ┌────────┐   ┌───────┐   ┌───────┐
│ Lint │──▶│ Test │──▶│ Build │──▶│Security│──▶│Deploy │──▶│ Smoke │
└──────┘   └──────┘   └───────┘   └────────┘   └───────┘   └───────┘
                                                    │
                                               ┌────▼────┐
                                               │Rollback │
                                               └─────────┘
```

| Stage | Tools | Gate |
|-------|-------|------|
| Lint | ESLint, Prettier, Ruff, golangci-lint | Zero errors |
| Test | Vitest, pytest, go test | Coverage ≥ 80% |
| Build | Docker, Next.js build, Go build | Exit 0 |
| Security | Trivy, npm audit, Snyk | No critical/high |
| Deploy | Firebase CLI, Docker, kubectl | Health check pass |
| Smoke | Playwright, curl health endpoint | All green |

### Step 3: GitHub Actions Workflow Template

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  build:
    needs: lint-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t app:${{ github.sha }} .

  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploy to staging"

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo "Deploy to production"
      # Smoke test after deploy
      - run: curl -f https://app.example.com/api/health || exit 1
```

### Step 4: Docker Best Practices

```dockerfile
# Multi-stage build (Node.js example)
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile --prod

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN pnpm build

FROM node:20-alpine AS runner
WORKDIR /app
RUN addgroup -g 1001 -S nodejs && adduser -S app -u 1001
COPY --from=builder --chown=app:nodejs /app/dist ./dist
COPY --from=deps --chown=app:nodejs /app/node_modules ./node_modules
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s CMD wget -q --spider http://localhost:3000/api/health
CMD ["node", "dist/index.js"]
```

**Docker 規則**：
- ✅ Multi-stage builds (reduce image size)
- ✅ Non-root user (`USER app`)
- ✅ `.dockerignore` (exclude node_modules, .git, .env)
- ✅ Pin base image versions (`node:20.11-alpine`, not `node:latest`)
- ✅ HEALTHCHECK instruction
- ✅ Layer caching (COPY package.json first, then code)
- ❌ Never store secrets in image layers
- ❌ Never use `latest` tag in production

### Step 5: Deployment Strategies

| Strategy | Downtime | Risk | Rollback Speed | 適用場景 |
|----------|----------|------|----------------|---------|
| Rolling | Zero | Medium | Medium | Default for k8s |
| Blue-Green | Zero | Low | Instant (switch) | Critical services |
| Canary | Zero | Lowest | Fast (route back) | High-traffic services |
| Recreate | Yes | High | Slow | Dev/staging only |

```
# Blue-Green
  [Load Balancer]
       │
  ┌────▼────┐
  │  Blue   │ ← Current (v1)
  │ (active)│
  └─────────┘
  ┌─────────┐
  │  Green  │ ← New (v2), test here first
  │(standby)│
  └─────────┘
  # Switch traffic after validation

# Canary
  [Load Balancer]
       │
  ┌────▼────┐  95% traffic
  │  Stable │ ← v1
  └─────────┘
  ┌─────────┐  5% traffic → monitor → gradually increase
  │  Canary │ ← v2
  └─────────┘
```

### Step 6: Environment Management

| Environment | Branch | Purpose | Data |
|-------------|--------|---------|------|
| dev | feature/* | Development | Seed data, mock services |
| staging | develop | Pre-production testing | Production-like, anonymized |
| production | main | Live | Real data |

**規則**：
- 環境之間的 config 差異只透過 env vars
- 所有環境的 infra 用相同 IaC template（不同 params）
- Staging 必須盡量模擬 production
- Never connect dev to production database

### Step 7: Secrets Management

| Method | 適用場景 | 安全性 |
|--------|---------|--------|
| `.env` file (gitignored) | Local dev only | Low |
| GitHub Secrets | CI/CD pipeline | Medium |
| GCP Secret Manager | Production runtime | High |
| HashiCorp Vault | Multi-cloud, complex | Highest |

```yaml
# GitHub Actions — using secrets
- name: Deploy
  env:
    FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: firebase deploy --token "$FIREBASE_TOKEN"
```

**規則**：
- ❌ Never commit secrets to git (use `.gitignore`, pre-commit hooks)
- ❌ Never log secrets (mask in CI output)
- ✅ Rotate secrets regularly (90-day policy)
- ✅ Use separate secrets per environment
- ✅ Audit secret access logs

### Step 8: Monitoring & Alerting

#### Key Metrics (RED Method)

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **R**ate (requests/sec) | Baseline ± 50% | Sudden drop > 50% |
| **E**rror rate | < 1% | > 5% for 5 min |
| **D**uration (p95 latency) | < 500ms | > 2s for 5 min |

#### Health Check Endpoint

```typescript
// GET /api/health
app.get('/api/health', async (req, res) => {
  const checks = {
    status: 'ok',
    timestamp: new Date().toISOString(),
    version: process.env.APP_VERSION,
    checks: {
      database: await checkDb(),    // { status: 'ok', latency: 5 }
      redis: await checkRedis(),
      diskSpace: checkDisk(),
    }
  }
  const allOk = Object.values(checks.checks).every(c => c.status === 'ok')
  res.status(allOk ? 200 : 503).json(checks)
})
```

#### Alerting Channels

- P0 (Service down): PagerDuty / phone call
- P1 (Degraded): Slack #alerts + on-call
- P2 (Warning): Slack #monitoring
- P3 (Info): Dashboard only

### Step 9: Firebase Deployment

```bash
# Firebase deployment order matters
firebase deploy --only firestore:rules   # 1. Rules first
firebase deploy --only firestore:indexes # 2. Then indexes
firebase deploy --only functions         # 3. Then functions
firebase deploy --only hosting           # 4. Then hosting

# Preview channels for PRs
firebase hosting:channel:deploy pr-$PR_NUMBER --expires 7d
```

```yaml
# GitHub Actions — Firebase deploy
- name: Deploy to Firebase
  uses: FirebaseExtended/action-hosting-deploy@v0
  with:
    repoToken: ${{ secrets.GITHUB_TOKEN }}
    firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
    channelId: live  # or 'pr-${{ github.event.number }}' for preview
```

**Firebase 規則**：
- Security rules 必須先通過 `firebase emulators:exec` 測試
- Functions 部署前先本地測試 (`firebase emulators:start`)
- 使用 `--only` flag 精確部署，避免全量部署
- 保留最近 3 個 function versions 供 rollback

### Step 10: Rollback Procedures

```markdown
## Rollback Checklist

### Immediate (< 5 min)
1. [ ] Confirm incident severity (P0/P1)
2. [ ] Notify team in #incidents channel
3. [ ] Execute rollback:
   - Firebase: `firebase hosting:rollback`
   - Docker: `kubectl rollout undo deployment/app`
   - Git: Deploy previous tag `git checkout v1.2.3 && deploy`

### Post-Rollback
4. [ ] Verify service health (health endpoint + smoke tests)
5. [ ] Monitor error rates for 15 min
6. [ ] Create incident report

### Prevention
- [ ] Root cause analysis within 48 hours
- [ ] Add regression test for the failure
- [ ] Update runbook if new failure mode
```

---

## 產出格式

```markdown
## DevOps Architecture Decision

### CI/CD Pipeline
- Stages: [defined pipeline]
- Tool: [GitHub Actions / other]

### Deployment Strategy
- Strategy: [blue-green/canary/rolling]
- Platform: [Firebase/GCP/other]

### Environment Setup
- [env matrix with configs]

### Monitoring
- Metrics: [RED method targets]
- Alerting: [channels per severity]

### Rollback Plan
- [step-by-step rollback procedure]
```
