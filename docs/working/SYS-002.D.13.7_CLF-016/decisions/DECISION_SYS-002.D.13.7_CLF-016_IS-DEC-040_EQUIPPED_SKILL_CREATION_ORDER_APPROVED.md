# CLF-016-IS-DEC-040 — Standard equipped skill creation order

- **Decision ID:** CLF-016-IS-DEC-040
- **Date:** 26 December 2026
- **Status:** approved
- **Owner response:** « Je valide » in direct reply to the request to approve provisions A–G, their full documentary integration and publication on CLF-016.
- **Scope:** IS-AUD-020, standard equipped-skill checks of one character created by one scheduling event for one deadline.
- **Reviewed checkpoint:** `144c1f09586df7bc912b9f5442585827dba3236d`

## Context

IS-DEC-035 requires proof of creation order before identity and ordinal allocation. IS-DEC-036 settles standard equipped-check cardinality while leaving tied creation order open. A specific Mush design choice is approved here. Exact behaviour in an external reference game was not verified. The seven-component Scheduler key already determines the order of assigned operations. An unconditional slot-first execution policy would alter that contract.

## Approved provisions

1. **A — Slot order within scope.** For standard equipped skills of the same character created by the same scheduling event for the same deadline, use ascending original slot order as the explicit business rule.
2. **B — Before allocation.** Establish the original admitted occurrences, complete membership and their relative slot order before assigning `OperationId` and `OperationOrdinal` under IS-DEC-035. That decision's other evidence and interleaving requirements continue to apply.
3. **C — Preserve history.** Preserve established order of distinct scheduling events and already assigned ordinals.
4. **D — Preserve comparison.** Keep the approved seven-component Scheduler key and category precedence. Slot order is a scoped creation rule and not an additional comparison component.
5. **E — Commitment guard.** Enforce SCHED-006, at most one successful ordinary commitment per executing actor and logical timestamp. Remaining requests follow existing verification and re-evaluation rules.
6. **F — Recovery.** Verify original occurrences, slot evidence, original ordinals, established outcomes and verified continuation without retrospective reordering.
7. **G — Special mechanics.** Preserve explicit grouped, exclusive and particular mechanics. Any ambiguity outside the approved rule remains subject to specific arbitration.

## Verification cases

Three admitted standard checks from slots 3, 1 and 2 created together for the same deadline must be allocated in relative order 1, 2, 3. If slot 3 already has ordinal 41 and slot 1 has ordinal 42 from a distinct later scheduling event and both are due at 10 s, slot 3 precedes slot 1 when earlier key components are equal. No new slot-first sorting occurs on recovery. Documented special mechanics retain their own rules. A missing or ambiguous original slot or unresolved interleaving follows IS-DEC-035 without an arbitrary fallback.

These are documentary reasoning cases. No new acceptance scenario has been ratified and no Unity tests have been executed.

## Boundaries

No absolute slot-first execution priority, cross-actor or cross-producer allocation order, new field, allocation sequence, eligibility, timing, transaction boundary or change to the preceding owner decisions is approved. IS-AUD-019 remains open and IS-AUD-020 partially resolved. CLF-016 is `pending_validation`. Implementation `not_started`. Tests `not_executed`.

## Sources

- [GDD Scheduler key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/144c1f09586df7bc912b9f5442585827dba3236d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2142)
- [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md)
- [IS-DEC-036](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md)
- [Matrix §8.13](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#813-standard-equipped-skill-creation-order)

Publication authorized only on CLF-016. No canonical release, merge, rebase or pull request authorized.
