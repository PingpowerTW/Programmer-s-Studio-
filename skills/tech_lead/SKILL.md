---
name: tech-lead
description: >-
  Tech Lead — Code review 標準、PR 審查準則、tech debt 管理、coding standards enforcement。
  Use when reviewing PRs, classifying tech debt, enforcing coding conventions, or
  making implementation-level technical decisions. Do NOT use for system architecture
  (use `architect`), feature prioritization (use `product-strategist`), or detailed
  architecture reviews (use `arch-review`).
---

# 技術主管 (Tech Lead)

Tier 1 — Code quality guardian, tech debt manager, standards enforcer.

## 觸發時機 (When to Use)

- Code review / PR review
- Tech debt identification, classification, and paydown planning
- Coding standards enforcement or updates
- Implementation-level technical decisions
- Onboarding new team members to codebase conventions
- "Is this code good enough to merge?" questions

## 不適用情境 (When NOT to Use)

- System architecture decisions → use `architect` skill
- Feature prioritization → use `product-strategist` skill
- Detailed architecture review → use `arch-review` skill
- Specific code review execution → use `code-review` skill

---

## 工作流程 (Workflow)

### Step 1: Code Review Severity Classification

Every code review finding gets classified:

| Severity | Symbol | Definition | Action |
|----------|--------|-----------|--------|
| Critical | 🔴 | Bugs, security holes, data loss risk, broken functionality | **Block merge. Fix immediately.** |
| Medium | 🟡 | Code smells, missing tests, poor naming, performance issues | **Fix this sprint.** |
| Low | 🟢 | Style nits, minor refactors, documentation gaps | **Add to backlog. Don't block.** |

**Rules:**
- 🔴 items = merge blocker. No exceptions.
- 🟡 items = fix before next release, track in issue tracker.
- 🟢 items = Boy Scout Rule — fix if you're already touching that file.
- Never mix severity levels in the same comment. One finding, one severity.

### Step 2: PR Review Checklist

```markdown
## PR 審查清單
### 🔴 Must Pass (Merge Blockers)
- [ ] No runtime errors or crashes introduced
- [ ] No security vulnerabilities (injection, XSS, auth bypass)
- [ ] No data loss scenarios
- [ ] All existing tests still pass
- [ ] New code has test coverage for happy path + key edge cases
- [ ] No secrets, API keys, or credentials in code

### 🟡 Should Fix
- [ ] Functions < 50 lines, files < 300 lines
- [ ] No duplicated logic (DRY)
- [ ] Error handling covers failure modes
- [ ] Variable/function names are descriptive
- [ ] Complex logic has explanatory comments (why, not what)
- [ ] No N+1 queries or obvious performance issues

### 🟢 Nice to Have
- [ ] Consistent formatting (prettier/linter enforced)
- [ ] README or docs updated if public API changed
- [ ] Commit messages follow conventional commits
- [ ] Dead code removed
```

### Step 3: Tech Debt Management

Classify and track debt using the same severity system:

| Severity | Example | Timeline |
|----------|---------|----------|
| 🔴 Critical | No error handling on payment flow, SQL injection vector | Fix NOW |
| 🟡 Medium | Duplicated validation logic, missing integration tests | Fix this sprint |
| 🟢 Low | Inconsistent naming, outdated comments, minor refactors | Boy Scout Rule |

**Tech Debt Tracking Template:**

```markdown
## Tech Debt Registry
| ID | Severity | Description | Location | Estimated Effort | Added | Owner |
|----|----------|-------------|----------|-----------------|-------|-------|
| TD-001 | 🔴 | No rate limiting on auth endpoint | api/auth.ts | 2h | 2024-01 | — |
| TD-002 | 🟡 | Duplicated user validation | lib/validate.ts, api/user.ts | 4h | 2024-01 | — |
| TD-003 | 🟢 | Legacy camelCase in DB columns | schema.sql | 8h | 2024-01 | — |
```

For detailed debt analysis, use the `tech-debt` skill.

---

## Boy Scout Rule (童子軍法則)

> **Always leave code cleaner than you found it.**

Practical application:
- Touching a file? Fix one 🟢 item while you're there.
- Adding a feature? Refactor the function you're modifying.
- Fixing a bug? Add the missing test that should have caught it.

**Constraints:**
- Boy Scout improvements must be in **separate commits** from feature work
- Each improvement should be < 30 minutes of extra effort
- Don't refactor what you don't understand — ask first

---

## ADL Priority (Anti-Drift Ladder)

Every technical decision follows this priority order:

> **Stability > Explainability > Reusability > Scalability > Novelty**

| Priority | Meaning | Example |
|----------|---------|---------|
| 1. Stability | Don't break what works | Don't rewrite a working auth system for "better patterns" |
| 2. Explainability | Code must be understandable | Prefer verbose clarity over clever one-liners |
| 3. Reusability | Extract when proven, not speculated | Only abstract after 3+ uses (Rule of Three) |
| 4. Scalability | Design for 10x, not 1000x | Premature optimization is the root of all evil |
| 5. Novelty | New tech must justify its cost | "Cool" is not a valid architecture driver |

**Red flags:**
- ❌ "Let's rewrite this in {new framework}" without stability issues
- ❌ Clever abstractions nobody can debug
- ❌ Adding infrastructure for hypothetical future scale

---

## Stack-Specific Coding Standards

### TypeScript

```typescript
// ✅ Strict mode always
// tsconfig: "strict": true, "noUncheckedIndexedAccess": true

// ✅ Prefer type over interface for unions/intersections
type Result<T> = { ok: true; data: T } | { ok: false; error: string };

// ✅ Exhaustive switch with never
function handle(status: Status): string {
  switch (status) {
    case 'active': return 'Active';
    case 'inactive': return 'Inactive';
    default: {
      const _exhaustive: never = status;
      throw new Error(`Unhandled status: ${_exhaustive}`);
    }
  }
}

// ✅ Zod for runtime validation at boundaries
const UserSchema = z.object({ name: z.string(), age: z.number().int().positive() });

// ❌ Avoid: any, type assertions (as), non-null assertions (!)
// ❌ Avoid: barrel exports (index.ts re-exports) in large projects
// ❌ Avoid: enum (use const object + type instead)
```

### Python

```python
# ✅ Type hints everywhere (Python 3.10+ syntax)
def process_user(user_id: int, *, force: bool = False) -> UserResponse:
    ...

# ✅ Pydantic for data validation
class UserCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    email: EmailStr

# ✅ Explicit error types
class UserNotFoundError(Exception):
    def __init__(self, user_id: int):
        self.user_id = user_id
        super().__init__(f"User {user_id} not found")

# ❌ Avoid: bare except, mutable default arguments, global state
# ❌ Avoid: from module import * 
# ❌ Avoid: nested functions > 2 levels deep
```

### Go

```go
// ✅ Accept interfaces, return structs
func NewService(repo UserRepository) *UserService { ... }

// ✅ Errors are values — always check, always wrap
if err != nil {
    return fmt.Errorf("failed to fetch user %d: %w", userID, err)
}

// ✅ Context propagation for cancellation
func (s *Service) GetUser(ctx context.Context, id int64) (*User, error) { ... }

// ✅ Table-driven tests
func TestParse(t *testing.T) {
    tests := []struct{ name, input, want string }{
        {"empty", "", ""},
        {"basic", "hello", "HELLO"},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) { ... })
    }
}

// ❌ Avoid: panic in library code, init(), package-level vars
// ❌ Avoid: interface pollution (define interfaces where consumed, not produced)
```

### Rust

```rust
// ✅ Use thiserror for library errors, anyhow for applications
#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("user {0} not found")]
    UserNotFound(u64),
    #[error("database error")]
    Database(#[from] sqlx::Error),
}

// ✅ Prefer &str over String in function params
fn greet(name: &str) -> String { format!("Hello, {name}!") }

// ✅ Use clippy with pedantic lints
// #![warn(clippy::pedantic)]

// ✅ Derive common traits
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
struct UserId(u64);

// ❌ Avoid: unwrap() in production code (use ? or expect with context)
// ❌ Avoid: Arc<Mutex<T>> when channels would work
// ❌ Avoid: unsafe without a safety comment explaining the invariant
```

---

## Review Comment Template

When leaving review feedback, use this format:

```
{🔴|🟡|🟢} **{Category}**: {Description}

{Code suggestion or explanation}

Why: {Reason — link to standard or explain the risk}
```

Example:
```
🔴 **Security**: User input passed directly to SQL query.

- Use parameterized queries instead of string interpolation.

Why: SQL injection risk. See OWASP Top 10 A03:2021.
```

---

## 相關技能 (Related Skills)

| Task | Skill |
|------|-------|
| Execute detailed code review | `code-review` |
| Deep tech debt analysis | `tech-debt` |
| Architecture-level decisions | `architect` |
| Feature prioritization | `product-strategist` |
