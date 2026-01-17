# CLAUDE.md Template

Use this template to generate a CLAUDE.md file for Claude Code sessions.

---

```markdown
# {Project Name}

{One-line description from PROJECT.md}

## Quick Start

```bash
# Install dependencies
{install_command}

# Run locally
{run_command}

# Run tests
{test_command}
```

## Architecture

{High-level architecture overview}

### Key Patterns

{Development patterns and conventions used}

## Key Files

### Entry Points

{Main entry points - index files, main modules, API routes}

### Core Modules

{Key components, services, utilities}

### Configuration

{Config files and their purposes}

## Tech Stack

{Languages, frameworks, key dependencies}

## Development Patterns

### Code Style

{Code conventions, formatting, naming}

### Testing

{Testing strategy, how to run tests, coverage expectations}

### Commits

{Commit message format, branching strategy}

## Current State

**Version:** {current_version}
**Status:** {what's done}

### Recent Changes

{Summary of recent milestone/phase work}

### Next Steps

{What's planned or in progress}
```

---

## Content Sources

| Section | Primary Source | Fallback |
|---------|----------------|----------|
| Project Name | PROJECT.md title | Directory name |
| Description | PROJECT.md one-liner | Infer from README |
| Quick Start | PROFILE.md local_dev | Detect from package.json/Makefile |
| Architecture | SUMMARY.md decisions | Infer from directory structure |
| Key Files | Glob for entry points | Common patterns (src/index, main, app) |
| Tech Stack | PROFILE.md | Detect from package.json, go.mod, etc. |
| Patterns | config.json, PROFILE.md | Infer from existing code |
| State | STATE.md, ROADMAP.md | Git tags, recent commits |

## Detection Patterns

### Install Commands

| File | Command |
|------|---------|
| package.json | `npm install` or `bun install` |
| requirements.txt | `pip install -r requirements.txt` |
| go.mod | `go mod download` |
| Cargo.toml | `cargo build` |
| *.csproj | `dotnet restore` |

### Run Commands

| File | Command |
|------|---------|
| package.json (scripts.dev) | `npm run dev` |
| package.json (scripts.start) | `npm start` |
| manage.py | `python manage.py runserver` |
| main.go | `go run .` |
| Cargo.toml | `cargo run` |
| *.csproj | `dotnet run` |

### Test Commands

| File | Command |
|------|---------|
| package.json (scripts.test) | `npm test` |
| pytest.ini / conftest.py | `pytest` |
| *_test.go | `go test ./...` |
| Cargo.toml | `cargo test` |
| *.csproj | `dotnet test` |

## Key File Discovery

```bash
# Entry points
ls -1 src/index.* src/main.* src/app.* main.* index.* 2>/dev/null

# API routes
find src -path "*api*" -name "*.ts" -o -name "*.js" 2>/dev/null | head -10

# Config files
ls -1 *.config.* .env.example tsconfig.json package.json 2>/dev/null

# Key exports
grep -r "^export" src/ --include="*.ts" | grep -E "class|function|const" | head -20
```

## Generation Notes

1. **Keep it scannable** - Claude should understand the project in 30 seconds
2. **Focus on what matters** - Entry points, not every file
3. **Commands that work** - Test commands before including
4. **Current state** - Where is the project right now
5. **No fluff** - Every line should help Claude help the user
