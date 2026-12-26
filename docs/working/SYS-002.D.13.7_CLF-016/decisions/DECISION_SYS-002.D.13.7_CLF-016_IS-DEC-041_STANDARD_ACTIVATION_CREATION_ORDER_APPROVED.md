# CLF-016-IS-DEC-041 — Standard activation creation order

- **Decision ID:** CLF-016-IS-DEC-041
- **Date:** 26 December 2026
- **Status:** approved
- **Owner response:** « Je valide » in direct reply to the request to approve provisions A–H, their full documentary integration and publication on CLF-016.
- **Scope:** IS-AUD-020, relative creation order for newly admitted standard automatic independent activation checks of one scheduling event.
- **Reviewed checkpoint:** `4565d8f37c5e18aa60edd0e0e52b597257c5ebfd`

## Context

IS-DEC-035 requires proof before identity and ordinal allocation. IS-DEC-036–039 establish the four standard producer contracts; IS-DEC-040 establishes ascending original slot order in its scope. This approved Mush design extends relative creation order across standard categories and candidate executors, independently from execution comparison. Exact external reference-game behaviour was not verified.

## Approved provisions

1. **A — Common deterministic rule.** Apply one common relative creation rule to newly created standard automatic independent activation checks admitted by the same scheduling event across actors and categories.
2. **B — Relative creation order.** Sort the admitted occurrences by ascending logical deadline, approved category precedence, stable executor rank, then applicable pinned producer-specific order.
3. **C — Existing authorities.** Use IS-DEC-033 category precedence: `CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`; IS-DEC-014 candidate executor (the Pal itself, not its owner); and IS-DEC-040 ascending original equipped slot for the same event, executor and deadline. Residual ties such as multiple class grants require their own uniquely established rule.
4. **D — Before allocation.** Establish complete admitted membership, original occurrences and unique relative order before any new `OperationId` or `OperationOrdinal` assignment under IS-DEC-035; retain IS-DEC-024 atomic capacity checks.
5. **E — Preserve history.** Retain established order of distinct scheduling events and all previously assigned identities and ordinals. No retrospective reordering.
6. **F — No arbitrary tie-breaking.** No fallback on memory order, container traversal, newly assigned identifiers or ordinals, future outcomes or random draws. Require specific arbitration for unresolved ambiguity before allocating.
7. **G — Recovery.** Restore original occurrences, order evidence, assignments and established outcomes without recreation or new allocation consumption. Preserve verified continuation and existing fallback when evidence is insufficient.
8. **H — Scope.** Only the four standard categories are covered. Preserve special contracts; interleaving with other operations using shared allocation sequences remains open. Do not allocate an ambiguously ordered group.

## Verification cases

Assume one scheduling event, A precedes B and Pal A precedes Pal B by their own stable actor ranks, the first available operation ordinal is 1, all listed checks are admitted and no unrelated allocations intervene. The example grants no admission or timing rule.

| Logical deadline (ms) | Category | Executor / occurrence | Illustrative ordinal |
|---:|---|---|---:|
| 0 | `CLASS_SKILL` | A | 1 |
| 0 | `CLASS_SKILL` | B | 2 |
| 0 | `EQUIPPED_SKILL` | A, slot 1 | 3 |
| 0 | `BASIC_ATTACK` | A | 4 |
| 0 | `BASIC_ATTACK` | B | 5 |
| 1000 | `PAL_BASIC_ATTACK` | Pal A | 6 |
| 1000 | `PAL_BASIC_ATTACK` | Pal B | 7 |

Permuting input traversal yields the same relative creation order and, under these assumptions, the same assignments. Across distinct scheduling events preserve original assignments even if a later event produces an earlier deadline. An unresolved same-actor same-category class-grant tie or interleaving with non-standard work must not be resolved arbitrarily. Recovery verifies original assignments and outcomes rather than sorting surviving work anew. These are documentary reasoning cases, not ratified acceptance scenarios or executed tests.

## Boundaries

Keep the existing seven-component Scheduler execution key, SCHED-006 and IS-DEC-031/032/033 continuation. Causal admission under IS-DEC-027/028 retains its own comparator and FIFO; do not use the ordinary execution key to compare causal admissions. No new comparison component, counter, phase, eligibility, timing, transaction boundary or physical binding is approved. IS-AUD-019 remains open and IS-AUD-020 partially resolved. CLF-016 is `pending_validation`. Implementation `not_started`. Tests `not_executed`.

## Sources

- [IS-DEC-014](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md)
- [IS-DEC-024](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md)
- [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md)
- [IS-DEC-028](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md)
- [IS-DEC-031](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md)
- [IS-DEC-032](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md)
- [IS-DEC-033](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md)
- [IS-DEC-034](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md)
- [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md)
- [IS-DEC-036](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md)
- [IS-DEC-037](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md)
- [IS-DEC-038](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md)
- [IS-DEC-039](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md)
- [IS-DEC-040](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md)
- [Matrix §8.14](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#814-standard-activation-creation-order)

Publication authorized only on CLF-016. No canonical release, merge, rebase or pull request authorized.
