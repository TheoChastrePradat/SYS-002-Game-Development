# SYS-002 — Family Brawl
## FB-DEC-04 — Consecutive-win debuff mechanism

**Approval date:** 16 December 2026  
**Status:** approved_with_numeric_calibration_pending  
**Scope:** functional win-streak counter and ATK/DEF debuff mechanism within one Family Brawl lane sequence, product V1  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner explicitly approved FB-DEC-04 with numerical calibration pending.

This decision approves the functional mechanism described below. It does not approve any numeric threshold, percentage, current Global/European version barème, daily reset rule, or detailed calculation-stage contract.

## 2. Approved functional rules

### 2.1 Participant-scoped consecutive-win counter

Each participant has an individual consecutive-win counter within their active Family Brawl lane sequence.

The counter is incremented by one when that participant wins a 1v1 CombatInstance and is re-enqueued under FB-DEC-02.

The counter is not a family-wide counter and is not shared between participants.

### 2.2 ATK/DEF debuff

When a documented threshold is reached, the Family Brawl mode applies a temporary debuff affecting the participant's ATK and DEF for subsequent combat participation.

The debuff does not retroactively modify the CombatInstance that produced the threshold-reaching victory.

The approved affected attributes are ATK and DEF only. This decision does not extend the effect to HP, companion damage, damage multipliers, resistances, or any other derived attribute.

### 2.3 Tier semantics

The active debuff corresponds to the highest threshold tier reached by the participant.

A newly reached tier replaces the previous active tier; reductions from multiple tiers are not added together.

The exact threshold values and percentage reductions are deliberately not fixed by this decision.

### 2.4 Defeat and lane-sequence boundary

Under FB-DEC-02, a participant who loses is removed from that lane's remaining sequence. They therefore cannot continue accumulating consecutive wins in that same lane sequence.

This decision does not define whether the counter or debuff resets, persists, or is recreated when a new daily Family Brawl confrontation begins, when a participant is reassigned, or across separate event instances.

## 3. Numerical calibration explicitly pending

The following values are retained as historical evidence only and are not normative:

- 3 wins: 30%;
- 5 wins: 50%;
- 7 wins: 80%;
- 10 or more wins: 99%.

The 2024 Japanese in-game hint screenshot is the strongest historical evidence for that table. Other sources conflict, including AppMedia's 90% value at 10 wins and community references with different thresholds. Current Global/European client behavior has not been verified.

No numerical threshold or percentage may be hard-coded as an approved V1 rule solely on the basis of FB-DEC-04.

## 4. Explicitly unresolved

FB-DEC-04 does not resolve:
- current Global/European numeric thresholds and percentages;
- whether historical Japanese values still apply to the target client;
- reset or persistence across Wednesday/Thursday/Friday daily confrontations;
- reset or persistence across lane reassignment or separate event instances;
- the exact combat boundary at which the threshold state is materialized, beyond the requirement that it affects subsequent combat participation and not the completed duel;
- whether ATK/DEF reductions are applied to base attributes, aggregated effective attributes, or another calculation stage;
- interaction with other mode modifiers, temporary effects, snapshots, or modifier priorities;
- any schema field, OutcomeKind, PayloadType, PayloadSchemaVersion, ModePolicyId, or storage contract.

## 5. Architectural implication (descriptive, not a schema approval)

The Family Brawl lane orchestration must maintain participant-scoped consecutive-win state for the active lane sequence and make the active ATK/DEF debuff available to subsequent CombatInstances after the relevant threshold is reached.

The Modifier & Snapshot Engine integration, modifier group/priority, calculation stage, and persistence representation remain subject to separate audits and decisions.

## 6. Evidence basis

The existence of a Family Brawl consecutive-win ATK/DEF debuff is supported by:
- a Japanese in-game hint screenshot reproduced by Ichiro Kanamori on 9 March 2024;
- AppMedia's Family Brawl guide, 5 July 2024;
- Altema's Family Brawl guide, updated 1 July 2026, which continues to describe the debuff without numeric values.

The numerical sources conflict. The 2024 in-game hint is the strongest historical numerical evidence, but current Global/European calibration remains pending.

References:
- https://note.com/ichiro2077/n/n8f3583268378
- https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200
- https://appmedia.jp/kinokodensetsu/77638336
- https://altema.jp/kinokodensetsu/kinzokurantou

## 7. Status boundary

**Subsequent owner decision:** FB-DEC-05 now provides the normative SYS-002 V1 numerical calibration (15/25/50/80% at 3/5/7/10+ wins) and resets the counter and active debuff at the beginning of each daily confrontation. FB-DEC-04 remains the functional-mechanism baseline; read it together with FB-DEC-05 for the complete approved rule.

- FB-DEC-04: `approved`; numeric calibration and daily reset are subsequently specified by FB-DEC-05.
- FB-AUD-003: functional mechanism approved; numerical calibration and reset/calculation details remain open.
- Implementation: `not_started`.
- Tests: `not_executed`.
- Canonical GDD v1.3.0 on `main`: unchanged.
- This decision is recorded on the CLF-016 working branch and does not create a new canonical GDD release.
