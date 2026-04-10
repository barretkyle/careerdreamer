# Technology Stack

**Analysis Date:** 2026-04-09

## Languages

**Primary:**
- JavaScript (Node.js ES modules) - All automation scripts and utilities
- HTML/CSS - CV templates and PDF generation styling
- YAML - Configuration files (profile, portals, batch inputs)
- Markdown - Data storage (CV, tracker, reports, modes)
- Bash - Batch orchestration and shell integration

**Secondary:**
- Go - Dashboard TUI (planned, see `dashboard/`)

## Runtime

**Environment:**
- Node.js >= 18 (required, checked via `doctor.mjs`)
- Chromium/Playwright (headless browser engine)

**Package Manager:**
- npm 10+ (inferred from lockfileVersion 3)
- Lockfile: `package-lock.json` (present, v3 format)

## Frameworks & Core Libraries

**Playwright (Browser Automation):**
- `playwright` v1.59.1 (main dependency)
- `playwright-core` v1.59.1
- Used for: PDF generation via Chromium, job link liveness checks, offer verification, portal scraping

**Build/Runtime:**
- Node.js built-in modules only: `fs`, `path`, `child_process`, `url`
- No external build tool (direct mjs execution)

## Key Dependencies

**Critical:**
- `playwright` v1.59.1 - Headless browser for PDF generation + web scraping. MUST be present for any PDF or verification operations.

**Optional:**
- `fsevents` v2.3.2 - macOS file watching (optional, only on Darwin)
- Canva MCP (optional visual CV generation, requires Canva design ID in `config/profile.yml`)

## Configuration

**Environment:**
- Node modules at `node_modules/` (must run `npm install` first)
- Playwright chromium binary must be installed: `npx playwright install chromium`
- System paths initialized from project root via `fileURLToPath(import.meta.url)`

**Build:**
- No build step required (direct ES module execution)
- Scripts run as: `node script-name.mjs [args]`
- npm scripts defined in `package.json` for convenience (`npm run pdf`, `npm run merge`, etc.)

**Configuration Files:**
- `config/profile.yml` - User identity, targets, compensation (user layer, never auto-updated)
- `config/profile.example.yml` - Template for initial setup
- `portals.yml` - Company list for portal scanning (user layer)
- `templates/portals.example.yml` - Pre-configured 45+ companies template
- `.env` files - NOT used (configuration via YAML, secrets managed externally)

## System Scripts

**Utility Scripts:**
- `generate-pdf.mjs` - Converts HTML to ATS-compatible PDF via Playwright (supports A4/letter formats)
- `merge-tracker.mjs` - Merges batch evaluations into `data/applications.md` with dedup + status validation
- `verify-pipeline.mjs` - Integrity checks (status canonicalization, report validation)
- `dedup-tracker.mjs` - Removes duplicate entries from applications tracker
- `normalize-statuses.mjs` - Normalizes non-canonical status values
- `cv-sync-check.mjs` - Validates CV + profile synchronization
- `check-liveness.mjs` - Tests job URL availability using Playwright (no API tokens)
- `analyze-patterns.mjs` - Pattern detector for rejection analysis (JSON output)
- `update-system.mjs` - Safe auto-updater (system layer only, never touches user data)
- `doctor.mjs` - Setup validator (Node version, Playwright, cv.md, profile.yml, portals.yml, fonts/)
- `test-all.mjs` - Comprehensive test suite

## Platform Requirements

**Development:**
- Node.js 18+ (enforced via `checkNodeVersion()` in `doctor.mjs`)
- npm with lockfile support
- Chromium binary (installed via `npx playwright install chromium`)
- 50MB+ disk space for Chromium
- Fonts directory with WOFF2 files: `fonts/space-grotesk-*.woff2`, `fonts/dm-sans-*.woff2`

**Production / Batch Mode:**
- Same Node.js + Playwright requirements
- Bash shell (for `batch-runner.sh`)
- stdin/stdout for Claude piped input (when used with `claude -p`)
- PDF output directory writeable (`output/` is gitignored)

**Claude Integration:**
- Claude Code (via `.claude/skills/career-ops/SKILL.md`)
- OpenCode CLI support (slash command wrappers)
- Codex CLI (planned)
- Claude API (for evaluation reasoning, not hardcoded tokens)

## Optional Integrations

**Canva MCP (Visual CV):**
- Requires Canva design duplication workflow
- Design ID from URL: `https://www.canva.com/design/DAxxxxxxx/...`
- Stored in `config/profile.yml` under `candidate.canva_resume_design_id`
- See `modes/pdf.md` for workflow

**Greenhouse API:**
- Used for portal scanning (read-only)
- JSON endpoint: `boards-api.greenhouse.io/v1/boards/{slug}/jobs`
- No authentication required (public API)
- See `modes/scan.md` Level 2

**Web Services (No SDK):**
- WebSearch (Claude native) - Compensation research, company culture, LinkedIn contacts
- WebFetch (Claude native) - Fallback for static JD extraction
- Playwright-based scraping - Direct HTML parsing (no API wrapper)

---

*Stack analysis: 2026-04-09*
