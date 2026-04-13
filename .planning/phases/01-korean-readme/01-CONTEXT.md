# Phase 1: Korean README - Context

**Gathered:** 2026-04-09
**Status:** Ready for planning

<domain>
## Phase Boundary

Deliver a Korean translation of README.md as README.ko-KR.md and add a Korean language link to the English README header. No new features, no code changes -- pure localization.

</domain>

<decisions>
## Implementation Decisions

### Translation Scope
- **D-01:** Full 1:1 translation -- every section of README.md is translated, maintaining identical structure
- **D-02:** Technical terms stay in English as-is (Claude Code, Playwright, Node.js, YAML, ATS, JD, STAR+R, etc.) -- standard practice for Korean dev documentation
- **D-03:** All URLs and links remain pointing to English resources -- no localization of external links
- **D-04:** Translation tone: natural Korean developer documentation style -- not stiff/formal, uses native phrasing (e.g., "스프레드시트를 수동으로 업데이트하는 비효율을 제거하고" rather than literal word-for-word translation)

### Header & Navigation
- **D-05:** Language switcher in README.md updated to: `[English](README.md) | [Español](README.es.md) | [한국어](README.ko-KR.md)`
- **D-06:** KO badge added to badge row: `https://img.shields.io/badge/KO-white?style=flat` with alt text "KO"
- **D-07:** File named `README.ko-KR.md` (full locale code, matching LOC-01 requirement)

### Claude's Discretion
- Section heading translations (e.g., "What Is This" -> appropriate Korean heading) -- follow the natural Korean phrasing from the reference draft
- Table formatting adjustments if needed for Korean character widths

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Translation Reference
- `README.md` -- English source (270 lines, the canonical structure to match)
- `README.es.md` -- Spanish translation precedent (272 lines, shows how translations are structured in this project)

### Requirements
- `.planning/REQUIREMENTS.md` -- LOC-01 (Korean README with identical section structure), LOC-02 (Korean language link in README.md header)

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- `README.es.md`: Existing Spanish translation serves as the structural template -- same approach for Korean
- Language switcher pattern already established in line 1 of README.md: `[English](README.md) | [Español](README.es.md)`
- Badge row already has language badges (EN, ES, DE, FR, PT-BR) -- KO badge follows same pattern

### Established Patterns
- Translation files live in project root as `README.{locale}.md`
- Language switcher is plain markdown links on line 1
- Badge format: `https://img.shields.io/badge/{LANG}-{color}?style=flat`

### Integration Points
- README.md line 1: add `| [한국어](README.ko-KR.md)` to language switcher
- README.md badge section: add KO badge after PT-BR badge

</code_context>

<specifics>
## Specific Ideas

User provided a complete draft Korean translation as reference material. Key style notes from the draft:
- Hero tagline: "몇 달간 수동으로 지원서를 넣다가, 차라리 시스템을 만들기로 했습니다." (natural storytelling tone)
- Technical concepts explained in Korean context: "에이전틱(agentic)" with Korean transliteration in parentheses for novel terms
- Feature table uses Korean headers with concise descriptions
- Code comments in Quick Start section translated to Korean
- Disclaimer section fully translated with Korean legal phrasing

The draft should be used as the primary translation reference -- it represents the user's desired tone and style.

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 01-korean-readme*
*Context gathered: 2026-04-09*
