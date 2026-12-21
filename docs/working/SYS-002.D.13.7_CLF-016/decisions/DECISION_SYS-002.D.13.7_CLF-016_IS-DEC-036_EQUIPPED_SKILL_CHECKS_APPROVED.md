# DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036 — Equipped skill activation checks

- **Decision ID:** CLF-016-IS-DEC-036
- **Date:** 21 December 2026
- **Status:** approved
- **Authority:** explicit owner validation and publication authorization
- **Scope:** CLF-016 / IS-AUD-020; standard automatic character equipped-skill activation checks
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`

## Context

IS-AUD-020 examined the case where multiple equipped active skills are ready at the same logical decision point. IS-DEC-033 approves phase-1 category precedence; IS-DEC-034 approves activation-check evidence and multiple-output constraints; IS-DEC-035 approves original producer bindings and creation-order evidence. Those decisions do not determine the standard check cardinality for distinct equipped occurrences ready together.

## Decision

For the standard automatic character policy:

1. Perform one independent `ACTION_ACTIVATION_CHECK` for each distinct equipped skill occurrence admitted for evaluation at that decision point.
2. Each check produces zero or one activation request for its own occurrence.
3. Readiness alone does not grant admission. Eligibility, admission and final activation continue to follow the pinned policy and existing Scheduler contracts.
4. Preserve explicitly defined grouped or exclusive skill mechanics; this decision does not decompose or override them.
5. Preserve existing scheduled work and its verified identity/order. Do not silently merge, split, renumber or recreate already scheduled operations during recovery.
6. Apply IS-DEC-034 and IS-DEC-035 to provenance, producer bindings, scheduling links, creation order and exact recovery evidence.
7. Apply SCHED-006 and IS-DEC-032 to the ordinary successful-commitment guard. This decision does not authorize more than one successful ordinary action commitment per combat, executor and logical instant.

## Explicit non-decisions

- No slot priority, tie-break rule or new ordering rank is selected.
- No new precedence is added between equipped occurrences beyond the already approved category-level rules.
- No general policy for mixed producers or grouped checks is introduced beyond pinned mechanics and IS-DEC-034/035.
- No new schema field, physical storage representation, transaction boundary or Scheduler phase is approved.
- No change is made to SCHED-005, SCHED-006, SCHED-010, IS-DEC-033, IS-DEC-034 or IS-DEC-035.
- No Unity implementation or runtime behavior is certified by this decision.

## Consequences and verification

The standard check count is deterministic from the set of distinct equipped occurrences admitted for evaluation. Each check has independently traceable outcome evidence, including no-selection. Recovery must verify completed checks and the exact remaining checks before continuing. Any ordering among same-category checks must come from already approved producer evidence; this decision does not invent a slot-based ordering.

This decision resolves IS-AUD-020 only for this check-cardinality question. Slot/tie priority, remaining producer edge cases and physical bindings remain open. Implementation is `not_started`; tests are `not_executed`.

## Authorization and publication

The owner explicitly approved the independent-check model and authorized its integration and publication on the public CLF-016 working branch only. This is a working decision record, not a canonical GDD release. No merge, rebase, pull request or change to `main` is authorized by this decision.
