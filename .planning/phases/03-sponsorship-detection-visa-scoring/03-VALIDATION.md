---
phase: 3
slug: sponsorship-detection-visa-scoring
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-04-10
---

# Phase 3 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | node test-all.mjs (project's existing test runner) |
| **Config file** | test-all.mjs (root) |
| **Quick run command** | `node test-all.mjs` |
| **Full suite command** | `node test-all.mjs` |
| **Estimated runtime** | ~15 seconds |

---

## Sampling Rate

- **After every task commit:** Run `node test-all.mjs`
- **After every plan wave:** Run `node test-all.mjs`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 15 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 03-01-01 | 01 | 1 | SPNS-01 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-01-02 | 01 | 1 | SPNS-02 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-02-01 | 02 | 1 | H1B-02 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-02-02 | 02 | 1 | H1B-03 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-03-01 | 03 | 2 | VSCO-01 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-03-02 | 03 | 2 | VSCO-02 | — | N/A | unit | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-04-01 | 04 | 3 | SPNS-05 | — | N/A | integration | `node test-all.mjs` | ❌ W0 | ⬜ pending |
| 03-04-02 | 04 | 3 | SPNS-06 | — | N/A | integration | `node test-all.mjs` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] Test stubs for sponsorship-detect.mjs keyword classification
- [ ] Test stubs for h1b-lookup.mjs CSV querying
- [ ] Test stubs for visa-score.mjs composite scoring
- [ ] Test data fixtures using data/visa/sample/h1b_sample.csv

*Planner will refine these based on actual task breakdown.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Block G renders in evaluation report | SPNS-05 | Requires AI evaluation flow | Run `/career-ops oferta` on a test JD, verify Block G section appears |
| Batch mode visa scores | SPNS-07 | Requires batch pipeline | Run `batch-runner.sh` on test input, verify visa columns in output |
| Portal scanner sponsorship flags | SPNS-08 | Requires live portal access | Run `/career-ops scan` and check sponsorship indicator column |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 15s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
