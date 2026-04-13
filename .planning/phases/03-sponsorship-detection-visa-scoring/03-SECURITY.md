---
status: secured
threats_total: 15
threats_mitigated: 7
threats_accepted: 8
threats_open: 0
asvs_level: 1
phase: "03 -- sponsorship-detection-visa-scoring"
audited: 2026-04-11
---

# Phase 03 Security Audit -- Sponsorship Detection + Visa Scoring

## Threat Verification

### Closed (Mitigated)

| Threat ID | Category | Disposition | Evidence |
|-----------|----------|-------------|----------|
| T-03-01 | Spoofing | mitigate | `sponsorship-detect.mjs:74-82` -- validates all 4 required category keys (`positive_keywords`, `negative_keywords`, `government_blockers`, `authorization_blockers`), throws Error if missing. Parser only recognizes `key:` headers and `- "value"` items (lines 56-66), rejects all other patterns. |
| T-03-02 | Tampering | mitigate | `sponsorship-detect.mjs:95` -- `jdText.toLowerCase()` only. Lines 100-126 use `.includes()` for matching. No eval, no shell, no template interpolation. Matched keywords stored as strings in return arrays. JSDoc comment at line 39 references T-03-02. |
| T-03-07 | Tampering | mitigate | `h1b-lookup.mjs:185-189` -- company name used only in `toLowerCase()` + Map lookup / `toUpperCase()`. `normalizeEmployer()` (lines 153-172) is pure string transform (toLowerCase, trim, suffix strip, whitespace collapse). `cacheKey()` (lines 48-51) sanitizes identifier to `[a-z0-9-]` via regex replace. Never used in file paths, shell, or eval. |
| T-03-09 | Spoofing | mitigate | `visa-score.mjs:226-248` -- `applyPenalty()` checks `sponsorship_mode` against `hard_filter` and `score_penalty` explicitly; all other values fall through to info_only behavior (line 248: no penalty applied). Invalid mode defaults to info_only as specified. Weights are hardcoded constants (line 38-44), not user-configurable, so sum validation is compile-time (test 15, line 429-433). |
| T-03-10 | Tampering | mitigate | `visa-score.mjs:85-88,91-94` -- `parseFloat()` with `isNaN()` guard; invalid values fall back to defaults (`-0.7`, `-0.3` at line 59-60). Line 243: `Math.max(0, globalScore + penalty)` clamps to minimum 0. Test 12 (line 399-405) explicitly verifies clamping. |
| T-03-13 | Tampering | mitigate | `modes/oferta.md:101` -- Block G runs after Blocks A-F (JD already processed). Visa steps invoke standalone CLI tools (`sponsorship-detect.mjs`, `h1b-lookup.mjs`, `visa-score.mjs`) that operate on structured data, not raw JD text in mode instructions. Agent follows existing mode rules for untrusted text handling. |

### Closed (Accepted -- No Code Mitigation Required)

| Threat ID | Category | Disposition | Rationale |
|-----------|----------|-------------|-----------|
| T-03-03 | Information Disclosure | accept | CLI output contains only classification and matched keywords. No PII or secrets. JD text is user-provided. |
| T-03-04 | Denial of Service | accept | String matching is O(n*m) but bounded: JDs < 50KB, keywords < 100. No amplification vector. |
| T-03-06 | Tampering | accept | Cache files use JSON.parse in try/catch (h1b-lookup.mjs:67-73), field validation (lines 76-79), auto-delete on corruption. Already mitigated in Phase 2 visa-cache.mjs. |
| T-03-08 | Denial of Service | accept | readline processes CSV line-by-line with bounded memory. USCIS CSVs are 5-20MB each, finite count per fiscal year. |
| T-03-11 | Repudiation | accept | Scores are informational for user decision-making, not access control. No audit trail needed. |
| T-03-12 | Spoofing | accept | hard_filter is a user convenience, not a security boundary. Evasion results in manual evaluation by user. |
| T-03-14 | Information Disclosure | accept | USCIS H-1B data is public government data. No private information disclosed. |
| T-03-15 | Denial of Service | accept | Keyword detection is trivial overhead vs. full AI evaluation. Saves tokens by skipping WONT_SPONSOR JDs. |

### Closed (Post-Audit Fix)

| Threat ID | Category | Disposition | Evidence |
|-----------|----------|-------------|----------|
| T-03-05 | Spoofing | mitigate | `h1b-lookup.mjs:228-237` -- EXPECTED_HEADERS array validates 6 required column names via case-insensitive includes match. Files with mismatched headers are skipped with warning. Commit `d2ce206`. |

### Unregistered Flags

None. No `## Threat Flags` sections found in SUMMARY files.

## Accepted Risks Log

The following threats have been reviewed and accepted without code mitigation:

1. **T-03-03** -- CLI output contains only classification results; no sensitive data exposure.
2. **T-03-04** -- String matching bounded by JD size and keyword count; no amplification.
3. **T-03-06** -- Cache corruption handled by try/catch + auto-delete (Phase 2 pattern reused).
4. **T-03-08** -- CSV streaming is line-by-line with bounded file sizes.
5. **T-03-11** -- Scores are advisory, not authorization decisions.
6. **T-03-12** -- hard_filter evasion falls back to manual user review.
7. **T-03-14** -- H-1B data is public government information.
8. **T-03-15** -- Keyword matching overhead is negligible vs. AI evaluation.
