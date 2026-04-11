---
phase: 02-data-foundation
reviewed: 2026-04-10T14:18:43Z
depth: standard
files_reviewed: 9
files_reviewed_list:
  - download-uscis.mjs
  - visa-cache.mjs
  - test-visa-cache.mjs
  - doctor.mjs
  - update-system.mjs
  - .gitignore
  - DATA_CONTRACT.md
  - config/employer-aliases.yml
  - config/visa.example.yml
findings:
  critical: 1
  warning: 2
  info: 2
  total: 5
status: issues_found
---

# Phase 02: Code Review Report

**Reviewed:** 2026-04-10T14:18:43Z
**Depth:** standard
**Files Reviewed:** 9
**Status:** issues_found

## Summary

Reviewed the data foundation layer for the F-1 visa module: USCIS data downloader, file-based JSON cache with CLI, cache test suite, doctor.mjs visa health checks, update-system.mjs system path additions, .gitignore rules, DATA_CONTRACT.md updates, employer alias map, and visa example config.

Overall code quality is solid -- scripts follow project conventions (standalone .mjs, no shared imports, consistent patterns). The cache implementation is well-structured with proper TTL, corruption handling, and negative caching. The doctor.mjs integration is clean with conditional activation.

One critical data-loss risk was found in the employer-aliases file, plus two warnings related to test reliability and git status parsing.

## Critical Issues

### CR-01: Custom employer aliases will be silently overwritten by system updates

**File:** `config/employer-aliases.yml:92`
**Issue:** Lines 92-93 instruct users to "Add your own mappings below. These survive system updates." However, `config/employer-aliases.yml` is listed in `SYSTEM_PATHS` in `update-system.mjs` (line 73) and in `DATA_CONTRACT.md` as a system-layer file. When `node update-system.mjs apply` runs, it will `git checkout FETCH_HEAD -- config/employer-aliases.yml`, overwriting any custom aliases the user added. This directly contradicts the file's own documentation and will cause silent data loss.
**Fix:** Either:

Option A -- Move custom aliases to user layer (recommended, matches project data contract pattern):
```yaml
# In config/employer-aliases.yml, remove the "Custom Aliases" section.
# Add to DATA_CONTRACT.md user layer: config/employer-aliases.local.yml
# Have the lookup code merge both files: system aliases + local overrides
```

Option B -- Keep in system layer but remove the misleading comment:
```yaml
# ─── Custom Aliases ──────────────────────────────────
# WARNING: This file is auto-updated. Custom mappings added here
# will be overwritten. Add custom aliases to config/employer-aliases.local.yml instead.
```

## Warnings

### WR-01: Test cache functions diverge from production -- missing error handling on unlinkSync

**File:** `test-visa-cache.mjs:44`
**Issue:** The test-inlined `cacheGet` function (line 44) calls `unlinkSync(filepath)` for expired entries without a try/catch wrapper. The production version in `visa-cache.mjs` (line 69) wraps this in `try { unlinkSync(filepath); } catch { /* ignore */ }`. If the test runs on a filesystem where the file becomes read-only or locked (e.g., antivirus on Windows), the test will crash with an unhandled exception instead of gracefully returning null. Since this project runs on Windows (per environment), this is a realistic scenario.
**Fix:**
```javascript
// test-visa-cache.mjs line 44-46, match production code:
  if (new Date(entry.expires) < new Date()) {
    try { unlinkSync(filepath); } catch { /* ignore */ }
    return null;
  }
```

### WR-02: Git status parsing breaks on renamed files during update

**File:** `update-system.mjs:119`
**Issue:** `gitStatusEntries()` parses `git status --porcelain` output with `line.slice(3)` to extract file paths. For renamed files, porcelain format outputs `R  old_path -> new_path`, and `slice(3)` captures `old_path -> new_path` as a single string. This means `USER_PATHS` prefix matching on line 230 could miss a user file rename, or false-positive on a system file rename. While file renames during `git checkout FETCH_HEAD` are uncommon, this is a safety-critical code path (user data protection).
**Fix:**
```javascript
function gitStatusEntries() {
  const status = git('status', '--porcelain');
  if (!status) return [];

  return status.split('\n')
    .filter(Boolean)
    .map(line => {
      const code = line.slice(0, 2);
      let path = line.slice(3);
      // Handle renamed files: "R  old -> new"
      if (code.startsWith('R') && path.includes(' -> ')) {
        path = path.split(' -> ').pop();
      }
      return { code, path };
    });
}
```

## Info

### IN-01: Test duplicates production code without drift detection

**File:** `test-visa-cache.mjs:28-95`
**Issue:** Per project convention, the test file duplicates all cache functions from `visa-cache.mjs` (lines 28-95). This is intentional but creates a maintenance risk -- if the production code changes, the test copy must be manually synchronized. WR-01 above is an example of existing drift. Consider adding a comment at the top of the duplicated section referencing the source and the fields that must stay in sync.
**Fix:** Add a sync marker comment:
```javascript
// ---- Inline cache functions (project convention: no shared imports) ----
// SYNC WITH: visa-cache.mjs lines 46-156
// If you change cache logic there, update these copies too.
```

### IN-02: download-uscis.mjs buffers entire CSV response in memory

**File:** `download-uscis.mjs:109`
**Issue:** `response.text()` loads the entire CSV file into memory before writing. USCIS H-1B data files can be 50-100MB+. For the current use case (quarterly download of a handful of files) this works, but it could cause issues on memory-constrained environments. Not a correctness bug in current usage.
**Fix:** If memory becomes an issue, switch to streaming:
```javascript
const { Readable } = await import('stream');
const { pipeline } = await import('stream/promises');
const { createWriteStream } = await import('fs');
await pipeline(Readable.fromWeb(response.body), createWriteStream(filepath));
```

---

_Reviewed: 2026-04-10T14:18:43Z_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
