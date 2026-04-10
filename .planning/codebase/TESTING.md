# Testing Patterns

**Analysis Date:** 2026-04-09

## Test Framework

**Runner:**
- Custom test suite: `test-all.mjs` (Node.js native, no external test framework)
- No Jest, Vitest, Mocha, or other test runners installed
- Tests run via `npm run test` (if defined) or `node test-all.mjs`

**Assertion Library:**
- No assertion library (Chai, Jest, etc.)
- Manual assertions using simple conditionals
- Track results with counters: `passed++`, `failed++`, `warnings++`

**Run Commands:**
```bash
node test-all.mjs           # Run all tests
node test-all.mjs --quick   # Skip dashboard build (faster)
npm run doctor              # Setup validation (prereq check)
npm run verify              # Pipeline integrity check
npm run update:check        # Update system check
npm run sync-check          # CV sync validation
```

## Test File Organization

**Location:**
- Single comprehensive test file: `test-all.mjs` at project root
- Per-script validation tests: `doctor.mjs`, `verify-pipeline.mjs`, `normalize-statuses.mjs`, etc.
- Manual test fixture: `examples/ats-normalization-test.md` for regression testing

**Naming:**
- Test scripts use descriptive names: `test-all.mjs`, `verify-pipeline.mjs`, `dedup-tracker.mjs`
- Fixture file: `ats-normalization-test.md` documents expected transformations

**Structure:**
```
career-ops/
├── test-all.mjs                      # Comprehensive test suite
├── doctor.mjs                         # Setup prerequisites check
├── verify-pipeline.mjs                # Data integrity validation
├── normalize-statuses.mjs             # Status canonicalization + validation
├── dedup-tracker.mjs                  # Duplicate detection test
├── merge-tracker.mjs                  # Merge validation
├── examples/
│   └── ats-normalization-test.md      # Regression fixture
└── .planning/codebase/
    └── TESTING.md                      # This file
```

## Test Structure

**Suite Organization:**
```javascript
// test-all.mjs: Grouped sections with descriptive headers
console.log('1. Syntax checks');
console.log('2. Script execution (graceful on empty data)');
console.log('3. Dashboard build');
console.log('4. Data contract validation');
console.log('5. Personal data leak check');
console.log('6. Absolute path check');
console.log('7. Mode file integrity');
console.log('8. CLAUDE.md integrity');
console.log('9. Version file');
```

**Patterns:**
- Setup: Define constants (`APPS_FILE`, `CANONICAL_STATES`), helper functions (`parseAppLine()`, `normalizeStatus()`)
- Test loop: Iterate collections with manual checks
- Assertion: Compare actual vs expected with if-else branches
- Teardown: Print summary with counts and exit code

**Example from test-all.mjs:**
```javascript
let passed = 0;
let failed = 0;
let warnings = 0;

function pass(msg) { console.log(`  ✅ ${msg}`); passed++; }
function fail(msg) { console.log(`  ❌ ${msg}`); failed++; }
function warn(msg) { console.log(`  ⚠️  ${msg}`); warnings++; }

const mjsFiles = readdirSync(ROOT).filter(f => f.endsWith('.mjs'));
for (const f of mjsFiles) {
  const result = run(`node --check ${f}`);
  if (result !== null) {
    pass(`${f} syntax OK`);
  } else {
    fail(`${f} has syntax errors`);
  }
}
```

## Validation Patterns

**Script Execution:**
- Each script run in isolation via `execSync()` with timeout
- Allowlist of scripts that are expected to fail on empty repo: `cv-sync-check.mjs` (returns exit 1 without cv.md)
- Track results in `passed`, `failed`, `warnings` counters

**Data Contract Validation:**
- Check system files exist: `modes/_shared.md`, `CLAUDE.md`, `VERSION`, `.claude/skills/career-ops/SKILL.md`
- Confirm user files are gitignored: `config/profile.yml`, `modes/_profile.md`, `portals.yml`
- Verify file format (semantic validation): `VERSION` matches `/^\d+\.\d+\.\d+$/`

**Personal Data Leak Check:**
- Grep for author names: `'Santiago'`, `'santifer.io'`, `'hi@santifer.io'`, etc.
- Scan code files with extensions: `['md', 'yml', 'html', 'mjs', 'sh', 'go', 'json']`
- Allow known safe files: `README.md`, `LICENSE`, `CITATION.cff`, `CONTRIBUTING.md`, `package.json`
- Exit with warning if leaks found (non-fatal)

**Pipeline Integrity:**
- Syntax check: `node --check {script}.mjs`
- Status validation: All statuses in `applications.md` must be canonical or have aliases
- Duplicate detection: Group by normalized company + fuzzy role match
- File references: All report links must point to existing files
- Score format: Must match `/^\d+\.?\d*\/5$/` or `N/A` or `DUP`

## Mocking

**Framework:** None (no external mocking library)

**Patterns:**
- Environment isolation: Set `DRY_RUN` flag to skip destructive operations
- File system: Use `existsSync()` to check preconditions before operations
- Data stubs: Return empty arrays/objects when data missing: `return []` for no entries
- Fake data: Parse test markdown fixtures directly from `examples/` directory

**Example from merge-tracker.mjs:**
```javascript
const DRY_RUN = process.argv.includes('--dry-run');

if (DRY_RUN) {
  console.log('[DRY RUN] Would have written:', newPath);
} else {
  writeFileSync(newPath, content, 'utf-8');
}
```

**What to Mock:**
- File I/O: Check with `existsSync()` before reading/writing
- Process execution: Catch errors with try-catch, return null on failure
- Playwright navigation: Wrap in try-catch, return structured error result

**What NOT to Mock:**
- File system: Real read/write to test actual data transformation
- Playwright browser: Always launch real browser for liveness checks (no stub)
- Command execution: Real Node.js --check syntax validation

## Fixtures and Factories

**Test Data:**
```markdown
# examples/ats-normalization-test.md

| Name | Codepoint | Sample line | Converts to |
|------|-----------|-------------|-------------|
| Em-dash | U+2014 | Built and sold a SaaS — now shipping AI in production. | Built and sold a SaaS - now shipping AI in production. |
| En-dash | U+2013 | 2020–2024 at Acme Corp. | 2020-2024 at Acme Corp. |
```

**Location:**
- `examples/` directory for reference data and test fixtures
- Markdown format for human readability
- Inline fixtures in test scripts for small data sets

**Factory Pattern:**
- Helper functions generate test objects: `parseAppLine()`, `parseReport()`
- Reusable across test scripts and main logic
- Located at top of scripts before main test loop

Example from verify-pipeline.mjs:
```javascript
function parseScore(s) {
  const m = s.replace(/\*\*/g, '').match(/([\d.]+)/);
  return m ? parseFloat(m[1]) : 0;
}

function parseAppLine(line) {
  const parts = line.split('|').map(s => s.trim());
  if (parts.length < 9) return null;
  const num = parseInt(parts[1]);
  if (isNaN(num)) return null;
  return { num, date: parts[2], company: parts[3], role: parts[4], ... };
}
```

## Coverage

**Requirements:** None enforced (no coverage tool configured)

**Focus Areas Tested:**
- Syntax: All `.mjs` files must parse without errors
- Data integrity: applications.md must have canonical statuses, no broken links
- Personal data: No author/company secrets in code files
- System files: All required modes, templates, documentation must exist
- Preconditions: Node.js >= 18, Playwright installed, cv.md/profile.yml/portals.yml ready

**Gaps:**
- No unit tests for helper functions (normalize*, parse*, classify*)
- No integration tests for end-to-end workflows
- No coverage metrics
- No automated regression detection for UI changes (manual with `ats-normalization-test.md`)

## Test Types

**Unit Tests:**
- Scope: Helper functions in isolation
- Approach: None (functions tested implicitly through script execution)
- Recommendation: Add unit tests for normalization functions if they change

**Integration Tests:**
- Scope: Script execution with real data
- Approach: `test-all.mjs` runs each script with empty or minimal data
- Pattern: Run script, check exit code and console output

**E2E Tests:**
- Framework: Playwright-based liveness checks (`check-liveness.mjs`)
- Approach: Launch real browser, navigate to job URLs, detect active/expired status
- Example:
```bash
node check-liveness.mjs "https://example.com/jobs/123"
# ✅ active     https://example.com/jobs/123
# Results: 1 active  0 expired  0 uncertain
```

## Common Patterns

**Async Testing:**
```javascript
async function main() {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();
  
  for (const url of urls) {
    const { result, reason } = await checkUrl(page, url);
    console.log(`${icon} ${result.padEnd(10)} ${url}`);
  }
  
  await browser.close();
}

main().catch(err => {
  console.error('Fatal:', err.message);
  process.exit(1);
});
```

**Error Testing:**
```javascript
// Pattern: Try-catch with structured error response
async function checkUrl(page, url) {
  try {
    const response = await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 15000 });
    if (response?.status() === 404) {
      return { result: 'expired', reason: 'HTTP 404' };
    }
    // ... more checks
  } catch (err) {
    return { result: 'expired', reason: `navigation error: ${err.message.split('\n')[0]}` };
  }
}

// Pattern: Early exit with validation
function checkDependencies() {
  if (!existsSync(join(projectRoot, 'node_modules'))) {
    return {
      pass: false,
      label: 'Dependencies not installed',
      fix: 'Run: npm install',
    };
  }
  return { pass: true, label: 'Dependencies installed' };
}
```

**Status Validation:**
```javascript
// Bilingual alias mapping with fallback
const ALIASES = {
  'evaluada': 'Evaluated',
  'aplicado': 'Applied',
  'rechazado': 'Rejected',
  // ... more aliases
};

function validateStatus(status) {
  const clean = status.replace(/\*\*/g, '').trim();
  const lower = clean.toLowerCase();
  
  if (CANONICAL_STATES.includes(lower)) return clean;
  if (aliases[lower]) return aliases[lower];
  
  console.warn(`⚠️  Non-canonical status "${status}" → defaulting to "Evaluated"`);
  return 'Evaluated';
}
```

**Dry Run Pattern:**
```javascript
const DRY_RUN = process.argv.includes('--dry-run');

if (DRY_RUN) {
  console.log('[DRY RUN] Would have written:', filePath);
} else {
  writeFileSync(filePath, content, 'utf-8');
}
```

---

*Testing analysis: 2026-04-09*
