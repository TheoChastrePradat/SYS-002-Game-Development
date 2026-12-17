# SYS-002 — Family Brawl
## FB-DEC-06 — Lane Sequence and Family Queue Identity

**Decision ID:** FB-DEC-06  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** SYS-002 V1 — Family Brawl  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves FB-DEC-06 without reservation.

This decision fixes the logical identity boundary between one Family Brawl lane sequence and the two family-specific survivor queues contained in that lane. It clarifies FB-DEC-02 and preserves the lane-scoped transaction model approved by MOD-FB-004.

## 2. Approved identity model

A Family Brawl lane sequence contains exactly two logically distinct, ordered family queues:

- one queue for the first participating family;
- one queue for the opposing family.

The following identities are normative:

| Identity | Meaning | Scope |
|---|---|---|
| `DailyConfrontationId` | One daily Family Brawl confrontation scope | Daily confrontation |
| `LaneSequenceId` | One complete lane sequence, including both opposing family queues and all successive duels in that lane | One lane within one daily confrontation |
| `FamilyQueueId` | One of the two family-specific ordered queues contained in a lane sequence | One family queue within one lane sequence |
| `ParticipantId` | Stable identity of one Family Brawl participant across duels | Family Brawl participant |

`LaneSequenceId` is shared by both opposing family queues. It MUST NOT be interpreted as the identifier of one family's queue.

Each `FamilyQueueId` MUST identify exactly one of the two queues within its `DailyConfrontationId` and `LaneSequenceId`. The two `FamilyQueueId` values within the same lane sequence MUST be distinct. Each participant assigned to that lane belongs to exactly one of those two queues for that lane sequence.

The immutable participant-roster snapshot pinned by `FamilyBrawlDailyConfrontation` MUST unambiguously preserve the lane assignment and the participant-to-family-queue membership used by the daily confrontation. The exact physical representation of that membership in the roster schema remains a technical schema detail; this decision does not prescribe a database or serialization format.

## 3. Duel pairing and queue transitions

For each duel within a lane sequence:

1. The lane scheduler selects one eligible participant from each of the two distinct `FamilyQueueId` queues.
2. Both selected participants share the same `DailyConfrontationId` and `LaneSequenceId`.
3. Their `FamilyQueueId` values are distinct and identify the two opposing family queues of that lane.
4. The two selected participants are paired in one 1v1 `CombatInstance`.
5. On a committed ordinary winner result, the loser is removed from their own family queue and the winner is appended to the tail of their own family queue, as approved by FB-DEC-02.
6. The queue changes, winner daily-streak update and `FamilyBrawlLaneResultApplication` marker remain one atomic logical transition under MOD-FB-004.

The winner is re-enqueued in the winner's own queue; a winner MUST NOT be moved to the opposing family's queue.

## 4. Compatibility with MOD-FB-004

This decision preserves the approved MOD-FB-004 lane-scoped records and semantics:

- `FamilyBrawlParticipantDailyState` remains keyed by `(DailyConfrontationId, LaneSequenceId, ParticipantId)`. `FamilyQueueId` is not added to this uniqueness key: a participant has one queue membership within a given lane sequence, and the state record is lane-scoped rather than queue-scoped.
- `FamilyBrawlLaneResultApplication` retains one `LaneSequenceId`; its `LaneTransitionOrdinal` remains strictly increasing within that lane sequence.
- One committed `CombatResult` is validated against the single lane sequence and active participant pair.
- The atomic transition applies the loser removal and winner re-enqueue to the two distinct family queues belonging to that lane, increments the winner's daily streak exactly once, and records the idempotency marker.
- No new field is added to the approved MOD-FB-004 logical records by this decision.

A per-combat immutable initialization payload may capture each participant's `FamilyQueueId` alongside their `ParticipantId`, runtime `ActorId`, team and daily-state revision. MOD-FB-005 proposes this binding; this decision does not approve MOD-FB-005 in its entirety.

## 5. Explicit boundaries

FB-DEC-06 does not define or approve:

- scheduler cadence, queue-head selection ordering, batching or interleaving between lanes (FB-AUD-001);
- eligibility rules for temporarily unavailable participants;
- lane reassignment or participant migration between lanes;
- tie, timeout, disconnect, cancellation or invalid-result transitions (FB-AUD-005);
- HP carry-over provenance from a prior committed `CombatResult` (FB-AUD-002);
- physical queue storage, persistence technology or serialization;
- the complete MOD-FB-005 initialization payload or its CLF-016 compatibility review;
- implementation or executed tests.

## 6. Normative invariants

| ID | Invariant |
|---|---|
| `FB-LANE-INV-001` | One `LaneSequenceId` identifies one complete lane sequence containing both opposing family queues. |
| `FB-LANE-INV-002` | Each lane sequence contains exactly two logically distinct family queues. |
| `FB-LANE-INV-003` | The two queues have distinct `FamilyQueueId` values within the daily lane scope. |
| `FB-LANE-INV-004` | Each participant assigned to a lane belongs to exactly one of that lane's two family queues. |
| `FB-LANE-INV-005` | The two participants in a duel share one `LaneSequenceId` and have distinct opposing `FamilyQueueId` values. |
| `FB-LANE-INV-006` | The pinned daily roster snapshot unambiguously preserves participant lane and family-queue membership. |
| `FB-LANE-INV-007` | A winner is re-enqueued only in their own family queue; the loser is removed from their own family queue. |
| `FB-LANE-INV-008` | Queue transitions, winner streak update and result-application marker remain atomic within one `LaneSequenceId`. |
| `FB-LANE-INV-009` | MOD-FB-004 participant-state uniqueness remains `(DailyConfrontationId, LaneSequenceId, ParticipantId)`; it is not changed to a queue-scoped key. |
| `FB-LANE-INV-010` | `LaneTransitionOrdinal` remains strictly increasing within one `LaneSequenceId`. |

## 7. Traceability

- FB-DEC-02: two ordered family queues within one lane; 1v1 pairing; loser removal; winner re-enqueue in their own queue.
- MOD-FB-004: lane-scoped participant daily state and exactly-once atomic lane-result application.
- MOD-FB-005: proposed immutable per-duel participant-to-actor and family-queue binding; full proposal remains pending owner approval and CLF-016 compatibility review.

**Implementation:** `not_started`  
**Tests:** `not_executed`  
**Canonical GDD:** unchanged; v1.3.0 remains immutable.
