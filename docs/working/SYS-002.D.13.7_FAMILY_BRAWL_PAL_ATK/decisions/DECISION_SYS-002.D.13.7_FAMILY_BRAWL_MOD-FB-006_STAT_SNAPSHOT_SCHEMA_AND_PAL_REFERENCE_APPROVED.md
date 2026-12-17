# Decision record — MOD-FB-006
## Generic StatSnapshot schema and dedicated Pal owner-stat reference

**Decision ID:** MOD-FB-006  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Character Stats Engine / Family Brawl Pal damage  
**Owner approval:** 17 December 2026  
**Decision type:** immutable stat-result schema and snapshot-reference contract  
**Related architecture decision:** MOD-FB-005  
**Implementation:** not_started  
**Tests:** not_executed

---

## 1. Approved decision

The owner approves the concrete schema proposal in FB-PAL-ATK-TECH-001 v0.3.0 with the clarifications in this decision:

1. The existing Character Stats Engine Stat Snapshot component shall expose a generic immutable result object named StatSnapshot.
2. The generic result identity is StatSnapshotId.
3. A Pal action's OffensiveSnapshot shall expose a dedicated OwnerStatSnapshotId reference whenever that action's approved damage formula consumes the owner's effective final_attack.
4. OwnerStatSnapshotId references the StatSnapshotId of the exact immutable owner-stat result. It stores a reference, not a duplicate copy of the owner's ATK value.
5. A generic dependency-reference collection is not adopted for this scope. The dedicated field is the approved minimal contract.

This decision approves the field names, semantic roles, required/conditional presence and relationship between the two snapshot types. It does not approve concrete programming-language types, serialization encoding, storage technology or implementation.

## 2. Approved generic StatSnapshot schema

The Character Stats Engine StatSnapshot shall contain the following semantic fields:

| Field | Normative meaning |
|---|---|
| StatSnapshotId | Stable, unambiguous identity of this immutable resolved-stat result within its retention domain |
| CombatId | Combat/runtime scope in which the result was resolved |
| StatSubjectActorId | Actor whose statistics are resolved; the Pal owner for the owner-ATK dependency |
| ActionSourceActorId | Actual actor originating the action; the Pal for the owner-ATK dependency |
| ActionOwnerActorId | Logical owner of the action source; the Pal owner for the owner-ATK dependency |
| ActionKind | Exact existing canonical action kind associated with the resolution |
| ResolutionPurpose | Existing approved resolution purpose; PAL_OWNER_ATTACK_REFERENCE for the owner-ATK dependency |
| CapturedAtUs | Timestamp, in microseconds, at which this immutable stat result was materialized |
| SubjectStatRevision | Revision of the source-stat state belonging to StatSubjectActorId |
| EligibleModifierSetRevision | Revision identifying the modifier contribution set eligible under the complete resolution context |
| ConfigurationVersion | Applicable combat configuration version used for the resolution |
| ResolvedStatistics | Immutable mapping of canonical statistic identifiers to their resolved effective values |
| SnapshotHash | Reproducibility/integrity digest over the canonicalized result and provenance, excluding the hash field itself |

For a Pal owner-ATK dependency, ResolvedStatistics must contain the resolved final_attack value.

StatSnapshot is generic. It is not a Pal-specific data type, a Pal runtime-profile field or a second statistics authority. It is the immutable result produced by the existing Character Stats / Modifier Engine for a fully specified resolution context.

The schema field names and semantic meanings above are normative. Concrete value types, identifier encoding, serialization format, canonical ordering and hash algorithm remain technical implementation details to be specified.

## 3. Approved Pal OffensiveSnapshot binding

The Pal OffensiveSnapshot shall contain the dedicated field:

**OwnerStatSnapshotId**

Presence contract:

- Required when the Pal action's approved damage formula consumes the owner's effective final_attack.
- Absent when the Pal action's approved damage formula does not consume the owner's effective final_attack.
- The value shall identify the exact StatSnapshot.StatSnapshotId used for that action.
- The field shall not contain a mutable OwnerActorId lookup, a copied ATK scalar or the Pal source actor's own stat revision.

The OwnerStatSnapshotId field is an immutable dependency reference. The Pal OffensiveSnapshot continues to own the Pal action identity, Pal source identity, Pal offensive values, Pal coefficients and the Pal source actor's own revision provenance.

The existing ActorStatRevision / EffectiveStatRevision and ModifierSetRevision values on the Pal action/source snapshot continue to describe the Pal source actor's own effective state. They must not be overloaded to describe the owner. The owner's revisions are recorded by the referenced StatSnapshot through SubjectStatRevision and EligibleModifierSetRevision.

## 4. Required owner-stat context

For the owner-stat result referenced by a Pal action, the approved StatResolutionContext remains:

| Context field | Required value |
|---|---|
| StatSubjectActorId | Pal OwnerActorId |
| ActionSourceActorId | Actual Pal ActorId |
| ActionOwnerActorId | Pal OwnerActorId |
| ActionKind | Exact canonical action kind being engaged |
| ResolutionPurpose | PAL_OWNER_ATTACK_REFERENCE |

The Pal remains the actual action source. The owner remains the subject of the referenced statistic and the logical action owner. These identities must not be collapsed.

No new ActionKind, ResolutionPurpose, actor kind, statistic or modifier group is introduced by this decision.

## 5. Capture, consumption and immutability

The existing D.13.5/D.13.6 action sequence remains authoritative:

1. Commit the Pal action atomically.
2. Install applicable action-activation effects.
3. Resolve the owner's effective final_attack under the exact context in §4.
4. Materialize or safely reuse the immutable StatSnapshot result.
5. Capture the Pal action's own immutable OffensiveSnapshot, binding OwnerStatSnapshotId.
6. Schedule impacts.

The reference must be bound before impact scheduling.

Every impact of one Pal action consumes the same OwnerStatSnapshotId. A child Pal action captures its own Pal OffensiveSnapshot and its own owner-stat dependency at the child's engagement. A child does not inherit the parent's reference merely because it is causally related.

A later owner-stat or modifier change may produce a different StatSnapshot for future Pal actions. It must never mutate or replace a StatSnapshot already referenced by an existing Pal OffensiveSnapshot.

The Damage Calculator must not resolve mutable live owner state at impact and must not silently fall back to a live owner lookup if the referenced result is unavailable.

## 6. Cache and provenance compatibility

MOD-FB-003 and MOD-FB-005 remain authoritative for contextual cache isolation and forward-looking invalidation.

The semantic identity must distinguish all five StatResolutionContext dimensions, the combat/runtime scope, the resolved statistic set, SubjectStatRevision, EligibleModifierSetRevision and ConfigurationVersion, plus any action-activation input capable of changing the eligible result.

A cached immutable StatSnapshot may be reused only when the complete contextual identity and all relevant source revisions/inputs are equivalent. If equivalence cannot be proven, a new result must be materialized.

The exact serialized cache key, revision ownership/increment rules, action-specific activation-effect revision mapping and hash algorithm are not approved by this decision and remain in FB-PAL-ATK-TECH-001.

## 7. Relationship to MOD-FB-005 and precedence

This decision is the explicit schema approval anticipated by MOD-FB-005.

It supersedes only the unresolved schema questions in MOD-FB-005 §4 and the corresponding pending-schema status in §8, specifically:
- the generic immutable result type and identity (StatSnapshot / StatSnapshotId);
- the approved semantic field set for StatSnapshot;
- the dedicated OwnerStatSnapshotId field on Pal OffensiveSnapshot;
- the conditional presence rule for that field.

MOD-FB-005 remains authoritative for the immutable dependency architecture, engagement/impact timing, prohibition on mutable impact-time owner lookup, contextual cache isolation and forward-looking invalidation.

MOD-FB-003 remains authoritative for StatResolutionContext and contextual modifier eligibility. MOD-FB-004 remains authoritative for Family Brawl ATK eligibility in PAL_OWNER_ATTACK_REFERENCE. D.7, D.13.5 and D.13.6 remain authoritative for the Character Stats Engine, action snapshot lifecycle and Pal source/owner model.

Where MOD-FB-005 says that the field name or concrete semantic schema is not approved, this decision takes precedence. All other non-conflicting provisions remain unchanged.

## 8. Explicitly not approved

The following remain outside this schema approval:

1. Concrete language-level types, nullability representation and serialization encoding for each field.
2. Whether StatSnapshotId is generated, content-addressed or otherwise encoded; only stable, unambiguous identity is required.
3. Exact ownership and increment semantics for SubjectStatRevision and EligibleModifierSetRevision.
4. Exact ConfigurationVersion mapping to the existing configuration snapshot/version model.
5. Canonical serialization ordering and exact SnapshotHash algorithm/composition.
6. Exact cache-key serialization and the complete mapping of action-activation effects into cache identity.
7. Post-combat retention, garbage collection and historical trace retention policy.
8. Transaction/failure behavior when a stat result cannot be resolved or its reference is unavailable.
9. The list of Pal skill definitions, if any, whose approved formulas consume owner final_attack.
10. Any implementation, runtime migration, database/storage design or executed test.

These items must be resolved before implementation. This decision does not authorize implementation by itself.

## 9. Canonical integration boundary

This decision is approved in the working Family Brawl work package. The canonical GDD v1.3.0 on main remains unchanged until the cross-document amendment has been prepared, audited and separately approved for integration.

The canonical integration must reconcile at least:
- D.7 — the generic Character Stats Engine StatSnapshot result contract;
- D.13.5 — the generic OffensiveSnapshot schema and reproducibility contract;
- D.13.6 — Pal action snapshots, source/owner identity and owner-stat dependency consumption;
- MOD-FB-003 — contextual stat resolution;
- MOD-FB-004 — owner-ATK eligibility;
- MOD-FB-005 — immutable dependency architecture.

## 10. Traceability and status

- MOD-FB-003 — Contextual stat resolution.
- MOD-FB-004 — Pal owner-ATK debuff inheritance.
- MOD-FB-005 — Immutable owner-stat snapshot dependency architecture.
- FB-PAL-ATK-TECH-001 — technical specification.
- SYS-002.D.7 — Character Stats Engine and owner final_attack dependency.
- SYS-002.D.13.5 — immutable offensive snapshots.
- SYS-002.D.13.6 — Pal action snapshots and lifecycle.

Status:
- Generic StatSnapshot semantic schema: approved.
- StatSnapshotId identity field: approved.
- Dedicated Pal OwnerStatSnapshotId reference: approved.
- Conditional field-presence rule: approved.
- Exact language types and serialization: pending_technical_specification.
- Revision ownership/increment semantics: pending_technical_specification.
- Cache-key encoding, hash, retention and failure policy: pending_technical_specification.
- Canonical GDD v1.3.0: unchanged.
- Implementation: not_started.
- Tests: not_executed.
