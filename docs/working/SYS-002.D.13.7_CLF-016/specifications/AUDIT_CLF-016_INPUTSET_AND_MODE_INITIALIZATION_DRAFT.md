# SYS-002.D.13.7 — CLF-016
## Audit 05 — Immutable InputSet and Mode-Specific Initialization Payloads

**Audit ID:** CLF-016-IS-AUD-001  
**Audit version:** 0.4  
**Reference date:** 17 December 2026  
**Status:** under_audit  
**Owner approval:** partial — CLF-016-IS-DEC-001 through IS-DEC-005 approved 17 December 2026; remaining findings and recommendations pending  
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
- Physical database, binary encoding, storage provider, cryptographic algorithm, compression, encryption or retention durations.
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

The CLF-016 data-schema draft's `CommittedRandomDecisionRecord` currently types its `DecisionKey` field as `StableDecisionKey`, but does not define that type or establish its equivalence to the canonical GDD key.

**Required correction:** reuse `CombatRandomDecisionKey` for the durable ledger's logical decision key, or explicitly define `StableDecisionKey` as an exact alias with identical fields and semantics. No second decision-key model may be introduced.

The following identities must remain distinct:

- `DecisionKey`: identifies the logical RNG decision and guarantees same-key/same-outcome behavior.
- `DecisionId`: identifies the durable decision record.
- `DecisionOrdinal`: distinguishes logical decisions within the decision-key contract.
- `DecisionLedgerOrdinal`: orders committed records in the durable ledger.

The mapping and uniqueness constraints must be explicit before the RNG ledger schema is approved. In particular, one logical decision key must map idempotently to one durable DecisionId/result; a conflicting result under the same key is an integrity conflict. The allocation scope of DecisionOrdinal must be deterministic and independent of diagnostics, callback order and Unity iteration. A global mutable draw index must not become an alternative source of decision identity.

**Disposition:** approved by CLF-016-IS-DEC-005. The CLF-016 schema draft must use the canonical `CombatRandomDecisionKey` directly.

## 5. Recommended architecture

Adopt a generic immutable InputSet with one optional, strictly typed mode-initialization envelope. Keep generic engine state separate from mode-specific orchestration metadata.

The recommended logical schema and cross-record invariants are recorded in:

**PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md**

The proposal remains non-normative pending explicit owner approval.

## 6. Family Brawl integration boundary

If the generic contract is approved, MOD-FB-005 should map as follows:

- DailyConfrontationId, LaneSequenceId, roster reference and the two participant bindings belong in the mode-specific payload.
- ParticipantId and FamilyQueueId remain mode identities; they are not generic combat actor identities.
- ActorId and TeamId in each binding must resolve to the generic initial actor registry and match it exactly.
- ParticipantStateRevision, ConsecutiveWins and DerivedTier are immutable captured values; recovery must not refresh them from MOD-FB-004.
- The actual starting HP and all generic combat resources belong to the generic initial actor/resource state, not to a second mode-specific copy.
- Pal actors, Pal schedules and owner references remain in the generic combat initial state; a Pal is not a Family Brawl participant binding.
- ModePolicyId / ModePolicyVersion are authoritative in the InputSet version envelope and must match the pinned daily confrontation. They are not duplicated in the mode payload.
- The complete mode wrapper and body are included in InputSetHash.

This audit does not resolve HP carry-over provenance or the D.7 Pal owner-ATK snapshot bridge.

## 7. Owner decisions required

The owner has approved the following decision records without reservation:

- `CLF-016-IS-DEC-001`: InputSet identity, CombatId reuse and VersionEnvelope semantic equality.
- `CLF-016-IS-DEC-002`: ConfigurationSnapshotRef logical reference contract, content-hash equality and deterministic dependency-closure requirement.
- `CLF-016-IS-DEC-003`: immutable CombatSeed and DecisionLedgerId capture in CombatRandomContext.
- `CLF-016-IS-DEC-004`: durable RNG ledger separation and exact GENESIS ledger identity/cursor binding.
- `CLF-016-IS-DEC-005`: canonical CombatRandomDecisionKey reuse, identity separation and idempotency.

The following decisions remain pending before the complete proposed InputSet schema can become normative:

1. Approve or amend the complete generic InputSet logical record and its required deterministic-input coverage.
2. Determine whether the immutable ModePolicy artifact belongs to the configuration dependency closure or is separately pinned.
3. Approve the exact dependency-manifest schema/serialization and the operational retention guarantee for the configuration snapshot and its dependencies.
4. Approve a single optional mode-initialization envelope, with each mode policy declaring whether it is required, optional or forbidden.
5. Approve the complete InputSet hash preimage and global integrity boundary; the configuration-reference metadata/content-hash boundary is approved, but the complete InputSet canonicalization contract remains pending.
6. Approve any use of the immutable typed-payload reference by MOD-FB-005; the current decisions do not approve MOD-FB-005.
7. Decide the pre-RUNNING invalid-input disposition and confirm the proposed GENESIS preparation status.
8. Approve or amend the common typed-payload body field naming.
9. Approve the command-stream schema-version boundary: immutable stream-envelope version plus explicit per-command payload type/schema version.
10. Approve the exact initial command cursor rule if a command can be accepted before GENESIS.
11. Approve the exact initial scheduler phase/cursor and command-stream cursor boundary at GENESIS.
12. Approve the exact command-stream header and per-command payload envelope, including how schema and canonicalization versions are published and retained.

The empty GENESIS RNG-ledger prefix integrity representation and the new CombatSeed generation policy are explicitly retained as open sub-decisions by IS-DEC-003/004; they are not implicit defaults.
 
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
| IS-AUD-001 to IS-AUD-011 | recorded; owner review pending |\n| IS-AUD-012 to IS-AUD-014 | approved within IS-DEC-002 to IS-DEC-005; bounded sub-decisions remain open |
| InputSet identity/version-envelope subset | approved by CLF-016-IS-DEC-001 |\n| ConfigurationSnapshotRef and RNG context/ledger/key subsets | approved by CLF-016-IS-DEC-002 to IS-DEC-005 |
| Remaining proposed InputSet contract | draft; owner review pending |
| MOD-FB-005 | proposed; not approved |
| Implementation | not_started |
| Tests | not_executed |
| Canonical GDD v1.3.0 | unchanged |
| Branch main | unchanged |
