# Requirements: Career-Ops F-1 Visa Module

**Defined:** 2026-04-09
**Core Value:** F-1 students can instantly know whether a company will realistically sponsor their visa — combining JD signals, actual H-1B filing history, E-Verify status, and OPT timing — so they never waste time on dead-end applications.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Localization

- [ ] **LOC-01**: Korean README (README.ko-KR.md) with identical section structure to English README
- [ ] **LOC-02**: Korean language link added to README.md header

### Sponsorship Detection

- [ ] **SPNS-01**: System detects negative sponsorship keywords in JD text (e.g., "will not sponsor", "US citizens only", "security clearance required")
- [ ] **SPNS-02**: System detects positive sponsorship keywords in JD text (e.g., "sponsorship available", "will sponsor", "H-1B")
- [ ] **SPNS-03**: System classifies JDs into three tiers: WILL_SPONSOR / WONT_SPONSOR / UNKNOWN
- [ ] **SPNS-04**: User can configure sponsorship filter mode in profile.yml (hard_filter / score_penalty / info_only)
- [ ] **SPNS-05**: In hard_filter mode, JDs with WONT_SPONSOR are immediately SKIPped (saving tokens)
- [ ] **SPNS-06**: In score_penalty mode, WONT_SPONSOR applies configurable penalty (default -0.7), UNKNOWN applies smaller penalty (default -0.3)
- [ ] **SPNS-07**: Sponsorship detection works identically in batch mode (batch-prompt.md)
- [ ] **SPNS-08**: Portal scanner pre-filters or flags offers based on sponsorship mode

### H-1B Data

- [ ] **H1B-01**: Script downloads USCIS H-1B employer data CSVs (FY2022-current) to local storage
- [ ] **H1B-02**: System searches local USCIS CSV by employer name with fuzzy matching (handles legal entity vs brand name)
- [ ] **H1B-03**: H-1B lookup returns petition count, approval rate, denial rate, and year-over-year trend
- [ ] **H1B-04**: System maintains employer name alias map for common mismatches (e.g., Alphabet Inc. = Google)
- [ ] **H1B-05**: H-1B salary data retrieved from H1Bdata.info by role and location (web scraping, 30-day cache)
- [ ] **H1B-06**: H-1B salary data integrated into compensation evaluation (Block D) as prevailing wage floor

### E-Verify

- [ ] **EVER-01**: System checks E-Verify employer registration status via Playwright scraping
- [ ] **EVER-02**: E-Verify results cached with 7-day TTL (enrollment status can change)
- [ ] **EVER-03**: STEM OPT users see warning when employer is NOT E-Verify registered (dealbreaker for STEM extension)
- [ ] **EVER-04**: Batch mode gracefully degrades E-Verify to "unverified" status (no Playwright available)

### Visa Score

- [ ] **VSCO-01**: System calculates composite visa-friendliness score (1-5 scale) from weighted components: JD signals (30%), H-1B history (30%), E-Verify (20%), company size (10%), STEM job (10%)
- [ ] **VSCO-02**: Evaluation report includes Block G with visa sponsorship analysis (H-1B history, salary data, E-Verify status, composite score)
- [ ] **VSCO-03**: Visa score integrates with existing A-F evaluation as a scoring dimension
- [ ] **VSCO-04**: Batch evaluations include visa-friendliness score and support sorting by it

### OPT Timeline

- [ ] **OPT-01**: User configures OPT start date, type (regular/STEM), and unemployment days used in profile.yml
- [ ] **OPT-02**: System calculates OPT expiration date and remaining days
- [ ] **OPT-03**: System tracks cumulative unemployment days against limit (90 for regular, 150 for STEM)
- [ ] **OPT-04**: System shows warnings at 60-day, 30-day, and 14-day remaining thresholds
- [ ] **OPT-05**: H-1B cap season calendar hardcoded with annual cycle (registration, lottery, filing, start dates)
- [ ] **OPT-06**: System determines current cap season phase and displays timing recommendation per evaluation
- [ ] **OPT-07**: Evaluations flag companies where time-to-hire would exceed OPT timeline

### Outcome Tracking

- [ ] **OUTC-01**: System records application outcomes in structured JSON (company, role, dates, visa score, overall score, timeline events)
- [ ] **OUTC-02**: Outcome analyzer calculates funnel metrics (applied -> responded -> interview -> offer)
- [ ] **OUTC-03**: Outcome analyzer correlates visa-friendliness score with interview conversion rate
- [ ] **OUTC-04**: Outcome analyzer shows channel effectiveness (referral vs portal vs direct)
- [ ] **OUTC-05**: Outcome analyzer shows time trends

### Feedback Loop

- [ ] **FDBK-01**: User can submit feedback per company (wrong-sponsor, good-match, bad-score, slow-process)
- [ ] **FDBK-02**: wrong-sponsor feedback adds company to sponsor blacklist; subsequent evaluations auto-warn or SKIP
- [ ] **FDBK-03**: System detects patterns (e.g., "JD says sponsor but 0 H-1B filings") and generates automatic warnings
- [ ] **FDBK-04**: Feedback corrections apply to future evaluations (score adjustments persist)

### Discovery

- [ ] **DISC-01**: Discover mode recommends companies based on user profile + H-1B sponsorship history
- [ ] **DISC-02**: Recommendations ranked by visa-friendliness + job match percentage
- [ ] **DISC-03**: Discover mode checks target company career pages for open positions (Playwright)
- [ ] **DISC-04**: Hidden job discovery: watchlist companies with H-1B history but no current postings, scanned periodically

### Risk Assessment

- [ ] **RISK-01**: System checks layoffs.fyi for recent company layoffs (manual watchlist for v1 due to scraping fragility)
- [ ] **RISK-02**: System assigns risk level (LOW/MEDIUM/HIGH) based on H-1B history, layoffs, funding stage, company size
- [ ] **RISK-03**: System estimates time-to-hire and cross-references with OPT timeline
- [ ] **RISK-04**: Risk assessment integrated into evaluation report and deep research mode

### Network

- [ ] **NETW-01**: User can configure network connections in config/network.yml (company, contact, relationship strength)
- [ ] **NETW-02**: Evaluation report shows network connections at target company with referral probability
- [ ] **NETW-03**: Network mode generates outreach messages for connections at target companies
- [ ] **NETW-04**: Outcome tracking compares referral vs non-referral conversion rates

### Dashboard

- [ ] **DASH-01**: Script generates HTML dashboard with pipeline funnel visualization (Chart.js)
- [ ] **DASH-02**: Dashboard shows visa-friendliness score distribution and correlation with success rate
- [ ] **DASH-03**: Dashboard shows channel effectiveness and risk distribution charts
- [ ] **DASH-04**: Dashboard includes OPT countdown timer and H-1B cap season indicator
- [ ] **DASH-05**: Dashboard deployable to GitHub Pages (static HTML, no server)
- [ ] **DASH-06**: Visa-friendly company portal presets YAML file with curated companies by sector

### Data Infrastructure

- [ ] **DATA-01**: All visa-related data files added to .gitignore and update-system.mjs USER_PATHS
- [ ] **DATA-02**: JSON file-based cache with configurable TTL per data source (7d E-Verify, 30d H1Bdata, quarterly USCIS)
- [ ] **DATA-03**: Visa config file (config/visa.yml or profile.yml extension) activates visa features when present
- [ ] **DATA-04**: All new data files respect existing data contract (user-layer never auto-modified by system updates)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Multi-Visa Support

- **VISA2-01**: O-1 extraordinary ability visa scoring and timeline
- **VISA2-02**: TN visa (USMCA) eligibility detection
- **VISA2-03**: H-4 EAD dependent visa tracking

### Advanced Analytics

- **ANAL-01**: Predictive model for interview likelihood based on accumulated outcomes
- **ANAL-02**: Wage-level weighted H-1B lottery probability estimation
- **ANAL-03**: Go TUI dashboard with Bubble Tea (extend existing dashboard/)

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Immigration legal advice | Liability risk; present data without interpreting legality |
| USCIS case status tracking | TrackMyOPT already does this well; out of career-ops scope |
| Automatic employer outreach | Spammy; provide templates for manual sending instead |
| LinkedIn API integration | No public API; ToS violations; accept manual network input |
| Immigration document storage | PII risk; no value-add over file system or password manager |
| Real-time job alerts | Contradicts CLI-first design; periodic scan sufficient |
| H-1B lottery outcome prediction | Largely random; showing historical rates avoids false confidence |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| LOC-01 | Phase 1 | Pending |
| LOC-02 | Phase 1 | Pending |
| DATA-01 | Phase 2 | Pending |
| DATA-02 | Phase 2 | Pending |
| DATA-03 | Phase 2 | Pending |
| DATA-04 | Phase 2 | Pending |
| H1B-01 | Phase 2 | Pending |
| H1B-04 | Phase 2 | Pending |
| SPNS-01 | Phase 3 | Pending |
| SPNS-02 | Phase 3 | Pending |
| SPNS-03 | Phase 3 | Pending |
| SPNS-04 | Phase 3 | Pending |
| SPNS-05 | Phase 3 | Pending |
| SPNS-06 | Phase 3 | Pending |
| SPNS-07 | Phase 3 | Pending |
| SPNS-08 | Phase 3 | Pending |
| H1B-02 | Phase 3 | Pending |
| H1B-03 | Phase 3 | Pending |
| VSCO-01 | Phase 3 | Pending |
| VSCO-02 | Phase 3 | Pending |
| VSCO-03 | Phase 3 | Pending |
| VSCO-04 | Phase 3 | Pending |
| OPT-01 | Phase 4 | Pending |
| OPT-02 | Phase 4 | Pending |
| OPT-03 | Phase 4 | Pending |
| OPT-04 | Phase 4 | Pending |
| OPT-05 | Phase 4 | Pending |
| OPT-06 | Phase 4 | Pending |
| OPT-07 | Phase 4 | Pending |
| H1B-05 | Phase 5 | Pending |
| H1B-06 | Phase 5 | Pending |
| EVER-01 | Phase 5 | Pending |
| EVER-02 | Phase 5 | Pending |
| EVER-03 | Phase 5 | Pending |
| EVER-04 | Phase 5 | Pending |
| RISK-01 | Phase 5 | Pending |
| RISK-02 | Phase 5 | Pending |
| RISK-03 | Phase 5 | Pending |
| RISK-04 | Phase 5 | Pending |
| FDBK-01 | Phase 6 | Pending |
| FDBK-02 | Phase 6 | Pending |
| FDBK-03 | Phase 6 | Pending |
| FDBK-04 | Phase 6 | Pending |
| OUTC-01 | Phase 6 | Pending |
| OUTC-02 | Phase 6 | Pending |
| OUTC-03 | Phase 6 | Pending |
| OUTC-04 | Phase 6 | Pending |
| OUTC-05 | Phase 6 | Pending |
| NETW-01 | Phase 6 | Pending |
| NETW-02 | Phase 6 | Pending |
| NETW-03 | Phase 6 | Pending |
| NETW-04 | Phase 6 | Pending |
| DASH-01 | Phase 7 | Pending |
| DASH-02 | Phase 7 | Pending |
| DASH-03 | Phase 7 | Pending |
| DASH-04 | Phase 7 | Pending |
| DASH-05 | Phase 7 | Pending |
| DASH-06 | Phase 7 | Pending |
| DISC-01 | Phase 7 | Pending |
| DISC-02 | Phase 7 | Pending |
| DISC-03 | Phase 7 | Pending |
| DISC-04 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 62 total
- Mapped to phases: 62
- Unmapped: 0

---
*Requirements defined: 2026-04-09*
*Last updated: 2026-04-09 after roadmap revision (Phase 1 split, renumbered to 7 phases)*
