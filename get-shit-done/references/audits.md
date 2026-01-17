# Quality Audits Reference

This reference provides checklists and commands for security, performance, and accessibility audits.

<overview>

## When to Run Audits

| Timing | Audit Type | Scope |
|--------|------------|-------|
| After each phase | Quick scan | Phase files only |
| Before milestone completion | Full audit | Entire codebase |
| On-demand | Targeted | Specific concern |

## Audit Types

- **Security** — Vulnerabilities, injection, auth issues
- **Performance** — Bundle size, queries, Core Web Vitals
- **Accessibility** — WCAG 2.1 AA compliance

</overview>

<security_audit>

## Security Audit

Based on OWASP Top 10 and common web vulnerabilities.

### Automated Checks

**1. SQL Injection**

```bash
# Find string concatenation in queries
grep -rn "query\s*(\s*['\`].*\+" src/
grep -rn "execute\s*(\s*['\`].*\+" src/
grep -rn "sql\s*=.*\+" src/

# Find raw SQL without parameterization
grep -rn "\.raw\s*(" src/
grep -rn "sequelize\.query" src/
```

**Expected:** No results, or all instances use parameterized queries.

**2. XSS (Cross-Site Scripting)**

```bash
# React dangerouslySetInnerHTML
grep -rn "dangerouslySetInnerHTML" src/

# Direct innerHTML assignment
grep -rn "\.innerHTML\s*=" src/

# Document.write
grep -rn "document\.write" src/

# Unescaped output in templates
grep -rn "<%=.*%>" src/  # EJS
grep -rn "{{{.*}}}" src/  # Handlebars unescaped
```

**Expected:** Each instance should be justified and sanitized.

**3. Authentication Issues**

```bash
# Hardcoded credentials
grep -rn "password\s*=\s*['\"]" src/ -i
grep -rn "apiKey\s*=\s*['\"]" src/ -i
grep -rn "secret\s*=\s*['\"]" src/ -i

# Missing auth middleware on protected routes
grep -rL "auth\|session\|token\|protect" src/api/**/*.ts

# JWT without expiry
grep -rn "sign\s*(" src/ -A 5 | grep -v "expiresIn"
```

**Expected:** No hardcoded secrets; all API routes have auth checks.

**4. CSRF Protection**

```bash
# Forms without CSRF tokens (if using traditional forms)
grep -rn "<form" src/ | grep -v "csrf"

# State-changing operations without verification
grep -rn "app\.\(post\|put\|delete\|patch\)" src/ -A 10 | grep -v "csrf\|verify"
```

**5. Dependency Vulnerabilities**

```bash
# NPM audit
npm audit

# For .NET
dotnet list package --vulnerable

# For Python
pip-audit
# or
safety check
```

### Security Checklist

**Authentication:**
- [ ] Passwords hashed with bcrypt/argon2 (cost factor ≥10)
- [ ] Sessions have secure, httpOnly, sameSite cookies
- [ ] JWT tokens have reasonable expiry (<1 hour for access tokens)
- [ ] Refresh token rotation implemented
- [ ] Failed login attempts are rate-limited
- [ ] Password reset tokens are single-use and expire

**Authorization:**
- [ ] Every protected route checks authorization
- [ ] Users can only access their own data
- [ ] Role checks happen server-side
- [ ] API returns 403, not 404, for forbidden resources (prevents enumeration)

**Input Validation:**
- [ ] All user input validated server-side
- [ ] File uploads checked for type and size
- [ ] JSON schema validation on API endpoints
- [ ] No eval() or Function() with user input

**Data Protection:**
- [ ] Sensitive data encrypted at rest
- [ ] HTTPS enforced (HSTS header)
- [ ] Sensitive data not logged
- [ ] PII has retention/deletion policy

**Headers:**
- [ ] Content-Security-Policy header set
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY (unless framing needed)
- [ ] Referrer-Policy: strict-origin-when-cross-origin

### Severity Classification

| Severity | Description | Example |
|----------|-------------|---------|
| CRITICAL | Immediate exploitation possible | SQL injection, RCE |
| HIGH | Data exposure or auth bypass | XSS, broken auth |
| MEDIUM | Limited impact vulnerability | CSRF, info disclosure |
| LOW | Best practice violation | Missing headers |

</security_audit>

<performance_audit>

## Performance Audit

### Automated Checks

**1. Bundle Size Analysis**

```bash
# NPM bundle analysis
npx vite-bundle-visualizer
# or
npx webpack-bundle-analyzer

# Check for large dependencies
npm ls --prod --depth=0 | head -20

# Find unused exports
npx knip
```

**Thresholds:**
- Initial JS bundle: <200KB gzipped
- Total page weight: <1MB
- Largest single chunk: <100KB gzipped

**2. Database Query Analysis**

```bash
# Find N+1 query patterns (ORM)
grep -rn "\.find\|\.findOne\|\.query" src/ -A 5 | grep -B 5 "for\|forEach\|map"

# Find queries without limits
grep -rn "findMany\|find\(\)" src/ | grep -v "take\|limit\|first"

# Find missing indexes (check schema files)
grep -rn "@index\|createIndex\|INDEX" src/
```

**3. Image Optimization**

```bash
# Find large images
find public/ -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" \) -size +100k

# Find images without next/image or optimized loader
grep -rn "<img" src/ | grep -v "next/image\|Image\|loading="
```

**4. Core Web Vitals (Lighthouse)**

```bash
# Run Lighthouse CI
npx lighthouse http://localhost:3000 --output=json --output-path=./lighthouse.json

# Check scores
cat lighthouse.json | jq '.categories.performance.score'
```

**Thresholds:**
| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP | <2.5s | 2.5-4s | >4s |
| FID | <100ms | 100-300ms | >300ms |
| CLS | <0.1 | 0.1-0.25 | >0.25 |

### Performance Checklist

**Frontend:**
- [ ] Images optimized (WebP, proper sizing)
- [ ] Code splitting implemented (lazy routes)
- [ ] CSS is minimal (no unused styles)
- [ ] Fonts subset and preloaded
- [ ] Static assets cached (Cache-Control headers)
- [ ] No render-blocking resources

**Backend:**
- [ ] Database queries have indexes
- [ ] N+1 queries eliminated (eager loading)
- [ ] Response compression enabled (gzip/brotli)
- [ ] Expensive operations cached (Redis/memory)
- [ ] Pagination on list endpoints

**Infrastructure:**
- [ ] CDN for static assets
- [ ] HTTP/2 or HTTP/3 enabled
- [ ] Appropriate caching headers
- [ ] Geographic distribution (if global users)

### Performance Budget

Define limits in `performance-budget.json`:

```json
{
  "budgets": [
    {
      "resourceType": "script",
      "budget": 200000
    },
    {
      "resourceType": "total",
      "budget": 500000
    },
    {
      "metric": "largest-contentful-paint",
      "budget": 2500
    },
    {
      "metric": "cumulative-layout-shift",
      "budget": 0.1
    }
  ]
}
```

</performance_audit>

<accessibility_audit>

## Accessibility Audit

Based on WCAG 2.1 Level AA.

### Automated Checks

**1. Basic HTML Issues**

```bash
# Images without alt
grep -rn "<img" src/ | grep -v "alt="

# Empty links
grep -rn "<a[^>]*>\s*</a>" src/

# Empty buttons
grep -rn "<button[^>]*>\s*</button>" src/

# Form inputs without labels
grep -rn "<input" src/ | grep -v "aria-label\|aria-labelledby\|id=.*<label"

# Missing lang attribute
grep -rn "<html" src/ | grep -v "lang="
```

**2. ARIA Issues**

```bash
# aria-hidden on focusable elements
grep -rn 'aria-hidden="true"' src/ -A 2 | grep "button\|a href\|input"

# Missing aria-label on icon buttons
grep -rn "<button" src/ | grep "icon\|Icon" | grep -v "aria-label"

# Invalid ARIA roles
grep -rn 'role="' src/ | grep -v 'role="\(button\|link\|menu\|dialog\|alert\|tab\|'
```

**3. Keyboard Navigation**

```bash
# onClick without onKeyDown (for non-button elements)
grep -rn "onClick=" src/ | grep "<div\|<span" | grep -v "onKeyDown\|onKeyPress\|role="

# tabIndex greater than 0
grep -rn "tabIndex=['\"]?[1-9]" src/

# Positive tabindex (anti-pattern)
grep -rn "tabindex=['\"]?[1-9]" src/
```

**4. Run axe-core**

```bash
# Install axe CLI
npm install -g @axe-core/cli

# Run audit
axe http://localhost:3000 --save audit-results.json
```

### Accessibility Checklist

**Perceivable:**
- [ ] All images have meaningful alt text (or alt="" for decorative)
- [ ] Videos have captions
- [ ] Audio has transcripts
- [ ] Color contrast ratio ≥4.5:1 (normal text) or ≥3:1 (large text)
- [ ] Information not conveyed by color alone
- [ ] Content readable at 200% zoom

**Operable:**
- [ ] All functionality available via keyboard
- [ ] No keyboard traps
- [ ] Skip links for navigation
- [ ] Focus visible on all interactive elements
- [ ] No content flashes more than 3 times/second
- [ ] Page titles are descriptive and unique

**Understandable:**
- [ ] Language declared in HTML
- [ ] Form errors clearly identified and described
- [ ] Labels associated with form controls
- [ ] Consistent navigation across pages
- [ ] Error suggestions provided when known

**Robust:**
- [ ] Valid HTML (no duplicate IDs)
- [ ] ARIA used correctly
- [ ] Name, role, value available for custom components
- [ ] Status messages announced to screen readers

### Common Issues and Fixes

| Issue | Impact | Fix |
|-------|--------|-----|
| Missing alt text | Screen readers can't describe images | Add descriptive alt, or alt="" for decorative |
| Low contrast | Hard to read for low vision | Increase contrast to 4.5:1 minimum |
| Missing form labels | Can't identify inputs | Add `<label for="">` or aria-label |
| No focus indicator | Can't see keyboard position | Add :focus-visible styles |
| Click-only handlers | Keyboard users excluded | Add keyboard handler + role |
| Missing skip link | Long navigation to content | Add skip link as first focusable |

### Screen Reader Testing

Test with actual screen readers:

| Platform | Screen Reader | Free? |
|----------|--------------|-------|
| macOS | VoiceOver | Yes (built-in) |
| Windows | NVDA | Yes |
| Windows | JAWS | No (trial available) |
| iOS | VoiceOver | Yes (built-in) |
| Android | TalkBack | Yes (built-in) |

**Basic VoiceOver test (macOS):**
1. Enable: Cmd + F5
2. Navigate: Ctrl + Option + Arrow keys
3. Check: All content announced, logical order, buttons actionable

</accessibility_audit>

<running_audits>

## Running Audits

### Quick Phase Audit (After Each Phase)

```bash
# Run on files modified in phase
PHASE_FILES=$(git diff --name-only HEAD~10..HEAD | grep -E '\.(ts|tsx|js|jsx)$')

# Security quick scan
echo "=== Security Quick Scan ==="
for file in $PHASE_FILES; do
  grep -n "dangerouslySetInnerHTML\|innerHTML\|eval\(" "$file" 2>/dev/null
  grep -n "password.*=.*['\"]" "$file" -i 2>/dev/null
done

# Accessibility quick scan
echo "=== Accessibility Quick Scan ==="
for file in $PHASE_FILES; do
  grep -n "<img" "$file" 2>/dev/null | grep -v "alt="
  grep -n "<button" "$file" 2>/dev/null | grep -v "aria-label"
done

# Performance quick scan
echo "=== Performance Quick Scan ==="
wc -l $PHASE_FILES | sort -n | tail -10  # Large files
```

### Full Milestone Audit

```bash
# Security
npm audit
grep -rn "dangerouslySetInnerHTML\|\.innerHTML\|eval\(" src/
grep -rn "password\|apiKey\|secret" src/ -i | grep "=.*['\"]"

# Performance
npx lighthouse http://localhost:3000 --output=html --output-path=./audit/lighthouse.html
npm run build && ls -la .next/static/chunks/*.js | awk '{sum+=$5} END {print "Total JS: " sum/1024 "KB"}'

# Accessibility
npx axe http://localhost:3000 --save ./audit/axe-results.json

# Generate report
echo "# Audit Report - $(date)" > ./audit/AUDIT-REPORT.md
echo "" >> ./audit/AUDIT-REPORT.md
echo "## Security" >> ./audit/AUDIT-REPORT.md
npm audit --json | jq '.metadata.vulnerabilities' >> ./audit/AUDIT-REPORT.md
```

### Audit Report Template

```markdown
# Audit Report

**Date:** YYYY-MM-DD
**Scope:** [Phase X / Full Codebase]
**Auditor:** Claude (gsd-audit)

## Summary

| Category | Status | Issues |
|----------|--------|--------|
| Security | PASS/FAIL | N critical, N high, N medium |
| Performance | PASS/FAIL | LCP: Xs, Bundle: XKB |
| Accessibility | PASS/FAIL | N violations |

## Security Findings

### Critical
[None / List]

### High
[None / List]

### Medium
[None / List]

## Performance Findings

### Bundle Analysis
- Total JS: X KB (target: <200KB)
- Largest chunk: X KB

### Core Web Vitals
- LCP: X.Xs (target: <2.5s)
- FID: Xms (target: <100ms)
- CLS: X.XX (target: <0.1)

## Accessibility Findings

### Violations
| Rule | Impact | Count | Elements |
|------|--------|-------|----------|

## Recommendations

1. [Priority 1 fix]
2. [Priority 2 fix]
3. [Priority 3 fix]
```

</running_audits>

<integrating_with_gsd>

## Integrating Audits with GSD Workflow

### Verifier Integration

The verifier runs quick scans during phase verification (Step 7.6-7.8):

```yaml
# VERIFICATION.md includes:
quality_audit:
  security:
    status: passed|N issues
    critical: 0
    high: 0
  performance:
    bundle_size: XKB
    lighthouse_score: X
  accessibility:
    violations: N
    critical: 0
```

### Milestone Completion

Before `/gsd:complete-milestone`, run full audit:

```bash
/gsd:audit all
```

Only complete milestone if no critical/high security issues and accessibility violations addressed.

### Auto-Fix Capabilities

Some issues can be auto-fixed with `--fix`:

| Issue | Auto-Fixable | Command |
|-------|--------------|---------|
| Missing alt="" (decorative) | Yes | Add empty alt |
| Missing aria-label on icon button | Partial | Add placeholder |
| Large images | No | Manual optimization |
| SQL injection | No | Manual fix |
| Missing indexes | Partial | Generate migration |

</integrating_with_gsd>
