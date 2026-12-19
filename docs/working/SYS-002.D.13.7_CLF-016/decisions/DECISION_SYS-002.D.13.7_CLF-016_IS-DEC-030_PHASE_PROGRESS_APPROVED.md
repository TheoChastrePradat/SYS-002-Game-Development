# CLF-016-IS-DEC-030 · Phase progress after GENESIS

- **Status** `approved` by the owner on 19 December 2026
- **Owner response** « Validation » in direct reply to the phase progression rule, with an increment per durable unit, continuity across subphases and reset for a new timestamp or phase.
- **Scope** SYS-002.D.13.7 · CLF-016 · IS-AUD-020, partially resolved
- **Sources** [Reviewed matrix §8.3](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/10616995ef077af02601cb4ed4db171b47924328/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#83-proposed-phase-progress-after-genesis) · [previous handoff](../PASSATION_SYS-002_2026-12-19_CLF016_PRODUCER_ORDER_EVIDENCE.md) · [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) · [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) · [IS-DEC-029](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md)

## Decision

Count completed logical units of phase work within one combat, logical timestamp and phase. A count of emitted events or admitted outputs would depend on the contents of an operation. A count of storage writes would depend on the persistence adapter.

- Begin at zero for each new timestamp and phase pair. Keep the same count across subphases 1A, 1B and 1C and local reaction chains. Preserve the final value at `CLOSED`. Never reset on restore, retry or a subphase change.
- Increment once, atomically, on first durable completion of a distinct unit of phase work. A separately committed `ActionCommit` in the phase or a `SchedulerOperation` counts once. An AoE counts once across all targets. An operation with its own durable `SKIPPED`, `CANCELLED` or `STALE` outcome also counts once. Changes to other entries inside that unit add no steps.
- Admission, emitted events, sub-impacts and nested effects add no separate steps. Each later, separately committed immediate reaction operation advances the same phase count once. Preserve FIFO, the chain, the pending projection and the independent continuation at that boundary.
- Pure entry, subphase transitions, closure, checkpoint capture and acknowledgement retries add zero. An empty phase may close at zero. Preserve explicit phase state and sufficient evidence of the exact subphase and continuation. A count alone cannot distinguish entry from closure or locate the next action.
- A failed uncommitted attempt leaves the previous durable position intact. A verified retry reuses its outcome. Reject an inconsistent recovery candidate under the existing checks. Never infer the count from queue length, event ordinals or admission ranks.

**Example.** Starting at zero, an AoE admits Q and R and commits at 1. Q commits at 2. A lost acknowledgement and retry of Q leave 2, with R next. R commits at 3. Pure closure retains 3. A newly selected phase starts at 0. No new checkpoint or transaction is required between these logical states.

**Limits.** This decision does not introduce new transaction boundaries. Concrete readiness and selection units, subphase encoding, other producer mappings, terminal finalization, capacity, migration and intra-AoE visibility remain separate. No approved GENESIS value, gameplay priority or eligibility rule changes.

Earlier approved decisions retain their scopes. Implementation `not_started`, tests `not_executed`, full CLF-016 `pending_validation`.
