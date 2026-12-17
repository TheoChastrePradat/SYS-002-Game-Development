# Decision record — MOD-FB-004
## Family Brawl participant daily state and idempotent lane-result application

**Decision ID:** MOD-FB-004  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl  
**Owner approval:** 16 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Approved decision

The owner approves the MOD-FB-004 proposal in its entirety, subject to the explicit boundaries and unresolved items recorded in this decision. The following logical contracts and invariants are normative for SYS-002 V1.

On 17 December 2026, the owner additionally approved FB-DEC-07, which completes the daily lifecycle transition and combat-admission semantics. FB-DEC-07 extends this decision without changing the MOD-FB-004 logical record shapes or approving MOD-FB-005's proposed payload schema and CLF-016 integration.

The Family Brawl event/lane orchestrator owns participant daily streak state outside the lifecycle of any individual `CombatInstance`. The daily state survives between eligible duels within its daily confrontation scope. Individual `CombatCheckpoint`, `TerminalStateSnapshot` and `CombatResult` records remain combat-scoped and must not become the authoritative mutable store for the daily streak.

A newly initialized daily confrontation begins with zero consecutive wins for each eligible participant. A committed duel result is consumed by the lane orchestrator exactly once. Queue transition, winner counter increment and the durable result-application marker form one atomic logical transition. A tier reached by a victory applies only to a subsequently created `CombatInstance`.

## 2. Approved logical records

These are technology-neutral logical contracts. They do not prescribe a physical database, table layout, serialization format or storage technology.

### 2.1 `FamilyBrawlDailyConfrontation`

```text
FamilyBrawlDailyConfrontation
├── DailyConfrontationId: OpaqueId
├── FamilyBrawlEventId: OpaqueId
├── ModePolicyId: OpaqueId
├── ModePolicyVersion: VersionId
├── ParticipantRosterSnapshotRef: ImmutableInputReference
└── LifecycleStatus: INITIALIZING | READY | IN_PROGRESS | COMPLETED
```

Normative constraints:

1. `DailyConfrontationId` identifies exactly one daily confrontation scope.
2. `ModePolicyId` and `ModePolicyVersion` are pinned for that scope.
3. `ParticipantRosterSnapshotRef` identifies the immutable participant roster and lane assignment snapshot used to initialize the daily scope.
4. The approved lifecycle status vocabulary is `INITIALIZING`, `READY`, `IN_PROGRESS` and `COMPLETED`. The `INITIALIZING` to `READY` gate remains as specified below. The `READY` to `IN_PROGRESS` admission transition, subsequent-duel admission rules and `COMPLETED` admission gate are normatively specified by FB-DEC-07. The exact transition predicate to `COMPLETED` remains open.
5. The scope may transition to `READY` only after all required participant state records have been durably initialized and verified.

### 2.2 `FamilyBrawlParticipantDailyState`

```text
FamilyBrawlParticipantDailyState
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── ParticipantId: OpaqueId
├── ConsecutiveWins: NonNegativeInteger
└── StateRevision: PositiveInteger
```

Normative constraints:

1. `ParticipantId` is the stable Family Brawl participant identity across duels; it is not a per-combat runtime `ActorId`.
2. The logical uniqueness key is `(DailyConfrontationId, LaneSequenceId, ParticipantId)`.
3. `ConsecutiveWins` is the single source of truth for the participant's streak.
4. The active debuff tier and its ATK/DEF magnitudes are derived from `ConsecutiveWins` under the pinned `ModePolicyVersion`; they are not separately persisted as a second mutable source of truth.
5. The initial state is `ConsecutiveWins = 0` and `StateRevision = 1`.
6. The winner's `ConsecutiveWins` increment and its corresponding participant-state transition increment `StateRevision`.
7. Queue membership and elimination state remain owned by the lane-sequence queue contract; they are not duplicated in this streak record.
8. A defeated participant is removed from the sequence under FB-DEC-02. This decision does not add a separate loss-triggered counter reset. The record remains historical for that daily scope and cannot affect a later duel unless an explicitly approved lane policy permits re-entry.

### 2.3 `FamilyBrawlLaneResultApplication`

```text
FamilyBrawlLaneResultApplication
├── DailyConfrontationId: OpaqueId
├── LaneSequenceId: OpaqueId
├── LaneTransitionOrdinal: PositiveInteger
├── CombatId: CombatId
├── CombatResultId: OpaqueId
├── WinnerParticipantId: OpaqueId
├── LoserParticipantId: OpaqueId
└── AppliedAtUtc: UtcTimestamp
```

Normative constraints:

1. The record is immutable and proves that a committed duel result was consumed by the lane orchestrator.
2. `CombatResultId` is unique within a `DailyConfrontationId`; a committed result can be applied at most once in that daily scope.
3. `LaneTransitionOrdinal` is strictly increasing within a `LaneSequenceId`.
4. `AppliedAtUtc` is diagnostic only and never orders gameplay or lane transitions.
5. Repetition with the same canonical content returns the previously applied transition without applying state changes again. Reuse of the same idempotency identity with conflicting content is an integrity error.

## 3. Daily initialization and reset

The daily reset is represented by creation of a new daily state scope, not by mutating or deleting the previous day's records.

1. Create a new `FamilyBrawlDailyConfrontation` in `INITIALIZING`, pinning the daily roster snapshot and `ModePolicyVersion`.
2. Create exactly one `FamilyBrawlParticipantDailyState` for every eligible participant in every active lane sequence, with `ConsecutiveWins = 0` and `StateRevision = 1`.
3. Verify that the participant-state set exactly matches the immutable participant roster snapshot and lane assignments.
4. Transition the daily confrontation to `READY` only after every required participant state record is durable and verified.
5. The lane scheduler MUST NOT create the first `CombatInstance` until the daily confrontation is `READY`.
6. Interrupted initialization is retried idempotently using the approved logical uniqueness key. A partially initialized daily scope remains unavailable to the scheduler.
7. Wednesday, Thursday and Friday are represented by distinct `DailyConfrontationId` values. Each new daily scope starts at zero; previous daily records remain unchanged and auditable.

### 3.1 Daily lifecycle after initialization

The lifecycle transition rules are extended by FB-DEC-07:

- `READY` means daily initialization is complete and no duel has yet been admitted.
- The first duel may be admitted only after its immutable `InputSet`, verified `InputSetHash` and usable `GENESIS` checkpoint are durable. Its admission and the transition `READY → IN_PROGRESS` form one logical atomic and idempotent boundary.
- A failed pre-admission attempt leaves the daily scope in `READY`; it does not mutate participant streaks or lane queues.
- While `IN_PROGRESS`, subsequent eligible duels may be admitted in any of the three lanes. This does not impose a global scheduler order or interleaving.
- A later duel in a lane must use the latest queue state whose preceding committed result has been applied under this decision.
- A technical failure after admission does not revert the daily scope to `READY` and does not itself advance a streak or mutate a queue.
- `COMPLETED` forbids further duel admissions. Its completion predicate and daily-result aggregation remain open for separate approval.

No physical transaction or storage technology is prescribed. The detailed normative lifecycle invariants are recorded in FB-DEC-07.

## 4. Exactly-once application of a committed duel result

A lane result is eligible for application only after the corresponding `CombatResult` has been durably committed by CLF-016 `FinalCommit`. An in-progress combat, aborted combat or uncommitted `FinalizationCandidate` cannot advance the streak.

For each committed duel result, the lane orchestrator performs one logical atomic transition:

1. Validate that the `CombatResult` belongs to the expected `DailyConfrontationId` and `LaneSequenceId`, and that its participants match the active lane pair.
2. Check the idempotency marker for `CombatResultId`. If it already exists with the same canonical content, return the previously applied transition without changing state again. A conflicting reuse is an integrity error.
3. Apply FB-DEC-02's queue transition: remove the loser and append the winner to the tail of their own family queue.
4. Increment the winner's `ConsecutiveWins` exactly once and increment that participant's `StateRevision`.
5. Append `FamilyBrawlLaneResultApplication` with the next `LaneTransitionOrdinal`.
6. Commit the queue transition, participant-state update and idempotency marker atomically.

The winner's tier is derived after the increment and is available only when the next `CombatInstance` is created. The just-completed duel is never recalculated. The `CombatResult` itself is never mutated by this orchestration transaction.

A result with no ordinary winner (including tie, timeout, invalid result, cancellation or disconnect) remains subject to FB-AUD-005. MOD-FB-004 does not assign a transition to these cases.

## 5. Tier derivation and combat creation

The active tier is derived from the participant's `ConsecutiveWins` under FB-DEC-05 and the pinned `ModePolicyVersion`.

| Consecutive wins | Derived tier | ATK/DEF reduction | Magnitude |
|---:|---|---:|---:|
| 0–2 | `NONE` | 0% | 0 bps |
| 3–4 | `TIER_1` | 15% | -1,500 bps |
| 5–6 | `TIER_2` | 25% | -2,500 bps |
| 7–9 | `TIER_3` | 50% | -5,000 bps |
| 10+ | `TIER_4` | 80% | -8,000 bps |

When a new duel is created:

1. Read each participant's state from the active daily scope.
2. Derive the tier using the pinned `ModePolicyVersion`.
3. Compile the applicable Family Brawl modifier contributions into that `CombatInstance` under MOD-FB-001/002/003.
4. Preserve the approved player-source ATK, Pal owner-ATK and player-target DEF eligibility rules.
5. Clean the `CombatInstance`-scoped contributions at finalization under MOD-FB-002.

The compiled modifier contributions are combat-local and are captured by the existing per-combat checkpoint state. The daily counter remains outside the checkpoint.

For deterministic recovery and recreation, the immutable initial combat input reference SHOULD pin the `DailyConfrontationId`, each participant's `StateRevision`, the `ConsecutiveWins` value and the derived tier used to compile the contributions. The exact placement and schema of this read-only reference remain subject to a separate contract-level audit against the existing `DeterministicInputReference` and mode-input contracts. This decision does not add a field to a CLF-016 record.

## 6. Approved invariants

| ID | Normative invariant |
|---|---|
| `FB-STATE-INV-001` | A daily participant state belongs to exactly one `DailyConfrontationId` and one lane sequence. |
| `FB-STATE-INV-002` | Each eligible participant has exactly one daily streak state in their assigned lane sequence before the confrontation becomes `READY`. |
| `FB-STATE-INV-003` | No `CombatInstance` is created while the daily confrontation is `INITIALIZING`. |
| `FB-STATE-INV-004` | A new daily confrontation starts with `ConsecutiveWins = 0`; prior daily records are not overwritten. |
| `FB-STATE-INV-005` | The active tier is derived from the counter and pinned mode policy; it is not an independently mutable source of truth. |
| `FB-STATE-INV-006` | A committed `CombatResultId` is applied at most once to the lane sequence within its daily scope. |
| `FB-STATE-INV-007` | Queue mutation, winner counter increment and result-application marker are committed atomically. |
| `FB-STATE-INV-008` | A tier reached by a duel result affects only subsequent `CombatInstance` creation. |
| `FB-STATE-INV-009` | The daily `ModePolicyVersion` is pinned; every duel in that daily scope uses a compatible version. |
| `FB-STATE-INV-010` | Daily streak state is not stored as authoritative mutable state in `CombatCheckpoint`, `TerminalStateSnapshot` or `CombatResult`. |
| `FB-STATE-INV-011` | The first durable duel admission and the `READY → IN_PROGRESS` transition form one logical atomic and idempotent boundary under FB-DEC-07. |
| `FB-STATE-INV-012` | Subsequent eligible duels are admitted only while `IN_PROGRESS`; `COMPLETED` forbids further admissions under FB-DEC-07. |

## 7. Explicit boundaries and unresolved work

This approval does not approve:

- a physical database, table layout, serialization format or storage technology;
- the concrete schema of the two lane queues already covered functionally by FB-DEC-02;
- new fields or payload versions in `CombatCheckpoint`, `TerminalStateSnapshot`, `FinalizationCandidate` or `CombatResult`;
- the exact location/schema of the immutable per-combat reference to daily-state revision and tier;
- lane reassignment after daily initialization and whether such reassignment preserves, resets or migrates a participant's streak;
- tie, timeout, disconnect or other no-winner transitions (FB-AUD-005);
- cross-event or cross-week retention policy;
- the exact durable `ParticipantId` to per-combat `ActorId` mapping; the mode roster contract must resolve it, and a runtime `ActorId` must not be reused as a cross-duel participant identity unless its stability is independently guaranteed;
- implementation or executed tests.

These are explicit follow-up audit items, not reasons to weaken or reinterpret the approved contracts above.

## 8. Traceability

- FB-DEC-02: ordered survivor queues and winner re-enqueue / loser removal.
- FB-DEC-04 / FB-DEC-05: participant streak counter, tier replacement, next-duel application and daily reset.
- FB-DEC-07: daily lifecycle transition and first-combat admission gate.
- MOD-FB-001 / MOD-FB-002 / MOD-FB-003: modifier groups, actor/target eligibility, Pal exclusion, contextual stat resolution and snapshot/cache invariants.
- SYS-002.D.13.7 CLF-016: per-combat checkpoint, immutable terminal snapshot, committed `CombatResult`, version pinning, deterministic input reference and idempotent commit principles.
- Source proposal: `specifications/PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS.md`.
