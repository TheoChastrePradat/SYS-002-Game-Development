# SYS-002 — Family Brawl
## FB-DEC-05 — Consecutive-win debuff calibration and daily reset

**Approval date:** 16 December 2026  
**Status:** approved  
**Scope:** Family Brawl — product V1  
**Extends:** FB-DEC-04 (functional consecutive-win debuff mechanism)  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner explicitly approves the numerical ATK/DEF debuff calibration and the daily reset boundary defined in this decision.

These values are the normative SYS-002 V1 design values. They are a deliberate game-design calibration for SYS-002 and are not a claim that the current Legend of Mushroom Global/European client uses the same values.

## 2. Approved numerical calibration

The active debuff is determined by the participant's consecutive wins in the current daily Family Brawl confrontation.

| Consecutive wins | ATK reduction | DEF reduction | Effective multiplier |
|---:|---:|---:|---:|
| 0–2 | 0% | 0% | ×1.00 |
| 3–4 | 15% | 15% | ×0.85 |
| 5–6 | 25% | 25% | ×0.75 |
| 7–9 | 50% | 50% | ×0.50 |
| 10+ | 80% | 80% | ×0.20 |

Both ATK and DEF receive the same tier reduction.

## 3. Tier transition semantics

1. A participant reaches a tier when their consecutive-win counter reaches the tier's lower bound.
2. The tier applies to subsequent CombatInstances, not retroactively to the duel that produced the threshold-reaching victory.
3. The active tier is the highest tier reached by the participant in the current daily confrontation.
4. A higher tier replaces the previous tier. Tier reductions are not cumulative or additive.
5. The 0–2 range has no Family Brawl consecutive-win debuff.

Examples:
- after the third consecutive win, subsequent duels use ATK/DEF ×0.85;
- after the fifth consecutive win, subsequent duels use ATK/DEF ×0.75, replacing ×0.85;
- after the seventh consecutive win, subsequent duels use ATK/DEF ×0.50, replacing ×0.75;
- after the tenth consecutive win, subsequent duels use ATK/DEF ×0.20, replacing ×0.50.

The existing FB-DEC-02 rule remains in force: a participant who loses is removed from that lane's remaining sequence and cannot continue that sequence's win streak.

## 4. Approved daily reset boundary

The consecutive-win counter and its active debuff are scoped to one daily Family Brawl confrontation.

At the beginning of each new daily confrontation:
- each participant's consecutive-win counter is initialized to zero for that daily match;
- no consecutive-win count is carried over from a previous day's confrontation;
- no active consecutive-win ATK/DEF debuff is carried over from a previous day's confrontation.

The Wednesday, Thursday, and Friday confrontations are separate daily scopes. A participant who ended Wednesday with an active debuff begins Thursday at zero wins and without that debuff; the same rule applies from Thursday to Friday.

Within a daily confrontation, the participant-scoped counter continues across successive duels in the same lane sequence as defined by FB-DEC-04 and FB-DEC-02.

## 5. Interaction with other approved rules

- FB-DEC-02 continues to define two ordered family queues per lane, loser removal, and winner re-enqueueing.
- FB-DEC-03 continues to define winner HP carry-over within the same lane sequence, subject to its existing current-version verification caveat for Legend of Mushroom.
- FB-DEC-04 continues to define the participant-scoped counter, ATK/DEF-only debuff, subsequent-combat application, and replacement (not additive stacking) of tiers.
- This decision does not change HP carry-over, shields, energy, cooldowns, summons, temporary effects, companion/PAL damage, resistances, or any other combat state.
- The exact Modifier & Snapshot Engine calculation stage, modifier group/priority, and base-versus-effective-stat application remain subject to the relevant technical audit. The approved percentage and daily scope must be preserved when those details are specified.

## 6. Relationship to Legend of Mushroom evidence

The historical Japanese in-game hint screenshot documents a different historical calibration (30/50/80/99% at 3/5/7/10+ wins). Public sources do not establish the current Global/European client's exact numeric table or reset boundary.

FB-DEC-05 is an explicit SYS-002 V1 owner design decision. It intentionally selects 15/25/50/80% and a reset at the beginning of each daily confrontation, regardless of whether the source game currently uses those exact values or reset semantics.

Historical research remains useful context but does not override this owner-approved SYS-002 rule.

## 7. Status boundary

- FB-DEC-05: `approved`.
- FB-DEC-04: remains the approved functional mechanism baseline, now numerically calibrated and daily-scoped by FB-DEC-05.
- FB-AUD-003: owner calibration and daily reset resolved; exact calculation-stage integration remains open for technical audit.
- Implementation: `not_started`.
- Tests: `not_executed`.
- No new schema field, OutcomeKind, PayloadType, PayloadSchemaVersion, ModePolicyId, or storage contract is approved by this decision.
- Canonical GDD v1.3.0 on `main`: unchanged.
- This decision is recorded on the CLF-016 working branch and does not create a new canonical GDD release.
