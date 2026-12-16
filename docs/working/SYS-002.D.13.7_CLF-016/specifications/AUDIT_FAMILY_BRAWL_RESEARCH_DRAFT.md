# SYS-002 — Family Brawl
## Functional research audit — draft 0.1

**Reference date:** 16 December 2026  
**Product scope:** V1 — included  
**Approved decisions:** FB-DEC-01, FB-DEC-02, FB-DEC-03  
**Audit status:** under_audit  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Purpose and evidence policy

This document records research findings for Family Brawl after the owner approved FB-DEC-01. It is a research/audit draft, not a normative specification. It must not be used to implement unresolved mechanics.

Evidence is classified as:
- **Strong:** corroborated by multiple independent guides or a documented game update.
- **Moderate:** one detailed guide or one update-note compilation.
- **Weak / disputed:** isolated player testimony, old screenshots, conflicting community values, or ambiguous translation.

Regional/version differences remain possible. Japanese community sources are not automatically assumed to describe the current Global/European client.

## 2. Findings supported by the available sources

### 2.1 Event structure and schedule

The event is a cross-server family-versus-family competition. A typical weekly group contains four families, which face each other across three daily rounds (Wednesday, Thursday, Friday). Some community sources report that groups may contain only two families or that no opponent group may be available.

The commonly documented server-time schedule is:
- Monday 00:00–24:00: automatic registration, provided the family meets the minimum-size condition.
- Tuesday 00:00–06:00: matchmaking.
- Tuesday 06:00–24:00: participant lane selection.
- Wednesday–Friday 00:00–19:00: daily adjustment window.
- Wednesday–Friday 19:00–20:00: waiting/lock window.
- Wednesday–Friday 20:00–22:00: automatic battle resolution.
- After 22:00: daily settlement/rewards.

The May 2025 update notes report that seasonal settlement was replaced by weekly settlement. The schedule and all times are server-time descriptions and require regional/client verification before being made normative.

Evidence:
- Altema, updated 1 July 2026: https://altema.jp/kinokodensetsu/kinzokurantou
- AppMedia, 5 July 2024: https://appmedia.jp/kinokodensetsu/77638336
- Theria Games, Family guide: https://theriagames.com/legend-of-mushroom/guides/family
- May 2025 update notes: https://dbk589trlnxim.cloudfront.net/fr/blog/updates/legend-of-the-mushroom-brave-3000-free-draws/lotmb-season-4-update-fr.html

### 2.2 Lanes and daily match result

The approved FB-DEC-01 structure is corroborated:
- three lanes (top, middle, bottom);
- an ordered participant list per lane;
- automated 1v1 combat sequences within each lane;
- a lane ends when one family has no remaining available participants;
- the daily family confrontation is won by winning at least two of the three lanes.

A three-lane sweep may yield more league/ranking points than a 2–1 win; this is reported by Altema. The exact points formula is not published in the sources reviewed.

### 2.3 Participation capacity and allocation

A September 2024 update-note compilation reports:
- family maximum size increased from 90 to 110;
- maximum participants per Family Brawl lane increased to 60.

A later update-note compilation reports that automatic lane allocation was optimized so that only the top 30 members among those inactive for seven days are automatically allocated. This must not be interpreted as a general 30-player lane limit.

The current minimum registration condition is reported as at least 20 family members. The precise eligible-member snapshot and join/transfer cutoff require further verification.

Evidence:
- Theria Games update compilation: https://theriagames.com/legend-of-mushroom/guides/leaks
- Altema, updated 1 July 2026: https://altema.jp/kinokodensetsu/kinzokurantou

### 2.4 Preparation, adjustment and information visibility

Community guides report:
- players select one of the three lanes during Tuesday preparation;
- players can move between lanes during preparation;
- after preparation, leaders/elders can reorder participants within a lane and swap entire lane assignments, but cannot freely move individual members between lanes;
- participants can change battle plans (equipment, skills, Pals, etc.) until 19:00 on each battle day;
- the top three opposing participants in each lane are hidden during adjustment;
- changes are locked during the 19:00–20:00 waiting period.

The exact authority matrix (leader vs elder vs participant), persistence of plan changes between daily rounds, and snapshot time of the effective build are not yet fully established.

Evidence:
- Ichiro Kanamori, 9 March 2024: https://note.com/ichiro2077/n/n8f3583268378
- Guides by Grace: https://guidesbygrace.uk/family-brawl
- Altema: https://altema.jp/kinokodensetsu/kinzokurantou

### 2.5 Matchmaking

Older guides describe grouping by family rank, often four families per group. Later update-note compilations report that the Family Brawl matching score/rules were optimized and that families are evaluated using:
- all-time highest Power;
- current Power;
- current points.

The weights, exact score formula, tie-break order, and current group-construction algorithm are unknown. Therefore, “same rank only” is insufficient as a normative description.

Evidence:
- Theria Games update compilation: https://theriagames.com/legend-of-mushroom/guides/leaks
- AppMedia: https://appmedia.jp/kinokodensetsu/77638336

### 2.6 Consecutive-win combat-state effects

Multiple sources confirm that successive victories cause an ATK/DEF reduction intended to prevent one powerful participant from clearing an entire lane without counterplay.

The numeric thresholds and magnitudes conflict:
- A 2024 in-game hint screenshot reproduced by a Japanese guide reports 3 wins: −30%, 5 wins: −50%, 7 wins: −80%, 10+ wins: −99%.
- AppMedia's guide reports 3: −30%, 5: −50%, 7: −80%, 10: −90%.
- A Japanese community wiki search result reports 3: −30%, 4: −50%, 5: −80%.
- A July 2025 Reddit discussion contains unverified player recollection of different values.

No numeric debuff value is accepted as normative. It is also unresolved whether the count resets on defeat, lane completion, daily round completion, or another boundary.

Evidence:
- Ichiro Kanamori guide and embedded game hint screenshot: https://note.com/ichiro2077/n/n8f3583268378
- AppMedia: https://appmedia.jp/kinokodensetsu/77638336
- Kinoko Wiki search reference: https://kinoko-wiki.com/?菌族乱闘=
- Reddit discussion: https://www.reddit.com/r/LegendsofMushrooms/comments/1lpq0xi

### 2.7 HP carry-over

Two independent Japanese community guides explicitly report that a surviving winner enters the next Family Brawl duel with their **current remaining HP**, rather than receiving a full HP restoration:
- OroOro Blog (27 March 2024) states that a winning player "maintains current HP" and enters the next battle.
- Kinoko Tei Taka's guide states that the HP gauge carries over and recommends including recovery effects in the build.

The owner approved this functional HP carry-over rule in FB-DEC-03, with an explicit version-verification caveat. The approved rule is that the winner's remaining HP at the end of a duel is carried forward as the HP state for that participant's next duel in the same lane sequence; re-enqueueing does not itself trigger full HP restoration.

Both sources are community guides from 2024. No official rule text or independent current Global/European-client verification was found in this research pass.

Current audit confidence: **moderate** for the historical mechanic; **current-version applicability pending confirmation**. The functional rule is owner-approved for V1, while verification against the current Global/European client remains an outstanding evidence task.

The evidence does not establish:
- whether HP is copied as an absolute value or represented by a normalized ratio when combatants have different maximum HP between rounds;
- whether any between-duel healing or automatic recovery is applied in addition to the retained HP;
- whether the rule differs by region/client version;
- carry-over/reset behavior for shields, energy, cooldowns, temporary effects, summons, or other combat resources.

Evidence:
- OroOro Blog, "菌族は乱闘・商店とメリットばかり！", 27 March 2024: https://www.orooroktgameblog.net/entry/2024/03/27/164817
- Kinoko Tei Taka, "キノ帝たかのブログ", Family Brawl section: https://ameblo.jp/1421taka/

### 2.8 Scoring and settlement

The available sources support distinct score/reward layers:
- daily win/loss rewards;
- personal points associated with defeating opponents;
- family battle points / shop currency;
- weekly personal ranking;
- weekly family ranking and settlement rewards.

Update-note compilations report that personal-point acquisition was adjusted so that defeating an opponent with lower all-time Power does not reduce points, while defeating an opponent with higher all-time Power grants additional points. Later notes describe a limit of 20 point-earning defeats. The exact reset scope of that limit and the complete point formula are not established.

The 2025 update notes confirm weekly settlement replacing seasonal settlement. Exact reward tables and formulas are version-dependent and are outside the combat-result contract unless explicitly required by product scope.

Evidence:
- Theria Games update compilation: https://theriagames.com/legend-of-mushroom/guides/leaks
- May 2025 update notes: https://dbk589trlnxim.cloudfront.net/fr/blog/updates/legend-of-the-mushroom-brave-3000-free-draws/lotmb-season-4-update-fr.html
- AppMedia: https://appmedia.jp/kinokodensetsu/77638336

## 3. Open audit register

| ID | Topic | Current finding | Status |
|---|---|---|---|
| FB-AUD-001 | Lane scheduling / survivor re-entry | Owner approved two ordered family queues: next eligible participants are paired; loser is removed; winner returns to the tail of their own queue. Exact scheduler cadence, queue-head selection semantics, temporarily unavailable participants and cross-lane interleaving remain open | conceptual_model_approved; scheduler_details_open |
| FB-AUD-002 | HP persistence | FB-DEC-03 approves carry-over of the winner's remaining HP into their next duel in the same lane; two 2024 Japanese guides corroborate the historical rule; current Global/European-client applicability remains to be verified | approved_with_version_verification_caveat |
| FB-AUD-003 | Win-streak debuff | ATK/DEF reduction confirmed in principle; thresholds and magnitudes conflict across sources | unresolved_conflict |
| FB-AUD-004 | Other combat resources | Shield, energy, cooldown, summon, temporary-effect and modifier persistence/reset are undocumented | open |
| FB-AUD-005 | Tie / timeout | No reliable Family Brawl-specific rule found for a duel timeout or tie | open |
| FB-AUD-006 | Empty lane / empty roster | Default lane loss is implied by strategy advice but not established as a formal rule; both-empty behavior unknown | open |
| FB-AUD-007 | Eligibility and roster lock | 20-member family threshold and Monday registration are supported; exact individual eligibility cutoff and transfer-lock edge cases require confirmation | partially_resolved |
| FB-AUD-008 | Matchmaking | All-time highest Power, current Power and current points are reported as matching inputs; weights and algorithm unknown | partially_resolved |
| FB-AUD-009 | Personal and family scoring | Point layers and weekly settlement known; exact formulas and cap reset scope unknown | open |
| FB-AUD-010 | Lane capacity / auto-allocation | 60 per lane, 110 family max and top-30 inactive auto-allocation are reported by update-note sources; verify target client | partially_resolved |
| FB-AUD-011 | Build snapshot boundary | Plans are editable until 19:00; exact snapshot/effective-stat capture point not proven | open |
| FB-AUD-012 | Event group schedule | Four-family group and three daily matchups are typical; two-family/no-match exceptions reported | partially_resolved |

## 4. Important architectural implications (not approved contracts)

- A lane is an orchestration unit containing multiple individual CombatInstances; it is not itself a single 1v1 CombatInstance.
- A participant who wins may participate in further CombatInstances within the same lane sequence.
- FB-DEC-02 establishes two ordered per-family queues: pair the next eligible participant from each queue, remove the loser, and append the winner to the tail of their own queue. This is a functional rule, not a prescribed data structure or execution cadence.
- FB-DEC-03 approves carrying the winner's remaining HP into their next CombatInstance in the same lane sequence; the lane orchestrator must preserve this HP state across that transition.
- This decision concerns HP only and does not imply persistence or reset behavior for any other combat resource.
- The streak debuff is a mode-specific modifier/state applied across successive duels; its exact counter scope and modifier semantics must be specified before integration with the Modifier & Snapshot Engine.
- Personal points, family battle points, daily match victory and weekly ranking are separate result/settlement layers. They must not be collapsed into the individual CombatResult payload.
- FB-DEC-01's conceptual levels remain: CombatResult → lane-level result → MatchResult → weekly event result. Concrete identifiers and schemas remain unapproved.

## 5. FB-DEC-02 approved decision and remaining FB-AUD-001 work

The owner approved FB-DEC-02 without reservation. The functional lane model is now:
1. maintain two logically distinct ordered queues, one per family;
2. select the next eligible participant from each queue and pair them in one 1v1 CombatInstance;
3. remove the loser from the lane sequence;
4. append the winner to the tail of their own family's queue;
5. continue until one family's queue has no eligible participant remaining.

The decision establishes queue semantics only. The following FB-AUD-001 details remain open:
- whether queue heads are selected simultaneously or by a sequential scheduler;
- scheduler cadence, batching, and interleaving with other lanes;
- exact eligibility predicate and treatment of temporarily unavailable participants;
- behavior when a combat produces no ordinary winner (tie, timeout, invalid result, disconnect, cancellation).

No combat-state persistence rule is inferred from winner re-enqueueing.

## 6. FB-DEC-03 approved decision — winner HP carry-over

The owner approved FB-DEC-03 with a version-verification caveat. The approved functional rule is:

- after a CombatInstance produces a winner, that participant's remaining HP at combat termination is carried forward as the HP state for their next CombatInstance in the same lane sequence;
- re-enqueueing the winner does not itself trigger a full HP restoration;
- the rule applies only to HP and does not establish persistence/reset behavior for shields, energy, cooldowns, temporary effects, summons, or other resources;
- any separate between-duel healing or automatic recovery, if present in the target version, must be researched explicitly and must not be conflated with a full HP reset.

Evidence:
- OroOro Blog, 27 March 2024: https://www.orooroktgameblog.net/entry/2024/03/27/164817
- Kinoko Tei Taka: https://ameblo.jp/1421taka/

**Evidence limitation:** both sources are community-authored and date from 2024. Current Global/European-client applicability has not been independently verified. FB-AUD-002 is therefore functionally approved, with current-version verification still pending.

No persistence rule for other combat resources is created by FB-DEC-03.
