# Domain Pitfalls

**Domain:** F-1 visa-aware job search automation (career-ops extension)
**Researched:** 2026-04-09

## Critical Pitfalls

Mistakes that cause rewrites, legal exposure, or harmful outcomes for users.

### Pitfall 1: Employer Name Mismatch Between USCIS CSV and Job Postings

**What goes wrong:** The USCIS H-1B Employer Data Hub records employer names as they appear on Form I-129, Part 1, Question 1. These are legal entity names, not the brand names that appear on job postings. "Alphabet Inc." files H-1B petitions, but the job posting says "Google." A subsidiary like "Meta Platforms Technologies, LLC" files separately from "Meta Platforms, Inc." Staffing firms (Infosys, TCS, Cognizant) file petitions for workers placed at client companies, so the petitioning employer may not match the actual workplace.

**Why it happens:** Naive string matching between JD company name and USCIS employer name. No normalization layer for parent/subsidiary relationships, DBAs, or acquisitions. USCIS identifies employers partly by last-four-digits of tax ID, which is not available in job postings.

**Consequences:** False negatives -- user sees "no H-1B history" for a company that actually sponsors heavily through a parent/subsidiary. False positives -- matching a company name like "Amazon" when the USCIS record is for "Amazon.com Services LLC" but the job is at "Amazon Web Services, Inc." (different filing entity with different approval rates). User skips good opportunities or overestimates bad ones.

**Prevention:**
1. Build a fuzzy matching layer with normalized company names (lowercase, strip Inc/LLC/Corp, handle common abbreviations).
2. Maintain a manual alias map (`config/company-aliases.yml`) for known parent-subsidiary mappings (Google/Alphabet, Meta/Facebook, etc.). Ship a starter set of 50-100 common mappings.
3. When fuzzy match confidence is below threshold, return "possible match" with the candidates listed, never a definitive "no history."
4. Display the exact USCIS employer name alongside the match so users can verify.

**Detection:** Compare a known set of 20 major tech companies (Google, Meta, Amazon, Microsoft, Apple) against USCIS data. If any return zero results with your matching logic, your matcher is broken.

**Phase:** M3 (H-1B sponsor history lookup). This must be solved before the lookup is usable.

---

### Pitfall 2: Sponsorship Keyword Detection Negation Failures

**What goes wrong:** Keyword-based detection of visa sponsorship in JDs produces dangerous false positives and false negatives. The phrase "We do not sponsor visas" contains the word "sponsor" but means the opposite. "Must be authorized to work in the US without sponsorship" is a rejection. Meanwhile, "We welcome applications from all backgrounds" says nothing about sponsorship but signals openness.

**Why it happens:** Simple regex/keyword matching cannot handle negation, conditional phrasing, or absence of signal. Common problematic patterns:
- "not able to sponsor" / "unable to provide sponsorship" / "does not offer visa sponsorship" (negation with target keyword present)
- "Must be US citizen or permanent resident" (implicit no-sponsorship without using the word)
- "Visa sponsorship may be available for exceptional candidates" (conditional)
- Silence -- most JDs say nothing about sponsorship at all (the Quora thread confirms this is extremely common)

**Consequences:** User applies to companies that explicitly won't sponsor (wasting limited unemployment days). Or user skips companies that would sponsor because the keyword detector returned "unknown." With only 90-150 days of unemployment allowed, every wasted application cycle is costly.

**Prevention:**
1. Use a negative-pattern-first approach: check for denial patterns before affirmative ones. Denial patterns: `not.*sponsor`, `unable to.*sponsor`, `cannot.*sponsor`, `without.*sponsorship`, `citizen or permanent resident`, `authorized to work.*without`, `no visa sponsorship`.
2. Classify into three tiers: WILL_SPONSOR (explicit positive), WONT_SPONSOR (explicit negative), UNKNOWN (no signal). Never infer from silence.
3. When result is UNKNOWN, fall through to H-1B history lookup (USCIS data) as the secondary signal. This is where the composite score matters.
4. Document the three-mode configuration from PROJECT.md (hard_filter, score_penalty, info_only) so users control how aggressively to filter.
5. Include a "sponsorship override" field in the tracker so users can manually correct misdetections, feeding the feedback loop.

**Detection:** Build a test suite of 50+ real JD snippets with known sponsorship stance. Run keyword detector against them. Target: zero false positives on WONT_SPONSOR (never tell user "will sponsor" when JD says otherwise), accept some false negatives on WILL_SPONSOR (better to say "unknown" than wrong).

**Phase:** M2 (visa sponsorship keyword detection). This is the very first visa-aware feature and must be robust from day one.

---

### Pitfall 3: OPT Unemployment Day Miscounting

**What goes wrong:** The system miscalculates remaining unemployment days, giving the user a false sense of safety or unnecessary panic. Key edge cases:
- Unemployment days are cumulative across initial OPT (90 days max) and STEM OPT extension (150 days total, not 150 additional). The 150-day limit INCLUDES the 90 days from initial OPT.
- Days count regardless of location -- being outside the US while unemployed still counts.
- Weekends and holidays count as unemployment days.
- The gap between OPT end date and STEM OPT approval (if filed on time) may or may not count depending on receipt timing.
- Cap-gap extensions (as of Jan 2025 DHS Final Rule) now extend to April 1, not October 1, of the H-1B fiscal year requested.

**Why it happens:** Developer assumes 90 + 60 = 150 means "60 extra days during STEM OPT" rather than "150 total cumulative." Or assumes weekends don't count. Or doesn't account for the Jan 2025 regulatory change extending cap-gap end dates.

**Consequences:** User exceeds unemployment limit and falls out of F-1 status without realizing it. This is an immigration violation with severe consequences (bars on re-entry, visa revocation). Getting this wrong is not a bug -- it is potentially life-altering for the user.

**Prevention:**
1. Store the user's OPT start date, STEM OPT start date (if applicable), and all employment start/end dates in `config/profile.yml` under a `visa` section.
2. Calculate unemployment as: total calendar days without an active employer on record. Every day (including weekends) between employment gaps counts.
3. Display remaining days prominently in dashboard and warn at 60, 30, 15, 7 days remaining.
4. Add a mandatory disclaimer: "This is an estimate. Consult your DSO or immigration attorney for official counts. SEVIS is the authoritative source."
5. Include the cap-gap extension logic with the updated April 1 end date per the Jan 2025 DHS Final Rule.
6. Never auto-update these dates from external sources. User must confirm all visa dates manually.

**Detection:** Unit test with known scenarios: (a) 45 days unemployed during initial OPT, then 100 days employed, then 10 days unemployed during STEM OPT = 55 total. (b) International travel while unemployed still counts. (c) Cap-gap scenario with April 1 extension.

**Phase:** M5 (OPT timeline tracking). Must include comprehensive test suite before shipping.

---

### Pitfall 4: Stale Cache Leading to Wrong Visa Decisions

**What goes wrong:** The 30-day cache for H1Bdata.info salary lookups and E-Verify status serves stale data that leads to incorrect decisions. An employer that was E-Verify enrolled last month may have been terminated. A company that filed 200 H-1B petitions last year may have had a hiring freeze and filed zero this year (but cached data still shows 200).

**Why it happens:** The PROJECT.md specifies "30-day cache" for web lookups, which is reasonable for general job search but dangerous for visa-critical decisions. USCIS data is updated quarterly; E-Verify enrollment can change at any time; H1Bdata.info data lags by months.

**Consequences:** User applies to a company that the cache says is E-Verify enrolled, but enrollment lapsed. STEM OPT requires E-Verify enrollment, so the job becomes ineligible. User doesn't discover this until after accepting the offer or starting work.

**Prevention:**
1. Differentiate cache TTL by data criticality: USCIS CSV (quarterly refresh, cache until next quarter release), H1Bdata.info salary (30 days is fine -- salary data is historical), E-Verify status (7 days max -- enrollment status can change).
2. Always display the cache date alongside the data: "E-Verify status: Enrolled (checked: 2026-03-15)."
3. For E-Verify specifically, add a "re-verify" button/command that forces a fresh lookup before the user makes a final decision.
4. Flag data older than its TTL as "stale" in the visa composite score, with reduced weight.
5. In the visa score output, separate "verified" signals (fresh data) from "historical" signals (cached/old data).

**Detection:** Log cache hit/miss rates. If cache hit rate is >95% for E-Verify lookups, the TTL may be too long. Monitor for cases where cached E-Verify status differs from fresh lookup.

**Phase:** Affects M3 (H-1B lookup), M4 (E-Verify scraping), and M7 (composite score). Cache strategy should be designed in M3 and refined in M4.

---

### Pitfall 5: Data Contract Violation -- Visa Data Leaking Into System Layer

**What goes wrong:** Visa-related user data (OPT dates, unemployment counts, employer history, network contacts) gets stored in system-layer files that are auto-updated by `update-system.mjs`. On next update, user's immigration data is overwritten or exposed.

**Why it happens:** The existing career-ops data contract (CLAUDE.md) clearly separates user-layer files (never auto-updated) from system-layer files (auto-updatable). But a new developer adding visa features might store visa configuration in `modes/_shared.md` or create a new file that isn't listed in either layer. The `update-system.mjs` USER_PATHS protection (lines 72-86) only protects files it knows about.

**Consequences:** Immigration dates, employment gaps, and visa status are highly sensitive PII. If stored in tracked/system files, they could be: (a) overwritten by system updates, losing critical timeline data; (b) accidentally committed to git and pushed to a public repo; (c) exposed through the update check mechanism.

**Prevention:**
1. All visa data goes into `config/profile.yml` (already in USER_PATHS and `.gitignore`). Add a `visa:` section with OPT dates, STEM status, cap-gap info, employment history.
2. Cached H-1B/E-Verify lookup results go in `data/visa-cache/` (new directory, add to `.gitignore`).
3. Network/referral contact data goes in `data/network.yml` (add to `.gitignore` and USER_PATHS).
4. Update `DATA_CONTRACT.md` to explicitly list all new visa-related files in the user layer.
5. Add the new paths to the USER_PATHS array in `update-system.mjs` before shipping any visa feature.
6. Add a check to `cv-sync-check.mjs` that warns if visa data files exist outside the user layer.

**Detection:** Run `git diff --name-only` after implementing each milestone. If any file outside `config/`, `data/`, `reports/`, `output/` contains visa-related keywords (OPT, H-1B, EAD, I-20, unemployment days), flag it.

**Phase:** M2 (first milestone that touches user data). Must be addressed in the very first PR that adds visa configuration.

## Moderate Pitfalls

### Pitfall 6: USCIS CSV Schema Drift Across Fiscal Years

**What goes wrong:** The USCIS H-1B Employer Data Hub CSV has evolved over the years. Fields include Employer, State, City, Zip Code, NAICS Code, Initial Approval, Initial Denial, Continuing Approval, Continuing Denial, and Tax ID (last 4 digits). However, column names, presence of certain fields, and data formatting have varied between fiscal year downloads. FY2009-2015 files may have different columns than FY2023-2026 files.

**Why it happens:** USCIS updates its data hub without a published changelog or schema contract. The CSV downloads are meant for manual analysis, not programmatic consumption.

**Prevention:**
1. Build a schema validator that runs on CSV import and checks for expected columns. If columns are missing or renamed, fail loudly with a clear error listing the differences.
2. Store a `data/h1b-schema.json` mapping that maps expected column names to internal field names. When USCIS changes column names, only this mapping file needs updating.
3. Support multiple schema versions (one per fiscal year range) so historical data can still be loaded.
4. Document the quarterly refresh process: download new CSV, run validator, commit to `data/h1b/`.

**Detection:** On every CSV import, compare column headers against expected schema. Log any mismatches.

**Phase:** M3 (H-1B sponsor history lookup). Schema validation must be part of the import pipeline.

---

### Pitfall 7: E-Verify and H1Bdata.info Scraping Fragility

**What goes wrong:** Web scraping of H1Bdata.info and E-Verify employer search breaks silently after site redesigns, added anti-bot measures, or Cloudflare protection changes. The scraper returns empty results or stale HTML that parses to incorrect data.

**Why it happens:** H1Bdata.info is a third-party site with no API and no obligation to maintain a stable interface. E-Verify's employer search is a government site that periodically updates its frontend. Both can add CAPTCHAs, change URL structures, or modify HTML class names without notice. In 2026, anti-bot measures are pervasive -- even "basic" sites use Cloudflare Turnstile.

**Consequences:** Silent failures are worse than loud ones. If the scraper returns empty results and the code interprets this as "company has no E-Verify enrollment," the user makes decisions based on absence-of-evidence rather than evidence-of-absence.

**Prevention:**
1. Every scraper must validate its response: check for expected page structure markers (e.g., a known heading, table element, or result count). If markers are missing, return an explicit ERROR, never empty results.
2. Add a health check command (`node doctor.mjs --check-scrapers`) that tests each scraper against a known-good query (e.g., "Google" on H1Bdata.info should always return results).
3. For batch mode (no Playwright available per PROJECT.md constraints): use WebFetch as fallback and mark results as `unverified (batch mode)`, consistent with existing career-ops conventions.
4. Cache successful results so that when a scraper breaks, the system can serve cached data with a staleness warning rather than failing completely.
5. Design the composite visa score to degrade gracefully: if E-Verify lookup fails, that component gets weight 0 and the score is computed from remaining signals with a "partial data" flag.

**Detection:** Run `doctor.mjs --check-scrapers` weekly (or before each batch run). If any scraper returns ERROR for a known-good query, alert the user immediately.

**Phase:** M3 (H1Bdata.info) and M4 (E-Verify). Each scraper needs its own health check and validation logic.

---

### Pitfall 8: Batch Mode Incompatibility with Playwright-Dependent Features

**What goes wrong:** The existing career-ops batch system (`claude -p` headless pipe mode) cannot use Playwright. New visa features that depend on Playwright for E-Verify lookups or JD scraping silently fail in batch mode, producing incomplete visa scores without alerting the user.

**Why it happens:** This is a known constraint documented in both CLAUDE.md and PROJECT.md, but it's easy to forget when implementing new features. A developer adds E-Verify Playwright scraping in interactive mode, it works perfectly, then batch mode produces visa scores missing the E-Verify component with no warning.

**Prevention:**
1. Every function that uses Playwright must have a documented WebFetch fallback path.
2. In the visa composite score, track which data sources were actually consulted. If E-Verify was skipped (batch mode), the report must show: "E-Verify: not checked (batch mode, verify manually)."
3. Add a `--verify-visa` post-batch command that runs Playwright-dependent checks interactively on all batch-evaluated offers.
4. In `batch/batch-prompt.md`, add explicit instructions: "For visa scoring, use WebFetch fallback for E-Verify. Mark all Playwright-dependent fields as unverified."

**Detection:** After a batch run, grep reports for "unverified" or missing E-Verify data. If >50% of reports are missing E-Verify data, the fallback isn't working.

**Phase:** M4 (E-Verify scraping) and M8 (batch integration). Must be designed into M4 from the start, not bolted on in M8.

---

### Pitfall 9: Score Calibration Drift -- Visa Score Not Correlating With Outcomes

**What goes wrong:** The visa friendliness composite score (5-point, weighted 30/30/20/10/10 per PROJECT.md) produces scores that don't correlate with actual sponsorship outcomes. A company scores 4.5 on visa friendliness but rejects the user; another scores 2.0 but sponsors successfully. Over time, users lose trust in the scoring system.

**Why it happens:** The initial weights (30% H-1B history, 30% JD signals, 20% E-Verify, 10% company risk, 10% timing) are educated guesses. Real-world sponsorship outcomes depend on factors the system can't observe: budget, team headcount, specific hiring manager preferences, immigration lawyer availability, lottery luck.

**Prevention:**
1. Ship with explicit "v1 weights -- these are estimates" disclaimer.
2. Build the outcome tracking (M9) to compare visa scores against actual outcomes (sponsored, not sponsored, ghosted, withdrew).
3. After 20+ tracked outcomes, run correlation analysis and suggest weight adjustments. Expose this as `node analyze-patterns.mjs --visa-calibration`.
4. Allow per-user weight overrides in `config/profile.yml` under `visa.weights` for users who learn their own patterns (e.g., "E-Verify matters more for STEM OPT holders").
5. The feedback loop (M10) should allow users to flag "score was way off" and the system should store these corrections for future calibration.

**Detection:** After 10+ outcomes tracked, compute Spearman rank correlation between visa score and outcome. If correlation < 0.3, weights need recalibration. Alert the user.

**Phase:** M7 (composite score) sets the initial weights. M9 (outcome tracking) and M10 (feedback loop) provide the calibration mechanism. Design the data structure for calibration in M7 even if the analysis comes later.

---

### Pitfall 10: Privacy Exposure from Network/Referral Contact Data

**What goes wrong:** The network/referral layer stores names, emails, LinkedIn profiles, and company affiliations of the user's professional contacts. This data is stored in a file that gets accidentally committed, shared, or exposed through the dashboard.

**Why it happens:** career-ops is designed as a local-first tool, but users may push to GitHub (the repo itself is on GitHub). The existing `.gitignore` covers known user files but won't cover new files unless explicitly added. The HTML dashboard (Chart.js, static files) might render contact names if the network data is loaded client-side.

**Consequences:** Exposing someone's professional network and their job-seeking status (the fact that they asked a contact for a referral) can damage professional relationships and violate privacy expectations.

**Prevention:**
1. Store network data in `data/network.yml` -- add to `.gitignore` on the same PR that creates the feature.
2. Never render real names/emails in the dashboard HTML. Use anonymized identifiers ("Contact A at Company X") in the dashboard; real names only in the local YAML file.
3. Add a pre-commit check (or extend `cv-sync-check.mjs`) that scans staged files for patterns matching email addresses or LinkedIn URLs in non-gitignored paths.
4. The network layer should be opt-in, not default. User must explicitly enable it in `config/profile.yml`.

**Detection:** Run `git ls-files` and check if any tracked file contains `@` followed by a domain, or `linkedin.com/in/` patterns.

**Phase:** M12 (network/referral layer). Privacy controls must be in the first PR, not added retroactively.

## Minor Pitfalls

### Pitfall 11: H-1B Cap Season Timing Advice Becomes Outdated

**What goes wrong:** The system gives timing advice based on the current H-1B cap season calendar (registration in March, lottery in March-April, filing April-June). But USCIS has changed the process multiple times -- the Jan 2025 DHS Final Rule already changed cap-gap extension dates. Future regulatory changes could shift registration windows, add second lotteries, or change eligibility criteria.

**Prevention:**
1. Store all H-1B calendar dates in a configuration file (`config/h1b-calendar.yml`), not hardcoded in mode files or scripts.
2. Include a `last_verified` date in the calendar file. If >6 months old, warn the user to verify dates with their DSO.
3. Link to USCIS official calendar page in all timing-related output.

**Phase:** M6 (H-1B cap season awareness).

---

### Pitfall 12: NAICS Code Misinterpretation in USCIS Data

**What goes wrong:** The USCIS data includes NAICS industry codes for employers. A developer might use these to filter "tech companies" but NAICS codes are self-reported on Form I-129 and often inaccurate. A fintech company might file under "Finance" (NAICS 52) rather than "Software" (NAICS 54).

**Prevention:** Use NAICS codes as a supplementary signal, never as a primary filter. Weight them low in any industry-based filtering. Display the NAICS code but don't hide results based on it.

**Phase:** M3 (H-1B data lookup). Minor consideration during implementation.

---

### Pitfall 13: Layoffs/Funding Data Source Instability

**What goes wrong:** The offer risk scoring feature (M11) plans to scrape layoffs.fyi and similar sources. These are community-maintained sites with no API guarantees. Layoffs.fyi in particular has changed format multiple times and could go offline.

**Prevention:** Treat layoff data as supplementary signal with LOW confidence. Cache aggressively (30 days). If source is unavailable, omit the risk component rather than failing the entire score. Consider multiple sources (layoffs.fyi + Crunchbase + news search) for redundancy.

**Phase:** M11 (offer risk scoring).

---

### Pitfall 14: Report Number Collision with Existing Career-Ops Bug

**What goes wrong:** The existing codebase already has a known bug where concurrent batch runs can collide on report numbers (documented in CONCERNS.md). Adding visa-specific reports or extending existing reports with visa sections multiplies the surface area for this collision.

**Prevention:** Do not create a separate visa report file. Extend the existing report format with a "Visa Assessment" section. This avoids doubling the report number allocation problem. If the existing bug is fixed before the visa module ships, even better -- but don't depend on that.

**Phase:** M2 onward (any milestone that generates report content).

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| M2: Keyword detection | Negation false positives (#2) | Negative-pattern-first approach; test suite of 50+ JD snippets |
| M2: Data contract | Visa data in wrong layer (#5) | Update USER_PATHS and .gitignore in first PR |
| M3: H-1B lookup | Employer name mismatch (#1) | Fuzzy matching + alias map; never return false "no history" |
| M3: H-1B lookup | CSV schema drift (#6) | Schema validator on import; version-aware column mapping |
| M4: E-Verify scraping | Scraper fragility (#7) | Response validation; health check command; graceful degradation |
| M4: E-Verify scraping | Batch mode incompatibility (#8) | WebFetch fallback designed from day one |
| M5: OPT tracking | Unemployment miscounting (#3) | Cumulative counting; mandatory disclaimer; comprehensive test suite |
| M6: Cap season | Outdated timing advice (#11) | Config-driven calendar; last_verified date; DSO referral |
| M7: Composite score | Cache staleness (#4) | Differentiated TTLs; date display; partial-data flags |
| M7: Composite score | Calibration drift (#9) | v1 disclaimer; outcome tracking data structure designed now |
| M9: Outcomes | Insufficient data for calibration | Need 20+ outcomes; don't auto-adjust weights until then |
| M11: Risk scoring | Layoff data source instability (#13) | Multiple sources; graceful degradation; supplementary-only weight |
| M12: Network layer | Privacy exposure (#10) | .gitignore + opt-in + anonymized dashboard display |
| All milestones | Report number collision (#14) | Extend existing reports; don't create parallel report files |

## Sources

- [USCIS H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub) -- data fields, fiscal year coverage, CSV downloads
- [USCIS H-1B Employer Data Hub Files (Archive)](https://www.uscis.gov/archive/h-1b-employer-data-hub-files) -- historical data files
- [USCIS Cap-Gap Extension Policy](https://www.uscis.gov/working-in-the-united-states/temporary-workers/h-1b-specialty-occupations/extension-of-post-completion-optional-practical-training-opt-and-f-1-status-for-eligible-students) -- Jan 2025 rule change extending cap-gap to April 1
- [Study in the States: Unemployment Counter](https://studyinthestates.dhs.gov/sevis-help-hub/student-records/fm-student-employment/unemployment-counter) -- official unemployment day counting rules
- [Study in the States: STEM OPT Extension Overview](https://studyinthestates.dhs.gov/stem-opt-hub/additional-resources/stem-opt-extension-overview) -- 150-day cumulative limit
- [E-Verify Employer Search](https://www.e-verify.gov/e-verify-employer-search) -- public employer lookup tool
- [USCIS Affiliate/Subsidiary Definition Memo](https://www.uscis.gov/sites/default/files/document/memos/2017-8-9-PM-602-0147-H-1BAffiliateSubsidiary.pdf) -- parent/subsidiary filing relationships
- [hiQ v. LinkedIn / CFAA Web Scraping Ruling](https://www.whitecase.com/insight-our-thinking/web-scraping-website-terms-and-cfaa-hiqs-preliminary-injunction-affirmed-again) -- legal framework for scraping public data
- [Web Scraping Legal Guide 2025](https://mccarthylg.com/is-web-scraping-legal-a-2025-breakdown-of-what-you-need-to-know/) -- CFAA and ToS considerations
- [Quora: Job posts silent about visa sponsorship](https://www.quora.com/Many-job-posts-keep-silence-about-visa-sponsorship-I-want-to-ask-while-there-are-some-posts-which-mention-visa-sponsorship-isnt-provided-keeping-silence-about-providing-or-not-providing-can-be-a-positive-sign) -- real-world signal about JD silence on sponsorship

---

*Confidence: HIGH for pitfalls 1-5 (verified with official USCIS sources and existing codebase constraints). MEDIUM for pitfalls 6-10 (based on domain knowledge and web scraping ecosystem research). LOW for pitfalls 11-13 (based on pattern recognition from similar projects, not verified against specific implementation).*
