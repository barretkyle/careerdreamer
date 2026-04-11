---
phase: 02-data-foundation
plan: 02
subsystem: visa-cache
tags: [cache, config, infrastructure, visa]
dependency_graph:
  requires: []
  provides: [visa-cache-utility, visa-config-template]
  affects: [download-uscis, visa-scoring, oferta-mode]
tech_stack:
  added: []
  patterns: [file-based-json-cache, feature-toggle-via-file-existence]
key_files:
  created:
    - visa-cache.mjs
    - test-visa-cache.mjs
    - config/visa.example.yml
  modified: []
decisions:
  - "Cache keys use md5 hash (6 chars) for deterministic, case-insensitive lookup"
  - "Expired entries auto-deleted on read (lazy cleanup)"
  - "Negative results cached as {found: false} to prevent re-scanning"
  - "T-02-06 mitigated: JSON.parse with try/catch + field validation before returning"
  - "T-02-07 mitigated: identifier sanitized to [a-z0-9-] only via regex replace"
metrics:
  duration: "2 minutes"
  completed: "2026-04-10"
  tasks_completed: 2
  tasks_total: 2
  files_created: 3
  files_modified: 0
  test_count: 8
  test_pass: 8
---

# Phase 02 Plan 02: Cache Layer and Visa Config Summary

File-based JSON cache with per-source TTLs (USCIS=90d, E-Verify=7d, Salary=30d) and visa.example.yml template enabling feature-toggle via file existence.

## What Was Built

### visa-cache.mjs
Standalone cache utility script with five core functions:
- `cacheKey(source, identifier)` -- deterministic, case-insensitive key generation using md5 hash
- `cacheGet(key)` -- retrieves cached payload, auto-deletes expired entries, validates JSON structure
- `cacheSet(key, source, payload, ttlOverride)` -- writes cache entry with configurable TTL
- `cacheClear(sourcePrefix)` -- clears all or source-scoped entries
- `cacheStats()` -- returns total/by_source/expired counts

CLI interface: `node visa-cache.mjs stats|clear|get`

### config/visa.example.yml
Commented template documenting all visa configuration options:
- `visa_status` -- F-1, H-1B, H-4-EAD, O-1, TN, green-card, citizen, other
- `sponsorship_mode` -- hard_filter, score_penalty, info_only (3 modes documented)
- `sponsorship_penalties` -- optional override for score_penalty mode (commented out)
- `cache_ttl` -- optional TTL overrides (commented out)
- `opt` -- Phase 4 placeholder for OPT timeline tracking (commented out)

### test-visa-cache.mjs
8 behavior tests covering roundtrip, expiry, non-existent keys, key pattern, case-insensitivity, negative caching, source-scoped clearing, and stats.

## Task Commits

| Task | Name | Commit | Files |
|------|------|--------|-------|
| 1 | Create visa-cache.mjs with set/get/clear/stats operations | af9ad4e | visa-cache.mjs, test-visa-cache.mjs |
| 2 | Create config/visa.example.yml template | 5bc36d2 | config/visa.example.yml |

## Deviations from Plan

None -- plan executed exactly as written.

## Threat Mitigations Applied

| Threat ID | Mitigation |
|-----------|------------|
| T-02-06 (Tampering: cache JSON files) | JSON.parse wrapped in try/catch; entry validated for required fields (key, source, expires, payload) before returning; corrupt files auto-deleted |
| T-02-07 (Tampering: cache key path traversal) | Identifier sanitized to `[a-z0-9-]` only via regex replace; no `..` or `/` possible in generated filenames |
| T-02-08 (Info Disclosure) | Accepted -- cache contains only public company H-1B data |
| T-02-09 (DoS: disk filling) | Accepted -- small JSON files, bounded by company count, cacheClear provides cleanup |

## Self-Check: PASSED

All 3 created files verified present. Both commit hashes (af9ad4e, 5bc36d2) verified in git log.
