# SYS-002.D.13.7 — CLF-016
## IS-DEC-021 — CurrentExecutionOrdinal at a durable boundary

- **Decision ID** `CLF-016-IS-DEC-021`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the interpretation of `CurrentExecutionOrdinal` in [matrix 0.15 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/a8dbfa4c4ff0d5a5dc434b9b2fc33252f985de4f/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-interpretation-of-currentexecutionordinal).

## 2. Approved interpretation

At the restored durable boundary, `CombatClock.CurrentExecutionOrdinal` is the ordinal of the last committed domain event in the verified journal prefix. The authoritative position is `CaptureBoundary.JournalPosition`. No separate mutable clock counter is introduced.

| Durable boundary | Approved clock projection |
|---|---|
| GENESIS with `EMPTY` | Absent. No ordinal sentinel. |
| POST_COMMIT with `EMPTY` | Absent even if technical transactions have committed. |
| POST_COMMIT with `EVENT_PREFIX` | Equal to `LastEventExecutionOrdinal` after verification of the prefix and its last hash. |
| Further commit without a domain event | Preserve the previous journal position and clock projection. |
| Commit with several events | Use the final committed event in publication order. |

Reject a contradictory clock projection or unverifiable journal position for the affected recovery path. After replay, use the prefix reached at the restored boundary. A newer event outside that prefix cannot supply the clock value.

The value is logically absent for an empty journal. Never substitute zero or another sentinel. The current ordinal supplies no rule for allocating a future value. Preserve distinct transaction, phase, command and RNG positions under the [checkpoint contract](../specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) and [IS-DEC-019](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md).

## 3. Exclusions

This decision leaves `ActionCommitRecord.CommitOrdinal`, starting values, strides, exhaustion, tie-breaks and the physical representation of absence open. It neither requires consecutive event ordinals nor changes journal verification or recovery policy.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. Previous decisions stand. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
