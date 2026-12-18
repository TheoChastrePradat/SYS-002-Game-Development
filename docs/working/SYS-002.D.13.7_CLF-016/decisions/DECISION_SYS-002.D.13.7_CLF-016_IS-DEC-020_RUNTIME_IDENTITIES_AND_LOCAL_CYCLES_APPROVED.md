# SYS-002.D.13.7 — CLF-016
## IS-DEC-020 — Six combat identities and two local sequences

- **Decision ID** `CLF-016-IS-DEC-020`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the six combat-scoped identities and two producer-local sequences in [matrix 0.14 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/7336cb9947941042943e96351b8ca39acff50cbe/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-additional-identities-and-local-cycles).

## 2. Approved scope and boundaries

| Identity | Approved scope and boundary |
|---|---|
| `ActorId` | One per combat actor, including each deployed Pal. Preserve the construction identity across restoration. The owner and the actor remain distinct. |
| `ImpactId` | One per distinct impact within the combat. Two independent projectiles from one action have distinct impact identities. Components of the same impact reference that impact. |
| `ShieldInstanceId` | One per new shield instance. Absorbing damage changes capacity without changing identity. |
| `ModifierInstanceId` | One per modifier instance. Rebuilding a derived statistic does not create another modifier. |
| `SnapshotId` | One per new immutable offensive snapshot within the combat. Multiple references to it retain its ID. Configuration snapshots remain separate. |
| `CurrentReactionChainId` | The cursor points to a combat-scoped chain identity. Allocate once when a new chain begins. Additional reactions in that chain and restoration reuse it. No initial chain at GENESIS. |
| `AttackCycleId` | Scope by combat and `PalActorId`. Allocate once per new attack cycle. Replacing a deadline within that cycle changes its scheduling generation without starting another cycle. |
| Committed tick ordinal | Scope by combat, `EffectInstanceId` and tick channel. Advance on committed ticks only. A scheduling change alone does not count as a tick. Preserve the absence of a prior tick. |

Apply the common rules in [IS-DEC-019](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) within the specified scopes. A restore, a retry of an already committed transition or a derived-stat recalculation cannot allocate fresh identities for existing objects. A change to a Pal deadline within a cycle preserves cycle identity and progress under the applicable schedule policy. It never advances another Pal’s cycle.

Keep [IS-DEC-017](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) for generations and [IS-DEC-018](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) for counter recovery. Only a next value that cannot be uniquely reproduced needs storage. The chain cursor references the active chain and adds no second identity.

## 3. Exclusions

This decision does not fix starting values, increment sizes, exhaustion, tie-breaks, `CurrentExecutionOrdinal` semantics, tick restart policy, chain admission order, intra-AoE visibility or physical encoding. Other producers still require review.

[IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No change to prior decisions, canonical GDD v1.3.0 or the approval status of InputSet, MOD-FB-005 and CLF-016 as a whole. No implementation or tests authorized.
