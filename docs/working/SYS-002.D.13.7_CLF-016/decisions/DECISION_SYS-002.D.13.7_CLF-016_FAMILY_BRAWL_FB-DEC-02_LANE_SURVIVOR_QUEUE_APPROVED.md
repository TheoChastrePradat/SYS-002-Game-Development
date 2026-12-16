# SYS-002 — Family Brawl
## FB-DEC-02 — Lane Survivor Queue

**Approval date:** 16 December 2026  
**Status:** approved_without_reservation  
**Scope:** functional survivor-queue model within one Family Brawl lane, product V1  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner explicitly approved FB-DEC-02 without reservation.

This decision establishes the conceptual queue behavior for successive 1v1 combats within one lane. It does not specify the complete scheduler algorithm, execution cadence, combat-state persistence, modifier reset rules, tie/timeout handling, or technical data contracts.

## 2. Approved queue model

Each lane maintains two logically distinct, ordered participant queues, one for each family.

For each duel cycle:

1. The lane scheduler selects the next eligible participant from each family's queue.
2. The selected participants are paired in one individual 1v1 CombatInstance.
3. The losing participant is eliminated from that lane's remaining sequence and is not re-enqueued.
4. The winning participant remains eligible and is reinserted at the tail of their own family's queue.
5. The lane continues by selecting the next eligible participants according to the queue order.
6. The lane reaches its terminal condition when one family's queue has no eligible participant remaining.

The lane result is therefore based on exhaustion of one family's eligible participant queue, consistent with the high-level lane victory rule approved in FB-DEC-01.

## 3. Queue invariants established by this decision

- Queue order is meaningful and must be preserved when selecting the next eligible participant.
- The winner is re-enqueued at the tail of the winner's own family queue.
- The loser is removed from the lane sequence and cannot be selected again in that lane.
- Re-enqueueing does not itself imply that the winner's HP, shields, resources, cooldowns, temporary effects, summons, or other combat state are preserved. Those are separate unresolved audit questions.
- A queue is exhausted when it contains no eligible participant, not merely when its current head is temporarily unavailable. The exact eligibility predicate remains to be specified.
- The decision applies to a single lane sequence. It does not define the order or timing in which the three lanes are executed.

## 4. Explicitly out of scope

FB-DEC-02 does not approve:
- the precise data structure or persistence representation of the queues;
- whether both queue heads are selected simultaneously or through a sequential scheduler;
- scheduler cadence, batching, latency, or interleaving between lanes;
- exact handling of a temporarily unavailable participant;
- ties, timeouts, invalid combat outcomes, disconnects, or administrative cancellation;
- HP or any other combat-state carry-over/reset behavior;
- consecutive-win debuff counters, thresholds, application, or reset;
- lane-level result schema, MatchResult schema, OutcomeKind, PayloadType, PayloadSchemaVersion, ModePolicyId, or storage contracts.

These topics remain subject to research and separate owner decisions.

## 5. Relationship to prior decisions

- FB-DEC-01 remains approved and defines the three-lane Family Brawl structure and daily majority victory.
- FB-DEC-02 refines only the successive-combat mechanism inside one lane.
- No previously approved CLF-016 decision or invariant is modified.
- Family Brawl remains included in product V1 under the previously approved scope decision.

## 6. Status boundary

- FB-DEC-02: approved.
- FB-AUD-001: conceptual queue model approved; detailed scheduler semantics remain under audit.
- FB-AUD-002 to FB-AUD-012: unchanged by this decision.
- Implementation: not_started.
- Tests: not_executed.
- Canonical GDD v1.3.0 on main: unchanged.
- This decision is recorded on the CLF-016 working branch and does not create a new canonical GDD release.
