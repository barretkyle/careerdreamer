# Project Research Summary

**Project:** Career-Ops F-1 Visa Module
**Domain:** F-1 visa-aware job search automation (brownfield extension to existing career-ops pipeline)
**Researched:** 2026-04-09
**Confidence:** MEDIUM-HIGH

## Executive Summary

The F-1 visa module extends career-ops with visa-friendliness scoring that integrates directly into the existing JD evaluation pipeline. The killer differentiator is that no competing tool (FrogHire, H1BGrader, MyVisaJobs, Interstride) combines visa data with JD-to-CV match scoring -- they are either passive databases or simple trackers. Career-ops will be the only tool that produces a single holistic score answering "should I, as an F-1 student, apply to this specific role at this specific company?" The module adds only 2 new npm dependencies (papaparse, string-similarity), uses existing Playwright for scraping, and stores all data as JSON/YAML/CSV files consistent with the zero-build, file-based philosophy.

The recommended approach is a 5-phase build starting with the data foundation (USCIS CSV parsing, cache layer, config schema), then evaluation integration (Block G injection into oferta.md), then tracking/feedback, then discovery/intelligence, and finally dashboard visualization. This ordering is driven by a clear dependency chain: every downstream feature needs the visa data layer, and the evaluation integration is the core value proposition that should ship as early as possible. The architecture uses conditional activation -- Block G only runs if `config/visa.yml` exists, making the feature completely invisible to users who do not need it.

The top risks are: (1) employer name mismatch between USCIS legal entity names and JD brand names, which requires fuzzy matching plus a curated alias map; (2) keyword negation failures where "will not sponsor" gets misdetected because "sponsor" is present; (3) OPT unemployment day miscounting, which has real immigration consequences; and (4) data contract violations where sensitive visa PII leaks into system-layer files. All four have concrete mitigations documented in the pitfalls research. The stale cache problem (E-Verify status changing between lookups) requires differentiated TTLs: 7 days for E-Verify, 30 days for salary data, quarterly for USCIS CSV.

## Key Findings

### Recommended Stack

The module preserves career-ops zero-build philosophy. Only 2 new npm packages are needed, plus a CDN-loaded charting library for the HTML dashboard. All existing infrastructure (Node.js ESM, Playwright, YAML/Markdown data) is reused.

**Core technologies:**
- **PapaParse** (^5.5): CSV parsing for USCIS H-1B Data Hub files (50-100MB per fiscal year, 500K+ rows in LCA data) -- outperforms fast-csv on large files, streaming support, zero dependencies
- **string-similarity** (^4.0): Fuzzy matching of employer names between JDs and USCIS records -- 3KB, zero dependencies, Dice coefficient comparison
- **Playwright** (1.59.1, existing): E-Verify employer search scraping and H1Bdata.info fallback -- already in project, no new dependency
- **Chart.js** (^4.5, CDN): HTML dashboard visualizations (funnel, bar, line, doughnut charts) -- no npm install, no build step
- **JSON file cache** (custom): Persistent cache for web lookups with TTL -- one JSON file per company in `data/visa/cache/`, no database needed
- **Built-in Date** (Node.js): OPT timeline calculations -- simple arithmetic, no date library warranted

**Critical version notes:** Stay on Lipgloss v1.1.0 for Go TUI (v2 is beta with breaking changes). Do NOT add xlsx/exceljs -- pre-convert DOL LCA Excel files to CSV manually.

### Expected Features

**Must have (table stakes):**
- Visa sponsorship keyword detection in JDs (regex-based, negative-pattern-first)
- H-1B employer history lookup via USCIS CSV (offline-first, fuzzy-matched)
- E-Verify employer status check (Playwright-scraped, cached)
- Composite visa-friendliness score (1-5 scale, weighted: 30% H-1B history, 30% JD signals, 20% E-Verify, 10% company size, 10% cap timing)
- OPT unemployment day tracking (date arithmetic, warnings at 60/30/14 days)
- H-1B cap season timeline awareness (config-driven dates, contextual warnings)
- Visa filter mode in scanner (hard_filter / score_penalty / info_only)

**Should have (differentiators):**
- Integrated visa score in JD evaluation (Block G -- the killer feature, no competitor does this)
- Sponsor feedback loop / blacklist (simple YAML override for user corrections)
- H-1B salary benchmarking (prevailing wage floor for comp evaluation)
- Visa-friendly company portal presets (curated portals.yml entries)
- Outcome tracking with visa correlation (extends analyze-patterns.mjs)

**Defer (v2+):**
- Proactive company discovery from USCIS data (high complexity, needs solid data layer first)
- Offer risk scoring (multiple fragile scraping sources)
- Network/referral probability scoring (partially manual, privacy concerns)
- Cap season urgency engine (refinement, only useful Feb-April)

### Architecture Approach

The module injects at well-defined seams in the existing system: a new Block G in the evaluation flow (oferta.md and batch-prompt.md), a separate `config/visa.yml` for feature activation, and a `data/visa/` directory tree for all visa data. The key design decision is conditional activation -- visa features are completely invisible unless `config/visa.yml` exists. New `.mjs` scripts follow the existing pattern of dual-purpose modules (importable + CLI with JSON output). The HTML dashboard is separate from the Go TUI dashboard -- different tools for different purposes.

**Major components:**
1. **config/visa.yml** -- User config: OPT dates, H-1B mode, preferences. Feature toggle (file exists = on).
2. **visa-lookup.mjs** -- Query interface: USCIS CSV parsing, web lookups, cache integration. CLI + importable module.
3. **visa-cache.mjs** -- Cache manager: get/set/expire with differentiated TTLs per source.
4. **modes/visa.md** -- Block G evaluation instructions, conditionally included by oferta.md.
5. **data/visa/** -- All visa data: USCIS CSVs (uscis/), web lookup cache (cache/), outcomes tracking (outcomes.json).

### Critical Pitfalls

1. **Employer name mismatch** (#1, Critical) -- USCIS uses legal entity names ("Alphabet Inc.") while JDs use brand names ("Google"). Mitigate with fuzzy matching (string-similarity, threshold 0.8), normalization (strip Inc/LLC/Corp), and a curated alias map (`config/company-aliases.yml`) shipping with 50-100 common mappings. Never return a definitive "no history" on low-confidence matches.

2. **Keyword negation failures** (#2, Critical) -- "Will not sponsor" contains "sponsor." Mitigate with negative-pattern-first detection: check denial patterns (`not.*sponsor`, `unable to.*sponsor`, `citizen or permanent resident`) before affirmative ones. Classify as WILL_SPONSOR / WONT_SPONSOR / UNKNOWN, never infer from silence. Build a test suite of 50+ real JD snippets.

3. **OPT unemployment day miscounting** (#3, Critical) -- 150-day STEM OPT limit is cumulative (includes initial 90 days), weekends count, international travel counts. Miscounting has real immigration consequences. Mitigate with comprehensive unit tests, mandatory disclaimer ("consult your DSO"), and never auto-updating visa dates.

4. **Data contract / PII violations** (#5, Critical) -- Visa dates and employment gaps are sensitive PII. Must go in user-layer files only (config/visa.yml, data/visa/). Update .gitignore and USER_PATHS in update-system.mjs in the very first PR. Add pre-commit checks for visa data in system-layer files.

5. **Stale cache leading to wrong decisions** (#4, Critical) -- E-Verify enrollment can change anytime. Differentiate TTLs: 7 days for E-Verify, 30 days for salary data. Always display cache date. Add a forced re-verify command for E-Verify before final decisions.

## Implications for Roadmap

Based on combined research, the dependency chain and feature groupings suggest 5 phases:

### Phase 1: Data Foundation
**Rationale:** Every other component depends on being able to query visa data. The cache layer, USCIS CSV parser, and config schema must exist before anything else can work.
**Delivers:** `config/visa.yml` schema + example, `visa-cache.mjs`, `visa-lookup.mjs` (USCIS CSV parse + query), `config/company-aliases.yml` starter set, `config/visa-keywords.yml`, data directory structure, .gitignore and USER_PATHS updates.
**Addresses features:** H-1B employer history lookup, employer name fuzzy matching
**Avoids pitfalls:** #1 (employer name mismatch -- solved here with fuzzy matching + alias map), #5 (data contract -- .gitignore/USER_PATHS set up in first PR), #6 (CSV schema drift -- schema validator on import)

### Phase 2: Evaluation Integration
**Rationale:** This is the core value proposition. Once the data layer exists, inject visa scoring into the evaluation flow. This is what no competitor does.
**Delivers:** `modes/visa.md` (Block G instructions), oferta.md modification (conditional Block G), batch-prompt.md modification, JD keyword detection (sponsorship signals), composite visa score calculation, report section for visa assessment.
**Addresses features:** Visa sponsorship keyword detection, composite visa-friendliness score, integrated visa score in evaluation (the killer differentiator), visa filter mode
**Avoids pitfalls:** #2 (negation failures -- negative-pattern-first approach, test suite), #8 (batch mode -- WebFetch fallback designed from day one), #14 (report collision -- extend existing reports, no parallel files)

### Phase 3: OPT Timeline + Cap Season
**Rationale:** Independent of evaluation integration but high-anxiety features for F-1 students. Pure date arithmetic, no external dependencies. Can be built in parallel with Phase 2 if resources allow.
**Delivers:** OPT unemployment day tracker (in dashboard and CLI output), H-1B cap season timeline awareness (config-driven calendar), warnings at threshold levels (60/30/14 days remaining), cap-gap extension logic (Jan 2025 rule).
**Addresses features:** OPT unemployment day tracking, H-1B cap season timeline awareness
**Avoids pitfalls:** #3 (miscounting -- cumulative counting, comprehensive test suite, mandatory disclaimer), #11 (outdated timing -- config-driven calendar file with last_verified date)

### Phase 4: Enrichment + Feedback
**Rationale:** Once evaluations produce visa scores, add enrichment sources (E-Verify, salary benchmarking) and feedback mechanisms. E-Verify is critical for STEM OPT users but not blocking for initial OPT.
**Delivers:** E-Verify status check (Playwright + WebFetch fallback), H-1B salary benchmarking (H1Bdata.info + LCA data), sponsor blacklist/whitelist (visa-overrides.yml), visa-friendly portal presets, outcome tracking data structure (outcomes.json schema).
**Addresses features:** E-Verify employer status, H-1B salary benchmarking, feedback loop, visa-friendly portal presets, outcome tracking foundation
**Avoids pitfalls:** #4 (stale cache -- differentiated TTLs, 7 days for E-Verify), #7 (scraper fragility -- response validation, health check, graceful degradation), #9 (calibration -- outcome data structure designed now)

### Phase 5: Intelligence + Visualization
**Rationale:** Requires accumulated data from Phases 1-4. Discovery needs the data layer + outcome patterns. Dashboard needs outcomes data to visualize. These are the "making it great" features, not the "making it work" features.
**Delivers:** Proactive company discovery (visa-discover.mjs), outcome correlation analysis (extend analyze-patterns.mjs), HTML dashboard (Chart.js, visa-dashboard.mjs), Go TUI visa screens, score calibration analysis.
**Addresses features:** Proactive company discovery, outcome tracking with correlation, offer risk scoring (deep mode enhancement), network/referral scoring
**Avoids pitfalls:** #10 (privacy -- .gitignore + opt-in + anonymized dashboard), #13 (layoff data instability -- multiple sources, supplementary-only weight)

### Phase Ordering Rationale

- **Dependency-driven:** Phases 1-2 form the critical path (data layer then evaluation integration). Everything else depends on these.
- **Value-driven:** Phase 2 delivers the killer feature (integrated visa + JD scoring) as early as possible. Users get value after just 2 phases.
- **Risk-driven:** The hardest pitfalls (#1, #2, #5) are confronted in Phases 1-2 where they can be solved before downstream features depend on them.
- **Independence-exploitable:** Phase 3 (OPT/cap season) is independent and can be built in parallel with Phase 2.
- **Graceful degradation:** Each phase adds value but the system works without later phases. Phase 1+2 alone is a viable MVP.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1:** USCIS CSV exact column names need runtime verification (MEDIUM confidence from secondary sources). Download one file and validate schema before finalizing the parser.
- **Phase 4:** E-Verify scraping specifics (form field IDs, result selectors) need runtime verification (LOW confidence). H1Bdata.info URL patterns and anti-bot measures need fresh testing.

Phases with standard patterns (skip research-phase):
- **Phase 2:** Keyword detection is well-understood regex work. Block G injection follows existing oferta.md patterns exactly.
- **Phase 3:** OPT calculations are pure date arithmetic with well-documented USCIS rules. No external dependencies.
- **Phase 5:** Chart.js dashboard generation and Go TUI extensions follow established patterns in the codebase.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Only 2 new deps (papaparse, string-similarity), both well-established. All other tech is existing or CDN-loaded. |
| Features | MEDIUM-HIGH | Table stakes verified against 5 competing tools. Differentiator (integrated scoring) is clearly novel. Feature dependencies well-mapped. |
| Architecture | HIGH | Brownfield extension -- existing patterns (modes, scripts, config, data contract) are well-documented and directly applicable. Conditional activation via config file is clean. |
| Pitfalls | HIGH for #1-5, MEDIUM for #6-10 | Critical pitfalls verified against USCIS official sources and existing codebase constraints. Scraping pitfalls are inherently uncertain. |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- **USCIS CSV exact schema:** Column headers reconstructed from secondary sources. Must download one file and verify before finalizing parser code. Low risk (schema is close, just needs exact header strings).
- **E-Verify scraping feasibility:** Form field IDs and result page structure are unverified. May need Playwright exploration session before Phase 4 implementation. Medium risk (government sites change).
- **H1Bdata.info anti-bot status:** Site inspection needed to confirm current scraping viability. Fallback to offline LCA data exists, so this is not blocking.
- **Composite score weight calibration:** Initial weights (30/30/20/10/10) are educated guesses. Will need 20+ tracked outcomes to validate. Ship with explicit "v1 estimates" disclaimer.
- **Cap-gap extension rules post-Jan 2025:** The DHS Final Rule changed cap-gap end dates to April 1. Need to verify no further regulatory changes have occurred since.
- **DOL LCA column name drift:** Field names vary slightly between fiscal years. Parser should normalize headers on load. Verify with current year record layout PDF.

## Sources

### Primary (HIGH confidence)
- USCIS H-1B Employer Data Hub -- data source, CSV schema, fiscal year coverage
- USCIS STEM OPT Extension -- STEM OPT requirements, E-Verify mandate
- DHS Study in the States: Unemployment Counter -- official unemployment day counting rules
- DOL Foreign Labor Certification Performance Data -- LCA disclosure data, record layouts
- USCIS Cap-Gap Extension Policy -- Jan 2025 rule change
- Existing codebase: DATA_CONTRACT.md, modes/oferta.md, batch/batch-prompt.md, analyze-patterns.mjs -- direct code review

### Secondary (MEDIUM confidence)
- PapaParse -- CSV parsing benchmarks and API
- string-similarity -- fuzzy matching capabilities
- Chart.js -- charting capabilities (v4.5.x)
- FrogHire.ai, H1BGrader, MyVisaJobs -- competitor feature analysis

### Tertiary (LOW confidence)
- H1Bdata.info scraping specifics -- URL patterns confirmed but anti-bot measures may have changed
- E-Verify employer search page structure -- needs runtime verification before implementation
- Layoffs.fyi data access -- Airtable-backed, fragile, recommended manual watchlist instead

---
*Research completed: 2026-04-09*
*Ready for roadmap: yes*
