---
name: security-audit
description: >-
  安全性審查 — 對 codebase 執行結構化安全檢查，涵蓋 OWASP Top 10、dependency vulnerabilities、
  secrets scanning、auth flow review、input validation、CORS/CSP 設定。產出結構化安全報告含
  嚴重度分級與修復建議。適用於上線前安全檢查、定期安全審計、新功能安全評估、incident response 後復盤。
  不適用於滲透測試（需專業工具與人員）、合規性認證審計（需第三方）、純效能問題（用 `perf-audit`）。
---

# 安全性審查 (Security Audit)

## When to Use
- 上線前安全 gate check
- 定期安全審計 (monthly/quarterly)
- 新增認證/授權功能後
- 處理使用者敏感資料的功能
- Incident response 後的全面複查
- 第三方 API 整合前

## When NOT to Use
- 純效能問題（用 `perf-audit`）
- 程式碼風格/品質（用 `code-review`）
- 架構層級問題（用 `architect`）
- 需要實際滲透測試（需專業紅隊）

---

## 工作流程

### Step 1: Dependency Audit

```bash
# Node.js
npm audit --production
npx better-npm-audit audit

# Python
pip-audit
safety check

# Go
govulncheck ./...

# Rust
cargo audit

# General: Snyk (multi-language)
npx snyk test
```

分類結果：
| Severity | Action |
|----------|--------|
| 🔴 Critical/High CVE | Block release, fix immediately |
| 🟡 Medium CVE | Fix this sprint, evaluate exploitability |
| 🟢 Low CVE | Add to backlog, monitor |

### Step 2: OWASP Top 10 Checklist

逐項檢查 codebase：

| # | Category | Check |
|---|----------|-------|
| A01 | Broken Access Control | Role checks on every endpoint? Missing authorization middleware? |
| A02 | Cryptographic Failures | Plaintext passwords? Weak hashing? HTTP instead of HTTPS? |
| A03 | Injection | Raw SQL? Unsanitized template rendering? Command injection? |
| A04 | Insecure Design | Missing rate limiting? No account lockout? |
| A05 | Security Misconfiguration | Debug mode in prod? Default credentials? Stack traces exposed? |
| A06 | Vulnerable Components | Outdated dependencies? Known CVEs? |
| A07 | Auth Failures | Weak password policy? Missing MFA? Session fixation? |
| A08 | Data Integrity Failures | Missing integrity checks? Insecure deserialization? |
| A09 | Logging Failures | Missing audit logs? Sensitive data in logs? |
| A10 | SSRF | Unvalidated URLs? Internal network access? |

### Step 3: Secrets Scanning

```bash
# Use gitleaks
gitleaks detect --source=. --verbose

# Use trufflehog
trufflehog filesystem --directory=.

# Manual checks
grep -rn "API_KEY\|SECRET\|PASSWORD\|TOKEN" --include="*.{js,ts,py,go,rs}" .
```

**Common anti-patterns to catch:**
```javascript
// ❌ Hardcoded secrets
const API_KEY = "sk-1234567890abcdef";
const dbPassword = "admin123";

// ❌ .env committed to git
// Check: git log --all -- "*.env" ".env*"

// ✅ Environment variables
const API_KEY = process.env.API_KEY;
```

**Verify .gitignore includes:**
```
.env
.env.local
.env.*.local
*.pem
*.key
serviceAccountKey.json
```

### Step 4: Auth Flow Review

```
Check each item:
□ Password hashing uses bcrypt/argon2 (not MD5/SHA1)
□ JWT tokens have reasonable expiry (< 24h for access, < 7d for refresh)
□ Refresh token rotation implemented
□ Session invalidation on password change
□ CSRF protection on state-changing operations
□ OAuth state parameter validated
□ Rate limiting on login endpoint
□ Account lockout after N failed attempts
□ Password complexity requirements enforced server-side
□ No sensitive data in JWT payload
```

### Step 5: Input Validation Check

```typescript
// ❌ No validation
app.post('/api/users', (req, res) => {
  db.create(req.body); // direct insertion
});

// ✅ Validated with Zod
const CreateUserSchema = z.object({
  email: z.string().email().max(255),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150),
});

app.post('/api/users', (req, res) => {
  const data = CreateUserSchema.parse(req.body);
  db.create(data);
});
```

**Check for:**
- SQL injection (parameterized queries?)
- XSS (output encoding? CSP?)
- Path traversal (`../` in file paths?)
- Command injection (`exec()`, `eval()`, `child_process`?)
- Prototype pollution (deep merge without guard?)

### Step 6: CORS / CSP Configuration Review

```javascript
// ❌ Overly permissive CORS
app.use(cors({ origin: '*' }));

// ✅ Restrictive CORS
app.use(cors({
  origin: ['https://myapp.com', 'https://staging.myapp.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true,
}));
```

**CSP Header check:**
```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{random}';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  connect-src 'self' https://api.myapp.com;
  frame-ancestors 'none';
```

**Other security headers:**
```
□ Strict-Transport-Security (HSTS)
□ X-Content-Type-Options: nosniff
□ X-Frame-Options: DENY
□ Referrer-Policy: strict-origin-when-cross-origin
□ Permissions-Policy
```

### Step 7: 產出結構化報告

---

## 產出格式

```markdown
# Security Audit Report — {Project} ({Date})

## Executive Summary
- Total findings: X (🔴 N critical, 🟡 N medium, 🟢 N low)
- Overall risk level: HIGH / MEDIUM / LOW
- Recommendation: BLOCK RELEASE / PROCEED WITH FIXES / CLEAR

## Dependency Audit
| Package | CVE | Severity | Fix Available | Status |

## OWASP Top 10 Checklist
| Category | Status | Findings |

## Secrets Scan Results
## Auth Flow Assessment
## Input Validation Findings
## CORS/CSP Review

## Remediation Plan (prioritized)
| # | Finding | Severity | Effort | Owner | Deadline |
```

---

## 相關 Skills
- `code-review` — 程式碼品質面向的審查
- `firebase-rules-review` — Firebase 專屬安全規則
- `tech-lead` — 整合安全修復進 PR review 流程
