# SYS-002.D.13.7 — CLF-016
## IS-DEC-010 — Scheduler phase states and strict GENESIS cursor

- **Decision ID** `CLF-016-IS-DEC-010`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval and provenance

The owner was asked to retain the three phase states and approve the initial GENESIS configuration in section 3 of the review. The exact reply was « Oui je valide. »

The [reviewed matrix, draft 0.2, §§8.1–8.2](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/1fdbf92fd2c1198f55b801c9987d5392cf2b85db/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#8-phase-and-cursor-reconciliation) records the proposal at the time of approval. This decision resolves the two points left open by [IS-DEC-009 §4](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) concerning the phase vocabulary and initial cursor. It preserves [CP-DEC-05](DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) and the accepted [CP-AUD-005 recommendation](../specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md).

## 2. Shared phase vocabulary

`PhaseResumeCursor.PhaseState` has exactly three logical states for the current logical timestamp and phase.

| State | Meaning |
|---|---|
| `NOT_STARTED` | The phase is selected and has not begun. |
| `IN_PROGRESS` | The phase has begun and remains unfinished. |
| `CLOSED` | The phase is complete and cannot be re-entered at this timestamp. |

The binary `OPEN` / `CLOSED` draft loses the distinction between the first two states. `OPEN` is excluded from this vocabulary. No automatic translation or migration of earlier data is approved. A zero step count or an empty queue alone cannot disambiguate a legacy value.

## 3. Strict pre-execution GENESIS

The initial Scheduler state in the immutable InputSet and its GENESIS projection in `CombatCheckpoint` must agree on the following values.

| Field | Approved requirement |
|---|---|
| `LogicalTimeUs` | Equal to this combat's logical time origin, `CombatClock.CombatTimeOriginUs`. No universal literal origin is assumed. |
| `CurrentPhase` | Phase 0, `EXPIRE_EFFECTS`. |
| `PhaseResumeCursor.PhaseState` | `NOT_STARTED`. |
| `PhaseResumeCursor.PhaseStepOrdinal` | `0` completed steps in this phase at this instant. |
| `PhaseResumeCursor.NextOperationId` | The first independent operation in canonical order already due and selectable for that instant and phase, if one exists. Otherwise absent. |
| `CurrentReactionChainId` | Absent. There is no initial reaction chain. |
| `InitialCausalQueue` → `CausalQueueSnapshot.PendingImmediateReactions` | Explicit `[]` on both sides. A missing collection does not satisfy this rule. |
| `InitialSchedulerState.PendingOperations` → `SchedulerSnapshot.PendingOperations` | All pending ordinary work in canonical order, including work due later. |

`NextOperationId` points into the ordinary queue. It neither removes its target nor adds another membership. When only later work is pending the pointer is absent and the queue is preserved. The sole authoritative bodies remain in `InitialScheduledOperations` under IS-DEC-009.

The empty chain and queue requirements apply only at GENESIS. At a later durable boundary, retain any admitted immediate reactions and the current chain under CP-INV-019 and CP-INV-020. Do not initialize a restored combat a second time.

## 4. Explicit exclusions

Only the phase vocabulary and the initial values above are approved. The following remain outside this decision.

- The source or encoding of the time origin, the five indirect order-key bindings, reference shapes, generation scopes and counter allocation.
- `POST_COMMIT` step numbering, subphase and reaction numbering, historical migration, the remaining state adapters and full checkpoint coherence.
- Command admission and cursors, lifecycle status including `PREPARING` / `RUNNING`, pre-admission failures, seed generation and the empty RNG prefix proof.
- Hash preimage and canonicalization, mode payloads, MOD-FB-005, the Pal owner-ATK bridge, storage and serialization.
- The complete InputSet, full CLF-016 ratification, implementation and tests.

## 5. Disposition

[IS-AUD-020 §4.20](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) stays open for the outstanding bindings. IS-AUD-019 remains open. See [InputSet §7.2.2](../specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) and [CombatCheckpoint §3.2](../specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). The canonical GDD v1.3.0 remains unchanged.
