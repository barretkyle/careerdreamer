# Phase 1: Korean README - Research

**Researched:** 2026-04-09
**Domain:** Localization (Markdown README translation)
**Confidence:** HIGH

## Summary

This phase is a pure content localization task: translate the English README.md (271 lines) into Korean as README.ko-KR.md, then add a Korean language link to the English README header. No code changes, no new dependencies, no runtime behavior changes.

The project already has an established translation precedent -- README.es.md (Spanish, 273 lines) -- which demonstrates the exact structural pattern to follow. The Korean translation has a user-provided draft that defines tone and style. The task reduces to: replicate the Spanish translation pattern with Korean content, and add two small insertions to README.md (language switcher link + KO badge).

**Primary recommendation:** Follow the README.es.md structural template exactly. Use the user's draft translation as the primary content source. Two files touched: one created (README.ko-KR.md), one edited (README.md lines 3 and 29).

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Full 1:1 translation -- every section of README.md is translated, maintaining identical structure
- **D-02:** Technical terms stay in English as-is (Claude Code, Playwright, Node.js, YAML, ATS, JD, STAR+R, etc.) -- standard practice for Korean dev documentation
- **D-03:** All URLs and links remain pointing to English resources -- no localization of external links
- **D-04:** Translation tone: natural Korean developer documentation style -- not stiff/formal, uses native phrasing
- **D-05:** Language switcher in README.md updated to: `[English](README.md) | [Espanol](README.es.md) | [한국어](README.ko-KR.md)`
- **D-06:** KO badge added to badge row: `https://img.shields.io/badge/KO-white?style=flat` with alt text "KO"
- **D-07:** File named `README.ko-KR.md` (full locale code, matching LOC-01 requirement)

### Claude's Discretion
- Section heading translations (follow natural Korean phrasing from the reference draft)
- Table formatting adjustments if needed for Korean character widths

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| LOC-01 | Korean README (README.ko-KR.md) with identical section structure to English README | Structural template from README.es.md; user draft provides translation content; D-01 through D-04 define translation rules |
| LOC-02 | Korean language link added to README.md header | D-05 defines exact switcher format; D-06 defines KO badge; insertion points identified at README.md lines 3 and 29 |
</phase_requirements>

## Standard Stack

No libraries or dependencies involved. This phase is pure markdown file creation and editing.

### Core
| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| Markdown | N/A | File format for README | Project convention -- all READMEs are .md files |
| shields.io | N/A | Badge generation | Already used for EN/ES/DE/FR/PT-BR badges |

### Alternatives Considered
None -- the approach is fully constrained by existing project patterns.

## Architecture Patterns

### Established Translation File Pattern
[VERIFIED: codebase inspection]

Translation files in this project follow a consistent pattern:

1. **File location:** Project root, named `README.{locale}.md`
2. **Language switcher:** Line 1, plain markdown links: `[English](README.md) | [Espanol](README.es.md)`
3. **Badge row:** Language badges after the tool badges, format: `https://img.shields.io/badge/{LANG}-{color}?style=flat`
4. **Structure:** 1:1 section mapping with English README -- same sections, same order, translated content
5. **Links:** All internal repo links and external URLs remain unchanged (pointing to English resources)
6. **Images:** Same image references (docs/hero-banner.jpg, docs/demo.gif) -- alt text translated
7. **Code blocks:** Commands stay in English; inline comments translated
8. **Technical terms:** Kept in English (consistent with Korean dev documentation conventions)

### README.md Section Structure (source of truth)
[VERIFIED: README.md inspection]

The English README has these sections in order:
1. Language switcher (line 1)
2. Hero banner + tagline (centered HTML)
3. Badge row (tool badges + language badges)
4. Demo GIF + stats line
5. Discord CTA
6. "What Is This" -- project description
7. "Features" -- feature table
8. "Quick Start" -- installation steps
9. "Usage" -- slash command reference
10. "How It Works" -- ASCII flow diagram
11. "Pre-configured Portals" -- company list
12. "Dashboard TUI" -- dashboard instructions
13. "Project Structure" -- directory tree
14. "Tech Stack" -- technology badges + list
15. "Also Open Source" -- cv-santiago link
16. "About the Author" -- bio
17. "Star History" -- chart embed
18. "Disclaimer" -- legal text (4 points)
19. "License" -- MIT
20. "Let's Connect" -- social badges

### README.es.md Deviations from English
[VERIFIED: README.es.md inspection]

The Spanish translation has minor structural differences worth noting:
- Adds a "Documentacion" section (links to docs/) not present in English README
- "Also Open Source" section appears after "Documentacion" (different ordering)
- Missing "training" and "project" slash commands from Usage section
- Missing the "agentic" paragraph after the Important callout
- Missing the "Heads up" callout about first evaluations
- Email badge uses `hola@santifer.io` instead of `hi@santifer.io`

**Recommendation for Korean:** Match the ENGLISH README structure exactly (not the Spanish), since D-01 specifies "identical section structure to English README." Include all sections present in English, even those the Spanish translation omitted.

### Insertion Points in README.md
[VERIFIED: README.md line-by-line inspection]

Two edits needed:

1. **Line 3** (language switcher): Currently `[English](README.md) | [Espanol](README.es.md)` -- append ` | [한국어](README.ko-KR.md)`
2. **Line 29** (badge row, after PT-BR badge): Add `<img src="https://img.shields.io/badge/KO-white?style=flat" alt="KO">` after the PT-BR badge line

### Anti-Patterns to Avoid
- **Translating URLs:** Links like `docs/SETUP.md`, `LEGAL_DISCLAIMER.md`, GitHub URLs must remain in English
- **Translating code/commands:** `git clone`, `npm install`, `claude`, `/career-ops` stay as-is
- **Over-formalizing Korean:** D-04 specifies natural developer documentation tone, not stiff formal Korean
- **Following Spanish structure instead of English:** The Spanish README has deviations -- always use English as the canonical source

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Badge URLs | Custom badge images | shields.io URL pattern | Consistent with existing badges, auto-rendered |
| Language switcher | Custom navigation component | Plain markdown links on line 1 | Established project pattern, zero dependencies |

## Common Pitfalls

### Pitfall 1: Section Count Mismatch
**What goes wrong:** Korean README has fewer or more sections than English README
**Why it happens:** Translator accidentally merges sections or follows Spanish precedent which omits some content
**How to avoid:** Use English README as the canonical source, verify section-by-section after translation
**Warning signs:** Line count differs by more than ~30 lines from English (271 lines); missing H2 headings

### Pitfall 2: Broken Markdown Links
**What goes wrong:** Internal links (e.g., `[LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md)`) get translated or broken
**How to avoid:** All href targets stay exactly as in English -- only display text gets translated
**Warning signs:** 404s when clicking links in the rendered README

### Pitfall 3: Badge Row Formatting
**What goes wrong:** KO badge inserted in wrong position or with wrong HTML structure, breaking the centered layout
**Why it happens:** Badge row uses HTML `<p align="center">` with specific line breaks
**How to avoid:** Insert KO badge on a new line after PT-BR badge, before the closing `</p>` tag, maintaining the `<br>` before the language badges line
**Warning signs:** Badges render on wrong line or alignment breaks

### Pitfall 4: Language Switcher in Korean File
**What goes wrong:** Korean README's own language switcher doesn't include itself or has wrong links
**How to avoid:** Korean file line 1 should be: `[English](README.md) | [Espanol](README.es.md) | [한국어](README.ko-KR.md)` -- same as what goes in the English README
**Warning signs:** Clicking language links from Korean README doesn't navigate correctly

### Pitfall 5: ASCII Art Diagram Corruption
**What goes wrong:** The "How It Works" ASCII flow diagram breaks when labels are translated to Korean (different character widths)
**How to avoid:** Keep box alignment with Korean text, test that it renders correctly in monospace. Korean characters are typically double-width in monospace fonts, so box widths may need adjustment
**Warning signs:** Misaligned boxes or broken lines in the rendered code block

## Code Examples

### Language Switcher Line (for both README.md and README.ko-KR.md)
```markdown
[English](README.md) | [Espanol](README.es.md) | [한국어](README.ko-KR.md)
```
Source: D-05 from CONTEXT.md

### KO Badge Addition (insert after line 29 in README.md)
```html
  <img src="https://img.shields.io/badge/KO-white?style=flat" alt="KO">
```
Source: D-06 from CONTEXT.md

### Hero Tagline (Korean, from user draft)
```html
<p align="center">
  <em>몇 달간 수동으로 지원서를 넣다가, 차라리 시스템을 만들기로 했습니다.</em><br>
```
Source: User-provided draft translation referenced in CONTEXT.md

### Korean Transliteration Pattern for Novel Terms
```markdown
에이전틱(agentic)
```
Source: User draft style note -- Korean transliteration with English in parentheses for terms without established Korean equivalents

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Manual visual inspection + markdown link check |
| Config file | None needed |
| Quick run command | Visual diff of section headings between README.md and README.ko-KR.md |
| Full suite command | `node test-all.mjs` (existing project test suite) |

### Phase Requirements to Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| LOC-01 | README.ko-KR.md exists with identical section structure | smoke | `test -f README.ko-KR.md && echo "exists"` | Wave 0 |
| LOC-01 | Section headings match English README count and order | manual-only | Compare H2 headings between README.md and README.ko-KR.md | N/A |
| LOC-02 | README.md language switcher includes Korean link | smoke | `grep "한국어" README.md` | Wave 0 |
| LOC-02 | README.md badge row includes KO badge | smoke | `grep "KO-white" README.md` | Wave 0 |

### Sampling Rate
- **Per task commit:** `grep -c "^## " README.ko-KR.md` (verify section count matches English)
- **Per wave merge:** Visual inspection of rendered README on GitHub
- **Phase gate:** All 4 smoke checks pass + visual inspection

### Wave 0 Gaps
None -- no test framework needed for this content-only phase. Smoke checks are inline bash commands.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | Korean characters render correctly in GitHub markdown tables without special handling | Common Pitfalls | LOW -- GitHub has full Unicode support; tables may need width adjustment at most |
| A2 | The user's draft translation covers all sections of the current English README | Code Examples | LOW -- if draft is incomplete, remaining sections can be translated following the same tone |

**All other claims were verified by direct codebase inspection.**

## Open Questions (RESOLVED)

1. **User's draft translation completeness** -- RESOLVED
   - What we know: CONTEXT.md references a "complete draft Korean translation" with style notes
   - What's unclear: Whether the draft covers the exact current version of README.md (271 lines, all 20 sections)
   - Recommendation: Use draft as primary source; if any sections are missing, translate them following the established tone from the draft
   - **Resolution:** Plan 01-01 Task 1 uses the draft as primary source and explicitly enumerates all 20 sections to translate. If the draft is incomplete for any section, the executor translates the missing sections following the same tone. This is codified in the task action under "Structure (per D-01)."

2. **README.es.md language switcher update** -- RESOLVED
   - What we know: English and Korean READMEs will both have the 3-language switcher
   - What's unclear: Whether README.es.md should also be updated to include the Korean link in its switcher
   - Recommendation: Update README.es.md line 1 as well for consistency (currently only has EN + ES). This is a minor addition outside strict phase scope but prevents navigation dead-ends. Flag for planner to include or defer.
   - **Resolution:** Plan 01-01 Task 2 explicitly includes updating README.es.md language switcher to add the Korean link. The plan's files_modified list includes README.es.md, and the task action specifies the exact edit. Included in scope to ensure all three README files cross-link consistently.

## Sources

### Primary (HIGH confidence)
- README.md (271 lines) -- direct codebase inspection, canonical English source
- README.es.md (273 lines) -- direct codebase inspection, structural precedent
- 01-CONTEXT.md -- user decisions D-01 through D-07
- REQUIREMENTS.md -- LOC-01, LOC-02 definitions

### Secondary (MEDIUM confidence)
- None needed -- all findings from direct codebase inspection

### Tertiary (LOW confidence)
- None

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- no libraries, pure markdown
- Architecture: HIGH -- existing translation pattern fully documented from codebase
- Pitfalls: HIGH -- common localization issues well-understood, verified against actual file structure

**Research date:** 2026-04-09
**Valid until:** Indefinite (content localization patterns are stable; re-research only if README.md structure changes significantly)
