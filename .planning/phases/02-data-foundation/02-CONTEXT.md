# Phase 2: Data Foundation - Context

**Gathered:** 2026-04-10
**Status:** Ready for planning

<domain>
## Phase Boundary

Visa data infrastructure for all downstream features: USCIS H-1B CSV download/storage, file-based cache layer with configurable TTLs, visa config schema (config/visa.yml), employer name alias map, feature toggle via file existence, gitignore + update-system protection, and doctor.mjs integration.

This phase does NOT implement sponsorship detection, visa scoring, or OPT tracking -- those build on this foundation in Phases 3-4.

</domain>

<decisions>
## Implementation Decisions

### USCIS Data Strategy
- **D-01:** Ship a bundled sample CSV in data/visa/sample/ for instant testing, plus a download script (download-uscis.mjs) for real USCIS H-1B employer data
- **D-02:** Cover FY2020-current (~50MB total). 5+ years captures pre/post-COVID sponsorship trends
- **D-03:** Quarterly manual refresh -- script checks local file dates and prompts user to re-download if >90 days old. No auto-download without user consent

### Cache Architecture
- **D-04:** JSON files in data/visa/cache/. One file per cache key. Simple, inspectable, gitignored. Matches existing file-based project philosophy
- **D-05:** Cache keys follow source-company-hash pattern (e.g., uscis-google-a1b2c3.json). Source prefix enables easy clearing by type
- **D-06:** Sensible TTL defaults baked in (USCIS: 90d, E-Verify: 7d, salary: 30d) with per-source override available in config/visa.yml

### Visa Config Schema
- **D-07:** Separate config/visa.yml file for all visa settings. Clean separation from profile.yml. File existence acts as feature toggle
- **D-08:** Minimum viable config: visa_status (F-1/H-1B/etc) + sponsorship_mode (hard_filter/score_penalty/info_only). OPT dates added in Phase 4
- **D-09:** Ship config/visa.example.yml as commented template, consistent with existing profile.example.yml onboarding pattern

### Feature Toggle Design
- **D-10:** File existence check: if config/visa.yml exists, visa features activate. No file = no visa features. Zero config for non-F1 users
- **D-11:** Silent skip degradation: modes check for visa.yml at start, skip all visa sections silently if missing. Reports look identical to current career-ops
- **D-12:** Both USER_PATHS + .gitignore protection: add data/visa/ and config/visa.yml to update-system.mjs USER_PATHS array AND .gitignore

### Employer Name Matching
- **D-13:** YAML alias map at config/employer-aliases.yml mapping brand names to USCIS legal entities (Google -> Alphabet Inc., Meta -> Meta Platforms Inc.). Ship with 50+ common mappings, user can add custom
- **D-14:** Alias map lookup + normalized exact match. Normalize: lowercase, strip Inc/LLC/Corp suffixes, trim whitespace. No fuzzy/Levenshtein to avoid false positives

### Doctor.mjs Integration
- **D-15:** Optional visa section in doctor.mjs: if config/visa.yml exists, run visa checks (USCIS data present, cache dir writable, alias map exists). If no visa.yml, skip silently

### Directory Layout
- **D-16:** Flat structure under data/visa/: uscis/ for CSVs, cache/ for JSON lookups, sample/ for bundled test data. Config at config/visa.yml, config/visa.example.yml, config/employer-aliases.yml

### Claude's Discretion
- USCIS CSV column mapping and parsing implementation details
- Cache file internal JSON structure (metadata + payload)
- Download script error handling and retry logic
- Sample CSV size and content selection

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Existing Scripts
- `update-system.mjs` -- USER_PATHS array (line 75-86) must be extended with visa paths
- `doctor.mjs` -- Health check script to extend with optional visa section
- `analyze-patterns.mjs` -- Already has visa/geo-restriction pattern matching (line 204)

### Config Patterns
- `config/profile.example.yml` -- Template pattern to follow for visa.example.yml
- `templates/portals.example.yml` -- Another example of the copy-to-activate pattern

### Data Contract
- `DATA_CONTRACT.md` -- Must be updated to list new user-layer files (config/visa.yml, data/visa/)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `update-system.mjs` USER_PATHS array: established pattern for protecting user files from system updates
- `doctor.mjs` health check pattern: existing checks for Node version, Playwright, cv.md, profile.yml, portals.yml
- `.gitignore` already has data/ and output/ patterns

### Established Patterns
- All scripts are standalone .mjs files with `#!/usr/bin/env node`
- Configuration in YAML, data in Markdown/TSV, scripts self-contained (no shared imports)
- File-based everything: no databases, no in-memory-only state
- Kebab-case filenames, camelCase functions, SCREAMING_SNAKE constants

### Integration Points
- `.gitignore` needs data/visa/ and config/visa.yml entries
- `update-system.mjs` USER_PATHS needs data/visa/ and config/visa.yml
- `doctor.mjs` needs optional visa health checks
- CLAUDE.md onboarding section may reference visa setup

</code_context>

<specifics>
## Specific Ideas

- Bundled sample should be small enough to not bloat the repo but representative enough for testing
- Employer aliases should cover the top 50+ H-1B sponsors (FAANG, major consultancies, etc.)
- Cache files should be human-readable JSON for debugging

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 02-data-foundation*
*Context gathered: 2026-04-10*
