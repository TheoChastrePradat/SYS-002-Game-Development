# Proposal — MOD-FB-005
## Family Brawl combat initialization payload and participant-to-actor binding

**Proposal ID:** MOD-FB-005  
**Status:** proposed_for_owner_review  
**Approval:** pending  
**Proposal date:** 17 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

> This document is a technical proposal. It is not normative until explicitly approved by the owner. It proposes a mode-specific payload within the immutable initial `InputSet`; it does not amend the CLF-016 `CombatCheckpoint` record or the canonical GDD v1.3.0.

## 1. Objective

Define the deterministic boundary between the Family Brawl daily/lane orchestrator and the creation of one duel-scoped `CombatInstance`, preserving the identity of the complete lane sequence and the family queue from which each participant was selected.

The contract must preserve, in the immutable initial inputs of each duel:

- the daily confrontation and lane sequence to which the duel belongs;
- the exact immutable participant-roster snapshot used by the daily confrontation;
- the two selected Family Brawl participants;
- the explicit mapping from each stable cross-duel `ParticipantId` to the new combat's runtime player `ActorId`;
- the exact daily-state revision, consecutive-win count and derived tier used to compile that duel's Family Brawl modifiers.

The payload is a read-only record of the inputs used to create one combat. It is not the authoritative store of the daily streak, queue state or participant profile.

## 2. Existing approved constraints and dependencies

### 2.1 MOD-FB-004

MOD-FB-004 establishes:

- `FamilyBrawlDailyConfrontation` owns the daily scope, pinned `ModePolicyId` / `ModePolicyVersion`, and immutable `ParticipantRosterSnapshotRef`;
- `FamilyBrawlParticipantDailyState` is keyed by `(DailyConfrontationId, LaneSequenceId, ParticipantId)` and owns `ConsecutiveWins` plus `StateRevision`;
- the active tier is derived from the count and pinned mode policy;
- a newly reached tier affects only a subsequently created `CombatInstance`;
- the first duel is admitted only from `READY`, with the first durable admission coupled atomically to `READY → IN_PROGRESS` under FB-DEC-07;
- subsequent duels are admitted only while `IN_PROGRESS`; `COMPLETED` forbids new duel admissions;
- a committed `CombatResult` is applied to the lane state exactly once, without mutating that result.

MOD-FB-004 does not approve the concrete location or schema of the immutable per-combat input reference, nor the durable `ParticipantId` to `ActorId` mapping.

### 2.2 CLF-016

The existing CLF-016 contracts establish:

- `CombatCheckpoint.DeterministicInputReference` references `InputSetId`, `InputSetHash`, `InputSetSchemaVersion` and `CommandStreamId`;
- `InputSetHash` binds the immutable initial inputs, including the seed, initial state, configuration, initial operations and command-stream identity;
- a `GENESIS` checkpoint has no prior durable commit and an empty journal position;
- recovery must use the exact immutable initial inputs and compatible versions; it must not approximate or reconstruct missing inputs from mutable current state;
- `VersionEnvelope` carries `ModePolicyId`, `ModePolicyVersion`, ruleset, configuration, event-ordering and RNG versions.

The internal typed schema of the referenced `InputSet`, including a Family-Brawl-specific initialization payload, is not yet defined by the current CLF-016 data-schema draft.

### 2.3 Actor and Pal identity

D.13.1 distinguishes:

- `ActorId`: an actor's identity within one `CombatInstance`;
- `OwnerActorId`: the primary combatant that owns a dependent actor, such as a Pal;
- `SourceEntityId`: the persistent source entity from which a combat actor was constructed.

D.13.6 requires each deployed Pal to have its own combat-scoped `ActorId` and to reference its owner through `OwnerActorId`. A Pal is not a separate Family Brawl participant.

Consequently, a stable Family Brawl `ParticipantId` must not be substituted for a runtime `ActorId`, `OwnerActorId` or `SourceEntityId`.

### 2.4 HP carry-over

FB-DEC-03 approves carry-over of the winner's remaining HP into their next duel in the same lane sequence. The generic initial actor state in the `InputSet` must therefore contain the actual starting HP used by the new combat.

The provenance path from the previous committed duel result to that initial HP value remains open pending the FB-AUD-002 / `CombatResult` audit. MOD-FB-005 does not invent a `CombatResult` field or a terminal-snapshot lookup contract.

## 3. Scope and non-goals

This proposal covers only the Family Brawl-specific initialization context for one newly created duel.

It does not:

- make the daily streak state authoritative inside a `CombatInstance`;
- add fields to `CombatCheckpoint`, `TerminalStateSnapshot`, `FinalizationCandidate` or `CombatResult`;
- change the approved `DeterministicInputReference` shape;
- prescribe a physical database, table, serialization format or storage technology;
- define queue scheduling cadence, queue-head selection, temporary unavailability or pairing ordinals;
- resolve lane reassignment or no-winner outcomes;
- resolve the source provenance of carried HP;
- define the D.7 Pal owner-ATK snapshot bridge (a separate integration contract);
- change the canonical GDD v1.3.0 or authorize implementation.

## 4. Proposed placement in the immutable initial InputSet

The proposed extension is a mode-specific typed payload inside the immutable `InputSet` already referenced by CLF-016.

```text
InputSet
├── Existing deterministic initial inputs
│   ├── Seed
│   ├── InitialState
│   ├── Configuration
│   └── InitialOperations
└── ModeInitializationInputs: StrictVersionedTypedPayload
    ├── PayloadType
    ├── PayloadSchemaVersion
    └── PayloadBody: FamilyBrawlCombatInitializationPayload
```

This is a proposed logical extension of the currently referenced `InputSet`; it is not a new field in `CombatCheckpoint`. The `CommandStreamId` is owned by the generic InputSet and is repeated exactly in `DeterministicInputReference` for lookup and verification. It is not duplicated as a Family Brawl payload field.

The version dimensions remain distinct:

| Version / identity | Responsibility |
|---|---|
| `InputSetSchemaVersion` | Schema of the complete immutable input set |
| `PayloadType` | Identifies the mode-initialization payload family |
| `PayloadSchemaVersion` | Schema of the Family Brawl initialization payload |
| `VersionEnvelope.ModePolicyId` / `ModePolicyVersion` | Identifies the gameplay policy used to interpret the payload |
| `ConfigurationVersion` / `ConfigurationHash` | Identifies the frozen combat configuration |

The payload MUST NOT duplicate `ModePolicyId` or `ModePolicyVersion`. The InputSet's `VersionEnvelope` is authoritative for those values and MUST match the policy pinned by the referenced `FamilyBrawlDailyConfrontation`. The corresponding semantic fields in `CombatCheckpoint.VersionEnvelope` MUST match the InputSet; the two record-schema versions remain independent.

The immutable `InputSetHash` MUST cover the complete `ModeInitializationInputs` wrapper, its type and schema version, the full Family Brawl payload, the roster reference, the participant bindings and the generic initial actor states. A change to any of these values produces a different input-set hash.

The name `ModeInitializationInputs` and its placement inside `InputSet` are proposed. They require a contract-level compatibility review against CLF-016 before approval. The strict envelope and `PayloadBody` field naming follow the candidate generic contract in `PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md`; both proposals remain non-normative.

## 5. Proposed logical payload

### 5.1 `FamilyBrawlCombatInitializationPayload`

```text
FamilyBrawlCombatInitializationPayload
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── ParticipantRosterSnapshotRef: ImmutableTypedPayloadReference
└── ActiveDuelParticipants: OrderedCollection<FamilyBrawlParticipantCombatBinding>
```

Constraints:

1. `DailyConfrontationId` MUST identify the exact daily scope whose state is being consumed.
2. `LaneSequenceId` MUST identify one complete lane sequence containing both opposing family queues. Both participants in a duel share this `LaneSequenceId`; it is not a family-queue identifier.
3. `ParticipantRosterSnapshotRef` MUST resolve to the exact immutable roster snapshot pinned by `FamilyBrawlDailyConfrontation`; it must not point to a refreshed or silently substituted roster. That snapshot MUST unambiguously resolve each participant's lane and family-queue membership.

The roster reference uses a distinct immutable typed-payload reference, not CLF-016 `ImmutableInputReference`. The latter identifies a combat InputSet and includes `CommandStreamId`; it is not a general-purpose reference to arbitrary mode snapshots. The proposed roster reference carries `PayloadId`, `PayloadType`, `PayloadSchemaVersion`, `CanonicalizationVersion`, `PayloadHash` and a resolvable `PayloadReference`. Its final shared type definition is proposed in `PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md` and remains pending owner approval.
4. `ActiveDuelParticipants` MUST contain exactly two entries for the approved 1v1 model.
5. The two entries MUST have distinct `ParticipantId` values, distinct `ActorId` values and distinct `FamilyQueueId` values.
6. Both participants MUST belong to the referenced daily confrontation and the same `LaneSequenceId`.
7. Their two `FamilyQueueId` values MUST resolve to the two opposing family queues contained in that lane sequence; each participant MUST be selected from their own queue.
8. The two mapped player actors MUST belong to opposing `TeamId` values in the generic initial actor registry.
9. The ordered collection MUST use the canonical ordering rule defined by `PayloadSchemaVersion`. Ordering is for deterministic representation only; it does not choose the winner or change team assignment.

**Approved lane identity:** FB-DEC-06 establishes that `LaneSequenceId` identifies the complete lane and is shared by its two opposing queues. Each queue has its own distinct `FamilyQueueId`. The exact physical representation of queue membership in the pinned roster remains a schema detail; this proposal captures the resolved queue identity on each participant binding. FB-DEC-06 does not approve MOD-FB-005 in its entirety.

### 5.2 `FamilyBrawlParticipantCombatBinding`

```text
FamilyBrawlParticipantCombatBinding
├── ParticipantId: OpaqueId
├── FamilyQueueId: OpaqueId
├── ActorId: OpaqueId
├── TeamId: OpaqueId
├── ParticipantStateRevision: PositiveInteger
├── ConsecutiveWins: NonNegativeInteger
└── DerivedTier: NONE | TIER_1 | TIER_2 | TIER_3 | TIER_4
```

Field semantics:

| Field | Meaning |
|---|---|
| `ParticipantId` | Stable Family Brawl participant identity across duels |
| `FamilyQueueId` | Identity of the participant's own family queue within this `DailyConfrontationId` / `LaneSequenceId`; must resolve through the pinned roster snapshot |
| `ActorId` | Runtime primary-combatant identity in this one `CombatId` |
| `TeamId` | Combat team assigned to the mapped actor; must match the actor registry |
| `ParticipantStateRevision` | Exact `FamilyBrawlParticipantDailyState.StateRevision` read for this duel |
| `ConsecutiveWins` | Exact counter value read from the same participant-state record |
| `DerivedTier` | Immutable assertion of the tier derived from the counter and pinned mode policy |

The payload deliberately does not contain a second mutable copy of the daily state. The daily orchestrator remains authoritative; this binding records the exact values consumed by one combat. The two active bindings MUST carry distinct `FamilyQueueId` values that resolve to the two opposing queues in the shared `LaneSequenceId`. `FamilyQueueId` does not replace `LaneSequenceId` in the MOD-FB-004 daily-state key or result-application scope.

### 5.3 Tier derivation

The payload's `DerivedTier` MUST be validated against the pinned `ModePolicyVersion` and the approved FB-DEC-05 calibration:

| Consecutive wins | Derived tier | ATK/DEF reduction |
|---:|---|---:|
| 0–2 | `NONE` | 0% |
| 3–4 | `TIER_1` | 15% |
| 5–6 | `TIER_2` | 25% |
| 7–9 | `TIER_3` | 50% |
| 10+ | `TIER_4` | 80% |

`DerivedTier` is a captured derivation result, not an independent authority. If it does not equal the tier computed from `ConsecutiveWins` under the pinned policy version, the initialization payload is invalid. The tier's ATK/DEF magnitudes continue to be compiled under MOD-FB-001/002/003; they are not independently authored in this payload.

## 6. Participant-to-actor binding rules

### 6.1 Identity separation

1. `ParticipantId` is stable across duels within the Family Brawl daily scope.
2. `ActorId` is unique within one `CombatId` and identifies the primary combatant actor in that instance.
3. A new duel receives new combat-scoped actor identities; the same participant may therefore map to a different `ActorId` in a later duel.
4. `ParticipantId` MUST NOT be derived from, substituted for, or stored as `ActorId`.
5. `ParticipantId` MUST NOT be inferred from `SourceEntityId`.
6. The mapping MUST be explicit in the immutable payload; recovery must not reconstruct it by querying a live participant directory.

### 6.2 Actor-registry validation

For each participant binding:

- `ActorId` MUST resolve to exactly one actor in the same `CombatId`'s generic initial actor registry.
- The resolved actor MUST have `ActorKind = PRIMARY_COMBATANT`.
- The resolved actor's `TeamId` MUST equal the binding's `TeamId`.
- No two participant bindings may resolve to the same actor.
- The two participant actors MUST be on opposing teams.
- The mapped actors MUST be the exact two participants selected by the lane orchestrator from the pinned roster snapshot.

The payload is invalid if an actor is missing, duplicated, of the wrong actor kind, assigned to the wrong team, or inconsistent with the roster snapshot.

### 6.3 Pal ownership

Pals remain separate `PAL_ACTOR` records with their own combat-scoped `ActorId`. Their `OwnerActorId` MUST reference the mapped primary-combatant `ActorId` of the participant who deployed them.

A Pal:

- MUST NOT appear as an entry in `ActiveDuelParticipants`;
- MUST NOT receive a Family Brawl `ParticipantId` through this contract;
- MUST NOT use its persistent source identity as a runtime actor identity;
- MUST retain its own Pal statistics and Pal offensive snapshot under D.13.6.

This binding makes ownership resolvable without changing the existing actor contracts. It does not define the separate D.7 owner-ATK snapshot bridge.

## 7. Proposed initialization sequence

The lane orchestrator and combat-creation boundary MUST perform the following logical sequence.

1. **Validate daily scope.** Confirm that the `FamilyBrawlDailyConfrontation` passed the approved initialization gate. The first duel requires `LifecycleStatus = READY`; every subsequent duel requires `LifecycleStatus = IN_PROGRESS`. FB-DEC-07 defines the first-admission transition and later-duel gate. No duel may be admitted while `INITIALIZING` or `COMPLETED`.
2. **Resolve pinned roster.** Load and verify the exact `ParticipantRosterSnapshotRef` already pinned by the daily scope.
3. **Resolve current pairing.** Confirm that the selected two participants are eligible under the approved lane policy and are present in the pinned roster. Queue selection and scheduler ordering remain governed by FB-AUD-001, not this proposal.
4. **Read daily states consistently.** Read both participants' `FamilyBrawlParticipantDailyState` records from the same `DailyConfrontationId` and shared `LaneSequenceId` under one logically consistent read boundary. Their distinct `FamilyQueueId` values are resolved from the pinned roster snapshot; queue identity does not alter the participant-state key. Do not combine values from opposite sides of a committed lane transition.
5. **Validate revisions.** Capture each record's `StateRevision` and `ConsecutiveWins`. Before publishing the combat inputs, verify that both revisions still match the records from which the payload was built. If either changed, discard the uncommitted candidate and rebuild from the current state.
6. **Derive tiers.** Derive each participant's `DerivedTier` using the daily scope's pinned `ModePolicyVersion`. Do not read or infer a tier from a previously compiled `CombatInstance`.
7. **Build actor registry.** Construct the two primary combatant actors and assign their combat-scoped `ActorId` values. Construct any deployed Pal actors separately, with `OwnerActorId` pointing to the appropriate primary actor.
8. **Build generic initial state.** Capture the exact initial state of every actor, including the actual starting HP and all other initial resources, in the generic immutable `InputSet`. This proposal does not define persistence rules for resources other than the already approved HP carry-over rule.
9. **Build mode payload.** Create `FamilyBrawlCombatInitializationPayload` with the exact daily scope, roster reference, shared lane sequence and two participant bindings, each carrying its own `FamilyQueueId`.
10. **Canonicalize and hash.** Canonicalize the complete `InputSet` under its declared schema/canonicalization rules and compute `InputSetHash`. No mode payload field or actor-state field may be excluded from this hash.
11. **Publish genesis reference.** Persist the immutable `InputSet` and create/publish the initial `CombatCheckpoint` at `CaptureBoundary = GENESIS`, with `JournalPosition = EMPTY` and `DeterministicInputReference` referencing the exact `InputSetId`, `InputSetHash`, `InputSetSchemaVersion` and `CommandStreamId`.
12. **Admit combat.** Only after the input set and genesis reference are durable and verified may the combat proceed to execution under the applicable CLF-016 lifecycle contract. For the first duel, durable combat admission and the daily transition `READY → IN_PROGRESS` MUST succeed as one logical atomic and idempotent boundary under FB-DEC-07. For later duels, the daily scope MUST already be `IN_PROGRESS`.

This sequence does not increment a streak, mutate a queue, consume a committed result or change the daily participant records. Those mutations remain governed exclusively by MOD-FB-004.

## 8. Deterministic recovery and replay

1. Recovery MUST load the exact `InputSet` identified by `DeterministicInputReference`.
2. Recovery MUST verify `InputSetHash`, `InputSetSchemaVersion`, `PayloadType`, `PayloadSchemaVersion`, `ModePolicyId`, `ModePolicyVersion` and all referenced immutable inputs before replay.
3. Recovery MUST use the captured `ParticipantId` / `ActorId` mapping, `ParticipantStateRevision`, `ConsecutiveWins` and `DerivedTier` from the original payload.
4. Recovery MUST NOT query the current daily streak store to replace or refresh the captured values. The daily state may legitimately have advanced after this combat's inputs were committed.
5. Recovery MUST NOT reassign actor IDs, team IDs, participant identities or tiers during replay.
6. A missing, corrupted, unsupported or incompatible input payload is a failure of deterministic-input verification. No current-policy fallback or inferred default is permitted.
7. The `CombatCheckpoint` remains a per-combat restoration projection. The daily streak remains outside it as the authoritative mutable state.

The immutable input payload is therefore the evidence of what the duel was initialized with; it is not a snapshot of the latest daily state at recovery time.

## 9. Proposed invariants

| ID | Proposed invariant |
|---|---|
| `FB-INIT-INV-001` | No Family Brawl duel is admitted before the daily initialization gate has completed. |
| `FB-INIT-INV-002` | The combat's mode policy identity/version matches the daily confrontation's pinned policy identity/version. |
| `FB-INIT-INV-003` | The initialization payload references the exact immutable roster snapshot pinned by the daily confrontation. |
| `FB-INIT-INV-004` | Exactly two distinct Family Brawl participants are bound to one 1v1 duel. |
| `FB-INIT-INV-005` | Each participant has exactly one explicit mapping to a primary-combatant `ActorId` in the same `CombatId`. |
| `FB-INIT-INV-006` | Participant identity and runtime actor identity are never interchangeable. |
| `FB-INIT-INV-007` | The two mapped primary actors belong to opposing teams, and binding team IDs match the actor registry. |
| `FB-INIT-INV-008` | Each binding captures the exact daily-state revision and consecutive-win count used for the duel. |
| `FB-INIT-INV-009` | The captured tier is derived from the captured count under the pinned mode policy and is validated before admission. |
| `FB-INIT-INV-010` | The complete mode payload and generic initial actor states are covered by `InputSetHash`. |
| `FB-INIT-INV-011` | Recovery reuses the original immutable input set and never refreshes daily state or actor bindings from mutable sources. |
| `FB-INIT-INV-012` | Pal actors remain distinct actors and reference their participant owner through `OwnerActorId`; they are not participant bindings. |
| `FB-INIT-INV-013` | Initialization does not mutate daily streak state or lane queues. |
| `FB-INIT-INV-014` | Conflicting content under the same `CombatId` / immutable input identity is an integrity error, not a silent replacement. |
| `FB-INIT-INV-015` | The two participant bindings share one `LaneSequenceId` and carry distinct `FamilyQueueId` values resolving to the two opposing queues in the pinned roster. |
| `FB-INIT-INV-016` | The first duel is admitted only from `READY`; its durable admission and the transition to `IN_PROGRESS` form one logical atomic and idempotent boundary under FB-DEC-07. |
| `FB-INIT-INV-017` | Subsequent eligible duels are admitted only while the daily scope is `IN_PROGRESS`; no duel is admitted while `INITIALIZING` or `COMPLETED`. |
| `FB-INIT-INV-018` | A failed pre-admission validation or admission attempt leaves the daily lifecycle unchanged and does not mutate participant streaks or lane queues. |

## 10. Acceptance scenarios (not executed)

| ID | Scenario | Expected result |
|---|---|---|
| `FB-INIT-T-001` | First duel after daily initialization | Two participants bind to two primary actors; both counters are zero and tiers are `NONE`. |
| `FB-INIT-T-002` | Participant at 3 consecutive wins | Payload captures the exact state revision, count 3 and `TIER_1`; the next duel compiles the approved 15% contribution. |
| `FB-INIT-T-003` | Participant at each approved threshold boundary | Derived tier matches FB-DEC-05 for counts 2, 3, 4, 5, 6, 7, 9 and 10. |
| `FB-INIT-T-004` | Daily state changes between read and input publication | Stale state revision is rejected; no combat is admitted from stale participant values. |
| `FB-INIT-T-005` | Duplicate `ParticipantId` or duplicate `ActorId` | Payload validation fails. |
| `FB-INIT-T-006` | Participant maps to a Pal actor or a non-primary actor | Payload validation fails. |
| `FB-INIT-T-007` | Actor registry team differs from binding or roster assignment | Payload validation fails. |
| `FB-INIT-T-008` | Recovery occurs after the daily counter has advanced elsewhere | Recovery uses the original input payload and original tier; it does not read the newer daily state. |
| `FB-INIT-T-009` | InputSet hash or payload schema version is invalid/unsupported | Deterministic-input verification fails; no fallback to current policy is allowed. |
| `FB-INIT-T-010` | Pal owner mapping | Each deployed Pal's `OwnerActorId` resolves to the mapped primary player actor; the Pal is absent from participant bindings. |
| `FB-INIT-T-011` | Winner HP carry-over | The new combat's generic initial actor state contains the carried HP value; source provenance remains pending FB-AUD-002 / CombatResult audit. |
| `FB-INIT-T-012` | Same `CombatId` retried with identical input | The existing immutable input identity is reused idempotently. |
| `FB-INIT-T-013` | Same `CombatId` supplied with conflicting participant/tier/actor mapping | Integrity conflict; no silent replacement or replay with changed inputs. |
| `FB-INIT-T-014` | Participants selected from different family queues in one lane | Both bindings share the same `LaneSequenceId`, carry distinct `FamilyQueueId` values and resolve to the two opposing queues in the pinned roster; a same-queue or cross-lane pairing is rejected. |
| `FB-INIT-T-015` | First-duel validation or admission fails before the durable admission boundary | The daily scope remains `READY`; no duel is admitted and no streak or queue state changes. |
| `FB-INIT-T-016` | First duel is durably admitted with a verified immutable `InputSet` and usable `GENESIS` checkpoint | The combat admission and `READY → IN_PROGRESS` transition succeed once as one logical atomic boundary. |
| `FB-INIT-T-017` | A later eligible duel is admitted in any of the three lanes while the daily scope is `IN_PROGRESS` | Admission is permitted subject to the pinned roster, lane queue state and scheduler contract; this proposal imposes no global inter-lane order. |
| `FB-INIT-T-018` | A combat is interrupted or becomes `ABORTED` after admission | The daily scope remains `IN_PROGRESS`; no streak or queue mutation occurs without an eligible committed result applied under MOD-FB-004. |
| `FB-INIT-T-019` | A duel admission is requested while the daily scope is `COMPLETED` | Admission is rejected. |

These are acceptance criteria only. No tests have been implemented or executed.

## 11. Open questions and explicit approval boundaries

FB-DEC-06 resolves the lane/queue identity question: one `LaneSequenceId` identifies the complete lane and its two opposing queues, each with a distinct `FamilyQueueId`. This point is no longer open. The following points remain unresolved and MUST NOT be inferred from this proposal:

1. **Daily completion.** FB-DEC-07 resolves the `READY → IN_PROGRESS` transition and the admission gate for subsequent duels. The completion predicate that permits `IN_PROGRESS → COMPLETED`, including daily lane-result aggregation, remains open and is not defined by MOD-FB-005.
2. **Pairing ordinal / scheduler.** FB-AUD-001 has not closed cadence, queue-head selection, temporary unavailability, batching or interleaving. This proposal does not add a duel ordinal.
3. **Lane reassignment.** Determine whether a participant can change lane after daily initialization and, if so, whether state is preserved, reset or migrated.
4. **No-winner outcomes.** Ties, timeouts, disconnects, cancellations and invalid results remain under FB-AUD-005.
5. **HP carry-over provenance.** The initial HP value is captured in generic initial actor state, but the source reference and validation chain from the prior committed duel remain pending the FB-AUD-002 / `CombatResult` audit.
6. **Pre-RUNNING validation failure.** CLF-016 has not yet finalized the lifecycle disposition for a combat-input validation failure before execution enters `RUNNING`. This proposal does not assign an `ABORTED` result by inference.
7. **InputSet schema ownership.** The generic `InputSet` schema and the proposed `ModeInitializationInputs` extension require explicit CLF-016 contract-level review. The nested payload schema version must not be confused with `InputSetSchemaVersion` or `ModePolicyVersion`. The roster snapshot reference must remain distinct from `ImmutableInputReference`, which is reserved for the combat InputSet.
8. **D.7 Pal owner-ATK bridge.** This proposal binds Pal ownership to the mapped primary actor but does not define how `PAL_OWNER_ATTACK_REFERENCE` consumes the character snapshot required by D.7.
9. **Physical persistence and retention.** No database, storage, serialization, payload-size or retention policy is selected.

## 12. Traceability

- FB-DEC-02: two ordered family queues, 1v1 pairing, loser removal and winner re-enqueue.
- FB-DEC-06: one shared `LaneSequenceId` per complete lane and two distinct `FamilyQueueId` identities; lane-scoped daily state and result application are preserved.
- FB-DEC-07: first-combat admission atomically transitions the daily scope from `READY` to `IN_PROGRESS`; subsequent eligible duels require `IN_PROGRESS`; `COMPLETED` blocks further admission.
- FB-DEC-03: winner remaining-HP carry-over into the next duel in the same lane sequence.
- FB-DEC-04 / FB-DEC-05: participant streak counter, derived tier, threshold replacement and daily reset.
- MOD-FB-001 / MOD-FB-002 / MOD-FB-003: modifier groups, actor/target eligibility, Pal offensive exclusion, stat-resolution context and snapshot/cache invariants.
- MOD-FB-004: daily scope, participant state, initialization gate, pinned policy version and exactly-once lane-result application.
- CLF-016: `DeterministicInputReference`, immutable `InputSet`, `InputSetHash`, `GENESIS` checkpoint, version envelope and deterministic recovery.
- D.13.1 / D.13.5 / D.13.6: combat-scoped actor identity, ownership, Pal actors and offensive snapshots.
- D.7.3: Pal damage calculation consumes the owner's character snapshots; the concrete Family Brawl-compatible snapshot bridge remains open.
