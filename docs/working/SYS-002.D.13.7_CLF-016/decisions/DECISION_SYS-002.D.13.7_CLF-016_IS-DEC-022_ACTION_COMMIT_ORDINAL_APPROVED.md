# SYS-002.D.13.7 — CLF-016
## IS-DEC-022 — ActionCommitRecord.CommitOrdinal

- **Decision ID** `CLF-016-IS-DEC-022`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the definition, combat scope and allocation rules for `CommitOrdinal` in [matrix 0.16 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/58c44113ce3f2668552910f819697f31d8417e58/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-action-commit-ordinal).

## 2. Approved contract

`ActionCommitRecord.CommitOrdinal` is the strictly increasing rank of successful action commitments within one `CombatId`. It orders commitments across actors, including those at the same logical time. See [D.13.2 §§15–16](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) and [Recoverable Execution §5.1](../specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md).

- Assign one ordinal when an action successfully transitions from `REQUESTED` to `COMMITTED`. Persist it atomically with the record. A child receives one only if it has its own action commitment.
- Preserve the original value on replay or retry of that commitment. Rejection, rollback before commit, an unrelated transaction or subsequent cancellation creates no new commitment. Cancellation does not erase the existing record.
- Use the Scheduler’s validated order for equal timestamps. A single commitment publishing several events still receives one action ordinal. `CommitId` identifies the record, `CommitSequence` orders durable transactions and `ExecutionOrdinal` orders domain events.
- Apply IS-DEC-018 to the next value. Require one verifiable ordering per combat, without assuming gapless numbering or creating a second authority. A missing required ordinal or two distinct commitments claiming the same rank fail verification.

A transaction without a successful action commitment cannot advance this sequence. The event clock continues to follow the verified journal prefix under [IS-DEC-021](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md). A retry after lost acknowledgement returns the prior commitment, including its original ordinal.

## 3. Explicit exclusions

The examples do not prescribe a first value, increment, gap policy, representation, capacity or overflow handling. The persistence adapter for commitment history and its relationship to resource commit references remain open. No new relationship between `CommitId` and a resource record ID is approved.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. Earlier decisions stand. The canonical GDD v1.3.0 remains unchanged. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests.
