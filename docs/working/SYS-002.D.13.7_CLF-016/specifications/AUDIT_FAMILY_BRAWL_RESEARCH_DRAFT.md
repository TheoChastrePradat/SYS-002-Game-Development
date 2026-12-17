# SYS-002 — Family Brawl
## Functional research audit — draft 1.4

**Reference date:** 17 December 2026  
**Product scope:** V1 — included  
**Approved decisions:** FB-DEC-01, FB-DEC-02, FB-DEC-03, FB-DEC-04, FB-DEC-05, FB-DEC-06, FB-DEC-07, MOD-FB-001, MOD-FB-002, MOD-FB-003, MOD-FB-004  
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

### 2.6 Consecutive-win combat-state debuff

The existence of a Family Brawl debuff tied to a participant's consecutive wins is supported by several sources. The current Altema guide, updated 1 July 2026, still describes a stat debuff based on consecutive-win count, but does not publish numeric thresholds. The Japanese in-game hint screenshot reproduced in the 9 March 2024 Ichiro Kanamori guide is the strongest available evidence for the historical numerical table.

#### 2.6.1 Conflicting numerical evidence

| Source | Reported consecutive-win thresholds | Reported ATK / DEF reduction | Evidence assessment |
|---|---|---|---|
| In-game hint screenshot reproduced by Ichiro Kanamori, 9 March 2024 | 3 / 5 / 7 / 10+ | 30% / 50% / 80% / 99% | Strongest historical evidence: direct capture of the game's hint UI |
| AppMedia, 5 July 2024 | 3 / 5 / 7 / 10 | 30% / 50% / 80% / 90% | Detailed guide, but conflicts with the game-hint screenshot at the final tier |
| Kinoko Wiki community page | 3 / 4 / 5 | 30% / 50% / 80% | Community-maintained reference; conflicts on thresholds and has no cited in-game capture |
| Reddit discussion, 2–5 July 2025 | A commenter recalls 3 wins = 15%, 4 wins = 25%; another suggests 10/15/20/25 increasing by 5 | 15% / 25% (anecdotal) | Low confidence: isolated player recollection, no screenshot or controlled test |
| Altema, updated 1 July 2026 | Consecutive-win count, no numerical tiers | ATK/DEF stat reduction, values omitted | Useful current evidence that the mechanic still exists in the Japanese client; does not validate the barème |

The Japanese in-game hint image states:
- 3 consecutive wins: ATK and DEF reduced by 30%;
- 5 consecutive wins: ATK and DEF reduced by 50%;
- 7 consecutive wins: ATK and DEF reduced by 80%;
- 10 or more consecutive wins: ATK and DEF reduced by 99%.

The 99% figure is legible in the original game-hint capture. AppMedia reports 90% at 10 wins, so the discrepancy cannot be silently normalized. The Reddit 15% / 25% recollection is not corroborated by another Family Brawl source. Those figures resemble the separate Age of Discovery kill-streak debuff table (3–4 kills: 15%; 5–6 kills: 25%), but this resemblance does not prove that the Reddit commenter confused the two modes.

**Do not conflate Family Brawl with Age of Discovery or other PvP activities.** The Age of Discovery guide describes a different kill-streak mechanic with time-based decay; it is not evidence for Family Brawl.

#### 2.6.2 What is established versus unresolved

Established with reasonable confidence:
- Family Brawl has a consecutive-win-related debuff.
- ATK and DEF are the attributes explicitly named by the historical in-game hint.
- The mechanism is intended to prevent a single powerful participant from clearing a lane without meaningful resistance, according to AppMedia's explanation.
- A current Japanese guide (July 2026) still refers to a debuff based on consecutive-win count.

Not established for the current Global/European client:
- exact current thresholds and percentages;
- whether the historical 3/5/7/10+ and 30/50/80/99 table remains current;
- whether the debuff value at each threshold replaces the previous tier or stacks additively;
- whether it applies to the next duel after the threshold win or at another calculation boundary;
- whether ATK and DEF reductions are applied to base attributes, effective attributes, or a later calculation stage;
- whether other attributes (HP, companion damage, damage multipliers, resistances) are affected;
- whether the streak counter is scoped to one lane, one daily confrontation, or a larger event period;
- what resets the counter/debuff between Wednesday/Thursday/Friday rounds or after a lane reassignment.

Under FB-DEC-02, a participant who loses is removed from that lane's sequence. Therefore, a defeated participant cannot continue building a win streak in that same lane sequence. This does not establish whether the counter resets or persists when a new daily confrontation begins.

**Audit conclusion:** the existence and purpose of the debuff are supported. The 2024 in-game hint is the strongest historical numeric evidence, but no numerical barème is accepted as normative for V1 until verified against the current Global/European client.

Evidence:
- Ichiro Kanamori, 9 March 2024, including original in-game hint screenshot: https://note.com/ichiro2077/n/n8f3583268378
- Original in-game hint screenshot: https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200
- AppMedia, 5 July 2024: https://appmedia.jp/kinokodensetsu/77638336
- Kinoko Wiki community reference: https://kinoko-wiki.com/?菌族乱闘=
- Reddit discussion, 2–5 July 2025: https://www.reddit.com/r/LegendsofMushrooms/comments/1lpq0xi
- Altema, updated 1 July 2026: https://altema.jp/kinokodensetsu/kinzokurantou
- Separate Age of Discovery debuff table (not Family Brawl): https://theriagames.com/legend-of-mushroom/guides/age-of-discovery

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
| FB-AUD-003 | Win-streak debuff | FB-DEC-04/05/07 and MOD-FB-001/002/003/004 approved. MOD-FB-004 closes the daily-state records and exactly-once lane-result application; FB-DEC-07 resolves lifecycle admission semantics. MOD-FB-005 proposes the versioned per-duel initialization payload and ParticipantId-to-ActorId binding; owner approval and CLF-016 compatibility review are pending. D.7 snapshot integration, lane reassignment and no-winner edge cases remain open | owner_calibration_approved; daily_reset_approved; lifecycle_admission_semantics_approved; MOD-FB-001_002_003_004_approved; MOD-FB-005_proposed_not_approved; initialization_and_cross_contract_review_open |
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
- FB-DEC-04/05 and MOD-FB-001/002/003 establish the counter/tier behavior, independent modifier groups, actor/target eligibility, Pal exclusion, contextual stat resolution and snapshot/cache isolation. MOD-FB-004 approves the event-level daily-state records, daily initialization gate and idempotent lane-result transition. The remaining audit includes the D.7 owner-snapshot integration, stable participant identity mapping, lane-reassignment/no-winner edge cases and indirect-source attribution.
- Under FB-DEC-02, a defeated participant leaves the lane sequence and cannot continue a streak in that same lane run. FB-DEC-05 separately and normatively defines the daily reset for SYS-002 V1; this is not inferred from queue removal.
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

## 7. FB-DEC-04 approved decision — consecutive-win debuff mechanism

The owner approved FB-DEC-04 with numerical calibration pending. The approved functional rules are:

1. Maintain an individual consecutive-win counter for each participant within their active Family Brawl lane sequence.
2. Increment that participant's counter by one when they win a 1v1 CombatInstance and are re-enqueued under FB-DEC-02.
3. When a threshold is reached, apply a temporary Family Brawl debuff affecting ATK and DEF for subsequent combat participation. The completed CombatInstance that produced the threshold-reaching victory is not retroactively modified.
4. The active debuff corresponds to the highest threshold tier reached. A newly reached tier replaces the previous active tier; reductions from multiple tiers are not added together.
5. A participant who loses is removed from the lane sequence under FB-DEC-02 and cannot continue accumulating wins in that same lane sequence.

### 7.1 Explicitly pending

- Current Global/European numeric thresholds and percentages for the source game Legend of Mushroom remain unverified; they do not override the approved SYS-002 V1 calibration in FB-DEC-05.
- The historical Japanese table (3/5/7/10+ wins = 30/50/80/99%) remains historical evidence only and is not normative for SYS-002 V1.
- Whether the source game resets or preserves its streak across daily confrontations remains a source-game research question. For SYS-002 V1, FB-DEC-05 already approves a reset at the beginning of each daily confrontation.
- Behavior across lane reassignment or separate event instances remains to be specified where applicable.
- Concrete materialization of the participant daily state and atomic compilation of the approved tier into each new `CombatInstance` remain open.
- MOD-FB-003 approves the stat-resolution context/projection needed to expose player-action ATK with the Family Brawl group and the owner's ATK reference for Pal damage calculations without that group. Verification against D.7's snapshot dependency remains open.
- Edge cases for reflected damage, detached/triggered components and causal source attribution remain to be audited.
- Interaction with other Family Brawl mode modifiers and temporary effects beyond the already approved group and snapshot rules remains to be audited.

The 2024 in-game hint remains the strongest historical numerical evidence, but sources conflict: AppMedia reports 90% at 10 wins, while a community reference gives different thresholds. Current Global/European calibration has not been verified. No numeric value may be hard-coded as an approved V1 rule solely on the basis of FB-DEC-04.

### 7.2 Architectural boundary

The lane orchestration must maintain participant-scoped consecutive-win state for the active daily confrontation and make the active ATK/DEF debuff available to subsequent `CombatInstance` instances after the relevant threshold is reached. FB-DEC-05 fixes the daily reset for SYS-002 V1.

MOD-FB-001/002/003 now approve the functional modifier groups, calculation order, actor/target eligibility, contextual stat-resolution purposes, Pal owner-ATK exclusion and snapshot/cache invariants. The persistent state representation, reset transaction ordering, and integration of the owner-ATK projection with the D.7 snapshot dependency remain subject to technical audit.

FB-DEC-04/05 and MOD-FB-001/002/003 create no persistent schema fields, `OutcomeKind`, `PayloadType`, `PayloadSchemaVersion`, `ModePolicyId`, or storage contract.

## 8. FB-AUD-003 — deeper calibration and reset-scope research (draft 0.4)

### 8.1 Historical numerical table: primary evidence confirmed

The original in-game hint screenshot reproduced in Ichiro Kanamori's guide dated 9 March 2024 is directly readable. It explicitly states:
- 3 consecutive wins: ATK and DEF −30%;
- 5 consecutive wins: ATK and DEF −50%;
- 7 consecutive wins: ATK and DEF −80%;
- 10 or more consecutive wins: ATK and DEF −99%.

This confirms the historical Japanese-client table as 30/50/80/99. It does not establish that the current Global/European client still uses the same table.

Conflicting secondary material remains:
- AppMedia (5 July 2024) reports 30/50/80/90 at 3/5/7/10 wins.
- Kinoko Wiki reports 30/50/80 at 3/4/5 wins.
- A Reddit comment (5 July 2025) recalls 15% at 3 wins and 25% at 4 wins, without screenshot or controlled evidence. This is not sufficient to overturn the original in-game hint and may refer to another mode or be an inaccurate recollection.

The 99% screenshot is the strongest historical source. The AppMedia 90% value remains a secondary-source conflict; it must not be used to rewrite the primary evidence.

### 8.2 Official change to the debuff's affected attributes

The Japanese App Store release notes for version 2.0.34 (14 February 2025) explicitly state that the debuff-induced reduction of Companion/PAL damage was removed from both Mushroom Parking Wars and Family Brawl.

This is an official change record for the Japanese client. It supports the current design boundary that Companion/PAL damage should not be assumed to remain affected by the Family Brawl debuff. It does not prove that no other derived attribute is affected in every regional client.

The Japanese App Store notes for version 2.0.42 (26 August 2025) state that the Family Brawl rule explanation was optimized, but do not disclose new numeric thresholds or percentages.

Altema's Family Brawl guide, updated 1 September 2026, continues to state that a debuff is applied according to consecutive-win count, but provides no numerical table. This supports continued existence of the mechanic in the Japanese client, not the current Global/European calibration.

The current US/Global App Store listing identifies the application as version 2.0.89 in December 2026. Its publicly available release-note extract does not establish the Family Brawl streak table or reset boundary.

### 8.3 Legend of Mushroom reset evidence versus SYS-002 V1 rule

The reviewed Legend of Mushroom sources describe three separate daily battles (Wednesday, Thursday, Friday), each with its own settlement, and AppMedia describes the debuff as operating during a match. However, none of the reviewed public sources explicitly proves whether the source game's streak counter resets between daily confrontations. The current Global/European client's reset behavior therefore remains unknown.

This source-game evidence uncertainty does not affect the SYS-002 V1 rule. The owner has explicitly approved a reset at the beginning of each new daily Family Brawl confrontation in FB-DEC-05. For SYS-002, this is a normative product rule, not a hypothesis.

### 8.4 SYS-002 V1 approved calibration and daily scope

FB-DEC-05 explicitly approves the following V1 calibration:

| Consecutive wins in the current daily confrontation | ATK reduction | DEF reduction |
|---:|---:|---:|
| 0–2 | 0% | 0% |
| 3–4 | 15% | 15% |
| 5–6 | 25% | 25% |
| 7–9 | 50% | 50% |
| 10+ | 80% | 80% |

The tier is exclusive: the highest tier reached replaces the previous tier; reductions are not added together. The tier reached after a victory affects subsequent CombatInstances, not the duel that triggered it.

The counter and active debuff are scoped to one daily confrontation. At the beginning of each new daily confrontation, each participant's counter is initialized to zero and any prior daily Family Brawl streak debuff is cleared. Wednesday, Thursday and Friday are independent daily scopes. Within a daily confrontation, the participant-scoped counter continues across successive duels in the same lane sequence under FB-DEC-02 and FB-DEC-04.

These are approved SYS-002 V1 design rules. They are intentionally distinct from the unverified current Legend of Mushroom Global/European behavior and from the historical Japanese table.

### 8.5 Remaining technical audit requirements

The following are no longer owner-decision blockers for the V1 calibration or daily reset; they are retained only as source-game research questions where explicitly stated:
- Current Legend of Mushroom Global/European numeric thresholds and reset behavior remain unverified and must not be used to override FB-DEC-05.
- MOD-FB-001/002/003 resolve the functional calculation order, independent group semantics, actor/target eligibility, contextual stat-resolution purposes and snapshot/cache invariants; MOD-FB-004 approves the daily-state records and idempotent lane-result application, while FB-DEC-07 completes the daily lifecycle admission semantics.
- MOD-FB-003 approves the `StatResolutionContext` contract and the `PAL_OWNER_ATTACK_REFERENCE` projection. Its integration with the existing D.7 owner-`final_attack` dependency, and the concrete cache-key/isolation implementation, still require contract-level verification before implementation.
- MOD-FB-004 approves the participant-scoped daily-state logical contracts and an initialization gate that prevents the first daily `CombatInstance` from being created until every eligible participant state is durable and verified. The exact immutable per-combat input-reference placement for the pinned daily state revision/counter/tier remains subject to contract-level audit against `DeterministicInputReference`.
- Edge-case source attribution for reflected damage and detached/triggered components remains to be audited.
- Companion/PAL damage reduction was removed by Japanese client update 2.0.34 according to the official release notes; SYS-002 V1 continues to affect ATK and DEF only, as already constrained by FB-DEC-04/05.

### 8.6 Source register

- Original Family Brawl in-game hint screenshot (9 March 2024): https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200
- Ichiro Kanamori, Family Brawl guide (9 March 2024): https://note.com/ichiro2077/n/n8f3583268378
- AppMedia, Family Brawl guide (5 July 2024): https://appmedia.jp/kinokodensetsu/77638336
- Kinoko Wiki, Family Brawl page: https://kinoko-wiki.com/?菌族乱闘=
- Reddit community recollection (2–5 July 2025): https://www.reddit.com/r/LegendsofMushrooms/comments/1lpq0xi
- Japanese App Store version history (versions 2.0.34 and 2.0.42): https://apps.apple.com/jp/app/キノコ伝説-勇者と魔法のランプ/id6473767344?platform=tv
- Altema, Family Brawl guide (updated 1 September 2026): https://altema.jp/kinokodensetsu/kinzokurantou
- Global/US App Store listing (version history): https://apps.apple.com/us/app/legend-of-mushroom/id6475333787
- Guides by Grace, Family Brawl schedule: https://guidesbygrace.uk/family-brawl

### 8.7 Owner decision — FB-DEC-05

The owner approved FB-DEC-05 on 16 December 2026. The decision formalizes the SYS-002 V1 thresholds (3–4: 15%; 5–6: 25%; 7–9: 50%; 10+: 80%, affecting both ATK and DEF), exclusive highest-tier replacement semantics, application to subsequent duels, and reset of both counter and active debuff at the beginning of every daily confrontation. Wednesday, Thursday and Friday are independent daily scopes.

FB-DEC-05 resolves the owner calibration and daily-reset questions for SYS-002 V1. It does not claim that the source game Legend of Mushroom currently uses the same values or reset behavior. MOD-FB-001/002/003/004 subsequently resolve the functional calculation order, modifier grouping, actor/target eligibility, contextual stat resolution, snapshot/cache invariants, participant daily-state contracts and atomic reset/initialization gate. The D.7 snapshot integration and explicit edge cases remain open for technical audit. Implementation remains not_started and tests remain not_executed.


### 8.8 Owner technical decision — MOD-FB-001 and MOD-FB-002

The owner approved MOD-FB-001 and MOD-FB-002 on 16 December 2026. These are normative SYS-002 V1 decisions and do not claim to reproduce undocumented or version-dependent Legend of Mushroom behavior.

**MOD-FB-001 — independent multiplicative groups**

- `FAMILY_BRAWL_ATTACK_DEBUFF` and `FAMILY_BRAWL_DEFENSE_DEBUFF` are independent `GROUP_MULTIPLIER` groups, separate from ordinary global ATK/DEF percentage groups.
- Their magnitudes are represented in basis points: 0, -1,500, -2,500, -5,000 and -8,000 bps for the 0%, 15%, 25%, 50% and 80% tiers respectively.
- The Family Brawl group is applied after ordinary statistical contributions/groups; the base statistic is never mutated. A higher tier replaces the previous Family Brawl magnitude rather than accumulating with it.

**MOD-FB-002 — actor/target eligibility and snapshots**

- The ATK group applies only to offensive actions whose actual `SourceActorId` is the participating player character. Player normal attacks, skills, combos and other player-originated offensive actions are eligible.
- Pal-originated attacks and Pal combos are excluded. Pal damage calculations continue to use the owner's ordinary effective ATK reference without the Family Brawl ATK group; Pal-specific modifiers remain governed by D.13.6.
- The DEF group applies only to the participating player character when that character is the target of an impact. It is evaluated dynamically at impact, including impacts originating from an opposing Pal. The participant's own Pals and unrelated actors do not receive that DEF debuff.
- Player offensive snapshots capture the debuffed ATK at the existing engagement boundary. Pal actions retain their own Pal offensive statistics and snapshots under D.13.6; the owner-ATK dependency consumed by the Pal damage calculator is resolved without the Family Brawl group. D.7 currently specifies that the Pal damage calculator consumes character snapshots, so the exact representation of this context-specific owner-ATK reference in the snapshot/reference consumed by the calculator remains an integration item. Target DEF remains dynamic at impact. Existing snapshots remain immutable.
- Daily counter/tier state is owned by Family Brawl outside a completed `CombatInstance`. The current tier is compiled into temporary contributions when a duel is created; duel contributions are cleaned at finalization; the daily mode state survives until the next daily reset. A threshold-reaching victory affects only the next duel.

### 8.9 Remaining technical audit after MOD-FB-001/002/003/004

MOD-FB-003 closes the functional stat-resolution-context decision, and MOD-FB-004 closes the participant daily-state logical contracts and initialization/reset gate. These approvals do not authorize implementation. The remaining integration work must preserve the approved context and daily-state semantics.

- Verify the `PAL_OWNER_ATTACK_REFERENCE` context against the D.7 owner-`final_attack` dependency and D.13.6 Pal damage formula. D.7 states that the Pal damage calculator consumes character snapshots; determine how the context-specific owner-ATK reference is captured or exposed in the immutable snapshot/reference consumed by that calculator. It must retain ordinary eligible owner contributions while excluding only `FAMILY_BRAWL_ATTACK_DEBUFF`.
- Verify that the effective-stat cache identity isolates contexts whenever their eligible contribution sets differ. A `PLAYER_OFFENSE` result must not leak into `PAL_OWNER_ATTACK_REFERENCE`, and cache recomputation must not mutate an existing `OffensiveSnapshot`.
- MOD-FB-004 approves the participant-scoped daily-state schema and atomic reset/initialization gate. Determine the exact immutable per-combat reference placement for `DailyConfrontationId`, participant `StateRevision`, `ConsecutiveWins` and derived tier by auditing the existing `DeterministicInputReference` and mode-input contracts. Do not add a CLF-016 field without a separate approved contract change.
- Audit causal source attribution for reflected damage and detached/triggered components, preserving the actual `ActionSourceActorId` separately from its owner.

Implementation remains `not_started`; tests remain `not_executed`.


### 8.10 Owner technical decision — MOD-FB-003

The owner approved MOD-FB-003 on 16 December 2026. This is a normative SYS-002 V1 decision and does not claim to reproduce undocumented or version-dependent Legend of Mushroom behavior.

**Context contract**

The Modifier Engine receives an explicit runtime `StatResolutionContext`:

```text
StatResolutionContext
├── StatSubjectActorId
├── ActionSourceActorId
├── ActionOwnerActorId
├── ActionKind
└── ResolutionPurpose
```

The approved `ResolutionPurpose` values are `PLAYER_OFFENSE`, `PAL_OWNER_ATTACK_REFERENCE` and `TARGET_DEFENSE_AT_IMPACT`. `ActionKind` reuses the existing canonical action-kind catalog; MOD-FB-003 creates no new action kinds.

- `PLAYER_OFFENSE`: the subject and actual source are the participating player character. `FAMILY_BRAWL_ATTACK_DEBUFF` is eligible. The resulting ATK is captured at the existing player-action engagement/snapshot boundary.
- `PAL_OWNER_ATTACK_REFERENCE`: the subject is the Pal owner, the actual source is the Pal, and the action owner is the Pal owner. Ordinary eligible owner ATK contributions remain; `FAMILY_BRAWL_ATTACK_DEBUFF` is excluded. This context resolves the owner-ATK dependency consumed by Pal damage calculations; it does not replace the Pal's own offensive statistics or its own `OffensiveSnapshot`. D.7 specifies that the Pal damage calculator consumes character snapshots; the exact representation of this context-specific owner-ATK reference in the immutable snapshot/reference consumed by the calculator remains an integration item, not a field approved by MOD-FB-003.
- `TARGET_DEFENSE_AT_IMPACT`: the subject is the actual target, and the source remains the actual incoming action source. The participant's `FAMILY_BRAWL_DEFENSE_DEBUFF` is eligible when that participant is the target, including when the incoming source is an opposing Pal. Target DEF remains dynamic at impact.

Eligibility is evaluated against the complete context, not ownership alone. `ActionSourceActorId` and `ActionOwnerActorId` remain distinct. Effective-stat caches must be isolated by the resolution purpose and all context dimensions that can change the eligible contribution set. Cache recomputation must never mutate an existing snapshot.

MOD-FB-003 approves this functional context contract only. It does not approve a persistent context schema, concrete cache implementation, database changes, new result/payload types, implementation or executed tests.


### 8.11 Owner technical decision — MOD-FB-004

The owner approved MOD-FB-004 on 16 December 2026. This is a normative SYS-002 V1 decision. The complete decision record is:

`decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS_APPROVED.md`

The original source proposal is retained at:

`specifications/PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-004_PARTICIPANT_DAILY_STATE_AND_IDEMPOTENT_LANE_TRANSITIONS.md`

Its central recommendation is to keep the participant's daily streak state in a Family Brawl event/lane orchestrator aggregate, outside the lifecycle of any individual `CombatInstance`.

The approved logical records are:

- `FamilyBrawlDailyConfrontation`: pins the daily confrontation ID, event ID, mode-policy version and immutable roster reference; initialization progresses from `INITIALIZING` to `READY` before the lane scheduler may create a duel.
- `FamilyBrawlParticipantDailyState`: keyed by daily confrontation, lane sequence and stable participant identity; stores `ConsecutiveWins` and a state revision. The active tier is derived from the counter and pinned policy version rather than stored as a second mutable value.
- `FamilyBrawlLaneResultApplication`: an immutable idempotency marker keyed by the committed `CombatResultId`, with a lane transition ordinal.

The approved contract requires the lane orchestrator to apply a committed duel result exactly once, atomically updating the approved survivor queues, incrementing the winner's counter and appending the idempotency marker. A new `DailyConfrontationId` creates a fresh zeroed state scope; prior daily records are retained unchanged. A threshold reached by a winner affects only the next duel.

The approval establishes the participant daily-state logical records, atomic initialization/reset gate and exactly-once result-application transition as normative. It does not approve the exact immutable input-reference location for the participant state revision/tier used to create a duel, lane reassignment after daily initialization, stable `ParticipantId` to runtime `ActorId` mapping, no-winner outcomes, physical database schema, changes to CLF-016 records, implementation or executed tests. Those remain explicit follow-up audit items.


### 8.12 Cross-contract coherence findings after MOD-FB-004

**Review status:** partial; no implementation; no amendment to the canonical SYS-002 GDD v1.3.0.

This review checks the approved Family Brawl contracts against the current CLF-016, Character Stats, Modifier & Snapshot, Pal Combat and D.7 owner-ATK dependencies. It records integration findings; it does not silently amend any approved contract.

#### A. Immutable daily-state reference in combat initialization

The CLF-016 `CombatCheckpoint` schema exposes `DeterministicInputReference` through `InputSetId`, `InputSetHash`, `InputSetSchemaVersion` and `CommandStreamId`. The data-schema description states that `InputSetHash` binds the immutable initial inputs (seed, initial state, configuration, initial operations and command-stream identity). The current contract does not define the internal typed schema of the referenced input set or a Family-Brawl-specific initialization payload.

MOD-FB-004 approves the requirement that the immutable initial combat input reference SHOULD pin the `DailyConfrontationId`, each participant's `StateRevision`, `ConsecutiveWins` and derived tier used to compile the duel's modifier contributions. The exact payload representation and placement remain open.

- The `InputSet` referenced by `DeterministicInputReference` is a candidate location for a versioned mode-specific initialization payload, but this location is not yet approved as the concrete schema.
- `DomainExtensionStates` belongs to the per-combat checkpoint `StateSnapshot`; it is not, by itself, a substitute for the immutable initial-input identity.
- No new field is added to `CombatCheckpoint`, `VersionEnvelope` or any other CLF-016 record by MOD-FB-004.
- A separate contract must define how the pinned daily state is represented, hashed, versioned and bound to the combat's runtime participant actors.

#### B. Pal owner-ATK snapshot bridge

The existing contracts establish three facts:

1. D.7.3 specifies that Pal damage calculations use the owner's `final_attack` and consume character snapshots; the calculator must not maintain an independent, potentially desynchronized copy of owner ATK.
2. D.13.5.4 defines an action-scoped immutable `OffensiveSnapshot` containing `SourceActorId`, `OwnerActorId`, stat/modifier revisions and `EffectiveAttackStats`.
3. D.13.6 specifies that Pal actions have their own Pal offensive statistics and `OffensiveSnapshot`, and that Pal impacts consume the Pal snapshot plus eligible owner modifiers. It does not explicitly define the reference path from the owner's character snapshot to the owner-ATK input used by the Pal damage calculator.

MOD-FB-003 approves `PAL_OWNER_ATTACK_REFERENCE`: resolve the owner's ordinary eligible ATK contributions while excluding only `FAMILY_BRAWL_ATTACK_DEBUFF`. It does not approve the concrete snapshot bridge.

The integration must therefore satisfy all of the following without inventing a field or changing D.7/D.13.5/D.13.6:

- Pal damage must not consume the participant's `PLAYER_OFFENSE` ATK value when that value contains the Family Brawl ATK debuff.
- The owner-ATK dependency must retain ordinary eligible owner contributions and exclude the Family Brawl ATK group.
- The solution must preserve D.7's requirement to consume the character snapshot rather than maintain an independent mutable copy.
- The Pal's own offensive statistics and Pal `OffensiveSnapshot` remain distinct from the owner's ATK reference.
- The exact immutable reference/composition mechanism remains open for a separate contract-level decision.

#### C. Stable participant identity versus runtime actor identity

MOD-FB-004 defines `ParticipantId` as a stable cross-duel Family Brawl identity and explicitly distinguishes it from the per-combat runtime `ActorId`. The existing actor contracts distinguish `ActorId`, `OwnerActorId` and `SourceEntityId`, but do not yet define the Family Brawl participant-to-runtime-player-actor binding.

The Family Brawl roster/initialization contract must provide a deterministic mapping for each duel. A runtime `ActorId` must not be reused as the cross-duel participant key merely because it refers to the same player in one `CombatInstance`. `SourceEntityId` must not be assumed to be a participant identity.

#### D. Remaining Family Brawl edge cases

- **Lane reassignment:** MOD-FB-004's logical uniqueness key includes `LaneSequenceId`. Whether reassignment preserves, resets or migrates the streak remains open.
- **No-winner outcomes:** ties, timeouts, disconnects, cancellations and invalid results remain under FB-AUD-005; no queue or streak transition is inferred.
- **Indirect source attribution:** reflected damage and detached/triggered components remain under audit. `ActionSourceActorId` must remain distinct from `ActionOwnerActorId`.

#### E. Coherence conclusion

MOD-FB-004 is coherent with the CLF-016 ownership boundary: daily streak state is owned by the Family Brawl event/lane orchestrator, while checkpoints and results remain scoped to individual `CombatInstance` instances. The approved exactly-once lane transition consumes only a committed `CombatResult` and does not mutate that result.

The daily-state logical contract is approved. FB-DEC-07 resolves the first-admission transition from `READY` to `IN_PROGRESS`, subsequent-duel admission while `IN_PROGRESS`, and the prohibition on new admissions after `COMPLETED`; the completion predicate itself remains open. MOD-FB-005 now proposes the versioned Family Brawl initialization payload and explicit participant/actor binding, but it remains non-normative pending owner approval and CLF-016 compatibility review. The immutable owner-ATK snapshot bridge required by D.7 and MOD-FB-003 remains a separate integration contract. Lane/queue identity is resolved by FB-DEC-06. Lane reassignment, no-winner handling and indirect causal source attribution remain open or must be explicitly scoped out of V1.

Implementation remains `not_started`; tests remain `not_executed`.


### 8.13 Proposed technical contract — MOD-FB-005 (pending owner approval)

**Proposal:** `specifications/PROPOSAL_SYS-002.D.13.7_CLF-016_MOD_FB-005_FAMILY_BRAWL_COMBAT_INITIALIZATION_CONTRACT.md`  
**Status:** `proposed_for_owner_review`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

MOD-FB-005 proposes to place a versioned `FamilyBrawlCombatInitializationPayload` inside the immutable `InputSet` already referenced by CLF-016 `DeterministicInputReference`. The proposal does not add fields to `CombatCheckpoint` or change the approved reference shape.

The proposed payload pins:

- `DailyConfrontationId` and `LaneSequenceId`;
- the exact `ParticipantRosterSnapshotRef` pinned by the daily confrontation;
- exactly two active duel participants;
- for each participant, the stable `ParticipantId`, `FamilyQueueId`, combat-scoped primary `ActorId`, `TeamId`, exact participant `StateRevision`, `ConsecutiveWins` and derived tier.

The proposal distinguishes `InputSetSchemaVersion`, the nested payload schema version and `VersionEnvelope.ModePolicyVersion`. The full payload and generic initial actor states are covered by `InputSetHash`. Recovery reuses these captured values and does not query the mutable daily streak store.

Actor validation requires each participant binding to resolve to exactly one `PRIMARY_COMBATANT` actor in the same `CombatId`; the two actors must be on opposing teams. Pal actors remain separate and reference the mapped player actor through `OwnerActorId`.

FB-DEC-06 resolves the former lane-identity ambiguity: one `LaneSequenceId` identifies the complete lane and the two opposing family queues, each identified by a distinct `FamilyQueueId`. MOD-FB-005 proposes to capture the participant's `FamilyQueueId` in each immutable participant binding. The proposal explicitly leaves the following questions open:

1. the completion predicate for `IN_PROGRESS → COMPLETED` and the daily lane-result aggregation contract;
2. pairing ordinals and scheduler semantics under FB-AUD-001;
3. lane reassignment and no-winner outcomes;
4. provenance of HP carry-over pending FB-AUD-002 / `CombatResult`;
5. pre-`RUNNING` input-validation failure semantics in CLF-016;
6. the separate D.7 Pal owner-ATK snapshot bridge.

MOD-FB-005 is not approved by its inclusion in this audit. Its payload placement, field names and invariants remain proposed until explicit owner approval and the required CLF-016 compatibility review.

### 8.14 Approved owner decision — FB-DEC-06 lane and family-queue identity

**Decision record:** `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-06_LANE_SEQUENCE_AND_FAMILY_QUEUE_IDENTITY_APPROVED.md`  
**Status:** `approved_without_reservation`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

The owner approved the following identity model without reservation:

- `LaneSequenceId` identifies one complete lane sequence and is shared by both opposing family queues and all successive duels in that lane.
- Each lane sequence contains two logically distinct ordered queues, one per participating family. Each queue has its own distinct `FamilyQueueId`.
- `ParticipantId` remains the stable participant identity. Each participant belongs to exactly one of the two family queues within that lane sequence.
- The pinned daily roster snapshot must unambiguously preserve each participant's lane and family-queue membership.
- A duel pairs two participants sharing one `LaneSequenceId` and carrying distinct `FamilyQueueId` values.
- The winner is re-enqueued in their own family queue; the loser is removed from their own queue. The two queue changes, winner streak update and result-application marker remain one atomic lane-scoped transition.
- The MOD-FB-004 participant-state key remains `(DailyConfrontationId, LaneSequenceId, ParticipantId)`; the lane result application retains one `LaneSequenceId` and a lane-scoped `LaneTransitionOrdinal`.

FB-DEC-06 clarifies FB-DEC-02 and preserves MOD-FB-004. It does not approve the complete MOD-FB-005 proposal, scheduler details, lane reassignment, no-winner outcomes, HP carry-over provenance, the D.7 Pal owner-ATK bridge or implementation.

Implementation remains `not_started`; tests remain `not_executed`.

Implementation remains `not_started`; tests remain `not_executed`.


### 8.15 Approved owner decision — FB-DEC-07 daily confrontation lifecycle

**Decision record:** `decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-07_DAILY_CONFRONTATION_LIFECYCLE_APPROVED.md`  
**Approval date:** 17 December 2026  
**Status:** `approved_without_reservation`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

The owner approved the following daily lifecycle semantics:

- `INITIALIZING` remains unavailable for combat admission until every required participant daily-state record and pinned daily input has been durably initialized and verified.
- `READY` means initialization is complete and no duel has yet been admitted.
- The first duel is admitted only after its immutable `InputSet`, verified `InputSetHash` and usable `GENESIS` checkpoint are durable. The first combat admission and the daily transition `READY → IN_PROGRESS` form one logical atomic and idempotent boundary.
- A failed pre-admission attempt leaves the daily scope in `READY` and does not mutate participant streaks or lane queues.
- While `IN_PROGRESS`, subsequent eligible duels may be admitted in any of the three lanes. FB-DEC-07 imposes no global inter-lane ordering or interleaving.
- A later duel in a lane must use the latest lane queue state whose preceding committed result has been applied under MOD-FB-004.
- A technical failure after admission does not roll the daily scope back to `READY` and does not itself mutate streaks or queues.
- `COMPLETED` forbids further duel admissions. The exact completion predicate and daily-result aggregation remain open.

FB-DEC-07 completes the lifecycle gate dependency of MOD-FB-005 but does not approve MOD-FB-005, its proposed `InputSet` extension, payload schema, actor binding or CLF-016 compatibility. Implementation remains `not_started`; tests remain `not_executed`.


## 9. External evidence review — 17 December 2026

This section adds a version-aware evidence review of unresolved Legend of Mushroom mechanics. It is research evidence only. It does not amend FB-DEC-01 to FB-DEC-07, MOD-FB-001 to MOD-FB-004, or any other owner-approved SYS-002 decision. A source-game observation is not automatically a SYS-002 rule.

### 9.1 Version and regional baseline

- The Global/English App Store listing shows client version 2.0.89 as of 17 December 2026 (published approximately one to two days earlier). Its visible release notes list the Attack on Titan collaboration and other content, but no Family Brawl-specific mechanic change. The French App Store snapshot surfaced during this review showed version 2.0.87 and may be stale relative to the UK/US listing; the exact build installed by a player in France is therefore not verified. None of these store listings proves that no server-side or unlisted balance changes occurred.
- The Japanese App Store listing shows version 2.0.64 as of 17 December 2026. Its history records version 2.0.42 on 26 August 2025 as optimizing the Family Brawl rule explanation, version 2.0.35 on 7 March 2025 as optimizing personal-point and matchmaking rules, and version 2.0.34 on 14 February 2025 as removing the separate debuff-caused Pal-damage reduction in Family Brawl and Mushroom Parking. No later Family Brawl-specific change is visible in the listed Japanese releases after 2.0.42. The Japanese client and its community guides are not assumed to be mechanically identical to the Global/European client.
- The Global App Store history separately labels Family Siege optimizations in versions 2.0.73–2.0.79. This supports treating Family Siege as a separate activity from Family Brawl; it does not bring Family Siege into SYS-002 V1.

**Disposition:** UK/US Global App Store baseline identified as 2.0.89; the exact French/European installed build remains unverified. The Japanese listing is at 2.0.64, with the last visible Family Brawl-specific rule-description update in 2.0.42. Public release notes do not provide a complete Family Brawl ruleset. Japanese source findings remain region-qualified.

### 9.2 Event structure, eligibility and schedule

A Family Brawl week is documented as three daily family-versus-family rounds, Wednesday through Friday. The common server-time schedule is:

- Monday 00:00–24:00: automatic registration if the family satisfies the minimum-size condition.
- Tuesday 00:00–06:00: matchmaking.
- Tuesday 06:00–24:00: participant lane selection and preparation.
- Wednesday–Friday 00:00–19:00: daily adjustment window.
- Wednesday–Friday 19:00–20:00: waiting/lock window.
- Wednesday–Friday 20:00–22:00: automatic battle resolution.
- After 22:00: daily settlement and rewards.

Altema's guide, last updated 1 September 2026, reports a minimum of 20 family members, the family affiliation at Monday 24:00 as the participation snapshot, and the Wednesday–Friday 20:00–22:00 battle window. It also says that family transfer is unavailable during the event and that a family which misses automatic registration cannot join the current week's event merely by satisfying the condition later.

The Theria family guide describes a typical group of four families, with each family facing the other three on Wednesday, Thursday and Friday. Other Japanese guides note that some matchmaking groups may contain only two families or no opponent.

**Confidence:** strong for the weekly schedule, 20-member threshold and three daily rounds in the Japanese/Global guide ecosystem; exact applicability of every eligibility cutoff to the current Global/European server remains to be verified in-client.

### 9.3 Lane resolution and scheduler cadence

The Japanese individual wiki describes three lanes, each resolving successive 1v1 battles in dispatch order. A lane is decided when one family has no remaining eligible participant; winning at least two of the three lanes wins the daily confrontation.

A detailed Japanese leader guide dated 9 March 2024 describes the historical scheduler more precisely:
- initial pairings are started at one-minute intervals in the order of the lane lists;
- after the last initial pairing finishes, the next pairings begin immediately;
- losers are removed from the sequence, while winners continue to face the next eligible opponent;
- the guide provides an example of successive survivor pairings.

This evidence is consistent with the two ordered family queues and winner re-enqueue model already approved by FB-DEC-02, but it does not establish that the current Global/European implementation retains the same initial one-minute staggering or exact scheduling trigger. It also does not settle whether all three lanes share one global scheduler or have independent lane schedulers. FB-DEC-07 continues to leave global inter-lane ordering open.

**Open:** exact current Global cadence, initial batch boundary, queue-tail semantics under every edge case, scheduler concurrency and behavior when a participant is temporarily unavailable.

### 9.4 HP carry-over and other combat resources

A Japanese guide dated 27 March 2024 explicitly states that a player who wins a Family Brawl duel retains their current HP when entering the next duel. This supports FB-DEC-03's historical source-game premise.

Limitations:
- this is one historical Japanese guide, not a current Global/European in-game rule capture;
- it does not establish the exact initial HP of the first duel;
- it does not establish whether the same HP persists across the Wednesday/Thursday/Friday daily rounds;
- it does not document how max-HP changes, healing between duels, or HP provenance are handled.

No reliable Family Brawl-specific source was found confirming carry-over or reset semantics for shields, energy, skill cooldowns, Pal cooldowns/schedules, summons, temporary effects, pending triggers or other combat resources. General combat articles are not sufficient to infer cross-duel persistence.

**Disposition:** HP carry-over remains supported historically but current-version verification remains open. All non-HP resource persistence remains unknown. Do not infer reset merely because each duel is presented as a 1v1 battle.

### 9.5 Consecutive-win debuff — regional and version conflict

Available sources disagree materially:

- The Japanese in-game hint screenshot reproduced in the leader guide dated 9 March 2024 shows 3 / 5 / 7 / 10+ consecutive wins with 30% / 50% / 80% / 99% ATK and DEF reductions. This is the strongest historical numerical evidence because it is a direct capture of the game's hint UI, but it does not prove current Global/European values.
- The Japanese community wiki page, last modified 11 August 2025 and still crawled in December 2026, lists ATK/DEF reductions of 30% at 3 consecutive wins, 50% at 4, and 80% at 5. It does not list later tiers in the displayed rule summary.
- AppMedia's older Japanese guide lists 3 / 5 / 7 / 10 consecutive wins with 30% / 50% / 80% / 90% ATK and DEF reductions, conflicting with the in-game hint screenshot on the final tier.
- A Reddit thread in the English-language Global community, dated 2–5 July 2025, contains two low-volume player reports: one says the sequence is 10–15–20–25, another says 3 wins gives 15% and 4 wins gives 25%. This is weak anecdotal evidence, not an authoritative rule capture.
- Altema's guide, last updated 1 September 2026, confirms that consecutive wins cause a debuff but does not publish its thresholds or magnitudes.

The conflicting values may reflect regional/version divergence, a rules update, different interpretation of the win counter, or inaccurate community reporting. The Japanese App Store notes also show that Family Brawl's rule explanation was optimized in August 2025, which makes older guides particularly unsafe to treat as current.

**Disposition:** historical Japanese UI evidence supports 3/5/7/10+ = 30/50/80/99, but other Japanese sources disagree and the weak English-language Global reports suggest different values. Current Global/European thresholds, tier progression, replacement/cumulative behavior, reset scope and calculation stage are unverified. SYS-002's approved FB-DEC-05 calibration (15/25/50/80%) remains a deliberate owner-approved SYS-002 design choice, not a claim about Legend of Mushroom.

### 9.6 Pal damage, owner ATK and debuff interaction

A GameDB summary published on 22 January 2025 for the 23 January maintenance says that a **previous** battle-balance adjustment had made Pal attacks respond to the character's in-content ATK changes. The 23 January maintenance then removed the separate Pal-damage reduction effect caused by debuffs in both Mushroom Parking and Family Brawl. The summary does not identify the date/version of the earlier ATK-linkage change or quantify its calculation path. The Japanese App Store release notes for version 2.0.34 (14 February 2025) independently confirm removal of the debuff-caused Pal-damage reduction in those two modes.

A separate Theria update summary dated 4 September 2024 says that Pal attributes were synchronized with the player's Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG attributes when battle starts. It does not list ATK among those synchronized attributes.

KinokoPost's damage-calculation research (20 January 2025, updated 2 July 2025) models Pal damage as one of the damage channels using combat ATK/DEF and a Pal damage coefficient. The source does not define the exact Family Brawl snapshot/restore bridge.

**Potential divergence:** MOD-FB-002/003 exclude the Family Brawl ATK group not only from direct Pal-originated action eligibility, but also from the owner-ATK reference consumed by Pal damage. The Japanese update note instead indicates that Pal attacks respond to the character's in-content ATK changes, while a separate debuff-caused Pal-damage reduction was removed for Family Brawl and Mushroom Parking. The likely source-game interpretation is an indirect owner-ATK path without an additional Pal-specific debuff; the note does not expose the exact internal calculation or snapshot boundary. This is a material source-game divergence, not grounds to silently amend MOD-FB-002/003.

**Open:** whether Global/Europe has the same behavior; whether owner ATK is read dynamically or from a combat-start snapshot for each Pal action; how the in-content ATK change is represented in the Pal damage pipeline; and whether SYS-002 intentionally preserves its already-approved Pal exclusion or later amends it.

### 9.7 Lane assignment, roster limits and battle-plan locking

The current Altema guide says participants choose a lane during Tuesday's preparation window and may adjust battle plans and dispatch order until 19:00 on each battle day. Japanese community guides describe the following distinction:
- individual participants can choose or change lanes during the preparation window;
- during the daily adjustment window, family leaders can reorder participants within a lane and swap entire lanes;
- individual cross-lane movement is not available during the daily adjustment window;
- unassigned eligible members may be allocated automatically;
- a February 2025 update note limits automatic allocation of members inactive for seven days to at most the 30 highest-power inactive members.

A Japanese update note also records a lane capacity of 60 participants. Another update increased the family membership cap from 90 to 110. These are historical Japanese-client capacity changes; the current Global/European caps were not independently verified.

**Open:** current Global capacity per family and lane, exact automatic allocation behavior for active-but-unassigned members, and whether the same lock/reassignment rules apply in all regions.

### 9.8 Matchmaking, points and weekly settlement

The source evidence indicates that the mode evolved after launch:

- A May 2025 Global-facing update summary reports that seasonal settlement was replaced by weekly settlement and that the personal kill-point claim limit was increased to 20.
- February 2025 Japanese update notes report an earlier personal-point optimization: defeating an opponent whose all-time highest Power is lower than the player's own all-time highest Power no longer reduces personal points; defeating a higher all-time-Power opponent grants additional points. The same update reports a then-current cap of 10 personal kill-point awards per battle and the inactive-member auto-allocation rule.
- August 2025 Theria update notes report further Family Brawl matchmaking optimization: matching considers all-time highest Power, current Power and current points; the interface also displays total lane Power to support lane adjustments.
- Altema's September 2026 guide confirms that defeating all three lanes yields more points than winning only two, even though two lane victories are sufficient to win the daily confrontation.

**Implication:** the third lane remains relevant to ranking/point optimization after the two-lane win condition has been reached. This is strong evidence against treating the second lane victory as sufficient to stop all lane resolution. The exact daily completion predicate and result-aggregation boundary still require confirmation from the current in-game rule text.

**Open:** exact current Global point formula, whether the 20-kill-point cap is per daily battle or per weekly event, family-point aggregation, league/rank progression and tie-breaking rules.

### 9.9 Daily reset, no-winner outcomes and terminal conditions

No reliable source found in this review establishes:
- whether a participant's consecutive-win counter resets at the start of each daily confrontation or persists across Wednesday, Thursday and Friday;
- whether HP is restored between daily rounds;
- whether shields, energy, cooldowns, summons, Pal schedules or temporary effects persist between duels or daily rounds;
- the ordinary timeout, draw, simultaneous-defeat, disconnect, invalid-result or technical-abort rules;
- whether a lane with both queues empty has a special result;
- whether the daily confrontation reaches COMPLETED immediately after two lanes are decided, only after all three lanes resolve, or at the 22:00 settlement boundary.

A 2024 community bug report about Family Brawl being stuck is evidence of a technical incident, not a normative timeout or draw rule. It must not be used to invent a standard no-winner outcome.

### 9.10 Evidence-to-design impact

| SYS-002 area | Research impact | Current disposition |
|---|---|---|
| FB-DEC-01 / daily structure | Three lanes, 1v1, two-lane win condition corroborated | Approved decisions remain unchanged |
| FB-DEC-02 / lane scheduler | Ordered survivor progression supported; initial cadence only historically described | Exact scheduler details open |
| FB-DEC-03 / HP carry-over | Historical Japanese source explicitly supports winner current-HP carry-over | Current Global verification caveat remains |
| FB-DEC-05 / debuff calibration | Source values conflict by region/version and differ from SYS-002 calibration | SYS-002 design remains approved; source comparison open |
| MOD-FB-002 / Pal scope | Japanese update suggests indirect owner-ATK effect on Pal attacks; possible divergence | Approved SYS-002 rule unchanged pending owner arbitration |
| FB-AUD-004 / other resources | No reliable cross-duel persistence evidence | Open |
| FB-DEC-07 / completion | Third lane provides additional points, even though two wins decide the round | Completion predicate and aggregation open |
| Lane reassignment | Preparation and adjustment permissions differ | Current Global rule verification open |
| No-winner handling | No authoritative normal timeout/draw rule found | Open; do not infer |

No new owner decision is created by this research review. No approved decision is amended. Implementation remains not_started; tests remain not_executed.

### 9.11 Source register

1. **Altema — Family Brawl guide, last updated 1 September 2026 (Japanese; current schedule/eligibility and 2-of-3 / 3-lane points):** https://altema.jp/kinokodensetsu/kinzokurantou
2. **Global App Store — Legend of Mushroom, version history showing 2.0.89 as of 17 December 2026:** https://apps.apple.com/gb/app/legend-of-mushroom/id6475333787
3. **Japanese App Store — version history (2.0.64 current listing; 2.0.42 Family Brawl rule-description optimization; 2.0.35 personal-point/matchmaking optimization; 2.0.34 Pal-damage-debuff removal):** https://apps.apple.com/jp/app/id6473767344
4. **Theria Games — Family guide (English; event phases and battle structure):** https://theriagames.com/legend-of-mushroom/guides/family
5. **Theria Games — update/leak compilation (English; Family Brawl matchmaking, point and lane-allocation changes):** https://theriagames.com/legend-of-mushroom/guides/leaks
6. **BlueStacks — May 2025 update summary (English; weekly settlement and personal kill-point limit 20):** https://www.bluestacks.com/blog/updates/legend-of-the-mushroom-brave-3000-free-draws/lotmb-season-4-update-en.html
7. **兼杜いちろう — Family Brawl leader guide, 9 March 2024 (Japanese; initial one-minute staggering and survivor sequence):** https://note.com/ichiro2077/n/n8f3583268378
8. **おろぶろぐ — Family Brawl overview, 27 March 2024 (Japanese; winner retains current HP):** https://www.orooroktgameblog.net/entry/2024/03/27/164817
9. **Kinoko Wiki — Family Brawl page (Japanese; 3/4/5 streak tiers and lane rules; page last modified 11 August 2025):** https://kinoko-wiki.com/?%E8%8F%8C%E6%97%8F%E4%B9%B1%E9%97%98=
10. **AppMedia — Family Brawl guide (Japanese; older 3/5/7/10 streak table):** https://appmedia.jp/kinokodensetsu/77638336
11. **Reddit — English-language player discussion, 2–5 July 2025 (weak anecdotal Global debuff values):** https://www.reddit.com/r/LegendsofMushrooms/comments/1lpq0xi
12. **攻略DB — summary published 22 January 2025 for 23 January maintenance (Japanese; states a prior battle-balance adjustment made Pal attacks respond to in-content character ATK changes; 23 January maintenance removed separate debuff-caused Pal-damage reduction in Family Brawl and Parking):** https://gm-db.com/kinoden_jp/31119
13. **攻略DB — 12 February 2025 update (Japanese; personal points, 10-kill award cap at that time, inactive top-30 auto-allocation):** https://gm-db.com/kinoden_jp/24165
14. **KinokoPost — damage formula research, 20 January 2025, updated 2 July 2025 (Japanese; combat ATK/DEF and Pal damage coefficient):** https://kinoko-wiki.com/post/2025/01/20/1963/
15. **攻略DB — 12 February 2025 update, lane capacity 60 and family cap 90→110:** https://gm-db.com/kinoden_jp/24165/11

**Research status:** expanded evidence collected; several questions remain version-sensitive or unsupported by public sources. The next step is owner review of specific source-game divergences, not automatic acceptance of any external mechanic.
