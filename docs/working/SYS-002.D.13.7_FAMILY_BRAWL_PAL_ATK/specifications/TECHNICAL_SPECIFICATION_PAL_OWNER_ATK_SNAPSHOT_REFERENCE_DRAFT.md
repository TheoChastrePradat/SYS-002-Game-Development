# SYS-002.D.13.7 — Pal Owner ATK Snapshot Reference
## Technical specification of the approved immutable dependency architecture

**Specification ID:** FB-PAL-ATK-TECH-001  
**Version:** 0.5.0  
**Reference date:** 17 December 2026  
**Scope:** SYS-002 V1 — Family Brawl / Pal damage  
**Architecture decision:** MOD-FB-005 — approved 17 December 2026  
**Schema decision:** MOD-FB-006 — approved 17 December 2026  
**Specification status:** architecture_approved; schema_approved; implementation_details_pending  
**Implementation:** not_started  
**Tests:** not_executed

---

## 1. Purpose and scope

This specification translates MOD-FB-005 into an implementable technical contract for the owner final_attack dependency consumed by Pal damage.

It covers:
- resolution of owner final_attack under PAL_OWNER_ATTACK_REFERENCE;
- binding the exact immutable owner-stat snapshot/result to each Pal action OffensiveSnapshot;
- action engagement and impact-time consumption;
- owner-stat revision provenance;
- contextual cache identity and invalidation;
- deterministic traceability and reference lifetime;
- acceptance scenarios required before implementation.

It does not redefine the Pal damage formula, Pal coefficients, target-defense timing, Pal scheduling, Family Brawl streak calibration or the general Character Stats / Modifier Engine architecture.

This document records the architecture approved by MOD-FB-005 and the concrete semantic schema approved by MOD-FB-006. Implementation-level typing, revision mapping, cache encoding, hash, retention and failure details remain pending.

## 2. Authoritative constraints

### 2.1 D.7 — character snapshots remain authoritative

The Pal damage calculator consumes character snapshots. It must not maintain an independent, persistent copy of the owner's ATK.

D.7 marks the **Stat Snapshot** component of the Character Stats Engine as architecturally validated. However, the reviewed canonical D.7 and D.13.1–D.13.6 documents do not define a standalone immutable character-stat snapshot identity, its concrete data contract or its retention lifecycle. D.13.5 defines an OffensiveSnapshot with SnapshotId, ActorStatRevision and ModifierSetRevision, but does not define a separately referenceable owner-stat snapshot. This is a specification gap in the existing Stat Snapshot component, not evidence that a second Pal-specific statistics system is needed.

The base-damage dependency remains:

\[
D_{\mathrm{base}} =
Owner.final\_attack \times Pal.damage\_coefficient(level)
\]

attack_bonus is already incorporated in final_attack; it must not be applied again.

### 2.2 D.13.5 — action snapshot timing

The existing sequence remains:
1. atomically commit the action;
2. install activation effects;
3. calculate effective offensive statistics;
4. create the immutable offensive snapshot;
5. schedule impacts.

An existing offensive snapshot is never modified. A later stat/modifier change affects future resolutions only.

### 2.3 D.13.6 — Pal identity and child actions

- The Pal is the autonomous action source.
- The owner remains the immutable owner relationship for that Pal actor during combat.
- A Pal basic attack captures its own offensive snapshot before impact scheduling.
- A Pal combo is a child action and captures its own snapshot at its own engagement.
- Pal impacts use Pal offensive statistics/snapshot and current target defensive state.
- Owner death continues to cancel pending Pal operations under the existing lifecycle rules.

### 2.4 MOD-FB-003 / MOD-FB-004 / MOD-FB-005 / MOD-FB-006

- MOD-FB-003 defines the five-dimensional StatResolutionContext and requires cache isolation across contexts that can change eligible contributions.
- MOD-FB-004 makes the Family Brawl ATK group eligible in the owner's PAL_OWNER_ATTACK_REFERENCE result, exactly once.
- MOD-FB-005 approves binding the exact immutable owner-stat snapshot/result to the Pal action's immutable offensive snapshot.
- MOD-FB-006 approves the generic StatSnapshot semantic schema and the dedicated OwnerStatSnapshotId field on the Pal OffensiveSnapshot.

## 3. Approved data contract

The schema and reference shape in this section are approved by MOD-FB-006. They formalize the existing Character Stats Engine Stat Snapshot component and do not create a Pal-specific statistics store.

### 3.1 Generic StatSnapshot

The Character Stats Engine shall materialize a generic immutable StatSnapshot with the following semantic fields:

| Field | Normative meaning |
|---|---|
| StatSnapshotId | Stable, unambiguous identity of this immutable resolved-stat result within its retention domain |
| CombatId | Combat/runtime scope in which the result was resolved |
| StatSubjectActorId | Actor whose statistics are resolved; the Pal owner for this dependency |
| ActionSourceActorId | Actual actor originating the action; the Pal for this dependency |
| ActionOwnerActorId | Logical owner of the action source; the Pal owner for this dependency |
| ActionKind | Exact existing canonical action kind associated with the resolution |
| ResolutionPurpose | Existing approved resolution purpose; PAL_OWNER_ATTACK_REFERENCE for this dependency |
| CapturedAtUs | Timestamp, in microseconds, at which this immutable stat result was materialized |
| SubjectStatRevision | Revision of the source-stat state belonging to StatSubjectActorId |
| EligibleModifierSetRevision | Revision identifying the modifier contribution set eligible under the complete resolution context |
| ConfigurationVersion | Applicable combat configuration version used for the resolution |
| ResolvedStatistics | Immutable mapping of canonical statistic identifiers to their resolved effective values |
| SnapshotHash | Reproducibility/integrity digest over canonicalized result and provenance, excluding the hash field itself |

For a Pal owner-ATK dependency, ResolvedStatistics must contain the resolved final_attack value. The generic result may contain other explicitly requested/resolved statistics, but no unlisted statistic may be inferred from it.

StatSnapshot is a generic Character Stats Engine result. It is not a Pal-specific data type, a Pal runtime-profile field or a second statistics authority.

CapturedAtUs records when the immutable StatSnapshot result was materialized. The Pal OffensiveSnapshot CapturedAtUs continues to record the Pal action's own engagement time. If an equivalent immutable StatSnapshot is safely reused from cache, its original CapturedAtUs remains unchanged; the consuming Pal OffensiveSnapshot still records the later action engagement.

The field names and semantic meanings are normative. Concrete value types, identifier encoding, serialization format, canonical ordering and hash algorithm remain implementation details to be specified.

### 3.2 Dedicated Pal OffensiveSnapshot reference

The Pal OffensiveSnapshot shall contain a dedicated OwnerStatSnapshotId field.

Presence contract:
- Required whenever the Pal action's approved damage formula consumes the owner's effective final_attack.
- Absent when the Pal action's approved damage formula does not consume the owner's effective final_attack.
- The value identifies the exact StatSnapshot.StatSnapshotId used for that action.
- It stores an immutable reference, not a mutable OwnerActorId lookup or a copied ATK scalar.

A generic dependency-reference collection is not adopted for this scope. The dedicated field is the approved minimal contract.

The Pal OffensiveSnapshot continues to own the Pal action identity, Pal source identity, Pal offensive values, Pal coefficients and the Pal source actor's own revision provenance. Its ActorStatRevision / EffectiveStatRevision and ModifierSetRevision must not be overloaded to describe the owner. The referenced StatSnapshot carries the owner's SubjectStatRevision and EligibleModifierSetRevision.

The generic StatSnapshot may be reused by multiple Pal actions only when the complete contextual identity and all relevant source revisions/inputs are equivalent. Each Pal action still captures its own OffensiveSnapshot and binds its own OwnerStatSnapshotId reference at its own engagement boundary.

## 4. Resolution and capture sequence

For every Pal offensive action whose damage formula consumes owner final_attack:

1. **Eligibility and action preparation:** validate the Pal action under D.13.6. The owner must still satisfy the lifecycle conditions that permit the action.
2. **Atomic action commit:** commit the Pal action under the existing action lifecycle.
3. **Activation effects:** install applicable effects that belong to the action's activation sequence.
4. **Build stat context:** construct the existing StatResolutionContext:
   - subject: Pal owner;
   - source: actual Pal actor;
   - action owner: Pal owner;
   - action kind: exact engaged Pal action;
   - purpose: PAL_OWNER_ATTACK_REFERENCE.
5. **Resolve owner ATK:** ask the Character Stats / Modifier Engine to resolve the owner's effective final_attack using that context.
6. **Obtain immutable result:** obtain the immutable owner-stat snapshot/result corresponding to the exact context and source revisions. Reuse is allowed only if the full contextual identity and every relevant revision match.
7. **Capture Pal offensive snapshot:** capture the Pal's own offensive statistics and bind the owner-stat snapshot/result reference to this Pal action snapshot.
8. **Schedule impacts:** only after the action snapshot and its owner-stat dependency are available may the action's impacts be scheduled.

This sequence does not move owner-stat resolution to combat initialization, Pal deployment or impact time.

### 4.1 Action-kind scope

The dependency is required only for a Pal offensive action whose approved damage formula consumes owner final_attack.

At minimum, the documented basic-attack and combo paths must be covered when their damage formulas use that dependency. A Pal skill is covered only if its approved formula consumes owner final_attack; this specification does not assume that every Pal skill does so.

### 4.2 Parent and child actions

A parent Pal action and a child Pal combo action have separate action identities and separate offensive snapshots.

The child resolves its own owner-stat dependency at the child's engagement boundary. If the owner-stat state changed between parent and child engagement:
- the parent retains its original immutable reference;
- the child resolves and binds the newer owner-stat result.

A child action must not inherit the parent's owner-stat reference merely because it shares a causal chain.

## 5. Impact-time contract

At every impact of a Pal action:

- read the Pal action's immutable OffensiveSnapshot;
- obtain owner final_attack through the immutable owner-stat reference bound to that snapshot;
- use the Pal offensive values and Pal-specific coefficients captured for that action;
- resolve target DEF, resistance, immunity and shields dynamically at impact;
- do not query mutable live owner state;
- do not re-run owner stat resolution;
- do not mutate either snapshot;
- do not apply the Family Brawl ATK contribution a second time.

All impacts of one action share the same owner-stat dependency. A new action captures a new dependency reference, even if a cache allows the immutable owner-stat result itself to be reused.

## 6. Contextual cache contract

### 6.1 Semantic cache identity

The cache identity for the owner-stat result must distinguish:

| Dimension | Reason |
|---|---|
| Combat/runtime scope or equivalent actor namespace | Prevent cross-combat and actor-identity collisions |
| StatSubjectActorId | Identifies the owner whose statistic is resolved |
| ActionSourceActorId | Distinguishes the actual Pal source |
| ActionOwnerActorId | Preserves logical ownership |
| ActionKind | Preserves action-specific eligibility |
| ResolutionPurpose | Separates PAL_OWNER_ATTACK_REFERENCE from PLAYER_OFFENSE |
| Target statistic (final_attack) | Prevents reuse for another statistic |
| Owner-stat revision | Identifies the owner's source-stat state |
| Eligible modifier-set revision | Identifies the contribution set and values |
| Configuration version | Identifies the applicable rules/configuration |

This is a semantic cache contract, not an approved serialized cache-key schema.

### 6.2 Action identity and safe reuse

The consuming ActionId always belongs to the Pal OffensiveSnapshot.

It need not be part of the underlying effective-stat cache key if:
- every context dimension is identical;
- all source and modifier revisions are identical;
- any action-specific activation effects are represented in the cache identity or relevant revision;
- the resulting immutable owner-stat snapshot/result is byte-for-byte or semantically identical under the canonical serialization contract.

If those conditions cannot be proven, cache reuse is not permitted.

### 6.3 Invalidation

A new owner-stat resolution is required when a dependency capable of changing effective owner final_attack changes, including:
- owner base-stat or permanent contribution revision;
- temporary owner ATK contribution state;
- active Family Brawl streak tier or modifier contribution revision;
- eligible modifier-set revision;
- applicable configuration version;
- any context dimension that changes eligibility.

Invalidation is forward-looking. It changes the result used by future Pal actions. It never rewrites an existing owner-stat snapshot/result or any Pal OffensiveSnapshot that references it.

### 6.4 Cross-purpose isolation

A result resolved under PLAYER_OFFENSE must not be reused under PAL_OWNER_ATTACK_REFERENCE when the eligible contribution sets differ.

The Family Brawl ATK group is eligible in PAL_OWNER_ATTACK_REFERENCE under MOD-FB-004. It remains a single contribution in the owner-stat result; it is not also added as a direct Pal-source modifier or a Pal coefficient/multiplier penalty.

## 7. Revision and provenance contract

The implementation must distinguish at least:
- Pal source actor stat revision;
- owner character stat revision;
- eligible modifier-set revision;
- applicable configuration version;
- contextual resolution identity.

The owner-stat reference must identify the exact immutable result used by the Pal action. It is not sufficient to store only OwnerActorId, because the owner actor's mutable current state does not identify a historical value.

It is not sufficient to store only the Pal EffectiveStatRevision, because that revision belongs to the Pal actor's effective state.

The exact revision owners, increment semantics and mapping to existing Character Stats / Modifier Engine revisions remain pending technical integration.

## 8. Deterministic replay and reference lifetime

### 8.1 Reproducibility

A combat trace must preserve enough information to identify the exact owner-stat dependency used by each Pal action.

The immutable dependency identity and its version/provenance must participate in the reproducibility contract. The exact SnapshotHash composition and canonical serialization of external dependency references remain pending.

A hash is a verification mechanism; it is not a substitute for the referenced statistic or its source snapshot.

### 8.2 Lifetime

The owner-stat snapshot/result must remain resolvable while any scheduled or in-flight impact can consume it.

If historical replay/audit requires the value after combat resolution, the trace must preserve either:
- the immutable referenced result for the applicable trace-retention period; or
- an equivalent self-contained immutable representation containing the resolved value and its provenance.

The exact post-combat retention period and storage lifecycle remain pending.

### 8.3 Missing or unavailable reference

The implementation must never silently replace a missing historical reference with the owner's current live final_attack.

The exact transaction/failure policy for an unavailable reference must be specified before implementation. At minimum, the action must not schedule an impact that would resolve against an unproven or mutable substitute.

## 9. Formula and anti-duplication

The base-damage dependency remains:

\[
D_{\mathrm{base}} =
Owner.final\_attack_{\mathrm{referenced}} \times
Pal.damage\_coefficient(level)
\]

The Family Brawl ATK contribution is included once in the context-resolved owner final_attack under MOD-FB-004.

The following are prohibited:
- applying the same Family Brawl ATK contribution directly to Pal source statistics;
- reducing the Pal damage coefficient with the same contribution;
- reducing the Pal-specific damage multiplier with the same contribution;
- adding a separate Pal damage penalty for the same debuff;
- applying attack_bonus again after it has already been incorporated in final_attack.

## 10. Acceptance scenarios

These are documentary acceptance criteria. No implementation or test execution is claimed.

| ID | Scenario | Required result |
|---|---|---|
| OATK-REF-001 | Pal basic attack engages while Family Brawl ATK debuff is active | Owner result uses PAL_OWNER_ATTACK_REFERENCE and includes the active contribution exactly once |
| OATK-REF-002 | Owner ATK changes after Pal engagement but before delayed impact | Existing impact consumes the original immutable owner-stat reference |
| OATK-REF-003 | A new Pal attack engages after owner ATK changes | New action binds the newly resolved owner-stat result |
| OATK-REF-004 | Parent Pal action creates multiple impacts | Every impact consumes the same Pal snapshot and owner-stat reference |
| OATK-REF-005 | Pal combo child engages after its parent | Child captures its own Pal snapshot and owner-stat reference |
| OATK-REF-006 | Owner ATK changes between parent and child engagement | Parent keeps the old reference; child resolves the new state |
| OATK-REF-007 | Same owner resolves PLAYER_OFFENSE and PAL_OWNER_ATTACK_REFERENCE | Cache isolation prevents invalid cross-purpose reuse |
| OATK-REF-008 | Two Pals share one owner | Source-actor context prevents accidental cache collision |
| OATK-REF-009 | Two actions have identical full context and source revisions | Cache reuse is allowed only when the immutable result is equivalent |
| OATK-REF-010 | Family Brawl streak tier changes | Future actions use the new result; existing references remain unchanged |
| OATK-REF-011 | Owner attack_bonus is already included in final_attack | No second application occurs in Pal damage |
| OATK-REF-012 | Family Brawl ATK debuff is active | No second reduction is applied to Pal coefficient or Pal-specific multiplier |
| OATK-REF-013 | Target DEF/resistance/shield changes after Pal engagement | Current target defensive state is used at impact |
| OATK-REF-014 | Delayed impact is still pending | Referenced owner-stat result remains available |
| OATK-REF-015 | Historical combat trace is retained | Trace identifies the exact owner-stat dependency and its provenance |
| OATK-REF-016 | Owner reaches DEATH_PENDING | Existing D.13.6 cancellation rules apply; the reference does not authorize canceled impacts |
| OATK-REF-017 | Referenced owner-stat snapshot is unavailable | No silent live-owner-stat fallback occurs |
| OATK-REF-018 | Pal runtime profile is inspected | No independent persistent owner-ATK copy is maintained |
| OATK-REF-019 | Owner stat revision changes but Pal stat revision does not | Owner dependency is refreshed for future Pal actions without changing Pal source revision |
| OATK-REF-020 | Owner and Pal stat revisions both change | Each revision remains separately identifiable in the captured dependency provenance |

## 11. Remaining technical decisions

The schema field names, semantic meanings, generic result type and dedicated Pal reference field are approved by MOD-FB-006. The following implementation/integration details remain unresolved:

1. Concrete language-level value types, nullability representation and serialization encoding for each approved field.
2. Whether StatSnapshotId is generated, content-addressed or otherwise encoded; stable, unambiguous identity is required, but the identifier mechanism is not selected.
3. Revision ownership and increment semantics are proposed, but not approved, in [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md).
4. Exact ConfigurationVersion mapping to the existing configuration snapshot/version model.
5. The semantic cache-identity and invalidation model is proposed, but not approved, in [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md); exact cache-key serialization and action-activation input encoding remain pending.
6. Canonical serialization ordering and exact SnapshotHash algorithm/composition, including the dependency reference in the Pal OffensiveSnapshot hash.
7. Post-combat retention, garbage collection and historical trace retention policy for referenced StatSnapshot results.
8. Transaction/failure behavior when a stat result cannot be resolved or its reference is unavailable.
9. The list of Pal skill definitions, if any, whose approved formulas consume owner final_attack.
10. The time-source and monotonicity contract for CapturedAtUs, if not already supplied by the shared combat timestamp contract.

These details must be resolved through the existing Character Stats / Modifier / Snapshot contracts. This specification does not create a parallel statistics engine.

## 12. Status and implementation boundary

- Architecture Option B: approved by MOD-FB-005.
- Owner ATK capture timing: governed by the existing D.13.5/D.13.6 engagement snapshot sequence.
- Immutable owner-stat dependency binding: approved.
- Generic StatSnapshot semantic schema: approved by MOD-FB-006.
- Dedicated OwnerStatSnapshotId field and conditional presence rule: approved by MOD-FB-006.
- Concrete language types/serialization: pending.
- Revision ownership and semantic invalidation: draft, not owner-approved in FB-PAL-ATK-TECH-002 v0.1.0.
- Concrete cache-key encoding and action-activation input serialization: pending.
- Hash, retention and failure policy: pending.
- Implementation: not_started.
- Tests: not_executed.
- Canonical GDD v1.3.0: unchanged.

## 13. Source documents

### Canonical GDD v1.3.0 on main

1. D.7 — Character and Acolyte statistics.
2. D.9 — Acolyte model and combat.
3. D.13.5 — Offensive Snapshot Contract, especially §§9–11.
4. D.13.6 — Pal Combat Integration, especially Pal stat resolution, action snapshots, owner identity and lifecycle.

### Approved working decisions and audits

5. MOD-FB-003 — Contextual stat resolution.
6. MOD-FB-004 — Pal owner-ATK debuff inheritance.
7. MOD-FB-005 — Immutable owner-stat snapshot dependency.
8. MOD-FB-006 — Generic StatSnapshot schema and dedicated Pal reference.
9. FB-PAL-ATK-AUD-001 — Family Brawl Pal ATK interaction audit.
10. FB-PAL-ATK-AUD-002 — Owner ATK snapshot contract audit.
11. FB-PAL-ATK-TECH-001 v0.5.0 — Pal owner-ATK snapshot reference.
12. FB-PAL-ATK-TECH-002 v0.1.0 — revision ownership and cache invalidation proposal (draft, not owner-approved).
