# Phase 3: Sponsorship Detection + Visa Scoring - Context

**Gathered:** 2026-04-10
**Status:** Ready for planning

<domain>
## Phase Boundary

JD sponsorship signal detection (keyword + AI hybrid), H-1B employer history querying from USCIS CSV data, composite visa-friendliness score calculation, and integration into the existing evaluation pipeline (oferta, batch, scan modes). Builds on Phase 2's data foundation (download-uscis.mjs, visa-cache.mjs, employer-aliases.yml, config/visa.yml toggle).

This phase does NOT implement E-Verify lookup, salary benchmarking, or OPT timeline tracking -- those are Phases 4-5.

</domain>

<decisions>
## Implementation Decisions

### JD Signal Detection
- **D-01:** Hybrid classification approach -- keyword lists run first (deterministic, fast), Claude AI fallback runs automatically for JDs that remain UNKNOWN after keyword scan
- **D-02:** Keywords stored in external YAML config file (config/sponsorship-keywords.yml), not hardcoded. System layer file, updatable. Users can extend with custom keywords
- **D-03:** Three-tier classification output: WILL_SPONSOR / WONT_SPONSOR / UNKNOWN
- **D-04:** Government/defense keywords ('security clearance', 'TS/SCI', 'US citizen required', 'ITAR') auto-classify as WONT_SPONSOR via the negative keyword list

### H-1B History Lookup
- **D-05:** Employer name matching follows Phase 2 pattern: alias map lookup first (employer-aliases.yml), then normalized exact match (lowercase, strip Inc/LLC/Corp). No fuzzy matching
- **D-06:** Four metrics surfaced per employer: petition counts (approvals + denials), approval rate percentage, year-over-year trend (rising/declining/stable), multi-year history window (3-5 years)
- **D-07:** Results cached via visa-cache.mjs with USCIS TTL (90 days per Phase 2 D-06)

### Visa Score Formula
- **D-08:** Composite visa-friendliness score on 1-5 scale with VSCO-01 weights: JD signals (30%), H-1B history (30%), E-Verify (20%), Company size (10%), STEM job (10%)
- **D-09:** Missing components (E-Verify, company size, STEM -- not yet implemented) default to neutral (3/5). Score is always "complete" from user perspective, accuracy improves as later phases fill in real data
- **D-10:** Visa score appears as separate Block G in evaluation reports, additive to existing A-F total. Configurable weight controls how much visa score affects final score
- **D-11:** Score penalties per Phase 2 D-08 sponsorship_mode: hard_filter skips before evaluation, score_penalty applies -0.7 (WONT_SPONSOR) / -0.3 (UNKNOWN), info_only shows data without score impact

### Scoring Edge Cases
- **D-12:** Zero H-1B filing companies scored based on inferred company size from JD text: large company with zero filings = low score (likely won't sponsor), small/new company = neutral (may be new sponsor)
- **D-13:** Company size inferred from JD signals: 'Fortune 500', 'Series A', employee count mentions, etc. No external API required

### Evaluation Integration
- **D-14:** In hard_filter mode, keyword detection runs BEFORE full A-F evaluation. WONT_SPONSOR JDs immediately SKIPped -- no report, no PDF, no tokens spent
- **D-15:** Batch mode (claude -p workers) includes full visa analysis inline. Keywords + USCIS CSV lookup work in headless mode. AI fallback uses same Claude context
- **D-16:** Portal scanner (scan mode) flags offers with sponsorship indicator column but does NOT filter. All offers surfaced, user decides what to evaluate

### Claude's Discretion
- Block G report section layout and formatting details
- Sponsorship keyword list curation and categorization
- AI fallback prompt engineering for UNKNOWN JD classification
- Trend calculation algorithm (rising/declining/stable thresholds)
- How visa score weight integrates additively with A-F average

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase 2 Foundation (built, available now)
- `download-uscis.mjs` -- USCIS CSV download script; CSV file naming pattern and column format
- `visa-cache.mjs` -- Cache API (cacheKey, cacheGet, cacheSet, cacheClear, cacheStats); duplicate inline per project convention
- `config/employer-aliases.yml` -- Brand-to-legal-entity alias map (70 entries); lookup pattern
- `config/visa.example.yml` -- Visa config schema: visa_status, sponsorship_mode, sponsorship_penalties, cache_ttl
- `data/visa/sample/h1b_sample.csv` -- Sample CSV for testing; column format reference

### Existing Modes to Extend
- `modes/oferta.md` -- Full A-F evaluation mode; Block G insertion point
- `batch/batch-prompt.md` -- Batch worker template; visa analysis inline integration
- `modes/scan.md` -- Portal scanner; sponsorship flag column addition
- `modes/_shared.md` -- Shared scoring rules; visa score integration point

### Config and Data Contract
- `DATA_CONTRACT.md` -- Must add new system-layer files (sponsorship-keywords.yml)
- `update-system.mjs` -- SYSTEM_PATHS for new system files; USER_PATHS already has visa data

### Requirements
- `.planning/REQUIREMENTS.md` §Sponsorship Detection (SPNS-01 through SPNS-08)
- `.planning/REQUIREMENTS.md` §H-1B Data (H1B-02, H1B-03)
- `.planning/REQUIREMENTS.md` §Visa Score (VSCO-01 through VSCO-04)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `visa-cache.mjs` cache functions: cacheKey(), cacheGet(), cacheSet() -- duplicate inline per project convention (no shared imports)
- `config/employer-aliases.yml`: 70 pre-mapped brand names for H-1B lookup
- `data/visa/sample/h1b_sample.csv`: 17-row test fixture with multi-year, multi-employer data for offline testing
- `analyze-patterns.mjs` line 204: already has visa/geo-restriction pattern matching -- reference for keyword design

### Established Patterns
- Standalone .mjs scripts with shebang, JSDoc header, __dirname setup, async main, process.exit
- No shared imports -- each script duplicates helpers (e.g., cache functions, normalizeStatus)
- YAML for configuration, markdown tables for reports
- File existence as feature toggle (config/visa.yml)

### Integration Points
- `modes/oferta.md`: Insert Block G after existing Block F in evaluation flow
- `batch/batch-prompt.md`: Add visa analysis step in worker evaluation pipeline
- `modes/scan.md`: Add sponsorship column to scan results output
- `modes/_shared.md`: Add visa score dimension to scoring framework

</code_context>

<specifics>
## Specific Ideas

No specific requirements -- open to standard approaches for keyword list curation, report formatting, and score visualization.

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 03-sponsorship-detection-visa-scoring*
*Context gathered: 2026-04-10*
