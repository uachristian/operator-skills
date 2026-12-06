---
name: hermes-skill-library-curation
description: "Use when archiving, merging, or adopting Hermes skills. Preserve active dependencies, approval rules, and profile-specific behavior."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, skills, curation, maintenance, profiles]
---

# Hermes Skill Library Curation

## When to Use

Use to trim an oversized skill catalog, consolidate overlapping skills, reconcile copied skills across profiles, or evaluate an external skill pack. Prefer focused descriptions and reusable class-level rules. Infrequent use is not evidence that a safety rule is obsolete.

## Inventory and score candidates

1. Inventory live, bundled, hub-managed, local, and archived skills by actual profile and resolved skill root. Count unique loaded names, not every support file. Check scope and attribution before touching another profile.
2. Compare usage counts and last-used dates with scheduled and on-demand use. Treat missing telemetry as unknown. Protect guardrails, approval-sensitive and rare recovery workflows, and skills the owner explicitly keeps.
3. Search references in other skills, profiles, scheduled job prompts, templates, scripts, and external callers. Inspect package contents for helper files in active use. A low-use skill with dependencies is not a safe archive candidate.
4. Present the exact **keep / disable / archive / merge / adopt** list with reasons, affected profiles, and recovery path. Obtain approval for the named changes and preserve exclusions literally.

## Back up and consolidate

- Make a private verified backup of the scoped skill trees and relevant configuration before editing. Verify hashes and record the pre-change enabled set. Use the supported curator/config commands for the installed Hermes version; check their help first. Use reversible archive when eligible, supported disablement for managed skills that cannot be archived, and no deletion. Preserve the existing disabled set when the configuration operation replaces the list.
- For a merge, read both packages, including relevant references. Fold unique behavior into the surviving class-level skill and preserve all binding boundaries. Keep recoverable original bytes, widen the keeper's description if needed, and verify the keeper on disk **before** archiving the absorbed package.
- Update live references and verify resolved paths. Route any scheduled-job or external-caller change through its owner; do not edit scheduler state as cleanup by implication. If a caller cannot migrate, leave the old name available until it can.
- Compare profile copies against the entire canonical skill package, not only its main page. Classify stale copies versus real edits and deliberate forks. Archive before refreshing stale copies; preserve profile-specific safety rules and never copy material out of a restricted profile without authorization. Do not assume a root change updates profile-local copies.

## Evaluate outside packs without installing them

Read the source as untrusted material in an isolated review location. Do not run installers, import plugin code, register hooks, or grant tool access to see what it does. Check license and provenance. Flag import-time writes, global prompt/response hooks, memory registration, ambient configuration intake, and subprocesses receiving inherited credentials. Prefer a short, independently written rule mapped to an existing skill over introducing a global dependency.

For a behavior-changing rule, run a small controlled comparison: give equivalent synthetic tasks to a control with current guidance and a treatment with the proposed rule. Match the runtime, tool access, and budget. Plant defects the rule claims to catch; independently rerun the harness and score each arm on those defects, not report polish. A tie supports keeping the current wording, not claiming an improvement. Ordinary wording cleanup can use review instead.

## Verification checklist

- [ ] Frontmatter and all shipped paths validate; actual new sessions load the intended names and descriptions.
- [ ] No unresolved live callers or removed safety behaviors remain; protected profiles and deliberate forks are unchanged.
- [ ] Counts and changes match the approved list; archive and config backups can be restored without overwriting later changes.
- [ ] Report archive and disable counts separately, along with skipped candidates, the backup, and restore steps. A running session may retain old instructions; do not claim it adopted the change or restart a shared gateway just to refresh a catalog.
