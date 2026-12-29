# SYS-002.D.13.7 — CLF-016
## Proposal — Immutable InputSet Schema and Mode-Specific Initialization Contract

**Proposal ID:** CLF-016-IS-PROP-001  
**Version:** 0.60\
**Date:** 29 December 2026\
**Status:** proposed_for_owner_review  
**Approval:** partial — CLF-016-IS-DEC-001 through IS-DEC-053 approved within their explicit scopes. Other contract decisions remain pending.\
**Implementation:** not_started  
**Tests:** not_executed  
**Dependencies** include CLF-016 InputSet audit 0.60, CP-AUD-002, CP-AUD-005, SCHED-018 and FB-DEC-07.

> This is a proposed logical data contract. It does not amend the canonical GDD v1.3.0, ratify CLF-016 globally, approve MOD-FB-005 or authorize implementation. All invariants and acceptance scenarios below remain proposals except the subsets explicitly approved in CLF-016-IS-DEC-001 through IS-DEC-051.

## 1. Objective

Define the immutable initial-input record referenced by CombatCheckpoint.DeterministicInputReference, then define one generic extension point for mode-specific initialization data.

The contract must make a complete combat replay possible from:

- the exact immutable initial state and configuration;
- the exact rules, engine, scheduler and RNG versions;
- the exact combat seed;
- the exact initially scheduled operations and scheduler state;
- the exact mode-specific initialization data, when required;
- the exact append-only external-command stream and requested prefix.

The design materializes the existing DeterministicCombatInput / SCHED-018 contract. It does not introduce a second deterministic-combat model.

## 2. Design principles

1. **One immutable source:** one InputSet is authoritative for the initial deterministic inputs of one CombatId.
2. **No live reconstruction:** recovery never refreshes actor state, configuration, mode state, participant bindings or profiles from mutable sources.
3. **Generic first, mode-specific second:** generic engine state is represented by generic fields; mode orchestration data is isolated in a typed extension.
4. **Strict versioning:** InputSet schema, nested payload schema, gameplay policy, ruleset, engine, configuration, event ordering, RNG and canonicalization versions remain distinct.
5. **Explicit references:** every external immutable artifact is identified and content-verified; a storage location alone is not proof of identity.
6. **Closed-world validation:** unknown or incompatible required types/versions fail closed; no silent defaults or fallback to the current policy.
7. **Deterministic representation:** all collections use declared canonical ordering, independent of dictionary, object, thread or Unity iteration order.
8. **Recovery immutability:** the original InputSet and its hash are reused unchanged for every recovery attempt.

## 3. Proposed logical schema

### 3.1 InputSet

~~~text
InputSet
├── InputSetId: OpaqueId
├── CombatId: CombatId
├── VersionEnvelope: VersionEnvelope
│   ├── EngineVersion: VersionId
│   ├── SchemaVersion: VersionId                  # equals InputSetSchemaVersion
│   ├── ModePolicyId: OpaqueId
│   ├── ModePolicyVersion: VersionId
│   ├── OutcomeDeterminationPolicyVersion: Optional<VersionId>
│   ├── RulesetVersion: VersionId
│   ├── ConfigurationVersion: VersionId
│   ├── ConfigurationHash: HashDigest
│   ├── EventOrderingPolicyVersion: VersionId
│   └── RngAlgorithmVersion: VersionId
├── ConfigurationSnapshotRef: ImmutableTypedPayloadReference
├── ModePolicyArtifactRef: ImmutableTypedPayloadReference
├── CombatRandomContext: CombatRandomContext
│   ├── CombatSeed: DeterministicSeed
│   └── DecisionLedgerId: OpaqueId
├── InitialState: CombatInitialState
│   ├── ActorStates: Collection<ActorStateSnapshot>
│   ├── ActionStates: Collection<ActionStateSnapshot>
│   ├── ResourceStates: Collection<ResourceStateSnapshot>
│   ├── CooldownStates: Collection<CooldownStateSnapshot>
│   ├── EffectInstances: Collection<EffectInstanceSnapshot>
│   ├── EffectTickSchedules: Collection<EffectTickScheduleSnapshot>
│   ├── ShieldInstances: Collection<ShieldInstanceSnapshot>
│   ├── ModifierContributions: Collection<ModifierContributionSnapshot>
│   ├── OffensiveSnapshots: Collection<ImmutableSnapshotReference>
│   ├── PalAttackScheduleStates: Collection<PalAttackScheduleSnapshot>
│   └── DomainExtensionStates: Collection<StrictVersionedTypedPayload>
├── InitialScheduledOperations: OrderedCollection<ScheduledOperation>
├── InitialSchedulerState: InitialSchedulerState
│   ├── LogicalTimeUs: LogicalTimeUs
│   ├── CurrentPhase: SchedulerPhase
│   ├── PhaseResumeCursor: PhaseResumeCursor
│   │   ├── PhaseStepOrdinal: NonNegativeInteger
│   │   ├── NextOperationId: Optional<OpaqueId>
│   │   └── PhaseState: NOT_STARTED | IN_PROGRESS | CLOSED
│   ├── PendingOperations: OrderedCollection<PendingOperationRef>
│   ├── OperationGenerations: Collection<OperationGeneration>
│   └── DeterministicSequenceCounters: Collection<SequenceCounter>
├── InitialCausalQueue: OrderedCollection<PendingCausalOperationRef>
├── ModeInitializationInputs: Optional<StrictVersionedTypedPayload>
│   ├── PayloadType: OpaqueId
│   ├── PayloadSchemaVersion: VersionId
│   └── PayloadBody: TypedPayload
├── CommandStreamId: OpaqueId
├── CommandStreamSchemaVersion: VersionId
├── CommandCanonicalizationVersion: VersionId
└── Integrity: InputSetIntegrity
    ├── CanonicalizationVersion: VersionId
    ├── InputSetHash: HashDigest
    └── PayloadReference: Optional<PayloadReference>
~~~

This shape is a logical proposal, not a commitment to an inline serialization or physical storage representation.

### 3.2 Field semantics

| Field | Contract |
|---|---|
| InputSetId | Stable identity of this immutable input set. |
| CombatId | Exact combat instance to which the input set belongs. |
| VersionEnvelope | Complete semantic/runtime version envelope needed to interpret and replay the inputs. |
| ConfigurationSnapshotRef | Stable reference to the exact immutable combat configuration artifact and its own dependency closure. |
| ModePolicyArtifactRef | Mandatory stable reference to the exact immutable mode-policy artifact and its own dependency closure; its semantic identity/version must match VersionEnvelope. |
| CombatSeed | Exact seed consumed by the deterministic RNG contract. |
| DecisionLedgerId | Stable identity of the durable RNG decision ledger referenced by the GENESIS checkpoint. |
| InitialState | Complete initial actor/action/resource/effect/modifier/snapshot state required to begin execution. |
| InitialScheduledOperations | Complete initial set of scheduled operations, represented using the canonical ScheduledOperation contract. |
| InitialSchedulerState | Initial logical clock, phase/cursor, operation-generation and deterministic sequence state. |
| InitialCausalQueue | Explicit `[]` at GENESIS under IS-DEC-010. |
| ModeInitializationInputs | Optional, strictly typed mode-specific initialization payload. Its presence rule is declared by the pinned mode policy. |
| CommandStreamId | Identity of the durable append-only command stream associated with this combat. |
| CommandStreamSchemaVersion | Immutable schema version of the command-stream record envelope; it must match the stream header. |
| CommandCanonicalizationVersion | Canonical representation used to hash command records in the pinned stream. |
| Integrity | Canonicalization version, immutable input-set hash and optional physical payload reference. |

### 3.2.1 ConfigurationSnapshotRef — reviewed constraints

The proposed reference reuses the generic `ImmutableTypedPayloadReference` defined in section 8.2. It is distinct from `ImmutableInputReference`, which identifies the InputSet and carries the command-stream identity.

The reference contract is proposed to require:

1. `PayloadId` identifies the exact immutable configuration artifact.
2. `PayloadType` identifies the combat-configuration snapshot family; its stable discriminator must be registered and resolvable.
3. `PayloadSchemaVersion` identifies the artifact data schema, not the semantic `ConfigurationVersion`.
4. `CanonicalizationVersion` identifies the canonical representation used to calculate this artifact's `PayloadHash`. It is independent of the InputSet integrity canonicalization version unless a separate contract explicitly equates them.
5. `PayloadHash` must equal `VersionEnvelope.ConfigurationHash` exactly, including algorithm identifier and digest bytes.
6. `PayloadReference` must resolve durable, immutable content whose canonical payload verifies against `PayloadHash`. A storage locator alone is not proof of identity or integrity.
7. The snapshot must be closure-complete for replay with respect to configuration-owned dependencies. Every transitive configuration profile/definition dependency required by the combat must be embedded or pinned through its own immutable typed reference, with exact schema/version/hash verification. The ModePolicy artifact and its dependencies are a separate root closure under section 3.2.2. Recovery must not resolve mutable current/latest definitions.
8. The root snapshot's immutable content must bind the deterministic dependency-closure manifest: every external dependency's stable identity, exact version/schema and content hash must be covered by the verified root content.
9. The InputSet hash binds the configuration artifact identity and content hash, not a mutable physical storage locator.

The ModePolicy artifact is a separate semantic authority and is not included in this configuration root's dependency closure. The InputSet carries a separate mandatory `ModePolicyArtifactRef`, defined in section 3.2.2. The configuration root's manifest binds only configuration dependencies. If a dependency is independently required by both roots, each root may reference the same immutable artifact identity/hash in its own closure.

**Owner-approved scope — IS-DEC-002:** the `ImmutableTypedPayloadReference` logical fields and integrity semantics above, equality of `PayloadHash` with `VersionEnvelope.ConfigurationHash`, dependency-closure completeness, and exclusion of the physical locator from `InputSetHash` are approved. The dependency-manifest schema/serialization and operational retention guarantee remain proposed; IS-DEC-002 does not approve the separate ModePolicyArtifactRef field or its resolution mechanism.

### 3.2.2 ModePolicyArtifactRef — owner-approved separate immutable root

The InputSet adds:

~~~text
ModePolicyArtifactRef: ImmutableTypedPayloadReference
~~~

This reference identifies the exact immutable artifact whose content defines the mode policy selected by `VersionEnvelope.ModePolicyId` and `VersionEnvelope.ModePolicyVersion`. It is a separate root from `ConfigurationSnapshotRef`; it is not nested inside the configuration snapshot's dependency manifest.

Approved constraints:

1. `PayloadId` identifies the exact immutable mode-policy artifact. It is not assumed to equal `ModePolicyId`; the former identifies the artifact instance, while the latter identifies the semantic policy family.
2. `PayloadType` is a registered, stable discriminator for the mode-policy artifact family.
3. `PayloadSchemaVersion` identifies the policy artifact's data schema. It is distinct from `ModePolicyVersion`, which identifies the semantic gameplay rules.
4. `CanonicalizationVersion` identifies the canonical representation used to verify this artifact's own `PayloadHash`; it is independent of both the configuration artifact and InputSet canonicalization versions.
5. The resolved artifact content must declare `ModePolicyId` and `ModePolicyVersion` exactly equal to the corresponding `VersionEnvelope` fields. For a mode with an authoritative daily/event scope, those values must also equal the pair pinned by that scope.
6. `PayloadHash` verifies the exact immutable policy artifact content, including its dependency manifest. It is independent of `VersionEnvelope.ConfigurationHash`; no equality between the two hashes is implied.
7. `PayloadReference` resolves the exact durable immutable content. Its mutable physical locator is excluded from the InputSet hash; the logical reference metadata and `PayloadHash` are included.
8. The policy artifact's own dependency closure is verified recursively under section 8.3. It is not silently folded into the configuration root's closure.
9. The artifact reference is mandatory whenever `VersionEnvelope.ModePolicyId` and `ModePolicyVersion` are mandatory, even if the policy declares `ModeInitializationInputs` forbidden or optional. The artifact is needed to interpret the policy; the mode payload has a separate presence rule.
10. The InputSet captures the exact resolved reference. Recovery verifies that reference and its content; it does not resolve a newer policy or consult a mutable current-policy alias.

**Approved daily-scope resolution — IS-DEC-006:** the approved MOD-FB-004 `FamilyBrawlDailyConfrontation` continues to pin `ModePolicyId` / `ModePolicyVersion` without adding an artifact-reference field. Model A is normative: an immutable, version-locked catalog/resolver maps each exact semantic pair to one and only one `ImmutableTypedPayloadReference`; the mapping cannot be changed or repointed. The authoritative daily/event scope resolves the pair at initialization, and each combat InputSet in that scope captures the exact reference. A conflicting mapping or a different reference for the same pair fails closed. Recovery never consults a mutable current catalog. MOD-FB-004 is not amended.

IS-DEC-006 approves this mandatory independent ModePolicy artifact root, its exact semantic identity/version checks and Model A resolution without reservation. This decision does not approve MOD-FB-005.

### 3.2.3 CombatRandomContext — reviewed constraints

The proposed context remains:

~~~text
CombatRandomContext
├── CombatSeed: DeterministicSeed
└── DecisionLedgerId: OpaqueId
~~~

The following constraints are proposed:

1. `CombatSeed` is an immutable value, not an identifier. Its exact bytes are preserved. Allowed length and interpretation are governed by the pinned `RngAlgorithmVersion`.
2. `DecisionLedgerId` is the stable opaque identity of the durable RNG decision ledger for this `CombatId`. It is distinct from the seed and from `RngAlgorithmVersion`.
3. Both values are included in `InputSetHash`; recovery reuses them unchanged.
4. `CombatCheckpoint.RandomDecisionLedgerCursor.DecisionLedgerId` must exactly match this `DecisionLedgerId`.
5. At GENESIS, the ledger exists with an empty committed decision prefix; `LastCommittedDecisionOrdinal` is absent. The checkpoint retains the ledger cursor/integrity proof, not a copy of the complete decision history.
6. Each RNG evaluation uses the canonical `CombatRandomDecisionKey` from D.13.3, composed from the seed, pinned RNG algorithm version and stable logical decision identity (`ActionId`, optional `ImpactId` / `TriggerEventId`, `DecisionKind`, `DecisionOrdinal` and optional `TargetActorId`).
7. An ineligible decision does not exist and consumes no RNG result. Re-evaluation of the same decision key must reuse the same result and must not create a second committed decision.
8. `DecisionOrdinal` in the logical decision key is distinct from `DecisionLedgerOrdinal`, which orders committed records in the durable ledger.
9. One logical `DecisionKey` maps idempotently to one `DecisionId` and one committed result. Reusing the same key with conflicting content/result is an integrity conflict.
10. `DecisionOrdinal` allocation must be deterministic within an explicitly declared scope and independent of diagnostics, callback order and Unity iteration. No global mutable draw index may become an alternative decision identity.

The canonical GDD `CombatRandomDecisionKey` is the approved logical decision-key type for the durable ledger. `DecisionKey`, `DecisionId`, `DecisionOrdinal` and `DecisionLedgerOrdinal` remain distinct identities/order values. A separate `StableDecisionKey` model is not permitted.

**Owner-approved scope — IS-DEC-003 to IS-DEC-005:** the immutable seed/ledger context, GENESIS cursor binding, durable-ledger separation, canonical decision-key reuse, deterministic ordinal allocation and same-key idempotency are approved. The empty GENESIS ledger-prefix integrity representation and seed-generation policy remain open.

The initial-state collections reuse the logical state contracts already present in CombatCheckpoint.StateSnapshot. They are the initial source from which the GENESIS checkpoint projection is validated; they are not a second mutable runtime store.

The initial scheduled-operation records use the existing D.13.1.3 ScheduledOperation shape. Their canonical order must follow the approved scheduler ordering contract. InitialSchedulerState contains scheduler cursors/counters, not a second copy of the scheduled-operation bodies. Its pending-operation references are a deterministic projection of InitialScheduledOperations, not a second collection of operation bodies.

The actor/action/effect entries must be complete enough to reconstruct the scheduler's required CombatActorRegistry, CombatActionRegistry and CombatEffectRegistry. In particular, actor entries must preserve combat-scoped ActorId, actor kind, team, owner, source-definition identity, capabilities and initial state; action entries must preserve action identity, actor/owner binding, action kind, origin definition, state and targeting context; effect entries must preserve effect-instance identity, definition, source/owner/target binding, lifetime and tick state. Configuration-owned static definitions and profiles must resolve through the pinned immutable configuration artifact; mode-specific semantic rules must resolve through the separate pinned ModePolicyArtifactRef. The exact adapters to the D.13.1–D.13.6 records remain subject to coherence review; these fields are coverage requirements, not a new competing actor/action model.

All collections, including actor/action/effect registries, initial operations, modifier contributions, snapshots and extension states, use their declared canonical ordering. IS-DEC-010 requires an explicit empty initial causal queue.

**Owner-approved scope — IS-DEC-009 (18 December 2026):** `InitialState` is closure-complete for all execution-relevant initial runtime state and reuses the existing D.13.1–D.13.6 logical contracts. `InitialScheduledOperations` is the authoritative collection of complete `ScheduledOperation` bodies. `InitialSchedulerState.PendingOperations` and `InitialCausalQueue` are ordered, disjoint reference projections; every reference resolves exactly once to an operation body. This approval does not ratify the exact field-level adapters, nullability/cardinality rules, the complete InputSet schema or the GENESIS phase/cursor contract.

**[IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md)** separately approves the phase vocabulary and strict GENESIS values in §7.2.2.

### 3.3 InputSet schema version

The VersionEnvelope.SchemaVersion inside the InputSet identifies the InputSet record schema. It is the value exposed as InputSetSchemaVersion in DeterministicInputReference.

Therefore:

~~~text
InputSet.VersionEnvelope.SchemaVersion
    == CombatCheckpoint.DeterministicInputReference.InputSetSchemaVersion
~~~

The VersionEnvelope.SchemaVersion inside CombatCheckpoint identifies the checkpoint record schema and is independent.

## 4. Version separation and equality

| Dimension | Authority | Must not be confused with |
|---|---|---|
| InputSetSchemaVersion | InputSet schema | Mode payload schema or checkpoint schema |
| CommandStreamSchemaVersion | Command-stream record envelope schema | InputSet or mode-payload schema |
| CommandPayloadSchemaVersion | Individual typed command payload schema | Command-stream envelope or InputSet schema |
| PayloadSchemaVersion | Schema of the typed payload identified by its local envelope, including mode payloads and referenced typed artifacts | InputSet schema or semantic mode/configuration version |
| CommandCanonicalizationVersion | Canonical representation for append-only command hashes | InputSet canonicalization unless explicitly declared identical |
| ModePolicyId / ModePolicyVersion | Mode gameplay semantics | Payload schema or engine ruleset |
| ModePolicyArtifactRef | Exact immutable mode-policy artifact content and integrity reference | ConfigurationSnapshotRef, ConfigurationVersion or ModePolicyVersion itself |
| EngineVersion | Runtime/engine compatibility | Ruleset version |
| RulesetVersion | Shared combat mechanics | Mode policy or calculation profile |
| ConfigurationVersion / ConfigurationHash | Exact frozen configuration | Ruleset version or InputSet hash |
| EventOrderingPolicyVersion | Scheduler ordering semantics | RNG version |
| RngAlgorithmVersion | RNG algorithm | Combat seed |
| CanonicalizationVersion | Canonical representation used for InputSetHash | Record schema or gameplay policy |

### 4.1 Cross-record version rules

1. The InputSet's ModePolicyId and ModePolicyVersion must match the policy pinned by the mode's authoritative daily/event scope.
2. The checkpoint's semantic version fields must exactly match the InputSet's corresponding semantic fields: engine, mode policy, outcome-determination policy when present, ruleset, configuration, event ordering and RNG.
3. The checkpoint's own VersionEnvelope.SchemaVersion remains the checkpoint schema version; it is not copied from the InputSet.
4. The configuration artifact resolved through ConfigurationSnapshotRef must match ConfigurationVersion and ConfigurationHash; its PayloadHash must equal VersionEnvelope.ConfigurationHash. Its PayloadSchemaVersion is the configuration artifact's data-schema version and is distinct from the semantic ConfigurationVersion.
5. ModeInitializationInputs.PayloadSchemaVersion must be supported by the pinned ModePolicyVersion; schema compatibility does not imply policy compatibility.
6. CommandStreamSchemaVersion and CommandCanonicalizationVersion in the InputSet must exactly match the immutable command-stream header. Each command payload must declare a supported command type and payload schema version.
7. A version migration is permitted only through a separately versioned and explicitly approved compatibility/migration contract. No automatic fallback to the latest version is allowed.
8. The resolved `ModePolicyArtifactRef` content must declare the exact `ModePolicyId` / `ModePolicyVersion` pair in `VersionEnvelope`; for a mode with a daily/event scope, it must also match the pair pinned by that scope.
9. The exact `(ModePolicyId, ModePolicyVersion)` pair resolves to one immutable policy artifact reference. Repointing the pair to a different artifact identity or hash is an integrity conflict.
10. `ModePolicyArtifactRef` is a required immutable root even when the mode-initialization payload itself is forbidden or absent.

The canonical GDD's CombatEngineRulesetVersion maps to VersionEnvelope.RulesetVersion; it does not introduce a parallel ruleset-version field.

## 5. Mode-specific initialization envelope

### 5.1 Cardinality and presence

The proposed generic field is:

~~~text
ModeInitializationInputs: Optional<StrictVersionedTypedPayload>
~~~

The resolved immutable ModePolicy artifact, whose ModePolicyId / ModePolicyVersion must match VersionEnvelope, declares whether the payload is:

- required;
- optional; or
- forbidden.

The generic engine must not infer the rule from whether a payload happens to be present. If the policy requires a payload and it is absent, preparation fails. If the policy forbids one and it is present, preparation fails. If the policy allows one, its type and schema must be declared compatible by that policy version.

The V1 proposal permits at most one mode-initialization envelope per InputSet. A future requirement for multiple independently versioned mode extensions requires a separate design decision; it must not be simulated by unordered or duplicate payload fields.

### 5.2 Typed envelope

~~~text
StrictVersionedTypedPayload
├── PayloadType: OpaqueId
├── PayloadSchemaVersion: VersionId
└── PayloadBody: TypedPayload
~~~

This is the proposed common strict envelope for mode-initialization payloads and typed domain-extension state. It gives the generic VersionedTypedPayload description one explicit field shape. The existing TerminalStateSnapshot.ModeOutcomeInputs field-name difference remains a separate consistency item.

- PayloadType is a stable discriminator identifying the domain payload family.
- PayloadSchemaVersion identifies the exact schema of the body.
- PayloadBody is validated against that exact type/version pair.
- The wrapper and complete body are included in InputSetHash.
- Unknown type, unsupported version, invalid body, missing required field or incompatible policy binding blocks admission.
- Unknown fields cannot be silently discarded if doing so could alter meaning or deterministic execution.

The field name PayloadBody is proposed to align with the approved FinalizationCandidate.OutcomePayload shape. The existing ModeOutcomeInputs.Payload naming requires a separate consistency review before being normalized.

### 5.3 Separation of responsibilities

The mode payload contains only mode-specific initialization metadata and bindings. It must not duplicate generic actor state, resources, configuration or the mode policy version.

The generic InputSet owns the exact initial combat state. The mode payload may refer to generic actors by their ActorId, but it must validate those references against the generic actor registry.

## 6. Command-stream boundary and hash semantics

### 6.1 InputSetHash preimage

The proposed canonical preimage includes:

- InputSetId and CombatId;
- the InputSet schema version and complete VersionEnvelope;
- the configuration snapshot's logical reference identity and type/schema/canonicalization/content-hash metadata (including `PayloadId`, `PayloadType`, `PayloadSchemaVersion`, `CanonicalizationVersion` and `PayloadHash`), with `PayloadReference` physical location excluded;
- the exact configuration snapshot content hash, equal to `VersionEnvelope.ConfigurationHash`;
- the mode-policy artifact's logical reference identity and type/schema/canonicalization/content-hash metadata, with its `PayloadReference` physical location excluded;
- CombatSeed and DecisionLedgerId;
- every initial-state field and collection;
- every initial scheduled operation and its canonical order;
- initial scheduler and causal-queue state;
- the complete ModeInitializationInputs wrapper and body, when present;
- CommandStreamId, CommandStreamSchemaVersion and CommandCanonicalizationVersion;
- CanonicalizationVersion.

The preimage excludes its own InputSetHash, physical storage location, write timestamps and diagnostic metadata. An external payload reference does not replace content verification: the referenced content must be immutable and its declared hash must be checked before use.

### 6.2 Append-only command stream

The command stream is a separate durable append-only record set. Its proposed immutable header is:

~~~text
CommandStreamHeader
├── CommandStreamId: OpaqueId
├── CommandStreamSchemaVersion: VersionId
└── CommandCanonicalizationVersion: VersionId
~~~

Its proposed logical command record is:

~~~text
CommandStreamRecord
├── CommandId: OpaqueId
├── CommandOrdinal: CommandOrdinal
├── LogicalTimestampUs: LogicalTimeUs
├── CommandType: OpaqueId
├── CommandPayloadSchemaVersion: VersionId
├── CommandPayload: TypedPayload
└── CommandHash: HashDigest
~~~

CommandStreamSchemaVersion identifies the stream-record envelope; CommandPayloadSchemaVersion identifies the typed command body. Both are pinned and must be supported for replay.

1. CommandStreamId, CommandStreamSchemaVersion and CommandCanonicalizationVersion are created and bound to the InputSet before the GENESIS checkpoint is published; the immutable stream header must match all three.
2. The InputSet hash covers the stream identity and its immutable header versions, not commands appended after InputSet creation.
3. Each command has a stable command identity, strictly ordered CommandOrdinal, logical timestamp, command type, immutable command-payload schema version, typed content and content hash computed with the pinned CommandCanonicalizationVersion.
4. Accepted and applied command cursors remain distinct.
5. A checkpoint records the exact accepted/applied cursor state.
6. A recovery attempt records the exact accepted command prefix in CommandStreamBoundary.
7. If no command has been accepted, the boundary's ordinal, command ID and hash are all absent.
8. A command accepted but not applied remains durable and is available for recovery.
9. The same command identity with different canonical content is an integrity conflict.

This gives SCHED-018 a precise mapping without making the immutable InputSet hash change as the live command stream grows.

## 7. GENESIS checkpoint consistency

### 7.1 Preparation sequence

The proposed logical sequence is:

1. Resolve and pin all required versions and immutable configuration artifacts.
2. Build the complete generic initial state and initial scheduled-operation set.
3. Resolve the mode-specific payload requirement from the pinned ModePolicyVersion; validate the typed payload if required.
4. Create the durable CommandStreamId and RNG decision-ledger identity.
5. Canonicalize the complete InputSet and calculate InputSetHash.
6. Persist the immutable InputSet and all referenced immutable artifacts; verify their hashes and availability.
7. Construct and persist the GENESIS checkpoint from that exact InputSet.
8. Verify the checkpoint's DeterministicInputReference and all initial-state equivalence checks.
9. Only after the InputSet and usable GENESIS checkpoint are durable may the first-combat admission boundary approved by FB-DEC-07 succeed.
10. Combat execution begins only after the admission boundary succeeds.

A failed admission after preparation does not make the combat executable, does not mutate Family Brawl queues or streaks and does not create a gameplay result. The exact retention/cleanup of an unadmitted prepared InputSet remains a physical lifecycle policy and is not specified here.

### 7.2 GENESIS equality rules

The GENESIS checkpoint must reference the exact:

- InputSetId;
- InputSetHash;
- InputSetSchemaVersion;
- CommandStreamId.

Its StateSnapshot, SchedulerSnapshot, CausalQueueSnapshot, RandomDecisionLedgerCursor, InputCommandCursor and semantic VersionEnvelope must be a deterministic projection of the InputSet and its exact command-stream boundary.

At GENESIS:

- CaptureBoundary.BoundaryKind = GENESIS;
- no prior durable transaction or commit sequence exists;
- JournalPosition.PositionKind = EMPTY;
- the RNG decision ledger has no committed decisions, while its identity is already established;
- the command cursor represents the exact accepted/applied prefix; when empty, all command ordinal/ID/hash fields are absent;
- no runtime mutation or gameplay event has been executed.

#### 7.2.1 State comparison under review

The [InitialState to GENESIS matrix](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) is a companion audit, outside the approved data shape. Compare the eleven `InitialState` collections by exact scoped identity, membership, presence and logical value. Populate `StateSnapshot.OperationStates` only from `InitialScheduledOperations`. Verify all embedded indices and external references, preserve captured offensive values and rebuild only provably derived caches. A matching collection name or total cannot establish equivalence.

IS-AUD-019 records the unresolved adapters. It grants no permission to seed prior same-combat commitments into GENESIS.

#### 7.2.2 Approved Scheduler phase states and strict GENESIS

[IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) approves the shared `PhaseState` vocabulary of `NOT_STARTED`, `IN_PROGRESS` and `CLOSED`. The earlier `OPEN` has no automatic translation. At GENESIS, compare `InitialSchedulerState` and `SchedulerSnapshot` before any Scheduler work.

- `LogicalTimeUs` equals this combat’s `CombatTimeOriginUs`. `CurrentPhase` is `EXPIRE_EFFECTS` (phase 0).
- `PhaseResumeCursor.PhaseState` is `NOT_STARTED` and `PhaseStepOrdinal` is `0` completed steps.
- `PendingOperations` includes every pending ordinary operation in canonical order. `NextOperationId` identifies the first independent operation already due and selectable for that instant and phase, or is absent when there is none. No operation is consumed.
- `CurrentReactionChainId` is absent. `InitialCausalQueue` and `CausalQueueSnapshot.PendingImmediateReactions` must both be explicit `[]`. These initial constraints do not clear later admitted work.

The [queue comparison](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#72-bidirectional-check) still needs verifiable ordering and remaining producer bindings. [The approval boundary](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#82-strict-pre-execution-genesis) leaves POST_COMMIT numbering, the command cursor and lifecycle status open.

#### 7.2.3 Approved source rule for canonical order

[IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) approves [one declared source per ordering component](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#74-evidence-for-the-ordering-key) for each category of independent operation. Derive a component from immutable inputs and pinned rules when uniquely reproducible. Otherwise preserve the assigned value once with its logical owner and resolve it by scoped identity. Missing, ambiguous or conflicting evidence blocks verification of that restoration path. Never substitute another source on failure or infer the order from the queue being verified.

The §3.1 record is unchanged. Carrier fields, additional ordinal scopes, producer-specific bindings require separate review.

#### 7.2.4 Approved logical sources of the five indirect values

The [five source choices](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#75-sources-for-the-five-indirect-values) are approved under [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md). Derive `PhasePriority` and `ActionPriority` using `VersionEnvelope.EventOrderingPolicyVersion` and the verified category, context and relevant frozen definition. Within `CombatId`, bind `RootActionSequence` to `RootActionId`, `ActorSortKey` to the designated `ActorId` and `OperationOrdinal` to `OperationId` before sorting. Under §7.2.3, keep only necessary assignments with their respective logical owners. Resolve them before validating either queue or its cursor.

The direct `ScheduledTimeUs` and final `OperationId` remain on the existing body. No new fields are added to §3.1 here. [Remaining allocator mechanics](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#77-clock-references-generations-and-counters) need separate decisions.

#### 7.2.5 Approved comparison of absent ranks

[IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) applies separately to `RootActionSequence` and `ActorSortKey` when earlier components tie. Compare two present ranks normally. A present rank precedes a legitimately inapplicable one. Two inapplicable ranks tie. A missing required rank fails validation even if an earlier component decides the order.

#### 7.2.6 Approved actor and root roles

[IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) approves [the seven role mappings](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-roles-by-operation-kind) for independent ordering. Validate provenance before comparing ranks. A missing required origin cannot convert an action-derived operation into autonomous work.

#### 7.2.7 Approved time origin

[IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) approves [the clock binding](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-source-of-the-combat-time-origin). Check `InitialSchedulerState.LogicalTimeUs` against the construction origin before sealing. Restore the origin from the verified InputSet. Use the verified checkpoint’s logical time as current time, equal to origin at GENESIS and never earlier. Keep all deadlines unchanged regardless of wall time.

#### 7.2.8 Approved operation references

[IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) approves [the ordinary and causal references](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-operation-references). Resolve `OperationId` within the enclosing `CombatId` against `InitialScheduledOperations` at GENESIS and the selected checkpoint’s `StateSnapshot.OperationStates` at later boundaries. Preserve the matching GENESIS projection. Each pending operation belongs to exactly one correct queue. Immediate references additionally require verifiable chain, parent and admission order evidence. Dangling, ambiguous, duplicate, cross-combat and overlapping references fail validation.

#### 7.2.9 Approved generation scopes

[IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) approves the [generation rules in matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-generation-scopes). Compare the generation captured by each replaceable deadline with the current value for the same combat, generator kind, producer and channel. Use the producer’s state unless the pinned contract assigns an independent generator to the Scheduler. A proven stale deadline cannot execute. Missing or ambiguous evidence fails verification. Preserve independent tick schedules unless the pinned policy couples invalidation.

#### 7.2.10 Approved deterministic sequence counters

[IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) approves [the shared counter contract](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-deterministic-sequence-counters). Use `(CombatId, Namespace, AllocationScope)` as the logical key. Derive `NextValue` from complete verified inputs and pinned rules only when unique. Otherwise store it once at the same durable boundary as the operation states. Reject missing required entries, duplicate keys, incorrect scopes and inconsistent values. Never infer the next allocation from surviving operations.

#### 7.2.11 Approved first eight sequences

[IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) approves [the eight sequences and their combat scope](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-namespace-inventory-and-allocation-scopes). Allocate deterministically and commit atomically with the associated durable state. Never reuse a committed identity. Restoration, a retry of an already committed transition or removal of obsolete work consumes no new value. An effect refresh preserves its instance ID. IS-DEC-018 governs which next values require storage.

#### 7.2.12 Approved additional identities and cycles

[IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) approves [six combat identities and two local sequences](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-additional-identities-and-local-cycles). Scope attack cycles by combat and Pal, and committed tick ordinals by combat, effect instance and channel. Rescheduling alone advances neither sequence. IS-DEC-018 still governs counter storage.

#### 7.2.13 Approved event ordinal projection

[Matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-interpretation-of-currentexecutionordinal) under IS-DEC-021 requires deriving `CurrentExecutionOrdinal` from the verified journal position at the durable boundary. It is absent for `EMPTY` and equals `LastEventExecutionOrdinal` for `EVENT_PREFIX`. The next allocation, phase progress and commit sequence remain distinct.

#### 7.2.14 Approved action commit ordinal

[IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) approves [one strictly increasing rank per successful action commitment](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-action-commit-ordinal) within a combat. Commit it atomically with the record in Scheduler order. A child needs its own successful commitment to receive a rank. Preserve the ordinal on retry and later cancellation. Rejection and rollback allocate no durable commitment rank. Transaction and journal order remain distinct.

#### 7.2.15 Approved numeric conventions

[IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) approves [the four numeric sequences](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-numeric-rules-for-four-combat-sequences). For new combats under this policy, start each at 1 independently and advance by one per new durable assignment. Commit the advances with the associated facts. Restore their actual next values under IS-DEC-018. Preserve prior commitments and do not renumber existing combats.

#### 7.2.16 Approved capacity and exhaustion

[IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) approves [the capacity rule](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-and-exhaustion-rules) for the four sequences in §7.2.15. Resolve retries first. For positive demand `k` require `AVAILABLE` with `1 ≤ n ≤ M` and `k − 1 ≤ M − n` for every affected sequence before committing any change. Here `M = 9 223 372 036 854 775 807`. Commit `EXHAUSTED` with the last assignment and preserve it on restore. Zero demand needs no allocation.

#### 7.2.17 Approved lifecycle response

[IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) approves [matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-lifecycle-response-to-capacity-failure) for mandatory capacity blocks after admission. Exhaustion alone leaves the lifecycle unchanged. A complete recovery requires both verifiable restoration and a lawful continuation in this case. Use AbortCommit only when the unavoidable block is established across all lawful paths, with no prior terminal state.

#### 7.2.18 Approved capacity failure evidence

[IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) approves [the scoped classification and evidence](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-failure-evidence): the four code values, failed continuation with a retained verified point, and required immutable proof. Concrete field bindings and the exhaustive taxonomy remain open.

#### 7.2.19 Approved causal admission and ordering

[IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) approves [immediate reaction identity and FIFO](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-causal-admission-and-ordering). Use one `OperationId` per one-to-one admitted operation. Begin `CausalAdmissionOrdinal` at 1 per chain and advance by one per new admission atomically with the triggering work. Within a batch use increasing triggering event order and require a pinned order within each event. Restore the exact queue, provenance and counter. Admission and resolution remain distinct.

#### 7.2.20 Approved order within one triggering event

[IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) approves the [same-event comparator](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-order-within-one-triggering-event). After eligibility and exclusive choices, sort distinct eligible immediate outputs by definition rank, producer occurrence rank and output position in ascending lexicographic order before allocating IDs and ranks. Reject the atomic unit before publication for missing bindings, policy conflicts or duplicate full keys on distinct outputs. Preserve FIFO and verify the original order on recovery.

#### 7.2.21 Approved producer order evidence

[IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) approves [producer order evidence](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-producer-order-evidence). Bind the triggering event and its original context to every definition, actual producer and output. Derive only uniquely reproducible positions from retained immutable facts. Otherwise preserve the required pre-allocation evidence in the same source commit. Verify the full ordered group, including resolved or invalidated operations, before relying on its pending projection. Apply existing fallback if unverifiable.

#### 7.2.22 Approved phase progress after GENESIS

[IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) approves [phase progress after GENESIS](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#83-approved-phase-progress-after-genesis). Count each distinct separately committed phase operation once, including local reaction processing, and an AoE only once. Preserve the count across subphases and closure. Begin at zero for each new timestamp and phase pair. Pure transitions, admissions within the source operation, retries and uncommitted attempts add no steps. Section 7.2.23 supplies the approved logical phase 1 mappings. Physical encoding remains open.

#### 7.2.23 Approved phase 1 continuation

[IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) approves [phase 1 continuation](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#84-approved-phase-1-continuation). Readiness, selection and commitment map to existing durable units. An in-progress phase 1 cursor must identify the exact subphase, completed work and remaining continuation even across transitions with equal counts. Preserve ordered choices, final eligibility checks and original outcomes on retry. Reject unverifiable recovery candidates under existing rules.

#### 7.2.24 Approved recovery evidence for SCHED-006

[Chapter 13, T147](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) ratifies SCHED-006. [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) approves evidence of zero or one ordinary success per combat, executor and logical instant, preserving the original commitment through cancellation and retry. A Pal acts under its own actor identity. Verify complete coverage before inferring absence. Existing phase and action ordinals retain their scopes.

#### 7.2.25 Approved phase 1 category precedence

[IS-DEC-033](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#86-approved-phase-1-category-precedence) is approved on 21 December 2026. At equal scheduled time and applicable phase and subphase, rank independent ordinary automatic checks across actors by class skill, equipped active skill, character basic attack, then autonomous Pal basic attack. Use the existing Scheduler key within a category. Preserve the verified relative order of the selected requests in 1C while revalidating each against current state. Preserve no-selection and rejection outcomes, causal closure and the ordinary commitment guard.

SCHED-005 already gives class skills precedence over new normal and Pal actions. SCHED-010 requires stability. The additional comparisons and their carry-over are the approved scope. No implicit category for `PAL_SKILL`, mixed checks or unclassified work. Producer bindings remain open.

<a id="7226-proposed-activation-check-evidence"></a>

#### 7.2.26 Approved activation check evidence

[IS-DEC-034](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#87-approved-activation-check-evidence) is approved on 21 December 2026. Bind each independent 1B activation check to one executor and one approved category before sorting. Admit separate checks from a mixed producer only when a pinned rule preserves the intended choices and determines membership and creation order. Leave incompatible producers unresolved.

If several same-category requests are allowed, order them by unique producer positions within their original check. Preserve verified check order across groups. At the durable boundary account for every outcome, including no selection, and verify completed work and the exact remaining requests before continuing 1C. No extra selection, slot priority or schema field follows from this decision. See the complete [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) decision for original producer context, stable identities, no-selection evidence and recovery exclusions.

<a id="7227-proposed-producer-bindings-before-allocation"></a>

#### 7.2.27 Approved producer bindings before allocation

[IS-DEC-035](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#88-approved-producer-bindings-before-allocation) is approved on 21 December 2026. Resolve the original class grant, equipped occurrence or group, character attack deadline or Pal schedule and local cycle as applicable. Verify each scheduling link by its declared role and generation scope. A distinct readiness operation requires evidence of its connection to the activation check; IS-DEC-037 selects the direct link for standard Pal basic attacks (§7.2.29). Resolve complete membership and deterministic creation order under pinned rules before allocating new identities and ordinals. Keep existing assignments intact. The decision leaves specific slot priorities, ambiguous producer policies and physical fields open. See [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) for the exact approved scope.

#### 7.2.28 Equipped skills ready together

[IS-DEC-036](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) is approved. The standard automatic character policy uses one independent 1B check per distinct equipped occurrence admitted for evaluation at that decision point, each yielding zero or one request for that occurrence. Readiness alone grants no admission. Preserve explicitly defined grouped or exclusive mechanics and existing scheduled work. Sections 7.2.26–27 still require verifiable positions or creation order as applicable. No slot priority or tie order is selected.

#### 7.2.29 Standard Pal basic attack scheduling

[IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) is approved on 22 December 2026. For the standard automatic `PAL_BASIC_ATTACK` policy, when an attack deadline is scheduled, `PalAttackScheduleState.ScheduledOperationId` directly references its single independent 1B `ACTION_ACTIVATION_CHECK`. The phase-1A availability verification is derived work and adds no independent readiness operation or durable step. Resolve the original check by combat, deployed Pal actor, local attack cycle, scheduling channel, applicable deadline and active generation, retaining the separate owner relation. Recompute availability from preserved progress under pinned rules; an APS change retains progress and cycle identity and invalidates the replaced deadline under IS-DEC-017/020. Preserve the existing operation and completed results on restore or retry, including no selection; verify pending work and the original request continuation under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute. Keep explicitly configured special mechanics and their original scheduling contracts intact. This decision adds no scheduler phase, field, slot priority, PAL_SKILL policy, cadence, target or combo mechanic. At strict GENESIS, retain the original initial pending work and no completed activation outcome. See [matrix §8.10](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#810-standard-pal-basic-attack-scheduling).

#### 7.2.30 Standard character basic attack scheduling

[IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) is approved on 22 December 2026. For standard automatic character `BASIC_ATTACK`, each scheduled attack deadline directly references one independent 1B `ACTION_ACTIVATION_CHECK`. Phase-1A availability verification is derived work and adds no independent operation or durable step. The schedule belongs to the executing character's individual attack state, with verifiable original producer identity and active deadline generation in the combat and scheduling channel (IS-DEC-017/035). Preserve accrued progress on APS changes, immediate first attack when the existing combat conditions are met, and suspension at zero APS (D.5.1–2). Under SCHED-006 and SCHED-011/012, a refused engagement does not consume acquired availability; re-evaluation follows the next admissible logical decision point with current eligibility checked, without reopening a closed phase or repeating an ordinary commitment at the same timestamp. Restore the original programmed operations, established outcomes and progress, including the information required for the fractional-interval accumulator, under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute; missing evidence follows existing fallback. The physical shape of the character schedule, the cycle identifier mechanism, exact re-evaluation delay and storage are open. IS-DEC-037 remains scoped to standard Pal attacks and its opening policy is unchanged. At strict GENESIS, retain the original initial schedule and pending work where applicable, with no completed activation outcome. See [matrix §8.11](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#811-standard-character-basic-attack-scheduling).

#### 7.2.31 Standard class skill checks

[IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) is approved on 22 December 2026. Under the standard automatic `CLASS_SKILL` policy, perform one independent 1B `ACTION_ACTIVATION_CHECK` per distinct effective class-skill grant admitted for evaluation at that decision point. Each check selects zero or one activation request for its grant. Readiness alone grants no admission. Bind the executing actor, effective grant, applicable definition, versioned profile and original scheduling occurrence under the pinned combat configuration and IS-DEC-035. An evolution that replaces an earlier definition, awakening extensions, multiple impacts and associated effects do not independently create additional activation checks merely by existing. Preserve expressly grouped, exclusive or special mechanics and their actual scheduled work. No new priority or tie order among class skills is selected. Preserve original scheduled checks, established outcomes (including no selection), selected requests and verified order at restoration under IS-DEC-031/032/034/035, without renewed selection or duplication. New programming must follow the existing deterministic creation-order rules and SCHED-006. No extra class grant is authorized, and physical fields and special producer policies remain open. At strict GENESIS, retain the original initial pending work and its producer bindings, with no completed activation outcome. See [matrix §8.12](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#812-standard-class-skill-checks).

#### 7.2.32 Standard equipped skill creation order

[IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. For standard automatic `EQUIPPED_SKILL` checks of the same executing character admitted under IS-DEC-036 and created by the same scheduling event for the same deadline, use ascending original equipment-slot order as the explicit business rule for their relative creation order. Establish the original occurrences, membership and slot order under the pinned policy before assigning new `OperationId` and `OperationOrdinal` under IS-DEC-035. Preserve the established order of distinct scheduling events and all original ordinals. Keep the existing seven-component Scheduler order key and category precedence. The slot rule establishes relative creation order only within its scope and does not determine interleaving with unrelated allocations. Under SCHED-006 and IS-DEC-032, at most one ordinary commitment per executing actor and logical timestamp succeeds. Remaining requests follow existing revalidation and re-evaluation rules. Restore the original occurrence and slot evidence, original assignments and established outcomes and verified continuation without retrospective reordering. Preserve expressly grouped, exclusive and special mechanics and their pinned rules. Ambiguity outside the approved rule, including unresolved cross-producer interleaving, remains subject to specific arbitration under IS-DEC-035. No general slot-first execution priority, new ordering field, allocation sequence or eligibility is approved. This also applies to newly created standard checks during preparation when the scope matches. At strict GENESIS, retain the original initial assignments and pending work with no completed selection. See [matrix §8.13](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#813-standard-equipped-skill-creation-order).

#### 7.2.33 Standard activation creation order

[IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. For newly created standard automatic independent `ACTION_ACTIVATION_CHECK` operations admitted by the same scheduling event, determine relative creation order across categories and executing actors by ascending logical deadline, then IS-DEC-033 category precedence (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), then stable candidate executor rank under IS-DEC-014 (the Pal itself, not its owner), then the applicable pinned producer-specific order. Apply IS-DEC-040 ascending original equipped slot for the same actor and deadline; residual ties such as multiple class grants require their own uniquely established rule. Establish complete admitted membership, original occurrences and unique relative order before any new `OperationId` or `OperationOrdinal` assignment under IS-DEC-035, preserving IS-DEC-024 atomic capacity checks. Preserve established order of distinct scheduling events and all original assignments. No fallback by memory order, container traversal, newly assigned identifiers or ordinals, future results or random draw. Restore original occurrences, order evidence, assignments and established outcomes without recreation or new allocation consumption. Only the four standard categories are covered; preserve special contracts and leave interleaving with other work using the shared allocation sequences and residual ambiguity subject to specific arbitration before ambiguous allocation. Keep the existing seven-component Scheduler execution key, IS-DEC-027/028 causal admission and FIFO, and SCHED-006 with IS-DEC-031/032/033 continuation. No new key, counter, phase, eligibility, timing or physical binding. This applies during preparation when the scope matches. At strict GENESIS, preserve original initial assignments and pending work with no completed selection. See [matrix §8.14](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#814-standard-activation-creation-order).

#### 7.2.34 Mixed operation creation order

[IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. For new independent operations of the seven reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments and pinned special contracts. Establish complete membership and all required precedence constraints before allocation, including original producer order and the IS-DEC-041 activation subsequence; require a unique pinned order within each kind where needed. Among occurrences whose required predecessors are already placed, choose the earliest logical deadline, then earliest applicable phase and subphase, repeating on the remaining occurrences. For equal deadlines and phase contexts where existing constraints leave a choice, use `COOLDOWN_READY_CHECK` before `RESOURCE_REGEN_TICK` in 1A and `ACTION_IMPACT` before `EFFECT_TICK` in 3. These conventions affect creation only; other unresolved collisions require specific arbitration. When one event emits both independent and immediate causal work with no pre-existing mixed precedence, assign shared `OperationId` values to independent work in the established order, then immediate causal work in approved admission order within the original atomic boundary. Preserve any mandated mixed order and require its unique pinned completion if partial. Do not compare causal operations using the independent execution key. Only independent operations consume `OperationOrdinal`; immediate causal admissions consume their chain-local `CausalAdmissionOrdinal` under IS-DEC-027/028, as well as `OperationId`. The four-sequence numeric and capacity rules of IS-DEC-023/024 do not prescribe an `OperationId` encoding or range. Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by memory order, traversal, newly assigned identifiers, future outcomes or RNG. Preserve existing failure contracts. Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation without renumbering, recreation or repeated consumption. Preserve the existing seven-component execution key, causal FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field. At strict GENESIS preserve original initial assignments and pending independent operations, with the causal queue empty. See [matrix §8.15](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#815-mixed-operation-creation-order).

#### 7.2.35 Within-kind operation creation order

[IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. For actual new independent occurrences of the six reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve mandatory producer constraints, special mechanics, IS-DEC-041/042, original assignments and distinct event history. Verify complete original membership, producer occurrence, applicable scope, channel or slot and individual emission using the relevant evidence for each kind. A reference, a verified retry and a derived check add no new body. Do not split atomic work. Apply IS-DEC-042 to eligible occurrences. For residual same-kind ties require an explicit pinned relative emission order or a unique order reproducible from a pinned business rule and original facts. The rule must cover all competing producers. A local output position has meaning within its declared scope only. A unique choice needs no additional rank. Actor and root roles, identifier spelling, generation numbers, local counters, physical traversal, memory order, future outcomes, new allocations and random draws confer no implicit creation priority. Use a source position only when its ordering semantics are established by the applicable producer policy. Prove complete order before allocation. Missing, conflicting, cyclic or insufficient precedence prevents ambiguous allocation and requires specific resolution. Preserve applicable capacity checks, atomicity and recovery fallback. Verify original membership, order, assignments, outcomes and continuation without reallocation or sorting surviving work anew. Keep the existing seven-component execution key, causal admission and FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, phase, eligibility, timing, configuration priority list or global ratification. Concrete producer orders that cannot be derived remain open for separate arbitration. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.16](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#816-within-kind-operation-creation-order).

#### 7.2.36 Effect expiration creation order

[IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. For actual new independent `EFFECT_EXPIRATION` occurrences from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline phase-0 ties. Identify each logical expiry once by its original responsible occurrence, scheduling scope and deadline. Verify effect-owned versus independently expiring shield ownership under IS-DEC-017, establish complete original membership and bind the recipient before allocation. An effect-owned deadline uses `EffectGeneration`; an independent shield deadline uses its shield instance and `Generation`. Do not duplicate shared deadlines or collapse distinct owners by timestamp. Among remaining eligible tied expirations, use ascending stable recipient `ActorSortKey`. For one recipient, use the logical order of original source emissions establishing deadlines in that event under the pinned policy covering all competing effects and independent shields. For replacements use the emission scheduling the replacement. For multiple deadlines from one emission require its declared relative output order where needed. A local position alone cannot compare unrelated producers. No blanket effect-first or shield-first priority. Require complete order before any new `OperationId` or `OperationOrdinal` assignment. Missing required ranks or ambiguous, conflicting or cyclic evidence require specific resolution before allocation. Never infer creation priority from absorption order, application age, ID spelling, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Restore original assignments, order evidence, generations, outcomes and verified continuation without reranking survivors, recreation or new allocations on verified retry. Proven supersession prevents execution while missing generation evidence invalidates the verification path under IS-DEC-017. Preserve existing fallback, phase-0 execution, causal FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, duration, eligibility, absorption or lifecycle policy. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.17](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#817-effect-expiration-creation-order).

#### 7.2.37 Cooldown readiness creation order

[IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. Cover actual new independent `COOLDOWN_READY_CHECK` operations from one scheduling event, including preparation where applicable. Preserve distinct event history, original assignments, special contracts and mandatory precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group and bind each scheduled occurrence to the holder and exact timer scope under IS-DEC-014/016/017. Count shared references once per actual operation. Retain independently scheduled charges and channels. Derived checks, references and verified retries produce no new allocation. This decision does not require independent scheduling for every timer. Among remaining eligible tied checks use ascending stable holder `ActorSortKey`. This explicit creation rule preserves all mandatory precedence and the execution key. For a holder whose entire same-event, same-deadline 1A cooldown cohort consists of standard individual equipped timers mapped one-to-one to distinct original equipment slots, use ascending original slot among eligible tied checks. Verify the cohort before allocation. Do not reclassify a mixed cohort as standard when some members leave the queue. This is a separate approved 1A rule. For shared groups, class timers, independent charges or channels, mixed cohorts and other cases, require a unique pinned logical order of the emissions establishing the deadlines across all competing sources for that holder. For replacement use the replacement emission. Use declared relative output order when one emission schedules several checks. Local indices alone cannot compare unrelated sources. No priority by lowest member slot or activation category. Prove complete membership and order before any new `OperationId` or `OperationOrdinal` assignment. Missing ranks, ambiguous, conflicting or cyclic precedence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Preserve original evidence, assignments, generations, readiness outcomes and continuation without reranking survivors, replaying reductions or consuming new allocations on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and existing phase and transaction boundaries. No new cooldown duration, charge policy, reduction semantics, eligibility, counter or physical field. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.18](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#818-cooldown-readiness-creation-order).

#### 7.2.38 Resource regeneration creation order

[IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. Cover actual new independent `RESOURCE_REGEN_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group. Bind each due occurrence to its holder, pool definition, exact slot where applicable, scheduling channel, producer, deadline and applicable generation. Count multiple references to one scheduled operation once. Keep independent emissions distinct even for one balance. Preserve atomic grouped work. Derived checks and verified retries consume no new allocation. Among remaining eligible tied ticks use ascending stable holder `ActorSortKey`. Reconsider eligibility after each logical selection. This explicit creation rule preserves mandatory predecessors and the execution key. Require a unique relative order for remaining competitors from the pinned policy governing the emissions that established the deadlines. Use the replacement emission for a replacement. A declared output position applies within its own scope. Require common evidence across competing pools, slots and channels. A unique choice needs no extra rank. No implicit priority follows from equipment position, slot spelling or resource category. Preserve original scheduling evidence independently of later gain. Apply suppression at the applicable evaluation boundary under the pinned contract. Preserve phase 0 expiry, existing balances and no catch-up under Sacred Hunter. Do not infer cancellation, suspension, a replacement, a new generation or a completed step from zero gain alone. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required ranks, ambiguous, conflicting or cyclic evidence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future gain or RNG. Preserve capacity checks and atomicity. Restore original evidence, assignments, applicable generations, committed outcomes, balances and exact continuation without reranking survivors, replaying credits or allocating again on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and transaction boundaries. No new cadence, pool topology, credit formula, suppression scheduling policy, counter or physical field. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.19](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#819-resource-regeneration-creation-order).

#### 7.2.39 Action impact creation order

[IS-DEC-047](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-047_ACTION_IMPACT_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. Cover actual new independent `ACTION_IMPACT` occurrences from one scheduling event, including preparation where applicable. Preserve distinct event history, existing assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual same-deadline, same-phase and same-subphase impact ties. Establish the complete original group. Bind each independent impact to its original action, actual root, executor, occurrence, deadline and applicable emission, channel or projectile evidence. Respect existing identity allocation boundaries. Count references to the same body once. Keep independent projectiles distinct. Preserve atomic target batches and components. References, verified retries and immediate causal reactions add no independent impact allocation. Among remaining eligible tied impacts compare `ActionPriority`, `RootActionSequence`, then executor `ActorSortKey` in the same direction as the pinned execution comparator. This explicitly adopts these existing ranks for creation within scope. Require verifiable original ranks independent of the allocations being decided. Reconsider eligibility after each logical selection and preserve mandatory predecessors. For remaining ties require the unique order of original emissions under the pinned producer policy. Use declared relative projectile or output order within its defined scope. A mandatory sequence constrains eligibility from the outset. A tie-break applies only among eligible competitors. Across actions or channels sharing all ranks require common evidence. A unique choice needs no additional rank. Never infer precedence from a local index across unrelated producers. Preserve target selection and internal order under the applicable contract. Keep atomic AoE intact, close immediate reactions in causal FIFO before the next independent impact, then recheck eligibility, cancellation and terminal state. Preserve phase closure, snapshots and existing RNG decision identities. No new targeting, retargeting or proc rule. Verify complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, conflicting, ambiguous, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, commitment ordinal, physical traversal, future target, hit, damage, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, committed outcomes, action progress, causal chain and exact independent continuation without reranking survivors, replaying consequences or allocating again on verified retry. Preserve the seven-component execution key, fallback, SCHED-006 through SCHED-016 and transaction boundaries. No new counter, physical field, impact timing or general producer priority. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.20](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#820-action-impact-creation-order).

#### 7.2.40 Periodic effect tick creation order

[IS-DEC-048](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-048_EFFECT_TICK_CREATION_ORDER_APPROVED.md) is approved on 26 December 2026. Cover actual new independent `EFFECT_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual same-deadline, same-phase and same-subphase tick ties. Establish the complete original group. Bind each due occurrence to the combat, effect instance, tick channel, source actor, applicable root or proven autonomy, deadline, generation and original emission. Keep independent instances and channels distinct. Count references to one scheduled body once. Preserve atomic batches. Existing schedules, verified retries and immediate causal work add no independent tick allocation. Compare `ActionPriority`, `RootActionSequence`, then source `ActorSortKey` in the direction of the pinned execution comparator. Explicitly adopt IS-DEC-013 for creation within this scope. Once prior ranks tie, a present root precedes a legitimately absent root. Two proven absences continue to the source rank. Require a defined priority even for autonomous work. Missing required evidence never establishes autonomy. Validate all required ranks independently of the allocations being decided and reconsider eligibility after each logical selection. Require a unique pinned order covering the original emissions that established competing deadlines across instances and channels. Use the replacement emission for a replacement. A mandatory sequence limits eligibility from the outset. A declared tie-break applies only among eligible competitors within its scope. A unique choice needs no additional rank. No implicit priority by recipient, healing versus damage, age, channel label or local committed tick count. Preserve tick phase on refresh by default. Apply restart or coupled invalidation only under the explicit pinned policy. Retain unaffected work and original assignments. Treat only actual newly scheduled replacements as new occurrences. At resolution verify generation, half-open lifetime, persistence, cancellation and remaining eligibility. Preserve atomic target batches and finish admitted immediate reactions in causal FIFO before rechecking the next independent operation. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, ambiguous, conflicting, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcome, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, phase anchor or lossless equivalent, applicable generations, last committed channel ordinal or absence, next due work or justified absence, outcomes, causal chain and exact independent continuation. Never rerank survivors, replay credits or damage, advance a committed tick twice or allocate again on verified retry. Preserve the seven-component key, fallback, SCHED-006 through SCHED-016 and transaction boundaries. No new cadence, restart, persistence, targeting, stacking, counter or physical field policy. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.21](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#821-periodic-effect-tick-creation-order).

#### 7.2.41 Combat lifecycle check creation order

**Approved — [IS-DEC-049](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-049_COMBAT_LIFECYCLE_CHECK_CREATION_ORDER_APPROVED.md).** Cover actual new independent `COMBAT_LIFECYCLE_CHECK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline, equal-phase and equal-subphase lifecycle ties. Establish the complete original group. Bind each check to its combat, original producer, policy version, purpose, occurrence, deadline, individual subject and applicable incarnation or explicit global scope, and supported root role. Keep distinct checks separate. Count references to the same body once. Preserve atomic batches. Derived predicates, internal transitions, causal admission, finalization steps and verified retries create no implicit independent check. Compare `ActionPriority`, `RootActionSequence`, then subject `ActorSortKey` in the pinned execution direction. Explicitly adopt IS-DEC-013 for creation within scope. Compare present ranks before legitimately absent ranks only after earlier ties. Two legitimate absences continue to the next dimension. Autonomous system checks have no root. Global checks have no subject. Require a defined priority and validate all roles before allocation. Missing evidence never proves global scope or autonomy. Unmapped variants require separate resolution. Reconsider eligibility after each logical selection. For remaining ties, including multiple checks for one subject or multiple global checks, require a unique pinned order of original emissions covering all competing producers. Mandatory sequences constrain eligibility from the outset. Local output order applies only within its declared scope. A unique choice needs no extra rank. No blanket individual-first or global-first priority applies across different priorities or mandatory constraints. Preserve death prevention, causal FIFO and closure, once-only transitions, pending death finalization and the instance policy before terminal confirmation. A dependent survival evaluation must observe all required death transitions. Verify actual execution eligibility and the unchanged Scheduler key satisfy dependencies. If they cannot, require explicit resolution before allocation. Never infer a winner from creation order. Preserve the terminal stop on unstarted independent offense, CLF-006 sequence, cancellation, effect persistence and mode boundaries. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, ambiguous, conflicting, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, collection traversal, actor side, future death, result, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, outcomes, transition history, causal chain and exact independent or finalization continuation at the applicable durable boundary. Preserve committed snapshots and results. Never rerank survivors, replay death events, reopen combat or allocate again on verified retry. Preserve fallback, phase progress, seven-component execution key and transaction boundaries. No new operation cardinality, phase, death policy, winner rule, counter or physical field. At strict GENESIS preserve original initial assignments and pending independent work with the causal queue empty. See [matrix §8.22](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#822-combat-lifecycle-check-creation-order).

#### 7.2.42 Multiple class-grant creation order

**Approved on 28 December 2026 — [IS-DEC-050](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-050_CLASS_GRANT_CREATION_ORDER_APPROVED.md).**

1. **A — Scope and original membership.** Apply only to actual new standard automatic independent CLASS_SKILL checks of one scheduling event, for the same executor, deadline and applicable 1B context, when IS-DEC-041/042 and mandatory producer precedence leave a residual choice. Establish the complete original admitted cohort and bind each distinct effective grant to its original source occurrence, definition and versioned profile. Preserve prior assignments, distinct event history and IS-DEC-039 cardinality. A repeated reference is one check. No implicit grant arises from an ancestor, replaced version, awakening, passive, multiple impacts, target count or Pal-owned skill. Preserve an explicitly grouped or exclusive mechanic.
2. **B — Relative priority.** Require the pinned effective producer policy to declare a unique strict relative creation priority for competing grant occurrences across all their sources. A policy may derive it from a validated ordered grant sequence or an explicit rank with lower values first, provided the ordering semantics and scope are declared and all competing positions are unique. Preserve earlier IS-DEC-041 comparisons and mandatory predecessors. Reconsider eligible choices after each logical placement. A unique choice needs no additional rank; local list positions cannot compare distinct sources unless a common normative ordering is established. Select no concrete grant ranking, new priority value or persistent field.
3. **C — Evidence and failure.** Verify the complete cohort and all applicable order evidence from frozen facts before new OperationId or OperationOrdinal assignment. Missing, ambiguous, conflicting, cyclic or circular evidence requires resolution before allocation. No default priority for base, ascension or fusion origin, grant identifier spelling, level, physical order, current availability of survivors, future result, RNG or newly assigned value. Preserve IS-DEC-024 capacity checks, shared allocation under IS-DEC-042 and original atomic boundaries.
4. **D — Execution.** Preserve the seven-component Scheduler key, the actual pinned ActionPriority and IS-DEC-033/034 processing and selection contracts. Creation priority applies to residual creation order only. It can affect execution through existing ordinals when preceding execution ranks tie. Any required execution precedence must be satisfied by the actual key and eligibility dependencies; resolve incompatibility before allocation. No new selection entitlement or override of SCHED-006. Each check selects zero or one request, and the original selected requests in 1C are revalidated in verified order. A rejection is resolved according to existing rules without reselection.
5. **E — Recovery.** Recover the complete original cohort, grant bindings, pinned relative order, assignments, established outcomes and selected requests at the durable boundary. Preserve applicable generation checks, phase progress, commitment evidence and continuation under IS-DEC-031/032/034/035. A verified retry returns the prior outcome and consumes no new identity, ordinal, request or commitment. Never rerank survivors or reopen 1B. Apply existing fallback if proof is incomplete.
6. **F — Limits.** No new class grant or concrete class priority, forced singleton or multi-grant policy, prerequisite, timing, slot, phase, counter, physical schema, gameplay mechanic or mode change. Keep future ascension/fusion eligibility and special producer paths, including PAL_SKILL, under separate review. Preserve all earlier owner decisions. IS-AUD-019 remains open and IS-AUD-020 partially resolved pending concrete producer evidence.

At strict GENESIS preserve original initial assignments and pending independent work with an empty causal queue. See [matrix §8.23](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#823-multiple-class-grant-creation-order).

### 7.3 Lifecycle status at GENESIS

The proposal recommends that the GENESIS checkpoint capture CombatLifecycleStatus = PREPARING, because it is durable before the first-combat admission boundary and before execution begins.

The successful first-combat admission boundary should then atomically establish the combat's RUNNING status together with the Family Brawl daily transition READY → IN_PROGRESS. The GENESIS checkpoint remains immutable and continues to describe the pre-execution preparation boundary.

This status mapping is a proposal requiring owner approval. It does not resolve the general CLF-016 disposition for invalid input before RUNNING.

## 8. Family Brawl payload mapping

### 8.1 Proposed payload body

~~~text
FamilyBrawlCombatInitializationPayload
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── ParticipantRosterSnapshotRef: ImmutableTypedPayloadReference
└── ActiveDuelParticipants: OrderedCollection<FamilyBrawlParticipantCombatBinding>
~~~

Each binding retains the proposed MOD-FB-005 fields:

~~~text
FamilyBrawlParticipantCombatBinding
├── ParticipantId: OpaqueId
├── FamilyQueueId: OpaqueId
├── ActorId: OpaqueId
├── TeamId: OpaqueId
├── ParticipantStateRevision: PositiveInteger
├── ConsecutiveWins: NonNegativeInteger
└── DerivedTier: NONE | TIER_1 | TIER_2 | TIER_3 | TIER_4
~~~

### 8.2 Roster snapshot reference

The proposed ImmutableTypedPayloadReference is a generic immutable reference for typed configuration and mode snapshots. It is distinct from ImmutableInputReference:

~~~text
ImmutableTypedPayloadReference
├── PayloadId: OpaqueId
├── PayloadType: OpaqueId
├── PayloadSchemaVersion: VersionId
├── CanonicalizationVersion: VersionId
├── PayloadHash: HashDigest
└── PayloadReference: PayloadReference
~~~

The roster snapshot reference must not contain a CommandStreamId. It must resolve the exact immutable roster and lane/queue membership pinned by the daily confrontation. Its content hash, schema version and canonicalization version are verified before admission. The same reference type may identify the immutable configuration artifact; the semantic ConfigurationVersion remains separate from the payload's data-schema version.

The logical `ImmutableTypedPayloadReference` field set is approved for `ConfigurationSnapshotRef` by IS-DEC-002. Its reuse for the Family Brawl roster reference remains subject to MOD-FB-005 approval; this decision does not approve MOD-FB-005. A non-InputSet snapshot reference remains semantically distinct from `ImmutableInputReference`.

### 8.3 Immutable dependency manifest — owner-approved logical contract

Each immutable typed root artifact that has external dependencies carries an embedded manifest of its required direct dependencies:

~~~text
ImmutableDependencyManifest
└── DirectDependencies: OrderedCollection<ImmutableArtifactDependency>
    └── ImmutableArtifactDependency
        ├── DependencyKey: OpaqueId
        ├── PayloadId: OpaqueId
        ├── PayloadType: OpaqueId
        ├── PayloadSchemaVersion: VersionId
        ├── CanonicalizationVersion: VersionId
        └── PayloadHash: HashDigest
~~~

Approved constraints:

1. Every entry identifies one required direct dependency. `DependencyKey` is a stable identifier of the dependency role/slot, is unique within the containing artifact, and is assigned deterministically by the containing artifact schema.
2. Entries are ordered canonically by the canonical byte representation of `DependencyKey`; dictionary, filesystem, database or Unity iteration order is never authoritative. An artifact with no external dependencies carries an explicit empty collection.
3. The manifest contains logical artifact identity and integrity metadata, not physical storage locators. A resolver locates content by the exact logical identity and must verify the declared type, schema, canonicalization and hash before use.
4. The manifest is part of the containing artifact's canonical payload and is covered by that artifact's `PayloadHash`. Its structural schema is covered by the containing artifact's `PayloadSchemaVersion`; no separate manifest version is introduced in this proposal.
5. Each dependency artifact carries its own manifest when it has further dependencies. The transitive closure is verified recursively: the root hash binds direct dependency hashes, and each dependency hash binds its own direct dependency hashes.
6. The dependency graph is acyclic. A missing, unresolved, mutable, unversioned, unsupported, cyclic or hash-mismatched required dependency fails closed.
7. Every dependency required for deterministic execution must be present in the recursively verified closure. Runtime resolution through `latest`, current publication, mutable aliases or other unpinned lookups is forbidden.
8. A shared immutable dependency may be referenced by multiple roots. Every occurrence must resolve to the same exact logical identity and hash; conflicting content under one identity is an integrity failure.
9. `ConfigurationSnapshotRef` and `ModePolicyArtifactRef` are independent roots with independent manifests. Their combined execution dependency closure is the union of both recursive closures and any other separately pinned execution roots. The ModePolicy root is not silently nested inside the configuration root.

The physical resolver, storage representation and encoding are deliberately unspecified. **Owner-approved scope — IS-DEC-007:** the logical manifest schema, direct-dependency semantics, canonical ordering, recursive acyclic closure, shared-identity consistency and fail-closed verification rules are approved without reservation. This does not select a physical format or cryptographic algorithm.

### 8.4 Cross-validation against generic initial state

1. Exactly two participant bindings are present for the approved 1v1 model.
2. The bindings have distinct ParticipantId, ActorId and FamilyQueueId values.
3. Both bindings share the same DailyConfrontationId and LaneSequenceId.
4. The two queue IDs resolve to the two opposing queues in the referenced roster snapshot.
5. Each ActorId resolves to exactly one primary player actor in the generic initial actor registry.
6. Each binding's TeamId exactly matches that actor's generic team assignment; the two actors belong to opposing teams.
7. The participant-state revision and consecutive-win count are captured from the authoritative daily state; recovery never refreshes them.
8. DerivedTier is validated from ConsecutiveWins using the resolved immutable ModePolicyArtifactRef whose ModePolicyId / ModePolicyVersion match VersionEnvelope and the daily scope.
9. The actual starting HP and all generic resources are carried only by the generic initial state. This proposal does not resolve the provenance of HP carried from a previous duel.
10. Pal actors and their schedules remain generic combat actors/states. A Pal is not a Family Brawl participant binding; its owner reference resolves to the mapped primary actor.

### 8.5 Artifact retention — owner-approved logical guarantee

Under IS-DEC-008, every immutable root artifact and every artifact in its recursively verified dependency closure MUST remain durably retrievable and verifiable for at least as long as any retained durable record that references or depends on it remains within its recovery, replay, result-verification or audit-retention period.

Normative rules:

1. An artifact MUST NOT be deleted or garbage-collected while it is reachable, directly or transitively, from any retained root or record that requires it.
2. Expiration of one parent does not permit deletion while another retained root or record still reaches the artifact.
3. Garbage collection is permitted only after the retention policy establishes that no retained root or record references the artifact directly or transitively.
4. The guarantee applies to InputSet, authoritative daily/event scopes, checkpoints, terminal snapshots, finalization candidates, results and any other retained durable record that depends on the artifact.
5. ModePolicy artifacts and their complete dependency closures remain available for the lifetime of the authoritative scope and all retained records/results requiring that policy.
6. A missing artifact fails closed; no newer policy/configuration or mutable current-state reconstruction may be substituted.

This decision approves the logical no-dangling-reference invariant only. Numeric retention durations, archive tiers, replication, backup frequency, RPO/RTO, availability SLAs and the physical garbage-collection implementation remain operational non-decisions.

**Owner-approved scope — IS-DEC-008:** the logical retention and reachability guarantee above is approved without reservation. This does not approve the complete InputSet schema or MOD-FB-005.

## 9. Invariants and approval status

| ID | Invariant (approval scope in §§9.1–9.3 and §13) |
|---|---|
| IS-INV-001 | Exactly one immutable InputSet is authoritative for one CombatId. |
| IS-INV-002 | Repeating the same InputSet identity and canonical content is idempotent; conflicting content under the same identity is an integrity error. |
| IS-INV-003 | The InputSet contains every initial deterministic input required by SCHED-018 and CLF-016-R05. |
| IS-INV-004 | All execution-relevant initial state is captured or referenced immutably; recovery performs no live-state reconstruction. |
| IS-INV-005 | InputSet schema, nested payload schema, mode policy, ruleset, engine, configuration, event-ordering, RNG and canonicalization versions are distinct. |
| IS-INV-006 | The InputSet schema version in the checkpoint reference exactly matches the referenced InputSet. |
| IS-INV-007 | The InputSet hash covers all immutable initial content and the command-stream identity, but not subsequently appended command contents. |
| IS-INV-008 | Every appended command is independently immutable, identified, ordered and hash-verifiable. |
| IS-INV-009 | The command-stream identity in the InputSet exactly matches the identity in DeterministicInputReference. |
| IS-INV-010 | Mode-initialization payload presence is determined by the pinned mode policy; its type and schema are strictly validated. |
| IS-INV-011 | Unknown or incompatible required input types/versions fail closed; no silent fallback or default changes gameplay. |
| IS-INV-012 | The GENESIS checkpoint is a deterministic projection of the exact InputSet and command-stream boundary. |
| IS-INV-013 | The GENESIS checkpoint and InputSet semantic version fields are consistent; their record-schema versions remain independent. |
| IS-INV-014 | The InputSet and usable GENESIS checkpoint are durable and verified before first-combat admission and execution. |
| IS-INV-015 | Mode-specific actor bindings resolve exactly to generic initial actor identities and teams; neither identity domain replaces the other. |
| IS-INV-016 | A failed pre-admission validation does not start execution or mutate mode state; its lifecycle disposition is separately defined and approved. |
| IS-INV-017 | CommandStreamSchemaVersion and CommandCanonicalizationVersion are pinned by the InputSet and match the immutable stream header; each command payload is explicitly typed and versioned. |
| IS-INV-018 | ModePolicyArtifactRef resolves to one immutable artifact whose ModePolicyId / ModePolicyVersion exactly match VersionEnvelope and the authoritative daily/event scope. |
| IS-INV-019 | Configuration and ModePolicy roots bind their required direct dependencies in canonical manifests; recursive closure is complete, acyclic and fully verified before admission/recovery. |
| IS-INV-020 | No required immutable artifact or transitive dependency is deleted while any retained durable root/record references it; no dangling reference is permitted. |
| IS-INV-021 | `InitialScheduledOperations` is the sole authoritative body collection; `PendingOperations` and `InitialCausalQueue` are ordered, disjoint reference projections whose references resolve exactly once to those bodies. |



### 9.1 Owner approval status for IS-INV-018 to IS-INV-020

- **IS-INV-018 — approved by IS-DEC-006:** the captured ModePolicyArtifactRef resolves to one immutable artifact whose ModePolicyId / ModePolicyVersion exactly match VersionEnvelope and the authoritative daily/event scope.
- **IS-INV-019 — approved by IS-DEC-007:** configuration and ModePolicy roots bind required direct dependencies in canonical manifests; recursive closure is complete, acyclic and fully verified before admission/recovery.
- **IS-INV-020 — approved by IS-DEC-008:** no required immutable artifact or transitive dependency is deleted while any retained durable root/record references it; no dangling reference is permitted.

These approvals apply only to the stated invariants and decision scopes. See §9.2 for IS-DEC-009.

### 9.2 Owner approval status for IS-INV-004 and IS-INV-021

- **IS-INV-004 — approved by IS-DEC-009 within scope:** all execution-relevant initial runtime state is captured or resolved through immutable, verifiable references; recovery does not reconstruct it from mutable live state. Exact field-level adapters remain under review.
- **IS-INV-021 — approved by IS-DEC-009:** `InitialScheduledOperations` is authoritative for operation bodies; Scheduler queues contain only ordered, disjoint references that resolve exactly once to those bodies.

The exact adapters and remaining invariants require separate review.

### 9.3 Scope of IS-DEC-010

Section 7.2.2 is approved for the three phase states and the initial Scheduler projection only. This settles that portion of IS-AUD-020. It leaves the full projection in IS-INV-012 under review and grants no blanket approval of the remaining invariants or scenarios.

### 9.4 Scope of IS-DEC-011

Section 7.2.3 settles only the single-source principle. See §9.6 for comparison. IS-INV-021 retains its existing scope under IS-DEC-009. The complete IS-INV-012 projection is still under review.

### 9.5 Scope of IS-DEC-012

IS-DEC-012 covers only the five logical sources in §7.2.4.

### 9.6 Scope of IS-DEC-013

IS-DEC-013 covers only the comparison in §7.2.5.

### 9.7 Scope of IS-DEC-014

IS-DEC-014 covers the seven role mappings in §7.2.6.

### 9.8 Scope of IS-DEC-015

IS-DEC-015 covers the clock binding in §7.2.7.

### 9.9 Scope of IS-DEC-016

IS-DEC-016 covers the logical references and resolution rules in §7.2.8.

### 9.10 Scope of IS-DEC-017

IS-DEC-017 covers active generation sources and validation in §7.2.9.

### 9.11 Scope of IS-DEC-018

IS-DEC-018 covers the common counter key, preservation and restoration in §7.2.10.

### 9.12 Scope of IS-DEC-019

IS-DEC-019 covers the first eight sequences and common allocation rules in §7.2.11.

### 9.13 Scope of IS-DEC-020

IS-DEC-020 covers six identities and two local scopes.

### 9.14 Scope of IS-DEC-021

IS-DEC-021 covers the last committed domain event or logical absence only.

### 9.15 Scope of IS-DEC-022

IS-DEC-022 covers action commitment order and attribution only.

### 9.16 Scope of IS-DEC-023

Section 7.2.15 covers the four initial values, increments and allocation rules only.

### 9.17 Scope of IS-DEC-024

Section 7.2.16 covers capacity, exhaustion and atomic checks only. IS-DEC-025 subsequently settles the scoped lifecycle response. The history adapter, evidence field bindings and physical representation remain open.

### 9.18 Scope of IS-DEC-025

Section 7.2.17 approves the scoped lifecycle and recovery disposition. IS-DEC-026 subsequently approves the scoped codes and logical evidence. Evidence field bindings, optional work, pre-admission and physical adapters remain open.

### 9.19 Scope of IS-DEC-026

Section 7.2.18 approves four specific classifications, the failed continuation case and mandatory verifiable evidence only.

### 9.20 Scope of IS-DEC-027

Section 7.2.19 covers one-to-one identity, chain-local ranks, FIFO and recovery. Capacity, physical binding and concrete phase step mappings remain open.

### 9.21 Scope of IS-DEC-028

Section 7.2.20 covers the comparator and validation within one event. Concrete producer priorities and field mappings remain open.

### 9.22 Scope of IS-DEC-029

Section 7.2.21 covers logical order evidence and verification of the entire original admission group. Physical representation and retention duration remain open.

### 9.23 Scope of IS-DEC-030

Section 7.2.22 approves the phase-local count only. Section 7.2.23 subsequently settles logical phase 1 continuation. Physical subphase encoding, terminal finalization and other producer bindings remain open.

### 9.24 Scope of IS-DEC-031

Section 7.2.23 approves phase 1 work-unit mappings and exact continuation. Physical encoding, priority values, actor limit, RNG policy and the introduction of new transaction boundaries remain outside that decision.

### 9.25 Scope of IS-DEC-032

Section 7.2.24 approves the recovery evidence for SCHED-006 only. No change to the original limit or any priority, encoding or retention rule.

### 9.26 Scope of IS-DEC-033

Section 7.2.25 approves the four-category relative order in 1B and the preservation of selected request order in 1C. Producer and physical bindings remain open.

### 9.27 Scope of IS-DEC-034

Section 7.2.26 approves only the four provisions recorded in [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md). Concrete producer and physical bindings remain open.

### 9.28 Scope of IS-DEC-035

Section 7.2.27 approves the three provisions recorded in [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md). Specific emission policies and physical bindings remain open.

## 10. Proposed acceptance scenarios

| ID | Scenario | Expected result |
|---|---|---|
| IS-T-001 | Valid complete InputSet for a mode without a mode payload | Accepted only if that pinned mode policy explicitly permits no payload. |
| IS-T-002 | Mode policy requires a payload, but it is absent | Preparation rejected; no combat admission or execution. |
| IS-T-003 | Mode policy forbids a payload, but one is present | Preparation rejected. |
| IS-T-004 | Unknown PayloadType or unsupported PayloadSchemaVersion | Fail closed; no fallback to current schema. |
| IS-T-005 | Unsupported InputSetSchemaVersion | InputSet cannot be used for recovery. |
| IS-T-006 | InputSet version envelope differs from the pinned mode policy | Preparation rejected. |
| IS-T-007 | Configuration artifact cannot be resolved or its hash differs | Preparation rejected; no mutable replacement. |
| IS-T-008 | One initial actor/resource/effect/operation field changes after hashing | InputSet hash verification fails. |
| IS-T-009 | CommandStreamId differs between InputSet and checkpoint reference | Integrity failure. |
| IS-T-010 | New command is appended after InputSet creation | InputSetHash remains unchanged; command has its own ordinal/hash. |
| IS-T-011 | Command accepted but not applied at interruption | Recovery finds the command in the append-only stream and uses the exact cursor/prefix. |
| IS-T-012 | GENESIS checkpoint initial state differs from InputSet | Checkpoint is not usable. |
| IS-T-013 | Same CombatId/InputSetId retried with identical canonical content | Existing immutable input identity is reused idempotently. |
| IS-T-014 | Same CombatId/InputSetId supplied with different canonical content | Integrity conflict; no replacement or replay with changed inputs. |
| IS-T-015 | Family Brawl roster reference uses an InputSet reference type | Schema validation rejects the semantically incorrect reference type. |
| IS-T-016 | Family Brawl binding ActorId or TeamId differs from generic actor registry | Preparation rejected. |
| IS-T-017 | Family Brawl DerivedTier disagrees with captured counter and pinned policy | Preparation rejected. |
| IS-T-018 | Failure occurs before first-combat admission boundary | No execution, streak mutation, queue mutation or gameplay result; lifecycle disposition follows the separately approved preparation-failure rule. |
| IS-T-019 | Command-stream header, command-payload schema or command canonicalization version is unsupported or mismatched | Full replay is rejected; no implicit command-schema fallback or reinterpretation is allowed. |
| IS-T-020 | ModePolicyArtifactRef content declares a different ModePolicyId or ModePolicyVersion from VersionEnvelope or the daily scope | Preparation rejected as a version/identity mismatch. |
| IS-T-021 | The same ModePolicyId / ModePolicyVersion resolves to a different artifact identity or hash | Integrity conflict; the mapping is not overwritten and no combat is admitted. |
| IS-T-022 | ModePolicy artifact is missing, unavailable, unsupported or hash-mismatched | Preparation/recovery fails closed; no current-policy fallback. |
| IS-T-023 | A configuration or ModePolicy dependency is missing, unversioned, cyclic, unsupported or hash-mismatched | Closure verification fails; no admission or replay. |
| IS-T-024 | A dependency manifest is presented in a different insertion order but has the same DependencyKey/value set | Canonical representation is identical after ordering by DependencyKey. |
| IS-T-025 | Garbage collection is requested while a retained InputSet, daily scope or other retained root still reaches an artifact | Deletion is blocked; no dangling reference is created. |

These scenarios remain proposed acceptance criteria. IS-DEC-006 through IS-DEC-008 approve logical contracts and invariants only; they do not ratify these scenarios as tests. No tests have been executed.

## 11. Open decisions and boundaries

The following items remain for explicit owner review:

1. The exact generic initial-state substructure and whether any existing D.13.1–D.13.6 schema needs an explicit adapter rather than direct reuse.
2. Whether the common typed-payload envelope uses `PayloadBody` everywhere; current TSS schema uses `Payload`.
3. Whether a mode payload is optional-single with policy-declared presence, as proposed.
4. The GENESIS status mapping to PREPARING, followed by RUNNING at successful admission.
5. The lifecycle/recording behavior for invalid inputs before RUNNING.
6. The complete canonicalization specification and global integrity contract; the logical hash boundaries approved in IS-DEC-002 do not select a cryptographic algorithm.
7. The exact initial command cursor rule if a command can be accepted before GENESIS.
8. IS-DEC-036 is approved for standard equipped-skill check cardinality. IS-DEC-040 resolves the scoped same-event equipped-slot creation order. IS-DEC-041 settles same-event relative creation order for the four standard categories across executors. IS-DEC-042 settles scoped mixed creation order and shared identity interleaving. IS-DEC-043 establishes the scoped evidence requirements for within-kind creation order. IS-DEC-044 establishes scoped same-event effect expiration creation order by recipient rank and pinned source emissions. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. IS-DEC-047 establishes scoped same-event independent impact creation order by action priority, actual root sequence and executor rank, then pinned emission order for residual ties. IS-DEC-048 establishes scoped same-event periodic tick creation order by action priority, actual root with proven absence handling and source actor rank, then pinned emission order for residual ties. IS-DEC-049 establishes scoped same-event lifecycle check creation order by action priority, applicable root and subject ranks with proven absence handling, then pinned emission order, preserving actual execution dependencies. IS-DEC-050 establishes a scoped pinned relative creation priority for residual same-event same-executor standard class-grant ties, preserving original membership, execution dependencies and exact recovery. Concrete unresolved emissions, other producer orders, unresolved or special-case interleaving, special producer rules and physical bindings remain open. IS-DEC-037 and IS-DEC-038 are approved for standard Pal and character basic attack scheduling respectively; other producer policies and physical adapters remain open. IS-DEC-039 is approved for standard class skill check cardinality and binding. IS-DEC-035 through IS-DEC-053 are aligned as logical constraints in data schemas 1.32 and Recoverable Execution 0.34. SCHED-006 recovery evidence is approved. The initial values, phase count and logical phase 1 continuation are settled within their scopes.
9. The exact command-stream header and per-command payload envelope, including how their schema and canonicalization versions are published and retained.
10. Physical payload representation, command-stream storage and operational retention calibration; the logical no-dangling-reference guarantee is approved by IS-DEC-008, but its durations, tiers, replication and availability SLAs remain open.

The empty GENESIS RNG-ledger prefix integrity representation and the policy for generating a new `CombatSeed` remain explicit open sub-decisions under IS-DEC-003/004; they are not implicit defaults.

## 12. Traceability

- [GENESIS mapping, §§2–10](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) documents IS-AUD-019 and IS-AUD-020, including the field checks and remaining evidence gaps.
- GDD D.13.1.3: ScheduledOperation and initial scheduled work.
- GDD D.13.3.7 / SCHED-013 to SCHED-018: keyed RNG, deterministic combat inputs and replay equivalence.
- GDD D.13.3: scheduler input registries and CombatRandomContext.
- CLF-016-R05: verified checkpoint restore or full replay from immutable inputs and exact command prefix.
- CP-AUD-002: immutable genesis input reference.
- CLF-016 data-schema draft 1.12, §§2–3, covers DeterministicInputReference, checkpoint state, cursors and version envelope.
- FB-DEC-07: first-combat admission requires durable immutable InputSet, verified hash and usable GENESIS checkpoint before execution.
- MOD-FB-004: authoritative Family Brawl daily scope and pinned ModePolicyId / ModePolicyVersion.
- MOD-FB-005: proposed Family Brawl mode-initialization payload and participant/actor binding; remains unapproved.

## 13. Owner decision log

- `CLF-016-IS-DEC-001` — approved without reservation on 17 December 2026: InputSetId identity/idempotence, CombatId reuse, VersionEnvelope reuse and semantic equality with independent record-schema versions.
- `CLF-016-IS-DEC-002` — approved without reservation on 17 December 2026: ConfigurationSnapshotRef logical reference, hash equality and deterministic dependency-closure requirements.
- `CLF-016-IS-DEC-003` — approved without reservation on 17 December 2026: CombatRandomContext seed and ledger identity.
- `CLF-016-IS-DEC-004` — approved without reservation on 17 December 2026: durable RNG decision ledger and GENESIS cursor binding.
- `CLF-016-IS-DEC-005` — approved without reservation on 17 December 2026: canonical CombatRandomDecisionKey, distinct identity/ordinal roles and deterministic idempotency.
- `CLF-016-IS-DEC-006` — approved without reservation on 17 December 2026: mandatory independent ModePolicyArtifactRef and Model A immutable version-locked catalog/resolver; MOD-FB-004 unchanged.
- `CLF-016-IS-DEC-007` — approved without reservation on 17 December 2026: ImmutableDependencyManifest schema, canonical direct-dependency ordering and recursive acyclic closure.
- `CLF-016-IS-DEC-008` — approved without reservation on 17 December 2026: logical no-dangling-reference retention guarantee.
- `CLF-016-IS-DEC-009` — approved without reservation on 18 December 2026: closure-complete initial state and authoritative scheduled-operation bodies with disjoint Scheduler reference projections.
- [CLF-016-IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) — approved on 18 December 2026 for the three phase states and strict GENESIS Scheduler projection in §7.2.2.
- [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) — approved on 18 December 2026 for the single-source rule in §7.2.3 only.
- [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) records the five logical sources for independent ordering.
- [IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) covers comparison of present and inapplicable ranks only.
- [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) covers actor and root roles for the seven independent operation kinds.
- [IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) covers the immutable combat origin, restored logical time and unchanged deadlines.
- [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) covers ordinary and immediate references, scoped resolution and queue membership.
- [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) covers active generation ownership and validation of replaceable deadlines.
- [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) covers the common counter key, exact next value and restoration at the durable boundary.
- [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) covers the first eight combat-scoped sequences and their common allocation rules.
- [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) covers six combat identities, Pal attack cycles and committed tick ordinals.
- [IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) binds the clock ordinal to the last committed domain event, absent for an empty journal.
- [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) covers the order of successful action commitments within a combat.
- [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) covers first value 1 and unit increments for the four specified combat sequences.
- [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) covers capacity and atomic checks for four combat sequences.
- [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) covers lifecycle disposition for a proven unavoidable mandatory capacity block after admission.
- [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) covers the four capacity incident classifications, scoped failed attempts and mandatory verifiable evidence.
- [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) covers immediate reaction identity, chain-local admission ranks, FIFO and recovery.
- [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) covers the three-part order within a triggering event and rejection of ambiguous groups before publication.
- [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) covers conditional retention of order evidence and verification of the full original admission group.
- [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) covers the phase-local count of completed durable work and its reset, closure and retry semantics.
- [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) covers phase 1 work-unit mappings and proof of exact subphase continuation.
- [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) covers the logical recovery evidence for SCHED-006.
- [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) covers the four-category relative order and its preservation for selected requests in 1C.
- [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) covers the original check provenance, conditional separation of mixed producers, unique output positions and complete recovery evidence.
- [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) covers the four original producer sources, verification of scheduling links and deterministic creation order before allocation.

Each approval is limited to its decision record. The complete InputSet schema, MOD-FB-005, remaining mode-initialization rules and formal acceptance scenarios still require review.

**Decision records:**
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-006_MODE_POLICY_ARTIFACT_REFERENCE_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-007_IMMUTABLE_DEPENDENCY_MANIFEST_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-008_NO_DANGLING_ARTIFACT_RETENTION_APPROVED.md`

- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md`
- [IS-DEC-010 — Scheduler phase states and GENESIS cursor](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md)
- [IS-DEC-011 — One source per Scheduler ordering component](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md)
- [IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) records the five logical sources for independent ordering.
- [IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) covers comparison of present and inapplicable ranks only.
- [IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) covers actor and root roles for the seven independent operation kinds.
- [IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) covers the immutable combat origin, restored logical time and unchanged deadlines.
- [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) covers ordinary and immediate references, scoped resolution and queue membership.
- [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) covers active generation ownership and validation of replaceable deadlines.
- [IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) covers the common counter key, exact next value and restoration at the durable boundary.
- [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) covers the first eight combat-scoped sequences and their common allocation rules.
- [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) covers six combat identities, Pal attack cycles and committed tick ordinals.
- [IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) binds the clock ordinal to the last committed domain event, absent for an empty journal.
- [IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) covers the order of successful action commitments within a combat.
- [IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) covers first value 1 and unit increments for the four specified combat sequences.
- [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) covers capacity and atomic checks for four combat sequences.
- [IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) covers lifecycle disposition for a proven unavoidable mandatory capacity block after admission.
- [IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) covers the four capacity incident classifications, scoped failed attempts and mandatory verifiable evidence.
- [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) covers immediate reaction identity, chain-local admission ranks, FIFO and recovery.
- [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) covers the three-part order within a triggering event and rejection of ambiguous groups before publication.
- [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) covers conditional retention of order evidence and verification of the full original admission group.
- [IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) covers the phase-local count of completed durable work and its reset, closure and retry semantics.
- [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) covers phase 1 work-unit mappings and proof of exact subphase continuation.
- [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) covers the logical recovery evidence for SCHED-006.
- [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) covers the four-category relative order and its preservation for selected requests in 1C.
- [IS-DEC-034](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) covers the original check provenance, conditional separation of mixed producers, unique output positions and complete recovery evidence.
- [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) covers the four original producer sources, verification of scheduling links and deterministic creation order before allocation.
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-001_INPUTSET_IDENTITY_AND_VERSION_ENVELOPE_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-002_CONFIGURATION_SNAPSHOT_REFERENCE_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-003_COMBAT_RANDOM_CONTEXT_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-004_RANDOM_DECISION_LEDGER_APPROVED.md`
- `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-005_RNG_DECISION_KEY_IDENTITY_APPROVED.md`

**Proposal status:** proposed_for_owner_review (partial owner approval)  
**Approval:** partial — CLF-016-IS-DEC-001 through IS-DEC-053 approved within their explicit scopes. Other contract decisions remain pending.\
**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged

## Approved PAL_SKILL producer contract — IS-DEC-051

## Approved owner decision — IS-DEC-051 (28 December 2026)

The owner approved dispositions A–G. The decision record is [IS-DEC-051](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-051_PAL_SKILL_PRODUCER_ADMISSION_SCHEDULING_RECOVERY_APPROVED.md).

The approved scope requires: (A) complete Pal/owner/instance/definition/profile identity and immutable producer bindings; (B) verifiable original timer, threshold or owner-event trigger evidence without invented defaults; (C) explicit route and operation-body cardinality; (D) preservation of D.9.6 simultaneity subject to SCHED-006 per-executor ordinary commitment limits; (E) explicit mixed-order and allocation evidence without a default fifth rank; (F) preservation of source, lineage, target, snapshots, generations, RNG, atomicity and lifecycle boundaries; and (G) exact recovery of trigger progress, consumed events, cooldowns, emissions, assignments, selections, outcomes, commitments and continuation.

No concrete skill priority, new skill, quota exemption, timing value, Scheduler rank/key change, physical field, transaction boundary or global CLF-016 ratification is approved. IS-AUD-019 adapters and concrete producer policies remain open.

The proposal does not supply concrete per-skill priority values or physical bindings. Producer-specific configuration and IS-AUD-019 adapters remain prerequisites for executable, recoverable mappings.

## CACTUS_BABY — [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md)

Only the deployed instance's own normal attacks contribute, once per parent on the first eligible successful hit. Fully evaded parents and combo children add nothing. The third credit consumes three at the trigger and attaches dependent damage to that impact. Preserve the resolved outcome without replay. No separate activation or Scheduler body. The [technical trace](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace) identifies outstanding profile, damage and adapter evidence; IS-DEC-053 resolves the stated hit eligibility cases.

## CACTUS_BABY hit eligibility — [IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md)

For CACTUS_BABY, an otherwise eligible confirmed hit counts even if fully absorbed by a shield, under ordinary damage immunity, or with zero effective HP damage. Evaded, invalidated and absolutely invulnerable blocked impacts do not count. No implicit protection bypass. Preserve IS-DEC-052 parent cardinality, same-impact dependent delivery, consumption and recovery. Eligibility is established before damage resolution; no positive HP loss predicate, extra independent Scheduler operation or speculative new field. Recover the original hit disposition and committed result using verified evidence.
