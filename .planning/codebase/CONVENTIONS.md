# Coding Conventions

**Analysis Date:** 2026-04-09

## Naming Patterns

**Files:**
- Kebab-case with `.mjs` extension: `generate-pdf.mjs`, `verify-pipeline.mjs`, `check-liveness.mjs`
- Descriptive action verbs: `merge-tracker.mjs`, `dedup-tracker.mjs`, `normalize-statuses.mjs`
- Config files in YAML: `profile.yml`, `portals.yml`, states files

**Functions:**
- camelCase for function names: `checkNodeVersion()`, `parseTracker()`, `classifyOutcome()`
- Action verbs at start: `normalize*()`, `parse*()`, `check*()`, `verify*()`, `extract*()`
- Helper functions prefixed with action: `normalizeCompany()`, `normalizeStatus()`, `parseAppLine()`

**Variables:**
- camelCase for local variables: `entries`, `enriched`, `dryRun`, `minThreshold`
- SCREAMING_SNAKE_CASE for constants: `CAREER_OPS`, `APPS_FILE`, `CANONICAL_STATES`, `STATUS_RANK`, `MIN_THRESHOLD`
- Descriptive names reflecting content: `applications.md`, `applications`, `tracker`, `enriched`

**Types/Objects:**
- Lowercase object literals: `{ num, date, company, role, score, status, pdf, report, notes }`
- Map variable names end with "Map": `companyRoleMap`, `archetypeMap`, `remoteMap`, `blockerCounts`
- Array names plural: `entries`, `projects`, `checks`, `urls`, `leakPatterns`

## Code Style

**Formatting:**
- No linter configured (ESLint/Prettier not installed)
- Manual enforcement: 2-space indentation throughout
- Comments use `//` for single lines and `/** */` for JSDoc blocks
- String interpolation via template literals: `` `${variable}` ``

**Linting:**
- Not enforced by tooling
- No `.eslintrc` or `.prettierrc` files
- Code quality maintained through PR review (see `test-all.mjs` for validation rules)

## Import Organization

**Order:**
1. Shebang (`#!/usr/bin/env node`)
2. JSDoc file header comment (purpose, usage, examples)
3. Core Node.js modules (`fs`, `path`, `child_process`, `url`)
4. Third-party packages (`playwright`, `yaml`)
5. No relative imports within codebase (monolithic scripts, no modules)

**Path Aliases:**
- None used — each `.mjs` script is standalone
- Uses `fileURLToPath()` + `dirname()` to find project root from `import.meta.url`
- Pattern: `const __dirname = dirname(fileURLToPath(import.meta.url))`

**Example:**
```javascript
#!/usr/bin/env node
/**
 * analyze-patterns.mjs — Rejection Pattern Detector for career-ops
 * 
 * Run: node analyze-patterns.mjs          (JSON to stdout)
 *      node analyze-patterns.mjs --summary (human-readable table)
 */

import { readFileSync, existsSync } from 'fs';
import { join, dirname } from 'path';
import { fileURLToPath } from 'url';

const CAREER_OPS = dirname(fileURLToPath(import.meta.url));
```

## Error Handling

**Patterns:**
- Try-catch blocks for async operations and Playwright navigation
- Early returns for validation failures
- Graceful degradation: missing files log warning, script continues
- Process exit codes: `0` for success, `1` for failure

**Example:**
```javascript
async function checkUrl(page, url) {
  try {
    const response = await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 15000 });
    const status = response?.status() ?? 0;
    if (status === 404 || status === 410) {
      return { result: 'expired', reason: `HTTP ${status}` };
    }
    // ... more checks
  } catch (err) {
    return { result: 'expired', reason: `navigation error: ${err.message.split('\n')[0]}` };
  }
}

main().catch(err => {
  console.error('Fatal:', err.message);
  process.exit(1);
});
```

**Status/Outcome normalization:**
- Bilingual support (English + Spanish) via aliases map in `verify-pipeline.mjs`, `merge-tracker.mjs`, etc.
- Aliases for common status variations: `'evaluada'` → `'Evaluated'`, `'aplicado'` → `'Applied'`
- Invalid statuses default to `'Evaluated'` with warning log

## Logging

**Framework:** `console` (no logging library)

**Patterns:**
- `console.log()` for output and progress
- `console.warn()` for non-fatal issues: `⚠️  Non-canonical status...`
- `console.error()` for fatal errors: `❌ ...` or `Fatal: ...`
- Emoji status indicators: `✅`, `❌`, `⚠️`, `🧪`, `📊`, `🟢`, `🟡`, `🔴`
- Formatted tables using `padEnd()` and `padStart()` for alignment
- Dividers: `'='.repeat(50)` and `'-'.repeat(40)` for visual structure

**Example:**
```javascript
function pass(msg) { console.log(`  ✅ ${msg}`); passed++; }
function fail(msg) { console.log(`  ❌ ${msg}`); failed++; }
function warn(msg) { console.log(`  ⚠️  ${msg}`); warnings++; }

// In output:
console.log(`  ${status.padEnd(15)} ${String(funnel[status]).padStart(3)} (${pct}%)`);
```

## Comments

**When to Comment:**
- Every `.mjs` file starts with JSDoc header block explaining purpose and usage
- Complex regex patterns get inline comments explaining what they match
- Business logic justifying unusual patterns (e.g., "Aplicado > Rechazado because active application > terminal state")
- Function boundaries with `// ---` separator lines in longer scripts

**JSDoc/TSDoc:**
- Used for file-level documentation only
- Format: `/** purpose... */` at top of file
- No per-function JSDoc (functions are simple and self-documenting)

**Example:**
```javascript
/**
 * analyze-patterns.mjs — Rejection Pattern Detector for career-ops
 *
 * Parses applications.md + all linked reports, extracts dimensions
 * (archetype, seniority, remote, gaps, scores), classifies outcomes,
 * and outputs structured JSON with actionable patterns.
 *
 * Run: node analyze-patterns.mjs          (JSON to stdout)
 *      node analyze-patterns.mjs --summary (human-readable table)
 *      node analyze-patterns.mjs --min-threshold 3
 */

// --- CLI args ---
const args = process.argv.slice(2);

// --- Status normalization (mirrors verify-pipeline.mjs) ---
const ALIASES = { ... };
```

## Function Design

**Size:**
- Helper functions: 5-20 lines (normalize, parse, classify utilities)
- Main functions: 30-100 lines (includes setup, loops, output)
- Longer scripts split into logical sections with `// --- SECTION NAME ---` dividers

**Parameters:**
- Minimal parameters: functions take 1-2 args, use closure for context
- Pass objects for multiple related values: `{ num, date, company, role, score, status }`
- Command-line parsing via `process.argv` at module level

**Return Values:**
- Early return pattern for validation failures
- Consistent object shapes: `{ pass: true, label: '...' }` or `{ result: 'active', reason: '...' }`
- Maps and arrays for aggregated results

**Example:**
```javascript
function classifyOutcome(status) {
  const s = normalizeStatus(status);
  if (['interview', 'offer', 'responded', 'applied'].includes(s)) return 'positive';
  if (['rejected', 'discarded'].includes(s)) return 'negative';
  if (['skip'].includes(s)) return 'self_filtered';
  return 'pending';
}

function parseAppLine(line) {
  const parts = line.split('|').map(s => s.trim());
  if (parts.length < 9) return null;
  const num = parseInt(parts[1]);
  if (isNaN(num) || num === 0) return null;
  return { num, date: parts[2], company: parts[3], role: parts[4], ... };
}
```

## Module Design

**Exports:**
- No exports — each `.mjs` file is executable script with `#!/usr/bin/env node`
- Main logic in `async function main()` or direct `const result = analyze()`
- Run via: `node script.mjs` with CLI args parsed from `process.argv`

**Standalone Scripts:**
- Each script is self-contained (no require/import of other scripts)
- Duplicated helper functions across scripts (e.g., `normalizeStatus()`, `parseAppLine()`)
- Intentional duplication over shared modules to keep scripts portable

---

*Convention analysis: 2026-04-09*
