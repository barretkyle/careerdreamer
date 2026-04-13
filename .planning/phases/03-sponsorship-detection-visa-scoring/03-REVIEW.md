---
phase: 03-sponsorship-detection-visa-scoring
reviewed: 2026-04-10T12:00:00Z
depth: standard
files_reviewed: 11
files_reviewed_list:
  - sponsorship-detect.mjs
  - h1b-lookup.mjs
  - visa-score.mjs
  - config/sponsorship-keywords.yml
  - batch/batch-prompt.md
  - modes/oferta.md
  - modes/_shared.md
  - modes/scan.md
  - test-all.mjs
  - update-system.mjs
  - DATA_CONTRACT.md
findings:
  critical: 1
  warning: 4
  info: 3
  total: 8
status: issues_found
---

# Phase 03: Code Review Report

**Reviewed:** 2026-04-10T12:00:00Z
**Depth:** standard
**Files Reviewed:** 11
**Status:** issues_found

## Summary

The Phase 3 sponsorship detection and visa scoring implementation is well-structured. The three new scripts (`sponsorship-detect.mjs`, `h1b-lookup.mjs`, `visa-score.mjs`) follow project conventions, include built-in tests, and integrate cleanly with existing modes. The keyword config is comprehensive.

Key concerns: (1) `h1b-lookup.mjs` and `visa-score.mjs` are missing from the update system's SYSTEM_PATHS, meaning they will not be auto-updated in future releases -- this is a data contract violation. (2) The CSV parser in `h1b-lookup.mjs` does not handle commas inside quoted fields, which will silently produce incorrect data for employer names containing commas (common in USCIS data like `"GOOGLE LLC, A SUBSIDIARY OF ALPHABET"`). (3) Several new visa-related files are missing from DATA_CONTRACT.md documentation.

## Critical Issues

### CR-01: h1b-lookup.mjs and visa-score.mjs missing from SYSTEM_PATHS in update-system.mjs

**File:** `update-system.mjs:31-76`
**Issue:** The SYSTEM_PATHS array includes `sponsorship-detect.mjs`, `config/visa.example.yml`, `config/employer-aliases.yml`, and `config/sponsorship-keywords.yml`, but omits `h1b-lookup.mjs` and `visa-score.mjs`. These two scripts will not be updated when users run `node update-system.mjs apply`, meaning bug fixes and improvements to H-1B lookup and visa scoring will never reach users automatically. This directly violates the data contract: these are system-layer scripts that should be auto-updatable.

Additionally, `config/visa.yml` (the user's actual config, not the example) is missing from USER_PATHS, so updates could theoretically overwrite it if it were ever added upstream.

**Fix:**
```javascript
// In update-system.mjs SYSTEM_PATHS array, add after 'sponsorship-detect.mjs':
  'h1b-lookup.mjs',
  'visa-score.mjs',

// In USER_PATHS array, add:
  'config/visa.yml',
```

## Warnings

### WR-01: CSV parser does not handle commas inside quoted fields

**File:** `h1b-lookup.mjs:200-202`
**Issue:** `parseCSVLine` splits on all commas and then strips quotes. USCIS CSV data frequently contains employer names with commas inside quoted fields (e.g., `"2023","GOOGLE LLC, A SUBSIDIARY OF ALPHABET INC","1523",...`). The naive `line.split(',')` will split the employer name into two columns, causing the employer field to be truncated and all subsequent column indices to shift. This will produce silent incorrect data -- wrong approval counts, wrong NAICS codes, wrong state/city -- or simply fail to match the employer.

**Fix:**
```javascript
function parseCSVLine(line) {
  const fields = [];
  let current = '';
  let inQuotes = false;
  for (let i = 0; i < line.length; i++) {
    const ch = line[i];
    if (ch === '"') {
      inQuotes = !inQuotes;
    } else if (ch === ',' && !inQuotes) {
      fields.push(current.trim());
      current = '';
    } else {
      current += ch;
    }
  }
  fields.push(current.trim());
  return fields;
}
```

### WR-02: Inconsistent h1bFound comparison in inferCompanySizeScore

**File:** `visa-score.mjs:164,170,174`
**Issue:** Lines 164 and 170 use strict `=== false` comparison for `h1bFound`, but line 174 uses loose `!h1bFound`. If `h1bFound` is `undefined` or `null` (which is possible when called from JSON stdin without specifying the field), `!h1bFound` evaluates to `true` while `=== false` does not. This means a medium company (500-5000 employees) with `h1bFound: undefined` would score 2 (treated as no filings) while a large company with the same undefined value would score 3 (neutral). The behavior should be consistent.

**Fix:**
```javascript
// Line 174: use strict comparison for consistency
if (empCount > 500 && h1bFound === false) return 2;
```

### WR-03: DATA_CONTRACT.md missing new visa-related files

**File:** `DATA_CONTRACT.md`
**Issue:** The data contract document does not list several new Phase 3 files in either layer:
- System layer missing: `h1b-lookup.mjs`, `visa-score.mjs`, `config/employer-aliases.yml`, `config/visa.example.yml`
- User layer missing: `config/visa.yml`, `data/visa/` (cache and USCIS data directories)

Without these entries, developers and the update system lack clear guidance on which visa files are safe to update vs. user-owned.

**Fix:** Add to the System Layer table:
```markdown
| `h1b-lookup.mjs` | H-1B employer history lookup script |
| `visa-score.mjs` | Composite visa-friendliness score calculator |
| `config/employer-aliases.yml` | Brand-to-legal-entity name mapping |
| `config/visa.example.yml` | Template for visa configuration |
```

Add to the User Layer table:
```markdown
| `config/visa.yml` | Your visa sponsorship mode and penalty settings |
| `data/visa/*` | H-1B cache and USCIS CSV data |
```

### WR-04: test-all.mjs does not validate visa config file existence

**File:** `test-all.mjs:100-115`
**Issue:** The data contract validation in section 4 checks for system files like `modes/_shared.md`, `templates/states.yml`, etc., but does not check for the new Phase 3 system files: `config/sponsorship-keywords.yml`, `config/employer-aliases.yml`, or `config/visa.example.yml`. If these files are accidentally deleted, the test suite will not catch it.

**Fix:**
```javascript
// Add to the systemFiles array around line 101:
  'config/sponsorship-keywords.yml',
  'config/visa.example.yml',
  'config/employer-aliases.yml',
```

## Info

### IN-01: Redundant case-insensitive regex flags on already-lowercased strings

**File:** `visa-score.mjs:153,156,169`
**Issue:** The `inferCompanySizeScore` function lowercases `jdText` into `lower` on line 150, then applies regex patterns with the `/i` flag (e.g., `/fortune\s*500|fortune\s*100|f500|s&p\s*500/i`). The `/i` flag is harmless but redundant since the input is already lowercase.

**Fix:** Remove `/i` flags from the three regex patterns, or keep them as defensive programming (no functional impact).

### IN-02: Sponsorship keywords YAML has overlapping entries

**File:** `config/sponsorship-keywords.yml:45-46`
**Issue:** Both `"itar"` (line 45) and `"itar compliance"` (line 46) are in `government_blockers`. If a JD contains "ITAR compliance required", both will match, producing a duplicate in `negativeSignals`. This does not affect classification (both are negative), but the duplicate appears in human-readable output and JSON results.

**Fix:** Remove `"itar"` since `"itar compliance"` is the more specific pattern, or deduplicate the signals array in `classifySponsorship()` before returning.

### IN-03: scan.md has duplicate step numbering

**File:** `modes/scan.md:81`
**Issue:** Step 6 (title filtering) is numbered "6." but the previous Nivel 3 WebSearch section on line 65 is also numbered "6." This is a documentation numbering error in the workflow steps.

**Fix:** Renumber the title filtering step to "7." and adjust subsequent steps accordingly (the current 7, 7.5, 8, 9, 10, 11 become 8, 8.5, 9, 10, 11, 12).

---

_Reviewed: 2026-04-10T12:00:00Z_
_Reviewer: Claude (gsd-code-reviewer)_
_Depth: standard_
