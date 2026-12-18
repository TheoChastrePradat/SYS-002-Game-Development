# SYS-002.D.13.7 — CLF-016
## IS-DEC-023 — Initial value and unit increments for four combat sequences

- **Decision ID** `CLF-016-IS-DEC-023`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validatoin » to the [four-sequence proposal in matrix 0.17 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/5b77bc39a86769ca59e4fe73bed0aacc051f06da/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-numeric-rules-for-four-combat-sequences). The response is understood as approval of the first value, increment and allocation rules presented for those four sequences only.

## 2. Approved contract

For new combats using this pinned policy, each sequence independently assigns 1 first and advances by one per new durable assignment. The scope is one combat. Initial scheduling can consume values before GENESIS.

| Sequence | What consumes one value |
|---|---|
| `RootActionSequence` | Creation of a root action. Descendants reuse the root rank. |
| `OperationOrdinal` | Scheduling a new independent operation, including during preparation. |
| `ExecutionOrdinal` | Publication of one durable domain event, in journal order. |
| `ActionCommitRecord.CommitOrdinal` | One successful action commitment under IS-DEC-022. |

**Atomicity.** Commit all affected advances with their facts. Rejection, rollback or retry of a committed fact consumes no additional value for that fact. A separately recorded rejection event still takes its own event ordinal. A later cancellation never frees an assigned value. The surviving queue may have gaps.

Restore the actual boundary under [IS-DEC-018](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md). With an empty journal the first event allocation is 1 while `CurrentExecutionOrdinal` remains absent under [IS-DEC-021](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md). Preserve the initial zero of `PhaseStepOrdinal`. Never renumber an existing combat.

## 3. Exclusions

No new numbering rule applies to opaque identities, generations, local cycles, tick ordinals, command, transaction or RNG cursors. This decision does not choose a maximum, representation of exhaustion, failure disposition, encoding or migration. Earlier decisions remain in force.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
