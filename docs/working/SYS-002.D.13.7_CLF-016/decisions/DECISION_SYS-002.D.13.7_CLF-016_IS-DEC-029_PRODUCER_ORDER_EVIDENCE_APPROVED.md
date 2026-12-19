# CLF-016-IS-DEC-029 · Producer order evidence

- **Status** `approved` on 19 December 2026 for solution C only
- **Owner response** « Valisation » in direct reply to the request to approve conditional retention and exhaustive verification of the original admission group. Read as confirmation of solution C.
- **Scope** SYS-002.D.13.7 · CLF-016 · IS-AUD-020, partially resolved
- **Sources** [Reviewed proposal](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/a216ca3759507891863195a2d6b4c5ec82e984f0/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-producer-order-evidence) · [previous handoff](../PASSATION_SYS-002_2026-12-19_CLF016_SAME_EVENT_ORDER.md) · [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) · [IS-DEC-028](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md)

## Decision

1. Preserve the provenance of each nonempty group of immediate admissions from one triggering event. Bind the group to the combat, event and its ordinal, chain, required parent and root, pinned policy context and original source facts.
2. Identify the trigger definition, exact producer instance and output slot of every operation, including required target or component order. Relate the three pre-allocation positions to the committed `OperationId` and `CausalAdmissionOrdinal`. These allocated values confer no priority.
3. Use a single authority for each position under the pinned producer contract. Reconstruct it only if retained immutable original facts determine it uniquely.
4. Otherwise preserve the minimum exact pre-allocation evidence in the same atomic source commit. The order must already be known before allocation under IS-DEC-028. Persisting an arbitrary choice cannot resolve a tie.
5. On recovery verify the complete original ordered group, including resolved and invalidated operations. Check one-to-one membership, sources, policy, order and ranks before checking the pending projection. Reject a candidate with missing, duplicated, extra or substituted members. If verification fails, use the existing fallback. Never reassess eligibility from later state.

## Example and limits

Given original admissions Q, R, P and pending entries R, P, the recovery candidate must account for Q. Its absence alone proves neither execution nor invalidation. Existing verified records may suffice. No duplicate record, second queue, event or counter is required.

This approval leaves physical fields, retention duration, producer priorities, phase progress and changes to fallback open. Earlier decisions, strict GENESIS and FIFO stand. No global contract, implementation, migration or test approval follows.
