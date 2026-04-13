# Feature Landscape

**Domain:** F-1 visa-aware job search automation (extension to career-ops pipeline)
**Researched:** 2026-04-09
**Overall confidence:** MEDIUM-HIGH

## Table Stakes

Features users expect from any visa-aware job search tool. Missing any of these and F-1 students will use FrogHire, Interstride, or H1BGrader instead.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Visa sponsorship keyword detection in JDs** | Every competing tool (FrogHire, Interstride, H1BGrader) does this. Without it, the module has no reason to exist. | Medium | Must detect both positive ("visa sponsorship available", "will sponsor") and negative ("will not sponsor", "unable to sponsor", "must be authorized to work", "no sponsorship") signals. Regex-based with curated keyword lists is sufficient -- NLP/ML is overkill for this. See keyword inventory below. |
| **H-1B employer history lookup** | USCIS H-1B Employer Data Hub is the gold standard. H1BGrader, MyVisaJobs, and FrogHire all surface this. Users will not trust a "visa friendly" score without filing history backing it. | Medium | USCIS CSV provides: employer name, city, state, ZIP, NAICS code, tax ID (last 4), fiscal year, initial approvals, initial denials, continuing approvals, continuing denials. Local CSV storage (offline-first per PROJECT.md constraint). Quarterly refresh cycle. |
| **E-Verify employer status check** | Hard requirement for STEM OPT extension (24-month). Without E-Verify enrollment, the employer literally cannot hire a STEM OPT student for the extension period. This is a dealbreaker filter. | Medium | No public API exists. Must use the E-Verify employer search page via Playwright scraping. Cache results 30 days. In batch mode (no Playwright), flag as "unverified" and let user confirm. |
| **Composite visa-friendliness score** | Users need a single number to compare companies. H1BGrader does this with letter grades. career-ops already has a 1-5 scoring system, so a 5-point visa score that integrates into the existing global score is expected. | Low | Weighted composite: H-1B filing volume (30%), approval rate (30%), E-Verify status (20%), JD sponsorship signals (10%), company size/stability (10%). Plugs into existing A-F evaluation as a new dimension or modifier. |
| **OPT unemployment day tracking** | TrackMyOPT and trackus.vercel.app both do this. F-1 students are terrified of exceeding the 90-day (OPT) or 150-day (STEM OPT) limit because it terminates their SEVIS record. | Low | Store start date, employment periods in profile.yml. Calculate remaining days. Show warnings at 60-day, 30-day, 14-day thresholds. Simple date arithmetic -- no external data needed. |
| **H-1B cap season timeline awareness** | Every immigration resource covers this. Students who miss the registration window (typically early March) lose an entire year. The system must know the annual cycle. | Low | Hardcoded annual timeline (registration ~March, lottery ~late March, filing April-June, start October 1). Update yearly. Surface contextual warnings: "H-1B registration opens in X days -- prioritize companies that sponsor." |
| **Visa filter mode in scanner** | If the portal scanner finds jobs but can't filter by sponsorship, F-1 students waste time reviewing non-sponsoring postings. | Low | Three modes per PROJECT.md: `hard_filter` (exclude non-sponsors), `score_penalty` (penalize but show), `info_only` (show visa data without filtering). Configured in profile.yml. |

### Sponsorship Keyword Inventory (HIGH confidence)

Based on analysis of job postings and competing tools, these are the keyword patterns to detect:

**Negative signals (company will NOT sponsor):**
- "will not sponsor" / "does not sponsor" / "unable to sponsor"
- "not able to sponsor" / "cannot sponsor"
- "must be authorized to work in the United States"
- "must be a U.S. citizen" / "U.S. citizen or permanent resident required"
- "no visa sponsorship" / "sponsorship is not available"
- "must have unrestricted work authorization"
- "must not require sponsorship now or in the future"
- "security clearance required" (implies citizenship requirement)

**Positive signals (company MAY sponsor):**
- "visa sponsorship available" / "will sponsor"
- "open to sponsorship" / "sponsorship provided"
- "H-1B" mentioned in benefits or sponsorship context
- "we sponsor work visas" / "immigration support"
- "equal opportunity" + no negative sponsorship language (weak positive)

**Ambiguous (flag for user review):**
- "must be authorized to work" WITHOUT "will not sponsor" (could mean OPT/EAD is fine)
- No mention of sponsorship at all (most common -- requires H-1B data lookup)
- "work authorization required" (vague -- depends on context)

**Detection approach:** Regex pattern matching with case-insensitive search. No NLP needed. Accuracy will be high (95%+) for explicit keywords, moderate for ambiguous cases. The H-1B employer data lookup compensates for ambiguous/missing signals.

## Differentiators

Features that set career-ops apart from FrogHire/Interstride/H1BGrader. These tools are mostly passive databases or browser extensions. career-ops is an active evaluation pipeline.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Integrated visa score in JD evaluation** | No competing tool combines visa-friendliness with JD-to-CV match scoring. FrogHire shows visa data; career-ops evaluates the whole opportunity including visa risk. The visa score modifies the existing A-F global score, so one number tells you "should I apply here as an F-1 student?" | Medium | This is the killer feature. Existing evaluation reads JD + CV + comp. Now it also reads H-1B history + E-Verify + sponsorship keywords and produces a holistic score. No tool does this end-to-end. |
| **Proactive company discovery** | H1BGrader and MyVisaJobs let you search their database. career-ops can proactively find companies that (a) match the user's profile AND (b) have strong sponsorship history AND (c) are actively hiring. Discover companies before they post jobs. | High | Cross-reference USCIS CSV (companies with high approval rates in user's NAICS/field) with profile.yml targets. Filter by location, role type, company size. Surface companies the user hasn't seen. This is genuinely novel. |
| **Outcome tracking with visa correlation** | Track which visa-friendliness scores actually predict callbacks/offers. Over time, learn whether the user's 4.0 visa-score companies convert better than 3.0s. No consumer tool does this. | Medium | Extend existing applications.md tracker with visa score column. analyze-patterns.mjs already does rejection pattern analysis -- extend it to correlate visa score with outcomes. Requires 20+ data points to be meaningful. |
| **Feedback loop with sponsor blacklist** | Let users mark companies as "said they sponsor but actually don't" or "not on USCIS data but did sponsor me." Build a personal correction layer over the USCIS data. | Low | Simple YAML file (e.g., `config/visa-overrides.yml`). Entries: `{company: "X", override: "blacklist|whitelist", reason: "...", date: "..."}`. Read during scoring. Low effort, high trust-building. |
| **Offer risk scoring for visa holders** | Layoffs are existential for visa holders (60-day grace on H-1B, unemployment clock on OPT). Score companies on stability: funding stage, recent layoffs (layoffs.fyi), employee count trends, time-to-hire. | High | Requires web scraping (layoffs.fyi, Crunchbase/LinkedIn). Cache aggressively. High value but hard to keep current. Best as a "deep research" enhancement to existing deep mode rather than automatic. |
| **H-1B salary benchmarking** | H1Bdata.info and MyVisaJobs show prevailing wages and actual H-1B salaries by role and location. Integrate this into comp evaluation (Block D) so the user knows if an offer meets H-1B prevailing wage requirements. | Medium | Web scraping H1Bdata.info or using LCA disclosure data from DOL. The prevailing wage matters because H-1B petitions below prevailing wage get denied. Career-ops already does comp research -- this adds an H-1B-specific floor. |
| **Network/referral probability scoring** | Rate how likely a referral path exists: alumni at company (user provides), existing H-1B holders in role (from USCIS data), company culture toward international hires. | Medium | Partially automatable. USCIS data shows which companies hire international workers in specific roles. Cross-reference with user's university alumni network (manual input). Surfaces "warm paths" vs "cold applications." |
| **Cap season urgency engine** | During H-1B registration season (Feb-April), automatically boost scores of companies likely to file H-1B. Suggest which evaluations to prioritize. Send timeline reminders. | Low | Date-driven logic. When within 60 days of registration: boost companies with H-1B filing history. When in filing window: highlight that employer conversations should mention H-1B timing. |
| **Visa-friendly company portal presets** | Pre-configured portals.yml entries for companies known to sponsor heavily (FAANG, consulting firms, large banks, etc.) sorted by approval rate. | Low | Curated YAML file. One-time effort + annual update. Huge time-saver for new users. |

## Anti-Features

Features to deliberately NOT build. Each would either add legal risk, scope creep, or misleading confidence.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Immigration legal advice engine** | career-ops is not a law firm. Advising on visa strategy, status changes, or compliance creates liability. The line between "data presentation" and "legal advice" is thin and dangerous. | Present data (filing history, E-Verify status, timelines) without interpretation of legality. Add disclaimer: "This is informational data, not legal advice. Consult an immigration attorney for your specific situation." |
| **Automatic USCIS case status tracking** | TrackMyOPT already does this well. Building case tracking means handling sensitive receipt numbers, USCIS website scraping (which changes frequently), and data security for PII. Out of scope. | Link to TrackMyOPT or USCIS case status page. Focus on what career-ops uniquely does (evaluation + discovery). |
| **Multi-visa type support (O-1, L-1, H-4 EAD, TN)** | Each visa type has different rules, timelines, and employer requirements. Supporting all dilutes the F-1/OPT/H-1B focus and multiplies testing surface. | Build the architecture to be extensible (visa type as a parameter) but only implement F-1/OPT/H-1B for v1. O-1 is the most likely v2 addition. |
| **Real-time job alerts** | career-ops uses periodic scanning (scan mode). Real-time monitoring requires persistent processes, webhooks, or polling infrastructure that contradicts the CLI-first, terminal-native design. | Keep periodic scan approach. Add urgency boosting during cap season. "Scan every 2 days" is sufficient for the F-1 timeline. |
| **Employer outreach automation for sponsorship questions** | Automatically emailing/messaging employers asking "do you sponsor?" would be spammy and could burn bridges. | Provide a draft message template for the user to send manually. Use H-1B data to pre-answer the question silently when possible. |
| **Predictive H-1B lottery outcome modeling** | The lottery is largely random (with FY2027's wage-level weighting adding some predictability). Predicting individual outcomes creates false confidence. | Show historical selection rates by wage level. Let user understand odds without pretending to predict their specific outcome. |
| **LinkedIn API integration for network scoring** | No public LinkedIn API for job seekers. Scraping violates ToS and breaks frequently. | Accept manual input of connections at target companies. Use USCIS data to infer international hiring culture instead. |
| **Storing immigration documents (I-20, EAD, I-983)** | Sensitive PII. Data breach risk. No value-add over a file system or password manager. | Point users to secure document storage. career-ops tracks dates and deadlines, not documents. |

## Feature Dependencies

```
Visa Sponsorship Keyword Detection ──┐
                                      ├──> Composite Visa Score ──> Integrated Score in Evaluation
H-1B Employer History Lookup ─────────┤                              │
                                      │                              v
E-Verify Status Check ────────────────┘                    Outcome Tracking & Correlation
                                                                     │
OPT Unemployment Day Tracking (independent)                          v
                                                           Feedback Loop / Blacklist
H-1B Cap Season Timeline (independent)
                                                           
Visa Filter Mode in Scanner ──> requires Composite Visa Score

Proactive Company Discovery ──> requires H-1B Employer History Lookup + profile.yml targets

Offer Risk Scoring ──> independent (extends deep mode)

H-1B Salary Benchmarking ──> independent (extends comp evaluation Block D)

Network/Referral Scoring ──> partially requires H-1B Employer History Lookup

Cap Season Urgency Engine ──> requires H-1B Cap Season Timeline + Composite Visa Score

Visa-Friendly Portal Presets ──> independent (curated data file)
```

**Critical path:** Keyword Detection + H-1B Lookup + E-Verify Check --> Composite Score --> Everything else.

## MVP Recommendation

**Prioritize (Phase 1 -- foundation):**

1. **Visa sponsorship keyword detection** -- Regex-based, no external dependencies. Immediate value for every JD evaluation. Gate: must work in both interactive and batch modes.
2. **H-1B employer history lookup via USCIS CSV** -- Offline-first, high-confidence data. The backbone of the visa score. Gate: must handle company name fuzzy matching (employer names in USCIS data vs JD company names differ).
3. **Composite visa-friendliness score** -- Combines keywords + H-1B data into a single number. Integrates into existing scoring. This is the minimum viable "visa module."
4. **OPT unemployment day tracking** -- Pure date arithmetic, no external data. Independent of other features. High anxiety-reducer for users.
5. **H-1B cap season timeline** -- Hardcoded dates, trivial to implement. Contextual warnings add value immediately.

**Prioritize (Phase 2 -- enrichment):**

6. **E-Verify status check** -- Requires Playwright scraping with caching. Important for STEM OPT but not blocking for initial OPT users.
7. **Visa filter mode in scanner** -- Once composite score exists, filtering is straightforward.
8. **Feedback loop / sponsor blacklist** -- Simple YAML override file. Builds trust over time.
9. **H-1B salary benchmarking** -- Extends existing comp research with prevailing wage data.
10. **Visa-friendly portal presets** -- Curated data, low effort.

**Defer (Phase 3 -- advanced):**

11. **Proactive company discovery** -- High value but high complexity. Needs solid H-1B data + profile matching working first.
12. **Outcome tracking with visa correlation** -- Needs accumulated evaluation data (20+ applications) to be meaningful.
13. **Offer risk scoring** -- Requires multiple web scraping sources. Best as "deep mode" enhancement.
14. **Network/referral scoring** -- Partially manual input. Nice-to-have.
15. **Cap season urgency engine** -- Refinement of cap season awareness. Only useful during Feb-April window.

## Complexity Budget

| Complexity | Count | Features |
|------------|-------|----------|
| Low | 6 | OPT tracking, cap timeline, feedback loop, portal presets, cap urgency, visa filter mode |
| Medium | 6 | Keyword detection, H-1B lookup, composite score, outcome tracking, salary benchmarking, network scoring |
| High | 3 | E-Verify scraping, proactive discovery, offer risk scoring |

## Competitive Landscape Summary

| Tool | What It Does | What It Lacks (career-ops advantage) |
|------|-------------|--------------------------------------|
| **FrogHire.ai** | Chrome extension: H-1B/PERM/E-Verify badges on job boards. 100K+ users. | No JD evaluation. No CV matching. No composite scoring. Passive overlay, not a pipeline. |
| **H1BGrader** | Database: company grades based on H-1B approvals/denials. Letter grades. | No JD analysis. No integration with application tracking. Search-only, no evaluation. |
| **MyVisaJobs** | Database: employer sponsor history, LCA data, salary data. 21 years of data. | No JD evaluation. No proactive discovery. Report-focused, not action-focused. |
| **Interstride** | University-licensed platform: job aggregator filtered by H-1B sponsors. | Institutional access only. No personal customization. No scoring beyond basic filters. |
| **TrackMyOPT** | OPT timeline tracker, unemployment clock, USCIS case tracking. | No job evaluation at all. Pure status tracking. |
| **trackus (OSS)** | Open-source OPT unemployment tracker. Local data. | Minimal features. No employer data. |

**career-ops differentiator:** None of these tools evaluate a specific JD against a specific candidate's CV AND factor in visa data. They are either databases (look up a company) or trackers (count your days). career-ops is the only tool that can say "this specific role at this specific company is a 4.2/5 match for you, and the company has an 89% H-1B approval rate with E-Verify enrollment."

## Sources

- [USCIS H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub) -- Official data source, FY2009-FY2026 Q1 (HIGH confidence)
- [USCIS H-1B Cap Season](https://www.uscis.gov/working-in-the-united-states/temporary-workers/h-1b-specialty-occupations/h-1b-cap-season) -- Official timeline (HIGH confidence)
- [USCIS FY2027 Registration Alert](https://www.uscis.gov/newsroom/alerts/fy-2027-h-1b-cap-initial-registration-period-opens-on-march-4) -- Current cycle dates (HIGH confidence)
- [E-Verify STEM OPT FAQ](https://www.e-verify.gov/faq/am-i-required-to-participate-in-e-verify-in-order-to-hire-f-1-students-who-seek-a-stem-opt) -- E-Verify requirement confirmation (HIGH confidence)
- [USCIS STEM OPT Extension](https://www.uscis.gov/working-in-the-united-states/students-and-exchange-visitors/optional-practical-training-extension-for-stem-students-stem-opt) -- Official requirements (HIGH confidence)
- [H1BGrader](https://h1bgrader.com/) -- Competitor feature analysis (MEDIUM confidence)
- [MyVisaJobs Employer Database](https://www.myvisajobs.com/employers/) -- Competitor feature analysis (MEDIUM confidence)
- [FrogHire.ai](https://www.froghire.ai/) -- Competitor feature analysis (MEDIUM confidence)
- [TrackMyOPT](https://www.trackmyopt.com/) -- Competitor feature analysis (MEDIUM confidence)
- [Interstride at Cornell](https://career.cornell.edu/blog/2025/02/06/how-can-the-interstride-platform-help-you-with-your-job-search/) -- Competitor feature analysis (MEDIUM confidence)
- [Scale.jobs F-1 Guide](https://scale.jobs/blog/f1-student-job-search-how-to-land-first-us-job) -- Market context (LOW confidence)
- [DHS Unemployment Counter](https://studyinthestates.dhs.gov/sevis-help-hub/student-records/fm-student-employment/unemployment-counter) -- Official unemployment rules (HIGH confidence)
