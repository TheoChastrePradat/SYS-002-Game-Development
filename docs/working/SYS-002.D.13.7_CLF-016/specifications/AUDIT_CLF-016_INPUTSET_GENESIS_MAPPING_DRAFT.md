# CLF-016 · InitialState to GENESIS

- **Audit** CLF-016-IS-AUD-001 · IS-AUD-019 and IS-AUD-020 · draft 0.5 · 18 December 2026
- **Status** `under_audit` · [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) approved for phase states and strict GENESIS only · [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) approved for the single-source rule only
- **Implementation** `not_started` · **Tests** `not_executed`

**Review guide** · [Collection matrix](#21-collection-matrix) · [Queue checks](#72-bidirectional-check) · [Ordering rule](#74-evidence-for-the-ordering-key) · [Phase states](#81-what-the-owner-already-approved) · [Approved GENESIS](#82-strict-pre-execution-genesis) · [GENESIS checks](#9-remaining-genesis-equality-checks) · [Examples](#10-review-examples-and-disposition)

## 1. Review boundary

Can an independent reader reconstruct the exact initial combat and detect a different GENESIS checkpoint using only the captured inputs and their verified dependencies?

**Finding.** The eleven collections in [InputSet §3.1](PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) have counterparts in [CombatCheckpoint §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). The twelfth checkpoint collection, `OperationStates`, comes from the sibling `InitialScheduledOperations`. This accounts for every collection name. It does not establish field-level equivalence. In particular, the drafts leave the source of base stats, non-Pal cadence, resource and cooldown slots, tick phase, revisions and extension identities underspecified.

| Evidence | What it establishes |
|---|---|
| [GDD chapter 13](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) and [D.13.1–D.13.6 annex](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) | Ratified functional contracts and their detailed shapes. Section numbers below refer to that annex. An illustrative shape alone does not approve an adapter. |
| [D.13.7 decisions](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) | In particular CLF-012 to CLF-015 on Pal availability, causal closure, instance scope and effect lifetime. |
| [CP-DEC-01 to 08](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) and [CP-AUD-002 to 009, CP-INV-013 to 025](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) | Approved checkpoint requirements. Checkpoint draft 0.3 still awaits coherence review. |
| [IS-DEC-009](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) and [parent audit §4.18](AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) | Initial-state closure and unique operation authority. Field adapters, cardinality and the GENESIS cursor remain outside this approval. |
| [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) | Three phase states and strict GENESIS initialization. The remaining ordering, clock, counter and reference bindings still require review. |
| [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) | One verifiable source for each component per operation category. Concrete bindings and special cases remain open. |
| [Recoverable Execution R05 and §8.4](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) | Restore requires verifiable inputs, versions, facts and an exact command prefix. A bad checkpoint alone does not establish abandonment. |

The field matrix was checkpointed in [d99da229](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/d99da22977db776f3716e5cf9ce099116824705a). The original working baseline is commit `3b860c018fbecbd8b09fd828c78e4a54f04e63dd`. The three GDD sources match `main` at `dcee5a201ae16281e770a9a5a5d0bf0df89590de` by blob identity. This revision tracks IS-DEC-010 and IS-DEC-011 in the working drafts. No release or migration is authorized.

## 2. Equality and authority

The matrices contain **review criteria**. Explicitly approved rules are identified by their decision records. Named fields follow their source records. Proposed slots are described in words where the GDD supplies behavior without a concrete record. No new field name, optionality, ordering encoding or initialization default is ratified here.

- **B** means authoritative logical body in the immutable input. **R** means exact immutable reference. **P** means a projection checked against the authority. **C** means a reconstructible cache with no independent authority. An input body becomes a projection in GENESIS.
- `I` denotes `InputSet`, `S` its `InitialState`, `G` the GENESIS checkpoint and `T` its `StateSnapshot`. For a row with matching collection names, map `S.<name>` to `T.<name>`. The fields named in its detailed rows map one for one unless an adapter is stated.
- Within one `CombatId`, compare the full typed key set in both directions, including cardinality. Detect duplicates **before** indexing. Compare each scalar, exact unit, optional presence bit, nested key and ordered sequence. Reject missing or additional bodies, reordered semantic sequences and mismatched references even if counts or aggregate totals match. For unordered registries the candidate order is the declared typed key. Its canonical byte representation remains open.
- `?` follows source optionality. Absent means the corresponding fact does not exist. Zero, an empty ID, a live lookup or an empty list cannot replace missing evidence. The proposal uses explicit collections, including empty ones. [IS-DEC-009](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) explicitly requires this for the empty causal queue.
- Walk all required edges transitively. Every runtime edge resolves exactly once in the same combat and role, including required inactive records. Preserve referenced tombstones without granting eligibility. Enforce acyclicity on ownership, causal ancestry, dynamic dependencies and immutable manifests separately. An inverse index such as actor ↔ effect is a consistency check, not an ancestry cycle.
- Verify the [configuration](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-002_CONFIGURATION_SNAPSHOT_REFERENCE_APPROVED.md) and [policy](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-006_MODE_POLICY_ARTIFACT_REFERENCE_APPROVED.md) roots separately. Verify each [manifest](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-007_IMMUTABLE_DEPENDENCY_MANIFEST_APPROVED.md) recursively, including explicit empty dependency lists, canonical `DependencyKey` order, shared identity/hash consistency and [retention](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-008_NO_DANGLING_ARTIFACT_RETENTION_APPROVED.md). Pin definitions, profile versions and actor-specific values. Never infer a saved loadout from a live entity ID.

### 2.1 Collection matrix

| Source → same name in T unless shown | Kind | Key within combat and proposed membership | Evidence |
|---|---|---|---|
| `S.ActorStates` | B + R, P, C | `ActorId` for each required actor, including deployed Pals and referenced tombstones | D.13.1.1, D.13.6.1 |
| `S.ActionStates` | B + P, R | `ActionId` for each required action and its causal ancestors | D.13.1.2, D.13.2 |
| `S.ResourceStates` | B | actor + resource definition + slot where repeated, one current balance per enabled pool | LIFE-004–006, CP-AUD-004 |
| `S.CooldownStates` | B | actor + cooldown definition or shared group + slot where needed, one independent timer per key | CORE-011, LIFE-004 |
| `S.EffectInstances` | B + R, P | `EffectInstanceId`, independent of stack group and creating action | D.13.5.5–8, CLF-015 |
| `S.EffectTickSchedules` | B + P | effect + tick channel if multiple, one phase per active periodic channel | MOD-018, CP-INV-018 |
| `S.ShieldInstances` | B + R | `ShieldInstanceId`, one row per shield even at equal priority | D.13.4.7 |
| `S.ModifierContributions` | B + R, C | `ModifierInstanceId`, one source contribution per instance and revision in force | D.13.5.1–3 |
| `S.OffensiveSnapshots` | R | `SnapshotId` in the resolved body, one exact immutable binding per required snapshot | D.13.5.4, CP-INV-017 |
| `S.PalAttackScheduleStates` | B + P | `PalActorId`, one current cycle for each active Pal, with `AttackCycleId` preserved | D.13.6.3, PAL-003 |
| `S.DomainExtensionStates` | B + R | type + schema-declared subject and instance key, one row per required instance | CP-AUD-004, CP-INV-025 |
| `I.InitialScheduledOperations` → `T.OperationStates` | B → P | `OperationId`, one complete body per key, never a body copied out of a queue | D.13.1.3, IS-INV-021 |

D.13.3 §1 requires `CombatActorRegistry`, `CombatActionRegistry` and `CombatEffectRegistry`. This mapping proposes indices over the verified bodies. They never own additional mutable copies. A record's schema version determines interpretation. Changing the version cannot make duplicate logical instances legitimate.

## 3. Actors, actions and mutable balances

### 3.1 CombatActor and PalCombatActor

| Source fields | GENESIS adapter and rejection condition |
|---|---|
| `CombatId`, `ActorId`, `ActorKind`, `TeamId`, `LifecycleState`, `Position` | Preserve scope, kind, team, exact life state and deterministic spatial data. A retained actor is not necessarily active, targetable or essential. Team and essential-set membership must be reproducible from captured data and pinned rules. |
| `OwnerActorId?`, `ClassId?`, `PalSlotId?`, `CapabilitySet` | A primary actor has no owner. A dependent actor needs a real acyclic owner. Require class and slot where applicable. Compare the full capability set before deciding which resources, actions or schedules are legal. |
| `SourceEntityId`, `ConfigurationSnapshotId` | Retain source identity separately from `ActorId`. Verify the configuration identity against the resolved root. No assumed equality between `ConfigurationSnapshotId` and `PayloadId` without a declared binding. |
| `EffectiveStatistics` | C. Rebuild from exact base values, contributions, revision inputs and pinned numeric rules. Check the reconstructed fingerprint per CP-AUD-004. **Missing binding.** The actor shape lacks an explicit base-value and revision binding for individual equipment, progression and other inputs. Capture or pin those inputs before treating the aggregate as a cache. |
| `ActiveEffectInstanceIds[]`, `ResourceState?`, `AttackScheduleState?` | P. Match the active effect index by target and the actor's exact resource slots and schedule by identity. No duplicate balances or timers. An actor without a capability cannot acquire it through an index. |
| Non-Pal `AttackScheduleState?` | **Missing binding.** The proposal lacks a generic schedule collection. Keep non-derivable progress, rate history needed for the current interval, readiness, locks, pauses, generation and operation binding in the actor-owned schedule where applicable. Do not default other actors to the Pal contract. |
| Pal `ActorKind`, `OwnerActorId`, `TeamId`, `PalSlotId`, `SourcePalInstanceId`, `PalDefinitionId`, `RaceTagIds[]` | Specialize the same actor with `PAL_ACTOR`. Verify owner, team, absolute active slot, unique deployed instance, correspondence to `SourceEntityId` and pinned definition. Resolve race tags from that exact profile. Exclude inactive inventory slots. |
| Pal `EffectiveStatRevision`, `AttackScheduleState`, `ActiveEffectInstanceIds[]`, `DeploymentEffectInstanceIds[]` | Preserve the revision and link to one schedule. Check active effects by recipient and deployment effects by origin and declared recipients. These sets can differ. The other shared actor fields use the rows above. |

The initial Pal profile grants no independent HP, death or essential-team role. Owner `DEATH_PENDING` blocks new Pal commitments and cancels remaining Pal work under CLF-012. A preserved record must not re-enable it.

**Configuration closure.** D.13.6.8 `PalCombatProfile` binds `PalDefinitionId`, `ProfileVersion`, `RaceTagIds[]`, `BaseCombatStatistics`, `BasicAttackProfileId`, `BaseAttackRate`, `TargetingProfileId`, `ComboProfileId?`, `PalSkillProfileIds[]`, `NativeDeploymentEffectIds[]`, `ActorCapabilityProfileId`, `OwnerDependencyPolicy`, `Provenance` and `ValidationStatus`. No implicit combo, race bonus or missing calibration. Validate deployment contributions before the first attack schedule. Do not apply them a second time on restore.

### 3.2 CombatAction and lifecycle evidence

| Source fields | GENESIS adapter and rejection condition |
|---|---|
| `CombatId`, `ActionId`, `RootActionId`, `ParentActionId?`, `ChildActionIds[]`, `TriggerEventId?` | Preserve the root across descendants. Verify immediate parent and reciprocal child edges, distinct child IDs and acyclic ancestry. A same-combat event reference cannot resolve into an empty GENESIS journal. |
| `ActorId`, `OwnerActorId?`, `ActionKind`, `OriginDefinitionId`, `ConfigurationVersion` | Resolve executor and applicable owner separately. Match action kind, exact definition, version and eligibility. Never use an owner's ID in place of a Pal executor. |
| `State`, `RequestedAtUs`, `CommittedAtUs?`, `CompletedAtUs?`, `CancellationReason?` | Preserve lifecycle and times only for reached boundaries. D.13.2.1 distinguishes `REQUESTED`, `REJECTED`, `COMMITTED`, `SCHEDULED`, `RESOLVING`, `RESOLVED` and `CANCELLED`. Check terminal state separately from `ActionCompletionOutcome`. A partial atomic resolution is never a capture point. |
| `TargetingContext`, `OffensiveSnapshotId?` | Capture selector, target, center, lock, fallback and captured targeting choices when applicable. Check the snapshot link in §5. No implicit retarget or speculative hit. |
| `ResourceCommitRecordIds[]`, `ScheduledOperationIds[]` | Resolve actual cost evidence and directly created operation IDs. Match the inverse `OriginActionId` for directly owned operations. Neither a child action nor an effect's later tick becomes another parent cost. |
| `ActionResolutionCounters` | Preserve `PlannedOperationCount`, `ExecutedOperationCount`, `SkippedOperationCount`, `CancelledOperationCount`, `PendingOperationCount`, `SuccessfulHitCount`, `FailedHitCount`, `PositiveDamageImpactCount`. Validate direct operations only. The last three counters describe outcomes. They cannot establish terminality alone. |

**Two closure gaps.** D.13.2 §9 expands §6 accounting to planned = executed + skipped + cancelled + stale + pending + executing. The short counter record lacks stale and executing fields. At an atomic boundary executing is zero. Retain stale accounting or prove it from retained evidence. Never fold it into skipped. The exact counter adapter remains open.

D.13.2 §15 `ActionCommitRecord` supplies `CommitId`, `ActionId`, `ActorId`, `CommittedAtUs`, `ResourceDeltas[]`, `CooldownChanges[]`, `ActivationEffectIds[]`, `OffensiveSnapshotId?`, `CreatedOperationIds[]`, `CombatConfigurationVersion` and `CommitOrdinal`. The draft supplies no target for resource-commit evidence and no proof that `ResourceCommitRecordIds[]` are `CommitId` values. A current balance cannot supply that history. No alias to `CommitSequence` or event ordinal is established.

**Boundary proposal.** Represent scheduled opening checks without pre-executing the action. An action requiring a prior commit, event or RNG decision of this combat would contradict the GENESIS boundary. Which pre-execution requests or imported facts are legal still needs an explicit rule, with typed provenance for any external fact. The mapping describes fields to preserve where eligible. It does not authorize importing another duel's actions.

### 3.3 ResourceStateSnapshot and CooldownStateSnapshot

D.13.2 §§7 and 15 specify changes to balances and deadlines. They do not give complete snapshot field lists. The following **adapter slots are proposed**, including their names in prose.

| Slot | Required content and closure |
|---|---|
| Resource identity and value | Actor, pool definition and optional disambiguating slot, exact current amount and unit. Preserve actual starting HP for health-bearing actors. Bind the base maximum, applicable bounds and revisions, or prove exact derivation under pinned rules. Zero is a value. A disabled pool has no implicit full balance. |
| Regeneration and suppression | Where applicable retain phase, fractional remainder, next eligibility, generation and pending operation reference. Resolve suppression from the responsible effect. A resource readiness tick and a combat-effect tick have distinct scheduling semantics. No catch-up by wall time. |
| Cooldown identity and status | Actor, definition or shared group, charge or slot if applicable, readiness, current generation and any non-derivable lock or charge count. Preserve exact logical deadline when scheduled and identify its readiness operation. If no timer is active, distinguish ready from disabled. |
| Deadline reconciliation | Compare owner, relevant definition, due time, kind and generation against the same authoritative operation. A reduced cooldown invalidates its old generation. Do not reapply a historical charge, refill or reduction. Rejection consumes no resource and starts no cooldown. |

[FB-DEC-03](../decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-03_HP_CARRY_OVER_APPROVED.md) carries the winner's remaining HP to the next duel in the same lane. Keep one generic starting balance. No inference about maximum-HP normalization, healing, shields, energy, cooldowns or effects. Prior-result provenance remains a separate audit.

## 4. Effects, tick schedules and shields

| Source fields | GENESIS adapter and rejection condition |
|---|---|
| D.13.5.5 `CombatEffectInstance` · `CombatId`, `EffectInstanceId`, `EffectDefinitionId`, `ConfigurationVersion` | Resolve exactly one definition at the pinned version and one runtime body. The D.13.2 §14.1 sketch is an earlier interface. Never materialize it as a second effect. |
| `SourceActorId`, `OwnerActorId`, `TargetActorId`, `OriginActionId?` | Validate each role independently, including persistent effects with a finished source action. The detailed record lists an owner without `?`, while primary actors have none. Require a role binding defined by the mechanic. Neither self-ownership nor a null owner follows automatically. |
| `AppliedAtUs`, `RefreshedAtUs?`, `ExpirationTimeUs?`, `EffectGeneration`, `EffectState` | Preserve application, real refresh if any, finite expiry if any, active generation and exact state. Eligibility is half-open. Keep pending expiry work distinct from current eligibility. Terminal effects never regain executable ticks. |
| `StackKey`, `RefreshPolicy`, `MagnitudePolicy`, `TickPolicy?`, `ModifierInstanceIds[]` | Resolve scope, stack group, exact policy and all bound contributions. For `UNIQUE_SOURCE_REFRESH` verify target, definition, source scope and stack group. A refresh does not create an extra source. |
| `SourceDeathPolicy`, `OwnerDeathPolicy`, `TargetDeathPolicy` | Check every applicable role and end-of-combat policy under CLF-015. Missing required policy fails closure. Never erase effects needed by admitted reactions. |
| Early `StartTimeUs`, `Generation`, `LifecycleState`, `PersistencePolicy` | Map the first three to `AppliedAtUs`, `EffectGeneration`, `EffectState` only with evidence of equivalent meaning. A generic persistence value cannot supply the three independent death policies. |
| Capability, trigger and charge state | Preserve non-derivable eligibility windows, remaining charges, consumption and deduplication state if applicable, keyed to the effect or typed extension. A list of numeric modifiers cannot prove that a charge is armed. No activation or consumption is performed during projection. |

**Tick adapter.** D.13.5 §14.4, CP-INV-018 and data-schema §3.2 require the policy version, exact tick phase, current generation, last committed tick ordinal where one exists and next logical due time. Bind each schedule to its effect and channel. Preserve the phase anchor or an equivalent lossless representation. A missing prior tick is absence, never an invented ordinal. GENESIS has no committed tick of this combat. Check the scheduled tick's ID, origin, generation, phase and time against the same available body. If the policy reschedules a channel independently of expiry, pin the generation relationship instead of assuming numerical identity. An active periodic effect with no further eligible tick before expiry needs an explicit representation. Refresh preserves tick phase unless the profile specifies a restart. No retroactive tick or extra operation is created.

**Shield adapter.** D.13.4.7 `ShieldInstance` maps as follows.

| Fields | Check |
|---|---|
| `ShieldInstanceId`, `SourceActorId`, `OriginEffectInstanceId`, `TargetActorId` | One distinct instance, existing source and recipient, exact originating effect. Preserve the shield even when another shares its source. |
| `RemainingCapacity`, `AbsorptionPriority`, `AppliedAtUs` | Preserve current capacity separately from HP. Verify the versioned order of eligible shields by priority, oldest application, then shield ID. Total capacity is insufficient. |
| `BreakPolicy`, `EligibleDamageProfiles[]`, `ExpirationTimeUs?`, `Generation`, `LifecycleState` | Verify the policies, current generation and lifecycle. Link finite expiry to the responsible operation, including effect-owned expiry where applicable. Never schedule an additional expiry simply because both records mention it. |

## 5. Contributions and offensive snapshots

| Source fields | GENESIS adapter and rejection condition |
|---|---|
| D.13.5.1 `ModifierContribution` · `ModifierInstanceId`, `ModifierDefinitionId`, `ConfigurationVersion` | Restore the same instance and pinned definition. Resolve `SourceActorId`, `OwnerActorId`, `TargetActorId`, `OriginActionId?` and `OriginEffectInstanceId?` separately. Required owner semantics for primary-origin records need explicit binding as in §4. |
| `TargetStatId`, `ModifierGroupId`, `Operation`, `Magnitude`, `Unit`, `Priority` | Preserve the source amount, unit, group and operation. Check transformation and aggregation order and reject incompatible equal-priority replacements. Never bake the result into base statistics. |
| `EvaluationPolicy`, `StackingPolicy`, `SourceScope`, `EligibilityPredicateId?`, `LifetimeBinding` | Resolve exact policies and lifetime edges. Retain the captured value of `APPLICATION_SNAPSHOT`. Re-evaluate `STATIC_WHILE_ELIGIBLE` eligibility and `DYNAMIC_STATE_DERIVED` values only from their verified inputs. |
| D.13.5 §8.1 `DynamicModifierState` · `ModifierInstanceId`, `DependencyIds[]`, `LastEvaluatedStateRevision`, `EffectiveMagnitude`, `ModifierRevision` | Bind to the same contribution and acyclic dependencies. Keep authoritative revisions. A derived magnitude is C only if identical reconstruction and revision checks are possible. Do not increment a revision merely by restoring. Revision ownership and storage remain open. |
| D.13.5.4 `OffensiveSnapshot` · `SnapshotId`, `CombatId`, `ActionId`, `SourceActorId`, `OwnerActorId`, `CapturedAtUs` | Each required `OffensiveSnapshotId` resolves via one `ImmutableSnapshotReference` to one verified immutable body with the right source, owner, action and time. No reconstruction from current stats. The exact reference metadata and its link to the body hash need an adapter. |
| `ActorStatRevision`, `ModifierSetRevision`, `ConfigurationVersion`, `SnapshotHash` | Check the capture-time revisions, definition version and fingerprint against the resolved body. A newer revision cannot replace an older one. Do not equate Pal `EffectiveStatRevision` with these fields by name. |
| `EffectiveAttackStats`, `EligibleDamageCoefficients`, `CriticalChanceProfiles`, `CriticalDamageProfiles`, `OffensivePenetrationProfiles`, `OtherOffensiveModifiers` | Preserve all frozen offensive values and profiles. An independent child action captures its own snapshot. Projectiles use their action's snapshot. Target defense, shields, immunities and pre-impact HP are read at their established impact boundaries. |

**Damage boundary.** D.13.4 §4 `DamageComponent` is not an extra mutable registry. Where work depends on a component, resolve `DamageComponentId`, `CombatId`, `RootActionId`, `ActionId`, `ImpactId`, `SourceActorId`, `OwnerActorId`, `TargetActorId` and `OffensiveSnapshotId` through that work and its inputs. Pin `Origin`, `ScalingProfileId`, `DefenseProfileId`, `ReferenceValuePolicy`, `CriticalPolicy`, `EvasionPolicy`, `ImmunityPolicy`, `ShieldPolicy`, `ReactionEligibility`, `DependencyPolicy`, `ResolutionPriority` and `ConfigurationVersion`. Keep any already fixed choice with its authority. A future `DamageImpactResult` is not an initial fact. No in-flight impact or partial AoE is restorable.

**Context boundary.** [MOD-FB-001](../decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-001_INDEPENDENT_MULTIPLICATIVE_GROUPS_APPROVED.md), [002](../decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-002_ACTOR_SCOPE_PAL_EXCLUSION_AND_SNAPSHOT_APPROVED.md) and [003](../decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-003_CONTEXTUAL_STAT_RESOLUTION_APPROVED.md) keep the independent groups and isolate `StatSubjectActorId`, `ActionSourceActorId`, `ActionOwnerActorId`, `ActionKind` and `ResolutionPurpose`. A `PLAYER_OFFENSE` cache entry cannot supply `PAL_OWNER_ATTACK_REFERENCE` if eligible groups differ. The latter preserves ordinary owner contributions while excluding the Family Brawl ATK group. `TARGET_DEFENSE_AT_IMPACT` remains dynamic. The owner-ATK snapshot bridge and the separate Pal research package are outside this adapter.

## 6. Pal clocks, extensions and operations

### 6.1 PalAttackScheduleState → PalAttackScheduleSnapshot

| D.13.6.3 fields | Check |
|---|---|
| `PalActorId`, `AttackCycleId`, `ConfigurationVersion` | Resolve exactly one Pal, current cycle and compatible pinned profile. No global Pal timer or implicit recreation from an inventory lineup. |
| `LastProgressUpdateUs`, `AccumulatedAttackProgress`, `EffectiveAttackRate`, `NextReadyAtUs` | Preserve the acquired fraction, rate for its interval and readiness instant exactly. Validate against pinned rounding and opening rules. Rebuilding the rate cannot reset progress. Do not infer the acquired fraction solely from the deadline. |
| `ScheduledOperationId?`, `ScheduleGeneration` | Resolve a scheduled readiness check by `OperationId`, Pal, generation and applicable due time. Verify that locks or pauses explain any divergence from readiness. An absent reference must agree with the scheduling state. |
| `ActionLockUntilUs?`, `ControlPauseState`, `SchedulingState` | Preserve lock presence, exact pause state and scheduling eligibility. No catch-up burst, free opening attack or credited wall time. The type for unscheduled readiness where `NextReadyAtUs` is required needs review. |

Follow the pinned `PalTargetingProfile` for `TargetingProfileId`, `EligibleTargetCategories[]`, `TargetSelectionPolicyId`, `TargetSortPolicyId`, `TargetLockPolicy`, `InvalidTargetPolicy`, `RetargetPolicy`, `MaximumTargetCount` and `ConfigurationVersion` (D.13.6 §9). A stored target reference cannot silently change when a target disappears.

### 6.2 DomainExtensionStates

| Proposal → checkpoint | Candidate adapter |
|---|---|
| `StrictVersionedTypedPayload.PayloadType` → `VersionedTypedPayload` discriminator | Verify registered type, declared subject, instance identity and multiplicity. Type alone may not identify an instance. Resolve the actor, action, effect or other scope as declared. |
| `PayloadSchemaVersion` → checkpoint extension schema | Require the exact supported version, deterministic codec and restore rules. Resolve all declared internal references and any pinned external dependencies. |
| `PayloadBody` → validated logical body | Compare the lossless decoded content, including relevant optionals. Reject unknown required types, lossy conversions and unverified bodies. The checkpoint type lacks a settled body field name. No implicit renaming of TSS `Payload` or FC `PayloadBody`. |

For a trigger, D.13.1 §12 pins `TriggerDefinitionId`, `Scope`, `EligibleEventKinds[]`, `EligibleDamageOrigins[]` and `ReentrancyPolicy`. If future eligibility needs consumed keys, preserve their exact scoped state once. The initial trigger-history boundary needs review. Do not hide generic missing state in an untyped payload or duplicate `ModeInitializationInputs`. [MOD-FB-004](../decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS_APPROVED.md) and [FB-DEC-07](../decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-07_DAILY_CONFRONTATION_LIFECYCLE_APPROVED.md) keep daily state and admission separate. [MOD-FB-005](PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-005_FAMILY_BRAWL_COMBAT_INITIALIZATION_CONTRACT.md) remains proposed.

### 6.3 ScheduledOperation → OperationStateSnapshot

| D.13.1.3 fields | Candidate adapter |
|---|---|
| `CombatId`, `OperationId`, `ScheduledTimeUs`, `OperationKind`, `PhaseHint` | Preserve one body per scoped ID, exact logical microseconds, kind and hint. Verify the legal execution phase and priority from the pinned ordering policy. A hint alone is insufficient to order the queue. |
| `OriginActionId?`, `OriginEffectInstanceId?` | Verify each declared origin. Engine-originated checks need explicit system context. Both fields absent do not identify that context. The detailed system-origin binding is missing. |
| `RequiredActorId?`, `RequiredOwnerActorId?`, `TargetReference?`, `Preconditions` | Resolve each required role and the declared target variant, including captured position if applicable. Retain the predicates and inputs. Eligibility is checked at its prescribed boundary, never by speculative execution at GENESIS. |
| `Generation`, `ExecutionState`, `CancellationReason?` | Bind to the correct generator and revision. Distinguish `PENDING`, `EXECUTING`, `EXECUTED`, `SKIPPED`, `CANCELLED` and `STALE`. No executing body at an atomic cut. No terminal or invalidated body is executable. Retain a reason only where justified. |

**Result of the field review.** Each collection has one candidate authority and one checkpoint destination. The unresolved slots above remain open under IS-AUD-019. The mapping alone cannot prove that the queues cover the pending work or that the cursor will resume at the right operation.

## 7. Scheduler projection and queue closure

**IS-AUD-020 · partially resolved by IS-DEC-010 and IS-DEC-011.** The current drafts express the required relationship but lack enough field bindings to prove it from their shapes alone. The CLF-016 dossier contains specifications and scenarios, with no instantiated pair of InputSet and GENESIS records to validate. This is a document review. The examples below illustrate the checks and no execution is claimed.

### 7.1 Source and destination

| Input source | GENESIS target | Authority and equality |
|---|---|---|
| `InitialScheduledOperations` | `StateSnapshot.OperationStates` | B → P. Index the ordered complete bodies by combat and operation identity. Require exactly one lossless projection per body as in §6.3. Check source ordering separately from membership in an unordered snapshot collection. |
| `InitialSchedulerState.PendingOperations` | `SchedulerSnapshot.PendingOperations` | P. Ordinary or deferred work. Compare the entire sequence of `PendingOperationRef` values with multiplicity and order intact. |
| `InitialCausalQueue` | `CausalQueueSnapshot.PendingImmediateReactions` | P. Both must be explicit `[]` at GENESIS. Later checkpoints preserve pending admitted reactions in causal order. CP-AUD-005 uses `PendingCausalOperations` in prose for this same queue. |
| `InitialSchedulerState.OperationGenerations` | `SchedulerSnapshot.OperationGenerations` | B for independent counters, P for generations already owned by a timer or instance. Preserve the active value by generator kind, scoped owner or instance and channel. Require a declared binding per operation kind. |
| `InitialSchedulerState.DeterministicSequenceCounters` | `SchedulerSnapshot.DeterministicSequenceCounters` | B for each next value that cannot be recovered unambiguously, otherwise P. Compare namespace, scope and exact next value for every allocated sequence, including action, root, operation, event, effect and component sequences where used. No reset from queue length or reuse of retired IDs. |
| `CombatClock.CurrentTimeUs` → `InitialSchedulerState.LogicalTimeUs` | `SchedulerSnapshot.LogicalTimeUs` | Equal to `CombatTimeOriginUs` at GENESIS. The immutable source of the origin remains under review. |
| `CombatClock.CurrentPhase` and `InitialSchedulerState.PhaseResumeCursor` | `SchedulerSnapshot.CurrentPhase` and `PhaseResumeCursor` | Compare phase and all three cursor fields as one cut under §8. |
| `CombatClock.CurrentReactionChainId?` | `SchedulerSnapshot.CurrentReactionChainId?` | Absent by construction at GENESIS under IS-DEC-010. No initial chain ID is required in proposal §3.1. Preserve an admitted chain at a later boundary. |
| `CombatClock.CombatTimeOriginUs`, `CurrentExecutionOrdinal` | Logical time basis, event counter and capture boundary | **Binding open.** Prove the approved time equality from immutable inputs. Specify whether the clock ordinal denotes the last emitted value or the next allocation. GENESIS has no last event. Preserve any non-derivable next value in its own counter. No ordinal sentinel. |

### 7.2 Bidirectional check

Let `Bodies` be the list of complete operations, `O` and `Q` the ordinary and immediate reference sequences, and `k` for the pair `(CombatId, OperationId)`. The reference types are named but not expanded. A candidate reference carries the stable operation ID with an unambiguous combat scope. A reference never supplies a replacement body.

1. **Index without discarding duplicates.** For each key in `Bodies` require exactly one body, even if repeated records have identical content. For every occurrence in `O` or `Q` require exactly one match in `Bodies`, then exactly one matching projection in `T`. A match in a different combat is no match.
2. **Check eligibility independently of the queues.** Classify pending work from state, origin, active generation, scheduling contract and admission evidence. A deferred reaction is ordinary until its contract classifies it as an admitted immediate reaction. A pending future check can later fail its runtime preconditions. Do not execute it to decide queue membership.
3. **Check the inverse.** Let `nO(k)` and `nQ(k)` be occurrence counts. Ordinary pending work requires `(1,0)`, admitted immediate work `(0,1)` and non-executable history `(0,0)`. This catches duplicate references within a queue, overlap between queues and a missing pending body even when every supplied reference resolves. CP-INV-020 applies to pending work. It does not imply that every historical or obsolete record must be scheduled.
4. **Reconcile producers.** Check action children, ticks, cooldowns, expiry, regeneration and Pal readiness against their owners, generation, channel, time and role. Two producer links to the same body never enqueue it twice. A syntactically valid reference to a stale generation cannot authorize execution. CP-AUD-005 permits omission of obsolete physical entries only where counters and future order are unchanged. Preserve required logical evidence.
5. **Compare order and the cut.** Verify both sequences independently against the pinned scheduler policy and again against the checkpoint. Resolve `NextOperationId?` and the current chain against that same cut. A cursor, producer link or generation index is never another queue membership.

**Consequence.** When all checks hold, steps 1–3 give a one-to-one assignment of pending bodies to the disjoint union of the two executable sequences. This conclusion needs an independent classification of pending bodies. Defining pending work as “whatever is in the queues” would hide omissions. Even a perfect partition cannot prove order or the correct resume point.

### 7.3 Ordering evidence still needed

D.13.3 §8 orders **independent** operations lexicographically by `ScheduledOperationOrderKey`. The D.13.1.3 body directly supplies only two of its seven named fields.

| Key in order | Required source or proposed binding |
|---|---|
| `ScheduledTimeUs` | Exact operation deadline. |
| `PhasePriority` | Verify phase and applicable subphase from kind, `PhaseHint` and pinned policy. The hint is not itself a priority. |
| `ActionPriority` | Resolve by policy and action kind, including explicit treatment of work without an action. |
| `RootActionSequence` | Preserve or deterministically derive the sequence of the actual root. `RootActionId` alone cannot establish rank. Define how system and effect-only origins are ordered. |
| `ActorSortKey` | Pin or reproduce the construction-time key from the captured composition and logical identities. Declare the relevant actor or the policy for actorless work. |
| `OperationOrdinal` | Bind the assigned value and scope. A next-value counter does not recover the ordinal of each pending operation. |
| `OperationId` | Stable final tie-breaker after all prior dimensions. Never an arbitrary database or insertion order. |

At GENESIS, IS-DEC-010 excludes any admitted immediate reaction. At later boundaries, D.13.3 §5 requires causal closure before the next independent operation. Verify admission order, causal parent, chain identity and any sibling tie-break independently from ordinary ordering.

**Missing evidence.** The two reference shapes, the generation and counter keys, the five indirect order dimensions and the admission evidence need bindings or deterministic derivations. The one-ordinary-commit guard per actor and timestamp and phase 1 readiness, selection and commit progress must also survive a resumable cut if relevant. Without this evidence the draft cannot demonstrate that the next work after restore is identical.

### 7.4 Evidence for the ordering key

**IS-AUD-020 · [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) approved the rule below on 18 December 2026.** IS-DEC-010 fixes the initial cursor. A queue and a checkpoint with the same incorrect order could agree on `NextOperationId`. Verification therefore needs evidence independent of the two sequences being compared.

**Approved rule.** For each operation category, the versioned ordering contract declares one source for every component of the existing seven-part key. Derive a component when its value is uniquely determined by the verified bodies and pinned rules. Preserve a value assigned during construction or scheduling once with its logical owner when it cannot be derived. Resolve that value by scoped identity. Reject missing, conflicting or ambiguous evidence. A failed derivation cannot switch to a different source at restore time. Keep both queue projections as references and preserve the sole `ScheduledOperation` body collection.

**Review boundary.** The following candidate bindings, origin checks and examples remain under review. They do not select a storage layout or a comparator for missing roles.

| Indirect component | Evidence to verify | Ambiguity the proposal must prevent |
|---|---|---|
| `PhasePriority` | From the versioned mapping of operation kind, relevant origin and scheduling context to the legal phase and subphase. Validate `PhaseHint` against it. | A phase 1 readiness update precedes selection and commitment. Phase number alone does not distinguish 1A, 1B and 1C. A resource tick and an effect tick have different duties. |
| `ActionPriority` | Resolve by the pinned policy for this category and the applicable action or definition. | D.13.3 §4.3 describes selection in 1B. Its suggested ranks cannot be extended to expirations or system checks by analogy. |
| `RootActionSequence` | Resolve the originating action and its root where this rank applies. Preserve the assigned sequence against the root if immutable creation evidence cannot reproduce it. | Root ID, event ordinal and the next free root sequence do not establish an existing root's rank. The policy must cover rootless work. |
| `ActorSortKey` | Select the actor role declared for this operation. Reproduce the construction-time rank from immutable composition and identities, or preserve that assigned rank once per actor. | Source, owner, required actor and target can differ. The owner of a Pal cannot automatically replace its actor. Actorless work needs an explicit rule. |
| `OperationOrdinal` | Use the ordinal assigned to this operation in its declared scope. Persist the assignment by operation identity if the allocation cannot be reproduced. | Queue position would make the check circular. Removing an earlier entry cannot change the ordinal. A next-value counter does not recover prior assignments. |

`ScheduledTimeUs` and `OperationId` come directly from the body. `OperationId` stays last. A component that has no natural value still needs declared comparison behavior against all relevant categories, including mixed-origin ties. Neither a zero rank, an empty ID, a lexical ID shortcut nor a default relative order is selected here.

#### Origin checks

| Origin or producer | Minimum verification path under review |
|---|---|
| Action or child action | Resolve `OriginActionId` → action → `RootActionId` and the applicable executor. Check direct ownership and policy. A later impact example does not authorize an earlier action commit at GENESIS. |
| Effect, tick or shield expiry | Resolve `OriginEffectInstanceId` → effect → declared timer or channel, role and generation. Follow an action only when the policy requires its lineage. An effect can outlive its action. |
| Actor readiness, cooldown, resource or Pal clock | Resolve the producer slot and scheduled operation link, applicable actor and generation. A due readiness check can precede any action identity. A Pal's attack cycle and its owner's action sequence are distinct. |
| Engine or actorless work | Resolve explicit system context and the rule covering its position relative to other work. Missing action and effect IDs alone cannot prove this origin. |

#### Clock, references and counters

- **Time.** The equality at GENESIS is settled. A candidate is to use immutable `InputSet.InitialSchedulerState.LogicalTimeUs` as the captured value of `CombatClock.CombatTimeOriginUs` for later reconstruction. Verify it against the construction clock at preparation and against the GENESIS projection on restore. If an independent origin proof is required, the projection cannot certify itself. No approval of a source or universal zero is inferred.
- **Reference.** Resolve one `OperationId` within the enclosing `CombatId`. A repeated combat identifier, if present, must match. A producer reference or cursor is an additional link to the same body, never another executable membership. Keep the chain and admission evidence for later reactions separate.
- **Generation.** Determine the generation owner and channel before comparing the value. Two cooldowns can both have generation 1 without becoming interchangeable. The active generation comes from the responsible producer or an explicitly declared independent generator.
- **Counter.** Preserve each non-derivable next value with its namespace and allocation scope. Keep `CurrentExecutionOrdinal`, the event journal boundary, assigned operation ordinals, future allocations and `PhaseStepOrdinal` distinct. A zero phase-step count can coexist with allocated IDs.

**Worked counterexample.** Two phase-0 expirations A and B have equal preceding ranks and the same actor rank. Suppose a declared common ordinal scope assigns A the value 8 and B the value 3. Both are due and selectable. B must precede A even if A's ID sorts first. The same incorrect `[A, B]` in both snapshots and a pointer to A would pass a simple equality check. Reconstructing the key independently exposes the error. A counter whose next value is 9 could fit either assignment, so it cannot settle the tie. These numbers illustrate a document review only.

**Next work.** Specify the logical owner and scope of each assigned value and identify which ranks can be derived. Treat absent roles, time origin, references, generations and counter schemas separately.

## 8. Phase and cursor reconciliation

### 8.1 What the owner already approved

[CP-DEC-05 and CP-DEC §3](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) require a resumable cursor, preservation of `CurrentReactionChainId` and separate queues. The approval includes [CP-AUD-005 recommendation 1](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md), which explicitly distinguishes `NOT_STARTED`, `IN_PROGRESS` and `CLOSED` at a timestamp and phase, immediately after the last durable work. CP-INV-019 and CP-INV-020 apply.

The [earlier schema 1.3, §3.2](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/1fdbf92fd2c1198f55b801c9987d5392cf2b85db/docs/working/SYS-002.D.13.7_CLF-016/specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md#L121-L133) and CP audit 0.2 §5 printed `OPEN` and `CLOSED`. IS-DEC-009 deliberately left the discrepancy unresolved.

**Resolved by [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md).** The shared cursor uses all three phase states. [Data-schema draft 1.4 §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) and [CP audit 0.3 §5](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) now agree. No migration of old records is approved.

| Approved state | Evidence at the cut | Resume behavior under review |
|---|---|---|
| `NOT_STARTED` | The current timestamp and phase have been selected. No step in that phase has begun. | Enter it once, including any required entry work. |
| `IN_PROGRESS` | The phase has been entered and its exact durable position is known. No transaction is partially captured. | Continue after that position. Finish any admitted local causal chain before independently scheduled work. |
| `CLOSED` | The phase has ended, with no remaining work admissible in that phase at that time. | Advance to the next admissible phase or instant. Never reopen the closed phase. |

**Why the binary shape is insufficient.** `OPEN` can describe both a selected phase before entry and an entered phase. No current rule makes `PhaseStepOrdinal` a discriminator, or proves that entry always commits a counted step. Both could have no next independent operation. A missing `NextOperationId` also occurs for an empty or completed phase. No one-to-one translation follows. A declared closed phase still needs its boundary and queue checks. Never reinterpret an old `OPEN` value by guessing from zero, a missing ID or an empty queue. A versioned, explicitly approved mapping with sufficient independent evidence would be required.

### 8.2 Strict pre-execution GENESIS

**Approved on 18 December 2026 under [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md).** Apply these values before any Scheduler step. Preserve ordinary opening checks without executing them.

| Field | Approved at GENESIS | Reason |
|---|---|---|
| `LogicalTimeUs` | Equal to the explicitly bound `CombatTimeOriginUs` of this combat. | No elapsed gameplay. No universal literal origin is assumed. The origin binding is a prerequisite. |
| `CurrentPhase` | Phase 0, `EXPIRE_EFFECTS`. | D.13.3 §4.1 starts with expiry. A later due operation does not move the initial cursor past earlier phases. |
| `PhaseResumeCursor.PhaseState` | `NOT_STARTED`. | No phase entry or prior work at this cut. |
| `PhaseResumeCursor.PhaseStepOrdinal` | `0` as a count of completed durable steps in this timestamp and phase. | Zero counts completed steps. It never substitutes for a missing event, commit, command or RNG ordinal. Later step numbering remains open. |
| `PhaseResumeCursor.NextOperationId?` | If an independent operation is already due and selectable for this timestamp and phase, the first such ID in verified order. Otherwise absent. | This is a checked pointer into `O`. A future deadline or a later phase remains queued. It cannot consume a reaction, jump a phase or itself trigger work. |
| `CurrentReactionChainId?` | Absent by explicit construction on both sides. | No triggering impact has committed. The absence rule applies at GENESIS only. |
| `InitialCausalQueue` → `PendingImmediateReactions` | Explicit `[]` on both sides. | IS-DEC-010 requires emptiness at GENESIS. IS-DEC-009 requires explicit representation of the empty collection. |
| `PendingOperations` | All pending ordinary operations in canonical order. | Future work remains queued even when the next ID is absent. Generation and sequence bindings remain under audit. |

Any future profile with already admitted initial reactions would require a new explicit decision amending IS-DEC-010. Imported HP or a deployment effect alone cannot justify a reaction chain.

**POST_COMMIT guardrail.** The approved initial absences do not apply after a completed impact. R03 lists causal admission, queues and cursors in the atomic Scheduler operation. At a durable cut with an admitted reaction, preserve the current phase, reaction chain, exact next causal work, counters and the independent continuation. Finish the chain first, then recheck the independent candidate against the resulting state, cancellation rules and any terminal condition. No capture is permitted inside the impact or an AoE. No intra-AoE visibility rule is chosen. A complete later-cursor contract still needs precise step allocation for phase 1 subphases, local reactions and empty-phase transitions.

**Approval boundary.** The combat lifecycle status, Scheduler adapters, POST_COMMIT numbering, migration, mode payloads, command cursors, hash formats and complete InputSet remain outside IS-DEC-010. The execution phase and the daily Family Brawl status are distinct.

## 9. Remaining GENESIS equality checks

These checks complete the **documentary comparison** for IS-AUD-002 and IS-AUD-005. Where a source lacks a binding, the result stays open. Do not silently supply a value. A valid hash cannot establish these cross-record equalities on its own.

### 9.1 DeterministicCombatInput crosswalk

| D.13.3 §12 field | InputSet authority | Check through GENESIS |
|---|---|---|
| `CombatEngineRulesetVersion` | `VersionEnvelope.RulesetVersion` | Exact same semantic ruleset. |
| `CombatConfigurationHash` | `VersionEnvelope.ConfigurationHash` and `ConfigurationSnapshotRef.PayloadHash` | Same full digest and verified configuration closure. |
| `InitialActorStateSnapshot` | `InitialState.ActorStates` and its runtime closure | Check all actor, action, resource, cooldown, Pal, capability and extension dependencies in §§2–6. |
| `InitialEffectStateSnapshot` | `InitialState.EffectInstances` and its runtime closure | Check effects, schedules, shields, contributions and referenced offensive snapshots in §§4–6. Shared dependencies retain a single authority. |
| `InitialScheduledOperations` | Complete bodies alongside `InitialState` | Verify `OperationStates`, queues, clock and continuation under §§6–8. |
| `CombatSeed` | `CombatRandomContext.CombatSeed` | Recover exact bytes through the verified input reference. No new seed and no seed copy in the checkpoint cursor. |
| `RngAlgorithmVersion` | `VersionEnvelope.RngAlgorithmVersion` | Same seed interpretation and decision semantics. |
| `EventOrderingPolicyVersion` | `VersionEnvelope.EventOrderingPolicyVersion` | Same order for all scheduler and event decisions within its scope. |
| `ExternalCommandSequence` | `CommandStreamId` plus the exact identified prefix and logical timestamps | Verify accepted and applied boundaries independently. A later append cannot change GENESIS. Header and initial acceptance policy remain open. |

### 9.2 Identity, capture and versions

| Checkpoint field | Source and comparison | Boundary |
|---|---|---|
| `CombatId` | Equal to `I.CombatId` throughout. One immutable InputSet for that instance. | [IS-DEC-001](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-001_INPUTSET_IDENTITY_AND_VERSION_ENVELOPE_APPROVED.md), CP-DEC-01 |
| `DeterministicInputReference` | `InputSetId = I.InputSetId`, `InputSetHash = I.Integrity.InputSetHash`, `InputSetSchemaVersion = I.VersionEnvelope.SchemaVersion`, `CommandStreamId = I.CommandStreamId`. Verify all four against the same retrieved input. | CP-DEC-02 and proposal §7.2. Complete InputSet hash preimage remains open. |
| `CaptureBoundary` | `BoundaryKind = GENESIS`. Both `LastDurableTransactionId` and `LastDurableCommitSequence` absent. `JournalPosition.PositionKind = EMPTY`. Both `LastEventExecutionOrdinal` and `LastEventHash` absent. | CP-DEC-03, CP-AUD-003. `EMPTY` alone does not imply GENESIS. |
| `VersionEnvelope` | Exact `EngineVersion`, `ModePolicyId`, `ModePolicyVersion`, `OutcomeDeterminationPolicyVersion` including presence, `RulesetVersion`, `ConfigurationVersion`, `ConfigurationHash`, `EventOrderingPolicyVersion` and `RngAlgorithmVersion`. | IS-DEC-001. `SchemaVersion` belongs to the enclosing record. The two local versions may differ. |
| `I.ConfigurationSnapshotRef` and `I.ModePolicyArtifactRef` through the input reference | Check `PayloadId`, `PayloadType`, `PayloadSchemaVersion`, `CanonicalizationVersion`, `PayloadHash` and exact resolution via `PayloadReference` for each root. The verified configuration matches the pinned configuration version. The resolved policy declares the pinned semantic pair. Keep the two content hashes independent. A physical locator alone proves nothing. | IS-DEC-002, 006–008. A mandatory policy artifact does not decide the presence of mode inputs. |
| `I.ModeInitializationInputs?` through the input reference | When present, check the exact type, schema, body and all bindings against the same immutable input and pinned policy. A domain extension cannot substitute for a missing mode envelope. | No separate checkpoint field is proposed. Presence policy, common payload naming and MOD-FB-005 remain open. |
| `CombatLifecycleStatus` | No complete mapping from `CombatLifecycleState` in D.13.3 §1. Preserve separately from the phase cursor. | Proposal §7.3 remains unapproved. FB-DEC-07 still requires durable verified input and usable GENESIS before first admission. |
| `CheckpointId`, `CheckpointSequence`, `CreatedAtUtc`, `WriterEpochAtCapture?` | Checkpoint-local identity, monotone sequence and provenance. Never copy a gameplay ordinal into them or restore writer authority from them. | Schema §3.3. No first sequence value selected here. |
| `Integrity.CanonicalizationVersion`, `ContentHash`, `PayloadReference?` | Verify the checkpoint's own canonical content, referenced inputs, boundary, versions, state and cursors. Include representation mode and exclude its own hash. Exactly one of inline or verified external content is authoritative. | CP-DEC-08 and CP-INV-024. No equality to `InputSetHash` or global algorithm is implied. |

**Wording conflict.** Schema CP-INV-007 describes capture after a complete transaction. R05 item 2 and the recovery checklist also refer to a journal ordinal and hash. A literal unconditional reading would exclude the approved empty GENESIS boundary. Retain the prohibition on partial work. The proposed clarification would require prior commit evidence for `POST_COMMIT` and an event ordinal/hash only for `EVENT_PREFIX`. Durable publication of GENESIS is distinct from a prior gameplay transaction. Do not fabricate one to satisfy the wording.

### 9.3 RNG and command cursors

| Cursor field | Check at GENESIS |
|---|---|
| `RandomDecisionLedgerCursor.DecisionLedgerId` | Equal to `I.CombatRandomContext.DecisionLedgerId`. The dedicated ledger exists with no committed decisions at this cut. |
| `LastCommittedDecisionOrdinal?` | Absent. A later ledger suffix does not populate this position retroactively. |
| `LedgerIntegrityHash` | Needs a verifiable proof of the empty prefix. Its representation remains open. No zero digest, null, assumed empty hash or event-journal substitute. |
| `InputCommandCursor.LastAcceptedCommandOrdinal?`, `LastAcceptedCommandId?`, `LastAcceptedCommandHash?` | Compare all three to the same last accepted record in the exact captured stream prefix, or require all absent when empty. The permission to accept commands before GENESIS is unresolved. |
| `LastAppliedCommandOrdinal?`, `LastAppliedCommandId?`, `LastAppliedCommandHash?` | Compare independently to the applied prefix in that same stream. All absent when none applied. No applied record without acceptance, no applied ordinal beyond accepted. An applied mutation would conflict with strict pre-execution. The exact initial policy still requires a decision. |

[IS-DEC-003](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-003_COMBAT_RANDOM_CONTEXT_APPROVED.md), [004](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-004_RANDOM_DECISION_LEDGER_APPROVED.md) and [005](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-005_RNG_DECISION_KEY_IDENTITY_APPROVED.md) preserve the seed, durable external ledger and `CombatRandomDecisionKey`. The key binds `CombatSeed`, `RngAlgorithmVersion`, `ActionId`, `ImpactId?`, `TriggerEventId?`, `DecisionKind`, `DecisionOrdinal` and `TargetActorId?`. `DecisionId` and `DecisionLedgerOrdinal` identify and order committed evidence separately. No ineligible draw or invented key at GENESIS.

The stream identity alone cannot determine a historical prefix. Verify the proposed `CommandStreamSchemaVersion` and `CommandCanonicalizationVersion` against a pinned header when specified. Keep accepted-but-unapplied commands available. [ABR-DEC-05](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md) requires an exact replay boundary. A recovery attempt's target prefix may extend beyond the GENESIS cursor. Never replace either with the live tail.

## 10. Review examples and disposition

These are reasoning examples, outside the formal test register.

| Example | Expected conclusion |
|---|---|
| Bodies A and B are both ordinary pending. Ordinary references are A, A. Causal queue is empty. | Every lookup could succeed and the counts match, yet A would be repeated and B lost. The inverse check fails. |
| One body X, with X present in both queues or present only under another combat. | Reject the overlap or unresolved identity, respectively. A matching raw ID is insufficient. |
| Two due operations have reversed priority but sorted IDs. | A set comparison passes incorrectly. Reconstruct the full ordering key and reject the reversed sequence. |
| Only a future Pal readiness operation exists. | Under §8.2 the body and ordinary reference remain present. Phase 0 has no due independent ID. |
| Two phase-0 operations are due at the origin, and a third is due later. | `NextOperationId` identifies the first selectable independent operation in canonical order. All three remain pending. An unprovable order leaves verification incomplete. |
| At GENESIS the causal collection is missing, nonempty or paired with a chain ID. | Each case conflicts with IS-DEC-010. A later admitted reaction requires the separate POST_COMMIT checks. |
| A full impact commit leaves reaction R and independent impact B. | A valid later cut preserves the chain and resumes R before reconsidering B. This example requires a later cut. |
| `OPEN`, zero steps and an absent next ID. | Insufficient evidence to distinguish entry from progress. No automatic translation. |
| Identical semantic versions but different InputSet and checkpoint schema versions. | Permitted if each is supported and the input reference names the exact InputSet version. A different configuration hash or optional outcome-version presence fails equality. |
| No journal events, no RNG decisions and a command accepted but not applied. | The three prefixes are independent. Verify the command policy and exact prefix. Never infer empty commands or an empty-ledger digest from `JournalPosition`. |

**Disposition.** IS-DEC-010 resolves §8.1 and the initial values in §8.2. IS-DEC-011 settles the rule in §7.4. IS-AUD-020 remains partially resolved pending concrete ordering, clock, counter, generation and reference bindings. IS-AUD-019 still requires field adapters in §§3–6. Review the boundary wording in §9 separately. Keep IS-AUD-002 and IS-AUD-005 open until cross-record coherence is demonstrated. No acceptance scenario, mode initialization policy or complete contract has been ratified here.
