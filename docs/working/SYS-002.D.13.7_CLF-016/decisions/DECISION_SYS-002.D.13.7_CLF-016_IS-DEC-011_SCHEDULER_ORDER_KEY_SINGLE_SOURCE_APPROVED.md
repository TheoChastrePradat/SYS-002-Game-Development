# SYS-002.D.13.7 — CLF-016
## IS-DEC-011 — One source per Scheduler ordering component

- **Decision ID** `CLF-016-IS-DEC-011`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval and provenance

The owner was asked to approve the single-source principle for each component of the ordering key, leaving storage details and special cases for later review. The exact reply was « Oui je valide. »

The reviewed text is preserved in [matrix 0.4 §7.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d3b291cfac78b11c4d6f7d2cabae7b5ec99b3bd6/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#74-evidence-for-the-ordering-key) and [InputSet proposal 0.11 §7.2.3](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d3b291cfac78b11c4d6f7d2cabae7b5ec99b3bd6/docs/working/SYS-002.D.13.7_CLF-016/specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#723-proposed-evidence-for-canonical-order). This approval is separate from the earlier approval of the GENESIS cursor.

## 2. Approved rule

For each category of independent operation, the versioned ordering contract declares exactly one source for each component of the existing `ScheduledOperationOrderKey` in [D.13.3 §8](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md). The source must allow verification independently of the order being checked.

1. Derive a component when the verified immutable inputs and pinned rules determine one unique value.
2. When they cannot reproduce an assignment made during construction or scheduling, retain that assignment once with its logical owner and resolve it by scoped identity.
3. Apply the declared source consistently. A failed derivation cannot switch to a different source during restoration. Missing, ambiguous or contradictory evidence fails validation of the affected restoration path.

Queue position, agreement between two copies of a sequence and a matching cursor cannot prove their own correctness. A next-value counter alone cannot recover prior assignments. A projection may repeat a value for comparison without becoming a second authority.

## 3. Interaction with prior decisions

- [IS-DEC-009](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) retains complete initial operation bodies in `InitialScheduledOperations` and disjoint ordered references in the ordinary and causal queues.
- [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) retains the three phase states and strict pre-execution GENESIS. Check `NextOperationId` against independently verified order, eligibility, phase and time. Immediate reactions at later boundaries keep their causal semantics.
- [R05](../specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) remains unchanged. Discarding an invalid checkpoint does not by itself establish abandonment. Earlier verified checkpoints and complete, verifiable replay remain subject to the existing recovery conditions.

## 4. Explicit non-decisions

This approval selects no concrete field, owner mapping, identifier scope, allocation algorithm, numeric priority, comparison rule for absent actors or roots, or physical representation. The examples and candidate bindings in the reviewed matrix remain illustrative.

Combat time origin evidence, references, generations, deterministic counters, later cursor numbering and causal admission evidence remain under review. No lifecycle, command, RNG, integrity, mode or migration policy changes. The full InputSet, MOD-FB-005, CLF-016 as a whole, implementation and tests remain outside this decision.

## 5. Disposition

[IS-AUD-020 §4.20](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) is partially resolved. Continue with the concrete bindings in the [field matrix](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) and [proposal §7.2.3](../specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md). IS-AUD-019 remains open. The canonical GDD v1.3.0 remains unchanged.
