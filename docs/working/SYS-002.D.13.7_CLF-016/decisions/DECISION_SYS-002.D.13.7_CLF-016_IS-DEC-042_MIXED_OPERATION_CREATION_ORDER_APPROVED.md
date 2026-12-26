# CLF-016-IS-DEC-042 — Mixed operation creation order

- **Decision ID:** CLF-016-IS-DEC-042
- **Date:** 26 December 2026
- **Status:** approved
- **Owner response:** « Validation » in direct reply to the request to approve provisions A–G, their full documentary integration and publication on CLF-016.
- **Scope:** IS-AUD-020, mixed same-event creation order for the seven reviewed independent kinds and scoped shared identity allocation with immediate causal operations.
- **Reviewed checkpoint:** `29d8de4e374983b5ca875f398082667d04fc77e2`

## Context

The [review](../specifications/AUDIT_CLF-016_IS-AUD-020_MIXED_OPERATION_CREATION_REVIEW.md) identifies ambiguity in the original assignments even when execution order and the next ordinal coincide. The approved conventions complete the allocation order within their scope using pre-existing precedence and separate causal admission authority. These are Mush design choices.

## Approved provisions

1. **A — Scope.** Cover new independent operations of the seven reviewed kinds from one scheduling event, including preparation where applicable. Keep distinct event history, prior assignments and pinned special contracts.
2. **B — Existing constraints.** Establish complete membership and all required precedence constraints before allocation. Preserve original producer order, including the IS-DEC-041 activation subsequence. Require a unique pinned order within each kind where needed.
3. **C — Merge.** Among independent occurrences whose required predecessors are already placed, choose the earliest logical deadline, then the earliest applicable phase and subphase. Repeat on the remaining occurrences. This is a logical ordering step before any assignment.
4. **D — Remaining cross-kind ties.** For equal deadlines and phase contexts, use cooldown check before resource regeneration in 1A and action impact before periodic effect tick in 3, only where existing constraints leave a choice. These approved conventions affect creation only. Any other unresolved collision requires specific arbitration.
5. **E — Shared identity.** For one event emitting both kinds of work with no pre-existing mixed precedence, assign independent identities in the established order, then immediate causal identities in approved admission order, within the original atomic boundary. Preserve any already mandated mixed order. If it only partially resolves the interleaving, require a unique pinned completion before allocation. Do not compare causal operations with the independent key.
6. **F — Safety.** Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by traversal, new identifiers, future outcomes or RNG. Preserve the existing failure contracts.
7. **G — Recovery.** Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation. No renumbering, recreation or repeated consumption. Preserve the existing execution key, FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field.

## Verification cases

For one event creating a separate cooldown check, a standard activation check and a non-class impact at one deadline with next independent ordinal 41 and no conflicting mandatory precedence, the result is 41, 42, 43 respectively under any traversal. If two immediate reactions are also admitted without pre-existing mixed precedence, five identities are required, three independent ordinals and two chain-local admissions. Pending reactions still execute before the next independent operation. With only two independent ordinals available, the transaction cannot publish a partial result. A verified retry consumes nothing further. These are documentary reasoning cases only.

## Boundaries

The seven independent kinds are `EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, and `COMBAT_LIFECYCLE_CHECK`. Use the pinned context for each actual operation; derived readiness, references, verified retries and existing schedules create no new body. Only independent operations consume `OperationOrdinal`. Immediate causal operations consume a shared `OperationId` and chain-local `CausalAdmissionOrdinal`. IS-DEC-023/024 numeric and capacity rules do not prescribe an OperationId encoding or range.

Residual within-kind producer ties, other unresolved or special-case interleaving, special producer rules and physical bindings remain open. IS-AUD-019 remains open and IS-AUD-020 partially resolved. CLF-016 is `pending_validation`. Implementation `not_started`. Tests `not_executed`. No new acceptance scenario has been ratified.

## Sources

[Scheduler phases](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f9b2e79b140d8c665e0cb10056725ff249fa812f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1910-L1938) · [Independent execution key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f9b2e79b140d8c665e0cb10056725ff249fa812f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2142)

[IS-DEC-012](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) · [IS-DEC-014](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-019](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) · [IS-DEC-023](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) · [IS-DEC-024](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) · [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) · [IS-DEC-028](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) · [IS-DEC-031](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) · [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · [IS-DEC-041](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md)
- [Matrix §8.15](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#815-mixed-operation-creation-order)

Publication authorized only on CLF-016. No canonical release, merge, rebase or pull request authorized.
