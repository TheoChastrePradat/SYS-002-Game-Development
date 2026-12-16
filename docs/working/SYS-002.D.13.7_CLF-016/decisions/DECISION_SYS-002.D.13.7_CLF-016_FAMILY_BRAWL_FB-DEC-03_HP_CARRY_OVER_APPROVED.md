# SYS-002 — Family Brawl
## FB-DEC-03 — Winner HP carry-over between successive lane duels

**Approval date:** 16 December 2026  
**Status:** approved_with_version_verification_caveat  
**Scope:** HP continuity for a surviving participant between successive 1v1 combats in the same Family Brawl lane, product V1  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner explicitly approved FB-DEC-03 with the reservation that applicability to the current Global/European version of Legend of Mushroom must still be verified.

The reservation concerns evidence currency and client/version applicability. It does not withdraw approval of the functional rule as the best-supported V1 behavior.

## 2. Approved functional rule

When a participant wins a Family Brawl lane duel and is re-enqueued under FB-DEC-02:

1. The participant's remaining HP at the termination of the winning CombatInstance is carried forward as the HP state for that participant's next CombatInstance in the same lane sequence.
2. Re-enqueueing the winner does not, by itself, trigger a full HP restoration.
3. This rule concerns HP only. It does not establish persistence, reset, or restoration behavior for shields, energy, cooldowns, temporary effects, summons, or any other combat resource.
4. Any separate between-duel healing or automatic recovery effect, if present in the target game version, must be researched and modeled explicitly. It must not be silently conflated with a full HP reset or inferred from this decision.

The rule applies to successive duels within the same lane sequence. It does not establish HP continuity across different lanes, daily Family Brawl rounds, separate events, or separate event instances.

## 3. Evidence and version-verification caveat

Two independent Japanese community guides from 2024 explicitly report that a surviving winner retains their current remaining HP when entering the next Family Brawl duel:

- OroOro Blog, “菌族は乱闘・商店とメリットばかり！” (27 March 2024): https://www.orooroktgameblog.net/entry/2024/03/27/164817
- Kinoko Tei Taka, Family Brawl guide section: https://ameblo.jp/1421taka/

These sources converge on the historical mechanic. They are community-authored and date from 2024. No official rule text or independent confirmation from the current Global/European client was established in this audit pass.

**Required follow-up:** verify the rule in the current Global/European game client or obtain a current authoritative source before treating the rule as version-verified. Until then, retain the approved functional rule with `current_version_verification_pending`.

## 4. Explicit non-implications

FB-DEC-03 does not approve:
- carry-over or reset behavior for shields, energy, cooldowns, temporary effects, summons, or other resources;
- the existence, timing, magnitude, or eligibility conditions of between-duel healing;
- any HP normalization rule if maximum HP changes between duels;
- HP persistence after defeat;
- persistence across lanes, daily rounds, weekly events, or event instances;
- any schema field, OutcomeKind, PayloadType, PayloadSchemaVersion, ModePolicyId, or storage contract.

## 5. Architectural implication (descriptive, not a schema approval)

The lane orchestration must preserve the winning participant's remaining HP as state input for that participant's next CombatInstance in the same lane sequence. The exact state-transfer representation and interaction with the Modifier & Snapshot Engine remain subject to the relevant audits.

## 6. Status boundary

- FB-DEC-03: `approved_with_version_verification_caveat`.
- FB-AUD-002: functional rule approved; current Global/European version verification pending.
- FB-AUD-004: other combat-resource persistence/reset remains open.
- Implementation: `not_started`.
- Tests: `not_executed`.
- Canonical GDD v1.3.0 on `main`: unchanged.
- This decision is recorded on the CLF-016 working branch and does not create a new canonical GDD release.
