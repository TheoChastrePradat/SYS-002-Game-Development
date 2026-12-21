# CLF-016-IS-DEC-033 · Phase 1 category precedence

- **Status** `approved` by the owner on 21 December 2026
- **Owner response** « Je valide et j'autorise la publication » in direct reply to the two proposed provisions and the explicit request for publication on the CLF-016 working branch.
- **Scope** SYS-002.D.13.7 · CLF-016 · IS-AUD-020, partially resolved.
- **Sources** [matrix §8.6](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#86-approved-phase-1-category-precedence) · [review and approval handoff](../PASSATION_SYS-002_2026-12-21_CLF016_PHASE_1_PRIORITY_REVIEW.md) · SCHED-005 and SCHED-010 (T147). The reviewed proposal was prepared against commit `0e5d3ca94b2f6da0afb06409117da651ee551842` and remained local until the owner's explicit publication authorization.

## Decision

1. **Category precedence in 1B.** For independent activation checks with the same scheduled time and applicable phase and subphase, apply the following relative order across all candidate executors under the pinned `EventOrderingPolicyVersion`. The positions identify precedence only. No storage codes are selected.

| Position | Automatic ordinary action | Candidate kind from [D.13.1 §6.1](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L266-L280) |
|---|---|---|
| First | Class skill | `CLASS_SKILL` |
| Second | Equipped active skill | `EQUIPPED_SKILL` |
| Third | Character basic attack | `BASIC_ATTACK` |
| Fourth | Autonomous Pal basic attack | `PAL_BASIC_ATTACK` |

2. **Carry the order into 1C.** Process the requests actually selected in 1B in their verified relative order, including ties resolved by the existing key. Preserve the completed prefix, no-selection outcomes and pending requests under [IS-DEC-031](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md). Revalidate each pending request against current state at its turn. A rejection stays resolved. Continue with already selected work only, without selecting a substitute or reopening 1B. A verified retry reuses its outcome. Apply [IS-DEC-032](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) independently per executing actor and instant.

## Scope and exclusions

The approved relative order supplements SCHED-005 and preserves the existing seven-part comparison key, frozen sources, legitimate root absence, executor identity and original scheduling ordinal. Preserve the existing rules under IS-DEC-011–014, IS-DEC-022 and IS-DEC-027–032. The two provisions above neither choose a producer binding for a mixed check or multiple outputs nor create an additional selection or commitment. No numeric encoding, new tie-break, priority for `PAL_SKILL`, manual command, readiness, causal reaction, impact or target ranking is selected. No gameplay eligibility, parallel execution, RNG, migration or physical representation changes. The full InputSet and CLF-016 remain under review.

Implementation `not_started`, tests `not_executed`. Earlier decisions retain their original scope.
