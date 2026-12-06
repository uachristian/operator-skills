---
name: sealed-profile-runtime-installs
description: "Use when installing exact reviewed files into a sealed profile. Verify backups, restore permissions, and prove runtime activation."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [deployment, profiles, permissions, rollback, runtime]
---

# Sealed Profile Runtime Installs

## When to Use

Use for a narrow authorized deployment into a read-only runtime directory or protected file set. A seal is intentional. Do not change ownership, ACLs, profile boundaries, unrelated configuration, scheduler definitions, or credentials as a side effect.

## Freeze the exact install

1. Confirm the actual host, service identity, resolved `<profile>` root, interpreter/import roots, and how the changed file is loaded. Do not infer runtime identity from the source checkout.
2. Bind approval to immutable candidate bytes, exact source-to-destination pairs, live-before hashes or expected absence, final modes/ownership, and any activation or rollback budget. Extract from the approved object instead of a moving checkout. Verify related pins and live sibling imports in isolation before changing the runtime.
3. Lock the deployment against other writers. Constrain destinations to the authorized root, reject unexpected links or path/owner changes, and record the parent directory modes. If uncontrolled writers cannot be excluded, do not use a racy check-then-replace as proof of compare-and-swap; use the platform's guarded transaction or hold.
4. Back up each exact preimage outside the live tree and source checkout. Record originals, copies, hashes, relevant metadata, and absent destinations in a private manifest. Verify backups before opening permissions. Check syntax and document rollback without launching a live worker.

## Replace and reseal

- Open only the minimum required parent directories for the shortest time, normally owner-write only. Atomic replacement does not usually require changing the old file's mode. Never recursively unseal the tree.
- Stage unique siblings on the destination filesystem. Write and flush exact approved bytes, verify their hashes, set final metadata before replacement, and recheck the bound preimage immediately before an atomic swap. Sync the parent directory where required for crash durability.
- Per-file atomicity is not a multi-file transaction. Gate loaders or use generation-level activation when mixed versions are unsafe. Persist attempt state/identity with a recovery path, and restore recorded directory modes in cleanup even on failure. A hard interruption may skip cleanup: on resumption inspect journal, bytes, temp files, and seals before deciding what is installed. Do not glob-delete unknown staging artifacts.
- Read back every installed hash, mode, and owner, plus restored parent metadata. If the runtime approval prompt is denied or times out, do not retry or switch tools. Inspect live hashes/modes and backup integrity read-only, report observed partial effects, and obtain fresh authority as required.

## Match verification to the loader

| Loader | Proof |
| --- | --- |
| Fresh subprocess per scheduled tick | Observe the next natural run with a deadline. Correlate successful scheduler completion and operation-level evidence with the same job and a post-install run ID/time. Compare job definition separately from mutable run status. |
| Persistent process | Use an approved external supervisor during the reserved window. Verify the target's old/new process identity, stable process, capability/readiness and no new startup failures; check that protected action gates and unrelated scheduled definitions remain unchanged. |
| Deferred activation | Record installed bytes and seals, leave the live process untouched, and mark runtime verification pending. |

Do not restart an unrelated process or force a job that could perform real work merely to shorten verification. A missed observation window is pending evidence, not a diagnosis. A normal run does not prove a synthetic fault branch was exercised.

## Rollback and closeout

Restore only transaction-owned changes. Before rollback, require live files to match the installed candidate or a journaled partial state; preserve and escalate unknown intervening edits. Restore verified backups atomically using the same reseal pattern, remove only exact newly added targets still matching the candidate, and verify old hashes, metadata, and authorized runtime health. Do not exceed the restart budget on failure. Report exact candidate and destinations, backup, reseal evidence, activation proof (or pending state), and remaining rollback or approval steps.
