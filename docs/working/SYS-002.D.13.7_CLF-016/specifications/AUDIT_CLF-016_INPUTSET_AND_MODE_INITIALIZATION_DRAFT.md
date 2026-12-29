# SYS-002.D.13.7 — CLF-016
## Audit 05 — Immutable InputSet and Mode-Specific Initialization Payloads

**Audit ID:** CLF-016-IS-AUD-001  
**Audit version:** 0.60\
**Reference date:** 29 December 2026\
**Status:** under_audit  
**Owner approval:** partial — CLF-016-IS-DEC-001 through IS-DEC-053 approved within their explicit scopes. The remaining InputSet decisions are pending.\
**Implementation:** not_started  
**Tests:** not_executed  
**Working branch:** docs/clf-016-recovery-drafts-2026-12-16

> This audit examines the logical contract for the immutable deterministic inputs of one CombatInstance and the extension point for mode-specific initialization data. It does not ratify the complete InputSet schema, approve MOD-FB-005, choose physical storage, or authorize implementation.

## 1. Scope

### Included

- The missing logical record behind DeterministicInputReference.
- The canonical deterministic-input baseline in GDD D.13.3.7 / SCHED-018.
- The relation between InputSetSchemaVersion, nested PayloadSchemaVersion, ModePolicyVersion and the other version dimensions.
- The boundary between the immutable initial InputSet and the append-only CommandStream.
- The GENESIS checkpoint derived from the exact initial inputs.
- The generic typed mode-initialization envelope and its proposed Family Brawl use.

### Excluded

- Mode-specific outcome payloads (ModeOutcomeInputs and OutcomePayload); these belong to the separate output-payload audit.
- New Family Brawl mechanics, queue scheduling, HP provenance or D.7 Pal snapshot semantics.
- Exact physical database, binary encoding, storage provider, cryptographic algorithm, compression, encryption, retention duration and availability SLA. The audit does examine the minimum logical no-dangling-reference guarantee.
- Implementation and execution of tests.

## 2. Executive conclusion

The current CLF-016 documents define an immutable reference to an InputSet, but do not define the complete logical InputSet record.

This is a material specification gap, not merely a missing implementation detail:

1. CombatCheckpoint.DeterministicInputReference identifies InputSetId, InputSetHash, InputSetSchemaVersion and CommandStreamId.
2. The accepted CP-AUD-002 recommendation requires the referenced genesis record to preserve the initial actor/effect state, initial scheduled operations, combat seed, frozen configuration and required versions.
3. Canonical GDD D.13.3.7 defines DeterministicCombatInput and SCHED-018 identifies the complete initial-input/command basis for reproducibility.
4. CLF-016-R05 permits full replay only when all required inputs, commands, versions and durable facts are complete and verifiable.
5. MOD-FB-005 proposes ModeInitializationInputs inside the InputSet, but correctly leaves its placement pending this contract-level review.

**Disposition:** specify and validate the generic InputSet contract before approving the Family Brawl mode-specific payload. The generic contract must materialize the existing deterministic-input model, not create a competing determinism architecture.

## 3. Evidence baseline

### 3.1 Existing CLF-016 reference

The current CombatCheckpoint schema contains:

~~~text
DeterministicInputReference
├── InputSetId: OpaqueId
├── InputSetHash: HashDigest
├── InputSetSchemaVersion: VersionId
└── CommandStreamId: OpaqueId
~~~

The current data-schema document defines five principal records and does not define the referenced InputSet as a sixth logical record. The reference is therefore structurally specified more completely than its target.

### 3.2 Accepted CP-AUD-002 requirement

CP-AUD-002 was accepted and integrated. It requires the immutable genesis input record to identify and preserve, at minimum:

- initial actor and effect state;
- initially scheduled operations;
- combat seed;
- frozen configuration and its hash;
- rules, RNG and event-ordering versions;
- the immutable external-command stream, when applicable.

The checkpoint references this record and its hash rather than duplicating it as the source of truth.

### 3.3 Canonical deterministic-input baseline

GDD D.13.3.7 defines DeterministicCombatInput with:

| Canonical field | Existing meaning |
|---|---|
| CombatEngineRulesetVersion | Combat engine ruleset |
| CombatConfigurationHash | Exact frozen combat configuration |
| InitialActorStateSnapshot | Initial actor state |
| InitialEffectStateSnapshot | Initial effect state |
| InitialScheduledOperations | Initial scheduled work |
| CombatSeed | Combat RNG seed |
| RngAlgorithmVersion | RNG algorithm |
| EventOrderingPolicyVersion | Deterministic event ordering |
| ExternalCommandSequence | External commands and their logical timestamps |

SCHED-018 requires reproducibility to be defined by the initial inputs and the external commands. The canonical model also requires stable identities, deterministic ordering, reproducible numeric behavior and independence from Unity iteration order, callbacks, frame rate and diagnostic logging.

D.13.1.3 defines ScheduledOperation; D.13.3 defines the scheduler inputs as the frozen combat configuration, actor registry, action registry, scheduled-operation queue, effect registry, random context and combat lifecycle state.

### 3.4 CLF-016 recovery requirements

- R05 requires full replay from GENESIS to use the exact immutable input set and the exact command-stream prefix.
- CombatCheckpoint has a StateSnapshot, SchedulerSnapshot, CausalQueueSnapshot, RandomDecisionLedgerCursor, InputCommandCursor and VersionEnvelope.
- The schema draft states that InputSetHash binds the initial inputs and the identity of the command stream, while each appended command has its own ordinal and hash.
- The command stream is durable and append-only; a command accepted but not applied must remain available for recovery.

### 3.5 Family Brawl proposal

MOD-FB-005 proposes a typed ModeInitializationInputs wrapper inside the InputSet. Its proposed payload contains the daily confrontation, lane, roster snapshot and two participant-to-actor bindings. It also correctly states that the payload must not duplicate ModePolicyId or ModePolicyVersion, and that its complete content must be covered by InputSetHash.

## 4. Findings

| ID | Severity | Finding | Status |
|---|---|---|---|
| IS-AUD-001 | Critical | The referenced InputSet has no complete logical record schema. | open |
| IS-AUD-002 | High | The canonical deterministic-input fields are not mapped one-to-one into the CLF-016 data model. | open |
| IS-AUD-003 | High | The version dimensions and their cross-record equality rules are not fully specified. | open |
| IS-AUD-004 | High | The immutable initial input hash and append-only command-stream prefix need a precise boundary. | partially specified |
| IS-AUD-005 | High | The exact derivation and validation relationship between InputSet and GENESIS checkpoint is not normative. | open |
| IS-AUD-006 | High | MOD-FB-005 uses ImmutableInputReference for a roster snapshot, although that type specifically identifies an InputSet and includes CommandStreamId. | correction required |
| IS-AUD-007 | Medium | Typed-payload envelope field naming is inconsistent or underspecified across current schemas. | open |
| IS-AUD-008 | High | Invalid input before RUNNING has no final lifecycle disposition. | explicitly open in CLF-016 |
| IS-AUD-009 | High | The configuration hash is defined, but the exact immutable configuration artifact/reference and its resolvability are not fully represented in InputSet. | open |
| IS-AUD-010 | Medium | The initial RNG seed and decision-ledger identity are not represented in a complete InputSet schema. | open |
| IS-AUD-011 | Medium | The command-stream envelope, per-command payload schema and command-hash canonicalization versions are not explicitly pinned. | open |
| IS-AUD-019 | High | Field-level GENESIS state adapters have unbound inputs and reference roles. See §4.19. | open |
| IS-AUD-020 | High | IS-DEC-010 through IS-DEC-053 approved within their scopes. Standard class and equipped-skill check cardinality and standard Pal and character basic attack scheduling resolved; same-event standard activation relative creation order across actors and categories approved, including the scoped equipped-slot rule. IS-DEC-042 settles scoped mixed creation order and shared identity interleaving. IS-DEC-043 establishes the scoped evidence requirements for within-kind creation order. IS-DEC-044 establishes scoped same-event effect expiration creation order by recipient rank and pinned source emissions. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. IS-DEC-047 establishes scoped same-event independent impact creation order by action priority, actual root sequence and executor rank, then pinned emission order for residual ties. IS-DEC-048 establishes scoped same-event periodic tick creation order by action priority, actual root with proven absence handling and source actor rank, then pinned emission order for residual ties. IS-DEC-049 establishes scoped same-event lifecycle check creation order by action priority, applicable root and subject ranks with proven absence handling, then pinned emission order, preserving actual execution dependencies. IS-DEC-050 establishes a scoped pinned relative creation priority for residual same-event same-executor standard class-grant ties, preserving original membership, execution dependencies and exact recovery. IS-DEC-051 establishes PAL_SKILL producer identity, trigger evidence, explicit operation routing/cardinality, SCHED-006 simultaneity, mixed-order evidence, lifecycle preservation and exact recovery within its approved scope. Concrete priorities, producer mappings and physical adapters remain open. Concrete unresolved emissions, other producer orders, unresolved or special-case interleaving, special producer rules and physical bindings remain open. See §§4.21–4.35 and the approved IS-DEC-051–053 updates. | partially resolved |

### 4.1 IS-AUD-001 — Missing InputSet schema

The data-schema draft defines ImmutableInputReference but not the referenced record. The phrase “existing deterministic initial inputs” in MOD-FB-005 is descriptive, not a normative schema.

A reference cannot establish completeness, canonical ordering, nullability, hash preimage, version compatibility or the identity of the referenced configuration and state records.

**Required correction:** define the InputSet as a first-class immutable logical record, with its own schema version and integrity manifest.

### 4.2 IS-AUD-002 — Incomplete mapping to the canonical deterministic-input model

The existing canonical model must remain the source of the required deterministic inputs. The future InputSet must map all of its fields explicitly, including the combat seed, actor/effect state, initial operations, configuration, ruleset, RNG version, event-ordering version and external-command stream.

The current checkpoint schema contains more runtime state than the short canonical input list, including action states, resources, cooldowns, shields, modifier contributions, offensive snapshots, Pal attack schedules, domain extensions, scheduler cursors and causal-queue state. The InputSet-to-GENESIS mapping must account for every state component that can affect deterministic execution.

**Required correction:** define the initial-state and initial-scheduler substructures and a complete mapping to the GENESIS checkpoint. No execution-relevant state may be reconstructed from a mutable live source during recovery.

### 4.3 IS-AUD-003 — Version dimensions

The following dimensions are distinct and must not be substituted for one another:

- InputSetSchemaVersion: complete InputSet record schema.
- PayloadSchemaVersion: nested mode-initialization payload schema.
- ModePolicyId / ModePolicyVersion: gameplay-mode semantics.
- EngineVersion: implementation/runtime compatibility.
- RulesetVersion: shared combat-engine rules.
- ConfigurationVersion / ConfigurationHash: exact frozen configuration.
- EventOrderingPolicyVersion: scheduler ordering semantics.
- RngAlgorithmVersion: RNG algorithm semantics.
- CanonicalizationVersion: deterministic representation used to calculate the InputSet hash.

The VersionEnvelope.SchemaVersion in an InputSet, if the envelope is reused, must identify the InputSet schema. The VersionEnvelope.SchemaVersion in a CombatCheckpoint identifies the checkpoint schema. The two values are not interchangeable.

**Required correction:** define the InputSet's version envelope and exact equality rules against the checkpoint's semantic version fields. The checkpoint's own record-schema version remains independent.

### 4.4 IS-AUD-004 — InputSet hash versus command stream

The current draft correctly separates the immutable initial input set from the append-only command stream, but the complete hash preimage and reference equality rules are not yet normative.

**Required correction:**

- InputSetHash binds the complete immutable initial InputSet, including the CommandStreamId identity.
- Commands appended after InputSet creation do not mutate InputSetHash.
- Each command is immutable and carries its own stable identity, ordinal, logical timestamp, command type, payload schema version and content hash.
- The command-stream record-envelope schema and each typed command-payload schema must be versioned and resolvable; a stream identity alone does not establish how old command records are interpreted.
- A checkpoint's InputCommandCursor and a recovery attempt's CommandStreamBoundary identify the exact accepted/applied prefix.
- DeterministicInputReference.CommandStreamId must exactly equal the stream identity in the referenced InputSet.
- An empty command stream still has a durable identity; absence of a stream identity must not be interpreted as an empty stream.

This reconciles SCHED-018's ExternalCommandSequence with CLF-016's append-only stream model.

### 4.5 IS-AUD-005 — GENESIS checkpoint derivation

The InputSet is the immutable source of the initial deterministic inputs. The GENESIS checkpoint is a restoration projection derived from those inputs; it is not an independently authored second initial state.

**Required correction:** define field-by-field consistency checks between:

- InputSet initial actor/action/effect/resource state and CombatCheckpoint.StateSnapshot;
- InputSet initial operations and SchedulerSnapshot.PendingOperations / StateSnapshot.OperationStates;
- InputSet initial scheduler state and SchedulerSnapshot;
- InputSet initial causal state and CausalQueueSnapshot;
- InputSet RNG seed/ledger identity and RandomDecisionLedgerCursor;
- InputSet command-stream identity and InputCommandCursor;
- InputSet semantic versions and the checkpoint's VersionEnvelope.

For GENESIS, the checkpoint must retain the approved empty transaction/journal boundary. Its state and references must be durable and verified before the first-combat admission boundary approved by FB-DEC-07.

### 4.6 IS-AUD-006 — Wrong reference type for the Family Brawl roster

MOD-FB-005 currently types ParticipantRosterSnapshotRef as ImmutableInputReference.

That type is defined specifically as the reference to an InputSet and contains InputSetId, InputSetHash, InputSetSchemaVersion and CommandStreamId. A roster snapshot is not a combat InputSet and must not inherit the command-stream identity.

**Required correction:** use a separately defined immutable typed-payload/snapshot reference containing the roster snapshot identity, payload type, schema version, canonicalization version, content hash and resolvable immutable payload reference. The exact type name is proposed separately; no new physical storage format is implied.

### 4.7 IS-AUD-007 — Typed-payload envelope consistency

The schema draft describes VersionedTypedPayload in prose but does not provide one complete normative field shape. The current records use both Payload and PayloadBody for typed payload content.

**Required correction:** select one shared typed-payload envelope for mode initialization and domain extensions, with explicit PayloadType, PayloadSchemaVersion and typed body. Reconcile naming with the already approved FinalizationCandidate.OutcomePayload shape before broadening the pattern. Unknown or unsupported types/versions must fail closed; an extension cannot be silently ignored.

### 4.8 IS-AUD-008 — Failure before RUNNING

CLF-016 explicitly leaves the disposition of a validation failure before RUNNING unresolved. This audit does not classify such a failure as ABORTED.

**Required correction:** define a preparation/admission rejection path distinct from a technical abort of an execution that has begun. Invalid or unverifiable inputs must prevent admission and execution, but the exact status/recording semantics require owner approval.

### 4.9 IS-AUD-009 — Configuration artifact

A ConfigurationHash alone is not sufficient to replay if the exact configuration content cannot be retrieved. The InputSet must bind a stable immutable configuration artifact/reference, and its resolved content must verify against ConfigurationVersion and ConfigurationHash.

### 4.10 IS-AUD-010 — RNG genesis identity

The canonical model requires CombatSeed; the checkpoint also requires a DecisionLedgerId for the durable RNG decision ledger. The InputSet contract must preserve the seed and establish the exact ledger identity used by the GENESIS checkpoint. The RNG algorithm version remains in the version envelope and must not be replaced by the seed.

### 4.11 IS-AUD-011 — Command-stream schema version

CLF-016 defines CommandStreamId, CommandOrdinal and command hashes/cursors, but does not yet identify a command-stream record-envelope schema or a per-command payload schema version. Without those versions, a retained command prefix could be reinterpreted after a schema evolution even when its IDs and hashes remain unchanged.

**Required correction:** pin CommandStreamSchemaVersion and CommandCanonicalizationVersion in the immutable InputSet/stream header and require each typed command record to identify its CommandType and CommandPayloadSchemaVersion. All versions must be resolvable during recovery; unsupported or mismatched versions fail closed.

 
### 4.12 IS-AUD-012 — Configuration artifact closure and reference integrity

The proposal introduces `ConfigurationSnapshotRef: ImmutableTypedPayloadReference`, which is the correct category of reference: it identifies a typed immutable configuration artifact and is distinct from `ImmutableInputReference`, which identifies the InputSet itself.

The reference shape still needs explicit contract rules before approval:

- `PayloadType` must identify the combat-configuration snapshot family; its stable discriminator and supported schema versions must be resolvable.
- `PayloadSchemaVersion` identifies the artifact's data schema and remains distinct from `VersionEnvelope.ConfigurationVersion`.
- `PayloadHash` must equal `VersionEnvelope.ConfigurationHash` exactly, including the hash algorithm identifier and digest bytes.
- `CanonicalizationVersion` belongs to the referenced artifact's own canonical representation. It is not automatically the InputSet integrity canonicalization version.
- `PayloadReference` must resolve immutable, durable content. The location alone is not identity or proof of integrity.
- The snapshot must be closure-complete for deterministic recovery: every transitive definition/profile dependency required by the combat must either be included in the snapshot or be pinned by its own immutable, typed, versioned and content-verifiable reference. No dependency may be resolved through a mutable "latest" lookup.
- The InputSet hash should bind the configuration artifact identity and content hash, but not a mutable physical storage locator.

A further boundary remains open: the exact `ModePolicyId` / `ModePolicyVersion` artifact must also be resolvable immutably. The contract must decide whether its content is part of the configuration snapshot's dependency closure or is a separately pinned immutable artifact. The semantic policy identity/version must remain authoritative in `VersionEnvelope` either way.

**Disposition:** approved within the scope of CLF-016-IS-DEC-002. The exact dependency-manifest schema/serialization, operational retention guarantee and placement of the immutable ModePolicy artifact remain open.

### 4.13 IS-AUD-013 — RNG seed and decision-ledger separation

The proposal's `CombatRandomContext` correctly groups the seed with the durable decision-ledger identity while keeping `RngAlgorithmVersion` in `VersionEnvelope`. The remaining rules must be explicit:

- `CombatSeed` is an immutable value, not an identifier. Its exact bytes are preserved; permitted length and interpretation are governed by the pinned `RngAlgorithmVersion`.
- `DecisionLedgerId` is a stable opaque identity for the durable RNG decision ledger associated with this `CombatId`. It is not a replacement for the seed or RNG algorithm version.
- The InputSet hash binds both the exact seed and `DecisionLedgerId`.
- The GENESIS checkpoint's `RandomDecisionLedgerCursor.DecisionLedgerId` must exactly equal the InputSet's `DecisionLedgerId`. At GENESIS, no decision has been committed and `LastCommittedDecisionOrdinal` is absent.
- The durable decision records remain outside the InputSet and checkpoint body. The checkpoint stores only the exact committed-ledger cursor and its integrity proof.
- RNG decisions must reuse the canonical `CombatRandomDecisionKey` contract from D.13.3. The key is based on the combat seed, pinned RNG algorithm version, action/impact/trigger identity, decision kind, decision ordinal and optional target identity.
- An ineligible decision does not exist and consumes no RNG result. Re-evaluating the same decision key must not create a second result.
- `DecisionOrdinal` inside `CombatRandomDecisionKey` and `DecisionLedgerOrdinal` in the durable ledger are distinct ordinal spaces: the former distinguishes logical decisions; the latter orders committed ledger records.

The exact integrity value for an empty GENESIS ledger prefix, and the policy for generating a new combat seed, remain open. Neither may be filled by an implicit default.

**Disposition:** seed/ledger separation and the GENESIS cursor binding are approved by CLF-016-IS-DEC-003 and IS-DEC-004. The empty-prefix integrity representation and seed-generation policy remain open.

 
### 4.14 IS-AUD-014 — RNG decision-key type alignment

The canonical GDD defines `CombatRandomDecisionKey` with the combat seed, RNG algorithm version, action identity, optional impact/trigger identity, decision kind, decision ordinal and optional target identity.

At the time of this finding, the CLF-016 data-schema draft typed `CommittedRandomDecisionRecord.DecisionKey` as `StableDecisionKey`, without defining that type or establishing equivalence to the canonical GDD key.

**Required correction — resolved:** IS-DEC-005 requires direct reuse of `CombatRandomDecisionKey`; the data-schema draft 1.3 now applies this type. No independent `StableDecisionKey` model or alias is introduced.

The following identities must remain distinct:

- `DecisionKey`: identifies the logical RNG decision and guarantees same-key/same-outcome behavior.
- `DecisionId`: identifies the durable decision record.
- `DecisionOrdinal`: distinguishes logical decisions within the decision-key contract.
- `DecisionLedgerOrdinal`: orders committed records in the durable ledger.

The mapping and uniqueness constraints must be explicit before the RNG ledger schema is approved. In particular, one logical decision key must map idempotently to one durable DecisionId/result; a conflicting result under the same key is an integrity conflict. The allocation scope of DecisionOrdinal must be deterministic and independent of diagnostics, callback order and Unity iteration. A global mutable draw index must not become an alternative source of decision identity.

**Disposition:** approved by CLF-016-IS-DEC-005. The CLF-016 schema draft must use the canonical `CombatRandomDecisionKey` directly.

### 4.15 IS-AUD-015 — ModePolicy artifact identity and placement

The approved `VersionEnvelope` separates `ModePolicyId` / `ModePolicyVersion` from `ConfigurationVersion` / `ConfigurationHash`. The Family Brawl daily-scope contract also makes `FamilyBrawlDailyConfrontation` the owner of the pinned mode-policy identity/version. Its approved record currently stores that semantic pair but does not store an immutable typed reference to the policy artifact. Before IS-DEC-006, the InputSet proposal left the placement of the ModePolicy artifact unresolved. IS-DEC-006 closes this gap by requiring a separate mandatory ModePolicyArtifactRef root, independent of ConfigurationSnapshotRef.

These are separate responsibilities:

- `ConfigurationSnapshotRef` identifies the frozen combat-configuration artifact and its configuration dependency closure.
- `ModePolicyId` / `ModePolicyVersion` identify the semantic gameplay policy governing the mode and interpretation of its mode-specific initialization payload.
- The mode policy's immutable artifact identity, schema, canonical representation and content hash are needed to verify the exact policy bytes used by the combat.

Embedding the mode-policy artifact inside the configuration snapshot's dependency closure would bind its hash transitively into `ConfigurationHash`. A mode-policy-only change would therefore change the configuration artifact's content hash, couple two independently versioned authorities and potentially force a new configuration snapshot even when the combat configuration itself is unchanged. It would also make a mode-specific policy an implicit dependency of a generic combat-configuration artifact.

**Approved contract — IS-DEC-006:** the policy is a second, mandatory immutable root reference in `InputSet`, named `ModePolicyArtifactRef: ImmutableTypedPayloadReference`. It is independent of `ConfigurationSnapshotRef` and is included in `InputSetHash` by logical reference metadata/content hash, excluding its mutable physical locator. Its resolved artifact must declare `ModePolicyId` and `ModePolicyVersion` exactly equal to the InputSet's `VersionEnvelope` and to the pair pinned by the authoritative daily/event scope. `PayloadId` is the identity of the immutable artifact and is not assumed to equal `ModePolicyId`; `PayloadSchemaVersion` is distinct from semantic `ModePolicyVersion`; its `PayloadHash` is independent of `ConfigurationHash`.

The mode-policy artifact has its own dependency closure. The complete execution dependency closure is the union of the configuration root's closure, the mode-policy root's closure and any other separately pinned execution roots. The configuration root must not silently absorb the mode-policy root. A shared immutable dependency may be referenced by both closures, provided its exact identity and hash match.

**Approved daily-scope resolution — IS-DEC-006:** the approved `FamilyBrawlDailyConfrontation` record continues to pin only `ModePolicyId` / `ModePolicyVersion`. Model A is normative: an immutable, version-locked resolver/catalog maps each exact pair to exactly one `ModePolicyArtifactRef`; the mapping cannot be changed or repointed. The authoritative scope resolves the pair at initialization, and each combat InputSet captures the exact reference. A conflicting mapping fails closed. Recovery does not consult a mutable current catalog. MOD-FB-004 is not amended.

A mode-policy artifact reference is mandatory even when the policy declares `ModeInitializationInputs` forbidden or optional. The artifact reference is required to interpret the policy; the mode-initialization payload remains subject to its own required/optional/forbidden rule.

**Disposition:** approved without reservation by IS-DEC-006. ModePolicyArtifactRef is a mandatory independent immutable root. Model A is selected: an immutable, version-locked catalog maps each exact (ModePolicyId, ModePolicyVersion) pair to one non-repointable artifact reference; the InputSet captures the resolved reference. MOD-FB-004 is not amended. MOD-FB-004 and MOD-FB-005 are not amended or approved by this audit.

### 4.16 IS-AUD-016 — Dependency-manifest logical schema and recursive closure

IS-DEC-002 approves deterministic dependency closure and requires the root configuration content to bind dependency identities, exact versions and content hashes. Before IS-DEC-007, the InputSet proposal did not define the logical shape of the dependency manifest, its direct-dependency semantics, canonical order or recursive verification. IS-DEC-007 closes this gap within its approved scope.

**Approved contract — IS-DEC-007:** each immutable typed artifact that has external dependencies carries an embedded `ImmutableDependencyManifest` containing an ordered collection of direct dependency identities:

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

The approved rules are:

1. Each entry identifies one required direct dependency. `DependencyKey` is a stable identifier of the dependency role/slot, is unique within the containing artifact and is assigned deterministically by the containing artifact schema; entries are canonically ordered by its canonical byte representation.
2. The manifest contains logical artifact identity and integrity metadata, not physical storage locators. A resolver may change a physical location only if it still returns content matching the exact declared identity, type, schema, canonicalization and hash.
3. The manifest is part of the containing artifact's canonical payload and is covered by that artifact's `PayloadHash`. Its structural schema is covered by the containing artifact's `PayloadSchemaVersion`; no independent manifest version is proposed at this stage.
4. Each dependency artifact carries its own manifest when it has further dependencies. The transitive closure is verified recursively; the root hash binds direct dependency hashes, and each child hash binds its own direct dependencies.
5. The dependency graph is acyclic. Missing, unresolved, mutable, unversioned, unsupported, cyclic or hash-mismatched required dependencies fail closed.
6. No execution-time dependency may be fetched through `latest`, current publication, a mutable alias or an unpinned lookup. A dependency required for deterministic execution must be in the recursively verified closure.
7. An artifact with no external dependencies carries an explicit empty direct-dependency collection. Shared dependencies may be referenced by multiple roots, but the same logical artifact identity must resolve to the same exact hash.

This is an approved logical contract within IS-DEC-007. It does not choose JSON, binary encoding, a database schema, a content-addressing algorithm or a physical artifact registry.

**Disposition:** approved without reservation by IS-DEC-007. The direct-dependency manifest schema, canonical ordering, recursive closure, acyclicity and fail-closed verification rules are normative within the scope of that decision.

### 4.17 IS-AUD-017 — Artifact retention and no-dangling-reference guarantee

A valid hash proves the integrity of content that is available; it does not guarantee that the content remains retrievable. Before IS-DEC-008, the proposal required immutable, durable references but did not define the minimum retention relationship between an artifact and the durable records that depend on it. IS-DEC-008 closes this logical retention gap.

**Approved contract — IS-DEC-008:** the logical no-dangling-reference invariant is:

- Every root artifact and every artifact in its recursively verified dependency closure remains durably retrievable and verifiable for at least as long as any retained durable record that references or depends on it is within its recovery, replay, result-verification or audit-retention period.
- An artifact must not be deleted or garbage-collected while it is reachable from any retained InputSet, daily/event scope, checkpoint, snapshot, candidate, result or other retained root that requires it.
- Expiration of a parent record does not permit deletion while another retained root still reaches the artifact.
- Garbage collection is permitted only after the retention policy confirms that no retained root or record references the artifact, directly or transitively.
- The ModePolicy artifact and its dependencies must remain available for the lifetime of the daily scope and all retained combat records and results that require that policy for interpretation or verification.
- A missing artifact, even when its expected hash is known, fails closed; the system must not substitute a newer policy/configuration or reconstruct content from mutable current state.

The exact retention durations, archival tiers, replication strategy, recovery-point objective and availability SLA remain operational decisions outside this logical schema. The minimum guarantee is that no retained record is left with an unresolvable required reference.

**Disposition:** approved without reservation by IS-DEC-008. Required immutable artifacts and their transitive dependencies must remain retrievable while any retained durable record depends on them; operational retention durations and SLAs remain open.

### 4.18 IS-AUD-018 — Initial-state closure and scheduler operation projection

The proposed InputSet correctly separates `InitialState`, `InitialScheduledOperations`, `InitialSchedulerState` and `InitialCausalQueue`. The remaining concern is to make the source-of-truth boundary explicit and to prevent the initial-state contract from becoming a second mutable runtime model.

**Owner-approved contract — IS-DEC-009:**

1. `InputSet.InitialState` is closure-complete for all execution-relevant initial runtime state required to initialize and deterministically replay the combat. Required objects are included or resolved through exact immutable, typed, versioned and content-verifiable references.
2. The logical state entries reuse the applicable contracts already established in GDD D.13.1–D.13.6; no competing mutable actor/action/effect/scheduler model is introduced.
3. `InitialScheduledOperations` is the authoritative collection of complete canonical `ScheduledOperation` bodies.
4. `InitialSchedulerState.PendingOperations` and `InitialCausalQueue` are ordered reference projections to those bodies; they do not contain duplicate operation bodies.
5. Every queue reference resolves to exactly one body. The ordinary pending-operation and immediate causal-operation projections are disjoint, consistently with CP-INV-020.
6. The projections preserve the canonical Scheduler ordering. An empty initial causal queue is explicit.

**Disposition.** IS-DEC-009 approved this scope on 18 December 2026. IS-DEC-010 subsequently settled the phase vocabulary and initial Scheduler values under §4.20. The field adapters, remaining cardinality rules, full projection and MOD-FB-005 remain open.

### 4.19 IS-AUD-019 — Runtime fields and GENESIS state coverage

The [field matrix](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) maps the eleven `InitialState` collections and the separate operation bodies to all twelve `CombatStateSnapshot` collections. It records authority, identity, optionality, reference closure and derived values for each family. This advances IS-AUD-002 and IS-AUD-005 without closing either.

**Open.** Captured base values and revisions, non-Pal schedules, action accounting and evidence, primary-owner roles, resource and cooldown slots, tick channels, immutable snapshot bindings and typed extensions still need explicit adapters. The matrix distinguishes a field required for restoration from permission to seed a prior gameplay fact into GENESIS. No adapter is ratified by IS-DEC-009.

### 4.20 IS-AUD-020 — Scheduler ordering and initial phase evidence

The [Scheduler review](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#7-scheduler-projection-and-queue-closure) specifies the forward and inverse checks for IS-INV-021 and CP-INV-020. Each reference needs exactly one matching operation body. Each pending body must belong to exactly one correct queue. Verify order independently. Of the seven fields of the independent ordering key, only `ScheduledTimeUs` and `OperationId` occur directly on `ScheduledOperation`. IS-DEC-011 to IS-DEC-014 settle the rule, sources, comparison and roles for the other five dimensions. Subsequent decisions govern their production and recovery within scope. Remaining producer contracts and producer-specific order evidence still need explicit bindings.

**Approved subset.** [IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) aligns CP audit §5 and data-schema §3.2 with CP-AUD-005. The cursor distinguishes `NOT_STARTED`, `IN_PROGRESS` and `CLOSED`. The [approved GENESIS values](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#82-strict-pre-execution-genesis) place the Scheduler at the combat origin in phase 0 `EXPIRE_EFFECTS`, `NOT_STARTED`, with zero completed steps, no active chain and an explicit empty causal queue. Retain all ordinary pending references. `NextOperationId` points to the first independent operation due and selectable for that phase and instant in canonical order, or is absent. No automatic migration of `OPEN` is approved.

**[IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) · [matrix §7.4](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#74-evidence-for-the-ordering-key).** Each operation category declares one verifiable source per component of the independent ordering key. Derive values uniquely fixed by immutable inputs and pinned rules. Retain each other assignment once with its logical owner and resolve it by scoped identity. Missing, ambiguous or contradictory evidence invalidates that verification. No source substitution is allowed on restore.

**[IS-DEC-012](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) · [Approved sources, matrix §7.5](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#75-sources-for-the-five-indirect-values).** Derive `PhasePriority` and `ActionPriority` from the pinned ordering policy. Bind `RootActionSequence`, `ActorSortKey` and `OperationOrdinal` to the scoped root action, actor and operation respectively, keeping only non-reproducible assignments. The D.13.1.3 body lacks an explicit ordinal. Adding it only to the checkpoint would leave the initial sort unverifiable.

**[IS-DEC-013](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md).** For root and actor ranks separately, compare present values normally, place present before legitimately inapplicable on a tied prefix and continue if both are inapplicable. A missing required rank fails validation.

**[IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md).** The [seven role mappings](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-roles-by-operation-kind) select the actor and root for independent ordering. An autonomous operation requires explicit evidence. The absence of required provenance cannot justify a missing rank.

**[IS-DEC-015](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md).** The verified immutable InputSet records the combat origin. A selected checkpoint supplies current logical time, which cannot precede the origin. Do not shift deadlines.

**[IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md).** Resolve each scoped operation once at its actual boundary. For immediate work verify the chain, parent and admission order. Check disjoint membership in both directions. See [matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-operation-references).

**[IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md).** Resolve the active generation in the correct combat, generator kind, producer and channel. A match permits further checks. Proven stale work cannot execute. Missing evidence fails verification. See [matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-generation-scopes).

**[IS-DEC-018](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md).** The counter key combines combat, namespace and allocation scope. Preserve the exact next allocation at the same durable boundary when pinned rules and verified inputs cannot reproduce it. See [matrix §7.7](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-deterministic-sequence-counters).

**[IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md).** The [first eight sequences](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-namespace-inventory-and-allocation-scopes) are scoped to one combat. Allocate deterministically and atomically with the associated state. No new allocation on restore or retry of a committed transition.

**[IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md).** The [additional identities and local cycles](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-additional-identities-and-local-cycles) preserve six combat identities and separate Pal and tick progress from deadline generations. No new counter is implied where reconstruction is exact.

**[IS-DEC-021](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md).** The [clock ordinal](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-interpretation-of-currentexecutionordinal) follows the verified journal prefix, including absence for an empty journal after a technical commit. No next allocation is inferred.

**[IS-DEC-022](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md).** The [action commit ordinal](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-action-commit-ordinal) orders successful commitments per combat, independently of transaction and event counts. Preserve it atomically and reuse it on retry.

**[IS-DEC-023](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md).** The [four sequences](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-numeric-rules-for-four-combat-sequences) start at 1 independently in new combats and advance by one per durable assignment. Restore their actual next values. No existing combat is renumbered.

**[IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md).** The [four sequences](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-and-exhaustion-rules) use positive signed 64-bit values. Verify capacity atomically across the transaction. Preserve exhaustion after the final assignment.

**[IS-DEC-025](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md).** Exhaustion alone does not require abort. Recovery of a mandatory capacity-blocked transition requires a verified state and a lawful continuation. Use AbortCommit only under the approved terminal restrictions.

**[IS-DEC-026](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md).** Four code values, failed continuation despite verified restoration, and immutable integrity-covered evidence are approved in scope.

**[IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md).** Use one operation identity per admitted immediate reaction in the one-to-one case, with atomic chain-local admission ranks and FIFO preserved on recovery.

[IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) settles the same-event order before allocation. Compare definition rank, occurrence rank and output position in ascending lexicographic order. Missing bindings, policy conflicts or duplicate full keys for distinct outputs invalidate the atomic unit before publication. Verify original facts on recovery.

[IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) settles [producer order evidence](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-producer-order-evidence). Derive a component only when retained immutable facts uniquely determine it. Otherwise retain the required proof atomically at the source. Verify the entire original ordered group, including resolved and invalidated operations, before trusting the remaining queue.

[IS-DEC-030](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) settles [phase progress after GENESIS](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#83-approved-phase-progress-after-genesis). Count each distinct durably completed unit once within the same timestamp and phase, including separate committed reactions. Pure transitions and retries do not increment the count. The explicit phase state and exact continuation still require evidence.

[IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) settles [phase 1 continuation](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#84-approved-phase-1-continuation) and requires exact evidence of completed work, pending requests and the next unit.

**Authority.** [Chapter 13, T147](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) ratifies SCHED-006. Each actor may commit at most one ordinary activation at a logical timestamp. [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) approves the proof of use or availability on recovery.

**Phase 1 category review · 21 December 2026.** SCHED-005 fixes class precedence over new normal and Pal actions. SCHED-010 requires stable ordering. [D.13.3 §4.3](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1924-L1970) proposes additional comparisons in 1B. Two stable policies can satisfy both contracts and still disagree on whether an equipped skill or a character basic attack gets the actor's single successful ordinary commitment. [IS-DEC-033](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#86-approved-phase-1-category-precedence) approves the relative category order and its preservation for selected requests in 1C.

**Activation checks · 21 December 2026.** A class check and a basic check for one actor can fall on opposite sides of another actor's equipped check. A single rank for the whole block loses that distinction. Outputs of one check also share its operation key, and omitting a completed empty result can leave the pending requests unchanged. [IS-DEC-034](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#87-approved-activation-check-evidence) approves a binding before selection, conditional separation of mixed producers, unique output positions and complete recovery evidence. Concrete producer bindings remain open.

**Producer bindings · 21 December 2026.** A shared cooldown can make several equipped skills ready without proving which checks were created. For two independent checks tied through actor rank, swapping the assigned ordinals can change the only successful commitment while preserving both queue validity and the next counter. A Pal's local cycle also survives a deadline replacement. [IS-DEC-035](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#88-approved-producer-bindings-before-allocation) approves four source mappings, verification by scheduling role and independent evidence of creation order before allocation. No skill or slot order is inferred.

**Equipped skills ready together · 21 December 2026.** A Prophet cooldown reduction can make two skills ready together. Separate cooldown states, overlapping executions and a single successful ordinary commitment do not determine the number of selection checks. A group can emit the same requests as two independent checks while retaining different progress. A group limited to one output can also change the result if that request is rejected. [IS-DEC-036](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) is approved: one independent check per admitted equipped occurrence under the standard automatic character policy. IS-DEC-040 now supplies the scoped same-event equipped-slot creation rule. IS-DEC-041 subsequently settles common same-event standard activation creation order; IS-DEC-042 subsequently settles the scoped mixed creation order; residual producer-specific ties and unspecified interleaving remain open.

**Still open.** Concrete producer rules, including exclusive choices and output positions, and physical adapters still require review. The [GENESIS comparison](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#9-remaining-genesis-equality-checks) flags the wording of CP-INV-007 and R05 separately. Concrete cursor bindings, command admission, empty ledger proof and lifecycle status remain open. No runtime record pair was supplied for instance-level verification.

## 5. Recommended architecture

Adopt a generic immutable InputSet with one optional, strictly typed mode-initialization envelope. Keep generic engine state separate from mode-specific orchestration metadata. In addition to the configuration root, require a separately pinned immutable ModePolicy artifact root. Give each root its own recursively verified dependency closure, and preserve all reachable artifacts for the retention lifetime of every referencing durable record.

The recommended logical schema and cross-record invariants are recorded in:

**PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md**

IS-DEC-001 through IS-DEC-053 approve only their explicit scopes. The remaining InputSet contract stays non-normative.

## 6. Family Brawl integration boundary

If the generic contract is approved, MOD-FB-005 should map as follows:

- DailyConfrontationId, LaneSequenceId, roster reference and the two participant bindings belong in the mode-specific payload.
- ParticipantId and FamilyQueueId remain mode identities; they are not generic combat actor identities.
- ActorId and TeamId in each binding must resolve to the generic initial actor registry and match it exactly.
- ParticipantStateRevision, ConsecutiveWins and DerivedTier are immutable captured values; recovery must not refresh them from MOD-FB-004.
- The actual starting HP and all generic combat resources belong to the generic initial actor/resource state, not to a second mode-specific copy.
- Pal actors, Pal schedules and owner references remain in the generic combat initial state; a Pal is not a Family Brawl participant binding.
- ModePolicyId / ModePolicyVersion remain authoritative in the InputSet version envelope and must match the pinned daily confrontation; they are not duplicated in the mode payload.
- The exact immutable ModePolicy artifact is separately referenced by the mandatory ModePolicyArtifactRef approved by IS-DEC-006. Its resolved payload must declare the same ModePolicyId / ModePolicyVersion. The reference is not embedded in ConfigurationSnapshotRef's dependency closure.
- The complete mode wrapper and body are included in InputSetHash.

This audit does not resolve HP carry-over provenance or the D.7 Pal owner-ATK snapshot bridge.

## 7. Owner decisions and remaining review

The owner has approved the following decision records without reservation:

- `CLF-016-IS-DEC-001`: InputSet identity, CombatId reuse and VersionEnvelope semantic equality.
- `CLF-016-IS-DEC-002`: ConfigurationSnapshotRef logical reference contract, content-hash equality and deterministic dependency-closure requirement.
- `CLF-016-IS-DEC-003`: immutable CombatSeed and DecisionLedgerId capture in CombatRandomContext.
- `CLF-016-IS-DEC-004`: durable RNG ledger separation and exact GENESIS ledger identity/cursor binding.
- `CLF-016-IS-DEC-005`: canonical CombatRandomDecisionKey reuse, identity separation and idempotency.
- `CLF-016-IS-DEC-006`: mandatory independent ModePolicyArtifactRef and Model A immutable version-locked catalog/resolver.
- `CLF-016-IS-DEC-007`: ImmutableDependencyManifest logical schema, canonical direct-dependency ordering and recursive acyclic closure.
- `CLF-016-IS-DEC-008`: no-dangling-reference retention guarantee for immutable roots and transitive dependencies.
- `CLF-016-IS-DEC-009` covers initial-state closure and the separation of canonical operation bodies from ordered, disjoint queue references.
- [CLF-016-IS-DEC-010](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) covers the shared phase vocabulary and strict pre-execution Scheduler values.
- [IS-DEC-011](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) covers one declared source per ordering component and category, independent of stored queue order.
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

The following decisions remain pending before the complete proposed InputSet schema can become normative:

1. Review the remaining InputSet fields and deterministic-input coverage outside the approved decision scopes.
2. Approve a single optional mode-initialization envelope, with each mode policy declaring whether it is required, optional or forbidden.
3. Approve the complete InputSet hash preimage and global integrity boundary; the configuration-reference metadata/content-hash boundary is approved, but the complete InputSet canonicalization contract remains pending.
4. Approve any use of the immutable typed-payload reference by MOD-FB-005; the current decisions do not approve MOD-FB-005.
5. Decide the pre-RUNNING invalid-input disposition and confirm the proposed GENESIS preparation status.
6. Approve or amend the common typed-payload body field naming.
7. Approve the command-stream schema-version boundary: immutable stream-envelope version plus explicit per-command payload type/schema version.
8. Approve the exact initial command cursor rule if a command can be accepted before GENESIS.
9. IS-DEC-036 is approved for standard equipped-skill check cardinality; IS-DEC-040 resolves the scoped same-event equipped-slot creation order. IS-DEC-041 adds the shared standard same-event creation order. IS-DEC-042 adds scoped mixed creation order and shared identity allocation. IS-DEC-043 adds scoped within-kind evidence requirements. IS-DEC-044 adds scoped effect expiration creation order. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. IS-DEC-047 establishes scoped same-event independent impact creation order by action priority, actual root sequence and executor rank, then pinned emission order for residual ties. IS-DEC-048 establishes scoped same-event periodic tick creation order by action priority, actual root with proven absence handling and source actor rank, then pinned emission order for residual ties. IS-DEC-049 establishes scoped same-event lifecycle check creation order by action priority, applicable root and subject ranks with proven absence handling, then pinned emission order, preserving actual execution dependencies. IS-DEC-050 establishes a scoped pinned relative creation priority for residual same-event same-executor standard class-grant ties, preserving original membership, execution dependencies and exact recovery. IS-DEC-035 through IS-DEC-053 are aligned as logical constraints in data schemas 1.32 and Recoverable Execution 0.34.
10. Approve the exact command-stream header and per-command payload envelope, including how schema and canonicalization versions are published and retained.

The empty GENESIS RNG-ledger prefix integrity representation and the new CombatSeed generation policy remain explicit open sub-decisions under IS-DEC-003/004; they are not implicit defaults. Operational retention durations, archival tiers, replication, availability SLAs and recovery objectives also remain open and must not weaken IS-DEC-008.


## 8. Explicit non-decisions

This audit does not:

- approve MOD-FB-005;
- ratify CLF-016-R01 to R07 in full;
- choose the physical storage or serialization format;
- select a cryptographic algorithm or hash function;
- define a schema migration/fallback policy;
- resolve the command-stream retention duration;
- resolve Family Brawl scheduler, HP provenance, no-winner or lane-reassignment questions;
- authorize implementation or claim test execution.

## 9. Status

| Item | Status |
|---|---|
| Existing deterministic-input baseline | identified in canonical GDD |
| InputSet logical schema | missing in current CLF-016 draft |
| IS-AUD-001 to IS-AUD-011 | recorded; owner review pending |
| IS-AUD-012 to IS-AUD-014 | approved within IS-DEC-002 to IS-DEC-005; bounded sub-decisions remain open |
| IS-AUD-015 | approved by CLF-016-IS-DEC-006 without reservation |
| IS-AUD-016 | approved by CLF-016-IS-DEC-007 without reservation |
| IS-AUD-017 | approved by CLF-016-IS-DEC-008 without reservation |
| IS-AUD-018 | approved by CLF-016-IS-DEC-009 within its explicit scope |
| InputSet identity/version-envelope subset | approved by CLF-016-IS-DEC-001 |
| ConfigurationSnapshotRef and RNG context/ledger/key subsets | approved by CLF-016-IS-DEC-002 to IS-DEC-005 |
| ModePolicyArtifactRef, dependency manifest and no-dangling artifact retention | approved by CLF-016-IS-DEC-006 through IS-DEC-008 within their explicit scopes |
| IS-AUD-019 | field matrix drafted, adapters open for owner review |
| IS-AUD-020 | partially resolved by IS-DEC-010 to IS-DEC-053. Standard class and equipped-skill check cardinality and standard Pal and character basic attack scheduling are approved; the scoped same-event equipped creation order is approved. IS-DEC-041 settles same-event relative creation order for the four standard categories across actors and categories. IS-DEC-042 settles scoped mixed creation order and shared identity interleaving. IS-DEC-043 establishes the scoped evidence requirements for within-kind creation order. IS-DEC-044 establishes scoped same-event effect expiration creation order by recipient rank and pinned source emissions. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. IS-DEC-047 establishes scoped same-event independent impact creation order by action priority, actual root sequence and executor rank, then pinned emission order for residual ties. IS-DEC-048 establishes scoped same-event periodic tick creation order by action priority, actual root with proven absence handling and source actor rank, then pinned emission order for residual ties. IS-DEC-049 establishes scoped same-event lifecycle check creation order by action priority, applicable root and subject ranks with proven absence handling, then pinned emission order, preserving actual execution dependencies. IS-DEC-050 establishes a scoped pinned relative creation priority for residual same-event same-executor standard class-grant ties, preserving original membership, execution dependencies and exact recovery. IS-DEC-051 approves the logical PAL_SKILL producer identity, trigger evidence, route/cardinality, simultaneity under SCHED-006, ordering, lifecycle and recovery constraints. Concrete skill priorities, producer mappings and physical adapters remain open. Concrete unresolved emissions, other producer orders, unresolved or special-case interleaving, special producer rules and physical bindings remain open. |
| Remaining proposed InputSet contract | draft; owner review pending |
| MOD-FB-005 | proposed; not approved |
| Implementation | not_started |
| Tests | not_executed |
| Canonical GDD v1.3.0 | unchanged |
| Branch main | unchanged |


## 10. Owner decision integration — IS-DEC-006 to IS-DEC-035

The owner approved IS-DEC-006 to IS-DEC-008 on 17 December 2026 and IS-DEC-009 to IS-DEC-026 on 18 December 2026. On 19 December the owner confirmed IS-DEC-026 and approved IS-DEC-027, IS-DEC-028, IS-DEC-029, IS-DEC-030, IS-DEC-031 and IS-DEC-032. On 21 December the owner approved IS-DEC-033, IS-DEC-034 and IS-DEC-035. Each approval is limited to its record.

- **IS-DEC-006 — ModePolicyArtifactRef:** mandatory independent immutable root; exact semantic policy pair resolved through Model A, an immutable version-locked catalog with one non-repointable artifact reference per exact pair. The InputSet captures the reference; recovery does not consult the current catalog. MOD-FB-004 is not amended.
- **IS-DEC-007 — ImmutableDependencyManifest:** embedded ordered direct-dependency manifest; canonical ordering by DependencyKey; parent hash covers the manifest; recursive closure is acyclic and complete; missing, mutable, unsupported or mismatched dependencies fail closed. No physical encoding or cryptographic algorithm is selected.
- **IS-DEC-008 — No-Dangling-Reference Retention:** every required immutable artifact and its transitive dependencies remain retrievable while any retained durable record depends on them. Garbage collection is blocked while any retained root reaches the artifact. Numeric retention periods and operational SLAs remain uncalibrated.
- **IS-DEC-009 — Initial-State Closure and Scheduler Operation Projection:** `InitialState` is closure-complete and reuses the established D.13.1–D.13.6 contracts; `InitialScheduledOperations` owns complete operation bodies, while ordinary and immediate Scheduler queues are ordered, disjoint reference projections.
- **IS-DEC-010 — Scheduler phase states and strict GENESIS.** Only the phase vocabulary and initial Scheduler values in §4.20 are approved.
- **IS-DEC-011 — Scheduler ordering.** Only the single-source rule in §4.20 is approved. Physical adapters remain open.
- **IS-DEC-012 — Five logical sources.** The two priorities derive from policy. The root, actor and operation own their respective ranks.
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

These approvals close IS-AUD-015, IS-AUD-016, IS-AUD-017 and IS-AUD-018 within their explicit scopes. They do not ratify the complete InputSet schema, MOD-FB-005, the command-stream contract, the full CLF-016 clauses, implementation or tests.

Decision records:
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

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged


### 4.21 IS-DEC-036 — equipped skills ready together

**Approved by the owner on 21 December 2026.** Under the standard automatic character policy, perform one independent `ACTION_ACTIVATION_CHECK` per distinct equipped occurrence admitted for evaluation at that decision point; each check yields zero or one activation request. Readiness alone grants no admission. Explicitly grouped or exclusive mechanics retain their pinned rules. Existing scheduled work is preserved. The decision settles check cardinality only. IS-DEC-040 resolves the scoped same-event equipped creation order separately. See the [dedicated decision record](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md). Implementation remains `not_started`; tests remain `not_executed`.

### 4.22 IS-DEC-037 — standard Pal basic attack scheduling

**Approved by the owner on 22 December 2026.** For the standard automatic `PAL_BASIC_ATTACK` policy, when an attack deadline is scheduled, `PalAttackScheduleState.ScheduledOperationId` directly references its single independent 1B `ACTION_ACTIVATION_CHECK`. The phase-1A availability verification is derived work and adds no independent readiness operation or durable step. Resolve the original check by combat, deployed Pal actor, local attack cycle, scheduling channel, applicable deadline and active generation, retaining the separate owner relation. Recompute availability from preserved progress under pinned rules; an APS change retains progress and cycle identity and invalidates the replaced deadline under IS-DEC-017/020. Preserve the existing operation and completed results on restore or retry, including no selection; verify pending work and the original request continuation under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute. Keep explicitly configured special mechanics and their original scheduling contracts intact. This decision adds no scheduler phase, field, slot priority, PAL_SKILL policy, cadence, target or combo mechanic. See [IS-DEC-037](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) and [matrix §8.10](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#810-standard-pal-basic-attack-scheduling). Implementation remains `not_started`; tests remain `not_executed`.

### 4.23 IS-DEC-038 — standard character basic attack scheduling

**Approved by the owner on 22 December 2026.** For standard automatic character `BASIC_ATTACK`, each scheduled attack deadline directly references one independent 1B `ACTION_ACTIVATION_CHECK`. Phase-1A availability verification is derived work and adds no independent operation or durable step. The schedule belongs to the executing character's individual attack state, with verifiable original producer identity and active deadline generation in the combat and scheduling channel (IS-DEC-017/035). Preserve accrued progress on APS changes, immediate first attack when the existing combat conditions are met, and suspension at zero APS (D.5.1–2). Under SCHED-006 and SCHED-011/012, a refused engagement does not consume acquired availability; re-evaluation follows the next admissible logical decision point with current eligibility checked, without reopening a closed phase or repeating an ordinary commitment at the same timestamp. Restore the original programmed operations, established outcomes and progress, including the information required for the fractional-interval accumulator, under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute; missing evidence follows existing fallback. The physical shape of the character schedule, the cycle identifier mechanism, exact re-evaluation delay and storage are open. IS-DEC-037 remains scoped to standard Pal attacks and its opening policy is unchanged. See [IS-DEC-038](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) and [matrix §8.11](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#811-standard-character-basic-attack-scheduling). Implementation remains `not_started`; tests remain `not_executed`.

### 4.24 IS-DEC-039 — standard class skill checks

**Approved by the owner on 22 December 2026.** Under the standard automatic `CLASS_SKILL` policy, perform one independent 1B `ACTION_ACTIVATION_CHECK` per distinct effective class-skill grant admitted for evaluation at that decision point. Each check selects zero or one activation request for its grant. Readiness alone grants no admission. Bind the executing actor, effective grant, applicable definition, versioned profile and original scheduling occurrence under the pinned combat configuration and IS-DEC-035. An evolution that replaces an earlier definition, awakening extensions, multiple impacts and associated effects do not independently create additional activation checks merely by existing. Preserve expressly grouped, exclusive or special mechanics and their actual scheduled work. No new priority or tie order among class skills is selected. Preserve original scheduled checks, established outcomes (including no selection), selected requests and verified order at restoration under IS-DEC-031/032/034/035, without renewed selection or duplication. New programming must follow the existing deterministic creation-order rules and SCHED-006. No extra class grant is authorized, and physical fields and special producer policies remain open. See [IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) and [matrix §8.12](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#812-standard-class-skill-checks). Implementation remains `not_started`; tests remain `not_executed`.

### 4.25 IS-DEC-040 — standard equipped skill creation order

**Approved by the owner on 26 December 2026.** For standard automatic `EQUIPPED_SKILL` checks of the same executing character admitted under IS-DEC-036 and created by the same scheduling event for the same deadline, use ascending original equipment-slot order as the explicit business rule for their relative creation order. Establish the original occurrences, membership and slot order under the pinned policy before assigning new `OperationId` and `OperationOrdinal` under IS-DEC-035. Preserve the established order of distinct scheduling events and all original ordinals. Keep the existing seven-component Scheduler order key and category precedence. The slot rule establishes relative creation order only within its scope and does not determine interleaving with unrelated allocations. Under SCHED-006 and IS-DEC-032, at most one ordinary commitment per executing actor and logical timestamp succeeds. Remaining requests follow existing revalidation and re-evaluation rules. Restore the original occurrence and slot evidence, original assignments and established outcomes and verified continuation without retrospective reordering. Preserve expressly grouped, exclusive and special mechanics and their pinned rules. Ambiguity outside the approved rule, including unresolved cross-producer interleaving, remains subject to specific arbitration under IS-DEC-035. No general slot-first execution priority, new ordering field, allocation sequence or eligibility is approved. See [IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) and [matrix §8.13](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#813-standard-equipped-skill-creation-order). Implementation remains `not_started`. Tests remain `not_executed`.

### 4.26 IS-DEC-041 — standard activation creation order

**Approved by the owner on 26 December 2026.** For newly created standard automatic independent `ACTION_ACTIVATION_CHECK` operations admitted by the same scheduling event, determine relative creation order across categories and executing actors by ascending logical deadline, then IS-DEC-033 category precedence (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), then stable candidate executor rank under IS-DEC-014 (the Pal itself, not its owner), then the applicable pinned producer-specific order. Apply IS-DEC-040 ascending original equipped slot for the same actor and deadline; residual ties such as multiple class grants require their own uniquely established rule. Establish complete admitted membership, original occurrences and unique relative order before any new `OperationId` or `OperationOrdinal` assignment under IS-DEC-035, preserving IS-DEC-024 atomic capacity checks. Preserve established order of distinct scheduling events and all original assignments. No fallback by memory order, container traversal, newly assigned identifiers or ordinals, future results or random draw. Restore original occurrences, order evidence, assignments and established outcomes without recreation or new allocation consumption. Only the four standard categories are covered; preserve special contracts and leave interleaving with other work using the shared allocation sequences and residual ambiguity subject to specific arbitration before ambiguous allocation. Keep the existing seven-component Scheduler execution key, IS-DEC-027/028 causal admission and FIFO, and SCHED-006 with IS-DEC-031/032/033 continuation. No new key, counter, phase, eligibility, timing or physical binding. See [IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) and [matrix §8.14](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#814-standard-activation-creation-order). Implementation remains `not_started`. Tests remain `not_executed`.

### 4.27 IS-DEC-042 — mixed operation creation order

**Approved by the owner on 26 December 2026.** For new independent operations of the seven reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments and pinned special contracts. Establish complete membership and all required precedence constraints before allocation, including original producer order and the IS-DEC-041 activation subsequence; require a unique pinned order within each kind where needed. Among occurrences whose required predecessors are already placed, choose the earliest logical deadline, then earliest applicable phase and subphase, repeating on the remaining occurrences. For equal deadlines and phase contexts where existing constraints leave a choice, use `COOLDOWN_READY_CHECK` before `RESOURCE_REGEN_TICK` in 1A and `ACTION_IMPACT` before `EFFECT_TICK` in 3. These conventions affect creation only; other unresolved collisions require specific arbitration. When one event emits both independent and immediate causal work with no pre-existing mixed precedence, assign shared `OperationId` values to independent work in the established order, then immediate causal work in approved admission order within the original atomic boundary. Preserve any mandated mixed order and require its unique pinned completion if partial. Do not compare causal operations using the independent execution key. Only independent operations consume `OperationOrdinal`; immediate causal admissions consume their chain-local `CausalAdmissionOrdinal` under IS-DEC-027/028, as well as `OperationId`. The four-sequence numeric and capacity rules of IS-DEC-023/024 do not prescribe an `OperationId` encoding or range. Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by memory order, traversal, newly assigned identifiers, future outcomes or RNG. Preserve existing failure contracts. Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation without renumbering, recreation or repeated consumption. Preserve the existing seven-component execution key, causal FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field. See [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md), [review](AUDIT_CLF-016_IS-AUD-020_MIXED_OPERATION_CREATION_REVIEW.md) and [matrix §8.15](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#815-mixed-operation-creation-order). Implementation remains `not_started`. Tests remain `not_executed`.

### 4.28 IS-DEC-043 — within-kind operation creation order

**Approved by the owner on 26 December 2026.** For actual new independent occurrences of the six reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve mandatory producer constraints, special mechanics, IS-DEC-041/042, original assignments and distinct event history. Verify complete original membership, producer occurrence, applicable scope, channel or slot and individual emission using the relevant evidence for each kind. A reference, a verified retry and a derived check add no new body. Do not split atomic work. Apply IS-DEC-042 to eligible occurrences. For residual same-kind ties require an explicit pinned relative emission order or a unique order reproducible from a pinned business rule and original facts. The rule must cover all competing producers. A local output position has meaning within its declared scope only. A unique choice needs no additional rank. Actor and root roles, identifier spelling, generation numbers, local counters, physical traversal, memory order, future outcomes, new allocations and random draws confer no implicit creation priority. Use a source position only when its ordering semantics are established by the applicable producer policy. Prove complete order before allocation. Missing, conflicting, cyclic or insufficient precedence prevents ambiguous allocation and requires specific resolution. Preserve applicable capacity checks, atomicity and recovery fallback. Verify original membership, order, assignments, outcomes and continuation without reallocation or sorting surviving work anew. Keep the existing seven-component execution key, causal admission and FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, phase, eligibility, timing, configuration priority list or global ratification. Concrete producer orders that cannot be derived remain open for separate arbitration. See [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md), [review](AUDIT_CLF-016_IS-AUD-020_WITHIN_KIND_CREATION_REVIEW.md) and [matrix §8.16](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#816-within-kind-operation-creation-order). Implementation remains `not_started`. Tests remain `not_executed`.

### 4.29 IS-DEC-044 — effect expiration creation order

**Approved by the owner on 26 December 2026.** For actual new independent `EFFECT_EXPIRATION` occurrences from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline phase-0 ties. Identify each logical expiry once by its original responsible occurrence, scheduling scope and deadline. Verify effect-owned versus independently expiring shield ownership under IS-DEC-017, establish complete original membership and bind the recipient before allocation. An effect-owned deadline uses `EffectGeneration`; an independent shield deadline uses its shield instance and `Generation`. Do not duplicate shared deadlines or collapse distinct owners by timestamp. Among remaining eligible tied expirations, use ascending stable recipient `ActorSortKey`. For one recipient, use the logical order of original source emissions establishing deadlines in that event under the pinned policy covering all competing effects and independent shields. For replacements use the emission scheduling the replacement. For multiple deadlines from one emission require its declared relative output order where needed. A local position alone cannot compare unrelated producers. No blanket effect-first or shield-first priority. Require complete order before any new `OperationId` or `OperationOrdinal` assignment. Missing required ranks or ambiguous, conflicting or cyclic evidence require specific resolution before allocation. Never infer creation priority from absorption order, application age, ID spelling, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Restore original assignments, order evidence, generations, outcomes and verified continuation without reranking survivors, recreation or new allocations on verified retry. Proven supersession prevents execution while missing generation evidence invalidates the verification path under IS-DEC-017. Preserve existing fallback, phase-0 execution, causal FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, duration, eligibility, absorption or lifecycle policy. See [IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md), [review](AUDIT_CLF-016_IS-AUD-020_EFFECT_EXPIRATION_CREATION_REVIEW.md) and [matrix §8.17](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#817-effect-expiration-creation-order). Implementation remains `not_started`. Engine tests remain `not_executed`.


### 4.30 IS-DEC-045 — cooldown readiness creation order

**Approved by the owner on 26 December 2026.** Cover actual new independent `COOLDOWN_READY_CHECK` operations from one scheduling event, including preparation where applicable. Preserve distinct event history, original assignments, special contracts and mandatory precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group and bind each scheduled occurrence to the holder and exact timer scope under IS-DEC-014/016/017. Count shared references once per actual operation. Retain independently scheduled charges and channels. Derived checks, references and verified retries produce no new allocation. This decision does not require independent scheduling for every timer. Among remaining eligible tied checks use ascending stable holder `ActorSortKey`. This explicit creation rule preserves all mandatory precedence and the execution key. For a holder whose entire same-event, same-deadline 1A cooldown cohort consists of standard individual equipped timers mapped one-to-one to distinct original equipment slots, use ascending original slot among eligible tied checks. Verify the cohort before allocation. Do not reclassify a mixed cohort as standard when some members leave the queue. This is a separate approved 1A rule. For shared groups, class timers, independent charges or channels, mixed cohorts and other cases, require a unique pinned logical order of the emissions establishing the deadlines across all competing sources for that holder. For replacement use the replacement emission. Use declared relative output order when one emission schedules several checks. Local indices alone cannot compare unrelated sources. No priority by lowest member slot or activation category. Prove complete membership and order before any new `OperationId` or `OperationOrdinal` assignment. Missing ranks, ambiguous, conflicting or cyclic precedence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Preserve original evidence, assignments, generations, readiness outcomes and continuation without reranking survivors, replaying reductions or consuming new allocations on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and existing phase and transaction boundaries. No new cooldown duration, charge policy, reduction semantics, eligibility, counter or physical field. See [IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) and [matrix §8.18](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#818-cooldown-readiness-creation-order). Concrete unresolved producer emissions and physical bindings remain open.


### 4.31 IS-DEC-046 — resource regeneration creation order

**Approved by the owner on 26 December 2026.** Cover actual new independent `RESOURCE_REGEN_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group. Bind each due occurrence to its holder, pool definition, exact slot where applicable, scheduling channel, producer, deadline and applicable generation. Count multiple references to one scheduled operation once. Keep independent emissions distinct even for one balance. Preserve atomic grouped work. Derived checks and verified retries consume no new allocation. Among remaining eligible tied ticks use ascending stable holder `ActorSortKey`. Reconsider eligibility after each logical selection. This explicit creation rule preserves mandatory predecessors and the execution key. Require a unique relative order for remaining competitors from the pinned policy governing the emissions that established the deadlines. Use the replacement emission for a replacement. A declared output position applies within its own scope. Require common evidence across competing pools, slots and channels. A unique choice needs no extra rank. No implicit priority follows from equipment position, slot spelling or resource category. Preserve original scheduling evidence independently of later gain. Apply suppression at the applicable evaluation boundary under the pinned contract. Preserve phase 0 expiry, existing balances and no catch-up under Sacred Hunter. Do not infer cancellation, suspension, a replacement, a new generation or a completed step from zero gain alone. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required ranks, ambiguous, conflicting or cyclic evidence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future gain or RNG. Preserve capacity checks and atomicity. Restore original evidence, assignments, applicable generations, committed outcomes, balances and exact continuation without reranking survivors, replaying credits or allocating again on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and transaction boundaries. No new cadence, pool topology, credit formula, suppression scheduling policy, counter or physical field. See [IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) and [matrix §8.19](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#819-resource-regeneration-creation-order). Concrete unresolved producer emissions and physical bindings remain open.


### 4.32 IS-DEC-047 — action impact creation order

**Approved by the owner on 26 December 2026.** Cover actual new independent `ACTION_IMPACT` occurrences from one scheduling event, including preparation where applicable. Preserve distinct event history, existing assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual same-deadline, same-phase and same-subphase impact ties. Establish the complete original group. Bind each independent impact to its original action, actual root, executor, occurrence, deadline and applicable emission, channel or projectile evidence. Respect existing identity allocation boundaries. Count references to the same body once. Keep independent projectiles distinct. Preserve atomic target batches and components. References, verified retries and immediate causal reactions add no independent impact allocation. Among remaining eligible tied impacts compare `ActionPriority`, `RootActionSequence`, then executor `ActorSortKey` in the same direction as the pinned execution comparator. This explicitly adopts these existing ranks for creation within scope. Require verifiable original ranks independent of the allocations being decided. Reconsider eligibility after each logical selection and preserve mandatory predecessors. For remaining ties require the unique order of original emissions under the pinned producer policy. Use declared relative projectile or output order within its defined scope. A mandatory sequence constrains eligibility from the outset. A tie-break applies only among eligible competitors. Across actions or channels sharing all ranks require common evidence. A unique choice needs no additional rank. Never infer precedence from a local index across unrelated producers. Preserve target selection and internal order under the applicable contract. Keep atomic AoE intact, close immediate reactions in causal FIFO before the next independent impact, then recheck eligibility, cancellation and terminal state. Preserve phase closure, snapshots and existing RNG decision identities. No new targeting, retargeting or proc rule. Verify complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, conflicting, ambiguous, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, commitment ordinal, physical traversal, future target, hit, damage, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, committed outcomes, action progress, causal chain and exact independent continuation without reranking survivors, replaying consequences or allocating again on verified retry. Preserve the seven-component execution key, fallback, SCHED-006 through SCHED-016 and transaction boundaries. No new counter, physical field, impact timing or general producer priority. See [IS-DEC-047](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-047_ACTION_IMPACT_CREATION_ORDER_APPROVED.md) and [matrix §8.20](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#820-action-impact-creation-order). Concrete unresolved producer emissions and physical bindings remain open.


### 4.33 IS-DEC-048 — periodic effect tick creation order

**Approved by the owner on 26 December 2026.** Cover actual new independent `EFFECT_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual same-deadline, same-phase and same-subphase tick ties. Establish the complete original group. Bind each due occurrence to the combat, effect instance, tick channel, source actor, applicable root or proven autonomy, deadline, generation and original emission. Keep independent instances and channels distinct. Count references to one scheduled body once. Preserve atomic batches. Existing schedules, verified retries and immediate causal work add no independent tick allocation. Compare `ActionPriority`, `RootActionSequence`, then source `ActorSortKey` in the direction of the pinned execution comparator. Explicitly adopt IS-DEC-013 for creation within this scope. Once prior ranks tie, a present root precedes a legitimately absent root. Two proven absences continue to the source rank. Require a defined priority even for autonomous work. Missing required evidence never establishes autonomy. Validate all required ranks independently of the allocations being decided and reconsider eligibility after each logical selection. Require a unique pinned order covering the original emissions that established competing deadlines across instances and channels. Use the replacement emission for a replacement. A mandatory sequence limits eligibility from the outset. A declared tie-break applies only among eligible competitors within its scope. A unique choice needs no additional rank. No implicit priority by recipient, healing versus damage, age, channel label or local committed tick count. Preserve tick phase on refresh by default. Apply restart or coupled invalidation only under the explicit pinned policy. Retain unaffected work and original assignments. Treat only actual newly scheduled replacements as new occurrences. At resolution verify generation, half-open lifetime, persistence, cancellation and remaining eligibility. Preserve atomic target batches and finish admitted immediate reactions in causal FIFO before rechecking the next independent operation. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, ambiguous, conflicting, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcome, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, phase anchor or lossless equivalent, applicable generations, last committed channel ordinal or absence, next due work or justified absence, outcomes, causal chain and exact independent continuation. Never rerank survivors, replay credits or damage, advance a committed tick twice or allocate again on verified retry. Preserve the seven-component key, fallback, SCHED-006 through SCHED-016 and transaction boundaries. No new cadence, restart, persistence, targeting, stacking, counter or physical field policy. See [IS-DEC-048](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-048_EFFECT_TICK_CREATION_ORDER_APPROVED.md) and [matrix §8.21](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#821-periodic-effect-tick-creation-order). Concrete unresolved producer emissions and physical bindings remain open.


### 4.34 IS-DEC-049 — combat lifecycle check creation order

**Approved by the owner on 26 December 2026.** Cover actual new independent `COMBAT_LIFECYCLE_CHECK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline, equal-phase and equal-subphase lifecycle ties. Establish the complete original group. Bind each check to its combat, original producer, policy version, purpose, occurrence, deadline, individual subject and applicable incarnation or explicit global scope, and supported root role. Keep distinct checks separate. Count references to the same body once. Preserve atomic batches. Derived predicates, internal transitions, causal admission, finalization steps and verified retries create no implicit independent check. Compare `ActionPriority`, `RootActionSequence`, then subject `ActorSortKey` in the pinned execution direction. Explicitly adopt IS-DEC-013 for creation within scope. Compare present ranks before legitimately absent ranks only after earlier ties. Two legitimate absences continue to the next dimension. Autonomous system checks have no root. Global checks have no subject. Require a defined priority and validate all roles before allocation. Missing evidence never proves global scope or autonomy. Unmapped variants require separate resolution. Reconsider eligibility after each logical selection. For remaining ties, including multiple checks for one subject or multiple global checks, require a unique pinned order of original emissions covering all competing producers. Mandatory sequences constrain eligibility from the outset. Local output order applies only within its declared scope. A unique choice needs no extra rank. No blanket individual-first or global-first priority applies across different priorities or mandatory constraints. Preserve death prevention, causal FIFO and closure, once-only transitions, pending death finalization and the instance policy before terminal confirmation. A dependent survival evaluation must observe all required death transitions. Verify actual execution eligibility and the unchanged Scheduler key satisfy dependencies. If they cannot, require explicit resolution before allocation. Never infer a winner from creation order. Preserve the terminal stop on unstarted independent offense, CLF-006 sequence, cancellation, effect persistence and mode boundaries. Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required evidence, ambiguous, conflicting, cyclic or circular dependencies require resolution before allocation. No fallback by identifier, collection traversal, actor side, future death, result, RNG or newly allocated value. Preserve capacity checks, shared identity rules and atomicity. Restore original evidence, assignments, outcomes, transition history, causal chain and exact independent or finalization continuation at the applicable durable boundary. Preserve committed snapshots and results. Never rerank survivors, replay death events, reopen combat or allocate again on verified retry. Preserve fallback, phase progress, seven-component execution key and transaction boundaries. No new operation cardinality, phase, death policy, winner rule, counter or physical field. See [IS-DEC-049](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-049_COMBAT_LIFECYCLE_CHECK_CREATION_ORDER_APPROVED.md) and [matrix §8.22](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#822-combat-lifecycle-check-creation-order). Concrete unresolved producer emissions and physical bindings remain open.


### 4.35 IS-DEC-050 — multiple class-grant creation order

**Approved by the owner on 28 December 2026.** See [IS-DEC-050](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-050_CLASS_GRANT_CREATION_ORDER_APPROVED.md) and [matrix §8.23](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#823-multiple-class-grant-creation-order).

1. **A — Scope and original membership.** Apply only to actual new standard automatic independent CLASS_SKILL checks of one scheduling event, for the same executor, deadline and applicable 1B context, when IS-DEC-041/042 and mandatory producer precedence leave a residual choice. Establish the complete original admitted cohort and bind each distinct effective grant to its original source occurrence, definition and versioned profile. Preserve prior assignments, distinct event history and IS-DEC-039 cardinality. A repeated reference is one check. No implicit grant arises from an ancestor, replaced version, awakening, passive, multiple impacts, target count or Pal-owned skill. Preserve an explicitly grouped or exclusive mechanic.
2. **B — Relative priority.** Require the pinned effective producer policy to declare a unique strict relative creation priority for competing grant occurrences across all their sources. A policy may derive it from a validated ordered grant sequence or an explicit rank with lower values first, provided the ordering semantics and scope are declared and all competing positions are unique. Preserve earlier IS-DEC-041 comparisons and mandatory predecessors. Reconsider eligible choices after each logical placement. A unique choice needs no additional rank; local list positions cannot compare distinct sources unless a common normative ordering is established. Select no concrete grant ranking, new priority value or persistent field.
3. **C — Evidence and failure.** Verify the complete cohort and all applicable order evidence from frozen facts before new OperationId or OperationOrdinal assignment. Missing, ambiguous, conflicting, cyclic or circular evidence requires resolution before allocation. No default priority for base, ascension or fusion origin, grant identifier spelling, level, physical order, current availability of survivors, future result, RNG or newly assigned value. Preserve IS-DEC-024 capacity checks, shared allocation under IS-DEC-042 and original atomic boundaries.
4. **D — Execution.** Preserve the seven-component Scheduler key, the actual pinned ActionPriority and IS-DEC-033/034 processing and selection contracts. Creation priority applies to residual creation order only. It can affect execution through existing ordinals when preceding execution ranks tie. Any required execution precedence must be satisfied by the actual key and eligibility dependencies; resolve incompatibility before allocation. No new selection entitlement or override of SCHED-006. Each check selects zero or one request, and the original selected requests in 1C are revalidated in verified order. A rejection is resolved according to existing rules without reselection.
5. **E — Recovery.** Recover the complete original cohort, grant bindings, pinned relative order, assignments, established outcomes and selected requests at the durable boundary. Preserve applicable generation checks, phase progress, commitment evidence and continuation under IS-DEC-031/032/034/035. A verified retry returns the prior outcome and consumes no new identity, ordinal, request or commitment. Never rerank survivors or reopen 1B. Apply existing fallback if proof is incomplete.
6. **F — Limits.** No new class grant or concrete class priority, forced singleton or multi-grant policy, prerequisite, timing, slot, phase, counter, physical schema, gameplay mechanic or mode change. Keep future ascension/fusion eligibility and special producer paths, including PAL_SKILL, under separate review. Preserve all earlier owner decisions. IS-AUD-019 remains open and IS-AUD-020 partially resolved pending concrete producer evidence.

## IS-DEC-051 — PAL_SKILL producer contract (approved 28 December 2026)

## Approved owner decision — IS-DEC-051 (28 December 2026)

The owner approved dispositions A–G. The decision record is [IS-DEC-051](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-051_PAL_SKILL_PRODUCER_ADMISSION_SCHEDULING_RECOVERY_APPROVED.md).

The approved scope requires: (A) complete Pal/owner/instance/definition/profile identity and immutable producer bindings; (B) verifiable original timer, threshold or owner-event trigger evidence without invented defaults; (C) explicit route and operation-body cardinality; (D) preservation of D.9.6 simultaneity subject to SCHED-006 per-executor ordinary commitment limits; (E) explicit mixed-order and allocation evidence without a default fifth rank; (F) preservation of source, lineage, target, snapshots, generations, RNG, atomicity and lifecycle boundaries; and (G) exact recovery of trigger progress, consumed events, cooldowns, emissions, assignments, selections, outcomes, commitments and continuation.

No concrete skill priority, new skill, quota exemption, timing value, Scheduler rank/key change, physical field, transaction boundary or global CLF-016 ratification is approved. IS-AUD-019 adapters and concrete producer policies remain open.

## IS-DEC-052 — CACTUS_BABY audit result

[IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md) resolves the source, counting boundary and output for this variant. The [technical trace](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace) documents the exact-once counter and the missing producer evidence. No independent Scheduler operation is created. IS-AUD-020 remains partially resolved and IS-AUD-019 remains open.

## IS-DEC-053 — CACTUS_BABY hit eligibility (approved)

[IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md). For CACTUS_BABY, an otherwise eligible confirmed hit counts even if fully absorbed by a shield, under ordinary damage immunity, or with zero effective HP damage. Evaded, invalidated and absolutely invulnerable blocked impacts do not count. No implicit protection bypass. Preserve IS-DEC-052 parent cardinality, same-impact dependent delivery, consumption and recovery. See the [technical trace](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace). Concrete profile, original occurrence, damage configuration, remaining producer ordering and IS-AUD-019 adapters remain open.
