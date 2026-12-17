# SYS-002.D.13.7 — Pal Owner ATK Snapshot Contract
## Cross-document audit of inherited owner ATK, Pal offensive snapshots and stat-cache isolation

**Audit ID:** FB-PAL-ATK-AUD-002  
**Version:** 0.2.1  
**Reference date:** 17 December 2026  
**Target product scope:** SYS-002 V1 — Family Brawl / Pal damage  
**Canonical baseline:** SYS-002 GDD v1.3.0 on `main`  
**Related owner decisions:** MOD-FB-004 and MOD-FB-005 — approved 17 December 2026  
**Audit status:** `architecture_approved; detailed_technical_specification_pending`  
**Owner approval:** `Option B approved through MOD-FB-005 on 17 December 2026; concrete schema and integration details pending`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

---

## 1. Purpose

Determine how the owner's effective `final_attack`, resolved under `PAL_OWNER_ATTACK_REFERENCE`, must be bound to a Pal action's immutable `OffensiveSnapshot`.

The audit is intentionally limited to:
- the owner ATK dependency used by the Pal base-damage formula;
- the temporal boundary at which that dependency is resolved;
- the immutable representation that preserves the dependency for delayed impacts;
- the effective-stat cache identity and invalidation rules needed to keep `PLAYER_OFFENSE` and `PAL_OWNER_ATTACK_REFERENCE` isolated;
- compatibility with the already-ratified D.7, D.13.5 and D.13.6 contracts and the approved MOD-FB-004 decision.

This document is an architectural audit and proposal. It is not a new owner-approved decision, does not amend the canonical GDD, and does not authorize implementation.

## 2. Executive findings

### 2.1 Capture timing is constrained by existing contracts

D.13.5 already defines the offensive snapshot sequence:
1. commit the action atomically;
2. install activation effects;
3. calculate effective offensive statistics;
4. create the immutable offensive snapshot;
5. schedule impacts.

D.13.6 applies that sequence to Pal actions: a normal Pal attack is committed, its Pal offensive snapshot is captured, and its impact operations are then scheduled. A Pal combo is a child action with its own snapshot at its own engagement.

Therefore, the owner-ATK dependency required by a Pal action must be resolved at **that Pal action's engagement/snapshot boundary**, after any applicable activation effects and before its impacts are scheduled.

The existing contracts do not support:
- freezing the owner ATK once at Pal deployment or combat start for every future Pal action;
- reading a mutable live owner ATK at impact;
- changing the owner ATK dependency of an already-engaged Pal action after a later owner-stat change.

This is an application of the existing D.13.5/D.13.6 snapshot rules, not a proposal for a new temporal policy.

### 2.2 The representation is still under-specified

D.7 requires the Pal damage calculator to consume the owner's character-stat snapshots rather than maintain a separate, potentially desynchronized copy of owner ATK. D.7 also marks the Stat Snapshot component as architecturally validated, but does not define its concrete immutable result identity or retention lifecycle.

D.13.5 defines an immutable `OffensiveSnapshot`, but its current schema does not explicitly identify the immutable owner-stat snapshot/revision supplying `final_attack` when the action source is a Pal. Its `SnapshotId`, `ActorStatRevision` and `ModifierSetRevision` belong to the offensive action/source snapshot; they do not establish a separately referenceable owner-stat snapshot identity.

D.13.6 defines a Pal actor's own `EffectiveStatRevision` and `ConfigurationSnapshotId`, and requires each Pal attack to capture its own `OffensiveSnapshot`. It does not define an explicit owner-stat snapshot reference within that Pal snapshot.

The remaining engineering gap is therefore **how the Pal action snapshot references the exact context-resolved owner-stat snapshot**, not whether the owner ATK should be read at impact or at engagement.

### 2.3 Approved architecture — MOD-FB-005

The owner approved **Option B — an immutable reference from the Pal `OffensiveSnapshot` to the exact context-resolved owner-stat snapshot/result**. This is now normative at the architecture level through [MOD-FB-005](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md).

The referenced result must represent `final_attack` resolved with:
- `StatSubjectActorId = OwnerActorId`;
- `ActionSourceActorId = Pal ActorId`;
- `ActionOwnerActorId = OwnerActorId`;
- `ActionKind = the exact Pal action kind`;
- `ResolutionPurpose = PAL_OWNER_ATTACK_REFERENCE`.

The reference identifies an immutable, versioned result. The Family Brawl ATK contribution is included once through that owner-stat resolution, as required by MOD-FB-004. The Pal does not maintain an independent persistent copy of owner ATK and no mutable owner lookup is permitted at impact.

The candidate field name `OwnerStatSnapshotId` remains illustrative only; the name, concrete dependency type and serialized schema are not approved.

---

## 3. Authoritative baseline

### 3.1 D.7 — owner ATK is a formula dependency, not a Pal-owned statistic

The canonical D.7.3 model establishes:
- Pal base damage uses the owner's `final_attack`;
- each Pal has its own damage coefficient;
- owner attributes and Pal-intrinsic attributes are distinct;
- the Pal damage calculator consumes character snapshots rather than maintaining an independent copy of the owner's ATK;
- `attack_bonus` is already incorporated in `final_attack` and must not be applied again.

The canonical formula is:

```text
D_base = Owner.final_attack × Pal.damage_coefficient(level)
```

The owner ATK input, Pal damage coefficient and Pal-specific damage modifiers remain separate calculation terms.

### 3.2 D.13.5 — generic offensive snapshot contract

The canonical `OffensiveSnapshot` conceptual structure includes:

```text
OffensiveSnapshot
├── SnapshotId
├── CombatId
├── ActionId
├── SourceActorId
├── OwnerActorId
├── CapturedAtUs
├── ActorStatRevision
├── ModifierSetRevision
├── ConfigurationVersion
├── EffectiveAttackStats
├── EligibleDamageCoefficients
├── CriticalChanceProfiles
├── CriticalDamageProfiles
├── OffensivePenetrationProfiles
├── OtherOffensiveModifiers
└── SnapshotHash
```

D.13.5 establishes:
- offensive values are captured after action engagement and activation effects;
- attacker ATK, offensive coefficients and offensive damage bonuses are snapshot values;
- target DEF, resistance, immunity and shields remain dynamic at impact;
- each autonomous child action receives its own snapshot;
- a later stat change invalidates effective-stat caches for future actions, but never mutates an existing snapshot;
- `SnapshotHash` verifies reproducibility and is not a source of statistics.

### 3.3 D.13.6 — Pal actions have their own snapshots

The canonical Pal integration establishes:
- a Pal is an autonomous offensive actor with an immutable owner relationship;
- `SourceActorId` remains the Pal and `OwnerActorId` remains its owner;
- Pal actors have their own effective-stat revision and configuration snapshot;
- owner and Pal effective statistics are resolved as separate subjects;
- changes to owner-dependent dynamic Pal modifiers invalidate affected Pal stat caches but do not modify snapshots of attacks already engaged;
- the normal Pal attack cycle commits `PAL_BASIC_ATTACK`, captures the Pal offensive snapshot and then schedules impacts;
- `PAL_COMBO_ATTACK` is a child action and captures a new snapshot at its own engagement;
- Pal impacts use the Pal source's offensive statistics and snapshot, current target defenses/shields, and eligible owner Pal modifiers.

D.13.6 does not explicitly identify the owner `final_attack` snapshot/revision consumed by the Pal damage formula.

### 3.4 MOD-FB-003 — contextual stat resolution

The approved working decision defines `StatResolutionContext` as a runtime input containing:
- `StatSubjectActorId`;
- `ActionSourceActorId`;
- `ActionOwnerActorId`;
- `ActionKind`;
- `ResolutionPurpose`.

The context is not a persistent actor attribute or a separately persisted Family Brawl state.

Its cache-isolation contract requires cache identity to include the resolution purpose and all context dimensions that can change the eligible contribution set. A result resolved for `PLAYER_OFFENSE` must not be reused for `PAL_OWNER_ATTACK_REFERENCE` when their eligible contribution sets differ.

### 3.5 MOD-FB-004 — owner ATK eligibility

MOD-FB-004 approves the Family Brawl ATK debuff as eligible in `PAL_OWNER_ATTACK_REFERENCE`, while preserving:
- the Pal as the actual action source;
- the owner as the logical action owner and stat subject;
- the exclusion of the Family Brawl modifier as a direct Pal-source modifier;
- the prohibition on applying the same debuff again to the Pal coefficient, Pal-specific damage multiplier or a separate Pal-damage penalty.

MOD-FB-004 deliberately leaves the snapshot representation and cache integration for this technical audit.

---

## 4. Cross-document audit

### 4.1 What is already determined

| Question | Audit result | Basis |
|---|---|---|
| Which ATK feeds Pal base damage? | Owner `final_attack` | D.7.3 |
| Is the Pal the owner-ATK stat subject? | No; the owner is the subject | MOD-FB-003 / MOD-FB-004 |
| Who is the actual action source? | The Pal | D.13.1 / D.13.6 |
| Does the owner ATK debuff affect the Pal reference? | Yes, exactly once | MOD-FB-004 |
| Is it applied directly to Pal actor stats? | No | MOD-FB-004 |
| When is the dependency resolved? | At each Pal action's engagement/snapshot boundary | D.13.5 / D.13.6 |
| What happens after a later owner-stat change? | Existing Pal snapshots remain unchanged; future Pal actions resolve the new state | D.13.5 / D.13.6 |
| When is target DEF read? | Dynamically at impact | D.13.5 / MOD-FB-002 |
| Does a Pal combo reuse its parent snapshot? | No; it captures its own child-action snapshot | D.13.5 / D.13.6 |

### 4.2 Missing dependency identity in the current snapshot schema

The current D.13.5 snapshot schema exposes:
- `SourceActorId`;
- `OwnerActorId`;
- `ActorStatRevision`;
- `ModifierSetRevision`;
- `EffectiveAttackStats`.

However, for a Pal action:
- `SourceActorId` identifies the Pal;
- `OwnerActorId` identifies the player;
- the owner ATK reference is resolved for the owner as `StatSubjectActorId`;
- the Pal snapshot's `ActorStatRevision` is not explicitly defined as the owner's stat revision;
- the snapshot does not explicitly identify an owner-stat snapshot ID or owner-stat revision.

Consequently, `OwnerActorId` alone is insufficient to identify the exact historical owner-stat value used by a delayed Pal impact. The Pal's `EffectiveStatRevision` and `ConfigurationSnapshotId` likewise identify Pal runtime state/configuration, not an explicitly versioned owner `final_attack` dependency.

The schema needs an explicit immutable dependency binding or an equivalent formally defined mechanism.

### 4.3 The D.7 snapshot-consumption rule must remain intact

A persistent copy of owner ATK inside every Pal combat profile would conflict with D.7's requirement that the Pal calculator consume character snapshots rather than maintain an independent owner-ATK copy.

This does not prohibit a Pal action snapshot from retaining a historical dependency value. It does mean that the authoritative value must remain owned by the Character Stats / Stat Snapshot system, and that any action-level capture must retain provenance to that authoritative snapshot.

A transient cached effective-stat result is not itself a new source of truth. An immutable action snapshot is a historical record, not a live duplicate profile.

### 4.4 Cache identity and invalidation

The cache identity for the owner-stat resolution must distinguish at least:

- combat/runtime scope (or an equivalent actor namespace);
- `StatSubjectActorId`;
- `ActionSourceActorId`;
- `ActionOwnerActorId`;
- `ActionKind`;
- `ResolutionPurpose`;
- target statistic (`final_attack`);
- the owner-stat revision;
- the eligible modifier-set revision;
- the applicable configuration version.

The first six context dimensions are the approved `StatResolutionContext` contract. The remaining items are candidate cache-key dependencies needed to isolate different versions of the same contextual calculation.

The cache must not:
- reuse a `PLAYER_OFFENSE` value for `PAL_OWNER_ATTACK_REFERENCE` when eligibility differs;
- reuse a value for a different Pal source actor without a proven equivalent context;
- reuse a prior Family Brawl tier's owner ATK after the active modifier contribution changes;
- mutate or replace the owner-stat dependency already captured by an existing Pal `OffensiveSnapshot`.

Cache invalidation is forward-looking: it changes which result future actions resolve, not the content of existing snapshots.

---

## 5. Candidate representation alternatives

### Option A — Embed a resolved owner ATK scalar in each Pal OffensiveSnapshot

The Pal snapshot would contain the resolved owner `final_attack` value, alongside the Pal's own offensive statistics.

**Advantages**
- Simple impact-time lookup.
- The value is naturally immutable after action engagement.
- No dependency dereference is needed during damage resolution.

**Risks**
- Repeats owner ATK values across Pal action snapshots.
- Can be misread as a second authoritative or independently maintained owner statistic.
- Requires provenance fields to identify the exact owner stat revision and resolution context.
- Must not become a persistent copy in the Pal runtime profile.

This option is acceptable only if the scalar is explicitly defined as an action-scoped historical capture, not as a Pal-owned effective statistic. It is less directly aligned with D.7's snapshot-consumption wording.

### Option B — Reference an immutable owner-stat snapshot (approved architecture)

The Pal `OffensiveSnapshot` shall retain an immutable reference to the exact owner-stat snapshot/result that supplied `final_attack`, as approved by MOD-FB-005. A candidate field name is `OwnerStatSnapshotId`; it is not approved.

The Damage Calculator would resolve `final_attack` from that immutable referenced snapshot, not from mutable live owner state.

**Advantages**
- Most directly preserves D.7's rule that the Pal calculator consumes character snapshots.
- Keeps the Character Stats Engine as the sole authority for owner effective statistics.
- Preserves exact temporal provenance for delayed impacts and deterministic replay.
- Avoids a persistent per-Pal owner-ATK copy.
- Allows multiple Pal actions to reference the same immutable owner-stat result when their full context and revision identity are identical.

**Required specification**
- Define the immutable owner-stat snapshot identity/type and retention lifecycle if it is not already defined by the Character Stats Engine.
- Define how the Pal `OffensiveSnapshot` binds to that reference.
- Ensure the referenced result was resolved under the exact `PAL_OWNER_ATTACK_REFERENCE` context.
- Ensure the reference remains available for the lifetime of every action/impact that consumes it.
- Include the reference identity/content in the Pal snapshot's reproducibility verification.

**Trade-off:** this requires an explicit dependency-reference contract. It may require a new field or a formally equivalent dependency collection in the snapshot schema; no such field is currently approved.

### Option C — Resolve owner ATK dynamically at impact

**Rejected.** It would allow owner-stat changes after Pal action engagement to change the damage of an already-engaged action, violating D.13.5's immutable offensive snapshot contract.

### Option D — Freeze owner ATK once at combat start or Pal deployment

**Rejected as the default.** It would prevent later Pal actions from observing valid owner-stat changes during combat and conflicts with D.13.5's per-action snapshot model and D.13.6's dynamic owner-dependent Pal-stat/cache behavior.

### Option E — Store a mutable live owner reference and revision only

**Rejected.** A reference to the owner actor without an immutable snapshot identity does not preserve the historical value. Resolving it later from mutable state would make delayed impacts dependent on the current owner state.

---

## 6. Recommended candidate contract

The following is a proposal for owner review, not an approved schema.

### 6.1 Resolution at Pal action engagement

For each `PAL_BASIC_ATTACK` or `PAL_COMBO_ATTACK`:

1. Commit the Pal action under the existing action lifecycle.
2. Install any action-activation effects required by its profile.
3. Build the approved `StatResolutionContext`:
   - subject = Pal owner;
   - source = actual Pal actor;
   - action owner = Pal owner;
   - action kind = the exact Pal action kind;
   - purpose = `PAL_OWNER_ATTACK_REFERENCE`.
4. Resolve the owner's `final_attack` with all ordinary eligible owner contributions and the active Family Brawl ATK contribution.
5. Produce or reuse an immutable owner-stat snapshot/result for that exact context and state revision.
6. Capture the Pal's own offensive statistics and Pal-specific modifiers in its own `OffensiveSnapshot`, binding it to the immutable owner-stat snapshot/result.
7. Schedule the action's impacts.

The owner ATK contribution is applied exactly once in step 4. It is not reapplied in the Pal coefficient, Pal damage multiplier or Damage Calculator.

### 6.2 Impact resolution

At each impact:
- use the Pal action's immutable `OffensiveSnapshot`;
- obtain owner `final_attack` through the immutable owner-stat snapshot/result referenced by that Pal snapshot;
- use the Pal's own captured damage coefficient and eligible Pal-specific offensive modifiers;
- resolve target DEF, resistance, immunity and shields dynamically at impact under the existing contracts;
- do not query mutable live owner ATK;
- do not recalculate or mutate either snapshot.

Multiple impacts belonging to the same Pal action share the same owner-stat dependency reference. A separately engaged child action captures its own Pal snapshot and owner-stat dependency.

### 6.3 Cache contract

A candidate cache key is:

```text
OwnerStatResolutionCacheKey
├── CombatScope
├── StatSubjectActorId
├── ActionSourceActorId
├── ActionOwnerActorId
├── ActionKind
├── ResolutionPurpose
├── TargetStatId
├── OwnerStatRevision
├── ModifierSetRevision
└── ConfigurationVersion
```

This is a conceptual key, not an approved data schema.

The `ActionId` identifies the consuming Pal action and belongs to its `OffensiveSnapshot`; it need not be part of the effective-stat cache key if the complete context and all relevant revisions are identical. Each action still receives its own `OffensiveSnapshotId`.

### 6.4 Revision and invalidation rules

A new owner-stat resolution is required when any dependency that can change the effective owner `final_attack` changes, including:
- owner base-stat or permanent contribution revision;
- temporary owner ATK contributions;
- active Family Brawl streak tier / modifier contribution revision;
- the applicable modifier configuration version;
- any context dimension that changes modifier eligibility.

The exact revision ownership and increment semantics must be aligned with the Character Stats Engine and Modifier Engine. This audit does not prescribe a storage technology or revision-number implementation.

A cache invalidation may cause a future Pal action to resolve a new owner-stat snapshot/result. It must never rewrite a previously captured Pal `OffensiveSnapshot` or its referenced owner-stat snapshot.

---

## 7. Required acceptance scenarios

These are proposed documentary acceptance cases. They have not been implemented or executed.

| ID | Scenario | Required result |
|---|---|---|
| OATK-SNAP-001 | Family Brawl ATK debuff is active before a Pal basic attack engages | Owner `final_attack` reference includes the active tier exactly once |
| OATK-SNAP-002 | Owner ATK changes after Pal engagement but before delayed impact | Existing impact uses the original referenced owner-stat snapshot |
| OATK-SNAP-003 | A new Pal attack engages after the owner ATK change | New action references the newly resolved owner-stat state |
| OATK-SNAP-004 | One Pal action creates multiple projectiles/impacts | All impacts use the same Pal snapshot and owner-stat dependency |
| OATK-SNAP-005 | A Pal combo child engages after its parent action | Child captures its own snapshot and owner-stat dependency at child engagement |
| OATK-SNAP-006 | Owner ATK changes between parent and combo-child engagement | Parent retains its old reference; child resolves the new owner state |
| OATK-SNAP-007 | Same owner resolves `PLAYER_OFFENSE` and `PAL_OWNER_ATTACK_REFERENCE` | Cache isolation prevents cross-purpose reuse |
| OATK-SNAP-008 | Two different Pal source actors use the same owner | Context identity prevents accidental source-actor cache collision |
| OATK-SNAP-009 | Family Brawl tier changes between successive duels | Future Pal actions use the new tier; old snapshots remain unchanged |
| OATK-SNAP-010 | Owner `attack_bonus` is already incorporated in `final_attack` | It is not applied a second time in Pal damage |
| OATK-SNAP-011 | Family Brawl ATK debuff is active | It does not additionally reduce the Pal coefficient or Pal-specific damage multiplier |
| OATK-SNAP-012 | Target DEF/resistance/shield changes after Pal engagement | Current target defensive state is used at impact |
| OATK-SNAP-013 | Two actions have identical full context and revisions | Cache reuse is permitted only if the resolved immutable result is identical |
| OATK-SNAP-014 | Owner dies after a Pal action has been committed | Existing D.13.6 owner-death cancellation policy applies; no snapshot is rewritten |

No C# or NUnit test has been executed.

---

## 8. Open engineering questions

The cross-document audit narrows the remaining questions to:

1. Define the minimal stable immutable result identity and lifecycle for the already-approved Character Stats Engine `Stat Snapshot` component. D.7 validates the component architecturally, but the reviewed D.7/D.13.1–D.13.6 text does not specify a separately referenceable owner-stat result.
2. What concrete schema form should represent the approved immutable owner-stat dependency: a dedicated reference field or a generic immutable dependency collection?
3. Which existing revision fields represent the owner-stat revision and eligible modifier-set revision, and which belong to the Pal source actor?
4. Does the current snapshot hash contract include external immutable dependency identities/content, or must this be specified?
5. What is the exact lifecycle/retention boundary for an owner-stat snapshot referenced by delayed Pal impacts and historical combat traces?
6. Which canonical D.7/D.13.5/D.13.6 clauses require amendment to reflect the approved dependency binding, and what is the smallest consistent schema change?

These questions must be resolved before approving a concrete schema or implementing the integration.

---

## 9. Audit conclusion and owner-review boundary

### Conclusions supported by existing contracts

- The owner `final_attack` is a Pal damage dependency under D.7.
- The Family Brawl ATK contribution is eligible in `PAL_OWNER_ATTACK_REFERENCE` under MOD-FB-004.
- The owner ATK dependency is resolved at each Pal action's engagement/snapshot boundary by applying the existing D.13.5/D.13.6 action snapshot sequence.
- A later owner-stat change affects future Pal actions only.
- Existing Pal action snapshots and their owner-stat dependencies must remain immutable.
- The current canonical snapshot schema does not explicitly define the owner-stat dependency identity/reference.

### Approved architecture — MOD-FB-005

The owner approved **Option B — reference an immutable owner-stat snapshot/result** from the Pal `OffensiveSnapshot`, with contextual cache isolation and explicit owner-stat revision provenance. The approval is recorded in [MOD-FB-005](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md).

The detailed technical work is tracked in [FB-PAL-ATK-TECH-001](TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md). The exact field name, dependency type, schema location, revision ownership, hash composition, failure policy and retention lifecycle remain pending. No concrete snapshot field name or serialized schema is approved.

### Status

- Cross-document architecture audit: `architecture_approved`.
- Capture timing: constrained by existing D.13.5/D.13.6 engagement snapshot contracts.
- Immutable owner-stat dependency-reference architecture: `approved` by MOD-FB-005.
- Concrete reference schema, field name and revision ownership: `technical_specification_pending`.
- Cache-key representation, hash composition, failure policy and retention details: `technical_specification_pending`.
- Canonical GDD v1.3.0: unchanged.
- Implementation: `not_started`.
- Tests: `not_executed`.

---

## 10. Source documents

### Canonical GDD v1.3.0 on `main`

1. [D.7 — Character and Acolyte statistics](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/07_dictionnaire_des_caracteristiques.md), especially the owner `final_attack` dependency and snapshot-consumption rule.
2. [D.9 — Acolyte model and combat](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md), especially the base-damage formula and owner-stat dependency.
3. [D.13 — Shared Combat Engine contracts](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md), especially ratified MOD/PAL contract summaries.
4. [D.13.1–D.13.6 detailed specifications](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md), especially D.13.1 action identity, D.13.5 sections 9–11 and D.13.6 Pal action/snapshot integration.

### Approved working decisions

5. [MOD-FB-003 — Contextual stat resolution](../../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-003_CONTEXTUAL_STAT_RESOLUTION_APPROVED.md).
6. [MOD-FB-004 — Pal owner-ATK debuff inheritance](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-004_PAL_OWNER_ATK_DEBUFF_INHERITANCE_APPROVED.md).
7. [MOD-FB-005 — Immutable owner-stat snapshot dependency](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md).
8. [FB-PAL-ATK-TECH-001 — Technical specification draft](TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md).
9. [Family Brawl Pal ATK interaction audit](AUDIT_FAMILY_BRAWL_PAL_ATK_INTERACTION_DRAFT.md).

All canonical references above remain on `main`; working decisions, audits and the technical specification remain on `docs/sys-002-family-brawl-pal-atk`.
