# Testing Strategy Reference

This reference provides comprehensive guidance for multi-layer testing in GSD projects.

<overview>
Tests verify that code behaves correctly. Different test layers serve different purposes and have different trade-offs.

**The Test Pyramid:**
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

This ratio optimizes for fast feedback while catching real issues.
</overview>

<test_layers>

## Layer 1: Unit Tests

**Purpose:** Verify pure functions and isolated logic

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
- Every utility function

**Framework setup by stack:**

| Stack | Framework | Install | Config File |
|-------|-----------|---------|-------------|
| TypeScript/Node | Vitest | `npm install -D vitest` | `vitest.config.ts` |
| TypeScript/Astro | Vitest | `npm install -D vitest` | `vitest.config.ts` |
| Python | pytest | `pip install pytest` | `pytest.ini` |
| Go | testing | Built-in | None |
| Rust | cargo test | Built-in | None |
| .NET | xUnit | `dotnet add package xunit` | None |

**File naming conventions:**
- TypeScript: `*.test.ts` or `*.spec.ts`
- Python: `test_*.py` or `*_test.py`
- Go: `*_test.go`
- .NET: `*Tests.cs`

**Example (TypeScript):**

```typescript
// src/utils/validate-email.ts
export function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

// src/utils/validate-email.test.ts
import { describe, it, expect } from 'vitest';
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

  it('rejects email with spaces', () => {
    expect(validateEmail('user @example.com')).toBe(false);
  });
});
```

**Example (.NET):**

```csharp
// src/Utils/EmailValidator.cs
public static class EmailValidator
{
    public static bool IsValid(string email) =>
        !string.IsNullOrEmpty(email) &&
        email.Contains('@') &&
        email.IndexOf('@') < email.LastIndexOf('.');
}

// tests/Unit/EmailValidatorTests.cs
public class EmailValidatorTests
{
    [Fact]
    public void IsValid_WithValidEmail_ReturnsTrue()
    {
        Assert.True(EmailValidator.IsValid("user@example.com"));
    }

    [Fact]
    public void IsValid_WithoutAtSymbol_ReturnsFalse()
    {
        Assert.False(EmailValidator.IsValid("userexample.com"));
    }

    [Fact]
    public void IsValid_WithEmptyString_ReturnsFalse()
    {
        Assert.False(EmailValidator.IsValid(""));
    }
}
```

## Layer 2: Integration Tests

**Purpose:** Verify component interactions and wiring

**Characteristics:**
- May involve real or mocked I/O
- Tests module boundaries and contracts
- Medium speed (10-100ms per test)
- Catches wiring bugs that unit tests miss

**When to write:**
- API route → database interactions
- Service → service calls
- Component → hook interactions
- Module → module boundaries
- External API integrations

**Test database strategies:**

| Strategy | When to Use | Setup |
|----------|-------------|-------|
| In-memory DB | Fast tests, simple schema | SQLite, H2 |
| Docker container | Production parity | docker-compose |
| Test schema | Shared DB, isolated data | Migrations + cleanup |
| Mocked DB | When real DB is slow | Prisma mock, etc. |

**File naming conventions:**
- TypeScript: `*.integration.test.ts`
- Python: `test_*_integration.py`
- .NET: `*IntegrationTests.cs` with `[Trait("Category", "Integration")]`

**Example (TypeScript with Prisma):**

```typescript
// src/api/users.integration.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { PrismaClient } from '@prisma/client';
import { createUser, getUser, deleteUser } from './users';

const prisma = new PrismaClient();

describe('User API Integration', () => {
  beforeAll(async () => {
    await prisma.$connect();
  });

  afterAll(async () => {
    await prisma.$disconnect();
  });

  beforeEach(async () => {
    // Clean up test data
    await prisma.user.deleteMany({ where: { email: { contains: '@test.com' } } });
  });

  it('creates and retrieves user', async () => {
    const created = await createUser({
      email: 'integration@test.com',
      name: 'Test User'
    });

    expect(created.id).toBeDefined();

    const retrieved = await getUser(created.id);
    expect(retrieved?.email).toBe('integration@test.com');
    expect(retrieved?.name).toBe('Test User');
  });

  it('returns null for non-existent user', async () => {
    const result = await getUser('non-existent-id');
    expect(result).toBeNull();
  });

  it('deletes user correctly', async () => {
    const created = await createUser({ email: 'delete@test.com', name: 'Delete Me' });
    await deleteUser(created.id);
    const retrieved = await getUser(created.id);
    expect(retrieved).toBeNull();
  });
});
```

**Example (.NET with test database):**

```csharp
// tests/Integration/UserRepositoryTests.cs
[Trait("Category", "Integration")]
public class UserRepositoryTests : IClassFixture<TestDatabaseFixture>
{
    private readonly TestDatabaseFixture _fixture;

    public UserRepositoryTests(TestDatabaseFixture fixture)
    {
        _fixture = fixture;
    }

    [Fact]
    public async Task CreateUser_PersistsToDatabase()
    {
        await using var context = _fixture.CreateContext();
        var repository = new UserRepository(context);

        var user = await repository.CreateAsync(new User
        {
            Email = "test@example.com",
            Name = "Test User"
        });

        var retrieved = await repository.GetByIdAsync(user.Id);
        Assert.Equal("test@example.com", retrieved?.Email);
    }
}
```

## Layer 3: E2E Tests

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
- Smoke tests for deployment verification

**Framework selection:**

| Framework | Best For | Install |
|-----------|----------|---------|
| Playwright | Web apps (recommended) | `npm install -D @playwright/test` |
| Cypress | Web apps | `npm install -D cypress` |
| Supertest | API-only | `npm install -D supertest` |
| Playwright .NET | .NET web apps | `dotnet add package Microsoft.Playwright` |

**File location:** `tests/e2e/` or `e2e/`

**Example (Playwright - TypeScript):**

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication Flow', () => {
  test('user can register and login', async ({ page }) => {
    // Register
    await page.goto('/register');
    await page.fill('[name="email"]', 'newuser@example.com');
    await page.fill('[name="password"]', 'SecurePassword123!');
    await page.fill('[name="confirmPassword"]', 'SecurePassword123!');
    await page.click('button[type="submit"]');

    // Should redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('text=Welcome')).toBeVisible();

    // Logout
    await page.click('[data-testid="logout-button"]');
    await expect(page).toHaveURL('/');

    // Login with created account
    await page.goto('/login');
    await page.fill('[name="email"]', 'newuser@example.com');
    await page.fill('[name="password"]', 'SecurePassword123!');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
  });

  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/login');
    await page.fill('[name="email"]', 'wrong@example.com');
    await page.fill('[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');

    await expect(page.locator('[data-testid="error-message"]')).toContainText('Invalid');
    await expect(page).toHaveURL('/login');
  });
});
```

**Example (Playwright - .NET):**

```csharp
// tests/E2E/AuthenticationTests.cs
[Trait("Category", "E2E")]
public class AuthenticationTests : PlaywrightTestBase
{
    [Fact]
    public async Task UserCanRegisterAndLogin()
    {
        await Page.GotoAsync("/register");
        await Page.FillAsync("[name='email']", "newuser@example.com");
        await Page.FillAsync("[name='password']", "SecurePassword123!");
        await Page.ClickAsync("button[type='submit']");

        await Expect(Page).ToHaveURLAsync("/dashboard");
        await Expect(Page.Locator("text=Welcome")).ToBeVisibleAsync();
    }
}
```

</test_layers>

<testing_strategy_selection>

## Selecting Testing Strategy Per Feature

Use this decision tree when planning tests:

**1. Is it pure logic (no I/O)?**
→ Unit tests only
→ Examples: validation, formatting, calculations, data transformations

**2. Does it integrate with external systems?**
→ Unit tests for logic + Integration tests for wiring
→ Examples: API routes, database operations, service calls

**3. Is it a critical user path?**
→ Unit + Integration + E2E
→ Examples: auth flow, checkout, payment, data export

**4. Is it UI without business logic?**
→ Component tests (optional) + Visual regression (if important)
→ Examples: layout components, design system elements

**Testing attribute mapping:**

| Feature Type | Testing Attribute | Rationale |
|--------------|-------------------|-----------|
| Utility function | `testing="unit"` | Pure logic, no dependencies |
| API endpoint | `testing="unit,integration"` | Logic + database wiring |
| Auth flow | `testing="unit,integration,e2e"` | Critical path, full confidence |
| UI component | `testing="unit"` or none | Depends on logic complexity |
| Config/setup | none | No logic to test |

**Task annotation in plans:**

```xml
<task type="auto" testing="unit">
  <name>Create email validation utility</name>
  <files>src/utils/validate-email.ts, src/utils/validate-email.test.ts</files>
  ...
</task>

<task type="auto" testing="unit,integration">
  <name>Create user registration API</name>
  <files>
    src/api/users/register.ts
    src/api/users/register.test.ts
    src/api/users/register.integration.test.ts
  </files>
  ...
</task>

<task type="auto" testing="unit,integration,e2e">
  <name>Complete checkout flow</name>
  <files>
    src/features/checkout/...
    e2e/checkout.spec.ts
  </files>
  ...
</task>
```

</testing_strategy_selection>

<tdd_workflow>

## TDD Workflow (When strategy = "tdd-pyramid")

For TDD projects, tests are written BEFORE implementation.

**RED-GREEN-REFACTOR cycle:**

```
1. RED: Write failing test
   ↓
2. GREEN: Write minimal code to pass
   ↓
3. REFACTOR: Clean up (tests still pass)
   ↓
   Loop back to RED for next behavior
```

**TDD task execution:**

1. **Check test infrastructure** (first TDD task only)
   - Install test framework if needed
   - Create config file
   - Verify empty test suite runs

2. **RED phase:**
   - Read `<behavior>` from task
   - Write test that describes expected behavior
   - Run tests — MUST fail
   - Commit: `test({phase}-{plan}): add failing test for [feature]`

3. **GREEN phase:**
   - Write minimal code to make test pass
   - Run tests — MUST pass
   - Commit: `feat({phase}-{plan}): implement [feature]`

4. **REFACTOR phase:**
   - Clean up if needed
   - Run tests — MUST still pass
   - Commit only if changes: `refactor({phase}-{plan}): clean up [feature]`

**TDD vs Tests-After comparison:**

| Aspect | TDD | Tests-After |
|--------|-----|-------------|
| Test timing | Before implementation | After implementation |
| Commits per feature | 2-3 (test/feat/refactor) | 1 (feat with tests) |
| Design influence | Tests drive design | Implementation drives tests |
| Coverage confidence | High (can't write untested code) | Medium (may miss cases) |
| Speed | Slower initially | Faster initially |

</tdd_workflow>

<test_data_management>

## Test Data Management

**Principles:**
1. Tests should be isolated (no shared mutable state)
2. Test data should be deterministic
3. Cleanup should be automatic

**Strategies:**

**Factory functions:**
```typescript
// test-utils/factories.ts
export function createTestUser(overrides?: Partial<User>): User {
  return {
    id: `test-${Date.now()}`,
    email: `test-${Date.now()}@example.com`,
    name: 'Test User',
    createdAt: new Date(),
    ...overrides,
  };
}
```

**Fixtures:**
```typescript
// test-utils/fixtures.ts
export const validUserData = {
  email: 'valid@example.com',
  password: 'ValidPassword123!',
  name: 'Valid User',
};

export const invalidEmails = [
  '',
  'noatsign',
  '@nodomain',
  'spaces in@email.com',
];
```

**Database seeding:**
```typescript
// test-utils/seed.ts
export async function seedTestDatabase(prisma: PrismaClient) {
  await prisma.user.createMany({
    data: [
      { email: 'admin@test.com', role: 'ADMIN' },
      { email: 'user@test.com', role: 'USER' },
    ],
  });
}

export async function cleanTestDatabase(prisma: PrismaClient) {
  await prisma.user.deleteMany({
    where: { email: { contains: '@test.com' } },
  });
}
```

</test_data_management>

<ci_integration>

## CI/CD Integration

**Run tests in CI:**

```yaml
# GitHub Actions example
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm test -- --coverage

      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}

      - name: Upload coverage
        uses: codecov/codecov-action@v4
```

**E2E tests in CI:**

```yaml
  e2e:
    runs-on: ubuntu-latest
    needs: test  # Run after unit/integration pass
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Build app
        run: npm run build

      - name: Run E2E tests
        run: npx playwright test

      - name: Upload report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
```

**Coverage targets:**

| Strategy | Unit | Integration | E2E | Overall |
|----------|------|-------------|-----|---------|
| TDD pyramid | 80% | 60% | N/A | 70% |
| Tests after | 70% | 50% | N/A | 60% |
| Minimal | N/A | N/A | Critical paths | N/A |

</ci_integration>

<profile_integration>

## Integration with Tech Stack Profiles

When a profile is configured (`.planning/PROFILE.md`), use profile test commands:

**Profile provides:**
- `testing.unit.command` — e.g., `npm test` or `dotnet test --filter Category!=Integration`
- `testing.integration.command` — e.g., `npm run test:integration`
- `testing.e2e.command` — e.g., `npx playwright test`

**Testing strategy provides:**
- Which layers to run (`layers: ["unit", "integration", "e2e"]`)
- When to write tests (TDD vs tests-after)
- Coverage targets

**Combined workflow:**

1. Planner reads config.json `testing.strategy`
2. Planner reads PROFILE.md `testing.*` commands
3. Planner adds `testing="..."` attribute to tasks
4. Executor writes tests according to strategy timing
5. Executor runs tests using profile commands
6. Verifier checks coverage using profile test commands

</profile_integration>
