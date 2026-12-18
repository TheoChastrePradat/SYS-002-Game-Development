# SYS-002.D.13.7 — CLF-016
## IS-DEC-016 — Ordinary and immediate operation references

- **Decision ID** `CLF-016-IS-DEC-016`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validation. » to the logical references and resolution rules in [matrix 0.10 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/941730eac3d7dfd432a1b330afb371122987968b/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-operation-references).

## 2. Logical references

Use one `OperationId` within the enclosing `CombatId`. Any repeated combat ID must match. A reference supplies no competing operation body, deadline, rank or generation.

| Reference | Required resolution |
|---|---|
| `PendingOperationRef` | Exactly one ordinary or deferred pending operation, including future work. |
| `PendingCausalOperationRef` | Exactly one admitted immediate reaction with a verifiable link to its active chain, causal parent and admission order. The chain must agree with `CurrentReactionChainId`. |

At GENESIS, resolve against `InputSet.InitialScheduledOperations` and verify the corresponding `StateSnapshot.OperationStates` projection. Preserve the explicit empty causal queue and absent chain under [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md).

At a later checkpoint, resolve against its own `StateSnapshot.OperationStates`. An operation created after GENESIS need not exist in the initial set. Preserve admitted reactions before the next independent operation.

Check both directions. Each reference resolves exactly once and every pending operation belongs exactly once to its correct queue. Reject unresolved, ambiguous, duplicate, cross-combat or overlapping references and unverifiable causal provenance. A producer link or cursor pointing to a member creates no additional membership. Apply the existing recovery procedure to invalid checkpoints.

## 3. Boundaries

Preserve [IS-DEC-009](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md), IS-DEC-011 through IS-DEC-015 and [CP-DEC-05](DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md). This approval does not prescribe encoding, storage, sibling ordering algorithms, generation scopes, deterministic counters or later cursor numbering.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
