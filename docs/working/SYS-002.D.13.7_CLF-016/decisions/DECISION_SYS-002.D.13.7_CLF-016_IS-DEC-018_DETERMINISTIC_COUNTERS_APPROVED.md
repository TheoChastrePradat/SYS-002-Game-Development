# SYS-002.D.13.7 — CLF-016
## IS-DEC-018 — Deterministic sequence counters

- **Decision ID** `CLF-016-IS-DEC-018`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validation » to the common logical structure and conservation and restoration rules in [matrix 0.12 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/bff82f8aceaa76d324357c4b1d2a6ed523534a87/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-deterministic-sequence-counters). This decision specifies how to apply the preservation requirement in [CP-AUD-005](../specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md).

## 2. Logical key and value

The logical key is `(CombatId, Namespace, AllocationScope)`. `NextValue` is its value at the durable boundary.

| Logical element | Approved meaning |
|---|---|
| `CombatId` | Inherited from the enclosing record. A repeated ID must agree. |
| `Namespace` | Identifies the allocated sequence, for example operation IDs or operation ordinals. Keep distinct sequences separate even if their numbers coincide. |
| `AllocationScope` | Exact scope declared by the pinned allocator, such as the entire combat or a producer and channel. No implicit default. |
| `NextValue` | Exact next allocation at this boundary, distinct from an existing assignment or the last published event. |

## 3. Preservation and recovery

Require exactly one authoritative next value per active key. When reproducible, derive it only from complete verified evidence and pinned rules. Otherwise preserve it once in `DeterministicSequenceCounters`. A missing required entry, duplicate key, wrong scope or inconsistent value invalidates the path. Do not repair a counter from queue length or surviving IDs.

At GENESIS compare with `InitialSchedulerState.DeterministicSequenceCounters` after initial scheduling. At a later checkpoint use `SchedulerSnapshot.DeterministicSequenceCounters` at the same durable boundary as the operation states. A zero phase step count or empty event prefix does not reset previously allocated sequences.

Recovery must preserve the next allocation even when earlier assignments have left the queues. Neither the number of pending entries nor their largest surviving identifier establishes that value. Keep assigned ranks, active generations and journal, RNG, command and commit cursors distinct.

## 4. Explicit exclusions

The owner has not selected the namespace inventory, actual scopes, initial values, increment rules, exhaustion behavior, allocation algorithms or the interpretation of `CurrentExecutionOrdinal`. No physical representation or new cursor is authorized.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No change to earlier decisions, the canonical GDD v1.3.0 or the approval status of the complete InputSet, MOD-FB-005 and CLF-016. Implementation and tests remain outside this decision.
