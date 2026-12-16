# SYS-002 — Family Brawl
## FB-DEC-01 — Approved functional structure

**Approval date:** 16 December 2026  
**Status:** approved_without_reservation  
**Scope:** Family Brawl functional domain model for product V1  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner explicitly approved FB-DEC-01 without reservation.

This decision establishes the high-level functional structure of Family Brawl. It does not ratify the detailed lane scheduling algorithm, participant eligibility rules, combat-state carry-over, streak-debuff calibration, scoring formulas, tie handling, reward formulas, or technical payload contracts. Those remain open for research and separate approval.

## 2. Approved functional rules

1. Family Brawl is a cross-server PvP event involving families.
2. Each daily confrontation is between two families.
3. A daily confrontation contains three distinct lanes: top, middle, and bottom.
4. Each lane contains an ordered list of participants.
5. Each lane resolves a sequence of individual 1v1 combat instances.
6. Winners remain eligible to continue within the lane according to the lane's successive-combat / rematching mechanism; the exact scheduling algorithm remains subject to further audit.
7. A lane is won when one family has eliminated all opposing participants available in that lane.
8. The daily confrontation is won by the family that wins at least two of the three lanes.
9. The weekly event aggregates the daily confrontations and associated rankings/settlements.

## 3. Architectural boundary

The approved structure implies distinct functional result levels:
- individual duel: CombatResult;
- lane resolution: lane-level result, name and schema pending;
- daily family confrontation: MatchResult;
- weekly Family Brawl event: event-level result, name and schema pending.

These names are descriptive placeholders, not approved schema identifiers. This decision does not approve any OutcomeKind, PayloadType, PayloadSchemaVersion, ModePolicyId, CombatInstance, MatchSession, EventSession, or persistent storage contract.

## 4. Explicitly open questions

The following remain unapproved and must be investigated before the Family Brawl audit can close:
- exact lane duel scheduling / winner re-entry and opponent selection;
- whether HP, shields, resources, cooldowns, temporary effects, and other combat state persist or reset between successive duels;
- consecutive-win debuff thresholds, magnitudes, affected attributes, application timing, stacking, and reset;
- tie, timeout, invalid participant, and empty-lane behavior;
- exact participant eligibility and roster-lock rules;
- current matchmaking and group formation;
- individual kill points, family battle points, weekly rankings, and reward settlement formulas;
- current event calendar and regional/server-time behavior.

## 5. Evidence and source limitations

The high-level structure is supported by:
- Theria Games, Legend of Mushroom Family Guide (Family Brawl section): https://theriagames.com/legend-of-mushroom/guides/family
- Guides by Grace, Family Brawl: https://guidesbygrace.uk/family-brawl
- Ichiro Kanamori, Guide for Clan Leaders: How to Fight in Clan Brawl, 9 March 2024: https://note.com/ichiro2077/n8f3583268378
- Kinoko Wiki, 菌族乱闘 (community-maintained Japanese reference): https://kinoko-wiki.com/?菌族乱闘
- May 2025 update notes report weekly rather than seasonal settlement and an increase of the personal kill-point claim limit to 20: https://dbk589trlnxim.cloudfront.net/fr/blog/updates/legend-of-the-mushroom-brave-3000-free-draws/lotmb-season-4-update-fr.html

Some detailed rules in community guides may be version- or region-specific. Numeric values and edge-case behavior are not accepted solely on the basis of these sources.

## 6. Status boundary

- FB-DEC-01: approved.
- Detailed Family Brawl mechanics: under_audit.
- Mode-specific result contracts: not_approved.
- Implementation: not_started.
- Tests: not_executed.
- Canonical GDD v1.3.0 on main: unchanged.
- This decision is recorded on the CLF-016 working branch and does not create a new canonical GDD release.
