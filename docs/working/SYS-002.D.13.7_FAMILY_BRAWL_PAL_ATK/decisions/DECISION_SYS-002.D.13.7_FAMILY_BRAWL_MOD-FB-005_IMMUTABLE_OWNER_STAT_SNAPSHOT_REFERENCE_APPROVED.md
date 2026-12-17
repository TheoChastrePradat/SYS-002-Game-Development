# Decision record — MOD-FB-005
## Immutable owner-stat snapshot dependency for Pal offensive snapshots

**Decision ID:** MOD-FB-005  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl / Pal damage architecture  
**Owner approval:** 17 December 2026  
**Decision type:** architecture and immutable dependency-binding contract  
**Implementation:** not_started  
**Tests:** not_executed

---

## 1. Approved decision

For every Pal offensive action whose damage calculation consumes the owner's effective **final_attack**, the Pal action's immutable **OffensiveSnapshot** shall retain a reference to the exact immutable owner-stat snapshot/result from which that final_attack was resolved.

The approved architecture is **Option B — reference an immutable owner-stat snapshot/result**.

The Character Stats Engine and Modifier Engine remain authoritative for resolving the owner's effective statistic. The Pal does not maintain an independent, persistent copy of owner ATK. The reference is an action-scoped historical dependency, not a mutable pointer to the owner's current state.

This decision is normative for SYS-002 V1. It approves the architectural binding and its temporal/cache invariants. It does not approve a concrete field name, serialization schema, storage technology or implementation.

## 2. Normative contract

### 2.1 Resolution context

The owner-stat dependency shall be resolved through the existing **PAL_OWNER_ATTACK_REFERENCE** purpose using the approved **StatResolutionContext** semantics:

| Context field | Required value |
|---|---|
| StatSubjectActorId | The Pal's OwnerActorId |
| ActionSourceActorId | The actual Pal ActorId |
| ActionOwnerActorId | The Pal's OwnerActorId |
| ActionKind | The exact Pal offensive action kind being engaged |
| ResolutionPurpose | PAL_OWNER_ATTACK_REFERENCE |

The Pal remains the actual action source. The owner remains the subject of the referenced ATK statistic and the logical action owner. These identities must not be collapsed.

This contract applies only to Pal actions whose approved damage formula actually consumes the owner's final_attack. It does not assert that every possible Pal skill or damage component uses that dependency.

### 2.2 Capture boundary

The owner-stat dependency shall be resolved and bound during the Pal action's own offensive snapshot sequence:

1. Atomically commit the Pal action.
2. Install applicable action-activation effects.
3. Resolve the owner's effective final_attack under the exact context in §2.1.
4. Obtain the immutable owner-stat snapshot/result for that context and state revision.
5. Capture the Pal action's own immutable OffensiveSnapshot, binding it to that owner-stat snapshot/result.
6. Schedule the action's impacts.

This applies independently to each Pal action that consumes the owner ATK dependency, including a PAL_BASIC_ATTACK and a PAL_COMBO_ATTACK when their damage formulas use that dependency.

A child action captures its own Pal offensive snapshot and its own owner-stat dependency at the child's engagement. It does not inherit the parent's owner-stat reference merely because it is causally related to the parent.

### 2.3 Impact-time consumption

Every impact belonging to one Pal action shall consume the owner-stat dependency bound to that action's OffensiveSnapshot.

The Damage Calculator shall not:
- read the mutable live owner ATK at impact;
- resolve a replacement owner-stat value after the action has been engaged;
- substitute the Pal actor's own EffectiveStatRevision for the owner's stat revision;
- mutate or replace the owner-stat reference already bound to the action;
- silently fall back to a persistent Pal-owned owner-ATK copy.

All impacts belonging to the same action share the same owner-stat dependency reference. A separately engaged child action receives its own reference.

Target DEF, resistance, immunity and shields remain dynamic at impact under the existing D.13.5 contracts. This decision does not change target-defense timing.

### 2.4 Ownership and provenance

The owner-stat snapshot/result remains authoritative Character Stats / Modifier resolution output. The Pal OffensiveSnapshot stores a reference to that immutable result; it does not become a second owner-stat authority.

The Pal source actor's own stat revision and the owner's stat revision are distinct provenance dimensions. Existing Pal fields such as EffectiveStatRevision and the generic offensive snapshot's ActorStatRevision must not be overloaded to imply the owner's revision.

The immutable dependency reference must be sufficient to identify the exact resolved owner-stat result, including the applicable owner-stat revision, eligible modifier-set revision, configuration version and resolution context, either directly or through the referenced immutable object.

### 2.5 Cache isolation and invalidation

The existing MOD-FB-003 contextual cache-isolation contract remains mandatory.

An owner-stat resolution cache must distinguish all context dimensions that can change the eligible contribution set, including:
- combat/runtime scope or an equivalent actor namespace;
- StatSubjectActorId;
- ActionSourceActorId;
- ActionOwnerActorId;
- ActionKind;
- ResolutionPurpose;
- the resolved statistic (final_attack);
- owner-stat revision;
- eligible modifier-set revision;
- applicable configuration version.

An equivalent cache-isolation mechanism is permitted; this list defines the semantic identity, not a concrete serialized key schema.

A value resolved for PLAYER_OFFENSE must not be reused as PAL_OWNER_ATTACK_REFERENCE when the eligible contribution sets differ. Results for different Pal source actors must not collide merely because they share an owner.

Cache invalidation is forward-looking. A changed owner statistic, temporary contribution, Family Brawl streak tier, eligible modifier set or configuration may require a new result for a future Pal action. It must never rewrite an existing owner-stat snapshot/result or a Pal OffensiveSnapshot that already references it.

Cache reuse is permitted only when the full contextual identity and all relevant source revisions are equivalent.

### 2.6 Determinism and reference lifetime

The Pal action snapshot and its combat trace must preserve enough immutable dependency identity/provenance to reproduce which owner-stat result was consumed.

The reference must remain resolvable for at least as long as any scheduled or in-flight impact can consume it. If historical combat replay/audit requires the underlying result after combat resolution, the retained trace must preserve the referenced immutable result or an equivalent self-contained immutable representation.

The exact hash composition, persistence representation and post-combat retention policy are assigned to the technical specification. No storage technology is selected by this decision.

### 2.7 Anti-duplication

The Family Brawl ATK contribution approved by MOD-FB-004 is applied exactly once through the owner's PAL_OWNER_ATTACK_REFERENCE result.

It is not applied again:
- as a direct Pal-source modifier;
- to the Pal damage coefficient;
- to the Pal-specific damage multiplier;
- as a separate Pal-damage penalty.

The owner's attack_bonus remains already incorporated in final_attack under D.7 and must not be applied again.

## 3. Amendment and precedence

This decision is the explicit technical-architecture amendment contemplated by MOD-FB-004 §5.

It supersedes only the unresolved technical boundary in MOD-FB-004 concerning:
- the owner ATK dependency capture boundary;
- the requirement to bind that dependency to the immutable Pal OffensiveSnapshot;
- the prohibition on resolving the mutable owner ATK at impact;
- the requirement for contextual cache isolation and immutable dependency provenance.

MOD-FB-004 remains authoritative for functional eligibility: the Family Brawl ATK debuff is eligible in PAL_OWNER_ATTACK_REFERENCE, while remaining excluded as a direct Pal-source modifier and from any second Pal coefficient/multiplier/penalty application.

MOD-FB-003 remains authoritative for the StatResolutionContext model and contextual cache isolation. D.7 remains authoritative for the Pal calculator consuming character snapshots and for attack_bonus already being included in final_attack. D.13.5 and D.13.6 remain authoritative for action lifecycle, immutable offensive snapshots, Pal source/owner identity, child-action snapshots and owner-death cancellation.

Where MOD-FB-004 §5 describes capture timing and representation as wholly unresolved, this decision takes precedence. All other non-conflicting provisions of MOD-FB-004, MOD-FB-003, D.7, D.13.5 and D.13.6 remain unchanged.

## 4. Explicitly not approved by this decision

The following are deliberately not fixed here:

1. The concrete field name. OwnerStatSnapshotId is a candidate name only and is not approved.
2. Whether the reference is represented by a dedicated field or a generic immutable dependency collection.
3. The concrete type, serialization format and storage technology of the referenced owner-stat snapshot/result.
4. Exact revision ownership, revision increment rules and the mapping to existing Character Stats / Modifier Engine revisions.
5. Exact canonical SnapshotHash composition and serialization rules.
6. Exact post-combat retention policy for replay/audit traces.
7. The failure/transaction policy if the owner-stat dependency cannot be resolved or its reference is unavailable.
8. Any new action kind, resolution purpose, modifier group, statistic, actor kind or damage stage.

These items must be specified and reviewed before implementation. This decision does not authorize implementation by itself.

## 5. Compatibility constraints

- The Pal remains the actual SourceActorId.
- The owner remains OwnerActorId and ActionOwnerActorId.
- The owner is StatSubjectActorId only for the owner-stat dependency resolution.
- The Pal's own offensive statistics and Pal-specific modifiers remain independently resolved and captured.
- A child Pal action captures its own snapshot at its own engagement.
- Multiple impacts of one Pal action share its snapshot and owner-stat dependency.
- Target defensive state remains dynamic at impact.
- D.13.6 owner-death cancellation rules remain in force; an immutable dependency reference does not authorize a new Pal action or preserve an impact that the lifecycle contract cancels.
- No claim is made about current Global/European Legend of Mushroom parity.

## 6. Canonical integration boundary

This decision is approved in the working Family Brawl work package. The canonical GDD v1.3.0 on main remains unchanged until the technical specification has resolved the open schema, revision, hash, retention and failure-policy details and the resulting cross-document amendment has passed owner review.

The eventual canonical integration must reconcile at least:
- D.7 owner-stat snapshot consumption;
- D.13.5 OffensiveSnapshot dependency representation and reproducibility;
- D.13.6 Pal owner/source identity, Pal action capture and owner-dependent cache invalidation;
- MOD-FB-003 contextual cache isolation;
- MOD-FB-004 owner-ATK eligibility.

## 7. Traceability

- FB-PAL-ATK-AUD-001 — Family Brawl Pal ATK interaction audit.
- FB-PAL-ATK-AUD-002 — owner ATK snapshot contract cross-document audit.
- FB-PAL-ATK-TECH-001 — technical specification for the immutable owner-stat snapshot reference.
- MOD-FB-004 — functional owner-ATK debuff inheritance.
- MOD-FB-003 — contextual stat resolution and cache isolation.
- SYS-002.D.7 — owner final_attack dependency consumed by Pal damage calculations.
- SYS-002.D.13.5 — offensive snapshot capture and immutability.
- SYS-002.D.13.6 — Pal action snapshots, source/owner identity and lifecycle.

## 8. Status

- Immutable owner-stat snapshot-reference architecture: approved.
- Per-action engagement capture boundary: approved_by_existing_D13_5_D13_6_contracts.
- Impact-time live owner-stat lookup: prohibited.
- Persistent independent owner-ATK copy in Pal runtime profile: prohibited.
- Contextual cache isolation: required_by_MOD_FB_003_and_reaffirmed.
- Concrete snapshot-reference schema and field name: pending_technical_specification.
- Revision ownership and exact cache-key representation: pending_technical_specification.
- Hash composition and retention implementation: pending_technical_specification.
- Implementation: not_started.
- Tests: not_executed.
- Canonical GDD v1.3.0: unchanged.
