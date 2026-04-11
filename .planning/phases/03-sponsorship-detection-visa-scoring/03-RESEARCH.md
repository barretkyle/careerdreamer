# Phase 3: Sponsorship Detection + Visa Scoring - Research

**Researched:** 2026-04-10
**Domain:** JD text classification, USCIS CSV querying, composite scoring, mode integration
**Confidence:** HIGH

## Summary

Phase 3 implements the core differentiator of the F-1 visa module: a hybrid keyword+AI system that classifies JDs as WILL_SPONSOR / WONT_SPONSOR / UNKNOWN, queries local USCIS H-1B employer data for petition history, calculates a composite visa-friendliness score (1-5), and integrates all of this into the existing evaluation pipeline (oferta, batch, scan modes).

The technical approach is straightforward because Phase 2 already built the data foundation (download-uscis.mjs, visa-cache.mjs, employer-aliases.yml, config/visa.yml toggle). Phase 3 creates new standalone .mjs scripts for keyword detection and H-1B lookup, a new config/sponsorship-keywords.yml for keyword lists, extends the mode markdown files (oferta.md, batch-prompt.md, scan.md, _shared.md) with Block G instructions, and wires everything together via the existing file-based architecture.

**Primary recommendation:** Build three standalone scripts (sponsorship-detect.mjs for keyword classification, h1b-lookup.mjs for USCIS CSV querying, visa-score.mjs for composite scoring), one YAML config file (sponsorship-keywords.yml), and extend four existing mode files with Block G visa analysis instructions. Follow the project's established pattern of self-contained .mjs scripts with duplicated helpers.

<user_constraints>

## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Hybrid classification -- keyword lists first (deterministic, fast), Claude AI fallback for UNKNOWN JDs
- **D-02:** Keywords in external YAML (config/sponsorship-keywords.yml), system layer, user-extensible
- **D-03:** Three-tier output: WILL_SPONSOR / WONT_SPONSOR / UNKNOWN
- **D-04:** Government/defense keywords auto-classify as WONT_SPONSOR
- **D-05:** Employer matching: alias map first, then normalized exact match (no fuzzy)
- **D-06:** Four metrics: petition counts, approval rate, YoY trend, multi-year window (3-5 years)
- **D-07:** Results cached via visa-cache.mjs with 90-day TTL
- **D-08:** Score weights: JD signals 30%, H-1B history 30%, E-Verify 20%, Company size 10%, STEM job 10%
- **D-09:** Missing components (E-Verify, company size, STEM) default to neutral 3/5
- **D-10:** Block G in reports, additive to existing A-F total with configurable weight
- **D-11:** hard_filter skips before eval, score_penalty applies -0.7/-0.3, info_only shows data only
- **D-12:** Zero-filing companies scored by inferred company size from JD
- **D-13:** Company size inferred from JD signals, no external API
- **D-14:** hard_filter runs BEFORE full A-F evaluation; WONT_SPONSOR = immediate SKIP
- **D-15:** Batch mode includes full visa analysis inline; keywords + CSV work in headless
- **D-16:** Scanner flags offers with sponsorship column but does NOT filter

### Claude's Discretion
- Block G report section layout and formatting details
- Sponsorship keyword list curation and categorization
- AI fallback prompt engineering for UNKNOWN JD classification
- Trend calculation algorithm (rising/declining/stable thresholds)
- How visa score weight integrates additively with A-F average

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope

</user_constraints>

<phase_requirements>

## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| SPNS-01 | Detect negative sponsorship keywords | Keyword YAML with negative_keywords list; sponsorship-detect.mjs |
| SPNS-02 | Detect positive sponsorship keywords | Keyword YAML with positive_keywords list; sponsorship-detect.mjs |
| SPNS-03 | Three-tier classification (WILL/WONT/UNKNOWN) | classifySponsorship() function returning enum string |
| SPNS-04 | Configurable sponsorship filter mode | config/visa.yml sponsorship_mode field (already designed in Phase 2) |
| SPNS-05 | hard_filter mode auto-SKIPs WONT_SPONSOR | Mode instructions run keyword check pre-evaluation |
| SPNS-06 | score_penalty applies configurable penalties | visa-score.mjs reads penalties from visa.yml |
| SPNS-07 | Batch mode includes visa analysis | batch-prompt.md extended with Block G step |
| SPNS-08 | Scanner flags/filters based on mode | scan.md extended with sponsorship indicator column |
| H1B-02 | Search USCIS CSV by employer name with matching | h1b-lookup.mjs with alias + normalized exact match |
| H1B-03 | Return petition count, approval rate, trend | h1b-lookup.mjs output shape with 4 metrics per D-06 |
| VSCO-01 | Composite visa score (1-5) with weighted components | visa-score.mjs with D-08 weights, missing = neutral 3/5 |
| VSCO-02 | Block G in evaluation report | oferta.md + batch-prompt.md Block G template |
| VSCO-03 | Visa score integrates with A-F scoring | _shared.md updated with visa dimension |
| VSCO-04 | Batch evals include visa score, sortable | batch-prompt.md JSON output includes visa_score field |

</phase_requirements>

## Standard Stack

### Core

No new npm packages required. Phase 3 uses only Node.js built-in modules, consistent with the project convention.

| Module | Source | Purpose | Why Standard |
|--------|--------|---------|--------------|
| `fs` | Node built-in | Read USCIS CSVs, keyword YAML, cache files | Project convention |
| `path` | Node built-in | File path construction | Project convention |
| `readline` | Node built-in | Stream-parse large USCIS CSVs line-by-line | Memory-efficient for multi-MB CSVs |
| `crypto` | Node built-in | Cache key hashing (already in visa-cache.mjs) | Project convention |

### Supporting

| Tool | Purpose | When to Use |
|------|---------|-------------|
| YAML parsing (manual) | Parse sponsorship-keywords.yml | Simple key-value YAML; no library needed, project has no YAML parser dependency |

**Note on YAML parsing:** The project has no YAML parser library (no `js-yaml` in package.json). Existing YAML files (profile.yml, portals.yml, employer-aliases.yml) are read by the AI agent directly, not by .mjs scripts. For sponsorship-keywords.yml, the .mjs scripts need to parse it. Two options: (1) use a simple line-by-line parser for the flat keyword list format, or (2) store keywords as JSON instead. Recommendation: use a minimal hand-parser since the YAML structure is flat (arrays of strings under category keys), avoiding a new dependency. [VERIFIED: package.json has no YAML parser]

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Hand-parsed YAML | `js-yaml` npm package | Adds dependency for a simple flat file; not worth it |
| readline for CSV | Full CSV parser (`csv-parse`) | USCIS CSV is simple (no embedded commas in quoted fields beyond headers); readline sufficient |
| JSON for keywords | YAML | JSON works but YAML is more readable for keyword lists and matches project convention for config |

## Architecture Patterns

### Recommended Project Structure

```
config/
  sponsorship-keywords.yml    # NEW: keyword lists (system layer)
  visa.yml                    # EXISTS: visa feature toggle
  visa.example.yml            # EXISTS: template
  employer-aliases.yml        # EXISTS: brand-to-legal mapping
sponsorship-detect.mjs        # NEW: keyword detection + classification
h1b-lookup.mjs                # NEW: USCIS CSV querying
visa-score.mjs                # NEW: composite score calculation
modes/
  oferta.md                   # MODIFIED: add Block G
  scan.md                     # MODIFIED: add sponsorship column
  _shared.md                  # MODIFIED: add visa scoring dimension
batch/
  batch-prompt.md             # MODIFIED: add Block G step
```

### Pattern 1: Standalone Script with CLI + Inline Functions

**What:** Each new .mjs script is both a CLI tool and a reference implementation. Functions are duplicated inline per project convention (no shared imports).
**When to use:** Always -- this is the project's established pattern.
**Example:**

```javascript
#!/usr/bin/env node

/**
 * sponsorship-detect.mjs -- Detect visa sponsorship signals in JD text
 *
 * Usage:
 *   node sponsorship-detect.mjs <jd-file>     Classify JD from file
 *   node sponsorship-detect.mjs --stdin        Classify JD from stdin
 *   node sponsorship-detect.mjs --test         Run with sample text
 */

import { readFileSync, existsSync } from 'fs';
import { join, dirname } from 'path';
import { fileURLToPath } from 'url';

const __dirname = dirname(fileURLToPath(import.meta.url));
const ROOT = __dirname;
const KEYWORDS_PATH = join(ROOT, 'config', 'sponsorship-keywords.yml');

// --- Keyword Loading ---
function loadKeywords() {
  // Parse flat YAML: category arrays of strings
  const text = readFileSync(KEYWORDS_PATH, 'utf-8');
  // ... minimal parser
}

// --- Classification ---
function classifySponsorship(jdText, keywords) {
  const lower = jdText.toLowerCase();
  // Check negative keywords first (WONT_SPONSOR)
  // Then positive keywords (WILL_SPONSOR)
  // Default: UNKNOWN
  return { classification: 'UNKNOWN', signals: [], confidence: 'low' };
}
```

### Pattern 2: CSV Stream Processing for H-1B Lookup

**What:** Read USCIS CSVs line-by-line using readline to handle multi-MB files without loading entirely into memory. Filter to matching employer rows, aggregate across fiscal years.
**When to use:** h1b-lookup.mjs querying USCIS data.
**Example:**

```javascript
import { createReadStream } from 'fs';
import { createInterface } from 'readline';

async function searchEmployer(legalName, uscisDir) {
  const results = []; // { year, initialApproval, initialDenial, ... }
  const files = readdirSync(uscisDir).filter(f => f.endsWith('.csv'));

  for (const file of files) {
    const rl = createInterface({
      input: createReadStream(join(uscisDir, file)),
      crlfDelay: Infinity
    });

    let isHeader = true;
    for await (const line of rl) {
      if (isHeader) { isHeader = false; continue; }
      // Parse CSV line, check employer match
      const cols = parseCSVLine(line);
      if (normalizeEmployer(cols[1]) === normalizeEmployer(legalName)) {
        results.push({
          fiscalYear: parseInt(cols[0]),
          initialApproval: parseInt(cols[2]) || 0,
          initialDenial: parseInt(cols[3]) || 0,
          continuingApproval: parseInt(cols[4]) || 0,
          continuingDenial: parseInt(cols[5]) || 0,
          naics: cols[6],
          state: cols[8],
          city: cols[9]
        });
      }
    }
  }
  return results;
}
```

### Pattern 3: Composite Score with Neutral Defaults

**What:** Calculate weighted composite score where unimplemented components default to neutral (3/5) so the score is always "complete" from the user's perspective.
**When to use:** visa-score.mjs
**Example:**

```javascript
function calculateVisaScore(components) {
  const weights = { jdSignals: 0.30, h1bHistory: 0.30, eVerify: 0.20, companySize: 0.10, stemJob: 0.10 };
  const scores = {
    jdSignals: components.jdSignals ?? 3,       // from sponsorship-detect
    h1bHistory: components.h1bHistory ?? 3,     // from h1b-lookup
    eVerify: components.eVerify ?? 3,           // Phase 5 (neutral default)
    companySize: components.companySize ?? 3,   // from JD inference
    stemJob: components.stemJob ?? 3            // Phase 5 (neutral default)
  };

  let composite = 0;
  for (const [key, weight] of Object.entries(weights)) {
    composite += scores[key] * weight;
  }
  return Math.round(composite * 10) / 10; // 1 decimal
}
```

### Pattern 4: Mode Integration via Markdown Instructions

**What:** Extend existing mode .md files with new Block G instructions. The AI agent reads mode files and follows instructions -- no code changes needed for the agent to execute Block G.
**When to use:** oferta.md, batch-prompt.md, scan.md, _shared.md
**Key insight:** Mode files are prompt engineering, not code. The agent already knows how to read visa.yml and call scripts. Mode files just need to tell it WHEN and HOW.

### Anti-Patterns to Avoid

- **Shared module imports:** Project convention is standalone scripts with duplicated helpers. Do NOT create a shared `visa-utils.mjs` that other scripts import.
- **Full file loading for CSV:** USCIS CSVs can be 5-20MB. Do NOT use `readFileSync` for the entire file. Use readline streaming.
- **Fuzzy matching for employer names:** Decision D-05 explicitly says NO fuzzy matching. Alias map + normalized exact match only.
- **External API calls for company size:** Decision D-13 says infer from JD text, no external API.
- **Filtering in scanner:** Decision D-16 says scanner FLAGS but does NOT filter. All offers surfaced.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| CSV parsing with quoted fields | Custom regex parser | Simple split with quote handling | USCIS CSV has quoted headers but data rows are simple; handle the header row specially |
| Employer name normalization | Complex NLP | Strip suffixes (Inc, LLC, Corp, Ltd, LLP, NA) + lowercase + trim | Alias map handles brand-to-legal; normalization only needs to strip legal suffixes |
| Cache management | New cache system | visa-cache.mjs functions (duplicate inline) | Already built in Phase 2 with TTL, corruption handling, stats |
| YAML parsing for flat lists | Full YAML parser | Line-by-line parser recognizing `key:` and `- value` | sponsorship-keywords.yml is arrays of strings, no nested objects |

**Key insight:** The project's no-shared-imports convention means each script duplicates what it needs from visa-cache.mjs. This is intentional -- portability over DRY.

## Common Pitfalls

### Pitfall 1: CSV Header Quoting Mismatch

**What goes wrong:** The actual USCIS CSV has quoted headers (`"Fiscal Year","Initial Approval"`) but unquoted data rows. A naive CSV parser that always strips quotes or never strips quotes will mismatch.
**Why it happens:** The sample CSV in `data/visa/sample/h1b_sample.csv` uses unquoted headers, but the real downloaded CSV uses quoted headers. [VERIFIED: `head -1` of actual h1b_datahubexport-2023.csv shows quoted headers]
**How to avoid:** Parse the header row by stripping surrounding quotes, then parse data rows as simple comma-separated values. Do not assume header format matches sample.
**Warning signs:** Employer name lookups returning zero results despite known companies being in the CSV.

### Pitfall 2: Empty Employer Names in USCIS Data

**What goes wrong:** The real USCIS CSV contains rows with empty employer names (verified: row 2 of the 2023 file has an empty employer field). These cause false matches if normalization returns empty string.
**Why it happens:** USCIS data quality issues -- some petitions have redacted or missing employer information.
**How to avoid:** Skip rows where employer field is empty or whitespace-only before matching.
**Warning signs:** Unexpectedly high match counts for lookups.

### Pitfall 3: Case Sensitivity in Keyword Matching

**What goes wrong:** Keywords like "H-1B" or "ITAR" have specific casing in JDs but the comparison must be case-insensitive. However, the keyword file should preserve original casing for documentation.
**Why it happens:** JDs use inconsistent casing ("h1b", "H-1B", "H1B", "H1-B").
**How to avoid:** Always `.toLowerCase()` both the JD text and keywords before matching. Store keywords in their natural casing in YAML for readability.
**Warning signs:** Missing positive signals like "h1b" when keyword list only has "H-1B".

### Pitfall 4: Block G Naming Collision

**What goes wrong:** The current oferta.md already has a "Block G -- Draft Application Answers" section (conditional on score >= 4.5). Adding a new Block G for visa analysis creates a naming collision.
**Why it happens:** The CONTEXT.md specifies "Block G" for visa analysis, but that letter is already used.
**How to avoid:** Rename the visa analysis section to "Block G -- Visa Sponsorship Analysis" and rename the existing draft answers to "Block H -- Draft Application Answers". This must be done in oferta.md AND batch-prompt.md (batch-prompt currently has no Block G but the report template ends at F).
**Warning signs:** Confusing reports where "Block G" sometimes means visa and sometimes means draft answers.

### Pitfall 5: Score Penalty Double-Application

**What goes wrong:** The score_penalty mode applies -0.7/-0.3 to the overall score, but if the visa score is ALSO factored into the weighted A-F average, the penalty is applied twice (once as visa score component, once as explicit penalty).
**Why it happens:** D-10 says visa score is "additive to existing A-F total" and D-11 says score_penalty applies -0.7/-0.3. These could conflict.
**How to avoid:** Clarify the integration model: the visa score appears as Block G data in the report. The score_penalty in D-11 modifies the OVERALL GLOBAL score (the final X/5), not the visa sub-score. The visa sub-score (1-5) is informational in score_penalty mode; only in score_weight mode would it be factored into the average. Since D-10 says "configurable weight controls how much visa score affects final score", this weight can be 0 in score_penalty mode (penalties handle it) and >0 in info_only mode for soft integration.
**Warning signs:** Scores that seem excessively penalized for WONT_SPONSOR companies.

### Pitfall 6: Batch Mode -- No Playwright for JD Fetching

**What goes wrong:** In batch mode (`claude -p`), Playwright is unavailable. If the hard_filter check depends on fetching the JD via Playwright first, the filter can't run before evaluation.
**Why it happens:** Batch workers use WebFetch as fallback per CLAUDE.md rules.
**How to avoid:** The hard_filter keyword check runs on JD TEXT (already available in batch via `{{JD_FILE}}`). No Playwright needed for keyword detection. The batch worker already has JD text by Paso 1.
**Warning signs:** Batch workers failing to apply hard_filter.

## Code Examples

### sponsorship-keywords.yml Structure

```yaml
# config/sponsorship-keywords.yml -- Visa sponsorship signal keywords
# System layer file: auto-updatable, users can extend
#
# Keywords are matched case-insensitively against full JD text.
# Order within category doesn't matter.

# --- Positive signals (WILL_SPONSOR) ---
positive_keywords:
  - "visa sponsorship available"
  - "visa sponsorship provided"
  - "will sponsor"
  - "sponsorship available"
  - "open to sponsoring"
  - "h-1b sponsorship"
  - "h1b sponsorship"
  - "immigration sponsorship"
  - "work visa sponsorship"
  - "we sponsor visas"
  - "employer-sponsored visa"

# --- Negative signals (WONT_SPONSOR) ---
negative_keywords:
  - "will not sponsor"
  - "does not sponsor"
  - "unable to sponsor"
  - "cannot sponsor"
  - "no sponsorship"
  - "not able to sponsor"
  - "without sponsorship"
  - "no visa sponsorship"
  - "sponsorship is not available"
  - "not eligible for sponsorship"

# --- Government/Defense blockers (auto WONT_SPONSOR per D-04) ---
government_blockers:
  - "security clearance"
  - "ts/sci"
  - "top secret"
  - "secret clearance"
  - "us citizen required"
  - "u.s. citizen required"
  - "us citizens only"
  - "u.s. citizens only"
  - "must be a us citizen"
  - "must be a u.s. citizen"
  - "itar"
  - "itar compliance"
  - "ear compliance"
  - "government contract"
  - "dod clearance"
  - "department of defense"
  - "federal government"
  - "public trust clearance"

# --- Authorization-required phrases (usually WONT_SPONSOR) ---
authorization_blockers:
  - "legally authorized to work in the united states"
  - "authorized to work in the us"
  - "must be authorized to work"
  - "work authorization required"
  - "permanent resident"
  - "green card holder"
  - "us work authorization"
  - "employment eligibility"
```

### H-1B Lookup Output Shape

```javascript
// h1b-lookup.mjs output for a found employer
{
  employer: "ALPHABET INC",
  matchedVia: "alias",        // "alias" | "exact" | "not_found"
  brandName: "Google",        // original search term
  years: [
    {
      fiscalYear: 2023,
      initialApproval: 1523,
      initialDenial: 45,
      continuingApproval: 892,
      continuingDenial: 12,
      totalPetitions: 2472,
      approvalRate: 97.7
    },
    {
      fiscalYear: 2022,
      initialApproval: 1456,
      initialDenial: 42,
      continuingApproval: 867,
      continuingDenial: 10,
      totalPetitions: 2375,
      approvalRate: 97.8
    }
  ],
  summary: {
    totalPetitions: 7319,       // all years combined
    avgApprovalRate: 97.6,
    trend: "stable",            // "rising" | "declining" | "stable"
    yearsOfData: 3,
    latestYear: 2023
  }
}
```

### Trend Calculation Algorithm

```javascript
// [ASSUMED] -- Threshold values for trend classification
function calculateTrend(years) {
  if (years.length < 2) return 'stable';

  // Sort by fiscal year descending
  const sorted = [...years].sort((a, b) => b.fiscalYear - a.fiscalYear);

  // Compare latest year petition count to average of prior years
  const latest = sorted[0].totalPetitions;
  const priorAvg = sorted.slice(1).reduce((sum, y) => sum + y.totalPetitions, 0) / (sorted.length - 1);

  if (priorAvg === 0) return 'stable';

  const changePercent = ((latest - priorAvg) / priorAvg) * 100;

  if (changePercent > 15) return 'rising';
  if (changePercent < -15) return 'declining';
  return 'stable';
}
```

### Block G Report Template

```markdown
## G) Visa Sponsorship Analysis

| Factor | Value | Score |
|--------|-------|-------|
| JD Sponsorship Signal | {WILL_SPONSOR / WONT_SPONSOR / UNKNOWN} | {1-5}/5 |
| H-1B Filing History | {X petitions, Y% approval, trend} | {1-5}/5 |
| E-Verify Status | Pending (Phase 5) | 3/5 |
| Company Size Signal | {inferred from JD} | {1-5}/5 |
| STEM Job Match | Pending (Phase 5) | 3/5 |
| **Visa-Friendliness** | **Composite** | **{X.X}/5** |

**Details:**
- **Sponsorship signals:** {list of matched keywords or "none detected"}
- **H-1B history ({employer name}):** {X} petitions over {N} years, {Y}% approval rate, {trend} trend
- **Assessment:** {1-2 sentence summary of visa risk}
```

### JD Signal to Sub-Score Mapping

```javascript
// [ASSUMED] -- Sub-score mapping for JD classification
function jdSignalScore(classification) {
  switch (classification) {
    case 'WILL_SPONSOR': return 5;
    case 'UNKNOWN': return 3;
    case 'WONT_SPONSOR': return 1;
    default: return 3;
  }
}

// H-1B history to sub-score
function h1bHistoryScore(summary) {
  if (!summary || summary.totalPetitions === 0) return 2; // zero filings = low
  if (summary.avgApprovalRate >= 90 && summary.totalPetitions >= 50) return 5;
  if (summary.avgApprovalRate >= 80 && summary.totalPetitions >= 20) return 4;
  if (summary.avgApprovalRate >= 70 || summary.totalPetitions >= 10) return 3;
  return 2;
}

// Company size inference from JD
function inferCompanySizeScore(jdText) {
  const lower = jdText.toLowerCase();
  if (/fortune\s*(100|500)|f500|s&p\s*500/.test(lower)) return 3; // large + zero filings = bad
  if (/series\s*[a-c]|seed\s*stage|early.stage|startup/.test(lower)) return 3; // small = neutral
  if (/\b(\d{1,3}),?(\d{3})\+?\s*(employees|people|team\s*members)/i.test(lower)) {
    const count = parseInt(RegExp.$1 + RegExp.$2);
    if (count > 5000) return 3;
    if (count > 500) return 3;
    return 4; // small-medium may be new sponsor
  }
  return 3; // unknown = neutral
}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Manual sponsor checking per company | Automated JD keyword + USCIS data | This phase | Core value proposition |
| H-1B data via web scraping (h1bdata.info) | Offline USCIS CSV analysis | Phase 2 (built) | Reliable, no scraping fragility |
| Single "does it sponsor?" boolean | Three-tier + composite score | This phase | Nuanced risk assessment |

**2026 H-1B Program Change:** The new lottery system (effective Feb 27, 2026) weights lottery entries by salary level. Higher-paying offers get more lottery entries. This doesn't affect sponsorship DETECTION but is relevant context for Phase 5 salary benchmarking. [CITED: USCIS final rule Dec 29, 2025]

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Trend threshold of +/-15% for rising/declining classification | Code Examples | Low -- threshold is tunable, affects presentation not correctness |
| A2 | H-1B history sub-score thresholds (90%/50+ petitions = 5, etc.) | Code Examples | Medium -- affects score accuracy, but calibrated by real data patterns |
| A3 | Company size inference regex patterns cover common JD formats | Code Examples | Low -- patterns are additive, easy to expand |
| A4 | Simple YAML parser sufficient for flat keyword lists | Standard Stack | Low -- if YAML structure stays flat, parser works; if nested, need js-yaml |
| A5 | JD signal score: WILL_SPONSOR=5, UNKNOWN=3, WONT_SPONSOR=1 | Code Examples | Medium -- determines 30% of composite score, but reasonable mapping |

## Open Questions

1. **Block G vs existing Block G naming**
   - What we know: oferta.md uses Block G for "Draft Application Answers" (conditional on score >= 4.5)
   - What's unclear: Should visa analysis be Block G and draft answers become Block H, or use a different naming scheme?
   - Recommendation: Rename to Block G (Visa) and Block H (Draft Answers). The condition on draft answers (score >= 4.5) already makes it optional, so moving it to H has minimal impact.

2. **YAML parsing without js-yaml**
   - What we know: Project has no YAML parser dependency. Scripts don't currently parse YAML.
   - What's unclear: Is a hand-written parser fragile enough to warrant adding js-yaml?
   - Recommendation: Use a minimal parser for the flat keyword structure. If it becomes a maintenance burden, add js-yaml later. Alternative: use JSON instead of YAML for keywords, but YAML is more readable for curated keyword lists.

3. **Score penalty vs score integration clarity**
   - What we know: D-10 says configurable weight, D-11 says fixed penalties (-0.7/-0.3)
   - What's unclear: Are these two separate mechanisms or one replaces the other?
   - Recommendation: score_penalty mode applies fixed deductions to the global score (no weight integration). info_only mode shows Block G data with zero score impact. A future "score_weight" mode could integrate visa score into the weighted average, but for Phase 3, the two modes from D-11 plus info_only are sufficient.

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | test-all.mjs (custom, no framework) |
| Config file | None -- standalone test runner |
| Quick run command | `node test-all.mjs --quick` |
| Full suite command | `node test-all.mjs` |

### Phase Requirements to Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| SPNS-01 | Negative keyword detection | unit | `node sponsorship-detect.mjs --test` | Wave 0 |
| SPNS-02 | Positive keyword detection | unit | `node sponsorship-detect.mjs --test` | Wave 0 |
| SPNS-03 | Three-tier classification | unit | `node sponsorship-detect.mjs --test` | Wave 0 |
| SPNS-04 | Config mode reading | unit | Check visa.yml parsing in visa-score.mjs | Wave 0 |
| SPNS-05 | hard_filter SKIP behavior | manual-only | Requires agent evaluation flow | N/A |
| SPNS-06 | score_penalty application | unit | `node visa-score.mjs --test` | Wave 0 |
| SPNS-07 | Batch mode visa analysis | manual-only | Requires `claude -p` batch flow | N/A |
| SPNS-08 | Scanner sponsorship flags | manual-only | Requires agent scan flow | N/A |
| H1B-02 | Employer name search | unit | `node h1b-lookup.mjs "Google"` | Wave 0 |
| H1B-03 | Petition metrics output | unit | `node h1b-lookup.mjs "Google" --json` | Wave 0 |
| VSCO-01 | Composite score calculation | unit | `node visa-score.mjs --test` | Wave 0 |
| VSCO-02 | Block G in report | manual-only | Requires agent evaluation | N/A |
| VSCO-03 | Score integration | manual-only | Requires agent evaluation | N/A |
| VSCO-04 | Batch visa score + sorting | manual-only | Requires batch flow | N/A |

### Sampling Rate

- **Per task commit:** `node test-all.mjs --quick`
- **Per wave merge:** `node test-all.mjs`
- **Phase gate:** Full suite green + at least one end-to-end evaluation producing Block G

### Wave 0 Gaps

- [ ] `sponsorship-detect.mjs --test` mode with sample JD texts covering all three classifications
- [ ] `h1b-lookup.mjs` test mode using `data/visa/sample/h1b_sample.csv`
- [ ] `visa-score.mjs --test` mode with known component scores
- [ ] Add new scripts to `test-all.mjs` syntax check and execution test arrays

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | No | N/A -- no auth in CLI tools |
| V3 Session Management | No | N/A -- stateless scripts |
| V4 Access Control | No | N/A -- local file access only |
| V5 Input Validation | Yes | Validate JD text input, YAML parsing, CSV field parsing |
| V6 Cryptography | No | MD5 used only for cache key hashing (non-security) |

### Known Threat Patterns

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Malicious JD text injection | Tampering | Keywords are matched literally, no eval/exec; JD text never used as code |
| CSV injection from USCIS data | Tampering | Data is read-only, never executed; field values parsed as strings/numbers |
| Cache poisoning | Tampering | Cache files are local JSON with TTL; corrupt files auto-deleted by cacheGet() |
| Path traversal in file arguments | Tampering | Validate file paths, use join() with ROOT base |

## Sources

### Primary (HIGH confidence)
- **USCIS CSV format** -- verified by reading actual `data/visa/uscis/h1b_datahubexport-2023.csv` header row: `"Fiscal Year",Employer,"Initial Approval","Initial Denial","Continuing Approval","Continuing Denial",NAICS,"Tax ID",State,City,ZIP`
- **visa-cache.mjs** -- read full source, confirmed API: cacheKey(), cacheGet(), cacheSet(), cacheClear(), cacheStats()
- **employer-aliases.yml** -- read full file, confirmed 70+ alias mappings
- **h1b_sample.csv** -- read full file, confirmed 17-row test fixture
- **oferta.md** -- read full file, confirmed Block A-G structure (G = Draft Application Answers)
- **batch-prompt.md** -- read full file, confirmed report template ends at Block F
- **scan.md** -- read full file, confirmed output format with no sponsorship column currently
- **_shared.md** -- read scoring system, confirmed 5-dimension A-F structure
- **package.json** -- verified no YAML parser dependency

### Secondary (MEDIUM confidence)
- [USCIS H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub) -- data covers FY2009-FY2026 Q1
- [H-1B 2026 lottery changes](https://www.uscis.gov/working-in-the-united-states/h-1b-specialty-occupations) -- salary-weighted lottery effective Feb 27, 2026

### Tertiary (LOW confidence)
- Sponsorship keyword lists -- curated from common JD patterns observed across Indeed, LinkedIn, Greenhouse postings [ASSUMED: comprehensive enough for initial release]

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- no new dependencies, uses established project patterns
- Architecture: HIGH -- follows existing .mjs standalone script pattern exactly
- Pitfalls: HIGH -- verified against actual USCIS CSV data and existing codebase
- Keyword curation: MEDIUM -- based on common patterns, may need expansion after real-world usage
- Score thresholds: LOW -- assumed values, need calibration with real evaluation data

**Research date:** 2026-04-10
**Valid until:** 2026-05-10 (30 days -- stable domain, no fast-moving dependencies)
