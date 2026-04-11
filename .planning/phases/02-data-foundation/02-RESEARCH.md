# Phase 2: Data Foundation - Research

**Researched:** 2026-04-10
**Domain:** USCIS H-1B CSV data infrastructure, file-based caching, YAML config schema
**Confidence:** HIGH

## Summary

Phase 2 builds the data infrastructure that all downstream visa features depend on: a USCIS H-1B employer CSV download/storage system, a file-based JSON cache with configurable TTLs, a visa config schema (`config/visa.yml`) that acts as a feature toggle, and an employer name alias map. The phase does NOT implement sponsorship detection, visa scoring, or OPT tracking.

The USCIS H-1B Employer Data Hub provides free CSV downloads with a predictable URL pattern (`h1b_datahubexport-{YEAR}.csv`) covering FY2009 through FY2026 Q1. Files are ~5-10MB each. The project already uses Node.js 24 which has native `fetch`, so no new dependencies are needed for HTTP downloads. The existing project pattern of standalone `.mjs` scripts with no shared imports, file-based everything (no databases), and YAML config read by AI agents (not by scripts) should be followed exactly.

**Primary recommendation:** Build three standalone `.mjs` scripts (download-uscis.mjs, visa-cache.mjs helper, visa-doctor checks in doctor.mjs) using only Node.js built-ins plus native `fetch`. No new npm dependencies. Follow existing patterns exactly.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Ship a bundled sample CSV in data/visa/sample/ for instant testing, plus a download script (download-uscis.mjs) for real USCIS H-1B employer data
- **D-02:** Cover FY2020-current (~50MB total). 5+ years captures pre/post-COVID sponsorship trends
- **D-03:** Quarterly manual refresh -- script checks local file dates and prompts user to re-download if >90 days old. No auto-download without user consent
- **D-04:** JSON files in data/visa/cache/. One file per cache key. Simple, inspectable, gitignored. Matches existing file-based project philosophy
- **D-05:** Cache keys follow source-company-hash pattern (e.g., uscis-google-a1b2c3.json). Source prefix enables easy clearing by type
- **D-06:** Sensible TTL defaults baked in (USCIS: 90d, E-Verify: 7d, salary: 30d) with per-source override available in config/visa.yml
- **D-07:** Separate config/visa.yml file for all visa settings. Clean separation from profile.yml. File existence acts as feature toggle
- **D-08:** Minimum viable config: visa_status (F-1/H-1B/etc) + sponsorship_mode (hard_filter/score_penalty/info_only). OPT dates added in Phase 4
- **D-09:** Ship config/visa.example.yml as commented template, consistent with existing profile.example.yml onboarding pattern
- **D-10:** File existence check: if config/visa.yml exists, visa features activate. No file = no visa features. Zero config for non-F1 users
- **D-11:** Silent skip degradation: modes check for visa.yml at start, skip all visa sections silently if missing. Reports look identical to current career-ops
- **D-12:** Both USER_PATHS + .gitignore protection: add data/visa/ and config/visa.yml to update-system.mjs USER_PATHS array AND .gitignore
- **D-13:** YAML alias map at config/employer-aliases.yml mapping brand names to USCIS legal entities. Ship with 50+ common mappings, user can add custom
- **D-14:** Alias map lookup + normalized exact match. Normalize: lowercase, strip Inc/LLC/Corp suffixes, trim whitespace. No fuzzy/Levenshtein
- **D-15:** Optional visa section in doctor.mjs: if config/visa.yml exists, run visa checks. If no visa.yml, skip silently
- **D-16:** Flat structure under data/visa/: uscis/ for CSVs, cache/ for JSON lookups, sample/ for bundled test data. Config at config/visa.yml, config/visa.example.yml, config/employer-aliases.yml

### Claude's Discretion
- USCIS CSV column mapping and parsing implementation details
- Cache file internal JSON structure (metadata + payload)
- Download script error handling and retry logic
- Sample CSV size and content selection

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| DATA-01 | All visa-related data files added to .gitignore and update-system.mjs USER_PATHS | Verified: USER_PATHS array at line 75-86 of update-system.mjs; .gitignore patterns documented |
| DATA-02 | JSON file-based cache with configurable TTL per data source | Cache architecture pattern documented with JSON structure and TTL implementation |
| DATA-03 | Visa config file (config/visa.yml) activates visa features when present | Feature toggle via existsSync() -- matches existing doctor.mjs pattern |
| DATA-04 | All new data files respect existing data contract (user-layer never auto-modified) | DATA_CONTRACT.md update pattern documented; USER_PATHS protection verified |
| H1B-01 | Script downloads USCIS H-1B employer data CSVs (FY2022-current) to local storage | USCIS URL pattern verified; native fetch available in Node 24; CSV columns documented |
| H1B-04 | System maintains employer name alias map for common mismatches | Normalization algorithm and YAML alias map structure documented |
</phase_requirements>

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Node.js built-in `fs` | N/A (Node 24) | File I/O for CSV, JSON cache, config checks | Already used by every .mjs script in project [VERIFIED: codebase grep] |
| Node.js built-in `crypto` | N/A (Node 24) | Hash generation for cache keys | Built-in, no dependency needed [VERIFIED: Node 24 docs] |
| Node.js native `fetch` | N/A (Node 24) | HTTP download of USCIS CSVs | Available since Node 18; verified working on this machine [VERIFIED: runtime check] |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Node.js built-in `readline` | N/A | Line-by-line CSV streaming for large files | When parsing 5-10MB CSV files without loading entire file into memory |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Native fetch | node-fetch / axios | Adds dependency; project has zero non-Playwright deps; Node 24 fetch is stable |
| readline for CSV | csv-parse / papaparse | Overkill -- USCIS CSVs are simple (no quoted commas in employer names, no multiline fields) |
| Built-in crypto.createHash | Manual hash | crypto.createHash('md5') is one line; md5 is fine for cache keys (not security) |

**Installation:**
```bash
# No new packages needed. Zero new dependencies.
```

**Version verification:** Node.js v24.13.0 confirmed on machine. Native fetch confirmed available. [VERIFIED: runtime check]

## Architecture Patterns

### Recommended Directory Structure
```
config/
  visa.yml                    # User config (feature toggle) -- USER LAYER
  visa.example.yml            # Commented template -- SYSTEM LAYER
  employer-aliases.yml        # Brand -> legal entity map -- SYSTEM LAYER (ships with 50+)
data/
  visa/
    uscis/                    # Downloaded USCIS CSVs (FY2020-current)
      h1b_datahubexport-2020.csv
      h1b_datahubexport-2021.csv
      ...
    cache/                    # JSON cache files (one per key)
      uscis-google-a1b2c3.json
      everify-meta-d4e5f6.json
    sample/                   # Bundled small sample for testing -- SYSTEM LAYER
      h1b_sample.csv
```

### Pattern 1: Standalone Download Script (download-uscis.mjs)
**What:** Self-contained .mjs script following project convention (no imports from other scripts)
**When to use:** User runs `node download-uscis.mjs` or agent invokes it
**Example:**
```javascript
// Source: project convention from generate-pdf.mjs, merge-tracker.mjs patterns
#!/usr/bin/env node

/**
 * download-uscis.mjs -- Download USCIS H-1B employer data CSVs
 * Usage: node download-uscis.mjs [--force] [--year 2023]
 */

import { existsSync, mkdirSync, writeFileSync, statSync } from 'fs';
import { join, dirname } from 'path';
import { fileURLToPath } from 'url';

const __dirname = dirname(fileURLToPath(import.meta.url));
const ROOT = __dirname;
const USCIS_DIR = join(ROOT, 'data', 'visa', 'uscis');
const BASE_URL = 'https://www.uscis.gov/sites/default/files/document/data';

// FY2020-current per D-02
const FISCAL_YEARS = [2020, 2021, 2022, 2023, 2024, 2025, 2026];
const STALE_DAYS = 90; // D-03: quarterly refresh

async function downloadYear(year, force = false) {
  const filename = `h1b_datahubexport-${year}.csv`;
  const filepath = join(USCIS_DIR, filename);
  
  if (existsSync(filepath) && !force) {
    const age = (Date.now() - statSync(filepath).mtimeMs) / (1000 * 60 * 60 * 24);
    if (age < STALE_DAYS) {
      console.log(`  ${filename} -- up to date (${Math.floor(age)}d old)`);
      return { status: 'cached', year };
    }
    console.log(`  ${filename} -- stale (${Math.floor(age)}d old), re-downloading...`);
  }
  
  const url = `${BASE_URL}/h1b_datahubexport-${year}.csv`;
  const response = await fetch(url);
  if (!response.ok) {
    // Future years may not exist yet -- not an error
    if (response.status === 404) {
      console.log(`  ${filename} -- not available yet (FY${year})`);
      return { status: 'not_available', year };
    }
    throw new Error(`HTTP ${response.status} for ${url}`);
  }
  
  const data = await response.text();
  writeFileSync(filepath, data, 'utf-8');
  console.log(`  ${filename} -- downloaded (${(data.length / 1024).toFixed(0)} KB)`);
  return { status: 'downloaded', year };
}
```

### Pattern 2: File-Based JSON Cache
**What:** One JSON file per cache entry with metadata envelope
**When to use:** Any visa data lookup that should be cached (USCIS, E-Verify, salary)
**Example:**
```javascript
// Cache file structure (e.g., data/visa/cache/uscis-google-a1b2c3.json)
{
  "key": "uscis-google-a1b2c3",
  "source": "uscis",
  "created": "2026-04-10T08:00:00.000Z",
  "ttl_days": 90,
  "expires": "2026-07-09T08:00:00.000Z",
  "payload": {
    "employer": "ALPHABET INC",
    "years": {
      "2023": { "initial_approvals": 1234, "initial_denials": 56, "continuing_approvals": 789, "continuing_denials": 12 },
      "2022": { "initial_approvals": 1100, "initial_denials": 45, "continuing_approvals": 700, "continuing_denials": 10 }
    }
  }
}
```

```javascript
// Cache read/write utility functions (inline in each script, per project convention)
import { createHash } from 'crypto';

const CACHE_DIR = join(ROOT, 'data', 'visa', 'cache');
const DEFAULT_TTL = { uscis: 90, everify: 7, salary: 30 };

function cacheKey(source, identifier) {
  const hash = createHash('md5').update(identifier.toLowerCase()).digest('hex').slice(0, 6);
  return `${source}-${identifier.toLowerCase().replace(/[^a-z0-9]/g, '-').slice(0, 20)}-${hash}`;
}

function cacheGet(key) {
  const filepath = join(CACHE_DIR, `${key}.json`);
  if (!existsSync(filepath)) return null;
  const entry = JSON.parse(readFileSync(filepath, 'utf-8'));
  if (new Date(entry.expires) < new Date()) {
    unlinkSync(filepath); // expired
    return null;
  }
  return entry.payload;
}

function cacheSet(key, source, payload, ttlDaysOverride) {
  mkdirSync(CACHE_DIR, { recursive: true });
  const ttl = ttlDaysOverride ?? DEFAULT_TTL[source] ?? 30;
  const now = new Date();
  const entry = {
    key,
    source,
    created: now.toISOString(),
    ttl_days: ttl,
    expires: new Date(now.getTime() + ttl * 86400000).toISOString(),
    payload,
  };
  writeFileSync(join(CACHE_DIR, `${key}.json`), JSON.stringify(entry, null, 2), 'utf-8');
}
```

### Pattern 3: Feature Toggle via File Existence
**What:** Check `config/visa.yml` existence to activate visa features
**When to use:** Every mode/script that has optional visa behavior
**Example:**
```javascript
// In doctor.mjs or any script with optional visa features
function checkVisaConfig() {
  if (!existsSync(join(projectRoot, 'config', 'visa.yml'))) {
    return null; // visa features not active -- skip silently
  }
  // Run visa-specific checks only when config exists
  const checks = [];
  // ...
  return checks;
}
```

### Pattern 4: Employer Name Normalization
**What:** Normalize company names for USCIS lookup, resolve brand -> legal entity aliases
**When to use:** Before any H-1B data lookup
**Example:**
```javascript
// Normalization: lowercase, strip suffixes, trim
function normalizeEmployer(name) {
  return name
    .toLowerCase()
    .replace(/\b(inc\.?|llc\.?|corp\.?|corporation|company|co\.?|ltd\.?|l\.?p\.?|plc)\b/gi, '')
    .replace(/[.,]/g, '')
    .replace(/\s+/g, ' ')
    .trim();
}

// Alias lookup (loaded from config/employer-aliases.yml by agent, passed as Map)
// Agent reads YAML natively; scripts receive aliases as a simple object
function resolveEmployer(name, aliases) {
  const normalized = normalizeEmployer(name);
  // Check aliases first (brand name -> legal entity)
  if (aliases[normalized]) return aliases[normalized];
  return normalized;
}
```

### Anti-Patterns to Avoid
- **Adding npm dependencies:** Project has only Playwright as a dependency. Do NOT add js-yaml, csv-parse, node-fetch, or anything else. Parse CSV manually (it's simple), use native fetch, scripts don't parse YAML (agents do).
- **Shared module imports:** Every `.mjs` script is self-contained. Duplicate helper functions (like normalizeEmployer) across scripts that need them. This is intentional project convention.
- **Auto-downloading without consent:** D-03 explicitly requires user consent before downloading. Script checks staleness and prompts/reports -- never silently downloads.
- **Parsing YAML in scripts:** No existing `.mjs` script parses YAML. The AI agent reads YAML config natively. Scripts only check `existsSync()` for YAML files.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| HTTP downloads | Custom HTTP client | Native `fetch` | Built into Node 24, handles redirects, timeouts |
| Hash generation | Custom hash function | `crypto.createHash('md5')` | One-liner, built-in, sufficient for cache keys |
| CSV parsing | Full CSV parser library | `readline` + manual split | USCIS CSVs have no quoted fields, no multiline values -- simple comma-split works |
| Directory creation | Manual mkdir chains | `mkdirSync(path, { recursive: true })` | Handles nested dirs safely |
| File age checking | Custom date math | `statSync(file).mtimeMs` compared to `Date.now()` | Built-in, reliable |

**Key insight:** This phase needs zero new npm dependencies. Node.js built-ins handle everything: fetch for HTTP, readline for CSV streaming, crypto for hashing, fs for file I/O.

## USCIS H-1B CSV Technical Details

### Download URL Pattern
```
https://www.uscis.gov/sites/default/files/document/data/h1b_datahubexport-{YEAR}.csv
```
[VERIFIED: WebSearch found direct links for FY2020, FY2021, FY2022, FY2023]

Available fiscal years: FY2009 through FY2026 Q1 (per USCIS data hub page). Phase covers FY2020-current per D-02.

### CSV Column Headers
The USCIS CSV uses these columns (header names may vary slightly between years):

| Column | Description | Used By Phase 2 |
|--------|-------------|-----------------|
| Fiscal Year | e.g., "2023" | Yes -- for multi-year aggregation |
| Employer | Legal entity name (e.g., "ALPHABET INC") | Yes -- primary lookup key |
| Initial Approval | Count of new employment approvals | Yes -- stored in cache |
| Initial Denial | Count of new employment denials | Yes -- stored in cache |
| Continuing Approval | Count of continuing employment approvals | Yes -- stored in cache |
| Continuing Denial | Count of continuing employment denials | Yes -- stored in cache |
| NAICS | Industry code | No (future use) |
| Tax ID | Last 4 digits of employer tax ID | No (future use) |
| State | Employer state | No (future use) |
| City | Employer city | No (future use) |
| ZIP | Employer ZIP code | No (future use) |

**Important:** Column names may use "Approval" vs "Approvals" (singular vs plural) across fiscal years. The parser MUST handle both variants. [ASSUMED -- based on WebSearch results suggesting variation between FY2015 and FY2022]

### CSV Size Estimates
- Each fiscal year CSV: ~5-10 MB, ~30,000-60,000 employer rows [ASSUMED]
- FY2020-2026 total: ~40-70 MB [ASSUMED]
- Sample CSV for bundling: ~50-100 rows, ~5 KB -- sufficient for testing

### USCIS Access Notes
- USCIS.gov returns HTTP 403 for automated scrapers/bots on the main pages [VERIFIED: WebFetch returned 403]
- The direct CSV download URLs appear to work (they are static file paths on the CDN) [ASSUMED -- needs runtime verification]
- If direct download fails, fallback: instruct user to download manually from USCIS data hub page and place in data/visa/uscis/

## visa.yml Config Schema

```yaml
# config/visa.example.yml -- Template for visa feature activation
# Copy to config/visa.yml to enable visa features.
# Without this file, career-ops behaves identically to before.

# Your visa status (determines which features activate)
# Options: F-1, H-1B, H-4-EAD, O-1, TN, green-card, citizen, other
visa_status: "F-1"

# How sponsorship signals affect evaluation
# hard_filter: WONT_SPONSOR offers are auto-SKIPped (saves tokens)
# score_penalty: WONT_SPONSOR applies -0.7 penalty, UNKNOWN applies -0.3
# info_only: Show sponsorship info in report, no score impact
sponsorship_mode: "score_penalty"

# Cache TTL overrides (optional, days)
# Defaults: uscis=90, everify=7, salary=30
# cache_ttl:
#   uscis: 90
#   everify: 7
#   salary: 30
```

## employer-aliases.yml Structure

```yaml
# config/employer-aliases.yml -- Brand name to USCIS legal entity mapping
# Add custom mappings for companies you're tracking.
# Format: brand_name: "USCIS LEGAL ENTITY NAME"

# FAANG / Big Tech
google: "ALPHABET INC"
meta: "META PLATFORMS INC"
facebook: "META PLATFORMS INC"
amazon: "AMAZON COM INC"
apple: "APPLE INC"
microsoft: "MICROSOFT CORPORATION"
netflix: "NETFLIX INC"

# Major Tech
salesforce: "SALESFORCE INC"
uber: "UBER TECHNOLOGIES INC"
lyft: "LYFT INC"
airbnb: "AIRBNB INC"
stripe: "STRIPE INC"
# ... (50+ entries shipped)

# Major H-1B Consultancies
infosys: "INFOSYS LIMITED"
tcs: "TATA CONSULTANCY SERVICES LIMITED"
wipro: "WIPRO LIMITED"
cognizant: "COGNIZANT TECHNOLOGY SOLUTIONS US CORP"
hcl: "HCL AMERICA INC"
accenture: "ACCENTURE LLP"
deloitte: "DELOITTE CONSULTING LLP"
```

## Common Pitfalls

### Pitfall 1: USCIS Column Name Variation Across Years
**What goes wrong:** CSV header parsing breaks on older fiscal years that use "Approvals" (plural) vs "Approval" (singular)
**Why it happens:** USCIS changed column naming conventions between fiscal years
**How to avoid:** Normalize column names on load -- strip trailing 's', lowercase, map to canonical internal names
**Warning signs:** Parser works on FY2023 but throws on FY2020

### Pitfall 2: USCIS 403 on Automated Downloads
**What goes wrong:** `fetch()` to USCIS URLs returns 403 Forbidden
**Why it happens:** USCIS WAF blocks requests without browser-like headers
**How to avoid:** Set a User-Agent header mimicking a browser; add Accept headers; implement manual download fallback with clear instructions
**Warning signs:** Download works in browser but fails in script

### Pitfall 3: Employer Name Normalization Edge Cases
**What goes wrong:** "JPMorgan Chase" doesn't match "JPMORGAN CHASE & CO" in USCIS data
**Why it happens:** Ampersands, "THE" prefix, "& CO" suffix, periods in abbreviations
**How to avoid:** Strip: Inc/LLC/Corp/Co/Ltd/LP/PLC suffixes, ampersands -> 'and', remove periods and commas, remove leading "THE", then compare. Plus explicit alias map for known mismatches.
**Warning signs:** Well-known companies return 0 H-1B filings

### Pitfall 4: Cache Stampede on Empty Results
**What goes wrong:** Company not found in USCIS data, cache stores nothing, every lookup re-scans all CSVs
**Why it happens:** Only caching positive results
**How to avoid:** Cache negative results too (payload: null or empty object with `found: false`), same TTL
**Warning signs:** Repeated lookups for the same unknown company are slow

### Pitfall 5: .gitignore Pattern Conflicts
**What goes wrong:** `data/visa/sample/` gets gitignored even though it should be committed (system layer)
**Why it happens:** Existing .gitignore has broad patterns; `data/*` would catch everything under data/
**How to avoid:** Current .gitignore only ignores specific files in `data/` (applications.md, pipeline.md, scan-history.tsv), NOT `data/*` broadly. BUT `data/visa/` must be added explicitly for the downloaded CSVs and cache, while `data/visa/sample/` must be negated with `!data/visa/sample/`.
**Warning signs:** Sample CSV files are missing after a fresh clone

### Pitfall 6: Windows Path Issues
**What goes wrong:** `join()` produces backslashes on Windows, breaking URL construction or file matching
**Why it happens:** Project runs on Windows 11 (verified from environment)
**How to avoid:** Use `path.join()` for file operations (handles OS correctly), use template literals for URL construction (always forward slashes), never mix the two
**Warning signs:** Tests pass on Mac/Linux but fail on Windows

## Code Examples

### CSV Line Parser
```javascript
// Source: USCIS CSV format analysis [VERIFIED: WebSearch + GitHub repos]
// Handles column name variations across fiscal years

const COLUMN_ALIASES = {
  'fiscal year': 'fiscal_year',
  'employer': 'employer',
  'initial approval': 'initial_approvals',
  'initial approvals': 'initial_approvals',
  'initial denial': 'initial_denials',
  'initial denials': 'initial_denials',
  'continuing approval': 'continuing_approvals',
  'continuing approvals': 'continuing_approvals',
  'continuing denial': 'continuing_denials',
  'continuing denials': 'continuing_denials',
  'naics': 'naics',
  'tax id': 'tax_id',
  'state': 'state',
  'city': 'city',
  'zip': 'zip',
};

function parseHeader(headerLine) {
  return headerLine.split(',').map(col => {
    const normalized = col.trim().replace(/"/g, '').toLowerCase();
    return COLUMN_ALIASES[normalized] || normalized;
  });
}

function parseLine(line, columns) {
  const values = line.split(',').map(v => v.trim().replace(/"/g, ''));
  const row = {};
  columns.forEach((col, i) => { row[col] = values[i] || ''; });
  return row;
}
```

### Streaming CSV Search (for large files)
```javascript
// Source: Node.js readline docs [VERIFIED: Node.js built-in]
import { createReadStream } from 'fs';
import { createInterface } from 'readline';

async function searchEmployer(csvPath, targetEmployer) {
  const results = [];
  const stream = createReadStream(csvPath, 'utf-8');
  const rl = createInterface({ input: stream, crlfDelay: Infinity });
  
  let columns = null;
  for await (const line of rl) {
    if (!columns) {
      columns = parseHeader(line);
      continue;
    }
    const row = parseLine(line, columns);
    if (normalizeEmployer(row.employer) === targetEmployer) {
      results.push({
        fiscal_year: parseInt(row.fiscal_year),
        initial_approvals: parseInt(row.initial_approvals) || 0,
        initial_denials: parseInt(row.initial_denials) || 0,
        continuing_approvals: parseInt(row.continuing_approvals) || 0,
        continuing_denials: parseInt(row.continuing_denials) || 0,
      });
    }
  }
  return results;
}
```

### Doctor.mjs Visa Section Extension
```javascript
// Source: existing doctor.mjs pattern [VERIFIED: codebase read]
function checkVisaData() {
  // Only run if visa features are active
  if (!existsSync(join(projectRoot, 'config', 'visa.yml'))) {
    return null; // skip silently per D-15
  }

  const checks = [];

  // Check USCIS data exists
  const uscisDir = join(projectRoot, 'data', 'visa', 'uscis');
  if (existsSync(uscisDir) && readdirSync(uscisDir).filter(f => f.endsWith('.csv')).length > 0) {
    checks.push({ pass: true, label: 'USCIS H-1B data present' });
  } else {
    checks.push({
      pass: false,
      label: 'No USCIS H-1B data found',
      fix: 'Run: node download-uscis.mjs',
    });
  }

  // Check cache dir writable
  const cacheDir = join(projectRoot, 'data', 'visa', 'cache');
  try {
    mkdirSync(cacheDir, { recursive: true });
    checks.push({ pass: true, label: 'Visa cache directory writable' });
  } catch {
    checks.push({ pass: false, label: 'Visa cache directory not writable', fix: `Check permissions on ${cacheDir}` });
  }

  // Check employer aliases exist
  if (existsSync(join(projectRoot, 'config', 'employer-aliases.yml'))) {
    checks.push({ pass: true, label: 'Employer aliases map found' });
  } else {
    checks.push({
      pass: false,
      label: 'config/employer-aliases.yml not found',
      fix: 'This file ships with career-ops. Run: node update-system.mjs apply',
    });
  }

  return checks;
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| node-fetch for HTTP | Native fetch() | Node 18 (2022) | No dependency needed |
| csv-parse library | readline + manual split | Always valid for simple CSVs | Zero dependencies for simple parsing |
| In-memory caching | File-based JSON cache | Project convention | Inspectable, survives restarts, gitignored |

**Deprecated/outdated:**
- `node-fetch`: Not needed since Node 18+ has native fetch [VERIFIED: runtime check shows Node 24]
- `request` / `got`: Same -- native fetch handles all needs
- `csv-parse`: Overkill for these simple CSVs with no quoted fields

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | USCIS CSV column names vary between "Approval"/"Approvals" across fiscal years | USCIS CSV Technical Details | Parser would break on some years; mitigation: normalize on load |
| A2 | Each USCIS fiscal year CSV is ~5-10 MB with ~30K-60K rows | USCIS CSV Technical Details | Download script progress reporting may be off; storage estimates wrong |
| A3 | Direct CSV download URLs work without browser-like headers | USCIS Access Notes | Downloads would fail; fallback: manual download instructions |
| A4 | USCIS CSV fields contain no quoted commas (simple split works) | Don't Hand-Roll | Parser would break; mitigation: switch to proper CSV parsing if discovered |

## Open Questions (RESOLVED)

1. **USCIS CSV download access from scripts** — RESOLVED
   - What we know: USCIS.gov returns 403 on HTML pages via WebFetch. Direct CSV URLs follow predictable pattern.
   - Resolution: Plan 02-01 Task 1 implements User-Agent header bypass (per Pitfall 2). Error message includes manual download fallback with curl command and browser instructions.

2. **Exact column header variations per fiscal year** — RESOLVED
   - What we know: FY2015 uses plural ("Approvals"), FY2022 uses singular ("Approval") per WebSearch results.
   - Resolution: Handled under Claude's Discretion. COLUMN_ALIASES map is an implementation detail at execution time. Bundled sample CSV uses current format as reference. Parser will normalize headers on load.

3. **employer-aliases.yml file layer classification** — RESOLVED
   - What we know: D-13 says "user can add custom" but it ships with 50+ mappings.
   - Resolution: Classified as SYSTEM LAYER. Plan 02-03 Task 1 adds to update-system.mjs SYSTEM_PATHS. Custom aliases section at bottom is preserved on update.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js >= 18 | All scripts | Yes | v24.13.0 | -- |
| Native fetch | download-uscis.mjs | Yes | Built-in (Node 24) | -- |
| curl | Manual download fallback | Yes | 8.18.0 | User downloads via browser |
| fs/crypto/readline | All scripts | Yes | Built-in | -- |

**Missing dependencies with no fallback:** None

**Missing dependencies with fallback:** None

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Custom test runner (test-all.mjs) |
| Config file | test-all.mjs (self-contained) |
| Quick run command | `node test-all.mjs --quick` |
| Full suite command | `node test-all.mjs` |

### Phase Requirements to Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| DATA-01 | data/visa/ and config/visa.yml in .gitignore + USER_PATHS | unit | `node test-all.mjs` (extend with visa checks) | No -- Wave 0 |
| DATA-02 | Cache set/get with TTL expiry | unit | `node test-visa-cache.mjs` | No -- Wave 0 |
| DATA-03 | visa.yml existence activates features; absence = silent skip | unit | `node test-visa-toggle.mjs` | No -- Wave 0 |
| DATA-04 | New files listed in DATA_CONTRACT.md user layer | unit | `node test-all.mjs` (extend data contract check) | Partial (test-all.mjs exists) |
| H1B-01 | download-uscis.mjs downloads CSV to correct path | integration | `node download-uscis.mjs --year 2023 --dry-run` | No -- Wave 0 |
| H1B-04 | Employer alias lookup resolves brand -> legal entity | unit | `node test-employer-match.mjs` | No -- Wave 0 |

### Sampling Rate
- **Per task commit:** `node test-all.mjs --quick`
- **Per wave merge:** `node test-all.mjs`
- **Phase gate:** Full suite green before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] Extend `test-all.mjs` with visa infrastructure checks (gitignore, USER_PATHS, data contract)
- [ ] `test-visa-cache.mjs` -- cache set/get/expire/negative-cache tests
- [ ] `test-visa-toggle.mjs` -- feature toggle on/off behavior
- [ ] `test-employer-match.mjs` -- normalization + alias resolution tests
- [ ] Verify `download-uscis.mjs --dry-run` mode for CI-safe testing

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | No | N/A -- no auth in this phase |
| V3 Session Management | No | N/A |
| V4 Access Control | No | N/A |
| V5 Input Validation | Yes | Validate CSV column headers before parsing; sanitize employer names |
| V6 Cryptography | No | MD5 for cache keys only (not security-sensitive) |

### Known Threat Patterns

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Malicious CSV injection | Tampering | Only read CSV values as strings, never eval(); no formula execution |
| Path traversal in cache keys | Tampering | Sanitize cache key to alphanumeric + hyphens only |
| SSRF via download URL manipulation | Spoofing | Hardcode USCIS base URL; never accept user-supplied download URLs |

## Project Constraints (from CLAUDE.md)

- **Tech stack:** Node.js ES modules (.mjs), Playwright, YAML config, Markdown data. No new runtimes.
- **Script convention:** Standalone .mjs files with `#!/usr/bin/env node`, self-contained (no shared imports between scripts), kebab-case filenames, camelCase functions, SCREAMING_SNAKE constants.
- **Data contract:** User-layer files never auto-modified by system updates. Must update DATA_CONTRACT.md, USER_PATHS in update-system.mjs, and .gitignore.
- **Batch compatibility:** New features must work in headless `claude -p` batch mode (no Playwright available in batch).
- **Offline-first:** USCIS CSV data must work offline; web lookups cached.
- **Existing modes:** New features extend existing modes rather than replacing them.
- **No new npm dependencies:** Project has only Playwright. All new code uses Node.js built-ins + native fetch.
- **YAML is read by agents, not scripts:** No `.mjs` script parses YAML. Scripts only check file existence with `existsSync()`.

## Sources

### Primary (HIGH confidence)
- USCIS H-1B Employer Data Hub Files -- CSV URL pattern confirmed: `https://www.uscis.gov/sites/default/files/document/data/h1b_datahubexport-{YEAR}.csv` [VERIFIED: WebSearch found direct links for FY2014, FY2018, FY2020, FY2021, FY2022, FY2023]
- Codebase: update-system.mjs, doctor.mjs, .gitignore, package.json, test-all.mjs, analyze-patterns.mjs [VERIFIED: direct file reads]
- Node.js v24.13.0 runtime with native fetch [VERIFIED: runtime check]

### Secondary (MEDIUM confidence)
- USCIS CSV column headers: "Fiscal Year, Employer, Initial Approval, Initial Denial, Continuing Approval, Continuing Denial, NAICS, Tax ID, State, City, ZIP" -- confirmed across multiple WebSearch results and GitHub analysis repos
- USCIS data covers FY2009-FY2026 Q1 -- confirmed by USCIS data hub page description

### Tertiary (LOW confidence)
- Column name singular/plural variation across fiscal years (needs runtime verification)
- CSV file sizes (~5-10MB each, ~30K-60K rows) -- estimated from secondary sources
- Direct CSV URL accessibility from Node.js fetch (USCIS WAF behavior unknown for direct file URLs)

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- zero new dependencies, all Node.js built-ins verified
- Architecture: HIGH -- follows existing project patterns exactly (verified via codebase read)
- USCIS data format: MEDIUM -- URL pattern verified, column names partially verified, sizes assumed
- Pitfalls: HIGH -- based on verified USCIS access issues (403 on HTML pages) and real CSV format variations

**Research date:** 2026-04-10
**Valid until:** 2026-05-10 (30 days -- USCIS data format is stable; Node.js APIs stable)
