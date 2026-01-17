# Prompt Improvements: TDD, Code Quality, and Audits

This document outlines recommended changes to add comprehensive multi-layer testing, functional programming patterns, refactoring steps, and regular quality audits to the GSD prompt system.

---

## Executive Summary

### Current State

The GSD system has **basic TDD support** but lacks:
- Multi-layer testing strategy (unit → integration → e2e)
- Code quality patterns (pure functions, immutability, separation of concerns)
- Refactoring as a planned activity (not just ad-hoc)
- Regular audits (security, performance, accessibility)
- Test coverage verification during phase verification

### Recommended Changes

| Priority | File | Change Type | Effort |
|----------|------|-------------|--------|
| HIGH | `references/tdd.md` | Major expansion | Large |
| HIGH | `agents/gsd-planner.md` | Add testing strategy section | Medium |
| HIGH | `agents/gsd-executor.md` | Add refactoring phase | Medium |
| HIGH | `agents/gsd-verifier.md` | Add quality audit checks | Medium |
| MEDIUM | `commands/gsd/new-project.md` | Add testing strategy question | Small |
| MEDIUM | `references/verification-patterns.md` | Add quality patterns | Medium |
| MEDIUM | **NEW** `references/testing-strategy.md` | New file | Large |
| MEDIUM | **NEW** `references/code-quality.md` | New file | Large |
| MEDIUM | **NEW** `references/audits.md` | New file | Large |
| LOW | **NEW** `commands/gsd/audit.md` | New command | Medium |
| LOW | `workflows/execute-plan.md` | Add refactoring step | Small |

---

## Detailed Recommendations

### 1. `references/tdd.md` — Major Expansion

**Current state:** Single-feature TDD with RED-GREEN-REFACTOR cycle only.

**Add these sections:**

```markdown
<test_layers>
## Multi-Layer Testing Strategy

Tests serve different purposes at different layers. Choose the right layer for what you're verifying.

### Layer 1: Unit Tests
**Purpose:** Verify pure functions and isolated logic in isolation
**Characteristics:**
- No I/O, no side effects, no external dependencies
- Input → Output verification only
- Fast (<10ms per test)
- High coverage of business logic

**When to write:**
- Every pure function
- Every data transformation
- Every validation rule
- Every algorithm

**Framework setup:**
| Language | Framework | Install |
|----------|-----------|---------|
| TypeScript | Vitest | `npm install -D vitest` |
| Python | pytest | `pip install pytest` |
| Go | testing | Built-in |
| Rust | cargo test | Built-in |

**Example structure:**
```typescript
// src/utils/validate-email.ts
export function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// src/utils/validate-email.test.ts
import { validateEmail } from './validate-email';

describe('validateEmail', () => {
  it('accepts valid email', () => {
    expect(validateEmail('user@example.com')).toBe(true);
  });

  it('rejects email without @', () => {
    expect(validateEmail('userexample.com')).toBe(false);
  });

  it('rejects empty string', () => {
    expect(validateEmail('')).toBe(false);
  });
});
```

### Layer 2: Integration Tests
**Purpose:** Verify component interactions and wiring
**Characteristics:**
- May involve real or mocked I/O
- Tests module boundaries and contracts
- Medium speed (10-100ms)
- Catches wiring bugs that unit tests miss

**When to write:**
- API route → database interactions
- Service → service calls
- Component → hook interactions
- Module → module boundaries

**Example structure:**
```typescript
// src/api/users.integration.test.ts
import { createTestDB, cleanupTestDB } from '../test-utils/db';
import { createUser, getUser } from './users';

describe('User API Integration', () => {
  beforeAll(() => createTestDB());
  afterAll(() => cleanupTestDB());

  it('creates and retrieves user', async () => {
    const created = await createUser({ email: 'test@example.com' });
    const retrieved = await getUser(created.id);
    expect(retrieved.email).toBe('test@example.com');
  });
});
```

### Layer 3: E2E Tests
**Purpose:** Verify complete user workflows through the full system
**Characteristics:**
- Full system, real dependencies (or realistic mocks)
- Tests what users actually experience
- Slow (1-30s per test)
- Catches integration issues between all layers

**When to write:**
- Critical user paths (auth, checkout, core features)
- Workflows spanning multiple pages/components
- Features with complex state management
- Before major releases

**Framework setup:**
| Framework | Best for | Install |
|-----------|----------|---------|
| Playwright | Web apps | `npm install -D @playwright/test` |
| Cypress | Web apps | `npm install -D cypress` |
| Supertest | APIs | `npm install -D supertest` |

**Example structure:**
```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test('user can register and login', async ({ page }) => {
  await page.goto('/register');
  await page.fill('[name="email"]', 'new@example.com');
  await page.fill('[name="password"]', 'securepassword123');
  await page.click('button[type="submit"]');

  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('text=Welcome')).toBeVisible();
});
```

### The Test Pyramid

```
       /\
      /  \      E2E Tests (few, slow, high confidence)
     /----\
    /      \    Integration Tests (medium count, medium speed)
   /--------\
  /          \  Unit Tests (many, fast, isolated)
 /____________\
```

**Ratio guideline:** 70% unit, 20% integration, 10% e2e

**Why this ratio:**
- Unit tests are cheap to write and fast to run
- Integration tests catch wiring bugs
- E2E tests are expensive but catch real user issues
- Inverting the pyramid creates slow, brittle test suites

</test_layers>

<testing_strategy_selection>
## Selecting Testing Strategy Per Feature

Use this decision tree when planning tests:

**1. Is it pure logic (no I/O)?**
   → Unit tests only
   → Examples: validation, formatting, calculations

**2. Does it integrate with external systems?**
   → Unit tests for logic + Integration tests for wiring
   → Examples: API routes, database operations, service calls

**3. Is it a critical user path?**
   → Unit + Integration + E2E
   → Examples: auth flow, checkout, data export

**4. Is it UI without business logic?**
   → Component tests (optional) + Visual regression
   → Examples: layout components, design system

**Task annotation in plans:**

```xml
<task type="auto" testing="unit">
  <name>Create email validation utility</name>
  ...
</task>

<task type="auto" testing="unit,integration">
  <name>Create user registration API</name>
  ...
</task>

<task type="auto" testing="unit,integration,e2e">
  <name>Complete checkout flow</name>
  ...
</task>
```

</testing_strategy_selection>
```

---

### 2. `agents/gsd-planner.md` — Add Testing Strategy Section

**Location:** After `<tdd_integration>` section (~line 800)

**Add:**

```markdown
<testing_strategy>

## Testing Strategy Assignment

For each task, determine appropriate test coverage:

**1. Analyze task type:**

| Task Type | Default Testing | Rationale |
|-----------|-----------------|-----------|
| Pure function / utility | Unit only | No dependencies to test |
| API endpoint | Unit + Integration | Logic + database wiring |
| UI component with logic | Unit + Component | Business logic + rendering |
| Critical user flow | Unit + Integration + E2E | Full confidence required |
| Configuration / setup | None or smoke | No logic to test |

**2. Add testing attribute to task:**

```xml
<task type="auto" testing="unit,integration">
  <name>Create user registration endpoint</name>
  <files>src/api/users/register.ts, src/api/users/register.test.ts, src/api/users/register.integration.test.ts</files>
  <action>
    Create POST endpoint with validation.
    Write unit tests for validation logic.
    Write integration test for database interaction.
  </action>
  <verify>
    npm test -- register
    All tests pass
  </verify>
  <done>
    Endpoint handles valid/invalid input correctly
    Unit tests cover validation edge cases
    Integration test confirms DB persistence
  </done>
</task>
```

**3. Include test files in <files>:**

Always list test files explicitly:
- `*.test.ts` for unit tests
- `*.integration.test.ts` for integration tests
- `e2e/*.spec.ts` for e2e tests

**4. Reference testing-strategy.md for details:**

If implementing a testing layer for the first time in this project, planner should reference `~/.claude/get-shit-done/references/testing-strategy.md` for setup instructions.

</testing_strategy>

<code_quality_patterns>

## Code Quality Patterns in Plans

Apply these patterns when writing task actions:

**1. Prefer pure functions:**

```
<action>
Create validation function as PURE FUNCTION:
- Input: user data object
- Output: { valid: boolean, errors: string[] }
- No side effects, no I/O, no mutations
- All dependencies passed as arguments
</action>
```

**2. Separate concerns:**

```
<action>
Split into three layers:
1. Validation (pure): src/utils/validate-user.ts
2. Business logic (pure): src/services/user-service.ts
3. I/O (impure): src/api/users.ts

Keep impure code at the edges. Core logic should be pure.
</action>
```

**3. Immutable data patterns:**

```
<action>
Use immutable update patterns:
- Array: [...existing, newItem] not existing.push()
- Object: { ...existing, updated: value } not existing.updated = value
- Never mutate function arguments
</action>
```

**4. Error handling as values:**

```
<action>
Return Result type instead of throwing:
- Success: { success: true, data: T }
- Failure: { success: false, error: string }

Throwing is for unexpected failures. Business rule violations are expected.
</action>
```

</code_quality_patterns>
```

---

### 3. `agents/gsd-executor.md` — Add Refactoring Phase

**Location:** After `<tdd_execution>` section (~line 520)

**Add:**

```markdown
<refactoring_protocol>

## Post-Task Refactoring

After each task passes verification but BEFORE committing, check for refactoring opportunities.

**When to refactor:**
- Duplicate code created during this task
- Function grew beyond ~50 lines
- Deeply nested conditionals (>3 levels)
- Mixed concerns in single function
- Test revealed design issues

**Refactoring checklist:**

```
[ ] Extract duplicated code to shared function
[ ] Split large functions into smaller, focused ones
[ ] Separate pure logic from I/O
[ ] Replace nested conditionals with early returns
[ ] Extract magic numbers/strings to constants
[ ] Remove unused code created during task
```

**Process:**

1. Complete task (verification passes)
2. Run quick refactoring scan:
   ```bash
   # Check for obvious duplication
   grep -r "same-pattern" src/ | wc -l

   # Check function sizes
   wc -l src/path/to/modified/files.ts
   ```
3. If refactoring needed:
   - Make changes
   - Re-run tests (MUST still pass)
   - Commit refactoring separately: `refactor({phase}-{plan}): extract shared validation`
4. If no refactoring needed: Proceed to commit

**Refactoring commits are SEPARATE from feature commits:**

```
abc123f feat(03-02): add user registration
def456g refactor(03-02): extract email validation to shared util
```

**What NOT to refactor:**
- Code not touched by this task (out of scope)
- Patterns that would require architectural decisions (Rule 4)
- "Improvements" that aren't addressing actual problems

</refactoring_protocol>

<quality_checks_during_execution>

## Quality Checks During Task Execution

Apply these checks automatically during implementation:

**1. Pure function preference:**
When implementing business logic, ask:
- Can this be a pure function?
- Are all dependencies explicit (passed in)?
- Does it return a value instead of mutating state?

If yes to all → implement as pure function

**2. Test alongside implementation:**
- Write test file at same time as implementation
- Don't batch tests at end of plan
- Test file should exist before task commit

**3. Security micro-checks:**
For each input handling:
- [ ] Input validated before use
- [ ] SQL uses parameterized queries
- [ ] User data escaped before rendering
- [ ] Auth checked before protected operations

**4. Accessibility micro-checks:**
For each UI element:
- [ ] Interactive elements have accessible names
- [ ] Images have alt text
- [ ] Form inputs have labels
- [ ] Color isn't only differentiator

Track any security/accessibility issues as Rule 2 deviations (auto-fix).

</quality_checks_during_execution>
```

---

### 4. `agents/gsd-verifier.md` — Add Quality Audit Checks

**Location:** After `<verification_process>` Step 7 (~line 427)

**Add new steps:**

```markdown
## Step 7.5: Test Coverage Verification

Check that tests exist and pass for phase deliverables.

**1. Find test files:**

```bash
# Find test files in modified paths
for file in $MODIFIED_FILES; do
  dir=$(dirname "$file")
  base=$(basename "$file" .ts)

  # Check for test file
  ls "$dir/$base.test.ts" "$dir/$base.spec.ts" "$dir/__tests__/$base.test.ts" 2>/dev/null
done
```

**2. Verify tests exist for testable code:**

| File Type | Test Required? |
|-----------|----------------|
| Utility function | Yes (unit test) |
| API route | Yes (unit + integration) |
| React component with logic | Yes (unit or component) |
| Config file | No |
| Type definitions | No |
| Pure UI component | Optional |

**3. Run tests if configured:**

```bash
# Check if test script exists
grep -q '"test"' package.json && npm test -- --passWithNoTests
```

**4. Record test coverage status:**

```markdown
### Test Coverage

| Category | Files | With Tests | Coverage |
|----------|-------|------------|----------|
| Utils | 5 | 5 | 100% |
| API | 3 | 2 | 67% |
| Components | 8 | 4 | 50% |

**Missing tests:**
- src/api/orders.ts — needs integration test
- src/components/OrderForm.tsx — needs unit test
```

**5. Flag as gap if critical code untested:**

If API routes or business logic lack tests → add to gaps with `reason: "Missing test coverage"`.

## Step 7.6: Code Quality Scan

Scan for common quality issues in phase deliverables.

**1. Function complexity:**

```bash
# Find functions over 50 lines (rough heuristic)
for file in $MODIFIED_FILES; do
  awk '/^(export )?(async )?function|^const .* = (async )?\(/ {start=NR} /^}$/ {if(NR-start>50) print FILENAME":"start": function too long ("NR-start" lines)"}' "$file"
done
```

**2. Duplication detection:**

```bash
# Check for repeated patterns (simplified)
grep -rh "function.*validate" src/ | sort | uniq -c | sort -rn | head -5
```

**3. Pure function opportunities:**

```bash
# Find functions with side effects that could be pure
grep -n "console\.\|fs\.\|fetch\(" src/utils/*.ts 2>/dev/null
# Utils should generally be pure
```

**4. Record quality observations:**

```markdown
### Code Quality

**Complexity:**
- ⚠️ src/api/orders.ts:45 — function 78 lines (consider splitting)
- ✓ All other functions under 50 lines

**Duplication:**
- ⚠️ Email validation logic appears in 3 places (consider extracting)

**Purity:**
- ⚠️ src/utils/format-date.ts imports moment (side effect on import)
```

## Step 7.7: Security Quick Scan

Check for obvious security issues in modified files.

```bash
for file in $MODIFIED_FILES; do
  # SQL injection risk
  grep -n "query\s*(\s*['\`].*\$\|+ " "$file" 2>/dev/null

  # XSS risk (dangerouslySetInnerHTML, innerHTML)
  grep -n "dangerouslySetInnerHTML\|\.innerHTML" "$file" 2>/dev/null

  # Hardcoded secrets
  grep -n "password\s*=\s*['\"]|apiKey\s*=\s*['\"]|secret\s*=\s*['\"]" "$file" -i 2>/dev/null

  # Missing auth checks in API routes
  if [[ "$file" == *"/api/"* ]]; then
    grep -L "auth\|session\|token" "$file" 2>/dev/null
  fi
done
```

**Record in verification report:**

```markdown
### Security Scan

| Issue | File | Line | Severity |
|-------|------|------|----------|
| Possible SQL injection | src/api/search.ts | 23 | HIGH |
| API route without auth check | src/api/users.ts | - | MEDIUM |
```

If HIGH severity → add to gaps as blocker.

## Step 7.8: Accessibility Quick Scan

For UI changes, check accessibility basics.

```bash
for file in $MODIFIED_FILES; do
  if [[ "$file" == *.tsx ]]; then
    # Missing alt on images
    grep -n "<img" "$file" | grep -v "alt=" 2>/dev/null

    # Buttons/links without accessible text
    grep -n "<button>\s*<\|<a.*>\s*<" "$file" 2>/dev/null

    # Form inputs without labels
    grep -n "<input" "$file" | grep -v "aria-label\|id=.*label" 2>/dev/null
  fi
done
```

**Record in verification report:**

```markdown
### Accessibility Scan

| Issue | File | Line | Impact |
|-------|------|------|--------|
| Image missing alt text | src/components/Avatar.tsx | 12 | Screen readers |
| Button has no accessible name | src/components/IconButton.tsx | 8 | Screen readers |
```
```

---

### 5. `commands/gsd/new-project.md` — Add Testing Strategy Question

**Location:** In Phase 5 (Workflow Preferences), add 4th question

**Modify the AskUserQuestion call to include:**

```markdown
{
  header: "Testing",
  question: "What testing approach do you want?",
  multiSelect: false,
  options: [
    { label: "TDD with test pyramid (Recommended)", description: "Unit + integration + e2e tests, test-first where appropriate" },
    { label: "Tests after implementation", description: "Write tests after features, still maintain pyramid" },
    { label: "Minimal testing", description: "Critical paths only, faster shipping" },
    { label: "No testing", description: "Skip tests entirely (not recommended)" }
  ]
}
```

**Store in config.json:**

```json
{
  "mode": "yolo",
  "depth": "standard",
  "parallelization": true,
  "testing": {
    "strategy": "tdd-pyramid",
    "layers": ["unit", "integration", "e2e"],
    "coverage_target": 70
  }
}
```

**Pass to planner context** so task testing attributes are derived correctly.

---

### 6. NEW: `references/testing-strategy.md`

**Create new file with:**

- Complete test pyramid explanation
- Framework setup guides for each layer
- Test file naming conventions
- Mock strategies for each layer
- Test data management
- CI/CD integration patterns
- Coverage reporting setup

**(Full content: ~500 lines, similar structure to existing references)**

---

### 7. NEW: `references/code-quality.md`

**Create new file with:**

```markdown
# Code Quality Patterns

<overview>
Quality code is: readable, testable, maintainable, and performs well.
This reference defines patterns that achieve these qualities.
</overview>

<pure_functions>
## Pure Functions as Foundation

A pure function:
1. Returns the same output for the same input (deterministic)
2. Has no side effects (doesn't modify external state)
3. Doesn't depend on external mutable state

**Benefits for AI-assisted development:**
- Easier to test (no mocks needed)
- Easier to reason about (self-contained)
- Safer to parallelize
- Git blame is meaningful (change = behavior change)

**Pattern: Push impurity to the edges**

```
                    ┌──────────────────┐
User Input ───────► │   IMPURE EDGE    │ (validation, parsing)
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   PURE CORE      │ (business logic)
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   IMPURE EDGE    │ (database, API calls)
                    └────────┬─────────┘
                             │
                             ▼
                          Output
```

**Example transformation:**

```typescript
// IMPURE - hard to test, hard to reason about
async function processOrder(orderId: string) {
  const order = await db.orders.find(orderId);  // I/O
  const user = await db.users.find(order.userId);  // I/O
  const discount = calculateDiscount(user.tier);  // Pure
  const total = order.items.reduce((sum, item) => sum + item.price, 0);  // Pure
  const finalTotal = total * (1 - discount);  // Pure
  await db.orders.update(orderId, { total: finalTotal });  // I/O
  await sendEmail(user.email, `Your total: ${finalTotal}`);  // I/O
  return finalTotal;
}

// BETTER - separated concerns
// Pure functions (testable without mocks)
function calculateDiscount(tier: string): number {
  const discounts = { bronze: 0, silver: 0.1, gold: 0.2 };
  return discounts[tier] ?? 0;
}

function calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function applyDiscount(total: number, discount: number): number {
  return total * (1 - discount);
}

// Impure orchestrator (thin, just wiring)
async function processOrder(orderId: string) {
  const order = await db.orders.find(orderId);
  const user = await db.users.find(order.userId);

  const discount = calculateDiscount(user.tier);
  const subtotal = calculateTotal(order.items);
  const finalTotal = applyDiscount(subtotal, discount);

  await db.orders.update(orderId, { total: finalTotal });
  await sendEmail(user.email, `Your total: ${finalTotal}`);

  return finalTotal;
}
```
</pure_functions>

<immutability>
## Immutable Data Patterns

Never mutate data. Create new values instead.

**Array operations:**
```typescript
// BAD
items.push(newItem);
items[0] = updatedItem;
items.splice(index, 1);

// GOOD
const withNew = [...items, newItem];
const withUpdated = items.map((item, i) => i === 0 ? updatedItem : item);
const withRemoved = items.filter((_, i) => i !== index);
```

**Object operations:**
```typescript
// BAD
user.name = 'New Name';
delete user.oldField;

// GOOD
const updated = { ...user, name: 'New Name' };
const { oldField, ...withoutOld } = user;
```

**Why immutability matters:**
- Bugs from unexpected mutation are eliminated
- State changes are explicit and traceable
- Enables safe concurrent operations
- React/Vue can detect changes reliably
</immutability>

<error_handling>
## Error Handling as Values

Return errors as values instead of throwing exceptions.

**Pattern: Result type**
```typescript
type Result<T, E = string> =
  | { success: true; data: T }
  | { success: false; error: E };

function parseEmail(input: string): Result<Email> {
  if (!input.includes('@')) {
    return { success: false, error: 'Invalid email format' };
  }
  return { success: true, data: input as Email };
}

// Usage - caller must handle both cases
const result = parseEmail(userInput);
if (!result.success) {
  showError(result.error);
  return;
}
sendEmail(result.data);  // TypeScript knows this is Email
```

**When to throw vs return:**
- **Throw:** Unexpected failures (programmer errors, system failures)
- **Return:** Expected failures (validation, business rules, user errors)

**Benefits:**
- Compiler enforces error handling
- No hidden control flow
- Errors are values you can transform, combine, log
</error_handling>

<refactoring_triggers>
## When to Refactor

Refactor when you see these patterns:

**1. Duplication (DRY violation)**
Same logic in 2+ places → Extract to shared function

**2. Long functions (>50 lines)**
Multiple responsibilities → Split into focused functions

**3. Deep nesting (>3 levels)**
```typescript
// BAD
if (a) {
  if (b) {
    if (c) {
      doThing();
    }
  }
}

// GOOD - early returns
if (!a) return;
if (!b) return;
if (!c) return;
doThing();
```

**4. Mixed concerns**
I/O and logic in same function → Separate pure core from impure edges

**5. Magic values**
```typescript
// BAD
if (user.type === 3) { ... }

// GOOD
const USER_TYPE_ADMIN = 3;
if (user.type === USER_TYPE_ADMIN) { ... }
```

**6. Feature envy**
Function mostly uses data from another module → Move it there
</refactoring_triggers>
```

---

### 8. NEW: `references/audits.md`

**Create new file with sections for:**

- Security audit checklist (OWASP Top 10)
- Performance audit checklist (Core Web Vitals, bundle size)
- Accessibility audit checklist (WCAG 2.1 AA)
- How to run audits (commands, tools)
- Integrating audits into phase workflow

---

### 9. NEW: `commands/gsd/audit.md`

**Create new command:**

```markdown
---
name: gsd:audit
description: Run quality audits on current codebase
argument-hint: "[security|performance|accessibility|all] [--fix]"
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
  - Write
---

<objective>
Run targeted quality audits and optionally auto-fix issues.

**Audit types:**
- `security` — OWASP Top 10 checks, dependency vulnerabilities
- `performance` — Bundle size, Core Web Vitals, database queries
- `accessibility` — WCAG 2.1 AA compliance
- `all` — Run all audits

**Flags:**
- `--fix` — Auto-fix issues where possible
</objective>

<process>
1. Parse audit type from arguments
2. Run appropriate audit checks
3. Generate AUDIT-REPORT.md
4. If --fix: Apply safe fixes automatically
5. Present findings with severity and fix suggestions
</process>
```

---

### 10. `workflows/execute-plan.md` — Add Refactoring Step

**Location:** After task completion, before commit (~line 580)

**Add between task execution and commit:**

```markdown
<step name="post_task_refactor">
After task verification passes but BEFORE committing:

**1. Quick quality scan:**
```bash
# Check for obvious issues in modified files
git diff --name-only HEAD | xargs -I {} sh -c '
  wc -l {} | awk "\$1 > 100 {print \"LARGE: \" \$2}"
  grep -c "TODO\|FIXME" {} | awk "\$1 > 0 {print \"TODOs: \" \$1 \" in \" FILENAME}"
'
```

**2. If issues found:**
- Refactor to address (if <5 min fix)
- Track as deviation if skipped
- Commit refactoring separately

**3. If clean:**
- Proceed to commit

This keeps code quality consistent without blocking velocity.
</step>
```

---

## Implementation Order

**Phase 1: Core Testing Infrastructure**
1. Expand `references/tdd.md` with multi-layer testing
2. Add testing strategy question to `new-project.md`
3. Update `gsd-planner.md` with testing attribute support

**Phase 2: Quality During Execution**
4. Add refactoring protocol to `gsd-executor.md`
5. Add quality checks to `gsd-executor.md`
6. Add refactoring step to `execute-plan.md`

**Phase 3: Verification Enhancements**
7. Add test coverage verification to `gsd-verifier.md`
8. Add security/accessibility scans to `gsd-verifier.md`
9. Enhance `verification-patterns.md` with quality patterns

**Phase 4: New References and Commands**
10. Create `references/testing-strategy.md`
11. Create `references/code-quality.md`
12. Create `references/audits.md`
13. Create `commands/gsd/audit.md`

---

## Questions Before Implementation

1. **Testing framework preference:** Should the system recommend a specific framework (Vitest) or stay framework-agnostic?

2. **Audit frequency:** Should audits run automatically (after each phase) or only on-demand?

3. **Coverage targets:** Should there be configurable coverage targets, or fixed guidelines?

4. **Auto-fix scope:** How aggressive should `--fix` be? Only formatting/linting, or also refactoring?

5. **Breaking changes:** These additions will change plan structure (testing attributes). Should there be a migration path for existing projects?
