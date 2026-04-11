# Technology Stack: F-1 Visa Module

**Project:** Career-Ops F-1 Visa Module
**Researched:** 2026-04-09
**Overall Confidence:** MEDIUM (data source schemas verified via secondary sources; scraping targets verified via official sites)

## Stack Philosophy

The existing career-ops system runs on Node.js (ES modules) + Playwright + Markdown/YAML with zero build step. Every technology choice below preserves that: no new runtimes for the Node side, no build tools, no heavy frameworks. The Go TUI dashboard already exists in `dashboard/` with Bubble Tea v1.3.10 + Lipgloss v1.1.0 -- new visa views extend that, not replace it.

## Recommended Stack

### CSV Parsing (H-1B + LCA Data)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| `papaparse` | ^5.5 | Parse USCIS H-1B Data Hub CSVs and DOL LCA disclosure CSVs | Browser + Node dual-use, streaming support for large files (LCA data is 500K+ rows), auto-detects delimiters and headers. Faster than fast-csv despite the name. No build step required -- works as ESM import. |

**Confidence:** HIGH -- PapaParse is the de facto standard for JS CSV parsing; benchmarks confirm it outperforms fast-csv for large files.

**What NOT to use:**
- `fast-csv` -- Despite the name, benchmarks show it is slower than PapaParse for large files (16s vs ~10s on benchmark CSVs). More complex API with less community usage.
- `csv-parse` (from csv package) -- Stream-only API is verbose for the simple "load entire CSV, filter by employer" pattern we need. Overkill.
- `d3-dsv` -- Good for small datasets in browser, but no streaming support for 500K+ row LCA files.

### Data Sources and Schemas

#### USCIS H-1B Employer Data Hub (Offline, Primary)

| Aspect | Detail |
|--------|--------|
| **Source URL** | https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub |
| **Format** | CSV (downloadable per fiscal year, FY2009 through FY2026 Q1) |
| **Size** | ~50-100MB per fiscal year (aggregated by employer) |
| **Update Frequency** | Quarterly |
| **Key Columns** | `Fiscal Year`, `Employer`, `Initial Approvals`, `Initial Denials`, `Continuing Approvals`, `Continuing Denials`, `NAICS`, `Tax ID (last 4)`, `State`, `City`, `ZIP` |
| **Storage** | `data/h1b/uscis-hub/` directory, one CSV per fiscal year |
| **Refresh** | Manual download quarterly; `doctor.mjs` checks staleness (>120 days = warning) |

**Confidence:** MEDIUM -- Column names reconstructed from multiple secondary sources (USCIS descriptions, GitHub repos parsing this data, third-party analyses). Exact header strings should be verified on first download. The aggregation dimensions (fiscal year, NAICS, tax ID, state, city, ZIP) are confirmed by USCIS documentation.

**Usage pattern:** Load with PapaParse, build an in-memory index keyed by normalized employer name. Fuzzy-match company names from JDs against the index. Calculate approval rate as `Initial Approvals / (Initial Approvals + Initial Denials)`.

#### DOL LCA Disclosure Data (Offline, Salary Reference)

| Aspect | Detail |
|--------|--------|
| **Source URL** | https://www.dol.gov/agencies/eta/foreign-labor/performance |
| **Format** | Excel (.xlsx) files, convertible to CSV |
| **Size** | ~200-500MB per fiscal year (individual LCA records, 500K+ rows) |
| **Update Frequency** | Quarterly |
| **Key Columns** | `CASE_STATUS`, `EMPLOYER_NAME`, `SOC_TITLE`, `SOC_CODE`, `WAGE_RATE_OF_PAY_FROM`, `WAGE_RATE_OF_PAY_TO`, `WAGE_UNIT_OF_PAY`, `WORKSITE_CITY`, `WORKSITE_STATE`, `TOTAL_WORKER_POSITIONS` |
| **Record Layout** | https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Record_Layout_FY2024_Q4.pdf |
| **Storage** | `data/h1b/lca/` directory |

**Confidence:** MEDIUM -- Column names confirmed via DOL record layout references and multiple analysis projects. Exact field names vary slightly between fiscal years (DOL changes them occasionally). Parser should normalize headers on load.

**What NOT to use for XLSX conversion:**
- Do NOT add `xlsx` or `exceljs` as dependencies just for this. Instead, pre-convert DOL files to CSV manually or with a one-time script. The LCA data is a reference dataset, not a live pipeline.

### Web Scraping (Cached, Secondary)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| `playwright` | 1.59.1 (existing) | Scrape E-Verify employer search and H1Bdata.info | Already in the project. E-Verify requires JS rendering. No new dependency. |

**Confidence:** HIGH -- Playwright is already the scraping engine. No reason to add Puppeteer or Cheerio.

#### H1Bdata.info Scraping Strategy

| Aspect | Detail |
|--------|--------|
| **URL Pattern** | `https://h1bdata.info/index.php?em={employer}&job={title}&city=&year=All+Years` |
| **Data Format** | HTML table with `<table>` > `<tr>` > `<td>` elements |
| **Fields** | Employer, Job Title, Base Salary, Location, Submit Date, Start Date, Case Status |
| **Anti-bot** | Minimal -- standard HTML page, no CAPTCHA observed. Rate-limit to 1 req/3s to be respectful. |
| **Fallback** | If blocked, fall back to DOL LCA offline data (same underlying source) |
| **Batch mode** | Use WebFetch (Claude native) since Playwright unavailable in `claude -p` |

**Confidence:** MEDIUM -- URL pattern confirmed via existing scraper repos and site inspection. Anti-bot measures may change. The site indexes DOL LCA data, so offline LCA data is a perfect fallback.

#### E-Verify Employer Search

| Aspect | Detail |
|--------|--------|
| **URL** | `https://www.e-verify.gov/e-verify-employer-search` |
| **Interaction** | JavaScript-rendered search form. Requires Playwright (`browser_navigate` + `browser_snapshot`). |
| **Fields Returned** | Employer name, workforce size (if 5+), number of hiring sites, hiring site locations by state |
| **Anti-bot** | Government site -- likely has rate limiting. Use 5s delay between requests minimum. |
| **Batch mode** | NOT available (requires Playwright). Cache aggressively (E-Verify status rarely changes). |
| **No API** | E-Verify Web Services require enrollment agreement -- not available for public scraping. Playwright-based form interaction is the only option. |

**Confidence:** MEDIUM -- E-Verify page structure confirmed but scraping specifics (form field IDs, result selectors) need runtime verification. The site updates daily at 2 AM ET per official docs.

#### Layoffs.fyi (Risk Scoring)

| Aspect | Detail |
|--------|--------|
| **Access** | Web scraping via Playwright. Data is rendered client-side. Backed by Airtable. |
| **Alternative** | Kaggle datasets (historical, not live), or manual curation of known layoff companies. |
| **Recommendation** | Do NOT build an automated scraper for v1. Instead, maintain a manual `data/layoff-watchlist.yml` file updated periodically. Scraping Airtable-backed sites is fragile and the data changes slowly enough for manual updates. |

**Confidence:** LOW -- Scraping approach is brittle. Manual watchlist is more reliable for v1.

### Caching Layer

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| JSON file cache (custom) | N/A | Cache web lookup results with TTL | Matches existing zero-dependency philosophy. No Redis, no SQLite, no external cache server. Simple `{key, data, timestamp}` JSON files in `data/cache/`. |

**Cache implementation spec:**

```javascript
// data/cache/{source}/{normalized-key}.json
{
  "key": "google-software-engineer",
  "source": "h1bdata",
  "fetched": "2026-04-09T12:00:00Z",
  "ttl_days": 30,
  "data": { /* scraped result */ }
}
```

| Cache Source | TTL | Rationale |
|-------------|-----|-----------|
| H1Bdata.info salary lookups | 30 days | LCA data updates quarterly |
| E-Verify employer status | 90 days | Enrollment status rarely changes |
| USCIS CSV index (in-memory) | Session | Rebuild on each run from local CSV files |
| Layoff watchlist | Manual | User-maintained YAML file |

**What NOT to use:**
- `node-cache` or `lru-cache` -- In-memory only, lost between runs. We need persistent cache.
- SQLite (`better-sqlite3`) -- Adds native dependency, complicates install. JSON files are sufficient for the lookup patterns (key-value by employer name).
- Redis -- Server dependency. Completely overkill for a CLI tool.

### Dashboard Visualization

#### HTML + Chart.js (Static Dashboard)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| `chart.js` | ^4.5 | Funnel charts, visa score distributions, outcome analytics, timeline views | Static HTML dashboard, no server needed. CDN-loadable (no npm install for the dashboard itself). GitHub Pages deployable. Matches existing career-ops static-file approach. |

**Confidence:** HIGH -- Chart.js 4.5.x is current stable. Well-documented, widely used.

**Chart types needed:**
- **Funnel chart** (application pipeline): Use `chartjs-chart-funnel` plugin
- **Bar chart** (approval rates by company): Built-in
- **Line chart** (OPT timeline / unemployment days remaining): Built-in
- **Doughnut chart** (visa score distribution): Built-in
- **Scatter plot** (score vs. outcome correlation): Built-in

**Dashboard generation approach:**
- Node.js script (`generate-dashboard.mjs`) reads `data/applications.md`, reports, and H-1B data
- Outputs `dashboard/index.html` with embedded Chart.js from CDN
- No build step, no bundler -- single HTML file with inline `<script>` tags
- Data passed as JSON embedded in a `<script>` block

**What NOT to use:**
- `d3.js` -- Powerful but verbose. Chart.js covers all needed chart types with 10x less code.
- `plotly.js` -- 3.5MB bundle. Overkill for the 5-6 chart types we need.
- React/Vue dashboard -- Adds framework dependency and build step. Violates zero-build philosophy.

#### Go TUI Dashboard (Terminal Dashboard)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| `bubbletea` | v1.3.10 (existing) | Terminal UI framework for visa-aware pipeline views | Already in `dashboard/`. Extends with new screens for H-1B data, OPT timeline, visa scores. |
| `lipgloss` | v1.1.0 (existing) | Terminal styling for visa dashboard components | Already in `dashboard/`. Use for color-coded visa score badges, timeline formatting. |
| `bubbles` | latest | Pre-built TUI components (tables, progress bars, viewports) | Official Charm component library. Use for H-1B data tables and OPT countdown displays. |

**Confidence:** HIGH -- Already in the codebase at these exact versions. Lipgloss v2 is in beta; stay on v1.1.0 for stability.

**What NOT to use:**
- Lipgloss v2 (beta) -- Still in beta as of early 2026. Breaking changes from v1. Wait for stable release.
- `tview` -- Different paradigm (widget-based vs Elm architecture). Would require rewriting existing dashboard code.

### OPT Timeline Tracking

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Node.js `Date` built-in | N/A | Calculate OPT expiration, unemployment day counting, cap season dates | No library needed. OPT math is simple date arithmetic. Adding `dayjs` or `luxon` for this is unnecessary overhead. |

**OPT data storage in `config/profile.yml`:**

```yaml
visa:
  type: "F-1"
  opt_start: "2026-05-15"
  opt_end: "2027-05-14"
  stem_opt: true
  stem_opt_end: "2029-05-14"
  unemployment_days_used: 12
  unemployment_limit: 150  # 90 for regular OPT, 150 for STEM OPT
  h1b_cap_filed: false
  h1b_cap_fiscal_year: null
```

**What NOT to use:**
- `moment.js` -- Deprecated. Do not add.
- `date-fns` or `luxon` -- Overkill for date difference calculations.

### Visa Sponsorship Detection (JD Analysis)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Keyword matching (custom) | N/A | Detect visa sponsorship signals in JD text | Simple regex/keyword matching against curated lists. Claude AI handles nuanced interpretation in evaluation mode. No NLP library needed. |

**Keyword lists stored in `config/visa-keywords.yml`:**

```yaml
positive_signals:
  - "visa sponsorship available"
  - "will sponsor"
  - "sponsorship provided"
  - "H-1B"
  - "immigration support"

negative_signals:
  - "no visa sponsorship"
  - "must be authorized to work"
  - "no sponsorship"
  - "US citizen or permanent resident only"
  - "unable to sponsor"
  - "will not sponsor"

ambiguous_signals:
  - "authorized to work in the US"  # Could go either way
  - "EAD"  # Technically valid for OPT holders
```

**What NOT to use:**
- `compromise` or `natural` (NLP libraries) -- Visa keyword detection is pattern matching, not NLP. Claude handles the semantic analysis during evaluation.

### Fuzzy Matching (Employer Name Normalization)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Custom normalizer + `string-similarity` | ^4.0 | Match company names from JDs to USCIS/H1Bdata records | Company names vary: "Google LLC" vs "Google Inc" vs "Alphabet Inc." Need Dice coefficient or similar for fuzzy matching. `string-similarity` is tiny (3KB), zero dependencies, does exactly this. |

**Confidence:** MEDIUM -- `string-similarity` is stable and widely used. Alternative is writing custom Levenshtein, but no reason to when this package exists.

**Normalization pipeline:**
1. Lowercase
2. Remove suffixes: LLC, Inc, Corp, Corporation, Ltd, Co, Company
3. Remove punctuation
4. Trim whitespace
5. Compare with `string-similarity.compareTwoStrings()` -- threshold 0.8 for match

**What NOT to use:**
- `fuse.js` -- Full fuzzy search library with scoring. Overkill for 1:1 name comparison.
- `fuzzball` -- Python port, large. We need one function, not a library.

## Complete New Dependencies

### Node.js (npm install)

```bash
# Production dependencies
npm install papaparse string-similarity

# No new dev dependencies needed
```

**Total new dependencies: 2** (both are small, zero-dependency packages)

### Go (dashboard/)

```bash
# Add bubbles for table/progress components
cd dashboard && go get github.com/charmbracelet/bubbles
```

### CDN (HTML dashboard, no install)

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.5/dist/chart.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chartjs-chart-funnel@4/dist/chartjs-chart-funnel.min.js"></script>
```

## Data Directory Structure

```
data/
  h1b/
    uscis-hub/          # USCIS H-1B Employer Data Hub CSVs (one per FY)
      FY2024.csv
      FY2025.csv
    lca/                # DOL LCA disclosure data (pre-converted to CSV)
      LCA_FY2024.csv
  cache/
    h1bdata/            # Cached H1Bdata.info lookups
    everify/            # Cached E-Verify lookups
  layoff-watchlist.yml  # Manual layoff tracking
config/
  visa-keywords.yml     # Sponsorship detection keywords
```

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| CSV parsing | PapaParse | fast-csv | Slower on large files despite the name; more complex streaming API |
| CSV parsing | PapaParse | csv-parse | Verbose stream-only API for simple load-and-filter pattern |
| Caching | JSON files | SQLite (better-sqlite3) | Adds native dependency; JSON files sufficient for key-value employer lookups |
| Caching | JSON files | node-cache / lru-cache | In-memory only; need persistence between CLI runs |
| Charts | Chart.js CDN | D3.js | 10x more code for the same charts; D3 is for custom visualizations, not standard chart types |
| Charts | Chart.js CDN | Plotly.js | 3.5MB bundle; overkill for 5 chart types |
| Dashboard | Static HTML | React/Next.js | Adds build step, framework dependency; violates zero-build philosophy |
| Fuzzy match | string-similarity | fuse.js | Fuse is a full search engine; we need one comparison function |
| Date math | Built-in Date | dayjs/luxon | OPT calculations are simple arithmetic; no timezone complexity |
| TUI styling | Lipgloss v1.1.0 | Lipgloss v2 | v2 still in beta, breaking API changes; stay stable |
| Layoff data | Manual YAML watchlist | Layoffs.fyi scraper | Airtable-backed scraping is brittle; data changes slowly enough for manual curation |
| NLP for JDs | Keyword lists + Claude | compromise/natural | Visa detection is pattern matching; Claude handles semantics in eval mode |
| LCA XLSX | Pre-convert to CSV | xlsx/exceljs library | Avoids adding heavy dependency for one-time conversion |

## Integration Points with Existing System

| Existing Component | How Visa Module Integrates |
|--------------------|---------------------------|
| `modes/oferta.md` (evaluation) | Add visa friendliness score as new dimension; reads USCIS data + cache |
| `modes/scan.md` (portal scanning) | Add `visa_filter` option to skip non-sponsoring companies |
| `modes/deep.md` (company research) | Add H-1B filing history and E-Verify status to research output |
| `config/profile.yml` | Add `visa:` section for OPT dates, unemployment tracking |
| `data/applications.md` | Add visa score column to tracker |
| `batch/batch-prompt.md` | Add visa scoring instructions for batch evaluation mode |
| `dashboard/` (Go TUI) | Add new screens: H-1B lookup, OPT countdown, visa score summary |
| `generate-pdf.mjs` | No changes needed -- visa info goes in report, not CV |
| `doctor.mjs` | Add checks: USCIS CSV freshness, visa config presence |

## Sources

- USCIS H-1B Employer Data Hub: https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub
- DOL Foreign Labor Certification Performance Data: https://www.dol.gov/agencies/eta/foreign-labor/performance
- DOL LCA Record Layout: https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Record_Layout_FY2024_Q4.pdf
- E-Verify Employer Search: https://www.e-verify.gov/e-verify-employer-search
- H1Bdata.info: https://h1bdata.info/
- Chart.js: https://www.chartjs.org/docs/latest/ (v4.5.x)
- PapaParse: https://www.papaparse.com/
- Bubble Tea: https://github.com/charmbracelet/bubbletea (v1.3.10)
- Lipgloss: https://github.com/charmbracelet/lipgloss (v1.1.0, v2 beta available)
- H1B_Hub GitHub (USCIS CSV parsing reference): https://github.com/JohnBroberg/H1B_Hub
- H1Bdata.info scraper reference: https://github.com/poeticcapybara/h1b
- string-similarity: https://www.npmjs.com/package/string-similarity

---

*Stack research: 2026-04-09*
