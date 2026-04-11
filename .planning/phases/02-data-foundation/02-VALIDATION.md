---
phase: 2
slug: data-foundation
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-04-10
---

# Phase 2 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Node.js built-in test runner + custom test-all.mjs |
| **Config file** | `test-all.mjs` (existing project test harness) |
| **Quick run command** | `node test-all.mjs` |
| **Full suite command** | `node test-all.mjs` |
| **Estimated runtime** | ~5 seconds |

---

## Sampling Rate

- **After every task commit:** Run `node test-all.mjs`
- **After every plan wave:** Run `node test-all.mjs`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 5 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 02-01-01 | 01 | 1 | DATA-01 | — | N/A | integration | `node download-uscis.mjs --dry-run` | ❌ W0 | ⬜ pending |
| 02-01-02 | 01 | 1 | DATA-02 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 02-02-01 | 02 | 1 | DATA-03 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 02-02-02 | 02 | 1 | DATA-04 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 02-03-01 | 03 | 2 | H1B-01 | — | N/A | integration | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 02-03-02 | 03 | 2 | H1B-04 | — | N/A | integration | `node test-all.mjs` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] Visa test stubs for USCIS download, cache, and config validation
- [ ] Sample CSV test fixture in data/visa/sample/

*Existing test-all.mjs infrastructure covers framework needs.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| USCIS CSV download from real URL | DATA-01 | Requires network + USCIS server | Run `node download-uscis.mjs` and verify files in data/visa/uscis/ |
| Feature toggle (no visa.yml = no visa features) | DATA-03 | Requires end-to-end evaluation flow | Remove config/visa.yml, run evaluation, confirm no visa section in report |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 5s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
