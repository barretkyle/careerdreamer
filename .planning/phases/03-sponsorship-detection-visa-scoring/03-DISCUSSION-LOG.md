# Phase 3: Sponsorship Detection + Visa Scoring - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md -- this log preserves the alternatives considered.

**Date:** 2026-04-10
**Phase:** 03-sponsorship-detection-visa-scoring
**Areas discussed:** JD signal detection, H-1B history lookup, Visa score formula, Evaluation integration, Scoring edge cases

---

## JD Signal Detection

| Option | Description | Selected |
|--------|-------------|----------|
| Keyword list only | Curated positive/negative keyword lists. Fast, deterministic, no AI tokens | |
| AI-assisted classification | Use Claude to interpret ambiguous JD text. More accurate on edge cases | |
| Hybrid: keywords first, AI for UNKNOWN | Keywords catch clear cases. Claude only for ambiguous JDs | ✓ |

**User's choice:** Hybrid approach
**Notes:** Balances accuracy and cost

### Keyword Management

| Option | Description | Selected |
|--------|-------------|----------|
| Hardcoded in script | Ship curated lists inside detection script. System updates improve lists | |
| External YAML config | Separate config/sponsorship-keywords.yml. Users can add custom keywords | ✓ |

**User's choice:** External YAML config

### AI Fallback Trigger

| Option | Description | Selected |
|--------|-------------|----------|
| Automatic | Claude analyzes context as part of normal flow when keywords don't match | ✓ |
| Opt-in via config flag | Add sponsorship_ai_fallback flag in visa.yml | |

**User's choice:** Automatic

---

## H-1B History Lookup

### Metrics

| Option | Description | Selected |
|--------|-------------|----------|
| Petition counts | Total initial + continuing petitions filed, approved, denied per year | ✓ |
| Approval rate percentage | Calculated approval rate | ✓ |
| Year-over-year trend | Is the company filing more or fewer petitions? | ✓ |
| Multi-year history window | Show 3-5 years of data | ✓ |

**User's choice:** All four metrics selected

### Name Matching

| Option | Description | Selected |
|--------|-------------|----------|
| Alias map + normalized exact | Use employer-aliases.yml first, then normalize. Per Phase 2 D-14 | ✓ |
| Alias map + substring contains | After alias fails, try substring matching | |

**User's choice:** Alias map + normalized exact (consistent with Phase 2)

---

## Visa Score Formula

### Missing Components

| Option | Description | Selected |
|--------|-------------|----------|
| Score with available, note gaps | Calculate partial score. Show 'partial score' label | |
| Normalize available weights to 100% | Redistribute to available components | |
| Default missing to neutral (3/5) | Assume neutral until real data arrives. Score always 'complete' | ✓ |

**User's choice:** Default missing components to neutral (3/5)

### Score Integration

| Option | Description | Selected |
|--------|-------------|----------|
| Separate Block G, additive to total | New Block G in report. Visa adjustment applied to final score | ✓ |
| Embedded in existing blocks | Visa data woven into existing A-F blocks | |
| Standalone, no merge | Displayed separately, no score impact | |

**User's choice:** Separate Block G, additive to total

---

## Evaluation Integration

### Hard Filter Timing

| Option | Description | Selected |
|--------|-------------|----------|
| Before full evaluation | Keyword detection first. WONT_SPONSOR + hard_filter = immediate SKIP | ✓ |
| After evaluation, before PDF | Full evaluation runs, then SKIP at end | |

**User's choice:** Before full evaluation (saves tokens)

### Batch Mode

| Option | Description | Selected |
|--------|-------------|----------|
| Full visa analysis inline | Batch workers include Block G. Keywords + USCIS CSV work headless | ✓ |
| Keyword-only in batch | Only keyword detection in batch, full analysis in interactive | |

**User's choice:** Full visa analysis inline

### Scan Filter

| Option | Description | Selected |
|--------|-------------|----------|
| Flag but don't filter | Scanner adds sponsorship indicator column, surfaces all offers | ✓ |
| Auto-filter in hard_filter mode | Skip known WONT_SPONSOR companies in pipeline | |

**User's choice:** Flag but don't filter

---

## Scoring Edge Cases

### Zero H-1B Filings

| Option | Description | Selected |
|--------|-------------|----------|
| Neutral (3/5) with label | No filings = neutral score, flagged as 'No H-1B history' | |
| Low score (2/5) as risk signal | No filing history = yellow flag | |
| Depends on company size | Large + zero filings = suspicious. Small/new = expected | ✓ |

**User's choice:** Size-dependent scoring

### Company Size Source

| Option | Description | Selected |
|--------|-------------|----------|
| Infer from JD text | Look for 'Fortune 500', 'Series A', employee count signals | ✓ |
| H-1B filing volume as proxy | High filings = large company | |
| Web search lookup | WebSearch for company size per evaluation | |

**User's choice:** Infer from JD text

### Government/Defense

| Option | Description | Selected |
|--------|-------------|----------|
| Detect via keyword + auto-flag | Add 'security clearance', 'TS/SCI', 'ITAR' to negative keywords | ✓ |
| Separate gov-contractor category | Distinct CLEARANCE_REQUIRED tier | |

**User's choice:** Detect via keyword + auto-flag

---

## Claude's Discretion

- Block G report section layout and formatting
- Sponsorship keyword list curation
- AI fallback prompt engineering
- Trend calculation thresholds
- Visa score weight integration mechanics

## Deferred Ideas

None
