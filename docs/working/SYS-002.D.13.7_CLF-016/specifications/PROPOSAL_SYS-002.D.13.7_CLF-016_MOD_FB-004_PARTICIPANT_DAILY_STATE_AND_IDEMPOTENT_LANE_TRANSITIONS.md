# Approved source proposal — MOD-FB-004
## Family Brawl participant daily state and idempotent lane-result application

**Decision ID:** MOD-FB-004  
**Status:** approved  
**Owner approval:** 16 December 2026  
**Lifecycle extension:** FB-DEC-07 approved 17 December 2026  
**Normative decision record:** `decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS_APPROVED.md`  
**Implementation:** not_started  
**Tests:** not_executed

> The owner approved this proposal in its entirety on 16 December 2026. FB-DEC-07 was subsequently approved on 17 December 2026 to define the `READY` → `IN_PROGRESS` first-admission transition, later-duel admission gate and `COMPLETED` admission prohibition. The linked decision records are the normative sources of truth. Explicit follow-up boundaries remain open; approval does not authorize implementation.

## 1. Objective

Define the durable owner of the Family Brawl consecutive-win counter, its daily initialization/reset boundary, and the exactly-once application of a committed duel result to the lane sequence.

The proposal preserves the approved boundaries:

- a lane sequence orchestrates multiple individual CombatInstance instances;
- each CombatResult remains the immutable result of exactly one duel;
- the participant's daily streak state survives between duels but is not owned by a CombatInstance;
- the Family Brawl debuff is compiled into a newly created duel under MOD-FB-001/002/003;
- a tier reached by a victory affects only the next eligible duel.

## 2. Audit findings and ownership boundary

The current CLF-016 data contracts establish:

- CombatCheckpoint captures the restorable state of one CombatId, including combat-local modifier contributions and immutable offensive-snapshot references.
- TerminalStateSnapshot captures the terminal state of one CombatInstance; its ModeOutcomeInputs is a versioned payload used for outcome determination.
- CombatResult is the immutable gameplay result of one CombatInstance, published only by FinalCommit.
- DomainExtensionStates and ModifierContributionSnapshot belong to the per-combat checkpoint state; they are not an authority for a counter spanning multiple duels.

Therefore, the daily counter must be owned by a Family Brawl event/lane orchestrator outside the CombatInstance lifecycle. Neither CombatCheckpoint, TerminalStateSnapshot.ModeOutcomeInputs, nor CombatResult should become the authoritative mutable store for that daily counter.

## 3. Proposed logical records

The following shapes are approved logical contracts, not approved physical database schemas.

### 3.1 FamilyBrawlDailyConfrontation

~~~text
FamilyBrawlDailyConfrontation
├── DailyConfrontationId: OpaqueId
├── FamilyBrawlEventId: OpaqueId
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── ParticipantRosterSnapshotRef: ImmutableInputReference
└── LifecycleStatus: INITIALIZING | READY | IN_PROGRESS | COMPLETED
~~~

The DailyConfrontationId identifies one daily scope. The mode policy/version and participant roster are pinned for that scope. A new daily confrontation receives a new ID; it does not overwrite the previous day's state. The lifecycle transition semantics for this record are specified by FB-DEC-07.

### 3.2 FamilyBrawlParticipantDailyState

~~~text
FamilyBrawlParticipantDailyState
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── ParticipantId: OpaqueId
├── ConsecutiveWins: NonNegativeInteger
└── StateRevision: PositiveInteger
~~~

- ParticipantId is the stable Family Brawl participant identity across duels. It is not a per-combat runtime ActorId.
- The approved logical uniqueness key is (DailyConfrontationId, LaneSequenceId, ParticipantId).
- ConsecutiveWins is the single source of truth for the streak.
- ActiveDebuffTier and its ATK/DEF magnitudes are derived from ConsecutiveWins under the pinned ModePolicyVersion; they are not separately persisted. This avoids a duplicated tier value drifting from the counter.
- The participant's queue membership/elimination state remains owned by the lane-sequence queue contract, not duplicated in this streak record.
- A participant who loses is removed from the sequence under FB-DEC-02. This proposal does not invent a separate loss-reset of the stored counter; the record remains historical for that daily scope and cannot affect a later duel unless the lane policy explicitly permits re-entry.

### 3.3 FamilyBrawlLaneResultApplication

~~~text
FamilyBrawlLaneResultApplication
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── LaneTransitionOrdinal: PositiveInteger
├── CombatId: CombatId
├── CombatResultId: OpaqueId
├── WinnerParticipantId: OpaqueId
├── LoserParticipantId: OpaqueId
└── AppliedAtUtc: UtcTimestamp
~~~

This immutable record is the approved idempotency/audit marker that a committed duel result has been consumed by the lane orchestrator. CombatResultId is unique within the daily confrontation; LaneTransitionOrdinal is strictly increasing within a lane sequence. AppliedAtUtc is diagnostic only and never orders gameplay.

## 4. Approved daily initialization and reset

1. Create a new FamilyBrawlDailyConfrontation in INITIALIZING, pinning the daily roster snapshot and ModePolicyVersion.
2. Create exactly one FamilyBrawlParticipantDailyState for every eligible participant in every active lane sequence, with ConsecutiveWins = 0 and StateRevision = 1.
3. Verify that the participant-state set exactly matches the immutable participant roster snapshot and lane assignments.
4. Transition the daily confrontation to READY only after all participant state records are durable and verified.
5. The lane scheduler MUST NOT create the first CombatInstance until the daily confrontation is READY.
6. If initialization is interrupted, it can be retried idempotently using the proposed uniqueness keys. A partially initialized daily scope remains unavailable to the scheduler.
7. Wednesday, Thursday and Friday are represented by distinct DailyConfrontationId values. A new daily scope starts at zero; previous daily records remain unchanged and auditable.

This models reset as creation of a new daily state scope rather than mutation/deletion of the previous day's record.

### 4.1 Daily lifecycle after initialization — FB-DEC-07

- `READY` means all required daily participant-state records are durable and verified, and no duel has yet been admitted.
- The first duel may be admitted only from `READY`, after its immutable `InputSet`, verified `InputSetHash` and usable `GENESIS` checkpoint are durable.
- First-combat admission and the transition `READY → IN_PROGRESS` form one logical atomic and idempotent boundary. If the boundary does not succeed, the daily scope remains `READY`.
- While `IN_PROGRESS`, subsequent eligible duels may be admitted in any of the three lanes. This rule does not prescribe global ordering or interleaving between lanes.
- A later duel in a lane uses the latest lane queue state whose preceding committed result has been applied.
- A technical failure after first admission does not revert the daily scope to `READY` and does not itself mutate streaks or queues.
- `COMPLETED` forbids new duel admissions. The exact completion predicate remains outside FB-DEC-07 and requires separate approval.

The physical persistence and transaction technology remain unspecified. See the normative decision record for FB-DEC-07.

## 5. Approved exactly-once result transition

A lane result is applied only after the corresponding CombatResult has been durably committed by the existing CLF-016 FinalCommit. An in-progress combat, an aborted combat, or an uncommitted candidate cannot advance the streak.

For each committed duel result, the lane orchestrator performs one logical atomic transition:

1. Validate that the CombatResult belongs to the expected DailyConfrontationId and LaneSequenceId, and that its participants match the active lane pair.
2. Check the idempotency marker for CombatResultId. If it already exists with the same canonical content, return the previously applied transition without changing state again. A conflicting reuse is an integrity error.
3. Apply the approved FB-DEC-02 queue transition: remove the loser and append the winner to the tail of their own family queue.
4. Increment the winner's ConsecutiveWins exactly once and increment its StateRevision.
5. Append FamilyBrawlLaneResultApplication with the next LaneTransitionOrdinal.
6. Commit the queue transition, participant-state update and idempotency marker atomically.

The winner's tier is derived after the increment and is available only when the next CombatInstance is created. The just-completed duel is never recalculated. The CombatResult itself is never mutated by this orchestration transaction.

A result with no ordinary winner (tie, timeout, invalid result, cancellation or disconnect) remains subject to FB-AUD-005 and is not assigned an invented transition by this proposal.

## 6. Approved tier derivation and combat creation

The active tier is derived from the participant's ConsecutiveWins under FB-DEC-05:

| Consecutive wins | Derived tier | ATK/DEF reduction | Magnitude |
|---:|---|---:|---:|
| 0–2 | NONE | 0% | 0 bps |
| 3–4 | TIER_1 | 15% | -1,500 bps |
| 5–6 | TIER_2 | 25% | -2,500 bps |
| 7–9 | TIER_3 | 50% | -5,000 bps |
| 10+ | TIER_4 | 80% | -8,000 bps |

When a new duel is created:

1. Read each participant's state from the active daily scope.
2. Derive the tier using the pinned ModePolicyVersion.
3. Compile the applicable Family Brawl modifier contributions into that CombatInstance under MOD-FB-001/002/003.
4. Preserve the existing player-source ATK, Pal owner-ATK and player-target DEF eligibility rules.
5. Clean the CombatInstance-scoped contributions at finalization as already approved by MOD-FB-002.

The compiled modifier contributions are combat-local and are captured by the existing per-combat checkpoint state. The daily counter remains outside the checkpoint.

For deterministic recovery/recreation, the immutable initial combat input reference should pin the DailyConfrontationId, each participant's StateRevision, the ConsecutiveWins value and the derived tier used to compile the contributions. The exact placement/schema of this read-only reference must be checked against the existing DeterministicInputReference and mode-input contracts before approval. It is not the authoritative daily state.

## 7. Approved invariants

| ID | Proposed invariant |
|---|---|
| FB-STATE-INV-001 | A daily participant state belongs to exactly one DailyConfrontationId and one lane sequence. |
| FB-STATE-INV-002 | Each eligible participant has exactly one daily streak state in their assigned lane sequence before the confrontation becomes READY. |
| FB-STATE-INV-003 | No CombatInstance is created while the daily confrontation is INITIALIZING. |
| FB-STATE-INV-004 | A new daily confrontation starts with ConsecutiveWins = 0; prior daily records are not overwritten. |
| FB-STATE-INV-005 | The active tier is derived from the counter and pinned mode policy; it is not an independently mutable source of truth. |
| FB-STATE-INV-006 | A committed CombatResultId is applied at most once to the lane sequence. |
| FB-STATE-INV-007 | Queue mutation, winner counter increment and result-application marker are committed atomically. |
| FB-STATE-INV-008 | A tier reached by a duel result affects only subsequent CombatInstance creation. |
| FB-STATE-INV-009 | The daily ModePolicyVersion is pinned; every duel in that daily scope uses a compatible version. |
| FB-STATE-INV-010 | Daily streak state is not stored as authoritative mutable state in CombatCheckpoint, TerminalStateSnapshot or CombatResult. |
| FB-STATE-INV-011 | First-combat admission and READY → IN_PROGRESS form one logical atomic and idempotent boundary under FB-DEC-07. |
| FB-STATE-INV-012 | Subsequent eligible duels are admitted only while IN_PROGRESS; COMPLETED forbids further admissions under FB-DEC-07. |

## 8. Boundaries and unresolved questions

This proposal does not approve:

- a physical database, table layout, serialization format or storage technology;
- the concrete schema of the two lane queues already covered functionally by FB-DEC-02;
- new fields or payload versions in CombatCheckpoint, TerminalStateSnapshot, FinalizationCandidate or CombatResult;
- the exact location of the immutable per-combat reference to daily-state revision/tier;
- lane reassignment after daily initialization and whether such reassignment preserves, resets or migrates a participant's streak;
- tie, timeout, disconnect or other no-winner transitions (FB-AUD-005);
- cross-event or cross-week retention policy;
- implementation or executed tests.

The durable ParticipantId to per-combat ActorId mapping must be explicitly resolved by the mode roster contract. A runtime ActorId must not be reused as a cross-duel participant identity unless its stability is independently guaranteed.

## 9. Traceability

- FB-DEC-02: ordered survivor queues and winner re-enqueue / loser removal.
- FB-DEC-04 / FB-DEC-05: participant streak counter, tier replacement, next-duel application and daily reset.
- FB-DEC-07: daily lifecycle transition, first-combat admission gate and subsequent-duel admission semantics.
- MOD-FB-001 / MOD-FB-002 / MOD-FB-003: modifier groups, actor/target eligibility, Pal exclusion, contextual stat resolution and snapshot/cache invariants.
- SYS-002.D.13.7 CLF-016: per-combat checkpoint, immutable terminal snapshot, committed CombatResult, version pinning, deterministic input reference and idempotent commit principles.
