# SYS-002.D.13.7 — CLF-016
## IS-DEC-015 — Immutable combat time origin and restored clock

- **Decision ID** `CLF-016-IS-DEC-015`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validation. » to the origin and restored current time rule in [matrix 0.9 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b84a3a2d0be2bdbc6ad04a7d7cd1d83e65fb53e0/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-source-of-the-combat-time-origin). The approval covers the clock binding alone.

## 2. Approved contract

| Boundary | Requirement |
|---|---|
| Preparation | Check `InputSet.InitialSchedulerState.LogicalTimeUs` against the construction clock’s `CombatTimeOriginUs` before sealing. This existing immutable field records the origin for the combat. |
| GENESIS | `SchedulerSnapshot.LogicalTimeUs` equals that origin under [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md). |
| Verified checkpoint | Recover `CombatTimeOriginUs` from the verified InputSet for the same combat and `CurrentTimeUs` from the selected checkpoint’s `SchedulerSnapshot.LogicalTimeUs`. The latter may equal the origin but cannot precede it. |
| Pending operations | Preserve each `ScheduledTimeUs` exactly. No rebasing, wall-clock catch-up or reset to a universal zero. |

Never infer the origin from the first deadline or a later checkpoint. Missing or contradictory evidence invalidates the affected recovery path. A checkpoint earlier than the origin is unusable. Apply the existing [R05 recovery procedure](../specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) to other paths. Time consistency alone cannot establish checkpoint validity.

## 3. Exclusions

This decision leaves operation reference shapes, causal admission evidence, generations, deterministic counters, `CurrentExecutionOrdinal`, later cursor numbering and physical encoding open. No change to IS-DEC-009 through IS-DEC-014 or to approved checkpoint decisions.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
