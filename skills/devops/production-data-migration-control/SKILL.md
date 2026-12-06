---
name: production-data-migration-control
description: "Use when migrating production CRM or SaaS data. Preserve source continuity and require exact readback, reconciliation, and rollback."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [migration, production, saas, reconciliation, rollback]
---

# Production Data Migration Control

## When to Use

Use for an authorized production migration that must be resumable, auditable, and reversible. The deliverable is a reconciled destination and a separately approved cutover, not a successful import command.

## 1. Freeze authority and the baseline

Keep the incumbent active and access it read-only from the migration. Never delete source records. Name the system of record per entity family and distinguish data lift, schema changes, staff access, and live cutover. Keep outbound messages, workflow automation, and event delivery disabled in the destination until separately approved, including implicit create-triggered actions.

Record the people authorized to approve and recover the change, exact source/destination identities, write modes, field ownership, per-batch caps, protected objects, stop conditions, and rollback. Show `<owner>` what will change in plain language before asking for approval tied to the frozen plan and exceptions. A general go does not authorize unrelated writes, sends, retries, or cutover.

## 2. Export and account for the source

- Use endpoint-specific pagination and durable per-family checkpoints, including child relationships. Keep immutable source system, object, and record IDs. Use a snapshot/as-of marker where supported; otherwise document drift and reconcile changes with a bounded reread or delta pass.
- Track successful empty reads separately from inaccessible or incomplete ones. Retain a private exception ledger for inaccessible, malformed, duplicate, and unmapped records. Nothing silently drops.
- Reconcile a disjoint partition of exported, inaccessible, and otherwise excepted identities against in-scope source totals when observable. Verify parent/child counts, no unexplained retry backlog, and a manifest of file lengths and hashes. Restarting a completed snapshot export must be a verified no-op.
- Keep raw private exports in approved restricted storage. Publish only counts, safe references, digests, and error classes; do not persist raw provider errors or customer fields in routine evidence.

## 3. Prove the destination contract

Separate capability discovery, learned request schemas, and observed response envelopes. Probe the actual read path; a catalog listing or mock does not prove a capability is callable, and an acceptance envelope does not prove a write is observable. Use sanitized fixtures that preserve field types, pagination, and error semantics. Reject unknown envelopes and conflicting success/error indicators before trusting payloads.

Map source identities, fields, relations, owners, stages, defaults, duplicates, and opt-outs. Preserve evidence for consent; missing or conflicting values never imply permission to contact. Check for existing same-concept objects before creating new ones. Phase schema work through objects, fields, then relations with server-side readback at each step; re-learn schemas after metadata changes. Freeze baselines by surface, role, filters, and visibility: a UI count and an API count are not automatically comparable.

## 4. Run a bounded, deterministic import

Bind an immutable plan to a digest, destination, schemas, allowable operations, source identities, and caps. Validate the complete plan before loading credentials. Use a single writer, idempotency/migration keys where supported, exact prechecks, a durable append-only attempt journal, and bounded readback. Preserve provenance on target records, including a match record when an existing destination row is intentionally reused. Use create-only by default; authorize and preimage-bind enrichment separately.

Record `prepared → attempting → succeeded | failed | uncertain`. Mark success only after observing exact destination IDs and required postconditions. Timeout, malformed acknowledgement, or a visibility gap after a send is **uncertain**, not a safe failure. Resume readback first; do not automatically retransmit. Preserve exact ownership for each observed item even if a bulk action partly commits. If the provider cannot prove atomicity or support item-level ownership, prefer single-item actions with a batch cap.

## 5. Prove canary, rollback, and scale

1. Select representative records in the final schema. Read back exact created IDs, relationships and consent, and compare against protected baselines with expected deltas. Require rerun to be a verified skip/no-op.
2. Rehearse rollback before scaling. Restore only approved changed fields whose live values still match the transaction's postimage; remove only proven migration-owned IDs in dependency order. Independently verify absence or restoration and protected baseline parity. An unobservable safety-critical property holds dependent work; do not substitute the submitted payload for readback.
3. Expand in restartable dependency-ordered batches. For each, persist the input manifest, receipt, exceptions, checkpoint, and count/identity reconciliation. Stop on unexpected count drift, partial pages, ambiguous relationships, or new permissions.

## 6. Keep completion states separate

An import can be complete while shadow routing, staff acceptance, or live cutover is on hold. Verify durable target processing and staff-visible scoped values, not only an HTTP success or aggregate dashboard. Test routing and opt-outs with approved shadow traffic. Require owner acceptance, monitoring, source continuity, and a proven rollback path before live cutover. Close with verified per-phase status, exceptions, unresolved uncertainties, and the next approval—not an implication that the new system is live.
