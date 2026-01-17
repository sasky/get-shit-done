# Profile Analysis Integration

This reference documents how tech stack profiles integrate static analysis into the GSD execution workflow.

## Overview

When a project has a `.planning/PROFILE.md` file (copied from a profile during `/gsd:new-project`), the analysis configuration is automatically applied during execution.

## Profile Structure

Profiles define analysis tools in their YAML frontmatter:

```yaml
analysis:
  formatter:
    tool: prettier                           # Tool name
    command: "npx prettier --write"          # Auto-fix command
    verify_command: "npx prettier --check"   # Verification command
    run_after: task                          # When to run: task | plan | file_change
    auto_fix: true                           # Automatically fix issues

  linter:
    tool: eslint
    command: "npx eslint --max-warnings 0"   # Check command
    fix_command: "npx eslint --fix"          # Auto-fix command
    run_after: task
    auto_fix: true
    block_on_failure: true                   # Block commit if fails

  type_checker:
    tool: typescript
    command: "npx tsc --noEmit"
    run_after: task
    block_on_failure: true
```

## When Analysis Runs

### `run_after: task`

Analysis runs after each task completes, before commit:

```
Task execution
  ↓
Task verification
  ↓
Profile analysis (formatter → linter → type_checker)
  ↓
Stage auto-fixed files
  ↓
Commit
```

### `run_after: plan`

Analysis runs once after all tasks in a plan complete:

```
Task 1 → commit
Task 2 → commit
Task 3 → commit
  ↓
Profile analysis (all plan files)
  ↓
Stage auto-fixed files
  ↓
Analysis commit (if changes)
```

### `run_after: file_change`

Analysis runs immediately after any file modification. Rarely used — high overhead.

## Execution Protocol

### 1. Load Profile Configuration

Read `.planning/PROFILE.md` frontmatter:

```bash
# Extract YAML frontmatter
sed -n '/^---$/,/^---$/p' .planning/PROFILE.md | sed '1d;$d'
```

Parse analysis section to determine:
- Which tools are configured
- Commands for each tool
- Run timing (task/plan/file_change)
- Auto-fix settings
- Block-on-failure settings

### 2. Identify Files for Analysis

After task completion, identify files created/modified:

```bash
# Files modified in working directory
git diff --name-only HEAD

# Newly created (untracked) files
git ls-files --others --exclude-standard
```

Filter to relevant file types based on profile stack:
- `.NET profile`: `*.cs`, `*.csproj`
- `TypeScript/Astro profile`: `*.ts`, `*.tsx`, `*.astro`, `*.js`

### 3. Run Analysis Tools (In Order)

Execute tools in this sequence:

#### a) Formatter (if configured)

```bash
# Auto-fix if enabled
if [[ "$FORMATTER_AUTO_FIX" == "true" ]]; then
  ${FORMATTER_COMMAND} ${TASK_FILES}
fi

# Verify formatting
${FORMATTER_VERIFY_COMMAND} ${TASK_FILES}
```

**If verify fails:**
- If `auto_fix: true` → files were modified, stage them
- If `auto_fix: false` → warn but don't block

#### b) Linter (if configured)

```bash
# Run lint check
${LINTER_COMMAND} ${TASK_FILES}
LINT_EXIT=$?

# If fails and auto_fix enabled
if [[ $LINT_EXIT -ne 0 && "$LINTER_AUTO_FIX" == "true" ]]; then
  ${LINTER_FIX_COMMAND} ${TASK_FILES}
  # Re-check
  ${LINTER_COMMAND} ${TASK_FILES}
  LINT_EXIT=$?
fi

# Handle failure
if [[ $LINT_EXIT -ne 0 && "$LINTER_BLOCK_ON_FAILURE" == "true" ]]; then
  echo "Lint errors must be fixed before commit"
  # Apply deviation rule 3 - auto-fix blocking issues
fi
```

#### c) Type Checker (if configured)

```bash
${TYPE_CHECKER_COMMAND}
TYPE_EXIT=$?

if [[ $TYPE_EXIT -ne 0 ]]; then
  echo "Type errors must be fixed before commit"
  # Type errors are bugs - apply deviation rule 1
fi
```

### 4. Stage Auto-fixed Files

After analysis, stage any files that were auto-fixed:

```bash
# Check what changed
git diff --name-only

# Stage auto-fixed files
git add ${AUTO_FIXED_FILES}
```

### 5. Continue to Commit

Proceed with normal task commit protocol. Auto-fixed files are included in the task commit.

## Handling Failures

### Formatter Failures

Formatters rarely "fail" — they just modify files. If verify fails after auto-fix, it's usually a configuration issue:

```
⚠️ Formatter verification failed after auto-fix

Files still not formatted:
- src/components/Button.tsx
- src/lib/utils.ts

Possible causes:
1. Prettier can't parse the file (syntax error)
2. File is excluded in config
3. Plugin missing for file type

Action: Check file syntax and formatter config
```

### Linter Failures

When lint fails and can't be auto-fixed:

```
❌ Lint errors found (cannot auto-fix)

src/lib/api.ts:
  12:5  error  'any' is not allowed  @typescript-eslint/no-explicit-any
  24:10 error  Missing return type   @typescript-eslint/explicit-function-return-type

These errors require manual fixes.
Applying deviation rule 3 (auto-fix blocking issues).
```

The executor should fix these as part of the task (deviation rule 3).

### Type Checker Failures

Type errors are treated as bugs (deviation rule 1):

```
❌ Type errors found

src/components/Form.tsx:45:3 - error TS2339:
  Property 'submit' does not exist on type 'FormData'.

Type errors must be fixed before commit.
Applying deviation rule 1 (auto-fix bugs).
```

The executor must fix type errors inline.

## Profile-Specific Commands

### .NET Profile

```yaml
formatter:
  command: "dotnet format --include"
  verify_command: "dotnet format --verify-no-changes --include"

linter:
  command: "dotnet build -warnaserror"
```

**Execution example:**

```bash
# Format task files
dotnet format --include src/Api/Controllers/UserController.cs

# Verify format
dotnet format --verify-no-changes --include src/Api/Controllers/UserController.cs

# Lint (build with warnings as errors)
dotnet build -warnaserror
```

### TypeScript/Astro Profile

```yaml
formatter:
  command: "npx prettier --write"
  verify_command: "npx prettier --check"

linter:
  command: "npx eslint --max-warnings 0"
  fix_command: "npx eslint --fix"

type_checker:
  command: "npx tsc --noEmit"
```

**Execution example:**

```bash
# Format task files
npx prettier --write src/components/Button.tsx src/lib/utils.ts

# Verify format
npx prettier --check src/components/Button.tsx src/lib/utils.ts

# Lint with auto-fix
npx eslint --fix src/components/Button.tsx src/lib/utils.ts

# Re-check lint
npx eslint --max-warnings 0 src/components/Button.tsx src/lib/utils.ts

# Type check (full project)
npx tsc --noEmit
```

## Integration Points

### Planner (gsd-planner.md)

When creating plans, planner adds profile analysis to task `<verify>` blocks:

```xml
<task type="auto">
  <name>Create user registration endpoint</name>
  <files>src/api/auth/register.ts</files>
  <action>...</action>
  <verify>
    <!-- Standard verification -->
    npm run build (passes)

    <!-- Profile analysis (auto-added if profile exists) -->
    Profile analysis: format, lint, type check
  </verify>
  <done>...</done>
</task>
```

### Executor (gsd-executor.md)

Executor runs profile analysis after each task's verification passes, before committing.

### Verifier (gsd-verifier.md)

Verifier includes profile compliance in phase verification:

```yaml
profile_compliance:
  format: passed|failed
  lint: passed|{N} warnings
  types: passed|{N} errors
  tests: passed|{N} failures
```

## Commit Message Integration

When profile analysis auto-fixes files, note it in commit message:

```bash
git commit -m "feat(01-02): create user registration endpoint

- POST /api/auth/register validates email and password
- Returns JWT token on success
- Added input validation

[profile: typescript-astro]
Auto-formatted: 2 files
"
```

## Testing Commands

Profile testing commands are used by the verifier:

```yaml
testing:
  unit:
    framework: vitest
    command: "npm test"
  e2e:
    framework: playwright
    command: "npx playwright test"
```

Verifier runs appropriate test suite based on phase scope.

## TDD Mode: Analysis Timing

**Important:** During TDD development, profile analysis timing changes because the RED phase intentionally creates code that won't pass type checking or linting.

### The TDD Analysis Conflict

In TDD's RED phase, you write tests that reference code that doesn't exist yet:

```typescript
// RED phase - test references non-existent function
import { validateEmail } from './validation';  // ❌ Module not found
expect(validateEmail('test@example.com')).toBe(true);  // ❌ Cannot find name
```

**This causes:**
- Type checker failures: `Cannot find module './validation'`
- Linter errors: `'validateEmail' is not defined`
- Import errors: module resolution fails

### TDD Analysis Protocol

For TDD plans (identified by `type: tdd` in frontmatter), defer full profile analysis:

```
RED phase:
  Write failing test
  Run test → MUST fail
  Commit test only (skip full analysis)
  ↓
GREEN phase:
  Write implementation
  Run test → MUST pass
  Commit implementation (skip full analysis)
  ↓
REFACTOR phase:
  Clean up code
  Run test → MUST still pass
  Run FULL profile analysis (format → lint → type check)
  Stage auto-fixed files
  Commit with analysis results
```

### What Analysis to Run in Each Phase

| Phase | Formatter | Linter | Type Checker |
|-------|-----------|--------|--------------|
| RED | Test file only | Skip | Skip |
| GREEN | Implementation only | Skip | Skip |
| REFACTOR | All files | All files | Full project |

### Why Skip During RED/GREEN

1. **RED phase tests reference non-existent code** — Type checker will always fail
2. **GREEN phase may have rough implementation** — Focus on passing tests first
3. **REFACTOR is for cleanup** — This is when code quality matters

### Implementation

When executor detects TDD plan:

```bash
# In PLAN.md frontmatter
type: tdd
```

Modify analysis behavior:

```
# RED phase commit
if [[ "$TDD_PHASE" == "RED" ]]; then
  # Format test file only (syntax should be valid)
  ${FORMATTER_COMMAND} ${TEST_FILE}
  # Skip linter and type checker - they WILL fail
  git add ${TEST_FILE}
  git commit -m "test(XX-YY): add failing test for [feature]"
fi

# GREEN phase commit
if [[ "$TDD_PHASE" == "GREEN" ]]; then
  # Format implementation file
  ${FORMATTER_COMMAND} ${IMPL_FILE}
  # Skip full linter/type check - may have rough edges
  git add ${IMPL_FILE}
  git commit -m "feat(XX-YY): implement [feature]"
fi

# REFACTOR phase commit (or final GREEN if no refactor)
if [[ "$TDD_PHASE" == "REFACTOR" || "$TDD_FINAL" == "true" ]]; then
  # NOW run full profile analysis
  ${FORMATTER_COMMAND} ${ALL_FILES}
  ${LINTER_COMMAND} ${ALL_FILES}
  ${TYPE_CHECKER_COMMAND}
  # Fix any issues
  git add ${ALL_FILES}
  git commit -m "refactor(XX-YY): clean up [feature]"
fi
```

### Summary

For standard plans: Run full profile analysis after each task.
For TDD plans: Run full profile analysis only after REFACTOR phase (or after GREEN if no refactor needed).

This ensures TDD's intentional "broken" states don't block commits while still enforcing code quality on the final result.

## Best Practices

1. **Always run analysis before commit** — Never commit code that fails analysis (except TDD RED/GREEN)
2. **Use auto-fix aggressively** — Let tools handle formatting and simple lint fixes
3. **Treat type errors as bugs** — They indicate incorrect code, not style issues
4. **Include analysis in CI** — Profile commands should mirror CI checks
5. **Document deviations** — If analysis is skipped for valid reasons, note in SUMMARY
6. **TDD exception** — Defer full analysis to REFACTOR phase for TDD plans

## Troubleshooting

### "Command not found" Errors

Profile tools must be installed. For new projects:

```bash
# TypeScript/Astro
npm install --save-dev prettier eslint typescript

# .NET
# Tools are built into SDK, but analyzers must be referenced in csproj
```

### Analysis Too Slow

If analysis adds significant time:

1. Use `run_after: plan` instead of `run_after: task`
2. Scope analysis to modified files only (default behavior)
3. Consider caching (ESLint cache, TypeScript incremental builds)

### False Positives

If analysis flags issues that shouldn't be errors:

1. Update profile configuration (not the profile file itself)
2. Add appropriate rule overrides to project config
3. Document exceptions in SUMMARY.md
