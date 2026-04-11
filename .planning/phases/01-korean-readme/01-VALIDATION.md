---
phase: 1
slug: korean-readme
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-04-10
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Node.js built-in (no test framework — markdown validation via scripts) |
| **Config file** | none — uses existing verify-pipeline.mjs |
| **Quick run command** | `node verify-pipeline.mjs` |
| **Full suite command** | `node test-all.mjs` |
| **Estimated runtime** | ~5 seconds |

---

## Sampling Rate

- **After every task commit:** Run `node verify-pipeline.mjs`
- **After every plan wave:** Run `node test-all.mjs`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 5 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01-01 | 01 | 1 | LOC-01 | — | N/A | file check | `test -f README.ko-KR.md && echo PASS` | ❌ W0 | ⬜ pending |
| 01-01-02 | 01 | 1 | LOC-01 | — | N/A | structure | `grep -c "^##" README.ko-KR.md` matches `grep -c "^##" README.md` | ❌ W0 | ⬜ pending |
| 01-01-03 | 01 | 1 | LOC-02 | — | N/A | content | `grep "한국어" README.md` | ✅ | ⬜ pending |
| 01-01-04 | 01 | 1 | LOC-02 | — | N/A | content | `grep "KO-" README.md` or `grep "badge/KO" README.md` | ✅ | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

*Existing infrastructure covers all phase requirements. No new test framework or stub files needed — verification is file existence and content grep checks.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Korean translation quality | LOC-01 | Translation accuracy requires human review | Read README.ko-KR.md and verify natural Korean phrasing, correct terminology |
| Section content completeness | LOC-01 | Cannot automate semantic equivalence check | Compare each section of README.ko-KR.md with README.md for content parity |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 5s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
