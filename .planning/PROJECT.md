# Career-Ops F-1 Visa Module

## What This Is

An extension to career-ops (AI job search automation pipeline) that adds F-1 international student features: visa sponsorship detection, H-1B sponsor history lookup, OPT timeline tracking, outcome analytics, and proactive company discovery. Transforms career-ops from "find good companies" into "predict and maximize hiring probability" for F-1 OPT/STEM OPT holders.

## Core Value

F-1 students can instantly know whether a company will realistically sponsor their visa — combining JD signals, actual H-1B filing history, E-Verify status, and OPT timing — so they never waste time on dead-end applications.

## Requirements

### Validated

<!-- Existing career-ops capabilities (confirmed via codebase map) -->

- ✓ JD evaluation with A-F scoring across 10 weighted dimensions — existing
- ✓ CV-to-JD matching with gap analysis — existing
- ✓ Batch evaluation of multiple offers in parallel — existing
- ✓ Portal scanning with configurable company/keyword lists — existing
- ✓ PDF CV generation via Playwright + HTML template — existing
- ✓ Application tracker with canonical states — existing
- ✓ Pipeline inbox for pending URLs — existing
- ✓ LinkedIn outreach message generation — existing
- ✓ Deep company research mode — existing
- ✓ Interview prep with STAR+R story bank — existing
- ✓ Pattern analysis for rejection trends — existing
- ✓ Update system with user data protection — existing
- ✓ Multi-language mode support (EN, DE, FR) — existing

### Active

<!-- F-1 visa module — new capabilities to build -->

- [ ] Korean README translation (contributor badge)
- [ ] Visa sponsorship keyword detection in JDs (3 modes: hard_filter, score_penalty, info_only)
- [ ] H-1B sponsor history lookup via local USCIS CSV data
- [ ] H-1B salary lookup via H1Bdata.info (web, cached)
- [ ] E-Verify employer registration lookup (Playwright, cached)
- [ ] OPT expiration and unemployment day tracking
- [ ] H-1B cap season awareness and timing recommendations
- [ ] Visa friendliness composite score (5-point, weighted)
- [ ] Outcome tracking with funnel/channel/visa-score correlation
- [ ] Feedback loop with sponsor blacklist and score corrections
- [ ] Proactive company discovery based on profile + H-1B data
- [ ] Offer risk scoring (layoffs, funding stage, time-to-hire)
- [ ] Network/referral layer with probability scoring
- [ ] Pipeline dashboard (HTML + Chart.js) with visa-specific views
- [ ] Visa-friendly company portal presets

### Out of Scope

- Mobile app — web/CLI first, career-ops is terminal-native
- LinkedIn API integration — no public API; manual input + AI assist instead
- Real-time job alerts — periodic scan is sufficient
- Immigration attorney matching — legal advice out of scope
- Multi-visa support (H-4, O-1, L-1) — F-1/OPT/H-1B only for v1

## Context

**Existing system:** career-ops is a fully functional AI job search pipeline with 15+ modes, batch processing, PDF generation, and portal scanning. Built on Node.js (mjs) + Playwright + Markdown/YAML data. The system was used to evaluate 740+ offers and land a Head of Applied AI role.

**Target user:** F-1 international students (OPT or STEM OPT) seeking employment in the US, particularly in tech/AI/data roles. They face unique constraints: visa sponsorship requirements, 90/150-day unemployment limits, H-1B lottery timing, and E-Verify requirements for STEM OPT.

**Data sources:** USCIS H-1B Data Hub (CSV, offline), H1Bdata.info (web scraping), E-Verify employer search (Playwright), layoffs.fyi (web scraping), Levels.fyi, Glassdoor.

**Codebase state:** Brownfield — all 13 validated capabilities are working. The codebase has a clear mode-driven architecture with strict user/system layer separation. New features plug into existing modes (oferta.md, scan.md, deep.md) and add new modes (discover, risk, feedback, network, outcomes, analytics).

## Constraints

- **Tech stack**: Must use existing Node.js + Playwright + Markdown/YAML stack — no new runtimes
- **Data contract**: User-layer files (cv.md, profile.yml, _profile.md) must never be auto-modified by system updates
- **Batch compatibility**: All new scoring/filtering must work in headless `claude -p` batch mode (no Playwright in batch — use WebFetch fallback)
- **Offline-first**: USCIS CSV data must work offline; web lookups cached 30 days
- **Existing modes**: New features extend existing modes (oferta, scan, deep) rather than replacing them

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| USCIS CSV local storage over API | Offline reliability, no rate limits, quarterly refresh sufficient | — Pending |
| 30-day cache for web lookups | Balance freshness vs. scraping frequency | — Pending |
| Weighted composite visa score (5-point) | Matches existing A-F scoring philosophy; 30/30/20/10/10 weights | — Pending |
| HTML + Chart.js dashboard (no server) | Aligns with existing static-file approach; GitHub Pages deployable | — Pending |
| Milestones map 1:1 to PRs | Each milestone is independently shippable and reviewable | — Pending |
| Korean README as M1 | Low effort, quick contributor badge, builds momentum | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? -> Move to Out of Scope with reason
2. Requirements validated? -> Move to Validated with phase reference
3. New requirements emerged? -> Add to Active
4. Decisions to log? -> Add to Key Decisions
5. "What This Is" still accurate? -> Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check -- still the right priority?
3. Audit Out of Scope -- reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-09 after initialization*
