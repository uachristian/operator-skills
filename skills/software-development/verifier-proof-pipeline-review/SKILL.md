---
name: verifier-proof-pipeline-review
description: "Use when reviewing release verifiers and proof manifests. Check that pass evidence is authentic, exact-candidate, and complete."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [verifier, release-review, proof, isolation, testing]
---

# Verifier Proof Pipeline Review

## When to Use

Use for defensive review of release gates, isolated test runners, or proof manifests that turn test execution into approval evidence. Ask whether a `PASS` proves that the required checks ran on the exact subject. A green maintained suite, successful process exit, and content hash answer different questions.

## Review the evidence chain

1. **Freeze the subject and trust roots.** Record commit/tree or archive digest, protected test/spec bytes, policy, verifier/controller identity, and runner/dependency identity. Derive trust anchors from outside the object being judged. Inspect archives before extracting into disposable state; a moving checkout cannot substantiate an exact-candidate verdict. Check identity again at closeout.
2. **Trace actual runner selection.** Review executable, arguments, working directory, imports, framework configuration, and environment. An allowlisted command does not prove a trusted runner was selected. Use trusted launcher and test-collection components independent of the candidate. Make sure the proof entrypoint tests the intended files and dependencies. A host-suite invocation is not evidence about a different candidate-proof invocation.
3. **Inspect the execution boundary.** Use separate workspaces for baseline and candidate, read-only protected inputs, no ambient credentials, no production mounts, and the minimum network and filesystem access. Bind the actual immutable image/interpreter to the receipt. Do not run candidate-controlled setup, helpers, or repository metadata on the host as part of a read-only review.
4. **Verify test semantics.** Compare collected and executed test identities with the protected inventory, including skip/error/timeout status. Require the intended baseline failure to be distinguishable from missing fixtures, import failures, or other setup errors. Require a healthy candidate control as well. If candidate code runs in the test process, in-process output is not an independent attestation.
5. **Validate the entire receipt.** Reject duplicate keys, unknown schema, nonliteral success flags, unexpected command count/order, incorrect phase or subject, failed prerequisites, timeouts, truncated required evidence, and disagreement with trusted process status. Bind baseline, candidate, tests, runner, policy, scope and result to a uniquely attributable run. Logs emitted by candidate code alone do not prove containment.
6. **Inspect the consumer.** Verify that the release gate or proposal publisher enforces the validated result and every upstream identity. Recheck freshness at consumption, using the same verified bytes or an immutable reference, not a mutable path opened again later. Render untrusted evidence as data and keep secrets out of persisted output. Runtime smoke against a stable alias does not prove exact candidate deployment.

## Safe regression matrix

Use owned disposable fixtures and trusted stubs for invalid states. Verify failure at the expected layer instead of counting any downstream error as proof of the invariant.

| Invariant | Required evidence |
| --- | --- |
| Runner identity | A known trusted runner and protected test inventory are recorded; unexpected or unresolved runner identity is rejected before execution. |
| Test coverage | A healthy control runs the expected tests; fixtures with empty collection, unexpected skips, and setup failure do not pass. |
| Isolation | Observe expected read/write and network policy for both workspaces using harmless canaries. No shared mutable test state or inherited credentials. |
| Receipt semantics | Reject incomplete phases, nonliteral flags, stale digests, and success paired with timeout or launcher failure. Confirm the exact consumer rejects them, not just a helper. |
| Portability | Verify a real archive restore and a supported checkout separately. Local repository identity must not come from unrelated parent metadata or inherited process environment. |
| Release binding | Confirm archive contents and modes match the advertised tree. A changed test, policy, subject, runner, or wrapper invalidates prior approval. |

## Verdict and closeout

- **APPROVE** only for the frozen identity with mandatory checks complete and no unresolved findings at the required severity.
- **BLOCK** when primary evidence shows a required proof invariant fails. State the invariant, layer, observed result, and impact.
- **HOLD** when required evidence is missing, stale, unobservable, or still under mandatory review. Report setup failures separately from product defects.

Reconcile outstanding reviewer reports before release. A predecessor's approval never applies to a successor, but unresolved findings carry forward until addressed on the current identity. Disclose unrun checks and concurrent drift, retain privacy-safe evidence, and leave the reviewed source and live system unchanged.
