---
name: gsd:audit
description: Run security, performance, or accessibility audits on phase or codebase
argument-hint: "[type] [scope] — type: security|performance|accessibility|all, scope: phase|codebase (default: all codebase)"
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
  - Write
  - Task
---

<objective>
Run targeted quality audits on the codebase for security vulnerabilities, performance issues, or accessibility violations.

Purpose: Proactively identify issues before they reach production. Can target specific audit types or run comprehensive checks. Supports both phase-scoped quick scans and full codebase audits.

Output: AUDIT-REPORT.md with findings, severity levels, and remediation guidance.
</objective>

<execution_context>
@~/.claude/get-shit-done/references/audits.md
</execution_context>

<context>
Arguments: $ARGUMENTS
- Format: [type] [scope]
- type: security | performance | accessibility | all (default: all)
- scope: phase | codebase (default: codebase)

**Examples:**
- `/gsd:audit` — run all audits on codebase
- `/gsd:audit security` — security audit on codebase
- `/gsd:audit all phase` — all audits on current phase only
- `/gsd:audit performance codebase` — performance audit on full codebase

@.planning/STATE.md (for current phase if scope=phase)
@.planning/PROFILE.md (if exists — for stack-specific checks)
</context>

<process>

## 1. Parse Arguments

```
type = first_arg || "all"
scope = second_arg || "codebase"

valid_types = ["security", "performance", "accessibility", "all"]
valid_scopes = ["phase", "codebase"]
```

If invalid type or scope, show usage and exit.

## 2. Determine Target Files

**If scope = "phase":**
```bash
# Get files modified in current phase
PHASE_DIR=$(ls -d .planning/phases/*-$(cat .planning/STATE.md | grep "phase:" | cut -d: -f2 | tr -d ' ')* 2>/dev/null | head -1)
PHASE_FILES=$(git diff --name-only HEAD~20..HEAD | grep -E '\.(ts|tsx|js|jsx|cs|py|go|java)$')
```

**If scope = "codebase":**
```bash
# All source files
SRC_DIRS="src/ app/ lib/ components/ pages/ api/"
```

## 3. Run Requested Audits

### If type includes "security" or "all":

**3.1 SQL Injection Check**
```bash
grep -rn "query\s*(\s*['\`].*\+" src/
grep -rn "execute\s*(\s*['\`].*\+" src/
grep -rn "\.raw\s*(" src/
```

**3.2 XSS Check**
```bash
grep -rn "dangerouslySetInnerHTML" src/
grep -rn "\.innerHTML\s*=" src/
grep -rn "document\.write" src/
```

**3.3 Authentication Issues**
```bash
grep -rn "password\s*=\s*['\"]" src/ -i
grep -rn "apiKey\s*=\s*['\"]" src/ -i
grep -rn "secret\s*=\s*['\"]" src/ -i
```

**3.4 Dependency Vulnerabilities**
```bash
npm audit 2>/dev/null || dotnet list package --vulnerable 2>/dev/null || pip-audit 2>/dev/null
```

Classify findings by severity: CRITICAL, HIGH, MEDIUM, LOW.

### If type includes "performance" or "all":

**3.5 Bundle Size (if JS/TS project)**
```bash
# Check for large dependencies
npm ls --prod --depth=0 2>/dev/null | head -20

# Check bundle if built
ls -la .next/static/chunks/*.js 2>/dev/null | awk '{sum+=$5} END {print "Total JS: " sum/1024 "KB"}'
```

**3.6 Database Query Patterns**
```bash
# N+1 query patterns
grep -rn "\.find\|\.findOne\|\.query" src/ -A 5 | grep -B 5 "for\|forEach\|map"

# Queries without limits
grep -rn "findMany\|find\(\)" src/ | grep -v "take\|limit\|first"
```

**3.7 Image Optimization**
```bash
find public/ -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" \) -size +100k 2>/dev/null
grep -rn "<img" src/ | grep -v "next/image\|Image\|loading="
```

### If type includes "accessibility" or "all":

**3.8 Missing Alt Text**
```bash
grep -rn "<img" src/ | grep -v "alt="
```

**3.9 Empty Interactive Elements**
```bash
grep -rn "<a[^>]*>\s*</a>" src/
grep -rn "<button[^>]*>\s*</button>" src/
```

**3.10 Form Accessibility**
```bash
grep -rn "<input" src/ | grep -v "aria-label\|aria-labelledby\|id=.*<label"
```

**3.11 Keyboard Navigation Issues**
```bash
grep -rn "onClick=" src/ | grep "<div\|<span" | grep -v "onKeyDown\|onKeyPress\|role="
grep -rn "tabIndex=['\"]?[1-9]" src/
```

## 4. Generate Report

Create `.planning/AUDIT-REPORT.md`:

```markdown
# Audit Report

**Date:** {timestamp}
**Type:** {type}
**Scope:** {scope}
**Auditor:** Claude (gsd-audit)

## Summary

| Category | Status | Issues |
|----------|--------|--------|
| Security | PASS/FAIL | N critical, N high, N medium |
| Performance | PASS/FAIL | N issues |
| Accessibility | PASS/FAIL | N violations |

## Findings

### Critical (Must Fix)

{List critical issues with file:line and remediation}

### High (Should Fix)

{List high severity issues}

### Medium (Consider Fixing)

{List medium issues}

### Low (Best Practice)

{List low severity findings}

## Recommendations

1. {Priority 1 — what to fix first}
2. {Priority 2}
3. {Priority 3}

## Auto-Fix Available

The following can be addressed with `--fix`:
- {item if auto-fixable}
```

## 5. Commit Report

```bash
git add .planning/AUDIT-REPORT.md
git commit -m "docs: audit report ({type}, {scope})"
```

</process>

<offer_next>
Output this markdown directly (not as a code block). Route based on findings:

---

**If no critical/high issues:**

## Audit Complete — {Type}

**Scope:** {scope}
**Report:** .planning/AUDIT-REPORT.md

| Category | Status |
|----------|--------|
| Security | {status} |
| Performance | {status} |
| Accessibility | {status} |

{N} findings total ({breakdown by severity})

---

## Next Steps

No critical issues found. Consider addressing medium/low findings during refactoring.

**Options:**
- cat .planning/AUDIT-REPORT.md — view full report
- /gsd:execute-phase — continue development

---

**If critical/high issues found:**

## Audit Complete — Issues Found

**Scope:** {scope}
**Report:** .planning/AUDIT-REPORT.md

### Critical Issues ({N})

{List with file:line}
- {issue 1}
- {issue 2}

### High Severity ({N})

{List with file:line}

---

## Next Steps

**Fix critical issues before proceeding.**

1. Review: cat .planning/AUDIT-REPORT.md
2. Address critical issues manually or with guidance
3. Re-run: /gsd:audit {type} {scope}

**Auto-fixable items:** {N} (run with --fix)

---

**Options:**
- /gsd:debug {file:line} — investigate specific issue
- /gsd:plan-phase --gaps — create fix plan for audit failures

---
</offer_next>

<success_criteria>
- [ ] Arguments parsed correctly (type, scope)
- [ ] Target files identified based on scope
- [ ] Requested audit types executed
- [ ] Findings classified by severity
- [ ] AUDIT-REPORT.md created with actionable remediation
- [ ] Report committed
- [ ] Next steps presented based on findings
</success_criteria>
