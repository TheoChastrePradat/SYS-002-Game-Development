# SYS-002.D.13.7 — CLF-016
## IS-DEC-013 — Comparison of present and inapplicable ranks

- **Decision ID** `CLF-016-IS-DEC-013`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Oui, je valide. » to the [comparison proposed in matrix 0.7 §7.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d0e258146019b9d6c1b35e0adc486fa34ba758ee/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-placement-of-absent-ranks). The question explicitly reserved role selection per operation category.

## 2. Approved comparison

Apply the following rule independently to `RootActionSequence` and `ActorSortKey` in their existing positions in the independent Scheduler key. Validate all required evidence first. Compare a dimension only when the preceding components tie.

| Evidence | Rule |
|---|---|
| Both ranks present | Compare normally. Continue on equality. |
| Exactly one rank legitimately inapplicable | The present rank precedes the inapplicable one. |
| Both legitimately inapplicable | Tie on this dimension and continue. |
| A required rank cannot be established | Fail validation of this restoration path, even if an earlier component would determine the order. |

Only a declared rule can establish inapplicability. Never invent zero, an actor or a root. A missing reference cannot establish absence. The rule does not reorder earlier priorities, change causal admission order or imply automatic abandonment of the combat.

## 3. Boundaries

Preserve [IS-DEC-011](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) and [IS-DEC-012](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) on authority and logical sources. IS-DEC-009 and IS-DEC-010 remain unchanged.

This approval selects no actor or root for any category. Numeric priorities, physical encoding, time origin evidence, references, generations, counters and later cursor progress remain open. [IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
