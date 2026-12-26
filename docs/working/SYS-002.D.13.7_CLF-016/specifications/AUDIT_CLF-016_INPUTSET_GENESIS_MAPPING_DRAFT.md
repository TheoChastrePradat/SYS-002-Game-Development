# CLF-016 · InitialState to GENESIS

- **Audit** CLF-016-IS-AUD-001 · IS-AUD-019 and IS-AUD-020 · draft 0.47 · 26 December 2026
- **Status** `under_audit` · [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) approved for phase states and strict GENESIS only · [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) approved for the single-source rule only · [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) approved for the five logical sources · [IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) approved for absent-rank comparison · [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) approved for seven role mappings · [IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) approved for the combat clock · [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) approved for logical references · [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) approved for generations · [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) approved for counter keys and restoration · [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) approved for eight sequences · [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) approved for six identities and two local sequences · [IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) approved for the clock ordinal · [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) approved for successful action commitments · [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) approved for four numeric sequences · [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) approved for capacity and atomic checks · [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) approved for capacity failure lifecycle · [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) approved for capacity failure evidence · [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) approved for immediate reaction identity and FIFO · [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) approved for ordering within a triggering event · [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) approved for conditional evidence retention and full group verification · [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) approved for phase-local step count · [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) approved for phase 1 continuation · [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) approved for SCHED-006 recovery evidence · [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) approved for phase 1 category precedence · [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) approved for activation check evidence · [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) approved for producer bindings before allocation · [IS-DEC-036](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) approved for standard equipped-check cardinality · [IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) approved for standard Pal basic attack scheduling · [IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) approved for standard character basic attack scheduling · [IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) approved for standard class skill check cardinality · [IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) approved for scoped equipped skill creation order · [IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) approved for same-event standard activation creation order · [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) approved for scoped mixed operation creation order · [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) approved for scoped within-kind creation-order evidence · [IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) approved for scoped effect expiration creation order · [IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) approved for scoped cooldown readiness creation order · [IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) approved for scoped resource regeneration creation order
- **Implementation** `not_started` · **Tests** `not_executed`

**Review guide** · [Collection matrix](#21-collection-matrix) · [Queue checks](#72-bidirectional-check) · [Ordering rule](#74-evidence-for-the-ordering-key) · [Approved sources](#75-sources-for-the-five-indirect-values) · [Missing roles](#76-operation-categories-and-missing-roles) · [Supporting evidence](#77-clock-references-generations-and-counters) · [Phase states](#81-what-the-owner-already-approved) · [Approved GENESIS](#82-strict-pre-execution-genesis) · [Approved phase 1 precedence](#86-approved-phase-1-category-precedence) · [Approved activation check evidence](#87-approved-activation-check-evidence) · [Approved producer bindings](#88-approved-producer-bindings-before-allocation) · [Equipped skills ready together](#89-equipped-skills-ready-together) · [Pal basic attack scheduling](#810-standard-pal-basic-attack-scheduling) · [Character basic attack scheduling](#811-standard-character-basic-attack-scheduling) · [Class skill checks](#812-standard-class-skill-checks) · [Equipped skill creation order](#813-standard-equipped-skill-creation-order) · [Standard activation creation order](#814-standard-activation-creation-order) · [Mixed operation creation order](#815-mixed-operation-creation-order) · [Within-kind operation creation order](#816-within-kind-operation-creation-order) · [Effect expiration creation order](#817-effect-expiration-creation-order) · [Cooldown readiness creation order](#818-cooldown-readiness-creation-order) · [Resource regeneration creation order](#819-resource-regeneration-creation-order) · [GENESIS checks](#9-remaining-genesis-equality-checks) · [Examples](#10-review-examples-and-disposition)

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
| [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) | One verifiable source for each component per operation category. |
| [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) | Five logical sources in §7.5. Physical adapters remain open. |
| [IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) | Present ranks precede legitimately inapplicable ones after earlier ties. |
| [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) | Actor and root roles for seven independent operation kinds. |
| [IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) | Immutable origin in the InputSet and current logical time in the selected verified checkpoint. |
| [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) | Scoped operation references and resolution at the correct checkpoint boundary. |
| [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) | Active generation ownership and validation of replaceable deadlines. |
| [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) | Common logical counter key, exact next value and restoration at the same durable boundary. |
| [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) | First eight combat-scoped sequences and common allocation rules. |
| [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) | Six additional combat identities, Pal attack cycles and committed tick ordinals. |
| [IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) | Last committed domain event in the verified prefix, absent for an empty journal. |
| [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) | Strict order of successful action commitments within each combat. |
| [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) | First value 1 and unit increments for four independent sequences in new combats. |
| [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) | Signed 64-bit positive range, exhaustion and atomic capacity checks for the same four sequences. |
| [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) | Recovery and terminal disposition for a proven unavoidable mandatory capacity block after admission. |
| [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) | Four codes, failed continuation attempt semantics and immutable verifiable capacity evidence. |
| [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) | Single operation identity, atomic chain-local admission ranks, FIFO and recovery. |
| [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) | Order within one triggering event and rejection of ambiguous groups. |
| [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) | Conditional order evidence and verification of the full original admission group. |
| [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) | Durable phase steps, atomic increment and scope, reset, closure, retry. |
| [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) | Phase 1 work-unit mappings and exact continuation evidence. |
| [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) | SCHED-006 recovery evidence, atomic enforcement and retry. |
| [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) | Relative order of four automatic categories and preservation of selected request order in 1C. |
| [Recoverable Execution R05 and §8.4](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) | Restore requires verifiable inputs, versions, facts and an exact command prefix. A bad checkpoint alone does not establish abandonment. |

The field matrix was checkpointed in [d99da229](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/d99da22977db776f3716e5cf9ce099116824705a). The original working baseline is commit `3b860c018fbecbd8b09fd828c78e4a54f04e63dd`. The three GDD sources match `main` at `dcee5a201ae16281e770a9a5a5d0bf0df89590de` by blob identity. This revision tracks IS-DEC-010 through IS-DEC-033 in the working drafts. No release or migration is authorized.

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
| Non-Pal `AttackScheduleState?` | **Physical binding still open.** [IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) settles the logical binding for the standard character schedule. Keep non-derivable progress, fractional-interval accumulator evidence, rate history needed for the current interval, readiness, locks, pauses, generation and direct activation-operation binding in the actor-owned schedule where applicable. The proposal still lacks a concrete generic schedule mapping. Do not default other actors to the Pal contract. |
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

D.13.2 §15 `ActionCommitRecord` supplies `CommitId`, `ActionId`, `ActorId`, `CommittedAtUs`, `ResourceDeltas[]`, `CooldownChanges[]`, `ActivationEffectIds[]`, `OffensiveSnapshotId?`, `CreatedOperationIds[]`, `CombatConfigurationVersion` and `CommitOrdinal`. The draft supplies no target for resource-commit evidence and no proof that `ResourceCommitRecordIds[]` are `CommitId` values. A current balance cannot supply that history. IS-DEC-022 distinguishes the action ordinal from transaction and event order.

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
| `ScheduledOperationId?`, `ScheduleGeneration` | Under [IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md), resolve the standard Pal basic attack deadline directly to its independent 1B `ACTION_ACTIVATION_CHECK` by `OperationId`, Pal, cycle, channel, generation and applicable due time. Preserve explicitly configured alternatives under IS-DEC-035. Verify locks or pauses and absence against the scheduling state. |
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

**IS-AUD-020 · partially resolved by IS-DEC-010 through IS-DEC-033.** The current drafts express the required relationship but lack enough field bindings to prove it from their shapes alone. The CLF-016 dossier contains specifications and scenarios, with no instantiated pair of InputSet and GENESIS records to validate. This is a document review. The examples below illustrate the checks and no execution is claimed.

### 7.1 Source and destination

| Input source | GENESIS target | Authority and equality |
|---|---|---|
| `InitialScheduledOperations` | `StateSnapshot.OperationStates` | B → P. Index the ordered complete bodies by combat and operation identity. Require exactly one lossless projection per body as in §6.3. Check source ordering separately from membership in an unordered snapshot collection. |
| `InitialSchedulerState.PendingOperations` | `SchedulerSnapshot.PendingOperations` | P. Ordinary or deferred work. Compare the entire sequence of `PendingOperationRef` values with multiplicity and order intact. |
| `InitialCausalQueue` | `CausalQueueSnapshot.PendingImmediateReactions` | P. Both must be explicit `[]` at GENESIS. Later checkpoints preserve pending admitted reactions in causal order. CP-AUD-005 uses `PendingCausalOperations` in prose for this same queue. |
| `InitialSchedulerState.OperationGenerations` | `SchedulerSnapshot.OperationGenerations` | B for independent counters, P for generations already owned by a timer or instance. Preserve the active value by generator kind, scoped owner or instance and channel. Require a declared binding per operation kind. |
| `InitialSchedulerState.DeterministicSequenceCounters` | `SchedulerSnapshot.DeterministicSequenceCounters` | B for each next value that cannot be recovered unambiguously, otherwise P. Compare namespace, scope and exact next value for every allocated sequence, including action, root, operation, event, effect and component sequences where used. No reset from queue length or reuse of retired IDs. |
| `CombatClock.CurrentTimeUs` → `InitialSchedulerState.LogicalTimeUs` | `SchedulerSnapshot.LogicalTimeUs` | Equal to `CombatTimeOriginUs` at GENESIS. The immutable initial value records the origin under IS-DEC-015. |
| `CombatClock.CurrentPhase` and `InitialSchedulerState.PhaseResumeCursor` | `SchedulerSnapshot.CurrentPhase` and `PhaseResumeCursor` | Compare phase and all three cursor fields as one cut under §8. |
| `CombatClock.CurrentReactionChainId?` | `SchedulerSnapshot.CurrentReactionChainId?` | Absent by construction at GENESIS under IS-DEC-010. No initial chain ID is required in proposal §3.1. Preserve an admitted chain at a later boundary. |
| `CombatClock.CombatTimeOriginUs`, `CurrentExecutionOrdinal` | Logical time basis, event counter and capture boundary | Use IS-DEC-015 for time. IS-DEC-021 projects the last committed domain event from the verified prefix. GENESIS has no last event. Preserve any non-derivable next value in its own counter. No ordinal sentinel. |

### 7.2 Bidirectional check

Let `Bodies` be the list of complete operations, `O` and `Q` the ordinary and immediate reference sequences, and `k` for the pair `(CombatId, OperationId)`. Under IS-DEC-016 each reference carries the stable operation ID with an unambiguous combat scope. A reference never supplies a replacement body.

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

**Missing evidence.** Remaining producer contracts, physical adapters and causal admission evidence need bindings or deterministic derivations. The one-ordinary-commit guard per actor and timestamp and phase 1 readiness, selection and commit progress must also survive a resumable cut if relevant. Without this evidence the draft cannot demonstrate that the next work after restore is identical.

### 7.4 Evidence for the ordering key

**IS-AUD-020 · [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) approved the rule below on 18 December 2026.** IS-DEC-010 fixes the initial cursor. A queue and a checkpoint with the same incorrect order could agree on `NextOperationId`. Verification therefore needs evidence independent of the two sequences being compared.

**Approved rule.** For each operation category, the versioned ordering contract declares one source for every component of the existing seven-part key. Derive a component when its value is uniquely determined by the verified bodies and pinned rules. Preserve a value assigned during construction or scheduling once with its logical owner when it cannot be derived. Resolve that value by scoped identity. Reject missing, conflicting or ambiguous evidence. A failed derivation cannot switch to a different source at restore time. Keep both queue projections as references and preserve the sole `ScheduledOperation` body collection.

**Review boundary.** IS-DEC-012 approves the five logical sources. IS-DEC-013 approves the comparison in §7.6. IS-DEC-014 approves the seven role mappings. IS-DEC-015 settles the clock in §7.7. IS-DEC-016 settles the logical references. IS-DEC-017 settles generation scopes. IS-DEC-018 settles the common counter structure. IS-DEC-019 settles eight sequences. IS-DEC-020 settles six additional identities and two local sequences. IS-DEC-021 settles the event ordinal. IS-DEC-022 settles action commitment order. IS-DEC-023 settles four initial values and increments. IS-DEC-024 settles their capacity and atomic checks. IS-DEC-025 settles the scoped lifecycle response. IS-DEC-026 settles the scoped incident evidence. IS-DEC-027 settles causal admission and FIFO. IS-DEC-028 settles the order within a triggering event. IS-DEC-029 settles logical order evidence. IS-DEC-030 settles the phase-local step count. IS-DEC-031 settles logical phase 1 continuation. IS-DEC-032 settles SCHED-006 recovery evidence. Physical adapters remain proposals.

**Worked counterexample.** Two phase-0 expirations A and B have equal preceding ranks and the same actor rank. Suppose a declared common ordinal scope assigns A the value 8 and B the value 3. Both are due and selectable. B must precede A even if A's ID sorts first. The same incorrect `[A, B]` in both snapshots and a pointer to A would pass a simple equality check. Reconstructing the key independently exposes the error. A counter whose next value is 9 could fit either assignment, so it cannot settle the tie. These numbers illustrate a document review only.

### 7.5 Sources for the five indirect values

**Approved under [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) on 18 December 2026.** Derive both priorities from the pinned ordering policy. Associate the other three values with the root action, actor and operation respectively, within the combat. Keep a non-reproducible assignment only on its logical owner. The two direct values stay on the single [`ScheduledOperation` body](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L375-L409). `ScheduledTimeUs` compares first and `OperationId` remains the final tie-breaker in [the seven-part key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2141).

| Component | Approved source and scope | Candidate restoration check |
|---|---|---|
| `PhasePriority` | Rules pinned by `VersionEnvelope.EventOrderingPolicyVersion` for the operation kind, origin and scheduling context. Include the applicable subphase. | Derive the legal phase and subphase. Check `PhaseHint` against them. The current cursor phase cannot supply the phase of a future operation. |
| `ActionPriority` | The same pinned policy for the category and its exact action kind or frozen definition where applicable. Require a defined rank even for categories without an action. | Resolve the category from the producer. Reject a missing rule. The selection examples in D.13.3 §4.3 do not rank arbitrary expirations or effects. |
| `RootActionSequence` | The root action identified by `(CombatId, RootActionId)`. Keep any necessary assignment on that root. | Resolve the actual root once. Descendants follow lineage and share the root rank. The root ID, a child’s commit ordinal and the next free sequence cannot establish that rank. |
| `ActorSortKey` | The actor identified by `(CombatId, ActorId)` at construction. Derive from the frozen composition and logical identities when uniquely reproducible, otherwise keep the assigned key with the actor. | Resolve the role declared for this category. Preserve the construction rank across death or roster changes. Never substitute a Pal’s owner for the Pal executor. |
| `OperationOrdinal` | The scheduled operation identified by `(CombatId, OperationId)`. Bind the assignment when scheduling, before sorting. Preserve any necessary value with the operation. | Check the same assignment through queue changes and restoration. Removing earlier work cannot renumber survivors. A queue index or a counter for future allocations cannot recover it. |

**Physical shape still open.** D.13.1.3 does not expose an ordinal field. A logical operation binding requires an adapter for both the InputSet and checkpoint. The rank must be available before verifying the first ordered collection. A checkpoint-only field would leave GENESIS unverifiable. No second operation collection or rank-bearing queue reference is proposed.

The versioned contract fixes derivation or retention before restoration. Where an assignment is reproducible, its projection is only a consistency check. If a surviving effect still needs a finished action’s root rank, retain resolvable root evidence for that dependency. Missing required lineage cannot be reclassified as rootless.

### 7.6 Operation categories and missing roles

**Approved under [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md).** The following cases trace the seven kinds in [D.13.1.3 §8.1](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L399-L409) through [D.13.3 §§4–5](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1911-L2011). No new action, hit, effect, reaction or Scheduler phase is created at GENESIS.

#### Approved roles by operation kind

| Kind | Actor for ordering | Root for ordering |
|---|---|---|
| `EFFECT_EXPIRATION` | Recipient of the expiring effect or shield | Follow the originating action for action-derived effects. None for an explicitly autonomous effect. |
| `COOLDOWN_READY_CHECK` | Holder of the cooldown slot | None for the autonomous readiness check. |
| `RESOURCE_REGEN_TICK` | Holder of the resource slot | None for autonomous regeneration. |
| `ACTION_ACTIVATION_CHECK` | Candidate executor, including the Pal itself | None before creation of the action. |
| `ACTION_IMPACT` | Executor of the originating action | Its actual root, shared by descendants. |
| `EFFECT_TICK` | Source actor of the periodic effect | Follow its originating action when action-derived. None for an explicitly autonomous effect. |
| `COMBAT_LIFECYCLE_CHECK` | Subject for an individual check, none for a global check | None for an autonomous system check. |

These choices distinguish the actor whose state expires from the source producing a periodic impact. For a Pal applying an effect to another actor, the tick uses the Pal and expiry uses the recipient. Both follow the same root when action-derived, even after the action completes. A completed action does not erase its provenance.

Resolve the producer and category from pinned context before applying the table. Check the exact timer, resource or cooldown slot and generation. Preserve owner and target references independently. Require explicit evidence for global or autonomous work. A variant outside these cases requires its own mapping. Missing origin evidence cannot convert a required role into an inapplicable one.

The role table concerns independent operations only. Keep resource readiness in 1A distinct from periodic combat effects in phase 3. This decision does not set priority values or authorize any prior action commit at GENESIS.

#### Approved placement of absent ranks

[IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) approves the following comparison only.

For each of `RootActionSequence` and `ActorSortKey`, compare two present ranks normally. When exactly one is legitimately inapplicable, place the present rank first. When both are inapplicable, continue to the next component. Apply this rule uniformly within each dimension, only after preceding components tie. Pin it in the ordering policy before use. A missing required rank invalidates verification even if an earlier component would decide the order.

This fixed placement preserves the order of present ranks and avoids the cycle below. Higher-priority business rules remain in the preceding dimensions.

**Review example.** Suppose three otherwise tied operations have root ranks 1, absent and 2, and actor ranks 3, 2 and 1 respectively. Skipping the root dimension whenever either side lacks a root would put the first before the third by root, the third before the second by actor and the second before the first by actor. This cycle breaks total ordering. It illustrates the risk of a pairwise shortcut without assuming that any current profile admits such a tie. With present ranks first, the order is first, third, second. The actor ranks never override this root comparison.

Respect [CLF-013 §14](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md). Complete an operation and its admitted immediate reactions before the next independent operation reads the latest validated state. Keep an AoE atomic without deciding intra-AoE visibility. A phase already closed at this timestamp cannot reopen when new work arrives. The ordinary key cannot replace causal admission order or bypass eligibility.

### 7.7 Clock, references, generations and counters

**Separate review.** The following bindings complement [CP-AUD-005](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) and [data-schema §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). The clock and logical references are approved. Generation scopes are approved. The counter structure is approved. The first eight sequences are approved. Six additional identities and two local scopes are approved. The event ordinal projection is approved. Action commitment order is approved. The first values and increments of four sequences are approved. Capacity is approved for these four sequences. Lifecycle response is approved within IS-DEC-025. Scoped incident evidence is approved. Causal FIFO is approved. IS-DEC-028 settles the comparator. Producer bindings remain open.

| Evidence | Authority and validation |
|---|---|
| Time origin (IS-DEC-015) | Capture `CombatClock.CombatTimeOriginUs` as immutable `InputSet.InitialSchedulerState.LogicalTimeUs` for this combat, checked against the construction clock before sealing. Compare GENESIS to that value. At later cuts recover the origin from the same immutable input and the current time from the checkpoint. Equality of two projections alone cannot prove a correct construction clock. No universal zero. |
| Ordinary reference | A `PendingOperationRef` carries `OperationId` in the enclosing `CombatId`. If the combat is repeated it must match. Resolve one body and one matching projection under §7.2. A cursor or producer link creates no membership. |
| Immediate reference | A `PendingCausalOperationRef` targets the same kind of scoped body and links to the admitted chain, causal parent and ordering evidence. Verify against the active chain at the cut. At GENESIS there are no such entries. IS-DEC-027 fixes FIFO. IS-DEC-028 fixes the same-event comparator. Producer bindings remain open. |
| Active generation | Key by combat, generator kind, scoped producer or instance and channel. Use `EffectGeneration` for effect-owned expiry, the tick schedule for independently rescheduled channels, `ScheduleGeneration` for a Pal schedule and the applicable slot for cooldowns or resources. Use `OperationGenerations` as the authority only for independent generators. Otherwise compare its entries as projections. |
| Scheduled generation | Compare the body’s captured `Generation` to that exact active producer. A different cooldown at generation 1 cannot validate this one. An obsolete entry grants no right to execute. Preserve counters and future order if obsolete physical entries are omitted. |
| Future allocations | Key `DeterministicSequenceCounters` by combat, namespace and allocation scope. Keep the exact next value for every non-derivable sequence. Distinguish action IDs, root ranks, operation IDs, operation ordinals, events, effects and components where allocated. Never infer the next value from queue length or the largest survivor. |
| Event boundary | Under IS-DEC-021, `CurrentExecutionOrdinal` is the last committed `CombatEvent.ExecutionOrdinal`, absent for an `EMPTY` journal. Preserve the next allocation separately when necessary. The physical adapter for absence remains open. Keep commit sequence, journal position, RNG decisions and `PhaseStepOrdinal` distinct. |

**Allocation question.** IS-DEC-019 and IS-DEC-023 use a monotone sequence per combat for root ranks and a separate one for operation ordinals. Simultaneous producers need a deterministic emission order independent of the queue being built. Retired assignments cannot be reused. The emission rules, starting values for other sequences, scope of additional allocators, same-event producer bindings and proof of progress across later checkpoints remain open.

#### Approved source of the combat time origin

**Approved under [IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md).** Use `InputSet.InitialSchedulerState.LogicalTimeUs` as the immutable record of this combat’s `CombatTimeOriginUs`. IS-DEC-010 already fixes equality at GENESIS.

1. At preparation, compare the initial value with the combat construction clock before sealing the InputSet. Equality with a copied checkpoint alone cannot verify construction.
2. On recovery, verify the InputSet reference, combat identity and integrity. Restore the origin from that input. Require equality with `SchedulerSnapshot.LogicalTimeUs` at GENESIS.
3. At a later verified checkpoint use its logical time as `CurrentTimeUs`. It may equal the origin if work committed at the same timestamp. A current time earlier than the origin fails validation.
4. Never infer the origin from the earliest deadline, a wall clock, a universal zero or a later checkpoint. Missing or contradictory evidence invalidates that path under the existing recovery rules.

**Example.** With an origin of 500 µs and a verified checkpoint at 850 µs, the restored clock retains origin 500 µs and current time 850 µs. A pending deadline of 900 µs stays at 900 µs. The remaining interval is 50 µs. No deadline is rebased.

Generations, deterministic counters and the meaning of `CurrentExecutionOrdinal` remain separate.

#### Approved operation references

**Approved under [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md).** Reuse the enclosing `CombatId` and one `OperationId` as the logical key in both queues. A repeated combat ID must match. A reference never carries a replacement operation body, deadline, rank or generation.

| Reference | Approved resolution |
|---|---|
| `PendingOperationRef` | Resolve exactly one ordinary or deferred pending body by scoped ID. Ordinarily queued work can be due later. |
| `PendingCausalOperationRef` | Resolve exactly one admitted immediate body by the same scoped ID. Also require a verifiable link to its active chain, causal parent and admission order. Check that chain against `CurrentReactionChainId`. |

At GENESIS resolve against `InitialScheduledOperations` and check the matching `StateSnapshot.OperationStates` projection. At a later checkpoint resolve against its operation states, including operations created since GENESIS. Never require a later operation to have existed at construction. Preserve the explicit empty initial causal queue.

Apply §7.2 in both directions. Each pending body belongs exactly once to the correct queue. Reject unresolved, ambiguous, duplicate, cross-combat or overlapping references. A cursor or producer may point to an existing member without adding a second membership.

**Example.** An ordinary operation O and a reaction R admitted after GENESIS may be pending together. R resolves in the current checkpoint under its chain before O can run. Putting R in both queues fails verification even if both references identify the same body.

The exact encoding, sibling ordering algorithm, generation scopes and counter allocation remain separate.

#### Approved generation scopes

**Approved under [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md).** Resolve one active generation by combat, generator kind, exact producer identity and scheduling channel. The producer owns the active value. A scheduled operation retains the value captured when that deadline was created. Its `OperationId` identifies the work but cannot establish whether the producer has since replaced it.

| Producer | Approved scope and active source |
|---|---|
| Effect or shield expiry | Use `EffectGeneration` for effect-owned expiry. For a shield with independent expiry use the shield instance and its `Generation`. Never create two expirations for one deadline. |
| Periodic effect | Use the effect instance and tick channel. An independently rescheduled channel owns its generation. Share the effect generation only if the pinned policy couples invalidation. |
| Cooldown or resource | Use the actor and exact ability, cooldown group or resource slot, including charge or channel when independently scheduled. |
| Pal attack readiness | Resolve the Pal’s own schedule and `ScheduleGeneration`. Check the cycle and operation link independently of the owner’s schedule. |
| Independent Scheduler generator | Use the scoped `OperationGenerations` entry only when the scheduling contract assigns ownership there. Otherwise its entries are projections of producer state. |

**Check.** Resolve the generator and channel before comparing values. A matching generation clears only this check. A proven superseded deadline cannot execute. If it is still presented as executable, reject that inconsistent projection. Missing, ambiguous or contradictory active-generation evidence blocks verification rather than proving obsolescence. Preserve counters and future order under CP-AUD-005.

**Example.** A refresh replaces expiry generation 1 at 5 s with generation 2 at 8 s. The old expiry cannot end the effect at 5 s. Another effect at generation 1 cannot validate it. An independent tick channel keeps its own schedule unless its policy also invalidates it.

IS-DEC-017 leaves counter allocation, numeric representation, overflow, the treatment of non-replaceable work and causal sibling ordering for separate review.

#### Approved deterministic sequence counters

**Approved under [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md).** [CP-AUD-005](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) already requires preservation of every deterministic next value that cannot be reconstructed unambiguously. The approved logical record specifies how to identify each such value at a durable boundary.

| Logical element | Approved meaning |
|---|---|
| `CombatId` | Inherited from the enclosing record. A repeated ID must agree. |
| `Namespace` | Identifies the allocated sequence, for example operation IDs or operation ordinals. Keep distinct sequences separate even if their numbers coincide. |
| `AllocationScope` | Exact scope declared by the pinned allocator, such as the entire combat or a producer and channel. No implicit default. |
| `NextValue` | When available, exact next allocation at this boundary, distinct from an existing assignment or the last published event. IS-DEC-024 permits an exhausted state without a numeric successor for four sequences only. |

Require exactly one authoritative state per active key with an exact next value unless exhausted under IS-DEC-024. When reproducible, derive it only from complete verified evidence and pinned rules. Otherwise preserve it once in `DeterministicSequenceCounters`. A missing required entry, duplicate key, wrong scope or inconsistent value invalidates the path. Do not repair a counter from queue length or surviving IDs.

At GENESIS compare with `InitialSchedulerState.DeterministicSequenceCounters` after initial scheduling. At a later checkpoint use `SchedulerSnapshot.DeterministicSequenceCounters` at the same durable boundary as the operation states. A zero phase step count or empty event prefix does not reset previously allocated sequences.

**Example.** In an illustrative increasing sequence with unit steps, operations 1 through 8 were allocated and only 2 and 5 remain pending. The next value is 9. Neither the two remaining entries nor the maximum surviving ID proves it. If the allocation history cannot be reconstructed, the stored value is required.

Additional namespaces and scopes, other numeric conventions and exhaustion behavior outside IS-DEC-024 remain separate. Do not introduce a second journal, RNG, command or commit cursor.

#### Approved namespace inventory and allocation scopes

**Approved under [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md).** Start with the eight logical sequences below, each scoped to one combat. These are distinct allocation purposes. A namespace requires a stored counter only when the sequence actually exists and its next value cannot be reproduced uniquely under IS-DEC-018. An opaque ID need not be numeric. See [D.13.1 §13](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L721-L731) and [D.13.3 §8](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dcee5a201ae16281e770a9a5a5d0bf0df89590de/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2141).

| Approved namespace | Allocation boundary within one combat |
|---|---|
| `ActionId` | One identity for each newly created action, including a child. |
| `RootActionSequence` | One rank for each new root. Descendants reuse the root rank. |
| `OperationId` | One identity per newly scheduled operation. A second reference to the same body allocates nothing. |
| `OperationOrdinal` | One ordering assignment at scheduling for each independent operation. No renumbering when earlier work disappears. |
| `EventId` | One identity per published event. |
| `ExecutionOrdinal` | Strict publication order in the existing combat journal. Reuse its authority. A separate next value is needed only if the verified journal and rules cannot determine it. |
| `EffectInstanceId` | One identity per new effect instance. Refresh of the same instance preserves its ID even if its generation changes. |
| `DamageComponentId` | One identity per new damage component, including distinct components of a single impact. |

**Approved common allocation rule.** Use deterministic creation or publication order for each sequence. Commit the allocation atomically with the associated durable state. Restoring an existing object, retrying an already committed transition or removing an obsolete entry consumes no new value. Never reassign a committed identity. This does not impose contiguous numbers or a shared counter.

**Review example.** A new root and its child have two action IDs and one root rank. If they schedule three independent operations, there are three operation IDs and three operation ordinals. Restoring that checkpoint consumes none. A causal reaction still needs an operation identity, but the independent ordering key does not determine causal admission order.

#### Approved additional identities and local cycles

**Approved under [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md).** Apply the common allocation rules to the following six runtime identities within `CombatId` and two producer-local sequences. These are logical scopes. Under IS-DEC-018, a uniquely reproducible value requires no additional stored counter.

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

**Evidence.** See the [D.13 annex](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) on runtime identity (§13 of D.13.1), projectile identity, shield instances, modifier contributions, offensive snapshots and Pal schedules. The [checkpoint schema §3.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) requires tick history and a current chain reference. These contracts establish the objects and their relationships. IS-DEC-020 establishes the scopes above.

**Example.** Two Pals can each be on cycle 3 because their actor IDs distinguish the cycles. If the first Pal’s attack rate changes, preserve its cycle and invalidate its old deadline under IS-DEC-017. The second Pal’s cycle and generation remain untouched.

Keep existing RNG, journal, command, commit and phase cursors separate. IS-DEC-020 does not decide counter initialization, tie-breaks, exhaustion, the meaning of `CurrentExecutionOrdinal`, tick restart policy, chain admission order or the visibility of individual AoE sub-impacts. Additional producers still require a closure review.

#### Approved interpretation of CurrentExecutionOrdinal

**Approved under [IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md).** At a durable boundary, interpret `CombatClock.CurrentExecutionOrdinal` as the ordinal of the last committed domain event visible in the verified journal prefix. Derive it from `CaptureBoundary.JournalPosition` without adding a field to the Scheduler snapshot. [D.13.3 §2](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) names the clock field. [Checkpoint §3.2 and CP-INV-005, 015 and 016](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) establish the journal evidence and distinguish commit sequence from event ordinal.

| Durable boundary | Approved clock projection |
|---|---|
| GENESIS with `EMPTY` | Absent. No ordinal sentinel. |
| POST_COMMIT with `EMPTY` | Absent even if technical transactions have committed. |
| POST_COMMIT with `EVENT_PREFIX` | Equal to `LastEventExecutionOrdinal` after verification of the prefix and its last hash. |
| Further commit without a domain event | Preserve the previous journal position and clock projection. |
| Commit with several events | Use the final committed event in publication order. |

Reject a contradictory clock projection or unverifiable journal position for the affected recovery path. After replay, use the prefix reached at the restored boundary. A newer event outside that prefix cannot supply the clock value.

**Example.** If the verified prefix ends at ordinal 42, a transaction with no domain event leaves the clock at 42. If the next transaction publishes events 43 and 44, the clock becomes 44 on commit. These illustrative values impose no contiguous numbering. Never infer the next allocation by adding one without an approved allocator rule.

**Remaining producers.** Keep `CommitSequence` with the transaction boundary, command positions with the command stream, `DecisionLedgerOrdinal` with its ledger and `PhaseStepOrdinal` with the phase cursor. The action-specific `CommitOrdinal` in D.13.2 §15 is governed by IS-DEC-022. Do not equate it with a transaction sequence or event ordinal. The clock adapter for absence, same-event producer bindings and capacity outside IS-DEC-024 remain open.

#### Approved action commit ordinal

**Approved under [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md).** Interpret `ActionCommitRecord.CommitOrdinal` as the strictly increasing order of successful action commitments within one `CombatId`. [D.13.2 §§15–16](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) names the field and assigns same-time ordering to the Scheduler. [Recoverable Execution §5.1](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) describes atomic commitment and retry by `CommitId` and `ActionId`. Neither establishes an alias with the transaction sequence.

- Assign one ordinal when an action successfully transitions from `REQUESTED` to `COMMITTED`. Persist it atomically with the record. A child receives one only if it has its own action commitment.
- Preserve the original value on replay or retry of that commitment. Rejection, rollback before commit, an unrelated transaction or subsequent cancellation creates no new commitment. Cancellation does not erase the existing record.
- Use the Scheduler’s validated order for equal timestamps. A single commitment publishing several events still receives one action ordinal. `CommitId` identifies the record, `CommitSequence` orders durable transactions and `ExecutionOrdinal` orders domain events.
- Apply IS-DEC-018 to the next value. Require one verifiable ordering per combat, without assuming gapless numbering or creating a second authority. A missing required ordinal or two distinct commitments claiming the same rank fail verification.

**Example.** An action commits and publishes two events. A separate technical transaction then commits without an event. The action still has one ordinal, the clock points to the second event, and only the transaction position advances during the technical commit. Replaying a lost acknowledgement returns the same action record.

IS-DEC-023 subsequently fixes the first value and increment for new combats. The action history adapter and same-event producer bindings remain open.

#### Approved numeric rules for four combat sequences

**Approved under [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md).** For a new combat using this policy, start each of the following independent sequences at 1 and advance its next value by one for every new durable assignment. Pin the policy before construction. Never renumber an existing combat or infer compatibility with an earlier revision.

| Sequence | What consumes one value |
|---|---|
| `RootActionSequence` | Creation of a root action. Descendants reuse the root rank. |
| `OperationOrdinal` | Scheduling a new independent operation, including during preparation. |
| `ExecutionOrdinal` | Publication of one durable domain event, in journal order. |
| `ActionCommitRecord.CommitOrdinal` | One successful action commitment under IS-DEC-022. |

**Atomicity.** Commit all affected advances with their facts. Rejection, rollback or retry of a committed fact consumes no additional value for that fact. A separately recorded rejection event still takes its own event ordinal. A later cancellation never frees an assigned value. The surviving queue may have gaps.

**Recovery.** Preserve IS-DEC-018. Use the actual boundary after initial scheduling. An empty journal means the current event ordinal is absent under IS-DEC-021, while the first event allocation is 1. Do not initialize all four sequences to 1 on restore.

**Example.** If the next action ordinal is 4 and the next event ordinal is 11, one successful commitment publishing three events uses action rank 4 and event ranks 11, 12 and 13. After commit the clock displays 13. The next values are 5 and 14. A retry leaves them unchanged.

**Remaining producers.** No numeric conversion is proposed for opaque IDs, including `CommitId`, `AttackCycleId` or chain identities. The committed tick ordinal is channel-local. `PhaseStepOrdinal` counts completed steps and retains its approved initial zero. Generations identify revisions. Transaction, command and RNG cursors retain their own authorities. No extra counter follows from a reference alone.

#### Approved capacity and exhaustion rules

**Approved under [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md).** For the four sequences in IS-DEC-023 only, use the positive signed 64-bit range, from 1 through `M = 9 223 372 036 854 775 807` inclusive. This is the approved logical limit. D.13.4 §23 covers damage arithmetic and does not decide the range of these sequences.

**Last assignment.** Use the last value once. A sequence is either `AVAILABLE` with its exact `NextValue` or `EXHAUSTED` with no numeric next value. The latter is an approved extension to the IS-DEC-018 representation for this boundary only. It must be explicit or uniquely derivable from verified evidence. A missing required count is never proof of exhaustion. Do not wrap, clamp, reuse a value or calculate `M + 1`.

**Atomic check.** Determine new assignments after resolving retries. For each affected sequence with next value `n` and positive demand `k`, check `1 ≤ n ≤ M` and `k − 1 ≤ M − n` before computing a last value. Require every affected sequence to pass before publishing any change. An exhausted sequence can satisfy only zero demand. When the check succeeds, the last assigned value is `n + (k − 1)`. If it equals `M`, commit exhaustion with the facts. Otherwise commit its successor.

| Starting state | Demand | Expected result |
|---|---|---|
| Available at `M − 1` | Two events | Assign both final values and mark the event sequence exhausted. |
| Available at `M − 1` | Three events plus a new action commitment | Reject the whole transaction. No event, action rank, cost or cooldown change becomes durable. Two event values remain available. |
| Exhausted | Retry of the last successful transaction | Return the original result without allocating. |
| Exhausted | One new assignment | Report a deterministic capacity failure and preserve the last valid boundary. |

**Recovery.** Preserve exhaustion on restore. A valid checkpoint containing an exhausted sequence is still a valid historical state. Do not rewind to recover capacity or issue a rejection event from an exhausted journal. Distinguish an insufficient batch from a corrupt checkpoint. IS-DEC-025 fixes the scoped lifecycle response below. IS-DEC-026 settles the four specific codes and logical evidence. Field bindings, physical representation and unrelated numeric domains require separate review.

#### Approved lifecycle response to capacity failure

**Approved under [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md).** This clarification of complete recovery applies only to mandatory work after combat admission. See [Recoverable Execution §§3–4 and R05](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) and the [approved abort record decisions](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md).

1. Honor an existing terminal state or committed retry first. A successful FinalCommit can use the last event ordinal for `COMBAT_FINALIZED`. Exhaustion alone permits further otherwise legal work with zero demand on that sequence.
2. If a required transition cannot fit, preserve the rejected transaction's starting boundary and lifecycle status. Move technical availability from `EXECUTING` to `INTERRUPTED` and then `RECOVERING`. This includes a mandatory three-event batch with two values left. Never skip, shrink or split required work to fit.
3. Verify the scope, counters, demand and pinned rules. Assess the latest verified checkpoint, eligible older checkpoints if invalid and full replay where applicable under R05. Missing or contradictory evidence follows ordinary recovery review. Never infer a capacity block from missing data, rewind for space or repeat identical failed attempts without new evidence.
4. For this case only, complete recovery requires both verifiable restoration and the ability to execute the next mandatory transition. Resume if a lawful continuation exists. A valid restored boundary can still be blocked. Only if every lawful path demonstrably reproduces the unavoidable block and no terminal result exists may the existing atomic, idempotent `AbortCommit` persist `ABORTED` and one technical `CombatAbortRecord` outside the event log. Preserve verified recovery evidence and `LastVerifiedDurablePoint`. No `CombatResult`, finalization event, outcome, rewards, progression or restart under the same combat identity follows an abort.

Optional inputs, pre-admission failures, incident codes, evidence encoding, retry limits and mode-specific compensation remain outside this approval.

#### Approved capacity failure evidence

**Approved under [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md).** [ABR-DEC-05 and ABR-DEC-06](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md) and [data-schema §§4.2–4.6](SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) distinguish attempt outcome, checkpoint validity, verified point, root cause, terminal reason and failure phase. IS-DEC-025 allows a verified restoration with blocked continuation. A successful checkpoint evaluation remains `ACCEPTED`. For that specific recovery attempt, use `AttemptStatus = FAILED` if continuation is proved impossible by capacity, while its verified point remains eligible for `LastVerifiedDurablePoint` and references the actual `SourceRecoveryAttemptId`. This is an approved clarification of attempt success for the IS-DEC-025 case.

| Existing dimension | Approved value | Required meaning |
|---|---|---|
| `RootCauseCode` | `SEQUENCE_CAPACITY_INSUFFICIENT` | Verified required demand exceeds available capacity under IS-DEC-024, including insufficient nonzero capacity. |
| `RecoveryFailureCode` | `REQUIRED_TRANSITION_CAPACITY_BLOCKED` | This path reached a verified boundary and cannot execute the mandatory transition. |
| `AbortReasonCode` | `NO_CAPACITY_FOR_REQUIRED_TRANSITION` | IS-DEC-025 terminal conditions proven, all lawful paths assessed. |
| `FailurePhase` | `CONTINUATION_VALIDATION` | Irrecoverability established during validation of the required continuation after restoration. |

**Required evidence.** Each attempt using the capacity failure code must carry an immutable, integrity-covered logical proof (inline or through the approved authoritative payload mechanism). Bind it to that attempt, its exact verified target boundary and pinned rules and inputs. Identify the required atomic work by its existing stable identity or unambiguous reproducible locator, without allocating a new domain identity. Prove that the work is mandatory and identify each positive new demand after resolving retries. For each affected key among the four sequences, retain the exact verified state, `NextValue` only when available, and exact demand in the logical evidence. At least one must fail the IS-DEC-024 capacity predicate. Reuse the authoritative boundary for counter verification. Evidence is not an allocator or an event. Avoid overflow when verifying the predicate. Physical types and demand encoding remain open.

Before terminal publication, retain the ABR checkpoint evaluation and attempt records, the basis for any path's ineligibility and the proof why every eligible path must reproduce the mandatory block. A deterministic proof at the verified boundary can establish equivalence without fabricating or repeating attempts. `TerminalFailureAttemptId` must identify the actual last failed attempt establishing no remaining path. A verified point may reference that same failed attempt. Never claim exhaustion, capacity failure, checkpoint rejection or completed recovery from absent or contradictory evidence. Use the existing optional diagnostics only for nonessential context. Do not treat capacity failure as corruption, a gameplay outcome or the generic candidate `RECOVERY_POLICY_EXHAUSTED`.

| Illustrative situation | Approved classification example |
|---|---|
| Valid checkpoint, two event values remain, mandatory three-event batch, no lawful continuation | Checkpoint accepted, attempt failed for capacity, verified point retained, capacity-specific abort if IS-DEC-025 conditions hold. |
| Checkpoint invalid, older verified path permits progress | Preserve actual checkpoint rejection and resume; no capacity-specific abort. |
| Last event value used in durable FinalCommit | Existing terminal result, no capacity incident or abort. |

The four codes, narrow attempt semantics and immutable evidence requirement are approved within IS-DEC-026. No exhaustive taxonomy, field naming/physical layout, new retry policy, broader status meanings or ABR schema migration is approved.

#### Approved causal admission and ordering

**Approved under [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md).** [D.13.3 §§5 and 7–8](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) require a logical reaction queue, no stack recursion and closure before the next independent operation. [CLF-013 §14](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) approves this barrier and AoE atomicity. [Recoverable Execution §5.4](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) now uses the same `OperationId` as §6.1 for each one-to-one immediate reaction operation.

- The admission transaction creates one authoritative operation body and one causal queue reference under the active chain, together with the triggering facts and deduplication evidence. Use the existing `OperationId` as the admitted operation's identity, including in the draft reaction identity role. Do not introduce a second allocator or domain identity for that one-to-one role. Multiple distinct admitted operations receive distinct operation IDs. A reaction requiring a different logical grouping needs separate review.
- Preserve the exact `TriggerEventId`, parent action when required, root action and chain links. Admission establishes eligibility once under its declared policy; execution respects declared continuation and invalidation constraints. Never discover new eligibility retrospectively on restore.
- Use a chain-scoped increasing `CausalAdmissionOrdinal`: scope (`CombatId`, active chain identity), first value 1 for a new chain, step 1 per newly admitted operation. Assign the stable order in the same commit as the admission. Within an atomic batch, order admissions by their triggering events' assigned `ExecutionOrdinal`; for one event use an explicit pinned deterministic producer order for all admitted siblings. Require a complete tie-break for every admitted batch before allocation. IS-DEC-028 defines that rule. Its policy fields remain open. No worker order, hash iteration, memory address or independent scheduler priority supplies a default.
- Execute the oldest pending admitted operation first, in increasing admission order (FIFO). New admissible descendants append after pending siblings in the same chain, even if they are caused by an earlier reaction. They cannot interrupt an atomic operation or AoE. Independent operations remain blocked until the chain closes. This policy does not reopen a closed phase or grant new eligibility.
- Preserve identities, ranks and exact pending order on restore. Removing or resolving an entry never renumbers survivors or frees its value. Use IS-DEC-018: derive the next value only from complete verified admission evidence; otherwise preserve the counter once scoped to the chain. Closing a chain does not restart its counter; a distinct new chain has its own initial value. No active chain or rank is allocated at strict GENESIS. Numerical capacity, overflow, field encoding, same-event producer bindings and phase step numbering remain for separate review.

| Boundary | Pending order |
|---|---|
| Source admits A then B in one atomic commit | A(1), B(2) |
| A resolves and admits C in the same chain | B(2), C(3) |
| Restore after durable A resolution | B(2), C(3), next rank 4 |
| Restore before A resolution commits | A(1), B(2), next rank 3 |

The example illustrates FIFO and durable identity. No additional eligibility or intra-AoE visibility rule follows.

##### IS-DEC-027 — Replay review

**Approved in scope on 19 December 2026.** The following documentary checks explain the one-to-one immediate reaction case. They are not executed tests.

**What the existing rules establish.** [CLF-013 §14](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) requires closure before independent work proceeds. [D.13.1 §§11–13 and D.13.3 §§5–9](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) describe the causal graph, trigger-specific deduplication, local queue and AoE barrier. They do not settle whether a new child can overtake an already admitted sibling. Acyclic ancestry alone permits both A → B → C and A → C → B when only A causes C and A precedes B. Choosing FIFO preserves the precedence of B even if A generates more work. This can change observable combat state. For example, if B grants a shield and C inflicts damage, FIFO lets B act before C. This illustration assumes both reactions remain eligible and defines no shield or damage rule.

**Identity and atomicity.** Use one identity (`CombatId`, `OperationId`) for the admitted operation. Keep its transaction of admission distinct from its later transaction of resolution. A committed admission establishes pending work, not a committed resolution. A retry of the source must return the original admissions without new IDs or ranks. A retry of a resolved operation must return its committed outcome. A repeated identity with different canonical content is an integrity conflict. The trigger policy still decides which candidates qualify and which duplicates to suppress before new admissions receive ranks. Neither the queue rank nor a new operation ID may bypass that policy.

**Ordering and evidence.** The approved key for the next rank under [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) is (`CombatId`, `CausalAdmissionOrdinal`, active chain identity). A fresh chain begins at 1. Increment by 1 for each new admission in the same commit as the triggering work. Within that batch, take the increasing event publication order. For reactions to the same event, require a complete deterministic producer order before allocating IDs and ranks. IS-DEC-028 specifies the tie-break. A queue sorted by ranks alone cannot prove that the ranks were assigned correctly. Replay needs the pinned producer policy, trigger and deduplication evidence and the actual committed admissions. The admission rank belongs to the causal work, with one authoritative source. [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) keeps queue references free of competing values. Preserve the active chain, the ordered pending references, the operation states and the authoritative next value at the same boundary. Never derive progress solely from surviving entries or allocate an independent `OperationOrdinal` for immediate work.

**Documentary checks of the approved rule.** Assume chain K with A(1) and B(2) admitted in that order, next 3. A would admit C. These cases are reasoning examples only.

| Durable evidence at recovery | Required consequence under FIFO |
|---|---|
| Source commit absent | No durable A or B from that source. Resume the source atomically under its pinned rules. |
| Source committed, acknowledgement lost | Recover A and B once. Neither is resolved merely because admission succeeded. |
| A resolution interrupted before commit | A and B remain pending. No C, partial effect or durable counter advance from A. |
| A resolution and C admission committed, acknowledgement lost | Restore B(2), C(3), next 4. No duplicate A effect, C admission or RNG consumption. |
| B subsequently commits without further admissions | C(3) remains, next 4. Neither queue length nor the first remaining rank resets the counter. |
| Duplicate rank in K, wrong chain, missing causal parent evidence, mixed commit boundaries or reversed B/C projection | Reject that recovery candidate under the existing verification and fallback rules. Do not repair by sorting or infer terminal abort. |
| Two producers eligible for one event, no pinned tie-break | The source order is underdetermined even if the saved list looks sorted. No arbitrary order is valid for replay. |

**Boundaries of the vote.** An AoE finishes its atomic batch before any of its pending reactions execute. Respect existing continuation, death, invalidation and reentrancy rules. FIFO cannot establish chain termination, reopen a closed phase or grant eligibility. No precedence among producers of a single event, new reaction grouping, intra-AoE visibility, later phase numbering, physical representation, migration or capacity policy is selected here. The four-sequence limit and capacity incident codes in IS-DEC-024 to IS-DEC-026 do not extend to this local rank. A later binding review must establish how admission evidence survives after the parent leaves the pending queue.

#### Approved order within one triggering event

**Approved under [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md).** FIFO preserves an established order. Two distinct immediate operations produced by a single event share its `ExecutionOrdinal`. A tie-break must therefore exist before the source assigns operation identities and admission ranks. [D.13.1 §§11–13](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) defines causal links and trigger-specific deduplication. [CLF-010 and CLF-011](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) reserve gameplay choices such as competing death-prevention priorities. No general precedence between passives follows from IS-DEC-027.

**Approved comparator.** Apply only to distinct eligible immediate outputs of the same confirmed event after the mechanic has settled eligibility, reentrancy, deduplication and any exclusive choice. Use the policy pinned by `VersionEnvelope.EventOrderingPolicyVersion` together with the frozen rules and configuration. Compare the three logical components in ascending lexicographic order.

| Component | Source before new admissions |
|---|---|
| Trigger definition rank | An explicit, unique ordering position for each competing `TriggerDefinitionId` in the applicable policy context. Respect any approved gameplay precedence. Never infer priority from the spelling of an ID. |
| Producer occurrence rank | Within that definition, the stable order of its actual source instances. Use the pinned producer list or a uniquely reproducible order of the pre-existing sources. An actor rank alone cannot distinguish multiple instances on that actor. |
| Output position | Within that producer occurrence, the deterministic position of each emitted operation in its declared output sequence, including any required target or component order. A singleton has a single position. |

These positions are logical inputs to sorting, with no new persistent sequence. Require each component to be fully determined from pre-allocation evidence. A valid existing policy can supply that order. Resolve the event group as a whole before allocating. Never use newly assigned `OperationId`, `CausalAdmissionOrdinal`, future reaction results, RNG drawn for sorting, thread order, hash enumeration, queue position or an ordinary Scheduler key to break a tie. Preserve already committed evidence on retry. Do not re-evaluate eligibility against later combat state.

**Failure and replay.** For a missing binding, conflicting policy or identical full key on two distinct outputs, fail validation of the affected atomic unit before publication. Never silently discard a distinct output or infer an abort. A verified retry returns the prior outcome. Validate a recovery candidate against the pinned source order and original facts. If unverifiable, use existing fallback. The requirement concerns sufficient proof, with storage layout still open.

**Illustration.** Event E has outputs P(20,1,1), Q(10,2,1) and R(10,2,2). Every enumeration yields Q, R, P. If a previously admitted B is pending, the queue becomes B, Q, R, P. A later event cannot insert ahead of that batch by having a lower definition rank. Two distinct outputs both labelled (10,2,1) require resolution by the producer contract before publication.

**Excluded.** No concrete definition priority, source list, target ordering, death-prevention or death-passive precedence, eligibility, RNG policy, new allocator, physical fields or phase step rule is approved here. Exact domain bindings remain necessary before implementation.

#### Approved producer order evidence

**Approved under [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md).** After some siblings leave the queue, verify the original order under IS-DEC-028 using the following evidence.

1. For each nonempty group of immediate admissions from one event, bind the original group to the combat, triggering event and its ordinal, chain, required parent and root, pinned policy context and original source facts. Use the existing source commit. Do not introduce a second queue or event.
2. For every admitted operation, identify the definition, exact producer instance and emission slot (including any required target or component). Link the three pre-allocation positions to the committed operation and admission rank. Neither allocated value establishes its own priority.
3. For each component, use one authority under the pinned producer contract. Derive the position when the retained immutable facts uniquely determine it. Otherwise retain the minimum exact pre-allocation evidence in the same atomic commit. Missing order at admission still fails IS-DEC-028. Storing an arbitrary choice cannot repair it.
4. Verify the complete ordered group against the original admissions, including operations already resolved or invalidated. Check one-to-one correspondence, policy, source, order and ranks before relying on the pending projection. Reject missing, duplicated, extra or substituted members. Use the existing recovery fallback when unverifiable. Never rerun eligibility against later state.

**Example.** If the source admitted Q, R, P and Q has resolved, R, P is a valid pending projection only with evidence of Q and its resolution. A sorted R, P alone cannot distinguish that history from an omitted Q. Existing verified records may suffice. No duplicate record is required.

**Outside this decision.** Physical fields, retention duration, producer-specific priorities, new counters, phase progress and changes to fallback remain open.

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

**POST_COMMIT guardrail.** The approved initial absences do not apply after a completed impact. R03 lists causal admission, queues and cursors in the atomic Scheduler operation. At a durable cut with an admitted reaction, preserve the current phase, reaction chain, exact next causal work, counters and the independent continuation. Finish the chain first, then recheck the independent candidate against the resulting state, cancellation rules and any terminal condition. No capture is permitted inside the impact or an AoE. No intra-AoE visibility rule is chosen. IS-DEC-030 settles the phase-local count in §8.3. IS-DEC-031 settles the logical mappings and continuation evidence in §8.4. Physical bindings remain open.

**Approval boundary.** The combat lifecycle status, Scheduler adapters, POST_COMMIT numbering, migration, mode payloads, command cursors, hash formats and complete InputSet remain outside IS-DEC-010. The execution phase and the daily Family Brawl status are distinct.

### 8.3 Approved phase progress after GENESIS

**Approved under [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md).** [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) fixes the states and initial zero. [CP-DEC-05](../decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) and [CP-AUD-005](AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) require an exact continuation. [D.13.3 §§4–9](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) places local reactions before the next independent impact. [R03 and §§5.1–5.4](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) separate the source operation, admission within that operation and subsequent atomic reaction processing.

**Approved rule.** Count completed logical units of phase work within one combat, logical timestamp and phase. A count of emitted events or admitted outputs would depend on the contents of an operation. A count of storage writes would depend on the persistence adapter.

- Begin at zero for each new timestamp and phase pair. Keep the same count across subphases 1A, 1B and 1C and local reaction chains. Preserve the final value at `CLOSED`. Never reset on restore, retry or a subphase change.
- Increment once, atomically, on first durable completion of a distinct unit of phase work. A separately committed `ActionCommit` in the phase or a `SchedulerOperation` counts once. An AoE counts once across all targets. An operation with its own durable `SKIPPED`, `CANCELLED` or `STALE` outcome also counts once. Changes to other entries inside that unit add no steps.
- Admission, emitted events, sub-impacts and nested effects add no separate steps. Each later, separately committed immediate reaction operation advances the same phase count once. Preserve FIFO, the chain, the pending projection and the independent continuation at that boundary.
- Pure entry, subphase transitions, closure, checkpoint capture and acknowledgement retries add zero. An empty phase may close at zero. Preserve explicit phase state and sufficient evidence of the exact subphase and continuation. A count alone cannot distinguish entry from closure or locate the next action.
- A failed uncommitted attempt leaves the previous durable position intact. A verified retry reuses its outcome. Reject an inconsistent recovery candidate under the existing checks. Never infer the count from queue length, event ordinals or admission ranks.

**Example.** Starting at zero, an AoE admits Q and R and commits at 1. Q commits at 2. A lost acknowledgement and retry of Q leave 2, with R next. R commits at 3. Pure closure retains 3. A newly selected phase starts at 0. No new checkpoint or transaction is required between these logical states.

**Limits.** This decision does not introduce new transaction boundaries. Concrete readiness and selection units, subphase encoding, other producer mappings, terminal finalization, capacity, migration and intra-AoE visibility remain separate. No approved GENESIS value, gameplay priority or eligibility rule changes.

### 8.4 Approved phase 1 continuation

**Approved under [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md).** Under [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md), a pure transition may leave the step count unchanged. At the same instant, phase 1 can be `IN_PROGRESS` with two completed steps both at the end of 1B and on entry into 1C. An empty ordinary queue cannot establish which requests await commitment. [D.13.3 §§4.1–4.4 and 9 and D.13.2 §7](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) describe the order and final eligibility check. [R03 and §§5.1–5.2](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) govern atomicity. The mapping below is approved within its stated scope.

| Subphase | Work and counting rule | Continuation at a durable boundary |
|---|---|---|
| 1A · `TIME_READINESS` | Count each separately completed `RESOURCE_REGEN_TICK` or `COOLDOWN_READY_CHECK` once, with its own operation outcome. A derived readiness or lock check adds zero. | Verify the completed work and next eligible operation against the slot, generation, timestamp and pinned order. Never credit a committed tick twice. |
| 1B · `ACTION_SELECTION` | Count each independently committed `ACTION_ACTIVATION_CHECK` once, including a durable no-selection outcome. Pure candidate evaluation adds zero. | Preserve which checks finished, their ordered selected requests or explicit no-selection outcomes, and the next check or end. Selection consumes no activation cost and grants no commitment. |
| 1C · `ACTION_COMMIT` | Revalidate each pending request against current state. Count each successful separate `ActionCommit` once. A rejection grants no action commitment ordinal. Count a rejected check only if it completes its own distinct durable Scheduler operation under §8.3. | Verify the processed outcomes and next pending request or end. A confirmed rejection must not become a fresh request on recovery. Preserve applicable actor and timestamp guards. Reuse an existing successful result on retry. |

**Cursor.** For phase 1, `NOT_STARTED` means enter 1A and `CLOSED` excludes further work at that instant in this phase. For `IN_PROGRESS`, require exactly one verifiable continuation comprising the current subphase and the next independent unit or explicit end of that subphase. Retain the completed prefix and outstanding choices in the applicable deterministic order, with stable references to the original evidence. A transition requires completion of the preceding subphase. Never reopen it. Preserve any active causal chain and its suspended continuation. Process that chain first, then recheck the independent candidate. No request is made executable in two queues.

**Durability.** Bind the cursor, effects, outcomes and remaining work to the same durable boundary. Reuse existing records if they uniquely establish the continuation under frozen rules. Otherwise preserve the missing evidence atomically before exposing that boundary. A purely speculative choice lost before commit restarts from the previous proven point. A durable transition into 1C must account for all selected requests, including an explicit empty result. Never recompute committed choices from later state or repeat a committed draw. Missing or conflicting proof invalidates the recovery candidate under the existing fallback. No guessing from `PhaseStepOrdinal`, `NextOperationId` or queue length.

**Example.** One resource tick commits at count 1. Pure entry into 1B leaves 1. A separate activation check selects request A and commits at 2. Pure entry into 1C leaves 2 and A pending. Before commitment, a crash restores A pending at 2. After commitment, a lost acknowledgement returns the established result at 3. No second charge occurs.

**Scope.** No new transaction, mandatory checkpoint between subphases, priority table, actor limit, RNG policy, physical field layout, lifecycle change or global contract approval. Existing rules for durable operation outcomes and phase transitions remain intact.

### 8.5 Approved recovery evidence for SCHED-006

**Approved under [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md).** This decision concerns recovery evidence only.

**Existing rule.** [Chapter 13, T147 and T150](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) records explicit approval of SCHED-001 through SCHED-018 and PAL-001 through PAL-008. SCHED-006 limits each actor to one ordinary activation per logical timestamp. [D.13.3 §4.4](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) uses recommendation wording. The T147 decision establishes its approved status. See also D.13.3 §9.2, D.13.6 §§6 and 8 and PAL-INV-009. [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) preserves applicable guards and grants no new actor limit. Its exclusion leaves the existing rule intact.

**Evidence gap.** The same phase count could result from a committed check with no selection or from a successful ordinary action. A queue can be empty in both cases. [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) orders successful commitments, including separately committed children. That ordinal alone cannot classify an ordinary activation. A zero-cost action can consume the allowance without a resource delta.

#### Approved recovery contract

1. **Scope.** At a durable cut, for each relevant (`CombatId`, executing `ActorId`, logical timestamp in microseconds), prove either no successful ordinary commitment or exactly one, identified by its original `CommitId` and `ActionId`. Use `CommittedAtUs` for a success. Match the executor under [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) and CORE-002. Each autonomous Pal has its own key, even with a shared owner. Existing owner, death and eligibility checks still apply under [CLF-001–015](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md).
2. **Classification.** Join the verified `ActionCommitRecord` to the original action and its pinned definition, kind and causal origin under D.13.1 §6 and D.13.2 §§15–16. Count independent ordinary activations, including an ordinary class skill, basic attack or autonomous Pal basic attack. Child combos, triggered reactions and individual impacts do not consume an ordinary activation. A child may still have its own commitment ordinal. Missing classification evidence cannot establish an exemption.
3. **Atomicity.** Readiness, selection, rejection and rollback before commitment consume nothing. In 1C recognize a verified retry first, returning the prior outcome. The same identity with conflicting content follows the existing integrity rule. For new work revalidate eligibility and enforce SCHED-006 in the same atomic unit as the successful commitment and cursor update under [R03 and §5.1](SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md). A distinct second ordinary action cannot commit at that instant. It incurs no cost, cooldown or action ordinal. Respect the next admissible decision point and existing scheduling rules. No automatic alternative selection.
4. **Lifetime.** A later cancellation, phase or subphase change, local reaction, retry or restore cannot clear a successful commitment for that instant. A different logical timestamp has its own allowance. Preserve prior outcomes for idempotent retries. Never reopen a closed phase. Maintain the count and exact continuation of [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) and §8.4 independently.
5. **Completeness.** Use verified records at the same durable boundary when they prove the complete set of ordinary successes for that combat and instant. Otherwise retain the minimum authoritative evidence atomically, including scope and coverage sufficient to prove absence. A missing row in an incomplete history cannot prove availability. Strict pre-execution GENESIS has no prior ordinary commitment. Reject an unverifiable candidate, conflicting facts or multiple distinct successes for one key under the existing fallback. Do not select a winner, repeat a charge or infer a terminal abort.

**Illustration.** At time t, actor A commits a class skill and Pal P commits its own attack. After a lost acknowledgement A's retry returns the original record. A different ordinary attack by A cannot commit at t. P's child combo consumes no additional allowance. Another eligible Pal has its own allowance. At a later admissible instant all new requests still undergo normal eligibility checks.

**Limits.** No new gameplay limit, priority table, allocator, counter, mandatory duplicate log, storage format, retention duration, migration or change to rejection and fallback policy. No global contract approval or engine implementation.

### 8.6 Approved phase 1 category precedence

**IS-AUD-020 · [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) · approved on 21 December 2026.** This review covers independent automatic ordinary actions at one logical instant. IS-DEC-001 through IS-DEC-032 retain their original scopes.

#### What the sources establish

[Chapter 13, T147](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) ratifies SCHED-005 and SCHED-010. Class skills precede new normal and Pal actions. Operations and targets require stable order. [D.13.3 §§4.2–4.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1924-L1970) explicitly calls the additional category comparisons a proposed convention in 1B. The [GDD preamble](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/README.md) limits technical examples to their approved scope. The four ranks cannot all be inferred from T147.

For the four rows below, class before character basic and class before Pal basic are settled. The other four pairwise relations are class versus equipped, equipped versus either basic, and character basic versus Pal basic. The two settled comparisons alone permit eight strict orders. Stability makes any one pinned order repeatable, without choosing between them.

**Why arbitration matters.** Consider two otherwise eligible ordinary requests from one character at the same instant, one equipped skill and one basic attack. If both reach 1C and the first succeeds, SCHED-006 prevents the other from succeeding. Swapping them can change the cost, cooldown and snapshot. Across actors, changing the policy order can also change the journal or commitment ordinals. Sorting only by actor can even put a Pal ahead of its owner's class skill, violating the Beastmaster case in [D.13.3 §8.1](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2156) and [SCHED-ORDER-005](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2417-L2432).

#### Approved contract

1. **Category precedence in 1B.** For independent activation checks with the same scheduled time and applicable phase and subphase, apply the following relative order across all candidate executors under the pinned `EventOrderingPolicyVersion`. The positions identify precedence only. No storage codes are selected.

| Position | Automatic ordinary action | Candidate kind from [D.13.1 §6.1](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L266-L280) |
|---|---|---|
| First | Class skill | `CLASS_SKILL` |
| Second | Equipped active skill | `EQUIPPED_SKILL` |
| Third | Character basic attack | `BASIC_ATTACK` |
| Fourth | Autonomous Pal basic attack | `PAL_BASIC_ATTACK` |

2. **Carry the order into 1C.** Process the requests actually selected in 1B in their verified relative order, including ties resolved by the existing key. Preserve the completed prefix, no-selection outcomes and pending requests under [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md). Revalidate each pending request against current state at its turn. A rejection stays resolved. Continue with already selected work only, without selecting a substitute or reopening 1B. A verified retry reuses its outcome. Apply [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) independently per executing actor and instant.

#### Application of existing decisions and remaining limits

- **Ordering evidence.** Under [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) and [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md), derive `ActionPriority` from the pinned policy and original frozen category evidence before selection, even for a check that selects nothing. The [§8 key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2156) compares `ScheduledTimeUs`, `PhasePriority`, `ActionPriority`, `RootActionSequence`, `ActorSortKey`, `OperationOrdinal`, then `OperationId`. For pre-action checks, both root ranks are inapplicable under [IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) and [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md). Within a category compare the candidate executors' construction keys, including each Pal's own key, then the original scheduling ordinal and final ID. Verify all required evidence even when earlier components differ.
- **Recovery.** Verify the pinned version, original checks, choices and continuation at the same durable boundary. A change to the live policy, a queue position or an ID cannot supply missing category evidence. The successful action's [commit ordinal](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) follows processing and cannot order its own selection. Preserve [phase progress](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) and finish any [active causal chain](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) before resuming independent work. An unverifiable candidate follows the existing recovery fallback. GENESIS remains pre-execution.
- **Producer gap.** [D.13.1 §8](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L374-L409) permits a system check before an action exists. `ACTION_ACTIVATION_CHECK` alone does not distinguish the four rows. A check spanning several categories needs a separately specified producer rule before it can be ranked. Never derive its rank from whichever action later wins. The same applies to the internal ordering of several outputs of one check. No producer shape, extra operation, allocation rule or slot priority is selected here.
- **Exclusions.** [D.13.6 §7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5111-L5127) distinguishes `PAL_SKILL` from `PAL_BASIC_ATTACK`. Preserve SCHED-005 wherever applicable. No additional rank is assigned to Pal skills, manual commands or other uncovered work. The table excludes 1A readiness, child combos, triggered reactions, impacts and target order. It changes no eligibility, number of selections, concurrent execution, RNG, snapshots, fairness policy, version migration or physical schema.

**Illustrative checks outside the engine.** With equal time and subphase, a class check precedes a Pal check even if the Pal sorts first by actor. Two equipped checks for one actor use the existing operation tie-breaks. After one completes without selection, only a selected request can advance to 1C. If class commitment succeeds before a crash, the restored Pal request follows that outcome without recharging the class action. A missing required actor rank or an unknown category cannot be repaired by assigning last place.

<a id="87-proposed-activation-check-evidence"></a>

### 8.7 Approved activation check evidence

**IS-AUD-020 · [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) · approved on 21 December 2026.** This review covers the four categories in [§8.6](#86-approved-phase-1-category-precedence). The owner approved all four provisions and their documentary publication.

#### Findings

[D.13.1 §§6 and 8](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) permit a system deadline before any action exists. The `ScheduledOperation` shape names the kind, time and optional references. A generic `ACTION_ACTIVATION_CHECK` for actor A can describe either a class check or a basic check. Its eventual action cannot prove its ordering position before evaluation. A completed check may have selected nothing.

[IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) and [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) fix the priority source. [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) fixes the candidate executor and pre-action root absence. [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) fixes the relative order and its carry-over. A single indivisible check covering class and basic for A has no valid placement around an equipped check for B at the same instant if both categories are evaluated as an ordered block. Putting that block first advances the basic check. Putting it last delays the class check. Giving it the rank of the eventual winner would require executing selection before ordering it.

For multiple requests from one check, all seven components of that **check's** Scheduler key coincide. [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) gives an ordinal only to successful commitments. [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) and [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) address immediate reactions. Neither currently orders sibling requests in 1B. Under SCHED-006 a reversal can change which action succeeds.

#### Approved contract

1. **One executor and category per independent check.** Before ordering, bind each covered (`CombatId`, `OperationId`) to one candidate executor, one of the four categories and its exact original producer context under the pinned policy. Resolve the definition or candidate set, source occurrence, channel and generation where applicable. Use the existing operation body and verified references. Derive `ActionPriority` from the frozen category and policy even if the outcome is empty. Preserve [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) and [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) for references and replaceable deadlines. The actual Pal executes its own check. No invented root, action or default priority.
2. **Mixed producers.** A producer spanning categories may schedule separate homogeneous checks only under a pinned rule that establishes their complete membership and deterministic creation order before allocation. Preserve eligibility, exclusive choices, selection limits, dependencies and RNG semantics. Each real independent check has its own existing Scheduler identity and ordinal under [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md). Count each separately completed check once under [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md), including no selection. Candidate evaluations add zero. If splitting changes the intended choice or its equivalence cannot be established, leave that producer unsupported pending a specific decision. Never split or renumber already scheduled work during recovery.
3. **Multiple selected requests.** Where the existing mechanics allow several outputs for the same executor and category, require a unique, deterministic producer position for each potential output occurrence under a pinned rule, independent of the order being verified. A singleton needs only its unique occurrence. Bind each selected request and its original contents to its source check and position. Within a check, order selected outputs by increasing position, preserving gaps. Across checks, preserve verified 1B processing order, including existing tie-breaks. No ordering by identifier spelling, container traversal, a later commitment or a new global counter. A missing or ambiguous binding cannot be resolved by saving an arbitrary order.
4. **Exact continuation.** At the durable 1B boundary account for every completed check and its complete ordered selection or explicit no-selection result. Keep pending checks distinct from completed ones. Preserve existing stale and cancellation outcomes separately. At entry to 1C account for all selected requests, including an empty sequence. At each subsequent cut verify the original sequence against the processed prefix, outcomes and remaining suffix. Reuse uniquely verifiable evidence or retain the missing original facts atomically with the relevant unit. Reject missing, duplicate, extra, substituted or reordered evidence under the existing fallback. Never reopen 1B, draw again or recreate a rejected request. Revalidate each pending request at its turn after causal closure and apply [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md). A verified retry reuses the established result.

#### Review cases and boundaries

| Case | Expected under the approved contract |
|---|---|
| A class check produces nothing. The equipped check selects X and Y. | The empty result proves the class check finished. A history omitting it can show the same requests and still be incomplete. |
| X precedes Y from one equipped check. X is durably rejected. | Resume with Y if it was already selected. Never select a replacement. A rejection grants no commitment ordinal. |
| X succeeds and the acknowledgement is lost. | Return the existing success on retry. Another ordinary request for that actor cannot also succeed at that instant. Its Pal has its own allowance. |
| Two outputs share a position, or a request changes executor or category. | The order or provenance is unverifiable. A matching cursor or later successful result cannot repair it. |
| The producer offers one exclusive choice across class and basic. | Separate checks cannot silently give it two choices. Require a proven compatible rule or separate arbitration. |
| A causal chain interrupts 1C. | Preserve the suspended continuation. Finish the chain first, then revalidate the pending request. |

This decision selects no concrete skill or slot priority, new selection entitlement, RNG key, physical representation, transaction boundary, timing rule, command behavior, migration or terminal disposition. It leaves `PAL_SKILL` and uncovered producers outside the four-category mapping. Strict GENESIS retains only its initial pending work and no completed selection. Existing policy and original scheduling history govern later admissions. A failed checkpoint alone does not establish combat abandonment.

<a id="88-proposed-producer-bindings-before-allocation"></a>

### 8.8 Approved producer bindings before allocation

**IS-AUD-020 · [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · approved on 21 December 2026.** This review concerns independent automatic 1B activation checks in the four categories of [§8.6](#86-approved-phase-1-category-precedence). [§8.7](#87-approved-activation-check-evidence) still governs check homogeneity, splitting, output positions and continuation.

#### Evidence by category

| Category | What is established | What the sources alone cannot establish |
|---|---|---|
| `CLASS_SKILL` | [Archer](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2001-L2019) and [Mage](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2493-L2506) distinguish the class ability from equipped skills. [Warrior](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L687-L742) illustrates a dedicated grant with a version selected by evolution. | A class ID alone cannot identify the exact grant, variant or check occurrence. IS-DEC-039 settles standard check cardinality per admitted effective grant (§8.12). A universal number of grants and their priority are still outside its scope. |
| `EQUIPPED_SKILL` | [Prophet](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2350-L2366) affects equipped skills and defers a newly ready skill. [D.5.2](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/05_cadence_vitesse_et_temps.md#L115-L129) describes individual skill states and overlapping execution. | A cooldown group or readiness event cannot identify which equipped occurrence is being checked. No general order among slots or rule for splitting a selection into separate checks follows. |
| `BASIC_ATTACK` | [D.5.1–2](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/05_cadence_vitesse_et_temps.md#L51-L113) ties normal attacks to actor cadence, first availability and preserved progress. | APS and a due time cannot prove the identity of the original deadline. IS-DEC-038 settles the logical character-owned direct link and generation binding (§8.11). The non-Pal cycle representation and physical adapter remain open. |
| `PAL_BASIC_ATTACK` | [PAL-001 and PAL-003](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L160-L172), [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) and [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) establish an individual Pal schedule, a cycle local to the Pal and a generation for the replaceable deadline. [D.13.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4955-L4969) shows an optional operation link. | The canonical schedule state alone does not establish the link role. IS-DEC-037 now selects the direct activation check for standard Pal basic attacks (§8.10). The [proposed deployment traversal](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4836-L4849) does not order combat checks. |

#### Approved contract

1. **Bind the original source of each check.** Within the combat and pinned configuration, resolve the candidate executor and the exact occurrence that produced the check. For class skills, use the effective class grant and its applicable definition or candidate set. For equipped skills, use the original equipped occurrence or the complete participating set for an existing grouped check, including the slot or equivalent disambiguator where necessary. For a character basic attack, use the character's own normal-attack schedule, channel and specific opening or subsequent deadline. For a Pal basic attack, use the deployed Pal actor, its schedule, local cycle, channel and original deadline. Preserve the owner link separately. Identify the emission within the source when it can repeat. Never derive the original set from the current eligible subset. These bindings preserve the actual number of checks.
2. **Verify the scheduling link according to its declared role.** Resolve the original source, operation body and applicable time under [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md). For each replaceable deadline compare the captured generation with the authoritative producer and channel under [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md). Validate readiness dependencies separately. An activation check only shares a readiness generation if the pinned scheduling contract assigns that same invalidation scope. For a Pal readiness deadline verify `PalActorId`, `AttackCycleId`, `ScheduleGeneration` and the applicable link. If the link directly targets the activation check, verify the same body once. If it targets distinct readiness work under an explicitly configured special mechanic, require separate evidence connecting the resulting check to that source. IS-DEC-037 selects the direct link for standard Pal basic attacks (§8.10). An absent link needs a compatible scheduling state and independently sufficient evidence for any actual check. No implicit operation, duplicate queue membership or step. A proven superseded deadline cannot execute. Missing proof cannot establish supersession.
3. **Prove creation order before allocation.** Preserve established order between scheduling events. Within one event that creates multiple checks, require complete membership and a unique order of creation from the pinned scheduling rule and original source occurrences before assigning any new `OperationId` or `OperationOrdinal`. For several producers sharing an allocation sequence, the rule must also determine their relative order and any interleaving with other work using that sequence. A singleton needs only its unique occurrence. Apply [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) and [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) to actual new assignments. Supply no fallback based on container traversal, slot number, identifier spelling, output position, allocated values or final queue order. If the rule cannot distinguish the occurrences, leave that producer unresolved pending specific arbitration. Keep original assignments on recovery and retry. Reuse complete verified evidence or preserve only missing original facts atomically. An unverifiable recovery candidate follows existing fallback.

#### Why creation order needs separate evidence

[The Scheduler key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2141) compares the assigned ordinal after time, phase, category, root and actor. [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) fixes its source. [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) gives a pre-action check its candidate executor and no root. Suppose an existing policy allows two independent equipped checks X and Y for the same actor at the same instant. Each selects one eligible request. With the next ordinal at 41, emitting X first gives X(41), Y(42). Emitting Y first gives Y(41), X(42). Both queues are sorted and the next ordinal is 43 in both. Under [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) the first successful commitment can exclude the other. The eventual winner cannot prove how the checks were created. Conversely, an earlier-created basic check can execute after a later-created class check under [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md). Creation and execution order can differ.

| Review case | Expected under the approved contract |
|---|---|
| One equipped check selects two requests. | One independent check allocation. Preserve output positions under [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md). |
| Two skills use the same readiness group and generation. | Keep their original source occurrences distinct. A shared readiness proof alone cannot identify either check. |
| A Pal deadline is replaced during one cycle. Another Pal has the same local numbers. | Keep the first Pal's cycle and progress. Validate the new generation and operation link within that Pal's scope. Neither the old deadline nor the other Pal can substitute. |
| A verified outcome is followed by loadout or schedule changes. | Retain original provenance. Check current eligibility at the appropriate turn under [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md). Do not generate a fresh selection on restore. |
| The original check order is unknown, but the queue and next counter agree. | The allocation order is unproven. Do not renumber or infer an order from surviving entries. |

**Limits.** No slot or skill priority, selection entitlement, mandatory split, new producer, universal timer, local counter, new phase or change to the seven-part key. No new timing, RNG, command, persistence format, migration or terminal policy. Strict GENESIS remains pre-execution. Concrete emission policies for ambiguous producers, physical adapters and uncovered categories including `PAL_SKILL` remain open. No change to IS-DEC-001 through IS-DEC-034.

### 8.9 Equipped skills ready together

**IS-AUD-020 · IS-DEC-036 · approved by the owner · 21 December 2026.** For the standard automatic character policy, perform one independent 1B `ACTION_ACTIVATION_CHECK` per distinct equipped occurrence admitted for evaluation at that decision point. Each check selects zero or one request for its own occurrence. Preserve explicitly grouped or exclusive mechanics and existing scheduled work. This settles check cardinality only. IS-DEC-040 subsequently resolves the scoped same-event creation order (§8.13). IS-DEC-041 subsequently settles the common same-event standard activation creation order (§8.14); IS-DEC-042 subsequently settles the scoped mixed creation order (§8.15); residual producer-specific ties and unspecified interleaving remain open.

#### What the sources establish

- [D.5.2, T016](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/05_cadence_vitesse_et_temps.md#L115-L129) gives skills distinct cooldown and execution states. Executions that start at different times can overlap. [LIFE-004–005 and SCHED-004–016](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L51-L90) govern costs, readiness, scheduling and the single successful ordinary commitment per actor and timestamp. Neither the number of skills still executing nor the commitment limit determines the number of 1B checks.
- [Prophet P5](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2360-L2382) can reduce several equipped cooldowns to zero on the same event. Newly available skills wait for the next activation phase. For example, one qualifying new stun can clear both 100,000 and 200,000 microseconds of remaining cooldown with its 300,000 microsecond reduction. This establishes readiness only. A shared cause does not establish a grouped choice. The [per-skill trigger in D.9.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md#L1101-L1128) concerns Pal skills and cannot supply the character policy.
- [D.13.2 §16](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1624-L1635) describes contention between requests. [D.13.3 §§4.2–4.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1924-L1970) and [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) establish the phases and approved category order. For the same actor and category the actor rank is identical. The [Scheduler key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2141) orders existing checks using their original assignments. It cannot generate those assignments.
- [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) preserves the original equipped occurrence or the participants of an existing grouped check. It requires a rule before allocation. [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) requires an independent position for each permitted output of a multi-output check. Neither decision picks a producer model or a concrete order among these skills.

#### Consequences of the choice

Suppose X and Y are both admitted for evaluation. For illustration only, assume a verified X-before-Y order, both initially eligible, the ordinary allowance unused and X rejected at its turn in 1C while Y remains eligible. No earlier class action succeeds. These alternative histories illustrate what a future policy could permit.

| 1B producer | Independent checks completed durably | Selected requests | After the rejection of X |
|---|---|---|---|
| One check per occurrence, both select | 2 | X, Y | Revalidate Y because it was selected. |
| One grouped check allowing both outputs | 1 | X, Y | Revalidate Y. The original grouping and positions still matter. |
| One grouped check allowing only one output | 1 | X | No Y request exists. Do not select a replacement. |

Under [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) the first history allocates two operation identities and ordinals, the others one each. Under [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) count each separately completed check once, including a no-selection result. Pure candidate evaluation adds zero. A durable cut after X's check and before Y's is meaningful only in the first history. A grouped evaluation cannot acquire a second independent step on restore. Check outcomes alone cannot be reconstructed from the selected requests. Under [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) a prior ordinary success at that instant blocks another success in all three histories. Rejection consumes no cost, cooldown or ordinary allowance.

#### Single proposal for owner arbitration

**IS-DEC-036 · approved.** For new scheduling under the standard automatic character `EQUIPPED_SKILL` policy, use one independent 1B `ACTION_ACTIVATION_CHECK` per distinct equipped occurrence admitted for evaluation at that decision point. Each check selects either no request or one request for that occurrence. Simultaneous readiness alone neither admits work nor combines checks. Preserve any explicitly defined grouped or exclusive mechanic outside this default. Never split, combine or renumber previously scheduled work on restore. No slot priority or tie order is selected. See the [approved decision record](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md).

**Reason for the recommendation.** An independent check retains each occurrence's own outcome and can expose a verified continuation between checks. A group can also preserve source membership, but its output limit would need an explicit selection policy. The independent model costs more operation assignments and may require more recovery evidence.

**Order question at IS-DEC-036.** Preserve established scheduling history between events. When an event creates several checks, require a unique pinned creation order before allocation under [§8.8](#88-approved-producer-bindings-before-allocation). If the producer is grouped, a permitted multi-output result requires verified positions under [§8.7](#87-approved-activation-check-evidence). No general rule in the reviewed sources uniquely orders newly tied equipped occurrences or competing grouped outputs. IS-DEC-040 subsequently supplies the limited same-event equipped-slot rule (§8.13). IS-DEC-041 supplies the common same-event order (§8.14); residual unresolved cases still require a specific rule. The example grants neither X nor any slot priority. No new eligibility, timing, RNG, identifier scheme, physical field, migration or terminal disposition. Existing phase and recovery rules continue to apply.

**Documentary check.** For each of the two supplied orders, vary the two selection flags, two current eligibility flags and prior ordinary success. Compare independent checks with a group emitting the same sequence and a group limited to its first selected request. Across 64 cases, the first two models agree on the winner given identical requests and revalidation inputs. The single-output model differs in two cases, one per order. All 128 prefix cuts of the independent request sequences reproduce uninterrupted outcomes in this simplified example. These counts describe the example only.

### 8.10 Standard Pal basic attack scheduling

**IS-AUD-020 · [IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) · approved by the owner on 22 December 2026.** For the standard automatic `PAL_BASIC_ATTACK` policy, when an attack deadline is scheduled, `PalAttackScheduleState.ScheduledOperationId` directly references its single independent 1B `ACTION_ACTIVATION_CHECK`. The phase-1A availability verification is derived work and adds no independent readiness operation or durable step. Resolve the original check by combat, deployed Pal actor, local attack cycle, scheduling channel, applicable deadline and active generation, retaining the separate owner relation. Recompute availability from preserved progress under pinned rules; an APS change retains progress and cycle identity and invalidates the replaced deadline under IS-DEC-017/020. Preserve the existing operation and completed results on restore or retry, including no selection; verify pending work and the original request continuation under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute. Keep explicitly configured special mechanics and their original scheduling contracts intact. This decision adds no scheduler phase, field, slot priority, PAL_SKILL policy, cadence, target or combo mechanic.

| Review case | Required result |
|---|---|
| Standard Pal deadline before 1B | One linked activation check, no extra independently scheduled 1A readiness work. |
| 1 attack/s, APS doubles at 500 ms | Preserve 50% progress and cycle. New deadline at 750 ms; old 1000 ms deadline is superseded. No duplicate attack for that cycle. |
| Restore after completed 1B check | Preserve completed outcome and remaining original work; no fresh activation check. |
| Explicit special scheduling mechanic | Preserve its pinned contract and required proof under IS-DEC-035. |

These examples are reasoning checks, not executed tests. Concrete physical adapters beyond the specified link semantics remain open.

### 8.11 Standard character basic attack scheduling

**IS-AUD-020 · [IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) · approved by the owner on 22 December 2026.** For standard automatic character `BASIC_ATTACK`, each scheduled attack deadline directly references one independent 1B `ACTION_ACTIVATION_CHECK`. Phase-1A availability verification is derived work and adds no independent operation or durable step. The schedule belongs to the executing character's individual attack state, with verifiable original producer identity and active deadline generation in the combat and scheduling channel (IS-DEC-017/035). Preserve accrued progress on APS changes, immediate first attack when the existing combat conditions are met, and suspension at zero APS (D.5.1–2). Under SCHED-006 and SCHED-011/012, a refused engagement does not consume acquired availability; re-evaluation follows the next admissible logical decision point with current eligibility checked, without reopening a closed phase or repeating an ordinary commitment at the same timestamp. Restore the original programmed operations, established outcomes and progress, including the information required for the fractional-interval accumulator, under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute; missing evidence follows existing fallback. The physical shape of the character schedule, the cycle identifier mechanism, exact re-evaluation delay and storage are open. IS-DEC-037 remains scoped to standard Pal attacks and its opening policy is unchanged.

| Review case | Required result |
|---|---|
| Character first attack, target out of range | Do not engage until existing combat conditions are met; do not impose the standard Pal full-interval opening rule. |
| Standard character deadline | One directly linked activation check, no extra independent 1A readiness work. |
| APS changes or becomes zero | Preserve accrued progress and fractional-interval information; suspend at zero APS. A replaced deadline cannot execute. |
| Class skill and character basic attack ready at 1,000 ms; class skill commits first | Preserve acquired basic-attack availability; reject a second ordinary engagement at the same actor/time and re-evaluate at the next admissible point. |
| Restore after refusal or completed check | Recover the established operation/outcome, availability and original continuation; no fresh duplicate of completed work. |

These are documentary reasoning cases, not executed tests or new approved acceptance scenarios. The non-Pal physical state adapter remains open under IS-AUD-019. No new cycle identifier, timer delay or slot order is selected.

### 8.12 Standard class skill checks

**IS-AUD-020 · [IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) · approved by the owner on 22 December 2026.** Under the standard automatic `CLASS_SKILL` policy, perform one independent 1B `ACTION_ACTIVATION_CHECK` per distinct effective class-skill grant admitted for evaluation at that decision point. Each check selects zero or one activation request for its grant. Readiness alone grants no admission. Bind the executing actor, effective grant, applicable definition, versioned profile and original scheduling occurrence under the pinned combat configuration and IS-DEC-035. An evolution that replaces an earlier definition, awakening extensions, multiple impacts and associated effects do not independently create additional activation checks merely by existing. Preserve expressly grouped, exclusive or special mechanics and their actual scheduled work. No new priority or tie order among class skills is selected. Preserve original scheduled checks, established outcomes (including no selection), selected requests and verified order at restoration under IS-DEC-031/032/034/035, without renewed selection or duplication. New programming must follow the existing deterministic creation-order rules and SCHED-006. No extra class grant is authorized, and physical fields and special producer policies remain open.

| Review case | Required result |
|---|---|
| Character promoted and an earlier class skill definition replaced | Use the effective definition for new scheduling. Preserve original evidence of existing checks and established outcomes. |
| Archer awakening adds effects | No additional activation check solely due to the awakening extension. |
| Mage area attack has several targets | One standard activation check for the admitted grant; preserve individual impact and effect mechanics. |
| Spirit Channeler with deployed Pals | The class skill check remains distinct from each Pal's own activation checks. |
| Two distinct independently granted class skills, both admitted at one decision point | Two checks if explicitly configured by the pinned rules. Preserve verified creation order and SCHED-006; no new grant or tie order is implied. |
| Interruption after selection or successful commitment | Preserve original selected request or established outcome and exact continuation. Do not select or consume twice. |

These are documentary reasoning cases, not executed tests or newly ratified acceptance scenarios. No new grant entitlement, field layout, group mechanic, order of creation or priority rank is selected.

### 8.13 Standard equipped skill creation order

**IS-AUD-020 · [IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** For standard automatic `EQUIPPED_SKILL` checks of the same executing character admitted under IS-DEC-036 and created by the same scheduling event for the same deadline, use ascending original equipment-slot order as the explicit business rule for their relative creation order. Establish the original occurrences, membership and slot order under the pinned policy before assigning new `OperationId` and `OperationOrdinal` under IS-DEC-035. Preserve the established order of distinct scheduling events and all original ordinals. Keep the existing seven-component Scheduler order key and category precedence. The slot rule establishes relative creation order only within its scope and does not determine interleaving with unrelated allocations. Under SCHED-006 and IS-DEC-032, at most one ordinary commitment per executing actor and logical timestamp succeeds. Remaining requests follow existing revalidation and re-evaluation rules. Restore the original occurrence and slot evidence, original assignments and established outcomes and verified continuation without retrospective reordering. Preserve expressly grouped, exclusive and special mechanics and their pinned rules. Ambiguity outside the approved rule, including unresolved cross-producer interleaving, remains subject to specific arbitration under IS-DEC-035. No general slot-first execution priority, new ordering field, allocation sequence or eligibility is approved.

| Review case | Required result |
|---|---|
| Same actor, same scheduling event, same deadline, admitted occurrences in slots 3, 1, 2 | Their relative creation order is 1, 2, 3 before allocation, regardless of iteration order. |
| Slot 3 already assigned ordinal 41, slot 1 assigned 42 by a later scheduling event, both due at 10 s | Preserve both ordinals. If the preceding key components are identical, slot 3 precedes slot 1. |
| One standard check selects no request, or a request fails revalidation | Preserve the outcome and verified order. Apply existing commitment and re-evaluation contracts. |
| Interruption after a prefix of checks or commitments | Verify original occurrences, slots, allocations and outcomes. Resume the verified continuation without re-sorting by current slot order or reselecting completed work. |
| Duplicate or ambiguous slot evidence or a grouped producer with distinct rules | Do not invent a fallback. Follow the pinned special rule or leave the ambiguity unresolved under IS-DEC-035. |
| Other actors, other deadlines or other producers share the allocation sequence | No additional order or interleaving is established by this decision. Apply the existing approved rule or preserve the unresolved case. |

These are documentary reasoning cases. No Unity tests or new approved acceptance scenarios have been executed or ratified here.

### 8.14 Standard activation creation order

**IS-AUD-020 · [IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** For newly created standard automatic independent `ACTION_ACTIVATION_CHECK` operations admitted by the same scheduling event, determine relative creation order across categories and executing actors by ascending logical deadline, then IS-DEC-033 category precedence (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), then stable candidate executor rank under IS-DEC-014 (the Pal itself, not its owner), then the applicable pinned producer-specific order. Apply IS-DEC-040 ascending original equipped slot for the same actor and deadline; residual ties such as multiple class grants require their own uniquely established rule. Establish complete admitted membership, original occurrences and unique relative order before any new `OperationId` or `OperationOrdinal` assignment under IS-DEC-035, preserving IS-DEC-024 atomic capacity checks. Preserve established order of distinct scheduling events and all original assignments. No fallback by memory order, container traversal, newly assigned identifiers or ordinals, future results or random draw. Restore original occurrences, order evidence, assignments and established outcomes without recreation or new allocation consumption. Only the four standard categories are covered; preserve special contracts and leave interleaving with other work using the shared allocation sequences and residual ambiguity subject to specific arbitration before ambiguous allocation. Keep the existing seven-component Scheduler execution key, IS-DEC-027/028 causal admission and FIFO, and SCHED-006 with IS-DEC-031/032/033 continuation. No new key, counter, phase, eligibility, timing or physical binding.

**Documentary example.** Assume one scheduling event, A precedes B and Pal A precedes Pal B by their own stable actor ranks, the first available operation ordinal is 1, all listed checks are admitted and no unrelated allocations intervene. The example grants no admission or timing rule.

| Logical deadline (ms) | Category | Executor / occurrence | Illustrative ordinal |
|---:|---|---|---:|
| 0 | `CLASS_SKILL` | A | 1 |
| 0 | `CLASS_SKILL` | B | 2 |
| 0 | `EQUIPPED_SKILL` | A, slot 1 | 3 |
| 0 | `BASIC_ATTACK` | A | 4 |
| 0 | `BASIC_ATTACK` | B | 5 |
| 1000 | `PAL_BASIC_ATTACK` | Pal A | 6 |
| 1000 | `PAL_BASIC_ATTACK` | Pal B | 7 |

Permuting input traversal yields the same relative creation order and, under these assumptions, the same assignments. Across distinct scheduling events preserve original assignments even if a later event produces an earlier deadline. An unresolved same-actor same-category class-grant tie or interleaving with non-standard work must not be resolved arbitrarily. Recovery verifies original assignments and outcomes rather than sorting surviving work anew. These are documentary reasoning cases, not ratified acceptance scenarios or executed tests.

At strict GENESIS, initial pending checks retain their original assignments with no completed selection.

### 8.15 Mixed operation creation order

**IS-AUD-020 · [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** For new independent operations of the seven reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments and pinned special contracts. Establish complete membership and all required precedence constraints before allocation, including original producer order and the IS-DEC-041 activation subsequence; require a unique pinned order within each kind where needed. Among occurrences whose required predecessors are already placed, choose the earliest logical deadline, then earliest applicable phase and subphase, repeating on the remaining occurrences. For equal deadlines and phase contexts where existing constraints leave a choice, use `COOLDOWN_READY_CHECK` before `RESOURCE_REGEN_TICK` in 1A and `ACTION_IMPACT` before `EFFECT_TICK` in 3. These conventions affect creation only; other unresolved collisions require specific arbitration. When one event emits both independent and immediate causal work with no pre-existing mixed precedence, assign shared `OperationId` values to independent work in the established order, then immediate causal work in approved admission order within the original atomic boundary. Preserve any mandated mixed order and require its unique pinned completion if partial. Do not compare causal operations using the independent execution key. Only independent operations consume `OperationOrdinal`; immediate causal admissions consume their chain-local `CausalAdmissionOrdinal` under IS-DEC-027/028, as well as `OperationId`. The four-sequence numeric and capacity rules of IS-DEC-023/024 do not prescribe an `OperationId` encoding or range. Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by memory order, traversal, newly assigned identifiers, future outcomes or RNG. Preserve existing failure contracts. Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation without renumbering, recreation or repeated consumption. Preserve the existing seven-component execution key, causal FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field.

**Documentary checks.** For one event creating a separate cooldown check, a standard activation check and a non-class impact at one deadline with next independent ordinal 41 and no conflicting mandatory precedence, the result is 41, 42, 43 respectively under any traversal. If two immediate reactions are also admitted without pre-existing mixed precedence, five identities are required, three independent ordinals and two chain-local admissions. Pending reactions still execute before the next independent operation. With only two independent ordinals available, the transaction cannot publish a partial result. A verified retry consumes nothing further. These are documentary reasoning cases only. Strict GENESIS retains original initial assignments and pending independent work with an empty causal queue. See the [review](AUDIT_CLF-016_IS-AUD-020_MIXED_OPERATION_CREATION_REVIEW.md).

### 8.16 Within-kind operation creation order

**IS-AUD-020 · [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** For actual new independent occurrences of the six reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve mandatory producer constraints, special mechanics, IS-DEC-041/042, original assignments and distinct event history. Verify complete original membership, producer occurrence, applicable scope, channel or slot and individual emission using the relevant evidence for each kind. A reference, a verified retry and a derived check add no new body. Do not split atomic work. Apply IS-DEC-042 to eligible occurrences. For residual same-kind ties require an explicit pinned relative emission order or a unique order reproducible from a pinned business rule and original facts. The rule must cover all competing producers. A local output position has meaning within its declared scope only. A unique choice needs no additional rank. Actor and root roles, identifier spelling, generation numbers, local counters, physical traversal, memory order, future outcomes, new allocations and random draws confer no implicit creation priority. Use a source position only when its ordering semantics are established by the applicable producer policy. Prove complete order before allocation. Missing, conflicting, cyclic or insufficient precedence prevents ambiguous allocation and requires specific resolution. Preserve applicable capacity checks, atomicity and recovery fallback. Verify original membership, order, assignments, outcomes and continuation without reallocation or sorting surviving work anew. Keep the existing seven-component execution key, causal admission and FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, phase, eligibility, timing, configuration priority list or global ratification. Concrete producer orders that cannot be derived remain open for separate arbitration.

Each row describes a potential tie after all mandatory predecessors and IS-DEC-042 time and phase comparisons. Original occurrences may be established logically before runtime identities exist.

| Kind | Existing evidence and limits | Residual question for the pinned producer |
|---|---|---|
| `EFFECT_EXPIRATION` | Recipient and applicable root. Effect-owned expiry uses its effect generation. An independently expiring shield uses its own instance and generation. One deadline must never produce duplicate expiry bodies. | Which of two distinct expirations on the same recipient is emitted first? A generation proves validity only within its scope. |
| `COOLDOWN_READY_CHECK` | Holder, exact ability or cooldown group, independent charge or channel and applicable generation. Count only separate scheduled work. | What orders two independent slots of one holder? Equipped activation slot precedence under IS-DEC-040 concerns a different operation. |
| `RESOURCE_REGEN_TICK` | Holder, resource slot, channel and due occurrence. A derived readiness check adds no operation. | What orders simultaneous emissions for distinct resource slots? No lexical slot priority is established. |
| `ACTION_IMPACT` | Executor, actual root, action and original impact occurrence. Independent projectiles have separate identities. Components and targets within an atomic AoE retain their internal contract. | What orders two equal-time projectiles from one action? Use declared emission order when mandatory. An impact ID alone supplies no priority. |
| `EFFECT_TICK` | Source, applicable root, effect occurrence, tick channel and generation. Committed tick ordinals advance on commitment within a channel. | What orders two independent channels? Their local counts do not provide a common creation rank. |
| `COMBAT_LIFECYCLE_CHECK` | Individual subject or explicitly global scope, original check and applicable policy. An autonomous system check has no root. | If the policy actually emits multiple checks, what orders them? Execution comparison of absent ranks gives no automatic creation priority to an individual or global check. |

**Documentary checks.** Suppose one event emits two independent projectiles P and Q from one action with equal scheduled time, phase priority, action priority, root sequence and actor sort key. Assume no other allocations and next independent ordinal 41. Two possible assignments are P=41, Q=42 or Q=41, P=42. Both advance the counter to 43. The execution key now selects different first impacts. If the first installs a debuff affecting subsequent impacts, this choice can change the outcome. This conditional example establishes why a missing rule matters. It grants no ability or new effect.

If a pinned profile requires Q before P, retain Q=41 and P=42 for either traversal. After Q completes, P keeps 42. A snapshot of P alone cannot establish the complete emission history. Original evidence must support verification. If the source contains only an unordered pair, no new assignment is justified under IS-DEC-042 F. An unverifiable recovery path follows existing fallback.

Strict GENESIS retains original initial assignments and pending independent work with an empty causal queue. These are reasoning cases only. See the [review](AUDIT_CLF-016_IS-AUD-020_WITHIN_KIND_CREATION_REVIEW.md).

### 8.17 Effect expiration creation order

**IS-AUD-020 · [IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** For actual new independent `EFFECT_EXPIRATION` occurrences from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline phase-0 ties. Identify each logical expiry once by its original responsible occurrence, scheduling scope and deadline. Verify effect-owned versus independently expiring shield ownership under IS-DEC-017, establish complete original membership and bind the recipient before allocation. An effect-owned deadline uses `EffectGeneration`; an independent shield deadline uses its shield instance and `Generation`. Do not duplicate shared deadlines or collapse distinct owners by timestamp. Among remaining eligible tied expirations, use ascending stable recipient `ActorSortKey`. For one recipient, use the logical order of original source emissions establishing deadlines in that event under the pinned policy covering all competing effects and independent shields. For replacements use the emission scheduling the replacement. For multiple deadlines from one emission require its declared relative output order where needed. A local position alone cannot compare unrelated producers. No blanket effect-first or shield-first priority. Require complete order before any new `OperationId` or `OperationOrdinal` assignment. Missing required ranks or ambiguous, conflicting or cyclic evidence require specific resolution before allocation. Never infer creation priority from absorption order, application age, ID spelling, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Restore original assignments, order evidence, generations, outcomes and verified continuation without reranking survivors, recreation or new allocations on verified retry. Proven supersession prevents execution while missing generation evidence invalidates the verification path under IS-DEC-017. Preserve existing fallback, phase-0 execution, causal FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, duration, eligibility, absorption or lifecycle policy.

| Situation | Required interpretation |
|---|---|
| Effect-owned finite expiry | Bind the original effect occurrence and EffectGeneration. A linked shield referencing this same deadline adds no second operation. |
| Independently expiring shield | Bind the shield occurrence and its Generation under the pinned contract. Two distinct deadlines can share recipient and timestamp. Never deduplicate by time alone. |
| No finite expiry or verified retry | Do not infer new scheduled work from the presence of an instance or a second reference. Preserve actual existing work. |
| Refresh before expiry | The same effect can retain identity while its previous expiry becomes obsolete. Verify combat, generator kind, exact producer and channel before comparing generations. Independent tick scheduling retains its own policy. |
| Missing generation evidence | A matching generation allows remaining eligibility checks. Proven supersession prevents execution. Missing or conflicting evidence invalidates the verification path and cannot establish supersession. |
| Boundary and lifecycle | Effect validity is half-open. Phase 0 handles expiry before a new application at that boundary. A new application there creates a new instance. Preserve natural shield expiry, depletion and forced break as distinct outcomes. |
| Ordering roles | IS-DEC-014 binds the recipient and applicable originating root. An explicitly autonomous effect has no root. Preserve these roles and the existing execution comparator. |

**Documentary checks.**

- One event creates three separate deadlines at 5 s. Recipient A has stable rank 1 and B rank 2. A's pinned emissions place independent shield S before effect E. B has one effect B1. With no other precedence or allocations and next ordinal 41, the approved rule gives S=41, E=42, B1=43. An isolated enumeration of all six input permutations produced that one sequence using recipient rank and declared position. This checks only the example.
- If S instead shares E's effect-owned deadline, only E and B1 need new assignments. If A's two independent producers each declare local position 1 without a common order, do not allocate the ambiguous group.
- If mandatory precedence requires B1 before S and S before E, retain B1, S, E even though A has the lower actor rank. Previously scheduled work from distinct events retains its assignments.
- An effect refreshed before 5 s may replace generation 1 due at 5 s with generation 2 due at 8 s. The proven stale entry cannot expire the refreshed effect. Another shield at generation 1 supplies no evidence about this effect. On recovery after S has completed in the original three-operation example, E retains 42 and B1 retains 43.

Strict GENESIS retains original initial assignments and pending independent work with an empty causal queue. The isolated permutation check covers only its example. No engine tests or new acceptance scenario. See [review](AUDIT_CLF-016_IS-AUD-020_EFFECT_EXPIRATION_CREATION_REVIEW.md).

### 8.18 Cooldown readiness creation order

**IS-AUD-020 · [IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** Cover actual new independent `COOLDOWN_READY_CHECK` operations from one scheduling event, including preparation where applicable. Preserve distinct event history, original assignments, special contracts and mandatory precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group and bind each scheduled occurrence to the holder and exact timer scope under IS-DEC-014/016/017. Count shared references once per actual operation. Retain independently scheduled charges and channels. Derived checks, references and verified retries produce no new allocation. This decision does not require independent scheduling for every timer. Among remaining eligible tied checks use ascending stable holder `ActorSortKey`. This explicit creation rule preserves all mandatory precedence and the execution key. For a holder whose entire same-event, same-deadline 1A cooldown cohort consists of standard individual equipped timers mapped one-to-one to distinct original equipment slots, use ascending original slot among eligible tied checks. Verify the cohort before allocation. Do not reclassify a mixed cohort as standard when some members leave the queue. This is a separate approved 1A rule. For shared groups, class timers, independent charges or channels, mixed cohorts and other cases, require a unique pinned logical order of the emissions establishing the deadlines across all competing sources for that holder. For replacement use the replacement emission. Use declared relative output order when one emission schedules several checks. Local indices alone cannot compare unrelated sources. No priority by lowest member slot or activation category. Prove complete membership and order before any new `OperationId` or `OperationOrdinal` assignment. Missing ranks, ambiguous, conflicting or cyclic precedence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Preserve original evidence, assignments, generations, readiness outcomes and continuation without reranking survivors, replaying reductions or consuming new allocations on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and existing phase and transaction boundaries. No new cooldown duration, charge policy, reduction semantics, eligibility, counter or physical field.

| Situation | Required interpretation |
|---|---|
| Commitment and rejection | Applicable cooldowns start at successful activation commitment. Rejection starts none. Preserve historical changes independently of later scheduling. |
| Separate 1A operation | Count one completed step for each separately completed check, with its own outcome. A derived readiness or lock check adds zero. A ready state alone does not establish an independent operation. |
| One shared timer | Multiple links to the same scheduled body create no additional operation. Do not infer one body per skill from membership alone. |
| Independent timers, charges or channels | Verify original holder, exact ability or shared group, applicable slot, charge or channel, occurrence and deadline. Independent scheduled occurrences remain distinct even at equal times. No charge model is introduced here. |
| Replacement | Compare captured generation in its exact combat, producer and channel scope. A proven superseded deadline cannot execute. Missing evidence invalidates the verification path. A match permits remaining eligibility checks. A 1B check shares a generation only when its scheduling contract says so. |
| Late readiness | A reduction to zero after phase 1 closes cannot reopen it or trigger immediate ordinary commitment. Respect SCHED-006/011/012 and remaining locks. No universal delay or retroactive 1A operation follows. |

**Illustrative review cases (not ratified acceptance scenarios).**

- At one deadline, A has holder rank 1 and standard individual slots 3 and 1. B has rank 2 and slot 2. One event schedules all three checks. With next ordinal 41 and no other allocations or precedence, the illustrative result is A1=41, A3=42, B2=43. After completion of A1, A3 retains 42. A mandatory A3-before-A1 constraint changes initial creation to A3, A1, B2.
- An isolated ordering exercise covered all six input permutations in each of those two cases. Each produced one expected sequence. A mixed shared-group and individual pair lacking a common order and a cyclic pair both blocked allocation in the exercise. This covers the illustrative inputs only.
- If two equipped abilities reference one shared readiness operation G and a separate charge schedules H, there are two bodies. A pinned H-before-G emission order resolves the tie. Absent such evidence, neither the smallest member slot nor a charge number decides it.
- A reduction at 2 s moves a deadline from 6 s to 5.1 s in the documented Prophet example. The obsolete 6 s occurrence cannot grant availability again. A verified retry preserves the reduction and its outcome. An expired phase remains closed even when a reduction produces immediate readiness.

### 8.19 Resource regeneration creation order

**IS-AUD-020 · [IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) · approved by the owner on 26 December 2026.** Cover actual new independent `RESOURCE_REGEN_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group. Bind each due occurrence to its holder, pool definition, exact slot where applicable, scheduling channel, producer, deadline and applicable generation. Count multiple references to one scheduled operation once. Keep independent emissions distinct even for one balance. Preserve atomic grouped work. Derived checks and verified retries consume no new allocation. Among remaining eligible tied ticks use ascending stable holder `ActorSortKey`. Reconsider eligibility after each logical selection. This explicit creation rule preserves mandatory predecessors and the execution key. Require a unique relative order for remaining competitors from the pinned policy governing the emissions that established the deadlines. Use the replacement emission for a replacement. A declared output position applies within its own scope. Require common evidence across competing pools, slots and channels. A unique choice needs no extra rank. No implicit priority follows from equipment position, slot spelling or resource category. Preserve original scheduling evidence independently of later gain. Apply suppression at the applicable evaluation boundary under the pinned contract. Preserve phase 0 expiry, existing balances and no catch-up under Sacred Hunter. Do not infer cancellation, suspension, a replacement, a new generation or a completed step from zero gain alone. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required ranks, ambiguous, conflicting or cyclic evidence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future gain or RNG. Preserve capacity checks and atomicity. Restore original evidence, assignments, applicable generations, committed outcomes, balances and exact continuation without reranking survivors, replaying credits or allocating again on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and transaction boundaries. No new cadence, pool topology, credit formula, suppression scheduling policy, counter or physical field.

| Situation | Required interpretation |
|---|---|
| Kind | [Operation examples](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L403-L411) classify Prophet energy regeneration as `RESOURCE_REGEN_TICK` and Martial Sage periodic healing as `EFFECT_TICK`. Do not infer the operation kind from the word regeneration alone. |
| Eligibility | [Phase 1A](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1928-L1938) follows phase 0 expiry. [SCHED-ORDER-003](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2424) permits regeneration at the exact end of suppression, subject to remaining conditions. |
| Suppression | [Sacred Hunter](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2019-L2050) blocks applicable regeneration for four seconds, preserves accumulated energy and independent cooldowns and gives no catch-up. [Prophet P3](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2352-L2355) applies to equipped active skills using energy. Suppression overrides both reference and legacy bonuses. These facts alone establish neither the number of pools nor whether suppressed ticks are scheduled. |
| Identity | IS-DEC-016/017 require resolving the operation and, for replaceable deadlines, comparing captured and active generations in the exact combat, producer and channel scope. A match permits further checks. Proven supersession prevents execution. Missing or conflicting evidence fails verification of that path. |
| Progress | IS-DEC-031 counts each separately completed tick once with its outcome. A derived readiness or lock check adds zero. A zero gain alone proves neither completion nor absence of work. |
| Recovery | [Matrix §3.3](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#33-resourcestatesnapshot-and-cooldownstatesnapshot) proposes logical evidence including balance, phase, fractional remainder, next eligibility and operation reference where applicable. Physical adapters remain open. |

**Illustrative review cases (not ratified acceptance scenarios).**

- At one deadline, A ranks before B. A has two independent ticks A1 and A2 and B has B1. The pinned rule prefers A2 over A1 when both are eligible. With next ordinal 41 and no other work, A2 receives 41, A1 receives 42 and B1 receives 43. After A2 completes, restore A1 at 42 without crediting A2 again.
- With a mandatory B1-before-A2 edge, only A1 and B1 initially compete. The order becomes A1, B1, A2. Here the local preference is a tie-break only. An unconditional A2-before-A1 edge would also constrain eligibility.
- An isolated ordering exercise covered all six input permutations for each of the two cases. All produced the stated sequence. Removing the common A ranking in the first case or introducing a two-way A cycle blocked allocation for every permutation. These checks cover illustrative inputs only.
- Assume an effective suppression from 2 s to 6 s with no renewal and otherwise eligible ticks at 5 s and 6 s. The first yields no energy. The second can grant its ordinary gain without backfill. The example assumes both ticks were scheduled. It establishes no general cadence.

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

**Disposition.** IS-DEC-010 resolves §8.1 and the initial values in §8.2. IS-DEC-011 settles the rule in §7.4. IS-AUD-020 remains partially resolved. IS-DEC-012 settles the five logical sources in §7.5. IS-DEC-013 settles the comparison. IS-DEC-014 settles the seven role mappings. IS-DEC-015 settles origin and current time. IS-DEC-016 settles operation references. IS-DEC-017 settles generation scopes. IS-DEC-018 settles counter structure and restoration. IS-DEC-019 settles the first eight combat sequences. IS-DEC-020 settles additional identities and local cycles. IS-DEC-021 settles the event ordinal. IS-DEC-022 settles the action commit ordinal. IS-DEC-023 settles initial values and increments for four sequences. IS-DEC-024 settles capacity and atomic checks. IS-DEC-025 settles the narrow lifecycle response. IS-DEC-026 settles the classification and evidence requirements. IS-DEC-027 settles causal admission and FIFO. IS-DEC-028 settles same-event order. IS-DEC-029 settles logical evidence for the original group. IS-DEC-030 settles phase-local durable step counting. IS-DEC-031 settles phase 1 work-unit mappings and logical continuation. IS-DEC-032 settles SCHED-006 recovery evidence. IS-DEC-033 settles the four-category relative order and its carry-over in §8.6. IS-DEC-034 settles activation check evidence in §8.7. IS-DEC-035 settles the original producer bindings and creation-order evidence in §8.8. IS-DEC-036 in §8.9 is approved for check cardinality. IS-DEC-040 resolves the scoped same-event equipped creation order separately. IS-DEC-037 settles the standard Pal basic attack scheduling link and derived readiness in §8.10. IS-DEC-038 settles the standard character basic attack scheduling link, readiness and recovery in §8.11. IS-DEC-039 settles standard class skill check cardinality and binding in §8.12. IS-DEC-040 settles scoped standard equipped-slot creation order in §8.13. IS-DEC-041 settles the common same-event standard activation creation order in §8.14. IS-DEC-042 settles scoped mixed creation order and shared identity allocation in §8.15. IS-DEC-043 establishes scoped within-kind creation-order evidence in §8.16. IS-DEC-044 establishes scoped effect expiration creation order in §8.17. IS-DEC-045 establishes scoped cooldown readiness creation order in §8.18. IS-DEC-046 establishes scoped resource regeneration creation order in §8.19. Concrete unresolved emissions, other producer orders, unresolved or special-case interleaving, special producer rules and physical bindings remain open. IS-AUD-019 still requires field adapters in §§3–6. Review the boundary wording in §9 separately. Keep IS-AUD-002 and IS-AUD-005 open until cross-record coherence is demonstrated. No acceptance scenario, mode initialization policy or complete contract has been ratified here.
