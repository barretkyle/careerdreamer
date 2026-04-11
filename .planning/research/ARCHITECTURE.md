# Architecture Patterns

**Domain:** F-1 visa job search automation (extension to career-ops)
**Researched:** 2026-04-09
**Confidence:** HIGH (brownfield -- existing patterns well-documented, new components follow established conventions)

## Recommended Architecture

The F-1 module introduces 5 new component groups that integrate at well-defined seams in the existing system. The design principle is: **new data layers underneath, new modes on top, injection points in the middle.**

```
                    EXISTING                           NEW (F-1 Module)
              +------------------+
              |  Platform Layer  |          (register new modes in SKILL.md)
              | .claude/skills/  |
              +--------+---------+
                       |
              +--------v---------+       +-------------------------+
              |   Prompt Layer   |       |    New Mode Files       |
              |   modes/*.md     +------>+  modes/visa.md          |
              |   _shared.md     |       |  modes/discover.md      |
              |   _profile.md    |       |  modes/risk.md          |
              +--------+---------+       |  modes/outcomes.md      |
                       |                 |  modes/network.md       |
                       |                 +-------------------------+
              +--------v---------+       +-------------------------+
              |  Evaluation Flow |       |  Visa Scoring Injection |
              |  oferta.md       +<------+  (new Block G)          |
              |  batch-prompt.md |       |  visa-score.md partial  |
              +--------+---------+       +-------------------------+
                       |                            |
              +--------v---------+       +----------v--------------+
              |  User Data Layer |       |  Visa Data Layer        |
              |  data/           |       |  data/visa/             |
              |  config/         +------>+  config/visa.yml        |
              |  reports/        |       |  data/visa/uscis/       |
              +--------+---------+       |  data/visa/cache/       |
                       |                 |  data/visa/outcomes.json|
                       |                 +-------------------------+
              +--------v---------+       +-------------------------+
              |  System Utilities|       |  New Scripts            |
              |  *.mjs           +------>+  visa-lookup.mjs        |
              |                  |       |  visa-cache.mjs         |
              |                  |       |  visa-dashboard.mjs     |
              +------------------+       |  visa-discover.mjs      |
                                         +-------------------------+
```

### Component Boundaries

| Component | Responsibility | Communicates With | Layer |
|-----------|---------------|-------------------|-------|
| `config/visa.yml` | OPT dates, visa preferences, H-1B mode (hard_filter/score_penalty/info_only) | Read by all visa-aware modes | User Data |
| `data/visa/uscis/` | Local USCIS H-1B CSV data (offline) | Queried by `visa-lookup.mjs` | User Data (downloaded) |
| `data/visa/cache/` | Cached web lookups (H1Bdata, E-Verify) with TTL metadata | Written/read by `visa-cache.mjs` | User Data (generated) |
| `data/visa/outcomes.json` | Application outcomes with visa-score correlation | Written by outcomes mode, read by dashboard | User Data |
| `visa-lookup.mjs` | Query USCIS CSV + web sources, return visa friendliness data | Called by evaluation modes, uses cache | System Utility |
| `visa-cache.mjs` | Cache manager (get/set/expire, 30-day TTL) | Used by `visa-lookup.mjs` | System Utility |
| `visa-dashboard.mjs` | Generate static HTML dashboard with Chart.js | Reads outcomes.json + applications.md | System Utility |
| `visa-discover.mjs` | Query USCIS data to find sponsor-friendly companies | Reads USCIS CSV + profile.yml | System Utility |
| `modes/visa.md` | Instructions for visa scoring injection into evaluation | Read by oferta.md (included as sub-step) | Prompt |
| `modes/discover.md` | Proactive company discovery based on H-1B data | Uses visa-discover.mjs output | Prompt |
| `modes/risk.md` | Offer risk scoring (layoffs, funding, time-to-hire) | Uses WebSearch + cache | Prompt |
| `modes/outcomes.md` | Outcome tracking and correlation analysis | Reads/writes outcomes.json | Prompt |
| `modes/network.md` | Referral/network probability scoring | Reads outcomes.json for conversion rates | Prompt |

### Integration Seams (Where New Meets Existing)

| Seam | Existing Code | New Code | Integration Method |
|------|---------------|----------|-------------------|
| Evaluation scoring | `modes/oferta.md` Block A-F | Block G (visa) | Append new block after F, add visa sub-score to global |
| Batch evaluation | `batch/batch-prompt.md` | Visa scoring section | Append visa block to batch prompt template |
| Profile config | `config/profile.yml` | `config/visa.yml` | Separate file (keeps data contract clean) |
| Scanner output | `modes/scan.md` pipeline.md writes | Discover mode pipeline.md writes | Same output format, different input source |
| Pattern analysis | `analyze-patterns.mjs` JSON output | Visa-score correlation fields | Extend JSON schema with visa dimensions |
| Tracker columns | `data/applications.md` 9 columns | Add visa-score column (10th) | Optional column, merge script handles gracefully |
| Dashboard | `dashboard/` Go TUI | `dashboard/` HTML + Chart.js | Separate system (HTML dashboard is new, does not replace Go TUI) |

## Data Flow

### 1. Visa Data Ingestion Flow

```
USCIS H-1B CSV (quarterly download)
    |
    v
data/visa/uscis/h1b-{year}.csv   (local, offline-first)
    |
    +-- visa-lookup.mjs --parse--> in-memory index (employer name -> filings count, approval rate)
    |
    v
Query: "Has {company} sponsored H-1B in last 3 years?"
    |
    +-- Return: { filings: N, approved: N, denied: N, avg_salary: $X }
```

**Download strategy:** Manual first (`node visa-lookup.mjs download`), with instructions in setup. The USCIS CSV is ~50MB per year. Store in `data/visa/uscis/` which is gitignored. The script should verify SHA256 checksum after download.

### 2. Web Lookup + Cache Flow

```
visa-lookup.mjs receives company name
    |
    +-- Check data/visa/cache/{company-slug}.json
    |       |
    |       +-- Cache hit + fresh (< 30 days) --> return cached
    |       +-- Cache miss or stale -->
    |               |
    |               +-- H1Bdata.info (WebFetch) --> salary data by role
    |               +-- E-Verify (Playwright or WebFetch) --> employer registered?
    |               |
    |               +-- Write to cache with timestamp
    |               |
    |               v
    |           Return merged result
    v
{ h1b_history: {...}, h1b_salary: {...}, everify: bool, cached_at: ISO }
```

**Cache format:** One JSON file per company in `data/visa/cache/`. Flat structure, no database. Cache key is company slug (kebab-case normalized). TTL is 30 days by default, configurable in `config/visa.yml`.

**Batch mode constraint:** Playwright is unavailable in `claude -p` workers. The `visa-lookup.mjs` script must use WebFetch as fallback for E-Verify and mark results with `"verification": "webfetch"` vs `"playwright"`.

### 3. Visa Score Injection into Evaluation Flow

```
Existing oferta.md evaluation (Blocks A-F):
    A: Role summary + archetype
    B: CV match + gaps
    C: Level + strategy
    D: Comp + demand
    E: Personalization plan
    F: Interview prep
                                        NEW
    G: Visa Friendliness Assessment  <--------+
       |                                       |
       +-- Read config/visa.yml               |
       |   (visa_status, opt_dates,           |
       |    h1b_mode: hard_filter|            |
       |    score_penalty|info_only)          |
       |                                       |
       +-- Run: node visa-lookup.mjs {company}|
       |   Returns: H-1B history,             |
       |   E-Verify, salary data              |
       |                                       |
       +-- Scan JD for sponsorship keywords   |
       |   ("visa sponsorship", "authorized   |
       |    to work", "no sponsorship")       |
       |                                       |
       +-- Calculate visa_score (1-5):        |
       |   H-1B history   30%                 |
       |   JD signals     30%                 |
       |   E-Verify       20%                 |
       |   Company size   10%                 |
       |   Cap timing     10%                 |
       |                                       |
       +-- Apply mode:                        |
           hard_filter: score < 2 = SKIP      |
           score_penalty: adjust global score  |
           info_only: report but don't adjust  |
                                               |
    Global Score = weighted(A-F) adjusted by G |
    Report includes Block G section            |
    Tracker line includes visa_score           +
```

**Key design decision:** Block G is a separate mode file (`modes/visa.md`) that gets *included* by `oferta.md` and `batch-prompt.md` rather than inlined. This keeps visa logic modular -- users who don't need it never see it, and it can be updated independently.

**Activation:** Block G only runs if `config/visa.yml` exists. If the file is missing, evaluation proceeds with Blocks A-F only (backward compatible).

### 4. Outcome Tracking Data Flow

```
User updates application status in data/applications.md
    |
    v
outcomes mode (or script) reads applications.md
    |
    +-- For each entry with status beyond "Evaluated":
    |       Parse: company, role, score, visa_score, status, date
    |       Enrich: archetype (from report), channel (manual tag)
    |
    +-- Write to data/visa/outcomes.json:
    |   {
    |     "entries": [
    |       {
    |         "company": "...",
    |         "role": "...",
    |         "archetype": "...",
    |         "score": 4.2,
    |         "visa_score": 3.8,
    |         "status": "interview",
    |         "channel": "referral|direct|recruiter|portal",
    |         "applied_date": "2026-...",
    |         "status_date": "2026-...",
    |         "days_to_response": 14,
    |         "notes": "..."
    |       }
    |     ],
    |     "sponsor_blacklist": ["company-a", "company-b"],
    |     "score_corrections": { "company-c": { "predicted": 3.5, "actual": 4.0 } },
    |     "updated_at": "2026-..."
    |   }
    v
Dashboard + patterns analysis reads outcomes.json
```

**Why JSON, not TSV/Markdown:** Outcomes need nested structure (score corrections, blacklist, per-entry enrichment). TSV is too flat. Markdown tables are hard to parse reliably for analytics. JSON is the right format for structured data that scripts consume. The existing `analyze-patterns.mjs` already outputs JSON -- this follows that pattern.

**Why not extend applications.md:** Adding more columns to the markdown table breaks the clean 9-column format and makes manual editing harder. Outcomes data is generated/consumed by scripts, not humans. Keep the human-readable tracker simple, put machine data in JSON.

### 5. Discover Mode Data Flow

```
config/profile.yml (target roles, location)
    |
    +-- visa-discover.mjs
    |       |
    |       +-- Query USCIS CSV: companies with H-1B filings
    |       |   matching target role keywords + location
    |       |
    |       +-- Filter by: filing volume, approval rate,
    |       |   salary range, recency
    |       |
    |       +-- Cross-reference with portals.yml
    |       |   (exclude already-tracked companies)
    |       |
    |       +-- Cross-reference with outcomes.json
    |       |   (exclude blacklisted, boost high-conversion patterns)
    |       |
    |       v
    |   Ranked list of sponsor-friendly companies
    |
    v
modes/discover.md
    |
    +-- For top N companies:
    |       WebSearch for careers page URL
    |       Check for open roles matching profile
    |       Generate portals.yml additions
    |
    +-- Write new URLs to data/pipeline.md
    +-- Suggest portals.yml updates
```

**Relationship to scan mode:** Discover is the *inverse* of scan. Scan starts with known companies and finds their open roles. Discover starts with H-1B data and finds companies you didn't know about. Both output to `data/pipeline.md` in the same format. They are complementary, not overlapping.

### 6. Dashboard Generation Flow

```
data/visa/outcomes.json
    +
data/applications.md
    +
data/visa/cache/*.json (aggregate stats)
    |
    v
visa-dashboard.mjs
    |
    +-- Read all data sources
    +-- Compute aggregates:
    |   - Funnel: evaluated -> applied -> interview -> offer
    |   - Visa score distribution
    |   - Conversion by visa score bucket
    |   - Channel effectiveness
    |   - OPT timeline (days remaining, unemployment tracker)
    |   - H-1B cap season countdown
    |
    +-- Generate HTML from template:
    |   dashboard/visa-dashboard-template.html
    |   (Chart.js for visualizations, inline data)
    |
    v
output/visa-dashboard.html (open in browser)
```

**Why separate from Go TUI dashboard:** The existing Go TUI is a compiled binary for terminal use. The visa dashboard is HTML for richer visualizations (charts, timelines) that work in any browser and can be shared. Different tools for different purposes. They coexist.

## Patterns to Follow

### Pattern 1: Conditional Block Inclusion

**What:** New evaluation blocks activate only when their config file exists.
**When:** Any optional scoring dimension (visa, risk, network).
**Why:** Backward compatibility. Users who don't need visa features get zero noise.

```
# In modes/oferta.md, after Block F:

## Block G -- Visa Friendliness (if applicable)

If `config/visa.yml` exists, read `modes/visa.md` and execute Block G.
If not, skip this block entirely. Do not mention visa in the report.
```

### Pattern 2: Script-as-Module with CLI Interface

**What:** New .mjs scripts serve dual purpose -- importable module AND CLI tool.
**When:** Any data processing that both agents and humans need.
**Why:** Agents call via `node script.mjs {args}` and parse JSON output. Humans use `--summary` flag for readable output.

```javascript
// visa-lookup.mjs
// CLI: node visa-lookup.mjs lookup "Google" --format json
// CLI: node visa-lookup.mjs download --year 2025
// Agent: parse JSON stdout

export function lookupCompany(name) { /* ... */ }  // importable
if (process.argv[1].endsWith('visa-lookup.mjs')) {  // CLI entry
  const result = await lookupCompany(process.argv[3]);
  console.log(JSON.stringify(result));
}
```

This follows the existing pattern from `analyze-patterns.mjs` (JSON output, `--summary` flag).

### Pattern 3: Cache-Aside with File Backing

**What:** Check file cache before web lookup, write result back to cache.
**When:** Any web-scraped data that changes slowly (H-1B filings, E-Verify status).
**Why:** Offline reliability, rate limit respect, fast repeated lookups.

```
data/visa/cache/
  google-llc.json          # { data: {...}, cached_at: "2026-03-15T...", source: "h1bdata+everify" }
  meta-platforms.json
  _cache-meta.json         # { last_cleanup: "...", total_entries: N }
```

TTL check: `Date.now() - cached_at > 30 * 86400000` (30 days in ms).

### Pattern 4: Separate Config File per Feature Domain

**What:** `config/visa.yml` alongside `config/profile.yml`, not merged into it.
**When:** Feature adds 10+ config fields that only some users need.
**Why:** Keeps profile.yml clean. Data contract: visa.yml is user-layer (never auto-updated). Feature activation is implicit (file exists = feature on).

```yaml
# config/visa.yml
visa_status: "F-1 OPT"          # F-1 OPT | F-1 STEM OPT | F-1 CPT | H-1B pending
opt_start_date: "2026-01-15"
opt_end_date: "2027-01-14"       # or STEM OPT end date
stem_extension: true
unemployment_days_used: 12       # out of 90 (OPT) or 150 (STEM OPT)
h1b_mode: "score_penalty"        # hard_filter | score_penalty | info_only
h1b_lottery_applied: false
h1b_lottery_year: 2027
preferred_company_size: "any"    # startup | mid | enterprise | any
cache_ttl_days: 30
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Modifying _shared.md for Visa Logic

**What:** Adding visa scoring rules directly into `modes/_shared.md`.
**Why bad:** _shared.md is auto-updatable system layer. Visa logic is feature-specific. Mixing them couples unrelated concerns and makes updates risky.
**Instead:** Create `modes/visa.md` as a standalone mode file that oferta.md conditionally includes.

### Anti-Pattern 2: Database for Cache

**What:** Using SQLite or any database for caching H-1B lookups.
**Why bad:** Adds a dependency (sqlite3 binding), breaks the "Markdown/YAML/JSON + scripts" philosophy, complicates the data contract.
**Instead:** JSON files in `data/visa/cache/`. One file per company. Simple, inspectable, portable. Performance is fine for hundreds of companies.

### Anti-Pattern 3: Extending the Tracker Table Width

**What:** Adding visa_score, visa_status, channel columns to `data/applications.md`.
**Why bad:** The 9-column markdown table is already at the limit of human readability. Adding more columns breaks manual editing and the merge script. Every column added ripples through merge-tracker.mjs, batch-prompt.md, verify-pipeline.mjs.
**Instead:** Keep tracker at 9 columns. Put enriched data in `data/visa/outcomes.json`. The tracker notes column can include a brief visa indicator (e.g., "visa:3.8") for human scanning.

### Anti-Pattern 4: Monolithic visa-lookup Script

**What:** One giant script that downloads USCIS data, parses CSV, scrapes H1Bdata, checks E-Verify, and computes scores.
**Why bad:** Untestable, hard to debug, impossible to use partially.
**Instead:** Split into focused scripts: `visa-lookup.mjs` (query interface), `visa-cache.mjs` (cache management), `visa-discover.mjs` (company discovery), `visa-dashboard.mjs` (HTML generation). Each does one thing.

### Anti-Pattern 5: Real-Time Scraping in Evaluation

**What:** Scraping H1Bdata.info and E-Verify during every single offer evaluation.
**Why bad:** Slow (adds 10-30s per evaluation), fragile (sites go down), blocks batch processing (no Playwright in batch workers).
**Instead:** Cache-aside pattern. First evaluation of a company populates cache. Subsequent evaluations for same company use cache. Batch mode always uses cache (pre-warm if needed).

## Component Build Order

The dependency graph determines what must be built first:

```
Phase 1: Foundation (no dependencies on other new components)
  config/visa.yml schema + example
  visa-cache.mjs (cache read/write/expire)
  visa-lookup.mjs (USCIS CSV parse + query + cache integration)

Phase 2: Evaluation Integration (depends on Phase 1)
  modes/visa.md (Block G instructions)
  oferta.md modification (conditional Block G inclusion)
  batch-prompt.md modification (conditional Block G inclusion)
  JD keyword detection (sponsorship signals)

Phase 3: Tracking + Feedback (depends on Phase 2 producing scored evaluations)
  data/visa/outcomes.json schema
  outcomes mode (modes/outcomes.md + sync script)
  Feedback loop (sponsor blacklist, score corrections)
  analyze-patterns.mjs extension (visa dimensions)

Phase 4: Discovery + Intelligence (depends on Phase 1 data layer, Phase 3 outcomes)
  visa-discover.mjs (USCIS-driven company discovery)
  modes/discover.md (discovery workflow)
  modes/risk.md (offer risk scoring)
  modes/network.md (referral probability)

Phase 5: Dashboard + Analytics (depends on Phase 3 outcomes data)
  visa-dashboard.mjs (HTML generator)
  dashboard template (Chart.js visualizations)
  OPT timeline + H-1B countdown views
```

**Why this order:**
1. **Foundation first** because every other component needs to query visa data.
2. **Evaluation integration second** because that is the core value proposition -- seeing visa scores during evaluation.
3. **Tracking third** because you need evaluated offers with visa scores before you can analyze outcomes.
4. **Discovery fourth** because it benefits from both the data layer (USCIS query) AND outcome patterns (which companies convert).
5. **Dashboard last** because it is a visualization of data that the other phases produce.

## Scalability Considerations

| Concern | At 50 companies | At 500 companies | At 5000 companies |
|---------|-----------------|-------------------|---------------------|
| USCIS CSV query | In-memory scan, <1s | In-memory scan, <2s | Pre-build index at download time |
| Cache files | 50 JSON files, trivial | 500 files, still fast (OS handles) | Group by first letter subdirectory |
| Outcomes JSON | Single file, <100KB | Single file, <500KB | Single file, <2MB (still fine) |
| Dashboard render | Instant | <5s generation | Paginate or filter by date range |
| Batch pre-warming | 50 lookups = 5-10 min | Spread across evaluations, most cached | Run nightly warm job |

The scale of a job search (even an aggressive one) stays well under 5000 companies. File-based storage is appropriate. No database needed.

## File System Layout (New Additions)

```
career-ops/
  config/
    visa.yml                    # USER DATA: OPT dates, H-1B mode, preferences
    visa.example.yml            # SYSTEM: example config (template)
  data/
    visa/
      uscis/
        h1b-2025.csv            # Downloaded USCIS data (gitignored)
        h1b-2024.csv
        README.md               # Download instructions + checksums
      cache/
        {company-slug}.json     # Per-company cached lookups (gitignored)
        _cache-meta.json        # Cache statistics
      outcomes.json             # Application outcomes with visa correlation (gitignored)
  modes/
    visa.md                     # Block G evaluation instructions (SYSTEM)
    discover.md                 # Company discovery mode (SYSTEM)
    risk.md                     # Offer risk scoring mode (SYSTEM)
    outcomes.md                 # Outcome tracking mode (SYSTEM)
    network.md                  # Network/referral mode (SYSTEM)
  (root scripts)
    visa-lookup.mjs             # USCIS query + web lookup + cache (SYSTEM)
    visa-cache.mjs              # Cache management utility (SYSTEM)
    visa-discover.mjs           # Company discovery from H-1B data (SYSTEM)
    visa-dashboard.mjs          # HTML dashboard generator (SYSTEM)
  dashboard/
    visa-dashboard-template.html # Chart.js template (SYSTEM)
  output/
    visa-dashboard.html          # Generated dashboard (gitignored)
```

**Data contract additions:**
- User layer: `config/visa.yml`, `data/visa/uscis/*.csv`, `data/visa/cache/`, `data/visa/outcomes.json`
- System layer: `config/visa.example.yml`, `modes/visa.md`, `modes/discover.md`, `modes/risk.md`, `modes/outcomes.md`, `modes/network.md`, all new `.mjs` scripts, dashboard template

## Sources

- Existing architecture: `.planning/codebase/ARCHITECTURE.md` (analyzed 2026-04-09) -- HIGH confidence
- Existing structure: `.planning/codebase/STRUCTURE.md` (analyzed 2026-04-09) -- HIGH confidence
- Data contract: `DATA_CONTRACT.md` -- HIGH confidence
- Mode patterns: `modes/oferta.md`, `modes/scan.md`, `modes/_shared.md` -- HIGH confidence (direct code review)
- Batch constraints: `batch/batch-prompt.md` -- HIGH confidence (direct code review)
- Pattern analysis: `analyze-patterns.mjs` -- HIGH confidence (direct code review)
- USCIS H-1B data format: training data knowledge -- MEDIUM confidence (verify CSV schema at download time)
- H1Bdata.info scraping feasibility: training data knowledge -- LOW confidence (verify site structure before implementing)
- E-Verify lookup method: training data knowledge -- LOW confidence (verify employer search interface before implementing)

---

*Architecture analysis: 2026-04-09*
