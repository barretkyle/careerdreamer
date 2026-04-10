# Codebase Structure

**Analysis Date:** 2026-04-09

## Directory Layout

```
career-ops/
├── modes/                       # Evaluation logic (15+ markdown instruction files)
│   ├── _shared.md              # Global scoring rules, archetype detection, tools
│   ├── _profile.template.md    # User archetype template (users copy to _profile.md)
│   ├── _profile.md             # USER DATA: your targets, narrative, proof point mapping
│   ├── auto-pipeline.md        # Complete evaluation pipeline (JD → report → PDF → tracker)
│   ├── oferta.md               # A-F evaluation blocks (role match, CV mapping, interview prep)
│   ├── ofertas.md              # Compare and rank multiple offers
│   ├── pdf.md                  # PDF generation (keyword injection, ATS optimization)
│   ├── apply.md                # Application form filling assistant
│   ├── scan.md                 # Portal scanning (careers pages + APIs + WebSearch)
│   ├── batch.md                # Parallel batch evaluation (conductor + worker model)
│   ├── pipeline.md             # Process pending URLs from inbox
│   ├── contacto.md             # LinkedIn outreach script generation
│   ├── deep.md                 # Company research (financials, culture, comp trends)
│   ├── interview-prep.md       # Interview prep (STAR story generation, red flags)
│   ├── project.md              # Evaluate portfolio project idea
│   ├── training.md             # Evaluate course/certification
│   ├── tracker.md              # View application status
│   ├── patterns.md             # Analyze rejection patterns, improve targeting
│   ├── de/                     # German modes (DACH market)
│   ├── fr/                     # French modes (Francophone market)
│   └── pt/                     # Portuguese modes
├── .claude/
│   └── skills/career-ops/SKILL.md    # Skill metadata: command routing, args, description
├── .opencode/
│   └── commands/               # OpenCode command definitions (maps to SKILL.md)
├── config/
│   ├── profile.yml             # USER DATA: your identity, location, targets, comp range
│   ├── profile.example.yml     # Example profile (copy to profile.yml on first run)
│   └── states.yml              # Canonical application statuses
├── templates/
│   ├── cv-template.html        # Base HTML template for PDF generation
│   ├── portals.example.yml     # Example company/portal configuration
│   └── states.yml              # Canonical states (Evaluated, Applied, Offer, etc.)
├── data/
│   ├── applications.md         # USER DATA: tracker table (all evaluated offers)
│   ├── pipeline.md             # USER DATA: inbox of pending URLs to evaluate
│   └── scan-history.tsv        # USER DATA: deduplication history from portal scans
├── reports/                    # USER DATA: evaluation reports (gitignored, user-owned)
│   └── {###}-{company-slug}-{YYYY-MM-DD}.md    # e.g., 001-anthropic-2026-04-09.md
├── output/                     # USER DATA: generated PDFs (gitignored, user-owned)
│   └── cv-{company}-{date}.pdf # e.g., cv-anthropic-2026-04-09.pdf
├── interview-prep/             # USER DATA: interview research and story bank
│   ├── story-bank.md           # Accumulated STAR+R stories (reusable across interviews)
│   └── {company}-{role}.md     # Company-specific interview intel reports
├── jds/                        # USER DATA: saved job descriptions (optional, for reference)
│   └── {company}-{title}.txt   # Archived JD text
├── batch/
│   ├── batch-prompt.md         # Template prompt for worker agents
│   ├── batch-runner.sh         # Bash orchestrator for standalone batch processing
│   ├── tracker-additions/      # Staging directory for TSV lines from batch evaluations
│   │   ├── {num}-{company-slug}.tsv    # Individual evaluation TSV before merge
│   │   └── merged/             # TSVs after merge (archived)
│   └── logs/                   # Per-job worker logs (gitignored)
│       └── {report_num}-{id}.log
├── dashboard/                  # Go TUI dashboard for tracking and analytics
│   └── internal/
│       ├── data/               # Data loading (read applications.md, etc.)
│       ├── model/              # Data models (Application, Portal, etc.)
│       ├── theme/              # Color/styling definitions
│       └── ui/                 # Screen components
│           └── screens/        # Navigation views (tracker, reports, etc.)
├── fonts/                      # Self-hosted fonts for PDF generation
│   ├── space-grotesk-*.woff2
│   └── dm-sans-*.woff2
├── examples/                   # Reference implementations
│   └── dual-track-engineer-instructor/  # Example portfolio structure
├── docs/                       # Documentation
├── .github/                    # GitHub Actions workflows, issue templates
├── (root scripts)              # Utility CLI tools
│   ├── generate-pdf.mjs        # Playwright: HTML → PDF (ATS-compatible)
│   ├── merge-tracker.mjs       # Merge batch TSVs into applications.md
│   ├── verify-pipeline.mjs     # Health check (statuses, duplicates, links)
│   ├── dedup-tracker.mjs       # Remove duplicate rows from applications.md
│   ├── normalize-statuses.mjs  # Convert non-canonical statuses to canonical
│   ├── cv-sync-check.mjs       # Verify cv.md matches profile.yml metadata
│   ├── update-system.mjs       # Safe auto-updater (system layer only)
│   ├── analyze-patterns.mjs    # JSON analysis of rejection patterns
│   ├── check-liveness.mjs      # Verify offers still active (Playwright)
│   └── test-all.mjs            # Run all verification scripts
├── .gitignore                  # Excludes: node_modules, output/, reports/, batch/logs, .env*
├── cv.md                       # USER DATA: your CV in markdown
├── portals.yml                 # USER DATA: customized company list and search queries
├── article-digest.md           # USER DATA: detailed proof points from portfolio (optional)
├── CLAUDE.md                   # Agent system instructions (platform-specific onboarding)
├── AGENTS.md                   # Agents.txt format (for alternative platforms)
├── DATA_CONTRACT.md            # Specification: which files are user vs system layer
├── package.json                # Node.js dependencies (Playwright)
├── package-lock.json
├── VERSION                     # Current version (for update system)
├── README.md                   # Project documentation
├── README.es.md                # Spanish documentation
├── LICENSE                     # MIT license
├── CITATION.cff                # Citation metadata
├── CONTRIBUTING.md             # Contribution guidelines
└── LEGAL_DISCLAIMER.md         # Legal notices

```

## Directory Purposes

**modes/ — Evaluation & Automation Logic:**
- Purpose: Prompt-based behavior definitions for all AI operations
- Contains: Markdown files with step-by-step instructions, templates, scoring matrices
- Key files: `_shared.md` (universal rules), `_profile.md` (user customization), `oferta.md` (evaluation), `pdf.md` (PDF generation), `scan.md` (portal discovery)
- Pattern: Agent loads mode file → reads instructions → implements behavior. Easy customization without code.

**config/ — Identity & Configuration:**
- Purpose: Store candidate profile, application states enum, portal definitions
- Contains: YAML configuration files (profile.yml, states.yml) + example templates
- Key files: `profile.yml` (identity), `states.yml` (canonical statuses: Evaluated, Applied, Offer, Rejected, etc.)
- Pattern: Read once at startup; profile is user-owned and never auto-updated

**data/ — Application State & Inbox:**
- Purpose: Track all evaluated offers and pending URLs
- Contains: Markdown tracker table, URL inbox, scan deduplication history
- Key files: `applications.md` (tracker), `pipeline.md` (inbox), `scan-history.tsv` (dedup log)
- Pattern: Append-only; merge script combines batch additions; verify script checks consistency

**reports/ — Evaluation Artifacts:**
- Purpose: Archive of every offer evaluation with full analysis (A-F blocks, interview prep, personalization plan)
- Contains: Markdown files numbered sequentially `{###}-{company}-{date}.md`
- Pattern: One report per evaluation; immutable; referenced by tracker; no cleanup

**output/ — Generated PDFs:**
- Purpose: ATS-optimized CVs tailored to specific roles
- Contains: PDF files named `cv-{company}-{date}.pdf` (sourced from cv.md + JD keywords)
- Pattern: Generated on-demand during evaluation; not tracked in git (.gitignored)

**interview-prep/ — Interview Materials:**
- Purpose: Accumulated interview knowledge and company-specific research
- Contains: `story-bank.md` (reusable STAR stories) + company-specific reports (e.g., anthropic-ai-researcher.md)
- Pattern: Build over time; stories reusable across interviews; company reports auto-generated during evaluation

**batch/ — Parallel Processing:**
- Purpose: Handle bulk evaluation of multiple offers with job queue and state management
- Contains: Input/state TSVs, worker prompt template, orchestrator script, logs
- Key files: `batch-prompt.md` (worker template), `batch-runner.sh` (orchestrator), `batch-state.tsv` (progress)
- Pattern: Conductor spawns `claude -p` workers → workers evaluate in isolation → outputs staged in tracker-additions/ → merge script combines

**dashboard/ — TUI Application:**
- Purpose: Terminal user interface for tracking applications and viewing analytics
- Contains: Go source organized by concern (data loading, models, UI components, themes)
- Pattern: Compile separately from main system; reads applications.md and portals.yml; interactive navigation

**templates/ — Reusable Patterns:**
- Purpose: Base templates for PDF generation and canonical definitions
- Contains: HTML template with CSS (cv-template.html), canonical state enums
- Pattern: cv-template.html used as base for all PDF generation; placeholders filled with personalized content

**.claude/skills/ — Platform Integration:**
- Purpose: Metadata for Claude Code skill discovery
- Contains: SKILL.md with command routing, argument hints, mode dispatch logic
- Pattern: Platform reads metadata → exposes slash commands → routes to modes

## Key File Locations

**Entry Points:**
- `.claude/skills/career-ops/SKILL.md` - Command router (main entry for Claude Code)
- `modes/auto-pipeline.md` - Auto-triggered when user pastes JD
- `modes/{mode}.md` - Any explicit mode selection

**Configuration:**
- `config/profile.yml` - User identity (name, email, location, salary targets)
- `portals.yml` - Company list + search queries + API endpoints
- `modes/_profile.md` - User's target archetypes + narrative + proof point mapping
- `CLAUDE.md` - Agent system instructions (onboarding, update checks, ethical rules)

**Core Logic:**
- `modes/_shared.md` - Scoring system (6 dimensions, 1-5 scale), archetype detection, global rules
- `modes/oferta.md` - Evaluation (A-F blocks: role summary, CV match, comp, interview prep)
- `modes/pdf.md` - PDF generation pipeline (keyword injection, ATS compatibility)
- `modes/scan.md` - Portal discovery (Playwright + APIs + WebSearch)

**Testing:**
- `modes/batch.md` - Batch processing (parallel evaluation)
- `verify-pipeline.mjs` - Health checks (statuses, duplicates, links)
- `dedup-tracker.mjs` - Remove duplicates
- `merge-tracker.mjs` - Combine batch additions with main tracker
- `test-all.mjs` - Run all verification scripts

**Data:**
- `cv.md` - Candidate CV (markdown, source of truth for experience/skills)
- `data/applications.md` - Tracker table (all evaluated offers with scores, reports, PDFs)
- `data/pipeline.md` - Inbox of pending URLs
- `article-digest.md` - Detailed proof points from portfolio (optional but recommended)
- `reports/{###}-{company}-{date}.md` - Full evaluation report for each offer

## Naming Conventions

**Files:**
- Scripts: `{action}-{object}.mjs` (e.g., `generate-pdf.mjs`, `merge-tracker.mjs`, `dedup-tracker.mjs`)
- Modes: `{action|archetype}.md` (e.g., `scan.md`, `oferta.md`, `pdf.md`)
- Reports: `{###}-{company-slug}-{YYYY-MM-DD}.md` (3-digit zero-padded sequential number, kebab-case company, date)
- PDFs: `cv-{company-slug}-{YYYY-MM-DD}.pdf`
- Tracker TSVs: `{num}-{company-slug}.tsv` (in batch/tracker-additions/ before merge)

**Directories:**
- Data directories use lowercase with hyphens (data/, templates/, interview-prep/, batch/)
- Layered directories use lowercase (modes/de/, modes/fr/, dashboard/internal/)

## Where to Add New Code

**New Evaluation Mode:**
- Create: `modes/{mode-name}.md` with step-by-step instructions
- Register: Add entry in `.claude/skills/career-ops/SKILL.md` mode routing table
- Pattern: Follow existing mode structure (step numbers, templates, rules)
- Example: To add "internship-evaluation" mode, create `modes/internship-eval.md` with specific rules for junior roles

**New System Utility Script:**
- Create: `{action}-{object}.mjs` in project root
- Register: Add script entry in `package.json` scripts section
- Dependencies: Import from Node.js, Playwright if browser automation needed
- Pattern: Executable header (`#!/usr/bin/env node`), error handling with try/catch, CLI argument parsing

**New Platform Integration:**
- Create: `.claude/skills/career-ops/{SKILL.md}` or `.opencode/commands/{command}.yaml`
- Purpose: Expose commands to Claude Code or OpenCode
- Pattern: Follow existing SKILL.md structure (mode routing, argument hints)

**New Dashboard Feature:**
- Add: Source to `dashboard/internal/{module}/` organized by layer (data, model, theme, ui)
- Build: Compile Go separately, output binary to root or scripts/
- Pattern: Modular Go packages, read from data layer (applications.md, portals.yml)

**User Customization (NO CODE):**
- Edit: `modes/_profile.md` for your target archetypes and narrative
- Edit: `config/profile.yml` for identity and comp targets
- Edit: `portals.yml` for company list and search queries
- Edit: `cv.md` for experience (source of truth)
- Create: `article-digest.md` for detailed proof points (optional)
- Create: `interview-prep/story-bank.md` for accumulated STAR stories

## Special Directories

**batch/tracker-additions/:**
- Purpose: Staging area for unevaluated TSV lines from batch workers
- Generated: Yes (by batch workers writing TSV files)
- Committed: No (.gitignored; only scripts in batch/ are committed)
- Cleanup: `merge-tracker.mjs` moves completed TSVs to `merged/` subdirectory

**output/:**
- Purpose: Generated PDF files (one per evaluated company)
- Generated: Yes (by `generate-pdf.mjs` invoked during evaluation)
- Committed: No (.gitignored; user-owned)
- Cleanup: User deletes manually or via cleanup script (not auto-deleted)

**batch/logs/:**
- Purpose: Per-job worker execution logs (for debugging failed batches)
- Generated: Yes (one log file per offer evaluated)
- Committed: No (.gitignored)
- Cleanup: Safe to delete; archive manually if needed for audit trail

**reports/:**
- Purpose: Persistent archive of all evaluations (never deleted)
- Generated: Yes (one per evaluation)
- Committed: No (.gitignored; user-owned)
- Cleanup: Never; reports are audit trail

---

*Structure analysis: 2026-04-09*
