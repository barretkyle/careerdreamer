# External Integrations

**Analysis Date:** 2026-04-09

## APIs & External Services

**Claude Code/API:**
- Service: Anthropic Claude AI
- What it's used for: Job evaluation reasoning, CV personalization, interview prep, offer comparison, rejection pattern analysis
- Model: Claude (user's default model via `config/profile.yml`)
- No hardcoded API keys or SDK (uses Claude's native context)
- Integration via skill modes: `modes/oferta.md`, `modes/ofertas.md`, `modes/interview-prep.md`, etc.

**Greenhouse API (Public/Unauthenticated):**
- Service: Greenhouse job board API
- What it's used for: Scanning pre-configured companies for open positions
- Endpoint: `boards-api.greenhouse.io/v1/boards/{slug}/jobs`
- Auth: None (public endpoint)
- Usage in: `modes/scan.md` Level 2
- Returns: JSON list of jobs with title, URL, location, department
- Example request: `curl https://boards-api.greenhouse.io/v1/boards/anthropic/jobs` (returns Anthropic's open positions)

**WebSearch (Claude Native):**
- Service: Claude's built-in web search
- What it's used for: Market salary research, company compensation reputation, trend data, LinkedIn profile identification, JD sourcing
- Auth: Via Claude session (no separate credentials)
- Used in: `modes/oferta.md` block D (comp research), `modes/deep.md` (company research), `modes/contacto.md` (recruiter identification)
- Returns: Web search results with citations

**WebFetch (Claude Native):**
- Service: Claude's built-in URL fetch
- What it's used for: Fallback JD extraction from static pages (alternative to Playwright)
- Auth: Via Claude session
- Used in: `modes/pipeline.md` (JD extraction fallback), `modes/auto-pipeline.md`
- Limitations: Static HTML only, no JavaScript execution

**Playwright (Self-Hosted Browser):**
- Service: Local Chromium instance
- What it's used for: Verify job offer availability (liveness check), scrape job descriptions from JavaScript-heavy ATS, navigate multi-step career pages, generate PDF from HTML
- Uses: Headless Chromium binary (installed locally)
- Integration: `check-liveness.mjs`, `generate-pdf.mjs`, all job evaluation workflows
- Auth: None (local execution)
- Project rule: NEVER run 2+ Playwright agents in parallel (single browser instance constraint)

**Canva MCP (Optional):**
- Service: Canva visual resume design
- What it's used for: Generate visual CVs with preserved design (alternative to HTML-based PDF)
- Auth: Via Canva account + design URL
- Setup: Design ID stored in `config/profile.yml` under `candidate.canva_resume_design_id`
- Workflow: Duplicate base design → edit text boxes → export PDF
- Character budget rule: Replacement text must be ±15% of original length (fixed text boxes in design)
- See: `modes/pdf.md` Canva workflow section

## Data Storage

**Databases:**
- None (file-system based, no external DB)

**File Storage:**
- Local filesystem only
- Config: `config/profile.yml` (YAML)
- User data: `cv.md`, `article-digest.md` (Markdown)
- Tracker: `data/applications.md` (Markdown table)
- Pipeline: `data/pipeline.md` (URL queue)
- Reports: `reports/{###}-{company-slug}-{YYYY-MM-DD}.md` (Markdown)
- Scan history: `data/scan-history.tsv` (TSV dedup log)
- Batch state: `batch/batch-state.tsv` (processing state)
- Portal config: `portals.yml` (YAML)
- Generated PDFs: `output/` (gitignored, user output)

**Caching:**
- None (intentional — each evaluation is fresh)

## Authentication & Identity

**Auth Provider:**
- None (career-ops is CLI-based, no user account system)
- Claude authentication: Implicit via Claude Code / OpenCode / Codex CLI
- LinkedIn scraping: Rely on WebSearch + manual profile URLs (no direct LinkedIn API)

**Credentials Management:**
- No `.env` files (secrets NOT stored in repo)
- Configuration via `config/profile.yml` (user-editable, gitignored)
- Optional Canva design ID in `config/profile.yml`
- All secrets live outside the codebase (follow standard env practices)

**Project rule:** NEVER commit `.env` files, `credentials.*`, or `*-credentials.json`. The updater explicitly protects user data via `DATA_CONTRACT.md`.

## Monitoring & Observability

**Error Tracking:**
- None (no external service)
- Errors logged to stdout/stderr via console.log/console.error
- Report generation includes error details in markdown format

**Logs:**
- `batch/logs/` - Per-offer evaluation logs (from batch runs)
- `batch/batch-state.tsv` - Batch processing state with timestamps
- Console output from scripts (no persistent logs)

**Audit Trail:**
- `data/scan-history.tsv` - Records previous scans (dedup history)
- `reports/` - All evaluations with timestamps and URL verification
- `data/applications.md` - Tracker with dates, status, scores (immutable append-only)

## CI/CD & Deployment

**Hosting:**
- None (local CLI tool or AI IDE plugin)
- Runs on user's machine or Claude Code environment
- Batch mode: `claude -p` (piped mode, headless)

**CI Pipeline:**
- None (career-ops is application, not a service)
- Local validation: `npm run doctor` (setup check)
- Local integrity: `npm run verify` (tracker integrity)

**Update Mechanism:**
- `update-system.mjs` - Safe auto-updater (fetches latest from GitHub)
- Remote: `https://github.com/santifer/career-ops` (canonical)
- Version check: Compares local `VERSION` file vs GitHub release
- System layer only: Never updates user data (protected by `DATA_CONTRACT.md`)
- See: `update-system.mjs` lines 26-72 (SYSTEM_PATHS vs USER_PATHS)

## Environment Configuration

**Required Environment Variables:**
- None (career-ops does NOT use .env)
- All configuration via `config/profile.yml`
- Optional: `CANVA_DESIGN_ID` (can be read from profile.yml instead)

**Configuration Priority:**
1. `config/profile.yml` (user-specific settings)
2. `modes/_profile.md` (user-specific narrative/archetypes, overrides `modes/_shared.md`)
3. `modes/_shared.md` (system defaults)
4. `portals.yml` (company portal list)

**Secrets Location:**
- Not stored in repo
- User must manage separately (standard practice)
- If using Canva: Store design ID in `config/profile.yml`

## Webhooks & Callbacks

**Incoming:**
- None (not applicable — CLI tool)

**Outgoing:**
- None (no push notifications)

## Integration Flow for Job Evaluation (Auto-Pipeline)

```
1. User pastes URL or JD text
   ↓
2. Playwright verification (check-liveness.mjs logic)
   - navigate to URL
   - snapshot page
   - detect "apply" button or "job expired" patterns
   ↓
3. Extract JD text
   - If Playwright: browser_snapshot
   - Else if static: WebFetch
   - Else: WebSearch for title + company
   ↓
4. Claude reasoning (modes/auto-pipeline.md / modes/oferta.md)
   - Read cv.md + _profile.md
   - Evaluate against archetypes
   - Generate 6 blocks (A-F)
   ↓
5. WebSearch data enrichment
   - Compensation research (Glassdoor, Levels.fyi, Blind)
   - Company culture + stability signals
   - Competitor salary benchmarks
   ↓
6. Generate PDF (if requested)
   - HTML template: templates/cv-template.html
   - Inject candidate data from config/profile.yml
   - Inject JD-specific proof points from cv.md
   - Playwright (generate-pdf.mjs): HTML → PDF
   ↓
7. Register tracker entry
   - Write TSV to batch/tracker-additions/{num}-{company}.tsv
   - Run merge-tracker.mjs to consolidate
   - Update data/applications.md
```

## Third-Party Data Sources (Non-API)

**Greenhouse Candidate Portal:**
- Used by 45+ pre-configured companies in `portals.yml`
- Integration: Greenhouse public API (read-only job listings)
- Data extracted: Job title, description, location, apply URL

**Job Posting Platforms (Indirect):**
- Ashby, Lever, Workday, LinkedIn, ZipRecruiter, etc.
- Integration: Playwright navigation + WebSearch
- No formal API (reverse-engineered liveness detection via page patterns)
- See: `check-liveness.mjs` lines 20-52 (expired + apply button patterns)

**Compensation Benchmarks (WebSearch):**
- Glassdoor
- Levels.fyi
- Blind
- Company payscale pages
- Integration: WebSearch queries + manual parsing from results

---

*Integration audit: 2026-04-09*
