# Architecture

**Analysis Date:** 2026-04-09

## Pattern Overview

**Overall:** Modular multi-agent prompt-based system with layered role evaluation pipeline.

**Key Characteristics:**
- Mode-driven command dispatch system (15+ distinct evaluation/automation modes)
- Prompt-based orchestration stored in markdown files (`modes/`)
- Data-driven evaluation with file-based state management (YAML, TSV, Markdown)
- Strict user-system layer separation to protect personalization across updates
- Plug-and-play agent execution model (Claude Conductor + worker agents via `claude -p`)

## Layers

**Prompt Layer (`modes/`):**
- Purpose: Define all AI behavior and evaluation logic for each mode
- Location: `modes/*.md` (15+ mode files) + `modes/_shared.md` (global rules), `modes/_profile.md` (user-specific overrides)
- Contains: Instructions, templates, scoring logic, archetype detection, form answer generation
- Depends on: None (self-contained instructions)
- Used by: All evaluation and automation agents

**User Data Layer (`data/`, `config/`, root files):**
- Purpose: Store candidate identity, targets, CV, tracker state, and work artifacts
- Location: `cv.md`, `config/profile.yml`, `modes/_profile.md`, `portals.yml`, `article-digest.md`, `data/applications.md`, `data/pipeline.md`, `data/scan-history.tsv`, `reports/`, `output/`, `interview-prep/`
- Contains: CV markdown, profile YAML, application tracker, reports, PDFs, interview stories
- Depends on: Prompt layer for evaluation/generation instructions
- Used by: All agents during evaluation; marked immutable by update system

**System Utilities Layer (root `.mjs` scripts):**
- Purpose: Provide CLI tools for file management, tracker merging, verification, PDF generation
- Location: `generate-pdf.mjs`, `merge-tracker.mjs`, `verify-pipeline.mjs`, `dedup-tracker.mjs`, `normalize-statuses.mjs`, `cv-sync-check.mjs`, `update-system.mjs`, `analyze-patterns.mjs`, `check-liveness.mjs`
- Contains: Node.js scripts with Playwright browser automation for PDF rendering
- Depends on: `package.json` (Playwright), `cv.md`, `config/profile.yml`
- Used by: CLI commands, agent workflows

**Batch Processing Layer (`batch/`):**
- Purpose: Handle parallel evaluation of multiple offers with job queue and state tracking
- Location: `batch/batch-prompt.md` (worker template), `batch/batch-runner.sh` (orchestrator script)
- Contains: Batch execution logic, input/state TSVs, worker prompt template, logs
- Depends on: Modes, utilities, user data
- Used by: Batch evaluation workflows (`claude -p` workers)

**Dashboard Layer (`dashboard/`):**
- Purpose: Provide TUI (text user interface) for application tracking and analytics
- Location: `dashboard/internal/` (Go backend with data, model, theme, UI modules)
- Contains: Go source for data loading, UI rendering, screen navigation
- Depends on: User data layer (reads `applications.md`, `portals.yml`)
- Used by: Interactive terminal dashboard (compile and run separately)

**Template & Config Layer (`templates/`):**
- Purpose: Store base HTML template and canonical system state
- Location: `cv-template.html` (HTML/CSS for PDF rendering), `states.yml` (canonical application statuses)
- Contains: Reusable templates, style definitions, canonical enums
- Depends on: None (static)
- Used by: PDF generation, validation scripts

**Platform Integration Layer (`.claude/`, `.opencode/`):**
- Purpose: Define skill metadata and command routing for Claude Code and OpenCode
- Location: `.claude/skills/career-ops/SKILL.md` (skill metadata), `.opencode/commands/` (OpenCode command definitions)
- Contains: Mode routing, command mappings, argument hints
- Depends on: Modes
- Used by: Claude Code and OpenCode platforms to expose commands

## Data Flow

**Evaluation Flow (oferta mode):**

1. User pastes JD (text or URL) via `/career-ops`
2. Auto-pipeline router detects JD → invokes `oferta` mode
3. `modes/_shared.md` + `modes/_profile.md` loaded → establish scoring rules + user targets
4. CV read from `cv.md` + `article-digest.md` (if exists) → extract proof points
5. JD parsed → archetype detected → matched against user's 6 target archetypes from `modes/_profile.md`
6. Evaluation A-F blocks generated:
   - A: Role summary + archetype + seniority
   - B: CV match (requirements → CV line mappings) + gaps
   - C: Level detection + positioning strategy
   - D: Compensation research (WebSearch)
   - E: CV personalization plan (5 changes)
   - F: Interview prep (6-10 STAR stories) + case study recommendation
7. Global score (1-5) calculated from A-F dimensions
8. Report written to `reports/{###}-{company-slug}-{YYYY-MM-DD}.md`
9. If score ≥ 4.5 → generate PDF (see below)
10. Tracker line written to `batch/tracker-additions/{num}-{company-slug}.tsv`
11. User decision point (Apply/Skip/More Research)

**PDF Generation Flow (pdf mode):**

1. Read `cv.md` as source of truth
2. Extract 15-20 keywords from JD
3. Detect JD language → CV language (EN default)
4. Detect company location → paper format (US/Canada = letter, else a4)
5. Detect role archetype → frame Professional Summary differently
6. Rewrite Professional Summary with JD keywords + exit narrative bridge
7. Select top 3-4 projects by relevance to JD
8. Reorder experience bullets by relevance (NEVER invent skills)
9. Build competency grid from JD requirements (6-8 phrases)
10. Inject keywords naturally in existing bullets
11. Generate HTML from `cv-template.html` with personalized content
12. Write temp HTML to `/tmp/cv-candidate-{company}.html`
13. Run `node generate-pdf.mjs` → render to PDF via Playwright (headless Chromium)
14. Output: `output/cv-candidate-{company}-{YYYY-MM-DD}.pdf`

**Scanner Flow (scan mode):**

1. Read `portals.yml` (company careers URLs + WebSearch queries + Greenhouse API endpoints)
2. Read `data/scan-history.tsv` → URLs already scanned
3. Deduplicate against `data/applications.md` + `data/pipeline.md`
4. **Level 1 (Playwright):** For each company with `careers_url`, navigate and extract all job listings
5. **Level 2 (API):** For companies with Greenhouse endpoint, fetch JSON board data
6. **Level 3 (WebSearch):** Run configured search queries to discover new companies
7. Combine results → deduplicate → filter by `title_filter.positive/negative/seniority_boost`
8. Write new URLs to `data/pipeline.md` (one per line)
9. Update `data/scan-history.tsv` (timestamp-based dedup)

**Batch Processing Flow:**

1. Input: `batch/batch-input.tsv` (list of URLs to evaluate)
2. Read `batch/batch-state.tsv` → track progress (pending/completed/failed)
3. For each pending URL:
   a. Extract JD content (Playwright or WebFetch)
   b. Spawn `claude -p worker` with `batch/batch-prompt.md` + JD text + URL
   c. Worker evaluates offer in isolation (clean 200K token context)
   d. Worker writes: report to `reports/`, PDF to `output/`, tracker line to `batch/tracker-additions/`
   e. Parent updates `batch/batch-state.tsv` (status, report number, score, error)
4. When all complete, run `merge-tracker.mjs` to merge tracker additions into `data/applications.md`

**Tracker Merge Flow:**

1. Read all TSV files in `batch/tracker-additions/` (unmerged evaluations)
2. Read current `data/applications.md` (markdown table)
3. For each TSV line:
   a. Normalize company name (trim, lowercase for comparison)
   b. Check for duplicates by company + role fuzzy match
   c. If duplicate exists + new score higher → update in-place (same row)
   d. If duplicate exists + same score → mark as duplicate, skip
   e. If new → append to applications.md
4. Validate status against `templates/states.yml` (canonical enum)
5. Create backup of original `applications.md`
6. Write merged result
7. Archive TSV to `batch/tracker-additions/merged/`

## Key Abstractions

**Mode (Execution Abstraction):**
- Purpose: Encapsulate a complete evaluation or automation task
- Examples: `oferta` (full evaluation), `pdf` (PDF generation), `scan` (portal scanning), `batch` (parallel evaluation)
- Pattern: Each mode is a markdown file (`modes/{name}.md`) containing ordered steps + templates + rules. Agent reads the mode, follows instructions, produces output.

**Prompt Layer as Configuration:**
- Purpose: All behavior is data-driven via markdown prompts, not hardcoded
- Examples: `modes/_shared.md` defines scoring rules, `modes/_profile.md` defines user's archetypes
- Pattern: Agent loads prompt file → interprets instructions → implements behavior. Easy to customize without code changes.

**Tracker (State Abstraction):**
- Purpose: Single source of truth for all evaluated offers (application status, score, links to report + PDF)
- Implementation: Markdown table (`data/applications.md`) + TSV staging files (`batch/tracker-additions/`)
- Pattern: Evaluations write to TSV → merge script appends to applications.md → application becomes persistent

**Report (Work Product Abstraction):**
- Purpose: Archive of a single offer evaluation with all analysis
- Format: Markdown file named `{###}-{company-slug}-{YYYY-MM-DD}.md` (sequential numbering, company slug, date)
- Sections: Role summary, CV match, compensation, interview prep, personalization plan
- Pattern: Report is immutable once written; referenced by tracker; searchable by company name

**Portal Configuration (Source Abstraction):**
- Purpose: Define where to search for offers (careers pages, APIs, search queries)
- Implementation: YAML file `portals.yml` with company list + search queries + API endpoints
- Pattern: Scan mode reads portals.yml → discovers offers → deduplicates + filters → feeds to pipeline

**Batch Job (Async Execution Abstraction):**
- Purpose: Process multiple offers in parallel without blocking main agent
- Implementation: TSV state file (`batch-state.tsv`) + worker queue + `claude -p` subprocess spawning
- Pattern: Conductor spawn workers → worker evaluates in isolation → writes outputs → parent merges results

## Entry Points

**Direct Evaluation (auto-pipeline):**
- Location: `.claude/skills/career-ops/SKILL.md` (mode router)
- Triggers: User pastes JD text or URL to `/career-ops` or `/career-ops-evaluate`
- Responsibilities: Detect input type → dispatch to `auto-pipeline` mode → evaluate + generate PDF + update tracker

**Manual Mode Selection:**
- Location: Same router
- Triggers: User specifies explicit mode (e.g., `/career-ops oferta`, `/career-ops scan`, `/career-ops batch`)
- Responsibilities: Load specified mode file → execute instructions in sequence

**CLI Tools:**
- Location: `.mjs` scripts in root (e.g., `generate-pdf.mjs`, `merge-tracker.mjs`)
- Triggers: `node {script}.mjs [args]` via bash or scheduled jobs
- Responsibilities: Utility functions (PDF render, tracker merge, validation, dedup)

**Skill Metadata:**
- Location: `.claude/skills/career-ops/SKILL.md` (Claude Code / OpenCode platform)
- Triggers: Platform loads skill definition to expose commands
- Responsibilities: Define command routing, argument hints, skill description

## Error Handling

**Strategy:** Fail gracefully with actionable error messages; preserve state for resumption.

**Patterns:**

- **JD Extraction Failure:** Try Playwright (SPA rendering) → fallback to WebFetch (static HTML) → fallback to WebSearch (Google cache) → request manual paste
- **Tracker Merge Conflict:** If duplicate detected (company + role + score match), log warning but don't overwrite; user can manually dedup with `dedup-tracker.mjs`
- **PDF Generation Failure:** Log error + report to user; evaluation report still created, PDF marked as ❌ in tracker
- **Batch Worker Timeout:** Mark job failed in `batch-state.tsv`, allow retry (max 2-3 retries per job)
- **File I/O Errors:** Create backups before write (merge-tracker creates .bak), don't truncate until validated

## Cross-Cutting Concerns

**Logging:** 
- Modes include inline logging (what's happening, why)
- Batch workers write per-job logs to `batch/logs/{report_num}-{id}.log`
- Verification scripts (`verify-pipeline.mjs`) produce structured output (✅/❌/⚠️ with message)

**Validation:**
- Tracker validation: canonical statuses (from `templates/states.yml`), score format X.X/5, report links exist
- CV sync: `cv-sync-check.mjs` checks CV matches profile.yml metadata
- Pipeline integrity: `verify-pipeline.mjs` runs at start of batch to catch issues early

**Deduplication:**
- Scan: Compare new URLs against `scan-history.tsv` + `pipeline.md` + `applications.md`
- Merge: Compare company name (normalized) + role (fuzzy match) + report number to detect duplicates
- Manual dedup: `dedup-tracker.mjs` removes exact duplicate rows

**Authentication & Secrets:**
- No credentials hardcoded; optional env vars for API tokens (Greenhouse API keys)
- `.env*` files .gitignored; never read by scripts (only user environment)
- Profile YAML stores user identity + targets, not secrets

**Language Support:**
- Default modes in `modes/` (English)
- German modes in `modes/de/` (with DACH-specific compensation logic)
- French modes in `modes/fr/` (with France-specific legal/comp logic)
- User can set `language.modes_dir` in `config/profile.yml` to switch

---

*Architecture analysis: 2026-04-09*
