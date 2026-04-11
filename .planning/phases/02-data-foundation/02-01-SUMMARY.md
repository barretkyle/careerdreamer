---
phase: 02-data-foundation
plan: 01
subsystem: visa-data-infrastructure
tags: [uscis, h1b, data-download, employer-aliases]
dependency_graph:
  requires: []
  provides: [download-uscis.mjs, config/employer-aliases.yml, data/visa/sample/h1b_sample.csv]
  affects: [sponsorship-detection, visa-scoring]
tech_stack:
  added: []
  patterns: [standalone-mjs-script, yaml-config, csv-data]
key_files:
  created:
    - download-uscis.mjs
    - config/employer-aliases.yml
    - data/visa/sample/h1b_sample.csv
  modified: []
decisions:
  - Used native fetch (Node 24) for HTTP downloads -- zero new dependencies
  - 70 employer aliases (exceeds 50+ requirement) covering FAANG, tech, consultancies, finance
  - Sample CSV includes 17 data rows with multi-year and edge case data (tiny startup, LLC suffix)
metrics:
  duration: 118s
  completed: "2026-04-10T08:37:37Z"
  tasks_completed: 2
  tasks_total: 2
  files_created: 3
  files_modified: 0
---

# Phase 02 Plan 01: USCIS H-1B Data Download Infrastructure Summary

USCIS H-1B CSV download script with dry-run/force/year CLI modes, bundled sample CSV for offline testing, and 70-entry employer alias map for brand-to-legal-entity resolution.

## Task Results

| Task | Name | Commit | Files |
|------|------|--------|-------|
| 1 | Create download-uscis.mjs and bundled sample CSV | daf9a95 | download-uscis.mjs, data/visa/sample/h1b_sample.csv |
| 2 | Create employer-aliases.yml with 70 mappings | 5433778 | config/employer-aliases.yml |

## Verification Results

| Check | Result |
|-------|--------|
| `node --check download-uscis.mjs` | PASS |
| `node download-uscis.mjs --dry-run` lists 7 FY URLs | PASS |
| Sample CSV has 17 data rows (header + 17) | PASS |
| employer-aliases.yml has 70 entries (>=50) | PASS |
| No new package.json dependencies | PASS |

## Deviations from Plan

None -- plan executed exactly as written.

## Known Stubs

None -- all files are fully functional with no placeholder data.

## Decisions Made

1. **70 aliases instead of 50+**: Added extra tech companies (Tesla, Zoom, Shopify, Reddit, Cloudflare, Twilio, Atlassian, GitHub) and finance (Barclays, Deutsche Bank) beyond the plan's minimum for broader coverage.
2. **Native fetch only**: Zero new npm dependencies; Node 24 native fetch handles all HTTP needs.
3. **CLI year validation**: Added input validation for --year argument (must be integer between 2009 and current year + 1) per threat model T-02-03.

## Self-Check: PASSED

All 3 created files verified on disk. Both task commits (daf9a95, 5433778) verified in git log.
