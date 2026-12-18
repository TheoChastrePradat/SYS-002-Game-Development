# SYS-002.D.13.7 — CLF-016
## IS-DEC-019 — First eight combat-scoped sequences

- **Decision ID** `CLF-016-IS-DEC-019`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the first eight sequences, their per-combat scope and their common allocation rules in [matrix 0.13 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/c96b79ec6db6ba790f4d3403a07a04047b6456d6/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-namespace-inventory-and-allocation-scopes).

## 2. Approved allocation purposes

Each sequence is scoped to one `CombatId`. Distinguish the eight logical purposes even when their values happen to coincide.

| Namespace | Allocation boundary within one combat |
|---|---|
| `ActionId` | One identity for each newly created action, including a child. |
| `RootActionSequence` | One rank for each new root. Descendants reuse the root rank. |
| `OperationId` | One identity per newly scheduled operation. A second reference to the same body allocates nothing. |
| `OperationOrdinal` | One ordering assignment at scheduling for each independent operation. No renumbering when earlier work disappears. |
| `EventId` | One identity per published event. |
| `ExecutionOrdinal` | Strict publication order in the existing combat journal. Reuse its authority. A separate next value is needed only if the verified journal and rules cannot determine it. |
| `EffectInstanceId` | One identity per new effect instance. Refresh of the same instance preserves its ID even if its generation changes. |
| `DamageComponentId` | One identity per new damage component, including distinct components of a single impact. |

## 3. Common rules

Allocate deterministically in creation or publication order. Commit the allocation atomically with the associated durable state. Restoring an existing object, retrying an already committed transition or removing obsolete work consumes no new value. Never reassign a committed identity. Refreshing an existing effect preserves its identity even when its generation changes.

Apply [IS-DEC-018](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md). Store an exact next value only when complete verified evidence and pinned rules cannot reproduce it. Eight logical sequences do not require eight stored counters. Preserve the journal as the authority for publication order.

## 4. Explicit exclusions

The inventory is partial. Additional identities, producer-local cycles, `CurrentExecutionOrdinal` semantics, starting values, strides, simultaneous emission tie-breaks, exhaustion handling and physical encoding remain open. No contiguous numbering, numeric ID format or new journal cursor is mandated.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. Prior decisions stand. No global approval of InputSet, MOD-FB-005, CLF-016, implementation or tests. The canonical GDD v1.3.0 remains unchanged.
