# SYS-002.D.13.7 — Revision Ownership & Cache Invalidation
## Technical specification proposal for the immutable owner-stat dependency

**Specification ID:** FB-PAL-ATK-TECH-002  
**Version:** 0.1.0  
**Reference date:** 18 December 2026  
**Scope:** SYS-002 V1 — Character Stats Engine / Modifier Engine / Family Brawl Pal owner-ATK dependency  
**Related specifications:** FB-PAL-ATK-TECH-001 v0.5.0  
**Related approved decisions:** MOD-FB-003, MOD-FB-004, MOD-FB-005, MOD-FB-006  
**Specification status:** draft_for_owner_review; no revision-ownership proposal approved  
**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged

---

## 1. Purpose

This document proposes the missing revision-ownership, increment and cache-invalidation semantics required by the approved generic StatSnapshot schema and the Pal OwnerStatSnapshotId dependency.

It resolves the technical questions left open by MOD-FB-006 and FB-PAL-ATK-TECH-001 concerning:

- ownership of SubjectStatRevision;
- ownership of EligibleModifierSetRevision;
- relationship to existing ActorStatRevision, EffectiveStatRevision and ModifierSetRevision;
- semantics of ModifierRevision, LastEvaluatedStateRevision and EffectGeneration;
- semantic cache identity;
- events that make a cache entry ineligible for future reuse;
- atomic consistency between resolved values and their revision provenance.

This is a proposal, not an owner-approved decision. It does not amend MOD-FB-003 through MOD-FB-006, does not add fields to the approved StatSnapshot schema and does not authorize implementation.

## 2. Authoritative baseline

### 2.1 Existing D.13.5 contracts

The canonical D.13.5 specification already defines:

- ModifierContribution, including source/owner/target identity, target statistic, group, operation, magnitude, unit, evaluation policy, stacking policy, priority, eligibility predicate, lifetime binding and configuration version;
- DynamicModifierState, with ModifierInstanceId, DependencyIds[], LastEvaluatedStateRevision, EffectiveMagnitude and ModifierRevision;
- OffensiveSnapshot, with ActorStatRevision, ModifierSetRevision and ConfigurationVersion;
- CombatEffectInstance, with EffectGeneration, effect state and linked modifier instances;
- the events EFFECT_APPLIED, EFFECT_REFRESHED, EFFECT_EXPIRED, EFFECT_REMOVED, MODIFIER_MAGNITUDE_CHANGED and EFFECT_TICK_EXECUTED;
- dependency-graph recalculation and the invariant that an existing offensive snapshot is never modified.

The 24 ratified MOD contracts also require deterministic contribution aggregation, dependency-driven dynamic replacement, versioned effect generations and no retroactive recalculation of committed actions.

### 2.2 Existing D.13.6 contracts

PalCombatActor already contains EffectiveStatRevision. A Pal remains the actual action source, while OwnerActorId identifies its owner. Pal source statistics and owner statistics are distinct provenance domains.

A change to the owner's state must not be recorded as a change to the Pal source actor's own revision. Owner death and pending-action cancellation remain governed by D.13.6.

### 2.3 Approved owner-stat dependency

MOD-FB-003 defines the five-dimensional StatResolutionContext:

- StatSubjectActorId;
- ActionSourceActorId;
- ActionOwnerActorId;
- ActionKind;
- ResolutionPurpose.

MOD-FB-005 requires full contextual cache isolation, forward-looking invalidation and immutable owner-stat dependency consumption.

MOD-FB-006 approves the generic StatSnapshot fields StatSnapshotId, CombatId, the five context fields, CapturedAtUs, SubjectStatRevision, EligibleModifierSetRevision, ConfigurationVersion, ResolvedStatistics and SnapshotHash. It also approves the dedicated OwnerStatSnapshotId reference on the Pal OffensiveSnapshot.

For the owner-ATK dependency, ResolvedStatistics contains the owner's effective final_attack resolved under PAL_OWNER_ATTACK_REFERENCE.

## 3. Audit finding: the revision fields are not yet fully defined

The canonical documents contain the following revision/generation fields, but do not yet define their complete ownership, scope and increment semantics:

| Existing field | Current documented role | Gap to close |
|---|---|---|
| LastEvaluatedStateRevision | State revision last consumed by a dynamic modifier evaluation | Exact dependency scope and multi-dependency representation |
| ModifierRevision | Revision associated with a DynamicModifierState | Which payload changes increment it |
| ActorStatRevision | Source actor stat provenance in OffensiveSnapshot | Exact owner and mapping to the actor's current stat revision |
| ModifierSetRevision | Modifier-set provenance in OffensiveSnapshot | Exact context and increment boundary |
| EffectiveStatRevision | Effective-stat revision on PalCombatActor | Relationship to the Pal's captured ActorStatRevision |
| EffectGeneration | Generation used by the effect lifecycle and scheduler | Explicit separation from statistical revisions |

The presence of a field in a schema is not sufficient to infer its owner or mutation rules. This proposal supplies candidate semantics for owner review.

## 4. Proposed revision ownership model

### 4.1 Ownership summary

| Revision/token | Proposed owner | Scope | Proposed meaning |
|---|---|---|---|
| SubjectStatRevision | Character Stats Engine | CombatId + StatSubjectActorId | Version of the subject actor's non-modifier stat inputs |
| EligibleModifierSetRevision | Modifier Engine | CombatId + full StatResolutionContext + requested statistic set | Version of the effective eligible contribution set for that exact resolution |
| ModifierRevision | Modifier Engine | One ModifierInstanceId | Version of one modifier's effective contribution payload |
| LastEvaluatedStateRevision | Recorded by the dynamic modifier evaluator | One dynamic modifier and its complete dependency set | Watermark identifying the dependency state consumed by the last successful evaluation |
| EffectGeneration | Effect Lifecycle Engine | One EffectInstanceId | Scheduler generation used to reject obsolete expiry/tick events |
| EffectiveStatRevision | Shared Character Stats / Modifier resolution for the Pal runtime actor | One Pal actor in one combat | Version of the Pal's resolved effective combat-stat vector |
| ActorStatRevision | Character Stats Engine supplies the source-actor revision; SnapshotResolver captures it | Source actor of one OffensiveSnapshot | Immutable capture of that source actor's stat revision at engagement |
| ModifierSetRevision | Modifier Engine; captured by SnapshotResolver | Source actor's offensive resolution context | Immutable capture of that source actor's eligible modifier-set revision |
| ConfigurationVersion | Combat configuration authority | Applicable combat configuration | Version of the rules/configuration used by the resolution |

These are separate semantic responsibilities. They must not be collapsed into one global revision counter.

### 4.2 SubjectStatRevision

**Proposal:** the Character Stats Engine owns SubjectStatRevision for each actor subject within a combat.

It versions the subject's authoritative non-modifier inputs that can affect resolved statistics, including base-stat state, progression and other non-modifier stat sources. If equipment or progression is represented as ModifierContribution data, its change belongs to the Modifier Engine revision path instead.

It does not replace EligibleModifierSetRevision. Active modifier contributions are versioned by the Modifier Engine.

Increment rule:

- Increment once for each committed state transition that changes one or more non-modifier stat inputs of the subject actor.
- Do not increment for an input that cannot affect any statistic in the Character Stats Engine's stat domain.
- If several stat inputs change atomically in one committed transition, increment once for that subject revision scope.
- Do not decrement, reuse or retroactively rewrite a revision within its combat scope.

The revision is actor-scoped, not Pal-action-scoped, and is proposed as actor-wide across the Character Stats Engine's non-modifier stat inputs rather than as one counter per statistic. The requested statistic set remains a separate cache-identity dimension. This is intentionally conservative: a source-input change affecting another statistic may invalidate a cache entry for the requested statistic even when that entry's numeric result would remain equal. A per-stat revision scheme would require a separate owner decision and possibly a schema change.

A change to the owner's source-stat state increments the owner's SubjectStatRevision. It does not increment the Pal source actor's EffectiveStatRevision.

### 4.3 EligibleModifierSetRevision

**Proposal:** the Modifier Engine owns EligibleModifierSetRevision for the complete contextual resolution scope.

Its scope is:

**CombatId + StatResolutionContext + canonical requested statistic set**

It versions the effective eligible contribution set and the relevant dependency-state provenance used to evaluate that set. It includes semantic contribution identities and payloads; an identity field is relevant when it affects eligibility, stacking, aggregation, provenance or the resolved result, while an incidental runtime identifier is not automatically a cache distinction:

- active/eligible membership;
- source, owner and target identity;
- target statistic and modifier group;
- operation and unit;
- effective magnitude;
- priority and stacking outcome;
- applicable eligibility result;
- action-activation contribution inputs that can affect the requested statistics;
- applicable modifier configuration.

Increment rule:

- Increment once per committed transaction and affected context/statistic scope when the effective eligible set or one of its relevant payload values changes.
- Do not increment for a modifier that is ineligible in that context.
- Do not increment merely because an evaluation was invoked. If the complete dependency-state token changes for an input that is part of the requested result's calculation/provenance, increment the affected set revision even when the resulting magnitude happens to remain equal.
- Do not increment for a change that cannot affect the requested statistic set.
- Do not use a revision from one context as a substitute for another context.

This revision is not merely a count of registered modifier instances. It identifies the contribution set that the resolver is actually allowed to aggregate under the complete context.

**Conservative provenance trade-off:** this proposal invalidates the relevant cache identity when a dependency-state watermark changes, even if the evaluated magnitude remains numerically equal. This can reduce cache hit rate, but preserves which dynamic input state was evaluated. A value-equivalence optimization would require a separate deterministic provenance fingerprint in the cache identity and reproducibility contract; it must not silently omit the changed dependency state.

### 4.4 ModifierRevision

**Proposal:** ModifierRevision belongs to one DynamicModifierState / ModifierInstanceId and is managed by the Modifier Engine.

Increment it when that modifier instance's context-independent contribution payload changes, including its effective magnitude, operation, group, unit, priority, stacking result or source/owner/target binding. A context-specific eligibility outcome is represented by EligibleModifierSetRevision, not by ModifierRevision alone.

Do not increment it when:

- the modifier is reevaluated but produces the same effective payload;
- only LastEvaluatedStateRevision advances;
- an unrelated modifier changes;
- a modifier changes in a way that cannot affect the current modifier instance.

A ModifierRevision change propagates to EligibleModifierSetRevision only for resolution contexts and requested statistics in which that modifier is eligible and relevant. A change to a context-specific eligibility result can increment EligibleModifierSetRevision even when the modifier instance's own payload did not change.

### 4.5 LastEvaluatedStateRevision

**Proposal:** this field is a dependency watermark, not an independent mutation counter.

It records the exact dependency-state revision token consumed by the last successful evaluation of the dynamic modifier.

Because DependencyIds[] may contain multiple independently changing inputs, the watermark must represent the complete dependency state, not just an arbitrarily selected dependency. A deterministic composite token over the dependency revisions is a candidate representation.

After a successful reevaluation:

- update LastEvaluatedStateRevision to the complete dependency state actually consumed;
- compare the new effective payload with the previous payload;
- increment ModifierRevision only if the effective payload changed;
- increment EligibleModifierSetRevision for affected contexts when either the effective payload changes or a relevant dependency-state token changes and forms part of the result provenance.

The concrete encoding of a multi-dependency watermark remains an implementation detail.

### 4.6 EffectGeneration

**Proposal:** EffectGeneration remains owned by the Effect Lifecycle Engine and is strictly separate from statistical revisions.

It increments whenever an accepted effect refresh/reschedule invalidates previously scheduled expiry or tick operations. The scheduler uses it to reject stale operations belonging to an older generation.

It is not a substitute for:

- ModifierRevision;
- EligibleModifierSetRevision;
- SubjectStatRevision;
- EffectiveStatRevision.

A duration-only refresh can increment EffectGeneration without changing the currently active statistical contribution. The eligible modifier-set revision changes only when the effective eligible contribution state changes, or when the effect later expires/removes its contribution.

### 4.7 Relationship between source and owner revisions

The proposal preserves the existing D.13.5/D.13.6 distinction:

| Location | Revision | Actor/context represented |
|---|---|---|
| Pal runtime actor | EffectiveStatRevision | Pal source actor's resolved effective combat-stat vector |
| Pal OffensiveSnapshot | ActorStatRevision | Captured source-actor stat revision at engagement; for a Pal, the candidate mapping is its EffectiveStatRevision |
| Pal OffensiveSnapshot | ModifierSetRevision | Captured Pal source actor's own eligible modifier set |
| Referenced owner StatSnapshot | SubjectStatRevision | Owner actor's non-modifier stat inputs |
| Referenced owner StatSnapshot | EligibleModifierSetRevision | Owner's eligible modifier set under PAL_OWNER_ATTACK_REFERENCE |

Proposed Pal mapping: EffectiveStatRevision increments when the Pal's resolved effective combat-stat vector changes; the Pal OffensiveSnapshot captures that value as ActorStatRevision at engagement. ModifierSetRevision separately records the Pal source's eligible modifier set, even if a changed set happens to produce the same final values. The exact relationship to any generic actor-level stat revision must be reconciled in the canonical D.13.5/D.13.6 amendment.

ModifierSetRevision and EligibleModifierSetRevision belong to the same semantic revision family: both identify an eligible modifier set produced by the Modifier Engine. Their values are not interchangeable because they are scoped to different subjects, sources, action contexts and requested statistics. ModifierSetRevision on the Pal OffensiveSnapshot describes the Pal source's own offensive resolution; EligibleModifierSetRevision on the owner StatSnapshot describes the owner's contribution set under PAL_OWNER_ATTACK_REFERENCE.

Likewise, ActorStatRevision captures the stat revision of the actual action source, while SubjectStatRevision captures the stat-input revision of StatSubjectActorId. If source and subject are the same actor, the underlying actor revision may be shared; if they differ, the captured values must remain distinct. In the Pal owner-ATK dependency they differ by design: the source is the Pal and the subject is its owner.

The owner's SubjectStatRevision and EligibleModifierSetRevision remain exclusively on the referenced owner StatSnapshot. The owner and Pal revisions must never be substituted for one another.

## 5. Proposed semantic cache identity

### 5.1 Required dimensions

The owner-stat cache identity shall distinguish:

| Dimension | Source |
|---|---|
| CombatId | Runtime combat scope |
| StatSubjectActorId | StatResolutionContext |
| ActionSourceActorId | StatResolutionContext |
| ActionOwnerActorId | StatResolutionContext |
| ActionKind | StatResolutionContext |
| ResolutionPurpose | StatResolutionContext |
| Canonical requested statistic set | Stat resolver request |
| SubjectStatRevision | Character Stats Engine |
| EligibleModifierSetRevision | Modifier Engine |
| ConfigurationVersion | Combat configuration authority |

The five context dimensions, requested statistic set and revision values must be compared as one complete semantic identity.

### 5.2 Action-activation inputs

Applicable action-activation effects are installed before stat resolution under D.13.5 and MOD-FB-005.

Any action-specific activation input capable of changing the requested statistic must be represented in the effective eligible modifier-set revision or in an equivalent cache-isolation input.

A unique ModifierInstanceId or OriginActionId does not automatically prevent reuse if it is incidental and the canonical contribution semantics, eligibility, provenance requirements and resolved result are equivalent. If either identifier affects eligibility, stacking, aggregation or required provenance, that difference must be represented in the cache identity.

No additional persisted StatSnapshot field is proposed here.

If the implementation cannot prove that the action-activation inputs are represented in the cache identity, it must not reuse a cached result across those actions.

### 5.3 Dimensions that are not cache-key substitutes

The following values have different roles and must not be used as substitutes for the semantic cache identity:

- ActionId: belongs to the consuming Pal action snapshot; it is not required for reuse when all resolution inputs are equivalent.
- OwnerStatSnapshotId: identifies the immutable result after it has been obtained.
- StatSnapshotId: identifies the result, not the inputs that make it reusable.
- CapturedAtUs: records materialization time; it is provenance, not a substitute for dependency revisions.
- SnapshotHash: verifies canonical result/provenance; it is not a cache invalidation counter.
- EffectGeneration: invalidates scheduled lifecycle operations, not statistical cache entries by itself.

Time-dependent inputs must be represented by an explicit dependency/revision transition. If equivalence across time cannot be proven, cache reuse is not permitted.

### 5.4 Safe reuse rule

A cached immutable StatSnapshot may be reused only when:

1. CombatId and all five context dimensions match;
2. the canonical requested statistic set matches;
3. SubjectStatRevision matches;
4. EligibleModifierSetRevision matches;
5. ConfigurationVersion matches;
6. all action-activation and other time/state-dependent inputs capable of changing the result are represented and equivalent;
7. the cached result is complete and immutable.

The consuming Pal action still creates its own OffensiveSnapshot and binds its own OwnerStatSnapshotId. Reusing a StatSnapshot does not mean reusing a Pal action snapshot.

## 6. Proposed invalidation semantics

### 6.1 Invalidation is forward-looking versioning

Cache invalidation means that future resolutions must no longer select an entry whose semantic identity does not match the current state.

It does not mean:

- mutating an existing StatSnapshot;
- rewriting a Pal OffensiveSnapshot;
- replacing the reference used by an in-flight impact;
- deleting a snapshot that is still referenced.

The proposed mechanism is versioned cache identity. Old cache entries may remain physically stored until their retention/garbage-collection conditions are met.

### 6.2 Invalidation event matrix

| State transition | Proposed revision effect | Future cache effect |
|---|---|---|
| Owner base-stat/progression/equipment input changes | Increment owner's SubjectStatRevision | Owner results under the affected combat scope no longer match |
| Eligible owner modifier is applied | Increment affected ModifierRevision if an existing instance changes; increment affected EligibleModifierSetRevision | New owner result required |
| Eligible owner modifier is removed/expired | Increment affected EligibleModifierSetRevision | New owner result required |
| Eligible modifier becomes ineligible or eligible due to a state change | Increment affected EligibleModifierSetRevision | Context-specific cache entry changes |
| Dynamic modifier dependency changes and effective magnitude changes | Update LastEvaluatedStateRevision; increment ModifierRevision; increment affected EligibleModifierSetRevision | New result required for affected contexts |
| Dynamic modifier is reevaluated to the same magnitude after a relevant dependency-state change | Update LastEvaluatedStateRevision; keep ModifierRevision unchanged; increment EligibleModifierSetRevision when that dependency token is part of the result provenance | New cache identity preserves the changed source provenance |
| Family Brawl streak tier changes | Update the affected contribution payload/revision and affected EligibleModifierSetRevision | New owner result required for future actions, including PAL_OWNER_ATTACK_REFERENCE |
| Action-activation effect changes a requested statistic | Update affected modifier/set revision before snapshot capture | Same action must resolve against the post-activation state |
| Effect is refreshed without changing current eligible contribution payload | Increment EffectGeneration; no immediate stat revision change | Current stat result remains reusable until the eligible state changes |
| Refreshed effect later expires | Increment affected EligibleModifierSetRevision when its contribution is removed | New result required after expiry |
| Effect tick changes a stat dependency or effective modifier payload | Update the relevant source/modifier revision | New result required only for affected contexts/statistics |
| Configuration version changes | Use the new ConfigurationVersion | Old configuration cache namespace is not reused |
| ActionSourceActorId, ActionOwnerActorId, ActionKind or ResolutionPurpose differs | No revision increment solely for the context change | Different cache identity; no cross-context reuse |
| Pal source actor's effective stats change | Update Pal EffectiveStatRevision and applicable Pal modifier-set revision | New Pal source snapshot; owner revision unchanged unless owner inputs also changed |
| Owner stat inputs change | Update owner SubjectStatRevision | New owner dependency; Pal source revision unchanged |
| Owner HP changes and Beastmaster P5 changes only Pal PAL_DAMAGE_BONUS | Update the Pal-side effective/modifier revision | Do not invalidate the owner final_attack result unless the requested owner statistic actually depends on that input |
| Target DEF/resistance/shield changes | No owner-stat revision change | Target defense remains dynamic at impact |
| Unrelated actor or ineligible modifier changes | No revision change for this owner-stat context | No invalidation for this result |
| Owner death | Apply D.13.6 action cancellation and effect cleanup rules | No new Pal action; existing snapshots are not rewritten |

### 6.3 Effect refresh and expiry details

The existing D.13.5 EffectGeneration contract remains authoritative for scheduled operations:

- an accepted refresh increments EffectGeneration;
- an expiry/tick operation from an older generation is ignored;
- a duration-only refresh does not automatically imply a change to the currently eligible statistical contribution;
- a magnitude replacement changes ModifierRevision and the affected eligible set revision when the effective payload changes;
- expiry/removal changes the eligible set revision when the contribution was relevant to that context/statistic.

This separation prevents scheduler bookkeeping from causing unnecessary statistical cache invalidations.

### 6.4 Family Brawl tier changes

Under MOD-FB-004, the Family Brawl ATK contribution is eligible in PAL_OWNER_ATTACK_REFERENCE.

A tier transition that changes its effective contribution therefore changes the relevant owner modifier payload and EligibleModifierSetRevision. Future Pal actions must resolve against the new revision.

This must not add the same debuff to Pal source statistics or apply a second Pal coefficient/multiplier penalty.

## 7. Atomicity and action-engagement consistency

### 7.1 State mutation boundary

For one committed combat-state transition:

1. Apply the authoritative source-state mutation.
2. Identify affected modifier dependencies.
3. Reevaluate affected dynamic modifiers in deterministic topological order.
4. Update LastEvaluatedStateRevision for successful evaluations.
5. Increment ModifierRevision only for changed effective payloads.
6. Increment each affected EligibleModifierSetRevision once for the committed transition and revision scope.
7. Publish the resulting committed state to future stat resolutions.

A batch of several changes in one atomic transition must not produce intermediate cache states visible to a later action.

### 7.2 Stat resolution boundary

The Character Stats Engine and Modifier Engine must provide the resolver with one consistent committed view of:

- the resolved values;
- SubjectStatRevision;
- EligibleModifierSetRevision;
- ConfigurationVersion;
- the complete StatResolutionContext.

A StatSnapshot must not combine values from one state with revision tokens from another.

### 7.3 Pal engagement boundary

The existing MOD-FB-005 sequence remains:

1. Commit the Pal action atomically.
2. Install applicable action-activation effects.
3. Apply the resulting source/modifier revision updates.
4. Resolve owner final_attack under the exact PAL_OWNER_ATTACK_REFERENCE context.
5. Materialize or safely reuse the immutable StatSnapshot.
6. Capture the Pal's own OffensiveSnapshot, binding OwnerStatSnapshotId.
7. Schedule impacts.

The revision values and resolved owner statistic must refer to the same committed state.

If the resolver cannot establish that consistency or cannot obtain the immutable result, the action must not schedule an impact that would require a mutable live-owner fallback. The exact retry/rollback/failure transaction policy remains open.

## 8. Snapshot retention and garbage collection

Revision changes make old cache entries ineligible for future lookups; they do not make referenced immutable results disposable.

A StatSnapshot must remain resolvable while any scheduled or in-flight impact can consume it.

A cache entry may be physically evicted only when:
- it is no longer needed for future reuse; and
- no live OwnerStatSnapshotId, scheduled impact or retained trace requires the underlying immutable result.

The exact post-combat trace-retention period, storage mechanism and garbage-collection algorithm remain outside this proposal.

## 9. Acceptance scenarios

These are documentary acceptance criteria. No implementation or test execution is claimed.

| ID | Scenario | Required result |
|---|---|---|
| RVC-001 | Owner base ATK input changes | Owner SubjectStatRevision increments; future owner result uses the new revision |
| RVC-002 | Owner progression/equipment changes a source stat | Owner SubjectStatRevision increments once for the committed transition |
| RVC-003 | An ineligible modifier changes | EligibleModifierSetRevision for PAL_OWNER_ATTACK_REFERENCE does not change |
| RVC-004 | An eligible owner modifier is applied | Affected EligibleModifierSetRevision increments |
| RVC-005 | An eligible owner modifier expires or is removed | Affected EligibleModifierSetRevision increments |
| RVC-006 | A dynamic modifier's dependencies change its magnitude | LastEvaluatedStateRevision, ModifierRevision and affected set revision update in the defined order |
| RVC-007 | A dynamic modifier is reevaluated to the same magnitude after a relevant dependency revision changes | LastEvaluatedStateRevision and the affected EligibleModifierSetRevision change; ModifierRevision remains unchanged |
| RVC-008 | An effect is refreshed with duration-only replacement | EffectGeneration increments; no unnecessary immediate statistical revision increment |
| RVC-009 | A refreshed effect reaches its new expiry | Its eligible contribution is removed and the affected set revision increments |
| RVC-010 | An effect refresh changes effective magnitude | ModifierRevision and affected set revision increment |
| RVC-011 | Family Brawl streak tier changes | Future owner results, including PAL_OWNER_ATTACK_REFERENCE, use the new eligible-set revision |
| RVC-012 | An action-activation effect changes owner final_attack | Its contribution is visible before that action's owner-stat snapshot is captured |
| RVC-013 | An action-activation effect does not affect requested statistics | It does not cause an unnecessary owner-stat cache invalidation |
| RVC-014 | ActionSourceActorId differs | Cache identity differs even when owner and requested statistic are the same |
| RVC-015 | PLAYER_OFFENSE and PAL_OWNER_ATTACK_REFERENCE are resolved | No cross-purpose cache reuse occurs when eligible sets differ |
| RVC-016 | Two Pals share one owner | Their different source-actor contexts cannot collide |
| RVC-017 | Pal source stats change but owner stats do not | Pal source revision changes; owner SubjectStatRevision does not |
| RVC-018 | Owner stats change but Pal source stats do not | Owner SubjectStatRevision changes; Pal source revision does not |
| RVC-019 | Owner HP changes only the Pal's Beastmaster P5 damage bonus | Pal-side effective/modifier revision changes; owner final_attack cache remains valid if that input is not in its dependency graph |
| RVC-020 | Target DEF/resistance/shield changes | No owner-stat cache invalidation; current target defense is still resolved at impact |
| RVC-021 | Configuration version changes | New version namespace is used; old snapshots remain unchanged |
| RVC-022 | Delayed impact references an older owner StatSnapshot | The old result remains available and immutable |
| RVC-023 | Several eligible modifiers change in one atomic event | Each affected context/stat-set revision increments once for the committed transition |
| RVC-024 | State changes during owner-stat resolution | Resolved values and captured revision tokens come from one committed state; mixed-state snapshots are rejected |
| RVC-025 | Owner death cancels pending Pal operations | Existing snapshots are not rewritten; D.13.6 cancellation rules remain authoritative |
| RVC-026 | An old cache entry remains referenced but is no longer current | It is not selected for new resolutions, but it is not garbage-collected while referenced |

## 10. Open technical decisions

The following details remain open even if the semantic proposal is approved:

1. Concrete value types and encoding for revision tokens.
2. Whether the multi-dependency LastEvaluatedStateRevision watermark is represented as a vector, composite revision or canonical fingerprint.
3. Exact mapping between the generic subject-side revision and existing ActorStatRevision semantics.
4. Exact mapping between ConfigurationVersion and existing ConfigurationSnapshotId / combat configuration versioning.
5. Exact cache-key serialization and canonical ordering of requested statistic identifiers.
6. Exact representation of action-specific activation inputs if they cannot be fully subsumed by EligibleModifierSetRevision.
7. Transaction retry/rollback behavior when a consistent revision/value view cannot be obtained.
8. Snapshot hash composition and canonical serialization.
9. Post-combat retention, reference counting and garbage collection.
10. Initial revision values, numeric bounds and overflow policy.

## 11. Owner-review decisions requested

The owner is asked to review the following semantic choices before they are promoted into an approved decision record:

1. **Revision ownership:** Character Stats Engine owns SubjectStatRevision; Modifier Engine owns ModifierRevision and EligibleModifierSetRevision; Effect Lifecycle Engine owns EffectGeneration.
2. **Dynamic modifier semantics:** LastEvaluatedStateRevision is a dependency watermark; ModifierRevision increments only when the effective modifier payload changes; EligibleModifierSetRevision also advances when a relevant dependency-state token changes, even if the resulting magnitude remains equal.
3. **Context scope:** EligibleModifierSetRevision is scoped to the complete five-dimensional StatResolutionContext and the canonical requested statistic set.
4. **Refresh separation:** a duration-only effect refresh increments EffectGeneration but does not increment statistical revisions unless the effective eligible contribution state changes.
5. **Cache semantics:** invalidation is forward-looking versioning; old immutable snapshots are never mutated or deleted while referenced.

Any accepted choice must be recorded in a separate owner-approved decision record before it becomes normative.

## 12. Status

- MOD-FB-003 contextual cache isolation: approved.
- MOD-FB-005 immutable owner-stat dependency architecture: approved.
- MOD-FB-006 generic StatSnapshot schema and OwnerStatSnapshotId: approved.
- Revision ownership proposal: draft; not owner-approved.
- Increment semantics proposal: draft; not owner-approved.
- Semantic cache identity proposal: draft; not owner-approved.
- Invalidation matrix: draft; not owner-approved.
- Atomic consistency proposal: draft; not owner-approved.
- Concrete serialization/cache implementation: not specified.
- Implementation: not_started.
- Tests: not_executed.
- Canonical GDD v1.3.0: unchanged.

## 13. Source documents

### Canonical GDD v1.3.0 on main

1. D.7 — Character and Acolyte statistics.
2. D.13.5 — Modifier & Snapshot Engine, especially modifier contributions, dynamic modifier state, offensive snapshots, invalidation and effect lifecycle.
3. D.13.6 — Pal Combat Integration, especially EffectiveStatRevision, Pal source/owner identity and action lifecycle.
4. Chapter 13 — ratified MOD-001 to MOD-024 and PAL-001 to PAL-008 contracts.

### Approved working decisions and specifications

1. MOD-FB-003 — Contextual stat resolution.
2. MOD-FB-004 — Pal owner-ATK debuff inheritance.
3. MOD-FB-005 — Immutable owner-stat snapshot dependency architecture.
4. MOD-FB-006 — Generic StatSnapshot schema and dedicated Pal reference.
5. FB-PAL-ATK-TECH-001 v0.5.0 — Pal owner-ATK snapshot reference.
