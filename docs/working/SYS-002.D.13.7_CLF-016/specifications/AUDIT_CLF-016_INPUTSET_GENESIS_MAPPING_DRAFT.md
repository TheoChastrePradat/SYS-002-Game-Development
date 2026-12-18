# CLF-016 · InitialState to GENESIS

- **Audit** CLF-016-IS-AUD-001 · IS-AUD-019 · draft 0.1 · 18 December 2026
- **Status** `under_audit` · field adapters proposed · no new owner approval
- **Implementation** `not_started` · **Tests** `not_executed`

## 1. Review boundary

Can an independent reader reconstruct the exact initial combat and detect a different GENESIS checkpoint using only the captured inputs and their verified dependencies?

**Finding.** The eleven collections in [InputSet §3.1](PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) have counterparts in [CombatCheckpoint §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). The twelfth checkpoint collection, `OperationStates`, comes from the sibling `InitialScheduledOperations`. This accounts for every collection name. It does not establish field-level equivalence. In particular, the drafts leave the source of base stats, non-Pal cadence, resource and cooldown slots, tick phase, revisions and extension identities underspecified.

| Evidence | What it establishes |
|---|---|
| [GDD chapter 13](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) and [D.13.1–D.13.6 annex](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) | Ratified functional contracts and their detailed shapes. Section numbers below refer to that annex. An illustrative shape alone does not approve an adapter. |
| [D.13.7 decisions](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) | In particular CLF-012 to CLF-015 on Pal availability, causal closure, instance scope and effect lifetime. |
| [CP-DEC-01 to 08](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) and [CP-AUD-002 to 009, CP-INV-013 to 025](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) | Approved checkpoint requirements. Checkpoint draft 0.2 still awaits coherence review. |
| [IS-DEC-009](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) and [parent audit §4.18](AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) | Initial-state closure and unique operation authority. Field adapters, cardinality and the GENESIS cursor remain outside this approval. |
| [Recoverable Execution R05 and §8.4](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) | Restore requires verifiable inputs, versions, facts and an exact command prefix. A bad checkpoint alone does not establish abandonment. |

The working baseline is commit `3b860c018fbecbd8b09fd828c78e4a54f04e63dd`. The three GDD sources match `main` at `dcee5a201ae16281e770a9a5a5d0bf0df89590de` by blob identity. No release, decision record, runtime schema or migration is changed by this audit.

## 2. Equality and authority

The following matrices are **review criteria**. Named fields follow their source records. Proposed slots are described in words where the GDD supplies behavior without a concrete record. No new field name, optionality, ordering encoding or initialization default is ratified here.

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

The actor, action and effect registries are indices over these bodies. They never own additional mutable copies. A record's schema version determines interpretation. Changing the version cannot make duplicate logical instances legitimate.

## 3. Actors, actions and mutable balances

### 3.1 CombatActor and PalCombatActor

| Source fields | GENESIS adapter and rejection condition |
|---|---|
| `CombatId`, `ActorId`, `ActorKind`, `TeamId`, `LifecycleState`, `Position` | Preserve scope, kind, team, exact life state and deterministic spatial data. A retained actor is not necessarily active, targetable or essential. Team and essential-set membership must be reproducible from captured data and pinned rules. |
| `OwnerActorId?`, `ClassId?`, `PalSlotId?`, `CapabilitySet` | A primary actor has no owner. A dependent actor needs a real acyclic owner. Require class and slot where applicable. Compare the full capability set before deciding which resources, actions or schedules are legal. |
| `SourceEntityId`, `ConfigurationSnapshotId` | Retain source identity separately from `ActorId`. Verify the configuration identity against the resolved root. No assumed equality between `ConfigurationSnapshotId` and `PayloadId` without a declared binding. |
| `EffectiveStatistics` | C. Rebuild from exact base values, contributions, revision inputs and pinned numeric rules. Check the reconstructed fingerprint per CP-AUD-004. **Gap:** the actor shape lacks an explicit base-value and revision binding for individual equipment, progression and other inputs. Capture or pin those inputs before treating the aggregate as a cache. |
| `ActiveEffectInstanceIds[]`, `ResourceState?`, `AttackScheduleState?` | P. Match the active effect index by target and the actor's exact resource slots and schedule by identity. No duplicate balances or timers. An actor without a capability cannot acquire it through an index. |
| Non-Pal `AttackScheduleState?` | **Gap:** no generic schedule collection in the proposal. Keep non-derivable progress, rate history needed for the current interval, readiness, locks, pauses, generation and operation binding in the actor-owned schedule where applicable. A Pal schedule is not a default for other actors. |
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
| `ActionResolutionCounters` | Preserve `PlannedOperationCount`, `ExecutedOperationCount`, `SkippedOperationCount`, `CancelledOperationCount`, `PendingOperationCount`, `SuccessfulHitCount`, `FailedHitCount`, `PositiveDamageImpactCount`. Validate direct operations only. The last three counters describe outcomes, not terminality. |

**Two closure gaps.** D.13.2 §9 expands §6 accounting to planned = executed + skipped + cancelled + stale + pending + executing. The short counter record lacks stale and executing fields. At an atomic boundary executing is zero. Retain stale accounting or prove it from retained evidence. Never fold it into skipped. The exact counter adapter remains open.

D.13.2 §15 `ActionCommitRecord` supplies `CommitId`, `ActionId`, `ActorId`, `CommittedAtUs`, `ResourceDeltas[]`, `CooldownChanges[]`, `ActivationEffectIds[]`, `OffensiveSnapshotId?`, `CreatedOperationIds[]`, `CombatConfigurationVersion` and `CommitOrdinal`. The draft supplies no target for resource-commit evidence and no proof that `ResourceCommitRecordIds[]` are `CommitId` values. A current balance cannot supply that history. No alias to `CommitSequence` or event ordinal is established.

**Boundary proposal.** Represent scheduled opening checks without pre-executing the action. An action requiring a prior commit, event or RNG decision of this combat cannot be smuggled into GENESIS. Which pre-execution requests or imported facts are legal still needs an explicit rule, with typed provenance for any external fact. The mapping describes fields to preserve where eligible. It does not authorize importing another duel's actions.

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
