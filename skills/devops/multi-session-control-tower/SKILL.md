---
name: multi-session-control-tower
description: "Use when coordinating two or more agent sessions. Prove disjoint scope, verify independently, and serialize shared changes."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [orchestration, concurrency, change-control, verification, handoff]
---

# Multi-Session Control Tower

## When to Use

Use for two or more independent agent sessions with adjacent scopes, or a shared cutover while other sessions are active. For ordinary single-session work, use the normal handoff. Designate one coordinator and one writer per lane and shared resource. Coordination is not authority to mutate production.

## Hard write fence

The coordinator writes only the approved coordination ledger, scorecard, and handoff or decision records. It never edits files in active sibling worktrees, build roots, repositories, remote hosts, or live configuration owned by those sessions. Each lane receives explicit read and write allowlists plus a `DO NOT TOUCH` list. Resolve aliases and symlinks when checking paths; a worktree alone does not isolate a remote, state store, or process. Use tool/filesystem enforcement where available. Requests across fences become ledger entries assigned to the actual owner, not edits to make the roadmap match.

## Pre-launch disjointness check

| Axis | Required proof |
| --- | --- |
| Host/service | Identify the real endpoint and process owner; different aliases do not imply different hosts. On a shared host, prove targets are distinct or serialize. |
| Repository/branch | Compare changed paths on all relevant active and parked branches against a verified base. Include lockfiles, pinned dependencies, and release metadata. Record ordered integration for shared repositories; hold unresolved overlap. |
| Scratch/worktree | Give each session its own resolved roots, including generated output, caches and fixture state that can be written. |
| Profile/scheduler/state | Identify profile, job IDs, state roots, and protected locations. Do not start two writers for the same job/store even if the source branches differ. |
| Shared resources | Reserve a named writer and lock/window for each registry, live checkout, shared package generation, or gateway. No implicit grant to mutate any resource. |

Write the ownership map before dispatch. If a fence is ambiguous, allow only read-only work until the owner resolves it. Re-read the current ledger at pickup, before dispatch or owner questions, and before appending. Append under a lock or through one writer with a stale-precondition check; do not rewrite a shared record from a stale snapshot.

## Verify sibling claims independently

Inspect both the latest session handoff and primary evidence. Check worktree status, exact local tip and approved remote identity; a tracking ref can point to a local clone and prove no remote backup. Open actual verifier receipts and any waivers: confirm they cover the current post-remediation tip, required commands passed, and no required tests were removed or weakened. Review changed files and lockstep dependencies, actual loader/confinement rules and real consumers. For live changes, compare config and scheduler definitions to verified preimages, inspect rollback evidence, and check protected paths, seals, and process identities. A clean summary is neither evidence nor approval.

Use `PASS`, `PASS WITH GUARDRAILS`, or `HOLD`, with exact evidence and unverified claims. Give only affected lanes short steering instructions and confirm delivery on the next sweep. Set review-round and session budgets at kickoff; when they expire, close safe work and park unresolved tails rather than launching unbounded review loops.

## Serialize shared changes and restarts

One approved writer at a time. Before the lock holder changes a shared resource, re-read its current identity and reconcile drift; after release, publish the new identity for the next writer. Queue cross-cutting promotions instead of making every lane touch the shared registry. Treat live checkout updates that can trigger automatic reloads as restarts for planning purposes.

Reserve an approved quiet window: confirm affected sessions and jobs are idle or handed off, verify exact activation and rollback, and designate an external executor with a bounded restart budget. Record old/new process identity and stability, and verify untouched services. A failed restart does not authorize another. Continue unrelated disjoint work while the shared resource is held.

## Five-point closeout

1. **Source:** Exact tip is verified, the intended worktree is clean, and any required mirror is confirmed against the actual approved remote. No push by implication.
2. **Recovery:** Affected live changes have a verified backup manifest and tested rollback. Prune stale worktrees only after burn-in and confirming no uncommitted or parked work would be lost.
3. **Shared state:** The authorized writer updated and verified any affected registry or release record; prove operational health or record what is pending.
4. **Durable record:** Publish and link the accepted decision, evidence, and rollback location in the scoped knowledge store where applicable.
5. **Handoff:** Mark it `CLOSED` or `SUPERSEDED`, update ledger and scorecard, and give each parked item an owner, verified candidate identity, and exact resume gate.

## Kickoff and steer blocks

```text
Lane: <lane>; owner: <owner>; base: <verified identity>
Outcome / non-goals: <acceptance and exclusions>
Read / write / never touch: <exact paths, hosts, profiles and services>
Shared reservations: <resource, writer, preimage, window and rollback>
Proof to return: <artifact identities, commands, readback, known gaps>
Stop when: <overlap, drift, missing approval, timeout or budget>
```

For steering, lead with the verdict and what actually changed live. Give the single next action and exact blocking evidence, or say no action is needed. Do not expand a lane while the owner is trying to regain visibility.
