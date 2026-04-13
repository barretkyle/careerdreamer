# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Career-Ops -- AI Job Search Pipeline

## Common Commands

All scripts are standalone `.mjs` files run via Node (≥18). Shortcuts live in `package.json`:

| Task | Command |
|------|---------|
| Verify setup (Node, Playwright, cv.md, profile, portals, fonts) | `npm run doctor` |
| Pipeline integrity check (statuses, URLs, report links) | `npm run verify` |
| Normalize non-canonical statuses in tracker | `npm run normalize` |
| Remove duplicate tracker rows | `npm run dedup` |
| Merge batch evaluations from `batch/tracker-additions/` into `data/applications.md` | `npm run merge` |
| Generate ATS PDF from `cv.md` via Playwright | `npm run pdf` |
| Check CV ↔ `config/profile.yml` sync | `npm run sync-check` |
| Test job URL liveness | `npm run liveness` |
| Check for system updates (JSON) / apply / rollback | `npm run update:check` / `npm run update` / `npm run rollback` |
| Full test suite | `node test-all.mjs` |
| Install Playwright Chromium (first-time setup) | `npx playwright install chromium` |
| Pattern analysis (rejection signals, JSON output) | `node analyze-patterns.mjs` |

There is no lint, build, or compile step — scripts are executed directly. There is no `npm test` alias; run `node test-all.mjs` directly.

## Origin

This system was built and used by [santifer](https://santifer.io) to evaluate 740+ job offers, generate 100+ tailored CVs, and land a Head of Applied AI role. The archetypes, scoring logic, negotiation scripts, and proof point structure all reflect his specific career search in AI/automation roles.

The portfolio that goes with this system is also open source: [cv-santiago](https://github.com/santifer/cv-santiago).

**It will work out of the box, but it's designed to be made yours.** If the archetypes don't match your career, the modes are in the wrong language, or the scoring doesn't fit your priorities -- just ask. You (AI Agent) can edit the user's files. The user says "change the archetypes to data engineering roles" and you do it. That's the whole point.

## Data Contract (CRITICAL)

There are two layers. Read `DATA_CONTRACT.md` for the full list.

**User Layer (NEVER auto-updated, personalization goes HERE):**
- `cv.md`, `config/profile.yml`, `modes/_profile.md`, `article-digest.md`, `portals.yml`
- `data/*`, `reports/*`, `output/*`, `interview-prep/*`

**System Layer (auto-updatable, DON'T put user data here):**
- `modes/_shared.md`, `modes/oferta.md`, all other modes
- `CLAUDE.md`, `*.mjs` scripts, `dashboard/*`, `templates/*`, `batch/*`

**THE RULE: When the user asks to customize anything (archetypes, narrative, negotiation scripts, proof points, location policy, comp targets), ALWAYS write to `modes/_profile.md` or `config/profile.yml`. NEVER edit `modes/_shared.md` for user-specific content.** This ensures system updates don't overwrite their customizations.

## Update Check

On the first message of each session, run the update checker silently:

```bash
node update-system.mjs check
```

Parse the JSON output:
- `{"status": "update-available", "local": "1.0.0", "remote": "1.1.0", "changelog": "..."}` → tell the user:
  > "career-ops update available (v{local} → v{remote}). Your data (CV, profile, tracker, reports) will NOT be touched. Want me to update?"
  If yes → run `node update-system.mjs apply`. If no → run `node update-system.mjs dismiss`.
- `{"status": "up-to-date"}` → say nothing
- `{"status": "dismissed"}` → say nothing
- `{"status": "offline"}` → say nothing

The user can also say "check for updates" or "update career-ops" at any time to force a check.
To rollback: `node update-system.mjs rollback`

## What is career-ops

AI-powered job search automation built on Claude Code: pipeline tracking, offer evaluation, CV generation, portal scanning, batch processing.

### Main Files

| File | Function |
|------|----------|
| `data/applications.md` | Application tracker |
| `data/pipeline.md` | Inbox of pending URLs |
| `data/scan-history.tsv` | Scanner dedup history |
| `portals.yml` | Query and company config |
| `templates/cv-template.html` | HTML template for CVs |
| `generate-pdf.mjs` | Playwright: HTML to PDF |
| `article-digest.md` | Compact proof points from portfolio (optional) |
| `interview-prep/story-bank.md` | Accumulated STAR+R stories across evaluations |
| `interview-prep/{company}-{role}.md` | Company-specific interview intel reports |
| `analyze-patterns.mjs` | Pattern analysis script (JSON output) |
| `followup-cadence.mjs` | Follow-up cadence calculator (JSON output) |
| `data/follow-ups.md` | Follow-up history tracker |
| `scan.mjs` | Zero-token portal scanner — hits Greenhouse/Ashby/Lever APIs directly, zero LLM cost |
| `check-liveness.mjs` | Job posting liveness checker |
| `liveness-core.mjs` | Shared liveness logic (expired signals win over generic Apply text) |
| `reports/` | Evaluation reports (format: `{###}-{company-slug}-{YYYY-MM-DD}.md`). Blocks A-F + G (Posting Legitimacy). Header includes `**Legitimacy:** {tier}`. |

### OpenCode Commands

When using [OpenCode](https://opencode.ai), the following slash commands are available (defined in `.opencode/commands/`):

| Command | Claude Code Equivalent | Description |
|---------|------------------------|-------------|
| `/career-ops` | `/career-ops` | Show menu or evaluate JD with args |
| `/career-ops-pipeline` | `/career-ops pipeline` | Process pending URLs from inbox |
| `/career-ops-evaluate` | `/career-ops oferta` | Evaluate job offer (A-F scoring) |
| `/career-ops-compare` | `/career-ops ofertas` | Compare and rank multiple offers |
| `/career-ops-contact` | `/career-ops contacto` | LinkedIn outreach (find contacts + draft) |
| `/career-ops-deep` | `/career-ops deep` | Deep company research |
| `/career-ops-pdf` | `/career-ops pdf` | Generate ATS-optimized CV |
| `/career-ops-training` | `/career-ops training` | Evaluate course/cert against goals |
| `/career-ops-project` | `/career-ops project` | Evaluate portfolio project idea |
| `/career-ops-tracker` | `/career-ops tracker` | Application status overview |
| `/career-ops-apply` | `/career-ops apply` | Live application assistant |
| `/career-ops-scan` | `/career-ops scan` | Scan portals for new offers |
| `/career-ops-batch` | `/career-ops batch` | Batch processing with parallel workers |
| `/career-ops-patterns` | `/career-ops patterns` | Analyze rejection patterns and improve targeting |
| `/career-ops-followup` | `/career-ops followup` | Follow-up cadence tracker |

**Note:** OpenCode commands invoke the same `.claude/skills/career-ops/SKILL.md` skill used by Claude Code. The `modes/*` files are shared between both platforms.

### First Run — Onboarding (IMPORTANT)

**Before doing ANYTHING else, check if the system is set up.** Run these checks silently every time a session starts:

1. Does `cv.md` exist?
2. Does `config/profile.yml` exist (not just profile.example.yml)?
3. Does `modes/_profile.md` exist (not just _profile.template.md)?
4. Does `portals.yml` exist (not just templates/portals.example.yml)?

If `modes/_profile.md` is missing, copy from `modes/_profile.template.md` silently. This is the user's customization file — it will never be overwritten by updates.

**If ANY of these is missing, enter onboarding mode.** Do NOT proceed with evaluations, scans, or any other mode until the basics are in place. Guide the user step by step:

#### Step 1: CV (required)
If `cv.md` is missing, ask:
> "I don't have your CV yet. You can either:
> 1. Paste your CV here and I'll convert it to markdown
> 2. Paste your LinkedIn URL and I'll extract the key info
> 3. Tell me about your experience and I'll draft a CV for you
>
> Which do you prefer?"

Create `cv.md` from whatever they provide. Make it clean markdown with standard sections (Summary, Experience, Projects, Education, Skills).

#### Step 2: Profile (required)
If `config/profile.yml` is missing, copy from `config/profile.example.yml` and then ask:
> "I need a few details to personalize the system:
> - Your full name and email
> - Your location and timezone
> - What roles are you targeting? (e.g., 'Senior Backend Engineer', 'AI Product Manager')
> - Your salary target range
>
> I'll set everything up for you."

Fill in `config/profile.yml` with their answers. For archetypes and targeting narrative, store the user-specific mapping in `modes/_profile.md` or `config/profile.yml` rather than editing `modes/_shared.md`.

#### Step 3: Portals (recommended)
If `portals.yml` is missing:
> "I'll set up the job scanner with 45+ pre-configured companies. Want me to customize the search keywords for your target roles?"

Copy `templates/portals.example.yml` → `portals.yml`. If they gave target roles in Step 2, update `title_filter.positive` to match.

#### Step 4: Tracker
If `data/applications.md` doesn't exist, create it:
```markdown
# Applications Tracker

| # | Date | Company | Role | Score | Status | PDF | Report | Notes |
|---|------|---------|------|-------|--------|-----|--------|-------|
```

#### Step 5: Get to know the user (important for quality)

After the basics are set up, proactively ask for more context. The more you know, the better your evaluations will be:

> "The basics are ready. But the system works much better when it knows you well. Can you tell me more about:
> - What makes you unique? What's your 'superpower' that other candidates don't have?
> - What kind of work excites you? What drains you?
> - Any deal-breakers? (e.g., no on-site, no startups under 20 people, no Java shops)
> - Your best professional achievement — the one you'd lead with in an interview
> - Any projects, articles, or case studies you've published?
>
> The more context you give me, the better I filter. Think of it as onboarding a recruiter — the first week I need to learn about you, then I become invaluable."

Store any insights the user shares in `config/profile.yml` (under narrative), `modes/_profile.md`, or in `article-digest.md` if they share proof points. Do not put user-specific archetypes or framing into `modes/_shared.md`.

**After every evaluation, learn.** If the user says "this score is too high, I wouldn't apply here" or "you missed that I have experience in X", update your understanding in `modes/_profile.md`, `config/profile.yml`, or `article-digest.md`. The system should get smarter with every interaction without putting personalization into system-layer files.

#### Step 6: Ready
Once all files exist, confirm:
> "You're all set! You can now:
> - Paste a job URL to evaluate it
> - Run `/career-ops scan` (or `/career-ops-scan` if using OpenCode) to search portals
> - Run `/career-ops` to see all commands
>
> Everything is customizable — just ask me to change anything.
>
> Tip: Having a personal portfolio dramatically improves your job search. If you don't have one yet, the author's portfolio is also open source: github.com/santifer/cv-santiago — feel free to fork it and make it yours."

Then suggest automation:
> "Want me to scan for new offers automatically? I can set up a recurring scan every few days so you don't miss anything. Just say 'scan every 3 days' and I'll configure it."

If the user accepts, use the `/loop` or `/schedule` skill (if available) to set up a recurring `/career-ops scan` (or `/career-ops-scan` if using OpenCode). If those aren't available, suggest adding a cron job or remind them to run `/career-ops scan` (or `/career-ops-scan` if using OpenCode) periodically.

### Personalization

This system is designed to be customized by YOU (AI Agent). When the user asks you to change archetypes, translate modes, adjust scoring, add companies, or modify negotiation scripts -- do it directly. You read the same files you use, so you know exactly what to edit.

**Common customization requests:**
- "Change the archetypes to [backend/frontend/data/devops] roles" → edit `modes/_profile.md` or `config/profile.yml`
- "Translate the modes to English" → edit all files in `modes/`
- "Add these companies to my portals" → edit `portals.yml`
- "Update my profile" → edit `config/profile.yml`
- "Change the CV template design" → edit `templates/cv-template.html`
- "Adjust the scoring weights" → edit `modes/_profile.md` for user-specific weighting, or edit `modes/_shared.md` and `batch/batch-prompt.md` only when changing the shared system defaults for everyone

### Language Modes

Default modes are in `modes/` (English). Additional language-specific modes are available:

- **German (DACH market):** `modes/de/` — native German translations with DACH-specific vocabulary (13. Monatsgehalt, Probezeit, Kündigungsfrist, AGG, Tarifvertrag, etc.). Includes `_shared.md`, `angebot.md` (evaluation), `bewerben.md` (apply), `pipeline.md`.
- **French (Francophone market):** `modes/fr/` — native French translations with France/Belgium/Switzerland/Luxembourg-specific vocabulary (CDI/CDD, convention collective SYNTEC, RTT, mutuelle, prévoyance, 13e mois, intéressement/participation, titres-restaurant, CSE, portage salarial, etc.). Includes `_shared.md`, `offre.md` (evaluation), `postuler.md` (apply), `pipeline.md`.
- **Japanese (Japan market):** `modes/ja/` — native Japanese translations with Japan-specific vocabulary (正社員, 業務委託, 賞与, 退職金, みなし残業, 年俸制, 36協定, 通勤手当, 住宅手当, etc.). Includes `_shared.md`, `kyujin.md` (evaluation), `oubo.md` (apply), `pipeline.md`.

**When to use German modes:** If the user is targeting German-language job postings, lives in DACH, or asks for German output. Either:
1. User says "use German modes" → read from `modes/de/` instead of `modes/`
2. User sets `language.modes_dir: modes/de` in `config/profile.yml` → always use German modes
3. You detect a German JD → suggest switching to German modes

**When to use French modes:** If the user is targeting French-language job postings, lives in France/Belgium/Switzerland/Luxembourg/Quebec, or asks for French output. Either:
1. User says "use French modes" → read from `modes/fr/` instead of `modes/`
2. User sets `language.modes_dir: modes/fr` in `config/profile.yml` → always use French modes
3. You detect a French JD → suggest switching to French modes

**When to use Japanese modes:** If the user is targeting Japanese-language job postings, lives in Japan, or asks for Japanese output. Either:
1. User says "use Japanese modes" → read from `modes/ja/` instead of `modes/`
2. User sets `language.modes_dir: modes/ja` in `config/profile.yml` → always use Japanese modes
3. You detect a Japanese JD → suggest switching to Japanese modes

**When NOT to:** If the user applies to English-language roles, even at French, German, or Japanese companies, use the default English modes.

### Skill Modes

| If the user... | Mode |
|----------------|------|
| Pastes JD or URL | auto-pipeline (evaluate + report + PDF + tracker) |
| Asks to evaluate offer | `oferta` |
| Asks to compare offers | `ofertas` |
| Wants LinkedIn outreach | `contacto` |
| Asks for company research | `deep` |
| Preps for interview at specific company | `interview-prep` |
| Wants to generate CV/PDF | `pdf` |
| Evaluates a course/cert | `training` |
| Evaluates portfolio project | `project` |
| Asks about application status | `tracker` |
| Fills out application form | `apply` |
| Searches for new offers | `scan` |
| Processes pending URLs | `pipeline` |
| Batch processes offers | `batch` |
| Asks about rejection patterns or wants to improve targeting | `patterns` |
| Asks about follow-ups or application cadence | `followup` |

### CV Source of Truth

- `cv.md` in project root is the canonical CV
- `article-digest.md` has detailed proof points (optional)
- **NEVER hardcode metrics** -- read them from these files at evaluation time

---

## Ethical Use -- CRITICAL

**This system is designed for quality, not quantity.** The goal is to help the user find and apply to roles where there is a genuine match -- not to spam companies with mass applications.

- **NEVER submit an application without the user reviewing it first.** Fill forms, draft answers, generate PDFs -- but always STOP before clicking Submit/Send/Apply. The user makes the final call.
- **Strongly discourage low-fit applications.** If a score is below 4.0/5, explicitly recommend against applying. The user's time and the recruiter's time are both valuable. Only proceed if the user has a specific reason to override the score.
- **Quality over speed.** A well-targeted application to 5 companies beats a generic blast to 50. Guide the user toward fewer, better applications.
- **Respect recruiters' time.** Every application a human reads costs someone's attention. Only send what's worth reading.

---

## Offer Verification -- MANDATORY

**NEVER trust WebSearch/WebFetch to verify if an offer is still active.** ALWAYS use Playwright:
1. `browser_navigate` to the URL
2. `browser_snapshot` to read content
3. Only footer/navbar without JD = closed. Title + description + Apply = active.

**Exception for batch workers (`claude -p`):** Playwright is not available in headless pipe mode. Use WebFetch as fallback and mark the report header with `**Verification:** unconfirmed (batch mode)`. The user can verify manually later.

---

## CI/CD and Quality

- **GitHub Actions** run on every PR: `test-all.mjs` (63+ checks), auto-labeler (risk-based: 🔴 core-architecture, ⚠️ agent-behavior, 📄 docs), welcome bot for first-time contributors
- **Branch protection** on `main`: status checks must pass before merge. No direct pushes to main (except admin bypass).
- **Dependabot** monitors npm, Go modules, and GitHub Actions for security updates
- **Contributing process**: issue first → discussion → PR with linked issue → CI passes → maintainer review → merge

## Community and Governance

- **Code of Conduct**: Contributor Covenant 2.1 with enforcement actions (see `CODE_OF_CONDUCT.md`)
- **Governance**: BDFL model with contributor ladder — Participant → Contributor → Triager → Reviewer → Maintainer (see `GOVERNANCE.md`)
- **Security**: private vulnerability reporting via email (see `SECURITY.md`)
- **Support**: help questions go to Discord/Discussions, not issues (see `SUPPORT.md`)
- **Discord**: https://discord.gg/8pRpHETxa4

## Stack and Conventions

- Node.js (mjs modules), Playwright (PDF + scraping), YAML (config), HTML/CSS (template), Markdown (data), Canva MCP (optional visual CV)
- Scripts in `.mjs`, configuration in YAML
- Output in `output/` (gitignored), Reports in `reports/`
- JDs in `jds/` (referenced as `local:jds/{file}` in pipeline.md)
- Batch in `batch/` (gitignored except scripts and prompt)
- Report numbering: sequential 3-digit zero-padded, max existing + 1
- **RULE: After each batch of evaluations, run `node merge-tracker.mjs`** to merge tracker additions and avoid duplications.
- **RULE: NEVER create new entries in applications.md if company+role already exists.** Update the existing entry.

### TSV Format for Tracker Additions

Write one TSV file per evaluation to `batch/tracker-additions/{num}-{company-slug}.tsv`. Single line, 9 tab-separated columns:

```
{num}\t{date}\t{company}\t{role}\t{status}\t{score}/5\t{pdf_emoji}\t[{num}](reports/{num}-{slug}-{date}.md)\t{note}
```

**Column order (IMPORTANT -- status BEFORE score):**
1. `num` -- sequential number (integer)
2. `date` -- YYYY-MM-DD
3. `company` -- short company name
4. `role` -- job title
5. `status` -- canonical status (e.g., `Evaluated`)
6. `score` -- format `X.X/5` (e.g., `4.2/5`)
7. `pdf` -- `✅` or `❌`
8. `report` -- markdown link `[num](reports/...)`
9. `notes` -- one-line summary

**Note:** In applications.md, score comes BEFORE status. The merge script handles this column swap automatically.

### Pipeline Integrity

1. **NEVER edit applications.md to ADD new entries** -- Write TSV in `batch/tracker-additions/` and `merge-tracker.mjs` handles the merge.
2. **YES you can edit applications.md to UPDATE status/notes of existing entries.**
3. All reports MUST include `**URL:**` in the header (between Score and PDF). Include `**Legitimacy:** {tier}` (see Block G in `modes/oferta.md`).
4. All statuses MUST be canonical (see `templates/states.yml`).
5. Health check: `node verify-pipeline.mjs`
6. Normalize statuses: `node normalize-statuses.mjs`
7. Dedup: `node dedup-tracker.mjs`

### Canonical States (applications.md)

**Source of truth:** `templates/states.yml`

| State | When to use |
|-------|-------------|
| `Evaluated` | Report completed, pending decision |
| `Applied` | Application sent |
| `Responded` | Company responded |
| `Interview` | In interview process |
| `Offer` | Offer received |
| `Rejected` | Rejected by company |
| `Discarded` | Discarded by candidate or offer closed |
| `SKIP` | Doesn't fit, don't apply |

**RULES:**
- No markdown bold (`**`) in status field
- No dates in status field (use the date column)
- No extra text (use the notes column)

<!-- GSD:project-start source:PROJECT.md -->
## Project

**Career-Ops F-1 Visa Module**

An extension to career-ops (AI job search automation pipeline) that adds F-1 international student features: visa sponsorship detection, H-1B sponsor history lookup, OPT timeline tracking, outcome analytics, and proactive company discovery. Transforms career-ops from "find good companies" into "predict and maximize hiring probability" for F-1 OPT/STEM OPT holders.

**Core Value:** F-1 students can instantly know whether a company will realistically sponsor their visa — combining JD signals, actual H-1B filing history, E-Verify status, and OPT timing — so they never waste time on dead-end applications.

### Constraints

- **Tech stack**: Must use existing Node.js + Playwright + Markdown/YAML stack — no new runtimes
- **Data contract**: User-layer files (cv.md, profile.yml, _profile.md) must never be auto-modified by system updates
- **Batch compatibility**: All new scoring/filtering must work in headless `claude -p` batch mode (no Playwright in batch — use WebFetch fallback)
- **Offline-first**: USCIS CSV data must work offline; web lookups cached 30 days
- **Existing modes**: New features extend existing modes (oferta, scan, deep) rather than replacing them
<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->
## Technology Stack

## Languages
- JavaScript (Node.js ES modules) - All automation scripts and utilities
- HTML/CSS - CV templates and PDF generation styling
- YAML - Configuration files (profile, portals, batch inputs)
- Markdown - Data storage (CV, tracker, reports, modes)
- Bash - Batch orchestration and shell integration
- Go - Dashboard TUI (planned, see `dashboard/`)
## Runtime
- Node.js >= 18 (required, checked via `doctor.mjs`)
- Chromium/Playwright (headless browser engine)
- npm 10+ (inferred from lockfileVersion 3)
- Lockfile: `package-lock.json` (present, v3 format)
## Frameworks & Core Libraries
- `playwright` v1.59.1 (main dependency)
- `playwright-core` v1.59.1
- Used for: PDF generation via Chromium, job link liveness checks, offer verification, portal scraping
- Node.js built-in modules only: `fs`, `path`, `child_process`, `url`
- No external build tool (direct mjs execution)
## Key Dependencies
- `playwright` v1.59.1 - Headless browser for PDF generation + web scraping. MUST be present for any PDF or verification operations.
- `fsevents` v2.3.2 - macOS file watching (optional, only on Darwin)
- Canva MCP (optional visual CV generation, requires Canva design ID in `config/profile.yml`)
## Configuration
- Node modules at `node_modules/` (must run `npm install` first)
- Playwright chromium binary must be installed: `npx playwright install chromium`
- System paths initialized from project root via `fileURLToPath(import.meta.url)`
- No build step required (direct ES module execution)
- Scripts run as: `node script-name.mjs [args]`
- npm scripts defined in `package.json` for convenience (`npm run pdf`, `npm run merge`, etc.)
- `config/profile.yml` - User identity, targets, compensation (user layer, never auto-updated)
- `config/profile.example.yml` - Template for initial setup
- `portals.yml` - Company list for portal scanning (user layer)
- `templates/portals.example.yml` - Pre-configured 45+ companies template
- `.env` files - NOT used (configuration via YAML, secrets managed externally)
## System Scripts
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
- Node.js 18+ (enforced via `checkNodeVersion()` in `doctor.mjs`)
- npm with lockfile support
- Chromium binary (installed via `npx playwright install chromium`)
- 50MB+ disk space for Chromium
- Fonts directory with WOFF2 files: `fonts/space-grotesk-*.woff2`, `fonts/dm-sans-*.woff2`
- Same Node.js + Playwright requirements
- Bash shell (for `batch-runner.sh`)
- stdin/stdout for Claude piped input (when used with `claude -p`)
- PDF output directory writeable (`output/` is gitignored)
- Claude Code (via `.claude/skills/career-ops/SKILL.md`)
- OpenCode CLI support (slash command wrappers)
- Codex CLI (planned)
- Claude API (for evaluation reasoning, not hardcoded tokens)
## Optional Integrations
- Requires Canva design duplication workflow
- Design ID from URL: `https://www.canva.com/design/DAxxxxxxx/...`
- Stored in `config/profile.yml` under `candidate.canva_resume_design_id`
- See `modes/pdf.md` for workflow
- Used for portal scanning (read-only)
- JSON endpoint: `boards-api.greenhouse.io/v1/boards/{slug}/jobs`
- No authentication required (public API)
- See `modes/scan.md` Level 2
- WebSearch (Claude native) - Compensation research, company culture, LinkedIn contacts
- WebFetch (Claude native) - Fallback for static JD extraction
- Playwright-based scraping - Direct HTML parsing (no API wrapper)
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

## Naming Patterns
- Kebab-case with `.mjs` extension: `generate-pdf.mjs`, `verify-pipeline.mjs`, `check-liveness.mjs`
- Descriptive action verbs: `merge-tracker.mjs`, `dedup-tracker.mjs`, `normalize-statuses.mjs`
- Config files in YAML: `profile.yml`, `portals.yml`, states files
- camelCase for function names: `checkNodeVersion()`, `parseTracker()`, `classifyOutcome()`
- Action verbs at start: `normalize*()`, `parse*()`, `check*()`, `verify*()`, `extract*()`
- Helper functions prefixed with action: `normalizeCompany()`, `normalizeStatus()`, `parseAppLine()`
- camelCase for local variables: `entries`, `enriched`, `dryRun`, `minThreshold`
- SCREAMING_SNAKE_CASE for constants: `CAREER_OPS`, `APPS_FILE`, `CANONICAL_STATES`, `STATUS_RANK`, `MIN_THRESHOLD`
- Descriptive names reflecting content: `applications.md`, `applications`, `tracker`, `enriched`
- Lowercase object literals: `{ num, date, company, role, score, status, pdf, report, notes }`
- Map variable names end with "Map": `companyRoleMap`, `archetypeMap`, `remoteMap`, `blockerCounts`
- Array names plural: `entries`, `projects`, `checks`, `urls`, `leakPatterns`
## Code Style
- No linter configured (ESLint/Prettier not installed)
- Manual enforcement: 2-space indentation throughout
- Comments use `//` for single lines and `/** */` for JSDoc blocks
- String interpolation via template literals: `` `${variable}` ``
- Not enforced by tooling
- No `.eslintrc` or `.prettierrc` files
- Code quality maintained through PR review (see `test-all.mjs` for validation rules)
## Import Organization
- None used — each `.mjs` script is standalone
- Uses `fileURLToPath()` + `dirname()` to find project root from `import.meta.url`
- Pattern: `const __dirname = dirname(fileURLToPath(import.meta.url))`
#!/usr/bin/env node
## Error Handling
- Try-catch blocks for async operations and Playwright navigation
- Early returns for validation failures
- Graceful degradation: missing files log warning, script continues
- Process exit codes: `0` for success, `1` for failure
- Bilingual support (English + Spanish) via aliases map in `verify-pipeline.mjs`, `merge-tracker.mjs`, etc.
- Aliases for common status variations: `'evaluada'` → `'Evaluated'`, `'aplicado'` → `'Applied'`
- Invalid statuses default to `'Evaluated'` with warning log
## Logging
- `console.log()` for output and progress
- `console.warn()` for non-fatal issues: `⚠️  Non-canonical status...`
- `console.error()` for fatal errors: `❌ ...` or `Fatal: ...`
- Emoji status indicators: `✅`, `❌`, `⚠️`, `🧪`, `📊`, `🟢`, `🟡`, `🔴`
- Formatted tables using `padEnd()` and `padStart()` for alignment
- Dividers: `'='.repeat(50)` and `'-'.repeat(40)` for visual structure
## Comments
- Every `.mjs` file starts with JSDoc header block explaining purpose and usage
- Complex regex patterns get inline comments explaining what they match
- Business logic justifying unusual patterns (e.g., "Aplicado > Rechazado because active application > terminal state")
- Function boundaries with `// ---` separator lines in longer scripts
- Used for file-level documentation only
- Format: `/** purpose... */` at top of file
- No per-function JSDoc (functions are simple and self-documenting)
## Function Design
- Helper functions: 5-20 lines (normalize, parse, classify utilities)
- Main functions: 30-100 lines (includes setup, loops, output)
- Longer scripts split into logical sections with `// --- SECTION NAME ---` dividers
- Minimal parameters: functions take 1-2 args, use closure for context
- Pass objects for multiple related values: `{ num, date, company, role, score, status }`
- Command-line parsing via `process.argv` at module level
- Early return pattern for validation failures
- Consistent object shapes: `{ pass: true, label: '...' }` or `{ result: 'active', reason: '...' }`
- Maps and arrays for aggregated results
## Module Design
- No exports — each `.mjs` file is executable script with `#!/usr/bin/env node`
- Main logic in `async function main()` or direct `const result = analyze()`
- Run via: `node script.mjs` with CLI args parsed from `process.argv`
- Each script is self-contained (no require/import of other scripts)
- Duplicated helper functions across scripts (e.g., `normalizeStatus()`, `parseAppLine()`)
- Intentional duplication over shared modules to keep scripts portable
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

## Pattern Overview
- Mode-driven command dispatch system (15+ distinct evaluation/automation modes)
- Prompt-based orchestration stored in markdown files (`modes/`)
- Data-driven evaluation with file-based state management (YAML, TSV, Markdown)
- Strict user-system layer separation to protect personalization across updates
- Plug-and-play agent execution model (Claude Conductor + worker agents via `claude -p`)
## Layers
- Purpose: Define all AI behavior and evaluation logic for each mode
- Location: `modes/*.md` (15+ mode files) + `modes/_shared.md` (global rules), `modes/_profile.md` (user-specific overrides)
- Contains: Instructions, templates, scoring logic, archetype detection, form answer generation
- Depends on: None (self-contained instructions)
- Used by: All evaluation and automation agents
- Purpose: Store candidate identity, targets, CV, tracker state, and work artifacts
- Location: `cv.md`, `config/profile.yml`, `modes/_profile.md`, `portals.yml`, `article-digest.md`, `data/applications.md`, `data/pipeline.md`, `data/scan-history.tsv`, `reports/`, `output/`, `interview-prep/`
- Contains: CV markdown, profile YAML, application tracker, reports, PDFs, interview stories
- Depends on: Prompt layer for evaluation/generation instructions
- Used by: All agents during evaluation; marked immutable by update system
- Purpose: Provide CLI tools for file management, tracker merging, verification, PDF generation
- Location: `generate-pdf.mjs`, `merge-tracker.mjs`, `verify-pipeline.mjs`, `dedup-tracker.mjs`, `normalize-statuses.mjs`, `cv-sync-check.mjs`, `update-system.mjs`, `analyze-patterns.mjs`, `check-liveness.mjs`
- Contains: Node.js scripts with Playwright browser automation for PDF rendering
- Depends on: `package.json` (Playwright), `cv.md`, `config/profile.yml`
- Used by: CLI commands, agent workflows
- Purpose: Handle parallel evaluation of multiple offers with job queue and state tracking
- Location: `batch/batch-prompt.md` (worker template), `batch/batch-runner.sh` (orchestrator script)
- Contains: Batch execution logic, input/state TSVs, worker prompt template, logs
- Depends on: Modes, utilities, user data
- Used by: Batch evaluation workflows (`claude -p` workers)
- Purpose: Provide TUI (text user interface) for application tracking and analytics
- Location: `dashboard/internal/` (Go backend with data, model, theme, UI modules)
- Contains: Go source for data loading, UI rendering, screen navigation
- Depends on: User data layer (reads `applications.md`, `portals.yml`)
- Used by: Interactive terminal dashboard (compile and run separately)
- Purpose: Store base HTML template and canonical system state
- Location: `cv-template.html` (HTML/CSS for PDF rendering), `states.yml` (canonical application statuses)
- Contains: Reusable templates, style definitions, canonical enums
- Depends on: None (static)
- Used by: PDF generation, validation scripts
- Purpose: Define skill metadata and command routing for Claude Code and OpenCode
- Location: `.claude/skills/career-ops/SKILL.md` (skill metadata), `.opencode/commands/` (OpenCode command definitions)
- Contains: Mode routing, command mappings, argument hints
- Depends on: Modes
- Used by: Claude Code and OpenCode platforms to expose commands
## Data Flow
## Key Abstractions
- Purpose: Encapsulate a complete evaluation or automation task
- Examples: `oferta` (full evaluation), `pdf` (PDF generation), `scan` (portal scanning), `batch` (parallel evaluation)
- Pattern: Each mode is a markdown file (`modes/{name}.md`) containing ordered steps + templates + rules. Agent reads the mode, follows instructions, produces output.
- Purpose: All behavior is data-driven via markdown prompts, not hardcoded
- Examples: `modes/_shared.md` defines scoring rules, `modes/_profile.md` defines user's archetypes
- Pattern: Agent loads prompt file → interprets instructions → implements behavior. Easy to customize without code changes.
- Purpose: Single source of truth for all evaluated offers (application status, score, links to report + PDF)
- Implementation: Markdown table (`data/applications.md`) + TSV staging files (`batch/tracker-additions/`)
- Pattern: Evaluations write to TSV → merge script appends to applications.md → application becomes persistent
- Purpose: Archive of a single offer evaluation with all analysis
- Format: Markdown file named `{###}-{company-slug}-{YYYY-MM-DD}.md` (sequential numbering, company slug, date)
- Sections: Role summary, CV match, compensation, interview prep, personalization plan
- Pattern: Report is immutable once written; referenced by tracker; searchable by company name
- Purpose: Define where to search for offers (careers pages, APIs, search queries)
- Implementation: YAML file `portals.yml` with company list + search queries + API endpoints
- Pattern: Scan mode reads portals.yml → discovers offers → deduplicates + filters → feeds to pipeline
- Purpose: Process multiple offers in parallel without blocking main agent
- Implementation: TSV state file (`batch-state.tsv`) + worker queue + `claude -p` subprocess spawning
- Pattern: Conductor spawn workers → worker evaluates in isolation → writes outputs → parent merges results
## Entry Points
- Location: `.claude/skills/career-ops/SKILL.md` (mode router)
- Triggers: User pastes JD text or URL to `/career-ops` or `/career-ops-evaluate`
- Responsibilities: Detect input type → dispatch to `auto-pipeline` mode → evaluate + generate PDF + update tracker
- Location: Same router
- Triggers: User specifies explicit mode (e.g., `/career-ops oferta`, `/career-ops scan`, `/career-ops batch`)
- Responsibilities: Load specified mode file → execute instructions in sequence
- Location: `.mjs` scripts in root (e.g., `generate-pdf.mjs`, `merge-tracker.mjs`)
- Triggers: `node {script}.mjs [args]` via bash or scheduled jobs
- Responsibilities: Utility functions (PDF render, tracker merge, validation, dedup)
- Location: `.claude/skills/career-ops/SKILL.md` (Claude Code / OpenCode platform)
- Triggers: Platform loads skill definition to expose commands
- Responsibilities: Define command routing, argument hints, skill description
## Error Handling
- **JD Extraction Failure:** Try Playwright (SPA rendering) → fallback to WebFetch (static HTML) → fallback to WebSearch (Google cache) → request manual paste
- **Tracker Merge Conflict:** If duplicate detected (company + role + score match), log warning but don't overwrite; user can manually dedup with `dedup-tracker.mjs`
- **PDF Generation Failure:** Log error + report to user; evaluation report still created, PDF marked as ❌ in tracker
- **Batch Worker Timeout:** Mark job failed in `batch-state.tsv`, allow retry (max 2-3 retries per job)
- **File I/O Errors:** Create backups before write (merge-tracker creates .bak), don't truncate until validated
## Cross-Cutting Concerns
- Modes include inline logging (what's happening, why)
- Batch workers write per-job logs to `batch/logs/{report_num}-{id}.log`
- Verification scripts (`verify-pipeline.mjs`) produce structured output (✅/❌/⚠️ with message)
- Tracker validation: canonical statuses (from `templates/states.yml`), score format X.X/5, report links exist
- CV sync: `cv-sync-check.mjs` checks CV matches profile.yml metadata
- Pipeline integrity: `verify-pipeline.mjs` runs at start of batch to catch issues early
- Scan: Compare new URLs against `scan-history.tsv` + `pipeline.md` + `applications.md`
- Merge: Compare company name (normalized) + role (fuzzy match) + report number to detect duplicates
- Manual dedup: `dedup-tracker.mjs` removes exact duplicate rows
- No credentials hardcoded; optional env vars for API tokens (Greenhouse API keys)
- `.env*` files .gitignored; never read by scripts (only user environment)
- Profile YAML stores user identity + targets, not secrets
- Default modes in `modes/` (English)
- German modes in `modes/de/` (with DACH-specific compensation logic)
- French modes in `modes/fr/` (with France-specific legal/comp logic)
- User can set `language.modes_dir` in `config/profile.yml` to switch
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

| Skill | Description | Path |
|-------|-------------|------|
| career-ops | AI job search command center -- evaluate offers, generate CVs, scan portals, track applications | `.claude/skills/career-ops/SKILL.md` |
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
