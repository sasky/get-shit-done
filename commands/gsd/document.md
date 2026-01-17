---
name: gsd:document
description: Generate comprehensive project documentation and CLAUDE.md
argument-hint: "[scope] — milestone (default) | phase [N] | full"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
  - Bash
  - Task
---

<objective>
Generate comprehensive documentation from completed work. Creates two outputs:

1. **CLAUDE.md** — Project context file for Claude Code sessions (lives in project root)
2. **v{X.Y}-DOCUMENTATION.md** — Technical documentation (lives in .planning/milestones/)

Purpose: Capture institutional knowledge so future Claude sessions can immediately understand and work on the project.
</objective>

<context>
**Scope:** $ARGUMENTS (defaults to "milestone")

- `milestone` — Document current milestone (default)
- `phase N` — Document specific phase only
- `full` — Full project documentation refresh

**Source Files:**
- @.planning/PROJECT.md (project overview)
- @.planning/REQUIREMENTS.md (what was built)
- @.planning/ROADMAP.md (phase structure)
- @.planning/STATE.md (current state)
- @.planning/PROFILE.md (tech stack, if exists)
- @.planning/config.json (workflow config, if exists)

**Phase Artifacts:**
- Glob: .planning/phases/*/*-SUMMARY.md
- Glob: .planning/phases/*/*-VERIFICATION.md

**Codebase Patterns:**
- Entry points, APIs, configs via grep/glob
</context>

<process>

<step name="gather">
## 1. Gather Documentation Sources

**Read project context:**

```bash
cat .planning/PROJECT.md
cat .planning/REQUIREMENTS.md 2>/dev/null
cat .planning/ROADMAP.md
cat .planning/STATE.md
cat .planning/PROFILE.md 2>/dev/null
cat .planning/config.json 2>/dev/null
```

**Find all phase summaries:**

```bash
ls -1 .planning/phases/*/*-SUMMARY.md 2>/dev/null | sort -V
```

**Read each SUMMARY.md** to extract:
- Accomplishments
- Key decisions
- Files created/modified

**Check for milestone version:**

Parse from ROADMAP.md or STATE.md. If not clear, use git tags:

```bash
git describe --tags --abbrev=0 2>/dev/null || echo "v1.0"
```
</step>

<step name="scan">
## 2. Scan Codebase for Key Patterns

**Detect project type and commands:**

```bash
# Check for package.json
if [ -f "package.json" ]; then
  cat package.json | grep -A 20 '"scripts"'
fi

# Check for other project files
ls -1 Makefile Cargo.toml go.mod requirements.txt *.csproj 2>/dev/null
```

**Find entry points:**

```bash
# Common entry points
ls -1 src/index.* src/main.* src/app.* main.* index.* app.* 2>/dev/null

# Next.js/React
ls -1 src/app/layout.* src/app/page.* pages/_app.* pages/index.* 2>/dev/null

# API routes
find . -path "*/api/*" -name "*.ts" -o -name "*.js" 2>/dev/null | head -20
```

**Find configuration files:**

```bash
ls -1 *.config.* .env.example tsconfig.json next.config.* vite.config.* 2>/dev/null
```

**Find key exports:**

```bash
grep -r "^export" src/ --include="*.ts" --include="*.tsx" 2>/dev/null | \
  grep -E "class|function|const" | head -30
```
</step>

<step name="claude_md">
## 3. Generate CLAUDE.md

Create `CLAUDE.md` in project root with this structure:

```markdown
# {Project Name}

{One-line description from PROJECT.md}

## Quick Start

```bash
# Install dependencies
{detected install command}

# Run locally
{detected dev command}

# Run tests
{detected test command}
```

## Architecture

{High-level architecture from SUMMARY.md decisions and ROADMAP.md}

### Key Patterns

{Development patterns and conventions from decisions}

## Key Files

### Entry Points
{List entry points discovered}

### Core Modules
{Key components, services from SUMMARYs}

### Configuration
{Config files and their purposes}

## Tech Stack

{From PROFILE.md or detected from package.json/etc}

## Development Patterns

### Code Style
{From PROFILE.md or detected from linter configs}

### Testing
{From config.json testing strategy or PROFILE.md}

### Commits
{Commit conventions if specified}

## Current State

**Version:** {milestone version}
**Status:** {from STATE.md}

### Recent Changes
{Summary from recent SUMMARYs}

### Next Steps
{From ROADMAP.md remaining phases or STATE.md}
```

**Write to project root:**

```bash
# CLAUDE.md goes in project root for Claude Code discovery
```
</step>

<step name="documentation">
## 4. Generate Milestone Documentation

Create `.planning/milestones/v{X.Y}-DOCUMENTATION.md` with comprehensive technical docs:

```markdown
# {Project Name} Documentation

**Version:** {milestone_version}
**Generated:** {timestamp}
**Phases:** {count}

## Overview

{From PROJECT.md}

## Requirements Delivered

{From REQUIREMENTS.md with status}

## Phase Summaries

{For each phase:}
### Phase {N}: {Name}
**Goal:** {from ROADMAP}
**Deliverables:**
- {from SUMMARY}
**Decisions:**
- {from SUMMARY}

## API Reference

{Discovered endpoints with methods}

## Architecture Decisions

{Key decisions aggregated from SUMMARYs}

## Configuration

{Environment variables, config files}

## Testing

{Testing strategy and commands}

## Deployment

{From PROFILE.md if exists}

## Known Issues & Tech Debt

{From VERIFICATION.md gaps and MILESTONE-AUDIT.md}
```

**Create milestones directory if needed:**

```bash
mkdir -p .planning/milestones
```
</step>

<step name="commit">
## 5. Commit Documentation

**Stage and commit:**

```bash
git add CLAUDE.md .planning/milestones/v{X.Y}-DOCUMENTATION.md
git commit -m "docs: generate v{X.Y} documentation"
```
</step>

</process>

<offer_next>
Output this markdown directly after completion:

---

## Documentation Generated

**CLAUDE.md** — Project context for Claude Code
**v{X.Y}-DOCUMENTATION.md** — Technical documentation

### Files Created

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Quick project context for Claude sessions |
| `.planning/milestones/v{X.Y}-DOCUMENTATION.md` | Comprehensive technical docs |

### Commit

```
docs: generate v{X.Y} documentation
```

---

## Next Steps

**If called standalone:**

Documentation complete. Review and adjust as needed.

**If called from complete-milestone:**

Documentation ready. Proceeding with milestone completion.

---
</offer_next>

<success_criteria>
- [ ] Project context gathered from PROJECT.md, REQUIREMENTS.md, ROADMAP.md
- [ ] All phase SUMMARYs read and synthesized
- [ ] PROFILE.md incorporated (if exists)
- [ ] Codebase scanned for entry points, APIs, configs
- [ ] CLAUDE.md created in project root
- [ ] v{X.Y}-DOCUMENTATION.md created in .planning/milestones/
- [ ] Documentation committed to git
</success_criteria>

<critical_rules>

- **CLAUDE.md is concise** — Scannable in 30 seconds, not a novel
- **Focus on what Claude needs** — Entry points, commands, patterns, current state
- **Detect, don't assume** — Scan for actual commands, don't guess
- **Aggregate decisions** — Key decisions from SUMMARYs, not every detail
- **Stay current** — Use STATE.md for what's actually happening now
- **Commit atomically** — Documentation changes in their own commit

</critical_rules>
