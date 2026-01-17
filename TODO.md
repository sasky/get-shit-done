# TODO: JavaScript Code Improvements

## Priority 1: Add Test Coverage

### Unit Tests Needed

- [ ] **`expandTilde()`** (`bin/install.js:96-101`)
  - Test: Empty string input
  - Test: Path without `~/` prefix
  - Test: Path with `~/` prefix
  - Test: Path with `~` but not at start
  - Test: Null/undefined input

- [ ] **`parseConfigDirArg()`** (`bin/install.js:37-54`)
  - Test: No arguments
  - Test: `--config-dir=/path`
  - Test: `--config-dir /path` (space-separated)
  - Test: Multiple `--config-dir` flags (should use last)
  - Test: `--config-dir` without value
  - Test: Mixed with other flags (`--global`, `--local`)

- [ ] **`readSettings()` / `writeSettings()`** (`bin/install.js:106-122`)
  - Test: File doesn't exist (should return `{}`)
  - Test: File exists with valid JSON
  - Test: File exists with malformed JSON (should return `{}`)
  - Test: File exists but is empty
  - Test: Write then read roundtrip
  - Test: Write preserves existing keys not modified

- [ ] **`verifyInstalled()` / `verifyFileInstalled()`** (`bin/install.js:215-242`)
  - Test: Directory doesn't exist
  - Test: Directory exists but empty
  - Test: Directory exists with files
  - Test: File doesn't exist
  - Test: File exists

### Integration Tests Needed

- [ ] **Full installation flow**
  - Test: `--global` flag installs to `~/.claude/`
  - Test: `--local` flag installs to `./.claude/`
  - Test: `--config-dir` overrides default location
  - Test: Non-interactive mode (`CI=true` or non-TTY stdin)
  - Test: Orphaned file cleanup works correctly
  - Test: Hook registration in `settings.json`

- [ ] **Orphan cleanup**
  - Test: Removes files from previous versions not in current
  - Test: Preserves files that still exist in current version
  - Test: Handles missing source directory gracefully

## Priority 2: Refactor for Functional Patterns

### Extract Pure Functions

- [ ] **`transformContent(content, replacements)`** - Pure string transformation
  ```javascript
  // Extract from copyWithPathReplacement
  function transformContent(content, replacements) {
    return Object.entries(replacements).reduce(
      (acc, [from, to]) => acc.replace(new RegExp(from, 'g'), to),
      content
    );
  }
  ```

- [ ] **`prepareInstallPlan(srcDir, destDir, replacements)`** - Returns plan object, no I/O
  ```javascript
  // Returns: { files: [{src, dest, transform}], directories: [...] }
  ```

- [ ] **`validateInstallPlan(plan)`** - Checks plan is valid before execution

### Add Rollback Semantics

- [ ] **`copyWithPathReplacement()`** - Currently destructive without recovery
  - Implement: Copy to temp dir first
  - Implement: Verify copy succeeded
  - Implement: Atomic move (rename) to destination
  - Implement: Rollback on failure

### Modularize `bin/install.js`

- [ ] Extract to separate modules:
  ```
  bin/
  ├── install.js       (entry point, ~50 lines)
  ├── lib/
  │   ├── cli.js       (argument parsing)
  │   ├── installer.js (core installation logic)
  │   ├── utils.js     (expandTilde, file operations)
  │   ├── settings.js  (read/write settings.json)
  │   └── ui.js        (user prompts, readline)
  ```

## Priority 3: Error Handling

### Replace Silent Catch Blocks

- [ ] **`hooks/gsd-check-update.js:29-36`**
  ```javascript
  // Current (bad)
  try {
    installed = fs.readFileSync(versionFile, 'utf8').trim();
  } catch (e) {}

  // Better
  try {
    installed = fs.readFileSync(versionFile, 'utf8').trim();
  } catch (e) {
    // Log to debug file or stderr for troubleshooting
    installed = 'unknown';
  }
  ```

- [ ] **`hooks/statusline.js:54-58, 66-71`** - Same pattern

### Add Meaningful Error Messages

- [ ] JSON parse failures should log filename and error
- [ ] File operations should indicate which file failed
- [ ] Network operations (npm view) should indicate timeout vs error

## Priority 4: Security Hardening

- [ ] **Set explicit file permissions**
  ```javascript
  fs.writeFileSync(settingsPath, content, { mode: 0o600 });
  ```

- [ ] **Use `spawnSync` instead of `execSync`** for shell commands
  ```javascript
  // Current
  execSync('npm view get-shit-done-cc version', ...)

  // Better
  spawnSync('npm', ['view', 'get-shit-done-cc', 'version'], ...)
  ```

- [ ] **Validate `CLAUDE_CONFIG_DIR`** environment variable
  - Ensure path is within user's home directory
  - Reject absolute paths outside expected locations

## Testing Framework Recommendation

Use Node.js built-in test runner (Node 18+) or Vitest:

```json
{
  "devDependencies": {
    "vitest": "^1.0.0"
  },
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```
