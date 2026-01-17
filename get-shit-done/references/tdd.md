<overview>
TDD is about design quality, not coverage metrics. The red-green-refactor cycle forces you to think about behavior before implementation, producing cleaner interfaces and more testable code.

**Principle:** If you can describe the behavior as `expect(fn(input)).toBe(output)` before writing `fn`, TDD improves the result.

**Key insight:** TDD work is fundamentally heavier than standard tasks—it requires 2-3 execution cycles (RED → GREEN → REFACTOR), each with file reads, test runs, and potential debugging. TDD features get dedicated plans to ensure full context is available throughout the cycle.
</overview>

<when_to_use_tdd>
## When TDD Improves Quality

**TDD candidates (create a TDD plan):**
- Business logic with defined inputs/outputs
- API endpoints with request/response contracts
- Data transformations, parsing, formatting
- Validation rules and constraints
- Algorithms with testable behavior
- State machines and workflows
- Utility functions with clear specifications

**Skip TDD (use standard plan with `type="auto"` tasks):**
- UI layout, styling, visual components
- Configuration changes
- Glue code connecting existing components
- One-off scripts and migrations
- Simple CRUD with no business logic
- Exploratory prototyping

**Heuristic:** Can you write `expect(fn(input)).toBe(output)` before writing `fn`?
→ Yes: Create a TDD plan
→ No: Use standard plan, add tests after if needed
</when_to_use_tdd>

<tdd_plan_structure>
## TDD Plan Structure

Each TDD plan implements **one feature** through the full RED-GREEN-REFACTOR cycle.

```markdown
---
phase: XX-name
plan: NN
type: tdd
---

<objective>
[What feature and why]
Purpose: [Design benefit of TDD for this feature]
Output: [Working, tested feature]
</objective>

<context>
@.planning/PROJECT.md
@.planning/ROADMAP.md
@relevant/source/files.ts
</context>

<feature>
  <name>[Feature name]</name>
  <files>[source file, test file]</files>
  <behavior>
    [Expected behavior in testable terms]
    Cases: input → expected output
  </behavior>
  <implementation>[How to implement once tests pass]</implementation>
</feature>

<verification>
[Test command that proves feature works]
</verification>

<success_criteria>
- Failing test written and committed
- Implementation passes test
- Refactor complete (if needed)
- All 2-3 commits present
</success_criteria>

<output>
After completion, create SUMMARY.md with:
- RED: What test was written, why it failed
- GREEN: What implementation made it pass
- REFACTOR: What cleanup was done (if any)
- Commits: List of commits produced
</output>
```

**One feature per TDD plan.** If features are trivial enough to batch, they're trivial enough to skip TDD—use a standard plan and add tests after.
</tdd_plan_structure>

<execution_flow>
## Red-Green-Refactor Cycle

**RED - Write failing test:**
1. Create test file following project conventions
2. Write test describing expected behavior (from `<behavior>` element)
3. Run test - it MUST fail
4. If test passes: feature exists or test is wrong. Investigate.
5. Commit: `test({phase}-{plan}): add failing test for [feature]`

**GREEN - Implement to pass:**
1. Write minimal code to make test pass
2. No cleverness, no optimization - just make it work
3. Run test - it MUST pass
4. Commit: `feat({phase}-{plan}): implement [feature]`

**REFACTOR (if needed):**
1. Clean up implementation if obvious improvements exist
2. Run tests - MUST still pass
3. **Run full profile analysis** (format, lint, type check) — this is when quality checks run
4. Only commit if changes made: `refactor({phase}-{plan}): clean up [feature]`

**Result:** Each TDD plan produces 2-3 atomic commits.
</execution_flow>

<profile_analysis_timing>
## Profile Analysis and TDD

**Important:** TDD's RED phase intentionally creates code that won't pass type checking or linting. This is expected behavior, not a bug.

### Why Analysis Fails During RED/GREEN

In RED phase, tests reference code that doesn't exist:

```typescript
import { validateEmail } from './validation';  // ❌ Module not found
expect(validateEmail('test@example.com')).toBe(true);  // ❌ Cannot find name
```

This will cause:
- Type checker: `Cannot find module './validation'`
- Linter: `'validateEmail' is not defined`

### TDD Analysis Protocol

| Phase | Run Tests | Run Formatter | Run Linter | Run Type Check |
|-------|-----------|---------------|------------|----------------|
| RED | Yes (must fail) | Test file only | Skip | Skip |
| GREEN | Yes (must pass) | Impl file only | Skip | Skip |
| REFACTOR | Yes (must pass) | All files | All files | Full project |

### Key Points

1. **RED/GREEN commits may have lint/type errors** — This is intentional
2. **Full analysis runs in REFACTOR** — Code quality enforced on final result
3. **CI will catch issues** — If you skip REFACTOR, CI analysis will fail
4. **Formatter can run on individual files** — Syntax should still be valid

See `~/.claude/get-shit-done/references/profile-analysis.md` for full details on the TDD analysis protocol.
</profile_analysis_timing>

<test_quality>
## Good Tests vs Bad Tests

**Test behavior, not implementation:**
- Good: "returns formatted date string"
- Bad: "calls formatDate helper with correct params"
- Tests should survive refactors

**One concept per test:**
- Good: Separate tests for valid input, empty input, malformed input
- Bad: Single test checking all edge cases with multiple assertions

**Descriptive names:**
- Good: "should reject empty email", "returns null for invalid ID"
- Bad: "test1", "handles error", "works correctly"

**No implementation details:**
- Good: Test public API, observable behavior
- Bad: Mock internals, test private methods, assert on internal state
</test_quality>

<framework_setup>
## Test Framework Setup (If None Exists)

When executing a TDD plan but no test framework is configured, set it up as part of the RED phase:

**1. Detect project type:**
```bash
# JavaScript/TypeScript
if [ -f package.json ]; then echo "node"; fi

# Python
if [ -f requirements.txt ] || [ -f pyproject.toml ]; then echo "python"; fi

# Go
if [ -f go.mod ]; then echo "go"; fi

# Rust
if [ -f Cargo.toml ]; then echo "rust"; fi
```

**2. Install minimal framework:**
| Project | Framework | Install |
|---------|-----------|---------|
| Node.js | Jest | `npm install -D jest @types/jest ts-jest` |
| Node.js (Vite) | Vitest | `npm install -D vitest` |
| Python | pytest | `pip install pytest` |
| Go | testing | Built-in |
| Rust | cargo test | Built-in |

**3. Create config if needed:**
- Jest: `jest.config.js` with ts-jest preset
- Vitest: `vitest.config.ts` with test globals
- pytest: `pytest.ini` or `pyproject.toml` section

**4. Verify setup:**
```bash
# Run empty test suite - should pass with 0 tests
npm test  # Node
pytest    # Python
go test ./...  # Go
cargo test    # Rust
```

**5. Create first test file:**
Follow project conventions for test location:
- `*.test.ts` / `*.spec.ts` next to source
- `__tests__/` directory
- `tests/` directory at root

Framework setup is a one-time cost included in the first TDD plan's RED phase.
</framework_setup>

<error_handling>
## Error Handling

**Test doesn't fail in RED phase:**
- Feature may already exist - investigate
- Test may be wrong (not testing what you think)
- Fix before proceeding

**Test doesn't pass in GREEN phase:**
- Debug implementation
- Don't skip to refactor
- Keep iterating until green

**Tests fail in REFACTOR phase:**
- Undo refactor
- Commit was premature
- Refactor in smaller steps

**Unrelated tests break:**
- Stop and investigate
- May indicate coupling issue
- Fix before proceeding
</error_handling>

<commit_pattern>
## Commit Pattern for TDD Plans

TDD plans produce 2-3 atomic commits (one per phase):

```
test(08-02): add failing test for email validation

- Tests valid email formats accepted
- Tests invalid formats rejected
- Tests empty input handling

feat(08-02): implement email validation

- Regex pattern matches RFC 5322
- Returns boolean for validity
- Handles edge cases (empty, null)

refactor(08-02): extract regex to constant (optional)

- Moved pattern to EMAIL_REGEX constant
- No behavior changes
- Tests still pass
```

**Comparison with standard plans:**
- Standard plans: 1 commit per task, 2-4 commits per plan
- TDD plans: 2-3 commits for single feature

Both follow same format: `{type}({phase}-{plan}): {description}`

**Benefits:**
- Each commit independently revertable
- Git bisect works at commit level
- Clear history showing TDD discipline
- Consistent with overall commit strategy
</commit_pattern>

<context_budget>
## Context Budget

TDD plans target **~40% context usage** (lower than standard plans' ~50%).

Why lower:
- RED phase: write test, run test, potentially debug why it didn't fail
- GREEN phase: implement, run test, potentially iterate on failures
- REFACTOR phase: modify code, run tests, verify no regressions

Each phase involves reading files, running commands, analyzing output. The back-and-forth is inherently heavier than linear task execution.

Single feature focus ensures full quality throughout the cycle.
</context_budget>

<multi_layer_testing>
## Multi-Layer Testing (Test Pyramid)

TDD focuses on unit tests, but production systems need multiple test layers. The test pyramid provides the right balance:

```
        /\
       /  \     E2E (10%)
      /----\    - Critical user flows
     /      \   - Slow but high confidence
    /--------\
   /          \ Integration (20%)
  /            \- API contracts, DB queries
 /--------------\- Medium speed, catches wiring bugs
/                \
/==================\ Unit (70%)
                    - Fast, isolated, TDD domain
                    - Business logic, pure functions
```

### Layer Definitions

**Unit Tests (70%):**
- Test single functions/classes in isolation
- Mock external dependencies
- Fast: <10ms per test
- TDD sweet spot: all RED-GREEN-REFACTOR cycles

**Integration Tests (20%):**
- Test component interactions (API + DB, service + cache)
- Use real dependencies or test doubles
- Medium speed: 100ms-1s per test
- Focus: data layer, external API contracts

**E2E Tests (10%):**
- Test complete user flows through the UI
- Real browser, real backend
- Slow: 5-30s per test
- Focus: critical paths only (login, checkout, core features)

### When to Use Each Layer

| Scenario | Layer | Reason |
|----------|-------|--------|
| Business logic, calculations | Unit | Fast feedback, easy to maintain |
| API endpoint behavior | Unit + Integration | Logic unit-tested, wiring integration-tested |
| Database queries | Integration | Need real DB behavior |
| Auth flow | Integration + E2E | Wiring + user-visible behavior |
| Checkout flow | E2E | Critical path, many components |
| UI components | E2E (sparingly) | Visual verification |
| Form validation | Unit | Pure logic, no dependencies |
</multi_layer_testing>

<integration_testing>
## Integration Testing

Integration tests verify components work together correctly.

### What to Test

**Database integration:**
```typescript
// Test actual DB queries, not mocked
describe('UserRepository', () => {
  beforeEach(async () => {
    await db.migrate.latest();
    await db.seed.run();
  });

  it('finds user by email (case-insensitive)', async () => {
    const user = await userRepo.findByEmail('TEST@example.com');
    expect(user?.email).toBe('test@example.com');
  });
});
```

**API contracts:**
```typescript
describe('POST /api/users', () => {
  it('creates user and returns 201', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ email: 'new@example.com', password: 'secure123' });

    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('id');
  });
});
```

**Service interactions:**
```typescript
describe('PaymentService', () => {
  it('charges card and creates order', async () => {
    // Uses test Stripe account
    const result = await paymentService.processPayment({
      amount: 1000,
      cardToken: 'tok_visa',
    });

    expect(result.order.status).toBe('paid');
    expect(result.chargeId).toMatch(/^ch_/);
  });
});
```

### Test Data Management

**Per-test isolation:**
```typescript
beforeEach(async () => {
  await db.transaction(async (trx) => {
    await trx.truncate('users');
    await trx.insert('users').values(testUsers);
  });
});
```

**Factory pattern:**
```typescript
const createTestUser = (overrides = {}) => ({
  email: `user-${randomId()}@test.com`,
  password: 'test123',
  ...overrides,
});
```

### Running Integration Tests

```bash
# Separate from unit tests
npm run test:integration
# or
npm test -- --testPathPattern=integration

# With test database
DATABASE_URL=postgres://localhost/app_test npm run test:integration
```
</integration_testing>

<e2e_testing>
## E2E Testing with Playwright

E2E tests verify critical user flows work end-to-end.

### Setup

```typescript
// playwright.config.ts
export default defineConfig({
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
});
```

### Test Critical Paths Only

**Good E2E candidates:**
- User registration and login flow
- Checkout and payment flow
- Core feature happy path
- Admin critical operations

**Skip for E2E:**
- Form validation (unit test)
- Error messages (unit test)
- API edge cases (integration test)
- Visual styling (visual regression tools)

### Writing E2E Tests

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test('user can register and login', async ({ page }) => {
    // Registration
    await page.goto('/register');
    await page.fill('[name=email]', 'new@example.com');
    await page.fill('[name=password]', 'secure123');
    await page.click('button[type=submit]');

    // Verify redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('h1')).toContainText('Welcome');

    // Logout and login
    await page.click('[data-testid=logout]');
    await page.goto('/login');
    await page.fill('[name=email]', 'new@example.com');
    await page.fill('[name=password]', 'secure123');
    await page.click('button[type=submit]');

    await expect(page).toHaveURL('/dashboard');
  });
});
```

### Page Object Pattern

```typescript
// e2e/pages/LoginPage.ts
export class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.page.fill('[name=email]', email);
    await this.page.fill('[name=password]', password);
    await this.page.click('button[type=submit]');
  }
}

// Usage
test('user can login', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password');
  await expect(page).toHaveURL('/dashboard');
});
```

### Running E2E Tests

```bash
# Run all E2E tests
npx playwright test

# Run specific test file
npx playwright test e2e/auth.spec.ts

# Run in headed mode (debugging)
npx playwright test --headed

# View test report
npx playwright show-report
```
</e2e_testing>

<testing_strategies>
## Testing Strategies

Different projects need different testing approaches. Select during project setup:

### TDD Pyramid (Recommended for APIs, business logic)

- Unit tests written first (RED-GREEN-REFACTOR)
- Integration tests for data layer
- E2E for critical flows
- Target: 70% coverage

**Best for:**
- Backend APIs
- Business logic heavy applications
- Projects with clear input/output contracts

### Tests After (For UI-heavy, exploratory work)

- Implement feature first
- Add tests after feature is stable
- Focus on integration and E2E
- Target: 50% coverage

**Best for:**
- UI-heavy applications
- Rapid prototyping
- When requirements are unclear

### Minimal (For MVPs, internal tools)

- Test critical paths only
- Integration tests for core features
- E2E for happy path
- Target: 30% coverage

**Best for:**
- MVPs and prototypes
- Internal tools
- Time-constrained projects

### None (For experiments, throwaway code)

- No automated tests
- Manual verification only
- Document why skipped

**Best for:**
- Proof of concepts
- One-off scripts
- Experiments that may be discarded

### Choosing a Strategy

```
Is the code production-bound with real users?
├── Yes → Is it business logic heavy?
│   ├── Yes → TDD Pyramid
│   └── No → Tests After
└── No → Is it an MVP with potential?
    ├── Yes → Minimal
    └── No → None
```
</testing_strategies>

<tdd_with_pyramid>
## TDD Within the Test Pyramid

TDD primarily applies to the unit test layer. Here's how TDD integrates with the full pyramid:

### TDD for Units (70%)

Use full RED-GREEN-REFACTOR for:
- Business logic
- Pure functions
- Data transformations
- Validation rules

```
[RED] Write failing test → [GREEN] Implement → [REFACTOR] Clean up
```

### Test-After for Integration (20%)

Integration tests often need working implementation first:
1. Implement the integration point
2. Write integration tests for the contract
3. Verify with real dependencies

```
[IMPLEMENT] → [TEST] → [VERIFY]
```

### Test-After for E2E (10%)

E2E tests require complete features:
1. Implement full user flow
2. Write E2E test covering the flow
3. Run against real browser

```
[FEATURE COMPLETE] → [E2E TEST] → [VERIFY IN BROWSER]
```

### Example: User Registration Feature

**Unit (TDD):**
```
RED: Test email validation logic
GREEN: Implement validation
REFACTOR: Extract regex

RED: Test password hashing
GREEN: Implement with bcrypt
REFACTOR: None needed
```

**Integration (Test-After):**
```
IMPLEMENT: UserRepository.create()
TEST: Verify user persisted to DB
VERIFY: Check with real test DB
```

**E2E (Test-After):**
```
FEATURE COMPLETE: Registration form, API, DB all working
E2E TEST: Full registration flow in browser
VERIFY: User can register and see dashboard
```
</tdd_with_pyramid>

<ci_integration>
## CI Integration

Configure CI to run all test layers efficiently:

### GitHub Actions Example

```yaml
name: Tests
on: [push, pull_request]

jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm test

  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:test@localhost:5432/test

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run build
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

### Test Execution Order

1. **Unit tests first** - Fast feedback (<1 min)
2. **Integration tests** - Medium feedback (~5 min)
3. **E2E tests** - Slow but thorough (~10 min)

### Coverage Targets by Layer

| Layer | Target | Reasoning |
|-------|--------|-----------|
| Unit | 80%+ | Business logic should be well-tested |
| Integration | 60%+ | Critical paths covered |
| E2E | N/A | Count flows, not lines |
</ci_integration>
