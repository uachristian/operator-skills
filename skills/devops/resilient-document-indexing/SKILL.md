---
name: resilient-document-indexing
description: "Use when building or repairing a last-good document index over slow, blocking, or partially observable storage."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [indexing, sqlite, search, storage, resilience]
---

# Resilient Document Indexing

## When to Use

Use for search over synced folders, network shares, removable media, or any source where traversal, metadata lookup, path resolution, or hydration may block or silently omit files. The source stays canonical. Do not widen read or write authority to fix liveness.

## Keep search independent of the source

- Serve the last-good local index read-only. Report freshness separately from result quality. On stale data, request a refresh and return immediately; on cold start, bound the wait and report unavailable if no usable index exists.
- Run source-backed work in a disposable subprocess with a parent-side deadline and bounded cleanup. A thread timeout does not stop a blocked syscall. Startup and availability checks must inspect only local config and index state.
- Use a nonblocking per-index OS lock to prevent refreshes across processes, plus retry cooldown. Store a monotonic dirty generation; a successful refresh clears only the generation it observed, never a newer write.
- For direct document reads, keep canonicalization, root containment, allow/deny policy, stat/open/read, and relative-path rendering inside the same deadline. Validate a bounded regular-file result and never return raw worker diagnostics or absolute source paths.

## Build and publish a candidate

1. **Stage next to the publication target.** Use SQLite's backup API to seed a private candidate from the last-good index; copying the database file alone may omit WAL state. Use unique temporary names. The serving layout must not reuse the predecessor's sidecars; close/checkpoint the candidate to a self-contained database before publication, or use separate generation directories and publish a generation pointer atomically.
2. **Refresh incrementally.** Track a stable per-path fingerprint such as high-resolution mtime plus size. Read changed/new files only. If a file moves during the read or cannot be read, do not advance its stored fingerprint. Retain its prior eligible row and retry later; use content hashes or an authoritative revision when metadata is insufficient.
3. **Distinguish absence from deletion.** A timeout, traversal error, inaccessible prefix, or suspicious count drop is not a deletion signal. Delete only from a successful, sufficiently complete scan with a proportional loss limit and explicit handling of whole-prefix omissions. For small indexes, guard against near-empty candidates even when a minimum allowance would technically permit the drop. When the source cannot attest completeness, use repeated observations or authoritative tombstones. Review intentional mass deletions separately.
4. **Migrate additively.** Seed from the last-good copy, add fingerprint columns with unknown sentinels, and update confirmed rows. Do not delete based on omissions during this migration pass; a later schema-current scan handles removals.
5. **Gate before swapping.** Require successful bounded execution, expected schema, `PRAGMA integrity_check`, row and deletion invariants, and retrieval evaluations against the staged candidate. Include queries that must return nothing. Publish only after all gates pass. A valid SQLite file can still represent a disastrous partial scan. On hold, leave live bytes unchanged.

## Preserve privacy across last-good serving

Preserving a previous row is a liveness decision, not proof that cached data is still permitted. Where visibility depends on content classification, classify the entire file before truncating for search, stamp the policy version, and require positively verified eligibility on every serving surface: results, counts, snippets, links, backlinks, and enrichment. Quarantine an omitted or unreadable policy-fenced row when its eligibility cannot be confirmed. A proven policy-empty generation can be valid; distinguish it explicitly from an empty source scan. Generated timestamps may label freshness but should not silently bias ranking toward regenerated files.

## If capture writes feed the index

Do not treat atomic per-file rename as a multi-file transaction. Use a stable operation ID, cross-process serialization, a durable intent and recovery record, and an explicit dirty-generation update. If the source write commits and indexing or logging fails, reconcile from durable evidence on retry instead of repeating the write. Apply path policy before any side effect. Read authority does not imply capture authority.

## Verification checklist

- [ ] Slow metadata and content reads cannot stall startup or stale-index search; first build and direct reads meet their deadlines.
- [ ] Failures, empty/partial scans, and rejected retrieval evaluations leave live bytes untouched.
- [ ] Second unchanged refresh opens no unchanged content; small legitimate removals work without permitting a collapse.
- [ ] Schema upgrade retains omitted rows; unverified policy-fenced content stays hidden.
- [ ] Competing processes start one refresh, and a dirty generation written mid-refresh survives.
- [ ] Capture, if present, has a safe retry after source commit but before receipt or index update.
- [ ] Exact candidate passes a bounded real-source probe in isolated local state; evidence contains counts, timings, and errors by class, not document text.

Back up the installed reader, config, and prior index generation before release. Roll back them together when schema compatibility requires it. Distinguish files installed from runtime activated and verified; do not force a second restart to confirm the first.
