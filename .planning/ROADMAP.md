# Roadmap: Career-Ops F-1 Visa Module

## Overview

This roadmap delivers visa-aware job search capabilities for F-1 international students, extending career-ops from "find good companies" into "predict and maximize hiring probability for visa-dependent candidates." The build order follows a strict dependency chain: Korean README first (quick win, ship immediately), then data foundation (USCIS CSV, cache, config), then sponsorship detection and visa scoring (the core value proposition), then OPT timeline tracking, then enrichment sources (E-Verify, salary, risk), then feedback/outcome loops, and finally dashboard visualization and proactive discovery. Each phase delivers independently usable capability -- Phases 1-3 alone constitute a viable MVP.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Korean README** - Korean translation of README with language link
- [ ] **Phase 2: Data Foundation** - Visa data infrastructure (USCIS CSV, cache layer, config schema, gitignore)
- [ ] **Phase 3: Sponsorship Detection + Visa Scoring** - JD keyword detection, H-1B history querying, composite visa score, evaluation integration
- [ ] **Phase 4: OPT Timeline + Cap Season** - OPT expiration tracking, unemployment day counter, H-1B cap season calendar, timing warnings
- [ ] **Phase 5: Enrichment + Risk Assessment** - E-Verify lookup, H-1B salary benchmarking, offer risk scoring, visa-friendly portal presets
- [ ] **Phase 6: Feedback, Outcomes + Network** - Sponsor feedback loop, outcome tracking with analytics, network/referral layer
- [ ] **Phase 7: Dashboard + Discovery** - HTML pipeline dashboard with visa views, proactive company discovery from H-1B data

## Phase Details

### Phase 1: Korean README
**Goal**: Korean-speaking contributors can read the project README and navigate to it from the English README
**Depends on**: Nothing (first phase)
**Requirements**: LOC-01, LOC-02
**Success Criteria** (what must be TRUE):
  1. README.ko-KR.md exists with identical section structure to English README
  2. README.md links to the Korean translation in its header
**Plans:** 1 plan

Plans:
- [x] 01-01-PLAN.md -- Korean README translation + language links in existing READMEs

### Phase 2: Data Foundation
**Goal**: The visa data infrastructure exists for all downstream features to build on
**Depends on**: Nothing (independent of Phase 1)
**Requirements**: DATA-01, DATA-02, DATA-03, DATA-04, H1B-01, H1B-04
**Success Criteria** (what must be TRUE):
  1. Running the USCIS download script produces local H-1B employer CSV files covering FY2022-current
  2. Visa features activate only when config/visa.yml exists; without it, career-ops behaves identically to before
  3. All visa data files (data/visa/, config/visa.yml) are gitignored and listed in update-system.mjs USER_PATHS
  4. Cache system stores and retrieves data with configurable TTL per source (7d, 30d, quarterly)
**Plans:** 3 plans

Plans:
- [x] 02-01-PLAN.md -- USCIS download script + employer aliases + sample CSV
- [x] 02-02-PLAN.md -- Cache layer + visa config schema template
- [x] 02-03-PLAN.md -- Integration: gitignore, USER_PATHS, data contract, doctor.mjs

### Phase 3: Sponsorship Detection + Visa Scoring
**Goal**: F-1 users evaluating a job offer get an integrated visa-friendliness score combining JD sponsorship signals and H-1B filing history -- the core differentiator no competitor offers
**Depends on**: Phase 2
**Requirements**: SPNS-01, SPNS-02, SPNS-03, SPNS-04, SPNS-05, SPNS-06, SPNS-07, SPNS-08, H1B-02, H1B-03, VSCO-01, VSCO-02, VSCO-03, VSCO-04
**Success Criteria** (what must be TRUE):
  1. User can evaluate a JD and see a Block G visa analysis section in the report showing sponsorship classification (WILL_SPONSOR / WONT_SPONSOR / UNKNOWN), H-1B petition count, approval rate, and composite visa score (1-5)
  2. In hard_filter mode, JDs classified as WONT_SPONSOR are automatically SKIPped without consuming evaluation tokens
  3. In score_penalty mode, the overall A-F score reflects configurable visa penalties for WONT_SPONSOR and UNKNOWN JDs
  4. Batch evaluations include visa-friendliness scores and can be sorted by them
  5. Portal scanner flags or filters offers based on the user's configured sponsorship mode
**Plans:** 4 plans

Plans:
- [x] 03-01-PLAN.md -- Sponsorship keyword config + JD classification script (sponsorship-detect.mjs)
- [x] 03-02-PLAN.md -- H-1B employer history lookup script (h1b-lookup.mjs)
- [x] 03-03-PLAN.md -- Composite visa-friendliness score calculator (visa-score.mjs)
- [x] 03-04-PLAN.md -- Mode integration: Block G in oferta/batch/scan + _shared.md visa dimension

### Phase 4: OPT Timeline + Cap Season
**Goal**: F-1 users can track their OPT status and receive timing-aware recommendations so they never miss a deadline or waste time on companies that cannot hire them in time
**Depends on**: Phase 2 (needs config/visa.yml for OPT dates)
**Requirements**: OPT-01, OPT-02, OPT-03, OPT-04, OPT-05, OPT-06, OPT-07
**Success Criteria** (what must be TRUE):
  1. User configures OPT start date, type, and unemployment days in profile.yml and sees remaining days, expiration date, and unemployment day count
  2. System displays warnings at 60-day, 30-day, and 14-day remaining unemployment day thresholds
  3. Each evaluation shows current H-1B cap season phase and a timing recommendation (e.g., "Company typically takes 45 days to hire -- within your OPT window")
  4. Evaluations flag companies where estimated time-to-hire would exceed the user's OPT remaining time
**Plans:** 2 plans

Plans:
- [ ] 04-01-PLAN.md -- Core OPT calculator script (opt-timeline.mjs) + visa config template (visa.example.yml)
- [ ] 04-02-PLAN.md -- Mode integration (oferta/batch/scan OPT banners) + visa-status command + docs + tests

### Phase 5: Enrichment + Risk Assessment
**Goal**: Visa scores incorporate E-Verify status, H-1B salary benchmarks, and company risk signals so users can make fully informed decisions about where to invest application effort
**Depends on**: Phase 3 (needs scoring system to integrate into)
**Requirements**: H1B-05, H1B-06, EVER-01, EVER-02, EVER-03, EVER-04, RISK-01, RISK-02, RISK-03, RISK-04
**Success Criteria** (what must be TRUE):
  1. Evaluation reports show E-Verify registration status with a clear warning for STEM OPT users when the employer is NOT registered
  2. H-1B prevailing wage data appears in compensation evaluation (Block D) as a salary floor reference
  3. Each evaluation includes a risk level (LOW/MEDIUM/HIGH) based on layoffs, funding stage, H-1B history, and company size
  4. Risk assessment cross-references time-to-hire estimate with the user's OPT timeline (from Phase 4 data if configured)
  5. Batch mode gracefully degrades E-Verify checks to "unverified" status when Playwright is unavailable
**Plans**: TBD

Plans:
- [ ] 05-01: TBD
- [ ] 05-02: TBD
- [ ] 05-03: TBD

### Phase 6: Feedback, Outcomes + Network
**Goal**: The system learns from user corrections and application outcomes, and leverages network connections to improve targeting over time
**Depends on**: Phase 3 (needs scoring data), Phase 5 (risk data enriches outcomes)
**Requirements**: FDBK-01, FDBK-02, FDBK-03, FDBK-04, OUTC-01, OUTC-02, OUTC-03, OUTC-04, OUTC-05, NETW-01, NETW-02, NETW-03, NETW-04
**Success Criteria** (what must be TRUE):
  1. User can submit feedback per company (wrong-sponsor, good-match, bad-score, slow-process) and see it reflected in subsequent evaluations
  2. Marking a company as wrong-sponsor adds it to a blacklist that auto-warns or SKIPs in future evaluations
  3. Outcome analyzer shows funnel metrics (applied to offer), visa-score correlation with conversion, channel effectiveness (referral vs portal vs direct), and time trends
  4. User can configure network connections and see referral probability scores and outreach message suggestions in evaluation reports
  5. Outcome tracking compares referral vs non-referral conversion rates
**Plans**: TBD

Plans:
- [ ] 06-01: TBD
- [ ] 06-02: TBD
- [ ] 06-03: TBD
- [ ] 06-04: TBD

### Phase 7: Dashboard + Discovery
**Goal**: Users can visualize their entire pipeline with visa-specific analytics and discover new companies proactively from H-1B sponsorship data
**Depends on**: Phase 6 (needs outcome data to visualize), Phase 2 (needs H-1B data for discovery)
**Requirements**: DASH-01, DASH-02, DASH-03, DASH-04, DASH-05, DASH-06, DISC-01, DISC-02, DISC-03, DISC-04
**Success Criteria** (what must be TRUE):
  1. Running the dashboard script generates a static HTML page (deployable to GitHub Pages) with pipeline funnel, visa score distribution, channel effectiveness, and risk distribution charts
  2. Dashboard includes an OPT countdown timer and H-1B cap season indicator
  3. Discover mode recommends companies ranked by visa-friendliness plus job match, based on user profile and H-1B sponsorship history
  4. Discover mode checks recommended company career pages for open positions and maintains a watchlist for companies with H-1B history but no current postings
  5. Visa-friendly company portal presets YAML file ships with curated companies by sector
**Plans**: TBD
**UI hint**: yes

Plans:
- [ ] 07-01: TBD
- [ ] 07-02: TBD
- [ ] 07-03: TBD
- [ ] 07-04: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Korean README | 0/1 | Not started | - |
| 2. Data Foundation | 0/3 | Not started | - |
| 3. Sponsorship Detection + Visa Scoring | 0/4 | Not started | - |
| 4. OPT Timeline + Cap Season | 0/2 | Not started | - |
| 5. Enrichment + Risk Assessment | 0/3 | Not started | - |
| 6. Feedback, Outcomes + Network | 0/4 | Not started | - |
| 7. Dashboard + Discovery | 0/4 | Not started | - |
