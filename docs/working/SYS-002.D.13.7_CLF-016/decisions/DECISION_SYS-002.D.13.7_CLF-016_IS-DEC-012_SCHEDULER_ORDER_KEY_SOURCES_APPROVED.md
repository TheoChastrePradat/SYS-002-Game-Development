# SYS-002.D.13.7 — CLF-016
## IS-DEC-012 — Sources of the five indirect Scheduler ordering values

- **Decision ID** `CLF-016-IS-DEC-012`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Oui, je valide. » to the five logical source assignments presented separately from the remaining arbitrations. See the reviewed [matrix 0.6 §7.5](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f4d6d4c8af84913a4eb1a3b35f44182c9fac29/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#75-proposed-sources-for-the-five-indirect-values) and [proposal 0.13 §7.2.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f4d6d4c8af84913a4eb1a3b35f44182c9fac29/docs/working/SYS-002.D.13.7_CLF-016/specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#724-proposed-binding-of-the-five-indirect-values).

## 2. Approved assignments

| Component | Source within the combat |
|---|---|
| `PhasePriority` | Derive from the pinned ordering policy for the operation and its scheduling context. |
| `ActionPriority` | Derive from the pinned policy and applicable frozen action definition or category. |
| `RootActionSequence` | The root action identified by `(CombatId, RootActionId)`. Descendants refer to that root. |
| `ActorSortKey` | The designated actor identified by `(CombatId, ActorId)` at construction, using the frozen composition and logical identities. |
| `OperationOrdinal` | The operation identified by `(CombatId, OperationId)` at scheduling, before sorting. |

Apply [IS-DEC-011](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) to all five. For the last three, retain the assignment once with its logical owner only if immutable inputs and pinned rules cannot uniquely reproduce it. No substitution on failure. Neither queue position nor a future allocation counter establishes an existing assignment.

`ScheduledTimeUs` and the final tie-breaker `OperationId` stay on the operation. [IS-DEC-009](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) and [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) continue to govern operation bodies, disjoint references and strict GENESIS.

## 3. Explicit exclusions

The approval does not select numeric ranks, per-category actor roles, applicability of root lineage, comparisons involving absent roles, allocation algorithms, physical fields or serialization. Examples and proposed snapshot adapters remain under review. Time origin evidence, reference shapes, generations, deterministic counters, causal admission order and subsequent cursor progress remain open.

[IS-AUD-020 §4.20](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) stays partially resolved. No change to IS-AUD-019, recovery policy, lifecycle, commands, RNG, integrity, mode contracts, MOD-FB-005 or the canonical GDD v1.3.0. No global approval of InputSet or CLF-016, implementation or tests.
