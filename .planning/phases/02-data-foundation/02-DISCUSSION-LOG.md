# Phase 2: Data Foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md -- this log preserves the alternatives considered.

**Date:** 2026-04-10
**Phase:** 02-data-foundation
**Areas discussed:** USCIS data strategy, Cache architecture, Visa config schema, Feature toggle design, Employer name matching, Doctor.mjs integration, Directory layout

---

## USCIS Data Strategy

| Option | Description | Selected |
|--------|-------------|----------|
| Auto-download script | Node.js script fetches CSVs from USCIS Data Hub | |
| Manual download + instructions | README instructions for manual CSV download | |
| Bundled sample + auto-download | Ship sample CSV for testing + download script for real data | ✓ |

**User's choice:** Bundled sample + auto-download
**Notes:** Best onboarding experience -- users can test immediately

| Option | Description | Selected |
|--------|-------------|----------|
| FY2020-current | 5+ years, ~50MB, captures pre/post-COVID patterns | ✓ |
| FY2022-current | 3 years, ~30MB, limited trends | |
| All available (FY2017+) | Maximum history, ~80MB+ | |

**User's choice:** FY2020-current

| Option | Description | Selected |
|--------|-------------|----------|
| Quarterly manual | Check file dates, prompt if >90 days old | ✓ |
| Auto-check on startup | Silent auto-download when stale | |
| On-demand only | User must explicitly run script | |

**User's choice:** Quarterly manual

---

## Cache Architecture

| Option | Description | Selected |
|--------|-------------|----------|
| JSON files in data/visa/cache/ | One JSON per cache key, inspectable, gitignored | ✓ |
| Single SQLite database | Structured queries but adds dependency | |
| In-memory with JSON persistence | Fast but risks data loss on crash | |

**User's choice:** JSON files in data/visa/cache/

| Option | Description | Selected |
|--------|-------------|----------|
| source-company-hash | e.g., uscis-google-a1b2c3.json, easy to clear by type | ✓ |
| Flat hash only | Opaque filenames | |
| Nested directories | Deeper structure per source | |

**User's choice:** source-company-hash

| Option | Description | Selected |
|--------|-------------|----------|
| Defaults with override in visa.yml | Sensible defaults (90d/7d/30d), user can override | ✓ |
| Hardcoded defaults only | Simple but inflexible | |
| Fully configurable | All TTLs required in visa.yml | |

**User's choice:** Defaults with override in visa.yml

---

## Visa Config Schema

| Option | Description | Selected |
|--------|-------------|----------|
| Separate config/visa.yml | Dedicated file, clean separation, existence = toggle | ✓ |
| Section in profile.yml | Fewer files but mixes concerns | |
| Both visa.yml + profile.yml link | Most flexible but two places to look | |

**User's choice:** Separate config/visa.yml

| Option | Description | Selected |
|--------|-------------|----------|
| Status + sponsorship mode | Minimal: visa_status + sponsorship_mode | ✓ |
| Full config upfront | Everything including OPT dates | |
| Status only | Ultra-minimal, missing sponsorship_mode | |

**User's choice:** Status + sponsorship mode

| Option | Description | Selected |
|--------|-------------|----------|
| config/visa.example.yml | Commented template, consistent with profile.example.yml | ✓ |
| Auto-generate on first run | Interactive setup if missing | |
| Both template + interactive | Best UX but more code | |

**User's choice:** config/visa.example.yml

---

## Feature Toggle Design

| Option | Description | Selected |
|--------|-------------|----------|
| File existence check | visa.yml exists = active, no file = no features | ✓ |
| Explicit enabled flag | visa.yml has enabled: true/false | |
| Profile.yml flag | profile.yml gets visa_features: true | |

**User's choice:** File existence check

| Option | Description | Selected |
|--------|-------------|----------|
| Silent skip | Skip visa sections silently if no config | ✓ |
| Info message once | Light nudge on first run without config | |
| Always silent | Never mention visa features unless config exists | |

**User's choice:** Silent skip

| Option | Description | Selected |
|--------|-------------|----------|
| Both USER_PATHS + gitignore | Add to both for maximum safety | ✓ |
| Add to USER_PATHS | Protect via update-system.mjs | |
| Gitignore only | Rely on .gitignore | |

**User's choice:** Both USER_PATHS + gitignore

---

## Employer Name Matching

| Option | Description | Selected |
|--------|-------------|----------|
| YAML file with manual curation | config/employer-aliases.yml, ships with 50+ mappings | ✓ |
| Inline in visa.yml | Small section in visa.yml | |
| Auto-infer from USCIS data | Build automatically from CSV | |

**User's choice:** YAML file with manual curation

| Option | Description | Selected |
|--------|-------------|----------|
| Alias map + normalized exact match | Alias lookup then normalize + exact match, no false positives | ✓ |
| Alias + substring/contains | Catches more but risks false positives | |
| Full fuzzy (Levenshtein) | Most flexible but hardest to debug | |

**User's choice:** Alias map + normalized exact match

---

## Doctor.mjs Integration

| Option | Description | Selected |
|--------|-------------|----------|
| Optional visa section | If visa.yml exists, run checks; if not, skip silently | ✓ |
| Always show visa status | Doctor always reports visa setup state | |
| Separate visa doctor command | New visa-doctor.mjs script | |

**User's choice:** Optional visa section

---

## Directory Layout

| Option | Description | Selected |
|--------|-------------|----------|
| Flat under data/visa/ | uscis/, cache/, sample/ subdirs. Config in config/ | ✓ |
| Nested by source | sources/uscis/, sources/everify/, etc. | |
| Minimal flat | Everything in data/visa/ with no subdirs | |

**User's choice:** Flat under data/visa/

---

## Claude's Discretion

- USCIS CSV column mapping and parsing details
- Cache file internal JSON structure
- Download script error handling and retry logic
- Sample CSV size and content selection

## Deferred Ideas

None -- discussion stayed within phase scope
