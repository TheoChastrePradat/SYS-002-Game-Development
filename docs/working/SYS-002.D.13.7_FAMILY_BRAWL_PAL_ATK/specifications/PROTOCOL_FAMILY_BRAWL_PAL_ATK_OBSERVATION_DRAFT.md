# SYS-002.D.13.7 — Family Brawl Pal ATK Observation Protocol

## Replay observability assessment and alternative evidence route

**Protocol ID:** FB-PAL-ATK-TEST-001  
**Version:** 1.7  
**Reference date:** 18 December 2026  
**Target client:** Legend of Mushroom — Android, Europe, `3.0.103.12637` (owner-reported)  
**Mode label observed:** `Bataille de clans` (French client; owner identifies this as Family Brawl)  
**Status:** `documentary_research_only`  
**Owner confirmation:** replay attribution limitation confirmed; one-Pal reduction does not resolve it; Battle Report is video-only  
**Execution status:** `no quantitative replay test executed`  
**Results:** no source-attributed Pal damage samples

---

## 1. Purpose

Record the practical observability limit of Family Brawl replays and define what evidence can and cannot be extracted from them when investigating whether the consecutive-win ATK debuff affects Pal-originated damage.

The research question remains whether the debuff affects:
1. the owner's in-content ATK dependency used by Pal damage;
2. a distinct Pal/companion final-damage coefficient;
3. both pathways; or
4. neither pathway.

This document is an evidence-handling protocol. It does not approve or amend MOD-FB-001, MOD-FB-002, MOD-FB-003, FB-DEC-04 or FB-DEC-05.

## 2. Owner-confirmed interface constraints

The owner confirms:

- Family Brawl replays allow completed duels to be reviewed.
- Numeric combat events are displayed.
- Red numbers represent damage and green numbers represent regeneration.
- Damage values overlap heavily with other combat indicators and cannot reliably be assigned to the player or a Pal.
- It is possible to unequip Pals and leave only one Pal active.
- **Even with only one Pal active, too many numeric indicators remain on screen to identify the Pal's damage values reliably.**

Two screenshots supplied on 17 December 2026 show:
- the French mode label `Bataille de clans`;
- replay timers at 01:59 and 01:53;
- dense, overlapping numeric events;
- concurrent combat/status labels such as Combo, Évasion and Blocage.

The screenshots do not display a source-specific actor label or legend.

### Evidence identifiers

| ID | Observation | Supported conclusion |
|---|---|---|
| `OBS-FB-UI-001` | Dense overlapping damage and regeneration indicators in the supplied replays | The replay UI does not reliably attribute individual numbers to player versus Pal. |
| `OBS-FB-UI-002` | Owner confirms that one-Pal loadout still leaves too many numeric indicators for attribution | Reducing the Pal count to one does not make replay-only quantitative hit attribution feasible. |

These observations concern interface presentation and practical observability only. They are not evidence of the internal damage formula or modifier behavior.

## 3. Methodological disposition

**Replay-only quantitative Pal-hit measurement is rejected as infeasible under the described current interface conditions.**

The proposed one-Pal feasibility pilot is withdrawn. The owner should not be asked to spend time collecting repeated replay samples that cannot be attributed reliably.

The following are explicitly disallowed as quantitative evidence:
- assigning a number to a Pal solely because it appears near a Pal animation;
- assigning a number based on color, size, magnitude or screen position;
- treating a single-Pal loadout as sufficient proof of source attribution;
- estimating Pal damage by visually selecting overlapping numbers;
- deriving Pal damage from aggregate duel damage without an independently validated decomposition.

A replay may still be used for qualitative observations of:
- whether a Pal action appears to occur;
- approximate action cadence and animation sequence;
- visible status/effect timing;
- broad combat-flow behavior.

Such observations must not be reported as source-attributed damage values.

## 4. Battle Report functionality — owner-confirmed

The owner confirms that the post-battle **Battle Report** screen provides only a video replay of the combat. It does not expose a per-source damage breakdown, Pal-specific damage totals or another statistical decomposition that would distinguish player-originated damage from Pal-originated damage.

**Observation ID:** `OBS-FB-UI-003`  
**Evidence class:** owner-confirmed functionality of the current European Android client.  
**Disposition:** the Battle Report does not overcome the replay attribution limitation. The in-game report-screen investigation is closed.

A Japanese community guide dated 9 March 2024 documents a Battle Report/replay interface in its historical client context. It does not establish a per-source damage breakdown and does not override the owner's direct confirmation of the current target client.

Source:
- `[Legend of Mushroom] Guide for Clan Leaders: How to Fight in Clan Brawl`
- https://note.com/ichiro2077/n/n8f3583268378?hl=en

## 5. In-game measurement disposition

No additional replay-based hit sampling or Battle Report inspection is requested. Under the currently available interface:
- replay numbers are visually overlapping and not source-tagged;
- reducing the loadout to one Pal does not make the numbers attributable;
- the Battle Report is video-only and supplies no source-specific statistics.

Therefore **in-game quantitative attribution of player-versus-Pal damage is unavailable** through the tested UI surfaces. This conclusion is scoped to the owner's current European Android client and may be revisited only if a new UI feature or independent source-attribution mechanism is identified.

## 6. Alternative evidence routes — documentary research

Since the current replay and Battle Report UI surfaces do not expose source-attributed damage, the investigation proceeds through source documentation and independently described research.

### 6.1 Regional source hierarchy

The owner-defined service segmentation for this project is:

| Service ecosystem | Regions | Research treatment |
|---|---|---|
| Asian | China, South Korea, Japan, Taiwan, Southeast Asia | Research each region independently. China receives first priority for original Chinese-service history and first-party change records; other Asian regions are corroborating regional implementations, not assumed clones. |
| Global | Europe, Americas | Target deployment family for SYS-002 compatibility assessment. The current owner-reported target is Android Europe `3.0.103.12637`. |

This is a project research taxonomy supplied by the owner. It does not assert that every region shares the same server code, client build, rollout date or balance configuration.

**Owner-approved fallback rule — EVID-FB-001:** if no sufficiently specific first-party Global source exists for a mechanic, use the best available first-party official Asian records as the source-game reference for SYS-002. China is the primary historical reference; Japan, South Korea, Taiwan and Southeast Asia remain independently tracked regional evidence streams. This is not proof of Global/European parity.

Priority order:

1. **Chinese first-party update records:** highest initial priority for reconstructing the original Chinese-service history and the primary official fallback when Global evidence is unavailable. They establish what was announced for the Chinese service, not automatic equivalence with other regions.
2. **Other Asian first-party update records:** Japan, South Korea, Taiwan and Southeast Asia must each retain their own region, client/version and rollout dates. Use them to corroborate or qualify Chinese findings; do not assume identical regional implementations.
3. **Global first-party update records:** determine whether and when each source-game change reached the Global ecosystem. For claims specifically about Global deployment, sufficiently specific Global first-party records take precedence when available.
4. **Asian community formula research with disclosed methodology:** use published formulas and controlled tests to identify calculation terms. Record untested cases and whether mode equivalence is stated as probable or confirmed.
5. **Global client evidence:** use owner-supplied screenshots, version information and visible stat descriptions to establish what the European/American client exposes. The replay and Battle Report cannot supply Pal-specific damage values.
6. **Cross-source consistency:** compare official change notes with independently researched formulas and Pal attribute synchronization notes. A formula for general combat is not proof of a Family Brawl-specific modifier.
7. **Other game modes and indirect comparisons:** may establish general Pal scaling or coefficient semantics, but cannot independently establish Family Brawl behavior.
8. **Pal equipped versus unequipped comparisons:** insufficient on their own because Pals can grant passive owner stats and other effects; aggregate duel damage cannot be attributed to the Pal attack channel.

If official Asian regions disagree, preserve the disagreement and assess each record against its exact region, version, mode and effective date. Do not synthesize a universal rule without evidence.

### 6.2 Mandatory regional provenance fields

Every evidence item must record, where available:
- service ecosystem (Asian or Global);
- exact region (China, South Korea, Japan, Taiwan, Southeast Asia, Europe or Americas);
- client/platform and version/build;
- announcement/publication date;
- stated effective/rollout date, separately from publication date;
- game mode named by the source;
- source class (first-party official note, platform release note, community research, owner observation);
- exact quotation or faithful translation;
- supported claim and explicit limitations;
- applicability to the current Global/European target (`confirmed`, `probable`, `unknown`, or `not_applicable`).

Never infer a deployment date from an announcement date when the source provides a different effective date. Never infer cross-region parity from a Chinese or Japanese source alone.

### 6.3 Current Chinese historical findings

The following first-party Chinese records are now part of the source baseline:

- `CHN-FB-001` — 17 November 2023 update: in-combat companion damage is affected by the consecutive-win battle debuff. The update bullet does not name Family Brawl or another specific mode; mode-specific scope is not established by this record alone.
- `CHN-FB-002` — 22 November 2024 Chinese official update: companion damage is affected by changes in the protagonist's ATK. The 10 January 2025 announcement retrospectively confirms that a previous balance adjustment had introduced this type of in-combat ATK linkage, but does not explicitly identify the November update as that exact adjustment.
- `CHN-FB-003` — same 10 January 2025 announcement: the debuff-caused attenuation of companion damage in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update.
- `CHN-FB-004` — 26 January 2024 Chinese official Family Brawl update: adds HP decay and refines the consecutive-win Debuff's attribute-attenuation tiers from 3 to 21 wins. The note does not name the affected attributes or percentages.
- `CHN-FB-005` — 12 July 2024 Chinese official update: companions synchronize the player's Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG values at battle start. ATK is not listed; owner-ATK capture timing remains unresolved.

Sources:
- https://bbs.4399.cn/thread-view-tid-42218246
- https://mxdzz.4399sy.com/site2020mb/news/index?classify_id=81&id=1291
- https://bbs.4399.cn/thread-view-tid-47156532
- https://bbs.4399.cn/thread-view-tid-47594736
- https://bbs.4399.cn/thread-view-tid-43016685
- https://bbs.4399.cn/thread-view-tid-45500549

These records establish Chinese-service history only. They do not prove that the same change dates or current behavior apply to South Korea, Japan, Taiwan, Southeast Asia, Europe or the Americas.

### 6.4 Regional evidence snapshot

This is a dated evidence inventory, not a claim that the listed App Store dates are the server-side effective dates. Store histories may omit server-side changes or describe them only generically.

| Region | Public evidence located | Evidence disposition |
|---|---|---|
| China | Official update records for 17 November 2023, 26 January 2024 (Family Brawl streak-debuff tiers), 12 July 2024 (four named Pal stats synced at battle start), 22 November 2024 (owner-ATK linkage) and the 3 January 2025 hot update (announced 9 January). | First-party evidence for the Family Brawl-specific attribute debuff, the four named battle-start sync attributes, owner-ATK linkage and later removal of debuff-caused companion-damage attenuation. The January 2024 note does not name the attenuated attributes; the July 2024 sync list does not include ATK. |
| Japan | 9 March 2024 player guide reproduces an in-game Family Brawl hint showing ATK/DEF reductions of 30/50/80/99% at 3/5/7/10+ wins; GameDB update summary dated 14 January 2025 documents companion damage responding to character ATK changes; 23 January summary reports removal of the separate reduction; Japanese App Store version 2.0.34 dated 14 February records the removal. | Historical in-game hint directly documents Japanese ATK/DEF tiers; secondary 2025 updates document owner-ATK linkage and removal; App Store record corroborates removal. | The 2024 hint is a community reproduction, not a first-party publication, and does not identify client build; current Japanese and Global parity, exact server-side effective dates and post-removal Pal calculation remain unproven. |
| South Korea | App Store versions 2.0.40 (2 January 2025), 2.0.41 (17 January) and 2.0.42 (26 January; Snowland Crisis family content). | Version chronology only. No mechanic-level Pal ATK/debuff confirmation located. |
| Taiwan | App Store versions 2.0.23 (20 December 2024) and 2.0.24 (21 January 2025). | Version chronology only. No mechanic-level Pal ATK/debuff confirmation located. |
| Southeast Asia | App Store versions 2.0.21 (31 December 2024) and 2.0.22 (26 January 2025; generic performance optimization). | Version chronology only. No mechanic-level Pal ATK/debuff confirmation located. |
| Global (Europe/Americas) | Third-party Theria Games digest has a 24 January 2025 update section; official Google Play listing does not expose a readable historical Family Brawl rules changelog. | No first-party mechanic-level confirmation located. Current Europe remains unknown. |

**Regional research conclusions:**
- China is the only service with direct first-party evidence for the most complete historical sequence found so far, including a Family Brawl-specific consecutive-win attribute debuff, battle-start synchronization of four named Pal attributes, owner-ATK linkage and later removal of debuff-caused companion-damage attenuation. The official notices still do not identify the exact attributes in the January 2024 tiered debuff or the owner-ATK snapshot boundary.
- Japan has a 9 March 2024 in-game hint screenshot reproduced by a player guide that explicitly lists Family Brawl ATK/DEF reductions of 30/50/80/99% at 3/5/7/10+ wins. Secondary January 2025 update summaries document owner-ATK linkage and removal of the separate Pal-damage attenuation; the App Store record corroborates removal. The screenshot is not a first-party publication and does not establish current Japanese or Global behavior.
- The Korean, Taiwanese and Southeast Asian App Store entries establish app-release chronology only; their generic or content-focused notes cannot be treated as evidence for or against the mechanic.
- The Global-facing third-party digest is not a complete first-party patch archive. Its silence cannot prove non-deployment.
- No regional parity is inferred from shared publisher, app branding, similar version numbers or nearby release dates.

Sources:
- Japan 9 March 2024 in-game hint screenshot (reproduced in a player guide): https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200
- Japan 9 March 2024 guide: https://note.com/ichiro2077/n/n8f3583268378?hl=en
- Japan 14 January update summary: https://gm-db.com/kinoden_jp/30490
- Japan 23 January update summary: https://gm-db.com/kinoden_jp/31119
- Japan App Store: https://apps.apple.com/jp/app/id6473767344
- South Korea App Store: https://apps.apple.com/kr/app/id6467117398
- Taiwan App Store: https://apps.apple.com/tw/app/id6466405648
- Southeast Asia App Store: https://apps.apple.com/sg/app/legend-of-mushroom-rush-sea/id6473259128
- Global-facing third-party update digest: https://theriagames.com/legend-of-mushroom/guides/leaks

No in-game quantitative measurement method is currently validated. No further replay sampling or Battle Report inspection is requested.

## 7. Formula decomposition to preserve during research

Treat the following as separate factors, based on the published Japanese formula research:

1. **Attacker ATK** — the attacking side's in-content ATK value; the January 2025 balance note says companion attacks were made responsive to the character's in-content ATK changes.
2. **Companion/Pal attack-final coefficient** — a separate attack-type coefficient that can be affected by in-combat buffs.
3. **Pal-specific damage multiplier** — an additional multiplier associated with the Pal or its action; the research notes that Pal multipliers are not displayed as ordinary percentages in the game.

The Family Brawl consecutive-win debuff is documented by a Chinese official notice as tiered attribute attenuation, but that notice does not enumerate the attributes. A Japanese in-game hint screenshot reproduced by a player guide explicitly identifies ATK and DEF reductions in the historical Japanese mode (30/50/80/99% at 3/5/7/10+ wins). The later official Chinese update links companion damage to changes in character ATK, making factor 1 the strongest candidate for an indirect Pal-damage effect. This is direct historical Japanese evidence, but not proof of identical Chinese values or current Global behavior. The July 2024 battle-start synchronization list names four other attributes but not ATK, so source-game snapshot timing remains unresolved. SYS-002's own Pal action capture boundary is defined by D.13.5/D.13.6 and its immutable owner-stat schema by MOD-FB-005/MOD-FB-006. Do not assume the debuff also modifies factors 2 or 3 without explicit evidence.

The Japanese damage-formula article states that companion critical-hit and combo behavior were not investigated. Do not generalize its formula to those cases without qualification.

## 8. Evidence and decision gate

A source-game claim must identify:
- the exact game region and client version covered by the source;
- the exact mode (Family Brawl, Mushroom Parking or another mode);
- whether the claim concerns attacker ATK, the Pal attack-final coefficient or the Pal-specific damage multiplier;
- whether the source is an official update note, a formula study, a controlled community test or an owner observation;
- known limitations and untested Pal action types.

If a future experiment is proposed, it must identify the Pal damage source independently of player damage and control the other formula factors. If this cannot be done, the result remains inconclusive. Aggregate damage, win/loss outcome, combat duration or visually selected overlapping numbers must not be presented as direct Pal damage measurements.

No approved SYS-002 decision is amended until the owner reviews the evidence and explicitly approves a separate decision record.

## 9. Current status

- Replay UI limitation: **owner-confirmed**.
- One-Pal replay isolation: **owner-confirmed insufficient**.
- Replay-only quantitative Pal-hit test: **rejected as infeasible**.
- In-game source-attribution route: **closed for the current UI surfaces**; Battle Report is video-only.
- Documentary research: **in progress; EVID-FB-001 approved — Asian official sources are the source-game fallback when specific Global first-party evidence is unavailable; China is the primary historical reference and each Asian region remains independently tracked**.
- Chinese source-game history: `CHN-FB-001` through `CHN-FB-005` recorded as first-party official update evidence; the 20 November 2023 official news recap corroborates the 17 November record. The 26 January 2024 notice confirms Family Brawl's tiered attribute debuff but does not name the affected attributes; the 12 July 2024 notice lists four battle-start Pal sync attributes but not ATK.
- Japanese service: **9 March 2024 in-game hint screenshot reproduced by a player guide documents ATK/DEF reductions of 30/50/80/99% at 3/5/7/10+ wins; 14 January 2025 secondary update record documents owner-ATK linkage; 23 January summary reports removal of separate Pal-damage attenuation; 14 February App Store record corroborates removal. Current Japanese parity and exact server-side effective dates remain unproven.**
- South Korea, Taiwan and Southeast Asia: **dated App Store chronology found; no mechanic-level Pal ATK/debuff confirmation located**.
- Global/Europe: **no first-party mechanic-level confirmation located; current behavior unresolved. Asian official records are used as the best available source-game reference under EVID-FB-001, without claiming Global parity**.
- Owner-ATK linkage: **SYS-002 functional rule approved by MOD-FB-004: the Family Brawl ATK debuff is eligible in the Pal owner's `PAL_OWNER_ATTACK_REFERENCE`, while remaining excluded as a direct Pal-source modifier and from any second Pal-coefficient/multiplier penalty. The immutable owner-stat snapshot-reference architecture and action-engagement capture boundary are approved by MOD-FB-005 in alignment with D.13.5/D.13.6. Source-game Global/European parity remains unverified; the generic StatSnapshot semantic schema and dedicated OwnerStatSnapshotId binding are approved by MOD-FB-006, while revision mapping and cache integration remain under technical specification.**
- Whether the Family Brawl streak debuff modifies the Pal attack-final coefficient or Pal-specific multiplier: **no supporting evidence located**.
- Source-game snapshot timing: **unverified; the official July 2024 battle-start sync list names four other attributes but does not settle the source game's ATK timing. SYS-002's action-level capture timing is governed separately by D.13.5/D.13.6.**
- Evidence policy: `EVID-FB-001 approved`.
- Mechanic-level owner-ATK rule: `MOD-FB-004 approved`.
- Immutable owner-stat snapshot-reference architecture: `MOD-FB-005 approved`.
- Generic StatSnapshot semantic schema and dedicated OwnerStatSnapshotId binding: `MOD-FB-006 approved`; implementation-level revision/cache/hash/retention/failure details remain pending.
- Decision record: [MOD-FB-004 — Pal owner-ATK debuff inheritance](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-004_PAL_OWNER_ATK_DEBUFF_INHERITANCE_APPROVED.md).
- Architecture decision: [MOD-FB-005 — Immutable owner-stat snapshot reference](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md).
- Schema decision: [MOD-FB-006 — StatSnapshot schema and dedicated Pal reference](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md).
- Technical specification: [FB-PAL-ATK-TECH-001 v0.5.0](TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md).
- Revision/cache proposal: [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md) — draft, not owner-approved.
- Implementation: `not_started`.
- Tests: `not_executed`.
