# SYS-002.D.13.7 — CLF-016
## IS-DEC-014 — Actor and root roles for independent operations

- **Decision ID** `CLF-016-IS-DEC-014`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validation. » to the seven actor and root mappings in [matrix 0.8 §7.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/be453615dbb1f062935e87c79a118f6bfdecd468/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-roles-by-operation-kind). This decision covers the roles used to resolve `ActorSortKey` and `RootActionSequence` for independent operations.

## 2. Approved mappings

| Kind | Actor for ordering | Root for ordering |
|---|---|---|
| `EFFECT_EXPIRATION` | Recipient of the expiring effect or shield | Follow the originating action for action-derived effects. None for an explicitly autonomous effect. |
| `COOLDOWN_READY_CHECK` | Holder of the cooldown slot | None for the autonomous readiness check. |
| `RESOURCE_REGEN_TICK` | Holder of the resource slot | None for autonomous regeneration. |
| `ACTION_ACTIVATION_CHECK` | Candidate executor, including the Pal itself | None before creation of the action. |
| `ACTION_IMPACT` | Executor of the originating action | Its actual root, shared by descendants. |
| `EFFECT_TICK` | Source actor of the periodic effect | Follow its originating action when action-derived. None for an explicitly autonomous effect. |
| `COMBAT_LIFECYCLE_CHECK` | Subject for an individual check, none for a global check | None for an autonomous system check. |

Resolve the roles within the same combat. A Pal remains the executor of its own action. For an effect applied by a Pal to another actor, the tick uses the Pal and expiry uses the recipient. Both retain the originating root when action-derived, even after the action completes.

Apply [IS-DEC-011](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) and [IS-DEC-012](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) to the rank sources and [IS-DEC-013](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) to their comparison. Missing required evidence cannot establish autonomy or legitimate absence. Variants outside the listed cases require their own mapping.

## 3. Explicit exclusions

The table determines ordering roles only. It does not change action ownership, targeting, eligibility, Pal statistics, effect lifetime, phase priorities, causal closure or strict GENESIS. No time-origin binding, reference representation, generation scope, counter scheme or physical adapter is selected.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
