# Codebase Concerns

**Analysis Date:** 2026-04-09

## Tech Debt

**Column Order Mismatch — TSV vs Markdown Table:**
- Issue: TSV files in `batch/tracker-additions/` use column order `(status, score)` but `applications.md` uses `(score, status)`. The heuristic detection in `merge-tracker.mjs` is fragile and can misdetect columns under edge cases.
- Files: `merge-tracker.mjs:136-158`, `batch/batch-prompt.md:282-300`, `CLAUDE.md:268-282`
- Impact: Swapped columns cause silent data corruption — entries get wrong scores/statuses merged, leading to incorrect application tracking and decision-making.
- Fix approach: Enforce one canonical format across all files. Recommend: Always use `applications.md` format `(score, status)` everywhere, convert TSV writers to output that order, remove the heuristic detection and make it deterministic.

**State Lock File Not Cleared on Abnormal Exit:**
- Issue: `update-system.mjs` creates `.update-lock` file on apply (line 191) but only removes it in finally block. If Node process is killed (SIGKILL, crash), lock remains and blocks future updates.
- Files: `update-system.mjs:184-271`
- Impact: User must manually delete `.update-lock` to retry updates. No automatic recovery.
- Fix approach: (1) Add recovery logic in `check()` that detects stale locks (age > 5 min) and removes them. (2) Add startup health check that removes orphaned locks before proceeding.

**Playwright Timeout Without Fallback Chain:**
- Issue: Modes (pipeline, scan, auto-pipeline) specify Playwright as primary with WebFetch/WebSearch as fallbacks, but if `browser_navigate` times out (no explicit timeout shown in modes), there's no automatic promotion to fallback. The fallback decision is left to Claude agent reasoning.
- Files: `modes/pipeline.md:10-38`, `modes/scan.md:25-108`, `modes/auto-pipeline.md:8-18`
- Impact: If a Playwright call hangs or times out, the entire pipeline can stall waiting for agent to decide to retry or fallback. No guaranteed timeout + automatic fallback.
- Fix approach: Document explicit timeout values (e.g., 30s for browser_navigate), then clearly state: if timeout occurs, Claude MUST immediately fallback to WebFetch, do NOT retry Playwright.

**Merge Conflict in batch/batch-state.tsv on Parallel Writes:**
- Issue: `batch/batch-runner.sh` writes to shared `batch/batch-state.tsv` to track worker progress (line 249-274). If multiple workers or invocations run concurrently on the same machine, writes can interleave, corrupting the TSV.
- Files: `batch/batch-runner.sh:127-274`, `batch/batch-prompt.md`
- Impact: Concurrent batch jobs can clobber each other's state, causing duplicate evaluations, lost report numbers, or skipped entries.
- Fix approach: (1) Lock file mechanism for batch state writes (flock on Unix/Windows). (2) Use append-only log, then merge/deduplicate on each read. (3) Require `--exclusive` flag to prevent concurrent batches on same machine.

## Known Bugs

**Report Number Collision in Concurrent Batch Runs:**
- Symptoms: Two batch workers generate reports with the same number (e.g., both write `001-company-2026-04-09.md`), overwriting the first report.
- Files: `batch/batch-prompt.md:35-36`, batch worker logic (not shown in modes, implied)
- Trigger: Run `node update-system.mjs check` or batch scan in one terminal, then immediately start manual evaluation in another. Both try to generate next report number.
- Workaround: Use `--dry-run` before actual batch, or manually increment `REPORT_NUM` in the orchestrator.
- Fix approach: Implement global report number allocation (atomic read-modify-write of a `.next-report-num` file with OS-level file locking).

**analyze-patterns.mjs Assumes Report Files Exist:**
- Symptoms: If a tracker entry references a report that doesn't exist (e.g., report was deleted, or link is malformed), `parseReport()` returns `null` silently (line 81). This causes pattern analysis to skip that entry's archetype/gaps data without warning.
- Files: `analyze-patterns.mjs:79-166`, `verify-pipeline.mjs:124-134` (has validation but analyze-patterns doesn't)
- Trigger: Manually delete a report file, then run `node analyze-patterns.mjs --summary`.
- Workaround: Run `node verify-pipeline.mjs` first to check for broken links, then run analyze-patterns.
- Fix approach: In `analyze-patterns.mjs`, add warning log when report file is missing (line 81), similar to verify-pipeline validation (line 124-134).

**cv-sync-check.mjs Profile Field Detection Too Loose:**
- Symptoms: Check at line 42 looks for the literal string `"Jane Smith"` in profile.yml to detect example data, but if user's name happens to be Jane Smith, or they copy profile.example.yml and keep some fields, the check can produce false negatives.
- Files: `cv-sync-check.mjs:40-46`
- Trigger: User renames their copy of profile.example.yml to profile.yml but leaves the email/location fields with examples, then runs cv-sync-check.
- Impact: System won't warn about incomplete profile, leading to evaluations with wrong metadata.
- Fix approach: Check for multiple indicators: presence of example values (jane/john smith), example email domains (example.com), placeholder values (TODO, CHANGE_ME). Flag if ANY are present.

## Security Considerations

**No Secrets File Validation:**
- Risk: `.env` or `secrets.yml` could be accidentally committed if user creates them outside the codebase's control. `.gitignore` only lists known patterns (`.env`, `config/profile.yml`), but doesn't validate their contents.
- Files: `.gitignore`, no validation script
- Current mitigation: `.gitignore` excludes known secret files, but relies on user discipline.
- Recommendations: (1) Add pre-commit hook that checks staged files for common secret patterns (e.g., `sk-`, `pk_`, `AKIA`). (2) Add check to `update-system.mjs` or `cv-sync-check.mjs` to validate no secrets in tracked config files.

**Playwright Credentials in URLs:**
- Risk: If a job posting URL contains authentication tokens or session IDs (e.g., `careers.company.com?token=xyz`), and Claude logs or reports the URL, credentials are exposed.
- Files: `modes/pipeline.md`, `batch/batch-prompt.md` (JD handling)
- Current mitigation: No explicit token stripping.
- Recommendations: (1) Document to Claude agent: strip credentials from URLs before logging/reporting. (2) Add URL sanitizer function to remove common auth param names (`token`, `session`, `key`, `auth`, `sid`).

**No Rate Limiting on WebFetch/WebSearch:**
- Risk: If a batch job runs with many concurrent workers querying portals or search APIs, it could trigger rate limits or IP blocks, or appear as attack traffic.
- Files: `modes/scan.md:57-72`, batch worker logic (implied)
- Current mitigation: Modes suggest "batches of 3-5" companies (line 57-58) but no explicit rate limiting enforced.
- Recommendations: (1) Document max parallelism and recommend 3-5 max. (2) Add sleep/delay between WebFetch calls in batch mode. (3) Add exponential backoff for 429 (rate limit) responses.

## Performance Bottlenecks

**Grep-Based Report Parsing is O(n*m) for n Applications:**
- Problem: `analyze-patterns.mjs` reads all reports sequentially and regexes each one to extract archetype/score/gaps (lines 80-166). With 100+ evaluations, this means 100+ file reads + 100+ regex passes. No caching, no indexing.
- Files: `analyze-patterns.mjs:79-166`, called from `modes/patterns.md`
- Cause: Reports are .md files (human readable) but regex parsing is brittle and slow. No structured index.
- Improvement path: (1) Add optional structured metadata file (e.g., `reports/.index.json`) with extracted data, updated on each new report. (2) Cache parsed reports in memory during a single analysis run. (3) For large workloads (100+ entries), consider SQLite or JSON index to avoid repeated file I/O.

**Merge-Tracker Reads Entire applications.md on Every Invocation:**
- Problem: `merge-tracker.mjs` parses all existing entries line-by-line on every run (lines 188-201), then searches for duplicates with O(n) fuzzy matching (line 257-261). With 500+ applications, this is slow.
- Files: `merge-tracker.mjs:188-261`
- Cause: No index of existing entries. Every merge operation rescans the entire file.
- Improvement path: (1) If applications.md grows beyond 200 entries, add an optional `.index.json` side-file with company+role normalized hashes for O(1) duplicate detection. (2) Update the index on each merge operation.

**Verify-Pipeline Full Scan on Every Run:**
- Problem: `verify-pipeline.mjs` reads entire applications.md and all reports (lines 56-134) on every health check. With 500+ entries, this means reading hundreds of files.
- Files: `verify-pipeline.mjs:56-179`
- Cause: No incremental checking. Designed for small datasets.
- Improvement path: (1) Cache last verification timestamp in `.verify-cache.json`. (2) Only check entries modified since last run. (3) Warn if cache is stale (> 7 days).

## Fragile Areas

**Auto-Pipeline JD Extraction Relies on Heuristics:**
- Files: `modes/auto-pipeline.md:8-18`, `modes/pipeline.md:35-58`, `batch/batch-prompt.md:44-49`
- Why fragile: Multiple fallback methods (Playwright → WebFetch → WebSearch) with no guaranteed success. If Playwright times out and WebFetch fails on a dynamic site, WebSearch may return a cached/stale JD from 3 months ago.
- Safe modification: (1) Before relying on auto-extraction, always test the URL manually in Playwright first. (2) If a URL fails extraction, mark it with status `skipped_unavailable` and move on — don't retry the same URL repeatedly. (3) Document any URLs that consistently fail so they can be manually handled.
- Test coverage: Unit tests missing for JD extraction chain (no test files found). Recommend: add manual test cases for known tricky sites (Workday, Greenhouse with 2FA, PDFs, login-behind JDs).

**Batch State Recovery After Crash:**
- Files: `batch/batch-runner.sh:127-274`, `batch/batch-prompt.md:350-370`
- Why fragile: If the orchestrator node process dies mid-batch, `batch/batch-state.tsv` is left in an inconsistent state. On restart, recovery logic must detect partial runs and continue correctly.
- Safe modification: (1) Always run `node verify-pipeline.mjs` after a batch failure to detect duplicate entries. (2) Use `--dry-run` first to see what would be merged. (3) Before restarting a crashed batch, manually inspect `batch/batch-state.tsv` to understand what completed.
- Test coverage: No integration tests for crash recovery. Recommend: add test cases for interrupted batch (e.g., kill process midway, restart, verify no duplicates).

**Tracker Additions Ordering Depends on File Names:**
- Files: `merge-tracker.mjs:217-222`
- Why fragile: TSV files in `batch/tracker-additions/` are processed in sorted filename order (numeric prefix). If a file is named `99-company.tsv` but should be processed after `100-other.tsv`, the sort will process 99 first, causing wrong report number assignments.
- Safe modification: (1) Always use leading zeros for numeric prefixes (e.g., `001-`, `010-`, `100-`). (2) Prefer UUIDs or timestamps if deterministic order is critical. (3) Document filename format in batch prompt.
- Test coverage: No tests for filename sorting edge cases. Recommend: add test with out-of-order filenames (e.g., `10-`, `2-`, `100-`) to verify sorting behavior.

**Profile.yml Schema Has No Validation:**
- Files: `config/profile.example.yml`, `batch/batch-prompt.md:13-27`
- Why fragile: batch-prompt.md expects certain keys (`full_name`, `email`, `location`, language modes) in profile.yml, but there's no schema validation. If a user deletes a key or misnames it, evaluations silently use missing/null values.
- Safe modification: (1) Before running batch, validate profile.yml has required keys. (2) Add schema validation to `cv-sync-check.mjs` (similar to check at line 40-46). (3) Fail fast with clear error if required fields are missing.
- Test coverage: No schema validation tests found. Recommend: add test cases for missing/invalid profile.yml fields.

## Scaling Limits

**File-Based Tracker Not Suitable Beyond ~1000 Entries:**
- Current capacity: applications.md as markdown table works fine for 100-300 entries. Parsing time is linear but acceptable.
- Limit: At 1000+ entries, markdown table parsing becomes slow, deduplication fuzzy matching is O(n²), and manual editing is unwieldy.
- Scaling path: (1) For 300-500 entries, optimize with `.index.json` caching. (2) For 500+, migrate to lightweight SQLite or JSON Lines format while maintaining markdown export for readability. (3) Update merge-tracker.mjs, verify-pipeline.mjs, analyze-patterns.mjs to work with both formats.

**Batch Processing Parallelism Limited by Playwright:**
- Current capacity: Modes recommend batches of 3-5 workers in parallel (scan.md:57-58). Shared Playwright browser instance can't handle 10+ concurrent navigations.
- Limit: Beyond 5 parallel workers, Playwright timeouts increase exponentially or hang the browser.
- Scaling path: (1) Document hard limit of 5 max workers. (2) If batch needs to handle 100+ URLs, use sequential + batching: process 5-10 URLs per batch, commit, then start next batch. (3) Consider Playwright pool manager for better concurrency (may require refactoring worker architecture).

**Report Directory Can Exceed File System Limits:**
- Current capacity: With 1-2 reports per day, `reports/` directory reaches 10K files in ~14 years, which is fine for modern filesystems but impacts listing performance.
- Limit: At 100K+ files, `ls reports/` becomes slow, and backup/sync tools struggle.
- Scaling path: (1) Organize reports by year/month: `reports/2026/04/001-company.md` instead of flat `001-company.md`. (2) Update report filename template and links in tracker. (3) Add archive script to move old reports to `reports/.archive/`.

## Dependencies at Risk

**Playwright Version Pinning:**
- Risk: `package.json` depends on Playwright (exact version not shown in code, but implied). If Playwright introduces breaking changes in major version, modes may need updating.
- Impact: Browser API changes, new timeouts, or changed error messages could break JD extraction and offer verification.
- Migration plan: (1) Pin to current major version (e.g., `^1.40.0`). (2) Test each new major version in a sandbox before upgrading. (3) Document which Playwright APIs are used (`browser_navigate`, `browser_snapshot`) so breaking changes are easy to spot.

**Node.js Version Compatibility:**
- Risk: `.mjs` files assume Node 14+. Older Node versions lack ESM support.
- Impact: User with Node 12 would get confusing error messages.
- Migration plan: (1) Add `.nvmrc` file specifying minimum Node version. (2) Add check to update-system.mjs or cv-sync-check.mjs to warn if Node version is too old. (3) Document required Node version in README.

## Missing Critical Features

**No Automated Duplicate Detection in PDF Generation:**
- Problem: If user pastes the same URL twice, generates PDFs for both, no warning is issued. Two identical PDFs are created with different report numbers.
- Blocks: Batch efficiency — time wasted re-evaluating duplicate URLs.
- Fix approach: (1) Add duplicate-URL check in auto-pipeline before starting evaluation. (2) Store `scan-history.tsv` as record of all evaluated URLs. (3) If URL is in history, warn user and ask to confirm re-evaluation.

**No Rollback Mechanism for Tracker Merges:**
- Problem: If `merge-tracker.mjs` corrupts applications.md (e.g., due to column swap bug), there's no undo.
- Blocks: User must manually restore from git or backup.
- Fix approach: (1) Before merging, create backup: `cp applications.md applications.md.backup-$(date)`. (2) Add `--rollback-last` option to merge-tracker.mjs to restore from backup. (3) Keep 5-10 rolling backups.

**No Scheduled/Recurring Scans:**
- Problem: User must manually run `/career-ops scan` every N days. No built-in scheduler.
- Blocks: Job opportunities can be missed if user forgets to scan.
- Fix approach: (1) Document cron job setup in README. (2) Add optional Node.js scheduler module (node-schedule) to enable recurring scans. (3) Add `/career-ops scan --schedule 3d` to set up recurring scans.

## Test Coverage Gaps

**Untested Area: Report Number Generation and Deduplication:**
- What's not tested: Concurrent report number allocation, recovery after number collision, correct handling of missing/skipped report numbers.
- Files: `batch/batch-prompt.md:35-40`, merge-tracker.mjs, batch-runner.sh (number allocation logic)
- Risk: Silent collisions leading to overwritten reports.
- Priority: High — this is a data-critical operation. Recommend: unit tests for report number allocation logic.

**Untested Area: Playwright Timeout and Fallback Chain:**
- What's not tested: Behavior when Playwright times out, whether fallback to WebFetch is triggered, whether WebSearch is attempted if both fail.
- Files: `modes/pipeline.md`, `modes/scan.md`, `batch/batch-prompt.md`
- Risk: User hangs waiting for evaluation to complete.
- Priority: High — impacts user experience. Recommend: integration tests with mock timeout scenarios.

**Untested Area: Tracker Merge with Column Swaps:**
- What's not tested: Heuristic detection in merge-tracker.mjs (lines 136-158) with various edge cases (malformed TSVs, multiple swapped columns, DUP/N/A values).
- Files: `merge-tracker.mjs:102-179`
- Risk: Silent data corruption from incorrect column detection.
- Priority: High — data integrity. Recommend: unit tests with known swapped/correct TSV formats, verify correct score/status assignment.

**Untested Area: File System Locking and Concurrent Batch Runs:**
- What's not tested: Two batch jobs running on same machine simultaneously, writing to same batch-state.tsv, applications.md, reports/ directory.
- Files: `batch/batch-runner.sh`, `merge-tracker.mjs`, `generate-pdf.mjs`
- Risk: Corrupted state files, duplicate reports, skipped entries.
- Priority: Medium — depends on user behavior (concurrent batches unlikely in normal single-user workflow, but possible in teams or automation scenarios).

**Untested Area: Update System Safety (USER_PATHS Protection):**
- What's not tested: Whether update-system.mjs correctly prevents updating user-layer files (cv.md, profile.yml, data/, reports/).
- Files: `update-system.mjs:72-86, 219-239`
- Risk: User data loss if USER_PATHS list is incomplete or validation logic has bugs.
- Priority: High — security-critical. Recommend: unit tests with simulated file updates, verify user files are untouched.

---

*Concerns audit: 2026-04-09*
