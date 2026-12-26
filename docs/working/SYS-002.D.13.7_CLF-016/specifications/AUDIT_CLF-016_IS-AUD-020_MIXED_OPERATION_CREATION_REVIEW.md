# CLF-016 · IS-AUD-020 · Mixed operation creation review

- 26 December 2026 · Reviewed checkpoint `f9b2e79b140d8c665e0cb10056725ff249fa812f`
- Historical review · IS-DEC-042 A–G approved by the owner on 26 December 2026. See [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md).
- The original proposal below is retained for provenance. CLF-016 remains `pending_validation`.

## Finding

IS-DEC-035 requires proof of the complete order before allocation on shared sequences. IS-DEC-041 fixes the relative order of standard activation checks created by one scheduling event. Neither supplies their position among other new operations. The independent Scheduler key already needs the assigned ordinal and identity. Using the full key to generate those values would be circular. Even when phase alone determines execution, it does not establish historical allocation order.

For example, suppose one event creates a separate cooldown check, a standard activation check and a non-class impact at one deadline, with next ordinal 41. Assigning them 41, 42, 43 respectively or 42, 41, 43 respectively gives the same phase order at execution and the same next ordinal 44. The operation records differ. Both arrangements illustrate the missing choice. Neither is sufficient evidence under IS-DEC-035. No admission or timing is inferred from this example.

## Independent operations

| Kind | Execution context in the reviewed case | Evidence needed before ordering |
|---|---|---|
| `EFFECT_EXPIRATION` | 0 | Expiring occurrence and recipient |
| `COOLDOWN_READY_CHECK` | 1A | Actual separate check, holder and slot |
| `RESOURCE_REGEN_TICK` | 1A | Holder, resource slot and due occurrence |
| `ACTION_ACTIVATION_CHECK` | 1B | Original producer, candidate executor and IS-DEC-041 order within scope |
| `ACTION_IMPACT` | 2 for class impacts, 3 for other covered impacts | Originating action, executor, root and impact occurrence |
| `EFFECT_TICK` | 3 for periodic combat effects | Source, effect and tick occurrence |
| `COMBAT_LIFECYCLE_CHECK` | 5 for finalization | Individual subject or explicit global scope and applicable policy |

Use the pinned context for each actual operation. A derived readiness check, a second reference, a verified retry and an existing schedule create no new body. Do not infer an operation from each phase or impose a generic phase on special mechanics.

## Shared identity boundary

IS-DEC-019 assigns one OperationId per new Scheduler operation. IS-DEC-023 assigns one OperationOrdinal per new independent operation. An admitted immediate causal operation consumes a shared OperationId and its chain-local CausalAdmissionOrdinal under IS-DEC-027/028. It consumes no independent OperationOrdinal. Preserve triggering event order, sibling comparator, FIFO and chain closure. Neither independent phase order nor causal execution priority determines mixed identity allocation. The four-sequence numeric and capacity rules of IS-DEC-023/024 do not prescribe an OperationId encoding or range.

## IS-DEC-042 proposed provisions

The following is the original Mush design proposal, subsequently approved as recorded in [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md). No implementation or tests have been performed.

1. **A — Scope.** Cover new independent operations of the seven reviewed kinds from one scheduling event, including preparation where applicable. Keep distinct event history, prior assignments and pinned special contracts.
2. **B — Existing constraints.** Establish complete membership and all required precedence constraints before allocation. Preserve original producer order, including the IS-DEC-041 activation subsequence. Require a unique pinned order within each kind where needed.
3. **C — Merge.** Among independent occurrences whose required predecessors are already placed, choose the earliest logical deadline, then the earliest applicable phase and subphase. Repeat on the remaining occurrences. This is a logical ordering step before any assignment.
4. **D — Remaining cross-kind ties.** For equal deadlines and phase contexts, use cooldown check before resource regeneration in 1A and action impact before periodic effect tick in 3, only where existing constraints leave a choice. These proposed conventions affect creation only. Any other unresolved collision requires specific arbitration.
5. **E — Shared identity.** For one event emitting both kinds of work with no pre-existing mixed precedence, assign independent identities in the established order, then immediate causal identities in approved admission order, within the original atomic boundary. Preserve any already mandated mixed order. If it only partially resolves the interleaving, require a unique pinned completion before allocation. Do not compare causal operations with the independent key.
6. **F — Safety.** Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by traversal, new identifiers, future outcomes or RNG. Preserve the existing failure contracts.
7. **G — Recovery.** Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation. No renumbering, recreation or repeated consumption. Preserve the existing execution key, FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field.

## Documentary checks

For the three-operation example the proposed result is cooldown 41, activation 42 and impact 43 under any traversal. If two immediate reactions are also admitted by that event with no prior mixed precedence, five identities are required, three independent ordinals and two chain-local admissions. Pending reactions still run before the next independent operation. If only two independent ordinals remain available, the transaction cannot publish a partial result. A verified retry consumes nothing further. These cases are reasoning checks only. Implementation remains `not_started` and tests `not_executed`.

## References

[Scheduler phases](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f9b2e79b140d8c665e0cb10056725ff249fa812f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1910-L1938) · [Independent execution key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f9b2e79b140d8c665e0cb10056725ff249fa812f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2142)

[IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) · [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) · [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) · [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) · [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) · [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) · [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) · [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · [IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md)
