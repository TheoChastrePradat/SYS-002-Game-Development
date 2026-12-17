# SYS-002 — Family Brawl
## FB-DEC-07 — Daily Confrontation Lifecycle

**Decision ID:** FB-DEC-07  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** SYS-002 V1 — Family Brawl  
**Dependencies:** MOD-FB-004; CLF-016; FB-DEC-01; FB-DEC-02; FB-DEC-06  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves FB-DEC-07 without reservation.

This decision completes the lifecycle semantics for the already approved FamilyBrawlDailyConfrontation.LifecycleStatus vocabulary where those semantics are necessary to gate duel admission. It extends MOD-FB-004 without changing its logical record shapes, participant-state key, exactly-once lane-result transition or ownership boundary.

This decision does not approve MOD-FB-005 as a whole, its proposed InputSet extension, its payload schema, or the outstanding CLF-016 compatibility questions.

## 2. Approved lifecycle model

The existing status vocabulary remains unchanged:

    FamilyBrawlDailyConfrontation.LifecycleStatus
    ├── INITIALIZING
    ├── READY
    ├── IN_PROGRESS
    └── COMPLETED

The following semantics are normative:

| Status | Meaning | Combat admission |
|---|---|---|
| INITIALIZING | Daily scope, pinned roster/policy and participant daily-state records are being initialized or verified. | Forbidden |
| READY | All required participant daily-state records are durable and verified; no duel has yet been admitted for this daily scope. | First duel only |
| IN_PROGRESS | The first duel has been durably admitted; the daily confrontation is active. | Subsequent eligible duels may be admitted in any of the three lanes |
| COMPLETED | The daily confrontation has been declared complete under a separately approved completion rule. | Forbidden |

### 2.1 INITIALIZING → READY

The existing MOD-FB-004 gate remains unchanged:

1. Pin the daily roster snapshot and ModePolicyVersion.
2. Initialize exactly one participant daily-state record for every eligible participant in every active lane sequence.
3. Verify that the participant-state set exactly matches the pinned roster and lane assignments.
4. Persist and verify all required initialization records.
5. Only then transition the daily scope to READY.

No CombatInstance may be admitted while the daily scope is INITIALIZING.

### 2.2 READY → IN_PROGRESS

READY means that daily initialization is complete but no duel has yet been admitted.

The transition to IN_PROGRESS occurs when, and only when, the first CombatInstance of that daily confrontation is durably admitted.

For this first admission:

1. The daily scope MUST be READY.
2. The selected participants, lane and family queues MUST satisfy the approved roster and lane contracts.
3. The combat's complete immutable InputSet MUST be durably persisted.
4. InputSetHash MUST be computed and verified over the complete immutable input set.
5. The initial CombatCheckpoint at CaptureBoundary = GENESIS, with JournalPosition = EMPTY, MUST be durably published and verified with its exact DeterministicInputReference.
6. The combat-admission operation and the daily transition READY → IN_PROGRESS MUST form one logical atomic and idempotent admission boundary.
7. Combat execution MUST NOT begin before that admission boundary has succeeded.

The physical transaction or orchestration technology is not prescribed. The logical result must nevertheless be unambiguous: either the first combat is durably admitted and the daily scope is IN_PROGRESS, or the combat is not admitted and the daily scope remains READY.

A validation failure or unsuccessful admission before that durable boundary MUST leave the daily scope in READY. It MUST NOT increment a participant streak, mutate a lane queue, or be interpreted as a committed duel result.

A retry of the same admission with identical immutable combat identity and content MUST resolve idempotently to the existing admission. Conflicting content under the same combat identity is an integrity error.

### 2.3 IN_PROGRESS — subsequent duel admission

After the first admission, IN_PROGRESS remains the daily scope's active status.

While IN_PROGRESS:

1. Subsequent eligible duels MAY be admitted in any of the three lane sequences.
2. Every duel remains a separate CombatInstance with its own CombatId, immutable initial InputSet, input hash and GENESIS checkpoint under CLF-016.
3. Each duel MUST use the same pinned daily roster snapshot and compatible pinned ModePolicyVersion.
4. Each participant binding and its daily-state revision, counter and derived tier MUST be resolved from the authoritative daily scope and captured immutably for that duel under the applicable approved initialization contract.
5. A later duel in a lane MUST be selected against the latest lane queue state whose preceding committed result has been applied under MOD-FB-004. An uncommitted combat, an aborted combat or an unapplied result MUST NOT be treated as a completed lane transition.
6. This decision imposes no global ordering or interleaving between the three lanes. Exact scheduler cadence, batching, queue-head selection and inter-lane scheduling remain under FB-AUD-001.

The daily status MUST NOT return from IN_PROGRESS to READY.

### 2.4 Technical failure after admission

Once the first combat admission boundary has succeeded, a technical interruption, recovery attempt or CombatInstance status of ABORTED MUST NOT revert the daily scope to READY.

Such a failure does not, by itself, advance a participant streak or mutate a lane queue. Those changes remain possible only through the exactly-once application of an eligible, durably committed CombatResult under MOD-FB-004.

Combat interruption, recovery and technical-abort semantics remain governed by CLF-016. This decision does not assign a gameplay result to an aborted combat.

### 2.5 IN_PROGRESS → COMPLETED

COMPLETED blocks all further CombatInstance admissions for the daily confrontation.

The exact completion predicate, lane-result aggregation, daily MatchResult contract and transition trigger are not defined by this decision. They remain subject to the relevant Family Brawl result and edge-case audits and explicit owner approval.

No scheduler, combat or lane component may infer COMPLETED merely from a technical interruption, an aborted duel, an uncommitted result candidate or an incomplete lane transition.

## 3. Normative invariants

| ID | Invariant |
|---|---|
| FB-LIFE-INV-001 | No duel is admitted while the daily confrontation is INITIALIZING. |
| FB-LIFE-INV-002 | READY is reachable only after all required participant daily-state records and pinned daily inputs are durable and verified. |
| FB-LIFE-INV-003 | The first duel is admitted only from READY, after its immutable InputSet, verified InputSetHash and usable GENESIS checkpoint are durable. |
| FB-LIFE-INV-004 | First-combat admission and READY → IN_PROGRESS form one logical atomic and idempotent boundary. |
| FB-LIFE-INV-005 | A failed or rejected first admission leaves the daily scope in READY and does not mutate streaks or queues. |
| FB-LIFE-INV-006 | IN_PROGRESS permits subsequent eligible duels in any of the three lanes; this decision imposes no global inter-lane ordering. |
| FB-LIFE-INV-007 | A later duel in a lane is selected only from the latest lane queue state whose preceding committed result has been applied. |
| FB-LIFE-INV-008 | A technical failure after first admission never rolls the daily scope back to READY and does not itself mutate streaks or queues. |
| FB-LIFE-INV-009 | COMPLETED forbids further duel admissions; its transition predicate remains separately specified and approved. |
| FB-LIFE-INV-010 | No transition to COMPLETED may be inferred from an interruption, abort, uncommitted result candidate or unapplied lane result. |

## 4. Explicit boundaries

FB-DEC-07 does not define or approve:

- scheduler cadence, queue-head selection, batching, concurrency or interleaving between lanes (FB-AUD-001);
- the completion predicate for the daily confrontation, lane-result aggregation or the daily MatchResult schema;
- tie, timeout, disconnect, cancellation, invalid-result or other no-winner transitions (FB-AUD-005);
- lane reassignment or participant migration;
- HP carry-over provenance from a prior committed CombatResult (FB-AUD-002);
- the D.7 Pal owner-ATK snapshot bridge;
- the internal typed schema and exact placement of mode initialization payloads in CLF-016 InputSet;
- physical storage, transaction technology, serialization, retention or implementation details;
- the detailed CLF-016 disposition of every validation failure before RUNNING; this decision only states that a failed pre-admission attempt does not advance the daily lifecycle.

## 5. Traceability

- MOD-FB-004: daily scope, participant daily state, initialization gate and exactly-once lane-result application.
- FB-DEC-01: three-lane daily confrontation and daily family result structure.
- FB-DEC-02: ordered survivor queues and winner re-enqueue / loser removal.
- FB-DEC-06: one LaneSequenceId per complete lane and two distinct FamilyQueueId values.
- CLF-016: immutable deterministic inputs, GENESIS checkpoint, durable admission, interruption and recovery boundaries.
- MOD-FB-005: proposed per-duel immutable initialization payload; this decision resolves only its lifecycle gate dependency.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD:** unchanged; v1.3.0 remains immutable.
