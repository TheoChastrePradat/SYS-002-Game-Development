# SYS-002.D.13.7 — Family Brawl Pal ATK Interaction
## Audit of owner ATK inheritance, Family Brawl debuff eligibility and Pal snapshots

**Audit ID:** FB-PAL-ATK-AUD-001  
**Version:** 1.10  
**Reference date:** 18 December 2026  
**Target product scope:** SYS-002 V1 — Family Brawl  
**Source-game scope:** Legend of Mushroom, with region/version qualifiers  
**Current target client:** Android, Europe, version `3.0.103.12637` (owner-reported 17 December 2026)  
**Audit status:** `under_audit`  
**Owner approval:** `EVID-FB-001 and MOD-FB-004/005/006 approved; StatSnapshot schema and OwnerStatSnapshotId binding approved; implementation integration pending`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

---

## 1. Purpose

Determine whether the Family Brawl consecutive-win ATK debuff should influence Pal-originated damage indirectly through the owner's ATK dependency, even though the Pal itself is a distinct action source and is not directly assigned the participant's ATK modifier.

The audit must distinguish three separate mechanisms:

1. **Player-source ATK debuff:** the Family Brawl ATK modifier applied to offensive actions whose actual source is the participating player character.
2. **Inherited owner-ATK dependency:** the owner ATK value consumed by the Pal damage formula.
3. **Pal-specific damage reduction:** any separate modifier that directly reduces Pal damage because of a mode debuff.

These mechanisms must not be conflated. In particular, applying the owner's ATK debuff through the inherited ATK dependency is not the same operation as applying a second Pal-specific damage-reduction modifier.

## 2. Scope and non-goals

### 2.1 In scope

- The owner-ATK dependency used by Pal damage.
- Whether `FAMILY_BRAWL_ATTACK_DEBUFF` is eligible for `PAL_OWNER_ATTACK_REFERENCE`.
- The distinction between `SourceActorId` and `OwnerActorId`.
- The point at which the owner-ATK dependency is resolved and captured for a Pal action.
- Whether later owner-stat changes may affect future Pal actions without mutating already-created snapshots.
- Source-game evidence concerning Pal attacks and in-content ATK changes in Family Brawl.

### 2.2 Out of scope

Unless evidence makes them necessary to resolve the above questions, this audit does not redefine:

- the complete Pal damage formula;
- Pal critical chance, critical damage or combo mechanics;
- Pal attack cadence or target selection;
- target DEF, resistances, shields or damage-type resolution;
- the Family Brawl streak thresholds already approved by FB-DEC-05;
- the full Family Brawl lifecycle or scheduler.

## 2.3 Current target client

The owner reports that the currently installed client is **Android, Europe, version `3.0.103.12637`** (17 December 2026). The owner also reports that Asian releases are ahead of European releases.

Public metadata provides partial corroboration, but not the complete build string:
- The official Google Play listing identifies the Android application package `com.mxdzzus.google`; the accessible English listing reports an update on 27 November 2026. The listing does not expose the installed version/build string in the page text.
- A third-party Android package index lists Legend of Mushroom `v3.0.103 (424)`, dated 10 October 2026. It corroborates the public `3.0.103` version family but not the owner's `.12637` suffix.
- The French Google Play page snapshot available during this review reports an older update date (31 July 2026), demonstrating that localized store snapshots can be stale or inconsistent.

Accordingly, `3.0.103.12637` is the authoritative **owner-reported target build** for our observations; the public sources do not independently verify the complete suffix. The Android target must not be conflated with the different version numbering displayed by the iOS App Store.

Consequences for evidence handling:
- Japanese 2025 observations remain historical, region-qualified evidence.
- They must not be treated as proof of the behavior in European Android `3.0.103.12637`.
- Any future Japanese-client evidence must retain its own region and version labels.
- A conclusion about the target client requires direct observation on `3.0.103.12637`, or a reliable release note explicitly covering that build/region.

## 2.4 Replay observability — owner report and supplied screenshots

On 17 December 2026, the owner confirmed that Family Brawl replays allow individual duels to be reviewed and display numeric combat events. The owner identifies red numbers as damage and green numbers as regeneration.

Two owner-supplied screenshots show the French mode label `Bataille de clans`, a replay in progress, dense overlapping combat numbers and multiple concurrent combat/status labels (including Combo, Évasion and Blocage). The visible timers are 01:59 and 01:53. The screenshots were supplied in the context of the reported Android Europe target client, but the version string is not visible within the images themselves.

The owner reports that the replay does not make it practical to distinguish player-originated damage from Pal-originated damage because the numeric overlays overlap. No source-specific tag or legend identifying the attacking actor is visible in the supplied captures.

The owner further confirms that **one Pal can be left equipped**, but doing so does not solve the attribution problem: too many numeric combat indicators remain visible to determine reliably which values belong to the Pal. The proposed single-Pal isolation therefore does not make replay-based hit attribution quantitatively viable.

**Observation ID:** `OBS-FB-UI-001`  
**Evidence class:** direct evidence of replay presentation and owner-reported observability limitation.  
**Supported conclusion:** replay damage numbers can be observed, but the supplied UI does not reliably attribute an individual number to the player or a Pal in dense combat.

**Observation ID:** `OBS-FB-UI-002`  
**Evidence class:** owner-reported feasibility constraint for the proposed one-Pal configuration.  
**Supported conclusion:** reducing the equipped Pals to one still leaves too many overlapping numeric indicators for reliable player-versus-Pal attribution; the proposed replay-only quantitative experiment is not feasible under the described interface conditions.

**Observation ID:** `OBS-FB-UI-003`  
**Evidence class:** owner-confirmed report-screen functionality.  
**Supported conclusion:** the Battle Report screen provides only video replay of the combat and does not provide a separate statistical breakdown of damage by source actor or Pal. It therefore does not overcome the replay's attribution limitation.

**Not supported by either observation:** any conclusion about the Pal damage formula, owner-ATK inheritance, coefficient eligibility, modifier application or snapshot timing.

Color identifies the event category reported by the owner (damage versus regeneration); it does not identify the source actor. Temporal proximity between a Pal animation and a displayed number is not sufficient attribution when other attacks or effects overlap.


## 2.5 Owner-approved regional evidence arbitration

The owner approved **EVID-FB-001** on 17 December 2026. When no sufficiently specific first-party Global source is available for a source-game mechanic, the best available first-party official Asian records shall be used as the reference for reconstructing that mechanic.

Application of the policy:
- China is the primary historical reference for the original Chinese-service chronology.
- Japan, South Korea, Taiwan and Southeast Asia remain independent regional evidence streams; their records may corroborate or qualify a finding but are not assumed to describe identical implementations.
- Specific first-party Global evidence takes precedence for claims about Global deployment when it becomes available.
- Regional conflicts, version differences, mode scope and rollout uncertainty must remain explicit.

**Decision boundary:** EVID-FB-001 approves source selection only. It does not establish Global/European parity and does not itself amend any mechanic-level decision. MOD-FB-004 is the separate explicit owner-approved amendment to the narrow owner-ATK eligibility clauses in MOD-FB-002/003; all non-conflicting provisions remain authoritative.

Decision record: [EVID-FB-001 — Asian official-source fallback policy](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_EVID-FB-001_ASIAN_OFFICIAL_SOURCE_FALLBACK_APPROVED.md).

## 3. Authoritative SYS-002 baseline

The following records are the existing design authority. Their current content is not changed by this audit.

### 3.1 Owner ATK dependency in the existing Pal model

The GDD v1.3.0, chapter 09, defines the Pal's base damage coefficient against the owner's final ATK:

```text
D_base = OwnerFinalATK × PalDamageCoefficient(Level)
```

This establishes an owner-ATK dependency in the progression/combat model. D.7 also requires the Pal calculator to consume character snapshots rather than maintain an independent copy of owner ATK. The precise dependency binding is not defined in D.7 itself; D.13.5/D.13.6 provide the action-level snapshot timing constraints audited in [FB-PAL-ATK-AUD-002](AUDIT_OWNER_ATK_SNAPSHOT_CONTRACT_DRAFT.md).

Reference:
- `docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md`, section 1.3, owner ATK and Pal damage coefficient.

### 3.2 Shared Modifier & Snapshot Engine

D.13.5 establishes the action-level sequence: commit, install activation effects, calculate effective offensive statistics, create the immutable offensive snapshot, then schedule impacts. Later modifier changes may affect future resolutions, but must not retroactively change an already-created snapshot. When applied to a Pal action under D.13.6, this constrains the owner-ATK dependency to that Pal action's own engagement/snapshot boundary.

Relevant contracts include:
- `MOD-010`: offensive snapshot after activation effects, immutable afterwards;
- `MOD-011`: a new snapshot for each autonomous child action;
- `MOD-023`: no retroactive recalculation of already-engaged actions.

Reference:
- `docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md`;
- `docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md`, D.13.5, sections 9–10.

### 3.3 Pal Combat Integration

D.13.6 establishes that:

- a Pal is an autonomous offensive actor with a distinct combat-scoped `ActorId`;
- the Pal remains dependent on its owner;
- Pal attacks capture their own offensive snapshots;
- Pal impacts use the Pal source's offensive statistics and snapshot, current target defenses/shields, and eligible owner Pal modifiers;
- Pal attacks do not automatically reuse the character's normal critical probabilities or normal damage coefficients.

The detailed D.13.6 text does not fully specify how the owner-ATK dependency from chapter 09 is represented inside the Pal's immutable offensive snapshot/reference. This is an integration boundary relevant to the present audit.

Reference:
- `docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md`, D.13.6;
- `docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md`, D.13.6, especially the Pal attack engagement and offensive snapshot sections.

### 3.4 Existing Family Brawl decisions

The approved baseline records are available under `docs/working/SYS-002.D.13.7_CLF-016/decisions/` and were migrated unchanged from the legacy CLF-016 working branch.

**MOD-FB-001 — modifier groups**

- `FAMILY_BRAWL_ATTACK_DEBUFF` is an independent multiplicative ATK group.
- Its SYS-002 magnitude is the participant's currently active streak tier.
- It is separate from ordinary ATK percentage groups.

**MOD-FB-002 — actor/action eligibility and snapshot boundary**

- The Family Brawl ATK group applies to eligible player-originated offensive actions whose actual `SourceActorId` is the participant's player character.
- Pal-originated attacks and Pal combos are excluded from direct action-source eligibility.
- The owner's ordinary effective ATK contributions feed the Pal damage formula.
- The original owner-reference exclusion was narrowly superseded by MOD-FB-004; the Family Brawl ATK group is now eligible in `PAL_OWNER_ATTACK_REFERENCE`.
- Player and Pal offensive actions use their respective snapshot boundaries; snapshots remain immutable.

**MOD-FB-003 — contextual stat resolution**

The approved `StatResolutionContext` includes three purposes:

- `PLAYER_OFFENSE`;
- `PAL_OWNER_ATTACK_REFERENCE`;
- `TARGET_DEFENSE_AT_IMPACT`.

For `PAL_OWNER_ATTACK_REFERENCE`:
- the statistic subject is the Pal's owner;
- the actual action source is the Pal;
- ordinary eligible owner ATK contributions remain eligible;
- `FAMILY_BRAWL_ATTACK_DEBUFF` is eligible under MOD-FB-004;
- the exact representation of this context-specific owner-ATK dependency in the immutable Pal snapshot/reference remains an integration item, not an approved new snapshot field.

**FB-DEC-04 / FB-DEC-05 — streak mechanism and calibration**

SYS-002 V1 uses the owner-approved design calibration:

| Consecutive wins in the current daily confrontation | ATK/DEF reduction |
|---:|---:|
| 0–2 | 0% |
| 3–4 | 15% |
| 5–6 | 25% |
| 7–9 | 50% |
| 10+ | 80% |

The active tier replaces the previous tier and resets at the beginning of each new daily confrontation. These are SYS-002 design values, not a claim about the current Legend of Mushroom client.

### 3.5 Approval boundary

MOD-FB-002 and MOD-FB-003 remain approved owner decisions, subject to the narrow owner-ATK eligibility amendment explicitly approved by MOD-FB-004. This audit cannot silently reinterpret, weaken or supersede any of those decisions. MOD-FB-004 is the current authority for the owner-ATK eligibility rule; its snapshot-reference and cache integration are being audited separately.

Any further change to owner-ATK eligibility or its approved technical contract requires:
1. an explicit owner decision;
2. a formally versioned amendment or superseding decision record;
3. updates to all affected references and specifications;
4. a consistency review against D.13.5, D.13.6 and the Family Brawl contracts.

## 4. External Legend of Mushroom evidence — region-qualified

External evidence is descriptive, version-qualified and non-normative for SYS-002.

### 4.1 Official Chinese update records (4399)

The Chinese 4399 official forum provides first-party, region-specific update records for the original Chinese service. These records are historical evidence for the China client only; they do not establish that the same behavior or rollout date applied to the other Asian regions or to Global.

#### CHN-FB-001 — consecutive-win debuff affects companion damage

The official 4399 announcement titled `〖11月17日更新〗跨服竞技模式上线！` was posted on 16 November 2023 and scheduled maintenance for 17 November 2023. Under experience optimizations, it states:

> 局内同伴伤害受连胜战斗减益影响

Translation: “Companion damage during combat is affected by the consecutive-win battle debuff.”

**Evidence class:** first-party Chinese official update announcement.  
**Supported conclusion:** the Chinese-service update scheduled for 17 November 2023 explicitly documented an interaction between the consecutive-win combat debuff and in-combat companion damage.  
**Limit:** the note does not identify the internal calculation term, whether the effect was applied through owner ATK or a separate damage modifier, or the numerical reduction. The bullet itself does not name Family Brawl or another specific mode; its mode-specific scope is therefore not established by this line alone. The later January 2025 Chinese notice explicitly names Family Brawl when describing removal of the separate debuff-caused companion-damage reduction.

Source: [4399 official announcement — 17 November 2023 update](https://bbs.4399.cn/thread-view-tid-42218246).

A second official 4399 publishing surface, the 4399 game-news portal, published a recap on 20 November 2023 stating that the 17 November maintenance had included the same consecutive-win debuff interaction. This corroborates the official publication chronology; it is a second official presentation of the update, not an independent gameplay experiment.

Source: [4399 official game-news portal — 20 November 2023 update recap](https://mxdzz.4399sy.com/site2020mb/news/index?classify_id=81&id=1291).

#### CHN-FB-002 — companion damage responds to the character's in-combat ATK changes

The earliest official Chinese update located so far is the 4399 announcement `〖更新〗星图测绘，解救星舰`, posted on 22 November 2024. Under experience optimizations, it states:

> 战斗中同伴伤害受主角攻击的变化影响

Translation: “During combat, companion damage is affected by changes in the main character's ATK.”

**Evidence class:** first-party Chinese official update announcement.  
**Supported conclusion:** the Chinese service had officially documented an in-combat dependency of companion damage on changes in the protagonist's ATK by 22 November 2024.

A later 4399 announcement, posted on 9 January 2025 for the 10 January maintenance, retrospectively confirms that a previous combat-balance adjustment had made companion attacks respond to changes in the character's in-combat ATK:

> 由于此前战斗平衡调整中，同伴攻击调整为受角色局内攻击变化影响

The two statements are consistent and likely describe the same owner-ATK linkage, but the January notice does not explicitly identify the November announcement as the referenced adjustment. Therefore, 22 November 2024 is the earliest official statement located so far, not a proven exact introduction date.

Sources:
- [4399 official announcement — 22 November 2024 update](https://bbs.4399.cn/thread-view-tid-47156532).
- [4399 official announcement — 10 January 2025 update](https://bbs.4399.cn/thread-view-tid-47594736).

#### CHN-FB-003 — separate debuff-caused companion-damage reduction removed

The same 9 January 2025 announcement states:

> 为了维护战斗平衡，去除菇菇车位及家族乱斗中Debuff对同伴伤害的衰减效果。（此内容已于1月3日不停服更新后生效）

Translation: “To maintain combat balance, the debuff-induced reduction of companion damage in Mushroom Parking and Clan Brawl was removed. This change had already taken effect after the 3 January 2025 hot update.”

**Evidence class:** first-party Chinese official update announcement.  
**Supported conclusion:** the separate debuff-caused companion-damage reduction was removed in the Chinese versions of Mushroom Parking and Clan Brawl, effective after the 3 January 2025 hot update and subsequently documented in the 10 January maintenance announcement.  
**Limit:** the wording does not disclose the exact internal implementation or prove the equivalent rollout date in other regions.

Source: [4399 official announcement — 10 January 2025 update](https://bbs.4399.cn/thread-view-tid-47594736).

#### CHN-FB-004 — Family Brawl consecutive-win attribute-debuff tiers (26 January 2024)

A first-party 4399 notice specifically names Family Brawl and records two changes to its consecutive-win debuff:

> - 连胜Debuff增加生命值衰减：下一场的剩余生命值=衰减后的总生命值*当场次剩余生命值比例；
> - 细分从3到21连胜的连胜Debuff属性衰减档位；

Translation: the Family Brawl consecutive-win debuff gained an HP-decay component for the next duel, and its attribute-attenuation tiers were refined across consecutive-win counts from 3 to 21.

**Evidence class:** first-party Chinese official update notice.  
**Supported conclusion:** the Chinese Family Brawl mode had a mode-specific consecutive-win debuff with tiered attribute attenuation and a separately described HP carry-over/decay interaction by 26 January 2024. This directly confirms that the mode itself uses the consecutive-win debuff; it is not necessary to infer the mode association from the November 2023 cross-server update.  
**Limit:** the public text does not enumerate which attributes are attenuated or state the numerical ATK/DEF percentages. It must not be used to claim that the source game used the SYS-002 FB-DEC-05 values.

Source: [4399 official announcement — 26 January 2024 Family Brawl update](https://bbs.4399.cn/thread-view-tid-43016685).

#### CHN-FB-005 — Companion battle-start attribute synchronization (12 July 2024)

A first-party Chinese 4399 update notice for the Soul Tamer release states:

> 新增战斗开始时，同伴同步玩家的技能伤害、技能暴击几率、技能暴伤、BOSS伤害的属性数值。

Translation: “Added synchronization, at the start of battle, of the player's Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG attribute values to companions.”

**Evidence class:** first-party Chinese official update notice.  
**Supported conclusion:** these four named player attributes are synchronized to companions at battle start in the Chinese service.  
**Limit:** ATK is not named in this list. That omission does not prove that companions do not inherit owner ATK: the later 22 November 2024 official notice separately states that companion damage is affected by changes in the protagonist's ATK. Neither notice establishes when the owner-ATK dependency is captured.

Source: [4399 official announcement — Soul Tamer update, 12 July 2024](https://bbs.4399.cn/thread-view-tid-45500549).

**Combined historical reading:** the Chinese first-party chronology now documents (a) a general consecutive-win/companion-damage interaction in November 2023, without naming Family Brawl in that bullet; (b) a Family Brawl-specific consecutive-win debuff with tiered attribute attenuation in January 2024, although the notice does not enumerate the affected attributes; (c) battle-start synchronization of four named Pal attributes in July 2024, not including ATK; (d) companion damage responding to changes in the protagonist's ATK by 22 November 2024; and (e) removal of the debuff-caused companion-damage attenuation in Family Brawl and Mushroom Parking, effective after the 3 January 2025 hot update. The 10 January 2025 announcement retrospectively confirms that a previous balance adjustment introduced the owner-ATK linkage, but does not explicitly identify the 22 November announcement as that exact adjustment. The best-supported interpretation is that companion damage uses the owner's in-content ATK as an input and that a separate debuff-caused companion-damage attenuation was removed. If the Family Brawl consecutive-win tier changes that same owner ATK, Pal damage would likely remain indirectly affected through the ATK dependency. The official notices do not explicitly connect that exact Family Brawl ATK tier to the Pal owner-ATK input after 3 January 2025, and they do not establish the snapshot timing.

### 4.2 Japanese Family Brawl in-game hint — 9 March 2024

A Japanese player guide published on 9 March 2024 reproduces an in-game Family Brawl hint screenshot. The screenshot states:

> 1. 3連勝すると、攻撃力、防御力が30%減少  
> 2. 5連勝すると、攻撃力、防御力が50%減少  
> 3. 7連勝すると、攻撃力、防御力が80%減少  
> 4. 10連勝以上すると、攻撃力、防御力が99%減少

Translation: after 3, 5, 7 and 10 or more consecutive wins, the player's ATK and DEF are reduced by 30%, 50%, 80% and 99%, respectively.

**Evidence class:** secondary Japanese player guide reproducing an in-game hint screenshot. The screenshot is a direct in-game artifact, but the publication is not a first-party publisher notice.  
**Supported conclusion:** the historical Japanese Family Brawl client explicitly documented the consecutive-win debuff as reducing both player ATK and DEF, with the displayed thresholds and values above. This directly supports the presence of an ATK component in the historical Japanese mode.  
**Limit:** the article does not identify the exact client build or server-side rollout date. These Japanese historical values must not be assumed to apply to China, Global/Europe, or the current Japanese client. The screenshot does not establish Pal damage calculation or snapshot timing.

Sources:
- [兼杜いちろう — Guide for Clan Leaders: How to Fight in Clan Brawl (9 March 2024)](https://note.com/ichiro2077/n/n8f3583268378?hl=en), section "Details of the debuff".
- [Original in-game hint screenshot](https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200).

### 4.3 Japanese owner-ATK linkage — 14 January 2025 update record

A GameDB update summary dated 14 January 2025 for the Japanese service reports the following under "Other adjustments":

> 戦闘中の仲間ダメージは、キャラの攻撃変化に影響されます。

Translation: “During combat, companion damage is affected by changes in the character's ATK.”

**Evidence class:** secondary Japanese update summary; the page reports the 14 January maintenance but is not a first-party publisher notice.  
**Supported conclusion:** by the Japanese 14 January 2025 update record, companion damage was documented as responding to changes in the character's ATK. This is the earliest Japanese update record located so far for the owner-ATK linkage.  
**Limit:** the source does not reveal the exact internal calculation path, and the 23 January summary's phrase "previous battle-balance adjustment" does not explicitly identify the 14 January update as that adjustment. Treat the connection as consistent, not proven.

Source: [攻略DB — 14 January 2025 Japanese update summary](https://gm-db.com/kinoden_jp/30490).

### 4.4 Japanese update summary for the 23 January 2025 maintenance

A GameDB summary published on 22 January 2025 for the 23 January maintenance states:

- a **previous** battle-balance adjustment had made Pal attacks respond to the character's in-content ATK changes;
- to maintain combat balance, the 23 January maintenance removed the separate Pal-damage reduction effect caused by debuffs in both Mushroom Parking and Family Brawl.

Important precision:
- the note attributes the ATK linkage to an earlier adjustment; it does not say that the 23 January maintenance introduced that linkage;
- it does not identify the earlier adjustment's exact date/version;
- it does not expose the internal stat-resolution path, snapshot timing or numerical impact;
- it distinguishes the character's in-content ATK changes from a separate debuff-caused Pal-damage reduction effect.

Source: [攻略DB — 1/23 maintenance summary, published 22 January 2025](https://gm-db.com/kinoden_jp/31119).

### 4.5 Japanese App Store version 2.0.34

The Japanese App Store release history for version 2.0.34, dated 14 February 2025, independently records removal of the debuff-caused Pal-damage reduction effect in Mushroom Parking and Family Brawl.

This is a first-party platform release-note record for the Japanese client. It confirms the removal, but does not independently explain the owner-ATK calculation path.

Source: [Japanese App Store — Legend of Mushroom version history](https://apps.apple.com/jp/app/id6473767344).

### 4.6 Community damage-formula research

KinokoPost's damage-formula research, initially published 20 January 2025 and updated 2 July 2025, documents the following base-damage structure for most attack types:

`BaseDamage = (AttackerATK - TargetDEF) × AttackFinalCoefficient[type] × DamageMultiplier[type] / 100`.

The article explicitly distinguishes:
1. **Attacker ATK:** the attack value on the attacking side.
2. **Attack-final coefficient:** a separate coefficient channel for basic attack, combo, counterattack, skill and companion ("Pal") damage. These coefficients can be changed by in-combat buffs.
3. **Damage multiplier:** a further multiplier belonging to the relevant skill or Pal; the article notes that Pal multipliers are not displayed as percentages in the game.

The article also describes additive, multiplicative and exclusive-additive buff categories that can affect attack-final coefficients. Consequently, "Pal DMG coefficient" and the Pal's own action/damage multiplier must not be conflated with the attacker's ATK dependency.

This gives the audit a three-layer calculation model rather than a binary owner-ATK-versus-Pal-coefficient model. The January 2025 balance note separately says companion attacks were made responsive to the character's in-content ATK changes, supporting the owner-ATK layer as the intended dependency. However, the formula article does **not** show that the Family Brawl consecutive-win ATK debuff also modifies the Pal attack-final coefficient or the Pal-specific damage multiplier. It also explicitly leaves companion critical-hit and companion combo behavior uninvestigated.

Source: [KinokoPost — Legend of Mushroom damage formula](https://kinoko-wiki.com/post/2025/01/20/1963/).

### 4.7 In-combat ATK formula research

KinokoPost's in-combat ATK formula article (published 11 January 2025; updated 15 January and 10 May 2025) classifies percentage buffs/debuffs—including consecutive-battle debuffs—as a category aggregated into the in-combat ATK calculation. It distinguishes these percentage effects from separate additive attack adjustments.

The author states that the calculation was verified in Mushroom Parking and was *probably* the same in Family Brawl. This supports the owner-ATK interpretation, but the Family Brawl equivalence is explicitly qualified as probable rather than confirmed.

Source: [KinokoPost — in-combat ATK formula](https://kinoko-wiki.com/post/2025/01/11/1865/).

### 4.8 Additional Pal attribute synchronization evidence

The first-party Chinese 12 July 2024 notice (`CHN-FB-005`) is the primary evidence for battle-start synchronization of Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG. Theria Games' 4 September 2024 update summary independently lists the same four attributes.

Neither list names ATK. This is not evidence that Pal damage does not inherit owner ATK: the 22 November 2024 first-party Chinese notice later documents that companion damage is affected by changes in the protagonist's ATK. The two mechanisms must remain distinct, and the owner-ATK capture boundary remains unresolved.

Source: [Theria Games — update/leak compilation](https://theriagames.com/legend-of-mushroom/guides/leaks).

### 4.9 Regional deployment evidence matrix

This matrix separates evidence about a mechanic from evidence that an app version was published. It records public evidence located during this research pass; it is not a complete archive of every server-side deployment.

**Interpretation rule:** an App Store version date is a platform release-history date, not necessarily the effective date of a server-side rule. A short or generic store changelog cannot establish that an unlisted mechanic was absent.

| Region / service | Dated evidence located | What it establishes | What remains unproven |
|---|---|---|---|
| **China** | 17 Nov 2023 maintenance (recapped 20 Nov); 26 Jan 2024 Family Brawl streak-debuff attribute-tier update; 12 Jul 2024 battle-start Pal stat synchronization; 22 Nov 2024 owner-ATK linkage update; 3 Jan 2025 hot update, described in the 9 Jan 2025 announcement | First-party records establish a Family Brawl-specific consecutive-win debuff with tiered attribute attenuation; synchronization of four named Pal attributes at battle start; companion damage responding to protagonist ATK changes; and later removal of the debuff-caused companion-damage attenuation in Mushroom Parking and Clan Brawl. | The 26 Jan 2024 notice does not name the attenuated attributes or percentages; the July sync list does not include ATK; exact owner-ATK calculation path and capture timing; whether 22 Nov 2024 was the first deployment of owner-ATK linkage. |
| **Japan** | 9 Mar 2024 player guide reproduces an in-game Family Brawl hint showing ATK/DEF reductions of 30/50/80/99% at 3/5/7/10+ wins; GameDB update summary dated 14 Jan 2025 documents companion damage responding to character ATK changes; another GameDB summary published 22 Jan reports a 23 Jan maintenance removing the separate reduction; Japanese App Store version 2.0.34 dated 14 Feb 2025 also records the removal. | The in-game hint screenshot directly documents historical Japanese Family Brawl ATK/DEF debuff tiers. The January 2025 summaries document owner-ATK linkage and removal of the separate companion-damage attenuation; the App Store record later corroborates removal. | The 2024 hint is reproduced by a community guide, not a first-party notice, and does not identify the client build; exact server-side effective dates and the precise post-removal Pal calculation remain unproven. |
| **South Korea** | Korean App Store history: 2.0.40 (2 Jan 2025), 2.0.41 (17 Jan), 2.0.42 (26 Jan; Snowland Crisis family content) | Establishes a dated client-release sequence around the Chinese/Japanese changes. | The listed release notes do not mention the Pal owner-ATK interaction or the debuff-caused Pal-damage reduction. No direct mechanic confirmation located. |
| **Taiwan** | Taiwan App Store history: 2.0.23 (20 Dec 2024), 2.0.24 (21 Jan 2025; Frozen Wonderland version) | Establishes a dated client-release sequence. | The listed release notes do not mention either Pal mechanic. No direct mechanic confirmation located. |
| **Southeast Asia** | SEA App Store history: 2.0.21 (31 Dec 2024), 2.0.22 (26 Jan 2025; generic performance optimization) | Establishes a dated client-release sequence. | The listed release notes do not mention either Pal mechanic. No direct mechanic confirmation located. |
| **Global (Europe/Americas)** | Theria Games' third-party Global-facing update/leak digest includes a 24 Jan 2025 update section; the official Google Play listing is current but does not provide a readable historical Family Brawl rule changelog. | Establishes that a Global-facing public update digest covered content/optimization around this period. | No first-party Global source located in this pass explicitly confirms the owner-ATK linkage or removal of the separate Pal-damage reduction. Current European Android behavior remains unknown. |

**Regional disposition:**
- China has the strongest direct historical evidence and remains the primary chronology.
- Japan has a 9 March 2024 in-game hint screenshot reproduced by a player guide that explicitly shows Family Brawl ATK/DEF reductions; secondary January 2025 update records document owner-ATK linkage and removal of the separate Pal-damage attenuation, with an official App Store record corroborating the removal. The hint is not a first-party publication, and exact server-side effective dates remain qualified.
- South Korea, Taiwan and Southeast Asia currently have version-history evidence only, not mechanic-level evidence.
- Global/Europe currently has no direct public mechanic-level confirmation in the sources reviewed.
- These gaps are **unknown**, not evidence that a region did not receive the change.

### 4.10 Current Global/European applicability
The target client for this work package is Android Europe `3.0.103.12637`, reported by the owner on 17 December 2026. This identifies the compatibility target but does not resolve the interaction.

The regional matrix above shows that Chinese and Japanese evidence cannot establish Global deployment. The Global-facing Theria Games digest is a third-party source and is not a complete or first-party record of combat-rule rollout. The official Android store listing confirms the product and distribution channel but does not publish a readable historical, version-specific Family Brawl rule changelog.

**Disposition:** no reliable source located in this audit establishes that the Chinese/Japanese owner-ATK interaction or separate Pal-damage reduction removal was deployed identically to the current Global/European Android client `3.0.103.12637`. The current behavior remains `unknown`; absence of a public changelog entry is not proof that the change was not deployed.

The accessible Global-facing material found during this review does not provide a controlled Family Brawl test that isolates:
- owner ATK before/after the streak debuff;
- Pal/companion final damage coefficient before/after the streak debuff;
- Pal damage before/after the streak debuff;
- a separate Pal-damage reduction effect;
- the snapshot timing of the owner-ATK dependency and Pal damage coefficient.

**Disposition:** the Chinese and Japanese historical records support a consistent owner-ATK linkage followed by removal of a separate debuff-caused Pal-damage reduction; the exact calculation path and current Global/European Android equivalence remain unverified.

## 5. Semantic interpretation of the source-game change

The Chinese first-party record establishes a more complete historical sequence:

1. On 17 November 2023, a Chinese official update stated that in-combat companion damage was affected by the consecutive-win battle debuff (`CHN-FB-001`); that bullet does not itself name Family Brawl.
2. On 26 January 2024, a Chinese official notice explicitly named Family Brawl and documented consecutive-win debuff attribute-attenuation tiers plus a separate HP-decay rule (`CHN-FB-004`). The notice does not enumerate the attenuated attributes or percentages.
3. On 12 July 2024, a Chinese official notice documented battle-start synchronization of four specific player attributes to companions: Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG (`CHN-FB-005`). ATK was not among the four named attributes.
4. By 22 November 2024, a Chinese official update explicitly documented that companion damage responds to changes in the protagonist's ATK (`CHN-FB-002`). The 10 January 2025 announcement retrospectively confirms that a previous balance adjustment introduced this linkage, but does not explicitly identify the November update as that exact adjustment.
5. The same 10 January 2025 announcement states that the debuff-caused reduction of companion damage in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update (`CHN-FB-003`).
6. A Japanese player guide published on 9 March 2024 reproduces an in-game Family Brawl hint that explicitly lists ATK and DEF reductions of 30%, 50%, 80% and 99% at 3, 5, 7 and 10+ consecutive wins. This is direct in-game screenshot evidence for the historical Japanese client, but the publication is secondary and does not establish Chinese or Global values.
7. Japanese secondary update summaries in January 2025 document the owner-ATK linkage and the removal of the separate debuff-caused companion-damage attenuation in Family Brawl and Mushroom Parking.

Read with the published damage formula and the Japanese in-game hint, the **best-supported working interpretation** is that historical Japanese Family Brawl ATK reductions can affect Pal damage indirectly through the owner's in-content ATK, while the separate debuff-caused companion-damage attenuation was removed. This is a stronger interpretation than applying a second direct Pal-damage penalty. For China, the official notice confirms tiered attribute attenuation but does not name ATK/DEF; the Japanese screenshot is corroborating regional evidence, not proof of identical Chinese values.

There are three important limits. First, the 26 January 2024 Chinese official Family Brawl notice confirms attribute attenuation but does not name ATK specifically; the Japanese in-game hint screenshot does name ATK/DEF, but is reproduced by a community guide and cannot be treated as proof of identical Chinese values. Second, the official notices do not explicitly state that the exact Family Brawl ATK tier continues to affect the owner-ATK value consumed by Pal damage after 3 January 2025. Third, the Japanese screenshot does not establish the current Japanese client or Global/European behavior. The indirect owner-ATK interpretation is therefore strongly supported for historical Japanese behavior and plausible for the Chinese sequence, but not proven at formula level.

The formula also contains a distinct Pal/companion attack-final coefficient and a further Pal-specific damage multiplier. Their existence is established, but no source located here says that the Family Brawl consecutive-win ATK debuff modifies either factor. They must remain separate from the owner-ATK dependency unless further evidence identifies a direct interaction.

The Japanese in-combat ATK research classifies consecutive-battle debuffs within the percentage ATK buff/debuff layer, but says this was verified in Mushroom Parking and was only *probably* the same in Family Brawl. It is community formula research, not first-party confirmation. Companion critical-hit and combo behavior also remain incompletely researched.

## 6. Identified SYS-002 divergence

Before MOD-FB-004, MOD-FB-002/003 excluded `FAMILY_BRAWL_ATTACK_DEBUFF` both from direct Pal-source eligibility and from `PAL_OWNER_ATTACK_REFERENCE`.

The owner has now approved MOD-FB-004, which narrowly amends the second exclusion. The normative SYS-002 rule is now:
- the participating player's own eligible attacks receive the Family Brawl ATK reduction;
- Pal-originated attacks do not receive the modifier directly as a Pal-source modifier;
- the owner's ATK dependency consumed by Pal damage includes the Family Brawl ATK reduction through `PAL_OWNER_ATTACK_REFERENCE`;
- the Family Brawl ATK reduction is not applied again to the Pal attack-final coefficient, Pal-specific damage multiplier or a separate Pal-damage penalty.

The source-game evidence provides the rationale for this choice: Japanese update wording indicates that companion attacks respond to the character's in-content ATK changes, and the historical Japanese in-game hint explicitly lists an ATK reduction in Family Brawl. The Chinese official chronology independently documents companion damage responding to protagonist ATK changes, although the January 2024 Family Brawl notice does not enumerate the attenuated attributes.

MOD-FB-004 approves the functional owner-ATK eligibility rule for SYS-002. MOD-FB-005 approves the immutable owner-stat snapshot-reference architecture, and MOD-FB-006 approves the generic StatSnapshot schema and dedicated OwnerStatSnapshotId binding. These decisions do not establish current Global/European source-game parity; implementation-level revision/cache/hash/retention/failure details remain pending.

## 7. Owner ATK snapshot and temporal integration

The cross-document audit in [FB-PAL-ATK-AUD-002 — Owner ATK Snapshot Contract](AUDIT_OWNER_ATK_SNAPSHOT_CONTRACT_DRAFT.md), the approved decisions [MOD-FB-005](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md) and [MOD-FB-006](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md), and [FB-PAL-ATK-TECH-001 v0.5.0](TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md) define the approved architecture/schema. The companion [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md) proposes revision/cache semantics but is not owner-approved.

### 7.1 Capture timing constrained by existing contracts

D.13.5 defines the generic offensive snapshot sequence: action commit, activation effects, effective offensive-stat resolution, snapshot creation, then impact scheduling.

D.13.6 applies that sequence to Pal actions:
- `PAL_BASIC_ATTACK` captures its own Pal offensive snapshot after commit and before impact scheduling;
- `PAL_COMBO_ATTACK` is a child action and captures its own snapshot at its own engagement;
- impacts belonging to the same action consume that action's snapshot.

Accordingly, the owner `final_attack` dependency used by Pal damage is resolved at each Pal action's engagement/snapshot boundary. A later owner-stat change affects future Pal actions, not an already-engaged action. A live owner-stat lookup at impact or a single combat-start value for every later Pal action would conflict with the existing snapshot contracts.

### 7.2 Remaining implementation and canonical-integration questions

MOD-FB-006 has approved the generic StatSnapshot semantic field set and the dedicated OwnerStatSnapshotId reference on the Pal OffensiveSnapshot. The schema choice is closed for SYS-002 V1.

The remaining questions are:
1. Which existing components own SubjectStatRevision and EligibleModifierSetRevision, and what are their increment semantics?
2. What concrete language-level types, nullability representation and serialization encoding are used for the approved fields and StatSnapshotId?
3. What is the exact serialized cache-key representation, including action-activation effects and any time-sensitive inputs?
4. Does the canonical SnapshotHash contract cover the referenced StatSnapshot identity/content, and what exact canonical serialization is required?
5. What retention/garbage-collection boundary keeps referenced StatSnapshot results available for delayed impacts and historical traces?
6. What transaction/failure policy applies when the owner-stat result cannot be resolved or its reference is unavailable?
7. Which Pal skill definitions, if any, consume owner final_attack and therefore require OwnerStatSnapshotId?
8. What is the smallest consistent canonical amendment across D.7, D.13.5 and D.13.6 to integrate the approved working contract?

### 7.3 Approved architecture and schema — MOD-FB-005 / MOD-FB-006

MOD-FB-005 approves the immutable owner-stat snapshot-reference architecture. MOD-FB-006 approves its concrete semantic schema.

The Character Stats Engine exposes a generic immutable StatSnapshot identified by StatSnapshotId, with the approved fields CombatId, StatSubjectActorId, ActionSourceActorId, ActionOwnerActorId, ActionKind, ResolutionPurpose, CapturedAtUs, SubjectStatRevision, EligibleModifierSetRevision, ConfigurationVersion, ResolvedStatistics and SnapshotHash.

The Pal OffensiveSnapshot contains the dedicated OwnerStatSnapshotId field whenever its approved damage formula consumes the owner's final_attack. It references the exact StatSnapshot.StatSnapshotId; it does not duplicate the owner's ATK value or point to mutable live owner state. A generic dependency-reference collection is not adopted for this scope.

The detailed approved contract is recorded in [MOD-FB-006](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md) and [FB-PAL-ATK-TECH-001 v0.5.0](TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md). Revision ownership/cache invalidation is proposed but not owner-approved in [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md); concrete types/serialization, cache encoding, hash, retention and failure policy remain pending.

## 8. Owner arbitration — MOD-FB-004

The owner selected **Option B — Source-faithful owner-ATK application** on 17 December 2026 for its functional eligibility rule. This selection is recorded normatively in [MOD-FB-004](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-004_PAL_OWNER_ATK_DEBUFF_INHERITANCE_APPROVED.md). The immutable owner-stat snapshot-reference architecture was approved in [MOD-FB-005](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md), and its concrete semantic schema was approved in [MOD-FB-006](../decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md). Remaining open items are implementation details, not schema alternatives.

### Option A — Preserve current exclusions and explicitly exclude the Pal coefficient — rejected

This option would keep the owner-reference exclusion and define that the Family Brawl ATK group is also ineligible for any separate Pal/companion final damage coefficient. The owner did not select this option.

- Player-originated attacks receive the debuff.
- Pal-originated attacks remain excluded.
- Pal damage uses ordinary owner ATK without the Family Brawl ATK group.
- Any separate Pal/companion damage coefficient also excludes the group.
- No separate Pal-damage penalty is introduced.

**Advantages:** preserves the current owner-reference rule and closes the currently underspecified coefficient eligibility.  
**Trade-off:** may differ from the historical Japanese source-game behavior.

### Option B — Source-faithful owner-ATK application — approved for functional eligibility

MOD-FB-004 approves the following functional rules:
- the Family Brawl ATK group remains ineligible as a direct Pal-source modifier;
- the group is eligible in the owner's ATK dependency consumed by Pal damage through `PAL_OWNER_ATTACK_REFERENCE`;
- the separate Pal-specific damage-reduction effect remains absent;
- the separate Pal/companion coefficient and Pal-specific damage multiplier are not independently debuffed by the same group;
- the same ATK reduction is applied exactly once through the owner-ATK dependency.

The owner-ATK capture boundary follows the existing D.13.5/D.13.6 engagement snapshot contracts. MOD-FB-005 approves the immutable owner-stat snapshot-reference architecture, including contextual cache isolation and provenance invariants; MOD-FB-006 approves the StatSnapshot schema and dedicated OwnerStatSnapshotId binding. Revision ownership and semantic cache invalidation are proposed, but not owner-approved, in [FB-PAL-ATK-TECH-002 v0.1.0](TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md). Concrete cache-key encoding, hash, retention and failure-policy details remain pending.

**Rationale:** this follows the best-supported historical owner-ATK interpretation without applying the same debuff twice. Current Global/European source-game parity remains unverified.

### Option C — Independent Pal-coefficient debuff (non-source-faithful extension) — not approved

This option would keep `FAMILY_BRAWL_ATTACK_DEBUFF` ineligible for `PAL_OWNER_ATTACK_REFERENCE`, but deliberately apply it to the Pal/companion attack-final coefficient. The owner did not approve this option.

**Advantages:** offers a distinct SYS-002 balance choice if the design intentionally wants to debuff the Pal damage channel independently of owner ATK.  
**Trade-off:** this is **not supported as source-faithful behavior** by the evidence reviewed. The existence of a separate Pal coefficient does not prove that the Family Brawl ATK debuff modifies it. It would require an explicit design rationale and a new eligibility rule.

### Option D — Explicitly versioned mode policy — not selected

This option would represent owner-ATK and Pal/companion-coefficient eligibility as explicit mode-policy choices, allowing source-faithful and SYS-002-balance profiles. The owner did not select this additional policy/versioning layer.

**Advantages:** makes divergence configurable and explicit.  
**Trade-off:** introduces policy/versioning complexity and is unjustified unless the product genuinely requires multiple balance profiles.

**Anti-duplication constraint:** do not apply the same Family Brawl debuff through both owner ATK and the Pal/companion coefficient, or through either path plus a separate Pal-damage penalty, unless controlled evidence demonstrates that the source game intentionally stacks distinct effects.

## 9. Observational protocol and feasibility disposition

The detailed protocol is maintained separately in [PROTOCOL_FAMILY_BRAWL_PAL_ATK_OBSERVATION_DRAFT.md](PROTOCOL_FAMILY_BRAWL_PAL_ATK_OBSERVATION_DRAFT.md), version 1.4.

Following the owner's confirmation that even a one-Pal configuration leaves too many overlapping numeric indicators, **replay-only quantitative hit attribution is classified as infeasible** for the current interface. The proposed feasibility pilot and hit-sampling plan are withdrawn; the owner is not asked to perform them.

The owner has now also confirmed that the Battle Report screen only replays the combat video and provides no additional damage breakdown. This closes the remaining in-game report-screen lead: neither the replay overlay nor the Battle Report supplies source-attributed player-versus-Pal damage values.

Replays and the Battle Report remain usable for qualitative observations of combat flow, visible effects and event timing, provided those observations are not presented as source-attributed damage measurements. A candidate number cannot be classified as a Pal hit solely by proximity to a Pal animation.

The Japanese community guide is retained only as historical evidence that the interface has a Battle Report/replay view; the owner's current-client confirmation is authoritative for the functionality available in the target European Android client.

## 10. Findings and open questions

### 10.1 Findings supported by the evidence

- The SYS-002 chapter 09 model uses owner final ATK as a dependency in the Pal base-damage formula.
- D.13.5 requires offensive snapshots to be immutable after action engagement.
- D.13.6 gives Pal actions their own offensive snapshots and preserves the distinction between Pal source and owner.
- The original MOD-FB-002/003 baseline excluded the Family Brawl ATK group from the Pal owner-ATK reference; MOD-FB-004 now explicitly supersedes that narrow exclusion and approves the group in `PAL_OWNER_ATTACK_REFERENCE`.
- `CHN-FB-001`: a 17 November 2023 Chinese official update explicitly states that in-combat companion damage is affected by the consecutive-win battle debuff; the calculation path and the exact mode scope are not specified by that bullet.
- A 20 November 2023 4399 official game-news recap independently presents the 17 November update record and repeats the consecutive-win/companion-damage interaction; it corroborates the publication record but is not a separate gameplay experiment.
- `CHN-FB-002`: a 22 November 2024 Chinese official update explicitly documents companion damage responding to changes in the protagonist's ATK. A 10 January 2025 announcement retrospectively confirms a previous ATK-linkage adjustment, but does not explicitly identify the November announcement as that adjustment.
- `CHN-FB-003`: the 10 January 2025 Chinese official update confirms that the debuff-caused companion-damage attenuation in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update.
- `CHN-FB-004`: a 26 January 2024 Chinese official update explicitly names Family Brawl and documents tiered consecutive-win debuff attribute attenuation plus a separate HP-decay rule. It does not enumerate the attenuated attributes or percentages.
- `CHN-FB-005`: a 12 July 2024 Chinese official update documents battle-start synchronization of Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG to companions. It does not list ATK and does not settle the owner-ATK capture boundary.
- A 9 March 2024 Japanese player guide reproduces an in-game Family Brawl hint explicitly showing ATK/DEF reductions of 30%, 50%, 80% and 99% at 3/5/7/10+ consecutive wins; this is secondary publication of a direct in-game artifact, not a first-party update note.
- A 14 January 2025 Japanese GameDB update summary documents companion damage responding to character ATK changes; a separate 23 January update summary reports removal of the debuff-caused companion-damage reduction in Family Brawl and Mushroom Parking. Both are secondary summaries, while the Japanese App Store 2.0.34 release note later corroborates the removal.
- Japanese App Store version 2.0.34 independently confirms removal of the separate companion-damage reduction effect.
- KinokoPost's damage formula distinguishes attacker ATK, the attack-final coefficient for companion damage, and a Pal-specific damage multiplier; the sources support treating these as three separate terms. The Family Brawl streak debuff is most directly linked to the in-content ATK term; no source reviewed proves that it also modifies the other two.
- KinokoPost's in-combat ATK research includes consecutive-battle debuffs in the percentage attack-buff layer, but qualifies Family Brawl equivalence as probable rather than verified.
- The current Android Europe target is owner-reported as `3.0.103.12637`; public metadata corroborates the `3.0.103` version family but not the complete build suffix.
- Owner-confirmed UI evidence shows that reducing the loadout to one Pal does not make replay damage numbers attributable with sufficient reliability; replay-only quantitative hit measurement is infeasible under the described interface conditions.
- The owner confirms that the Battle Report screen only replays the combat video and provides no per-source damage statistics; the current-client report-screen lead is closed.
- KinokoPost's published formula distinguishes attacker ATK, a separate attack-final coefficient for companion damage, and a Pal-specific damage multiplier; these are three distinct calculation layers.
- The combined Chinese/Japanese update history is most consistent with companion attacks using the character's in-content ATK while the separate debuff-caused companion-damage attenuation was removed. The precise post-3 January 2025 source-game linkage remains qualified; SYS-002 has nevertheless adopted indirect owner-ATK inheritance as its functional design rule through MOD-FB-004. No source establishes that the streak debuff also modifies the Pal attack-final coefficient or Pal-specific multiplier.
- The regional release-history comparison provides dated version chronology for South Korea, Taiwan and Southeast Asia around January 2025, but those store records do not mention the Pal owner-ATK interaction or debuff-caused Pal-damage reduction; they are not mechanic-level confirmation.
- No first-party Global/European source located in this pass confirms deployment of the Chinese/Japanese interaction to the current Android Europe target `3.0.103.12637`.

### 10.2 Open questions

- Does the current Global/European Android client `3.0.103.12637` preserve the owner-ATK interaction documented in the Chinese/Japanese 2025 records?
- Does the Japanese 23 January 2025 note's reference to a previous ATK-linkage adjustment refer specifically to the 14 January 2025 update record, or was the change introduced earlier?
- Does the Japanese in-game hint's historical 30/50/80/99% ATK/DEF table still apply to the current Japanese service, and did the Chinese service use the same attribute-specific tiers?
- What were the exact effective dates and client/server versions for the Japanese, South Korean, Taiwanese and Southeast Asian deployments, if the changes reached those services?
- Does the Family Brawl consecutive-win tier's ATK component specifically alter the owner in-content ATK value consumed by Pal damage after the separate debuff-caused companion-damage attenuation was removed on 3 January 2025? The 26 January 2024 official note confirms attribute attenuation but does not name the attributes.
- Is there evidence that the Family Brawl ATK tier additionally modifies the Pal attack-final coefficient or Pal-specific damage multiplier?
- How is the approved owner-ATK dependency represented or referenced by the immutable Pal `OffensiveSnapshot`, and what immutable owner-stat revision does that reference identify?
- Does the D.13.6 Pal snapshot formally include the owner-ATK dependency, the Pal attack-final coefficient and the Pal-specific damage multiplier as distinct snapshot inputs?
- What cache identity and invalidation contract ensures the owner-ATK reference is distinct from `PLAYER_OFFENSE` while preserving already-created immutable Pal snapshots?

## 11. Decision and implementation boundary

EVID-FB-001 remains the approved evidence-selection policy only. MOD-FB-004 is a separate explicit owner-approved mechanic decision that narrowly amends the owner-ATK eligibility provisions of MOD-FB-002 and MOD-FB-003. All non-conflicting provisions of those decisions remain authoritative; FB-DEC-04 and FB-DEC-05 are unchanged.

The functional owner-ATK inheritance rule is approved by MOD-FB-004. The immutable owner-stat snapshot-reference architecture is approved by MOD-FB-005. The generic StatSnapshot schema and dedicated OwnerStatSnapshotId binding are approved by MOD-FB-006. Capture timing remains governed by D.13.5/D.13.6. Concrete types/serialization, revision mapping and semantic cache invalidation remain subject to the unapproved proposal FB-PAL-ATK-TECH-002 v0.1.0; cache-key encoding, hash, retention and failure-policy details remain open in FB-PAL-ATK-TECH-001 v0.5.0:
- `FAMILY_BRAWL_ATTACK_DEBUFF` is eligible in `PAL_OWNER_ATTACK_REFERENCE`, but remains excluded as a direct Pal-source modifier;
- the same debuff must not be applied again to Pal coefficients, Pal-specific multipliers or a separate Pal-damage penalty;
- Asian official source records remain the best available source-game reference when specific Global first-party evidence is unavailable, under EVID-FB-001;
- this source-game evidence does not establish Global/European parity;
- no new modifier group or resolution purpose is introduced; the dedicated OwnerStatSnapshotId field and generic StatSnapshot schema are approved by MOD-FB-006;
- implementation remains `not_started`;
- tests remain `not_executed`;
- canonical GDD v1.3.0 remains unchanged;
- MOD-FB-005 is the approved architecture decision and MOD-FB-006 is the approved schema decision;
- FB-PAL-ATK-TECH-001 v0.5.0 records the approved schema.
- FB-PAL-ATK-TECH-002 v0.1.0 is a revision/cache proposal only and is not owner-approved.
- Implementation remains blocked pending approval and implementation-detail closure.

## 12. Source register

1. **攻略DB — published 22 January 2025, summary of 23 January maintenance:** previous battle-balance adjustment made Pal attacks respond to character in-content ATK changes; separate debuff-caused Pal-damage reduction removed in Mushroom Parking and Family Brawl.  
   https://gm-db.com/kinoden_jp/31119

2. **Japanese App Store — version 2.0.34, 14 February 2025:** independently confirms removal of debuff-caused Pal-damage reduction in Mushroom Parking and Family Brawl.  
   https://apps.apple.com/jp/app/id6473767344

3. **KinokoPost — damage formula research, 20 January 2025, updated 2 July 2025:** documents `(Attacker ATK - Target DEF) × AttackFinalCoefficient × DamageMultiplier / 100`; distinguishes the companion attack-final coefficient from the Pal's own damage multiplier; companion critical-hit and combo behavior not investigated.  
   https://kinoko-wiki.com/post/2025/01/20/1963/

4. **KinokoPost — in-combat ATK formula, 11 January 2025, updated 15 January and 10 May 2025:** places consecutive-battle debuffs in the percentage in-combat ATK buff/debuff layer; verified by the author in Mushroom Parking, with Family Brawl equivalence stated as probable rather than confirmed.  
   https://kinoko-wiki.com/post/2025/01/11/1865/

5. **Theria Games — update/leak compilation, 4 September 2024 Pal adjustments:** lists battle-start synchronization for Pal Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG; does not establish the owner-ATK dependency.  
   https://theriagames.com/legend-of-mushroom/guides/leaks

6. **LegendOfMushroom.gg — damage calculation guide:** Global-facing general ATK/DEF and damage-coefficient explanation; does not isolate the Family Brawl Pal owner-ATK interaction.  
   https://legendofmushroom.gg/guides/how-your-damage-is-actually-calculated

7. **Official Google Play — Legend of Mushroom Android listing:** identifies the Android product and lists the app as updated on 27 November 2026 in the accessible English listing; the page does not expose the installed app version/build.  
   https://play.google.com/store/apps/details?id=com.mxdzzus.google

8. **AAPKs — Android package metadata:** lists Legend of Mushroom `v3.0.103 (424)`, updated 10 October 2026; third-party metadata only and does not verify the owner's full `3.0.103.12637` build string.  
   https://aapks.com/apk/legend-of-mushroom/

9. **兼杜いちろう — Guide for Clan Leaders: How to Fight in Clan Brawl (9 March 2024):** documents that completed battles can be replayed and labels separate overall battle, detailed battle and Battle Report screens. The article does not describe a per-source player-versus-Pal damage breakdown; it is a lead for checking the current client's report UI, not proof of such a feature.  
   https://note.com/ichiro2077/n/n8f3583268378?hl=en

10. **4399 official forum — `〖11月17日更新〗跨服竞技模式上线！` (posted 16 November 2023; maintenance scheduled for 17 November 2023):** explicitly states `局内同伴伤害受连胜战斗减益影响` (“in-combat companion damage is affected by the consecutive-win battle debuff”). First-party Chinese-service evidence; does not specify the calculation path.  
    https://bbs.4399.cn/thread-view-tid-42218246

11. **4399 official forum — `〖更新〗星图测绘，解救星舰` (posted 22 November 2024):** states `战斗中同伴伤害受主角攻击的变化影响` (“during combat, companion damage is affected by changes in the main character's ATK”). Earliest official Chinese statement located so far for the owner-ATK linkage; not proven to be the exact first deployment.  
    https://bbs.4399.cn/thread-view-tid-47156532

12. **4399 official forum — `〖更新〗家族多人副本升级-雪国危机玩法上线！` (posted 9 January 2025; maintenance scheduled for 10 January 2025):** retrospectively confirms that a previous balance adjustment made companion attacks respond to the character's in-combat ATK changes, and states that the separate debuff-caused companion-damage reduction in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update. The announcement does not explicitly identify the earlier ATK-linkage adjustment by date/version.  
    https://bbs.4399.cn/thread-view-tid-47594736

13. **4399 official game-news portal — `〖更新公告〗新增跨服排位赛段位、跨服竞技场模式！` (published 20 November 2023; recaps the 17 November maintenance):** repeats the statement that in-combat companion damage is affected by the consecutive-win battle debuff. This is an additional official publishing surface for the same update record, not an independent controlled test.  
    https://mxdzz.4399sy.com/site2020mb/news/index?classify_id=81&id=1291

14. **Korean Apple App Store — `버섯커 키우기` version history:** records versions 2.0.40 (2 January 2025), 2.0.41 (17 January 2025) and 2.0.42 (26 January 2025; Snowland Crisis family content). The visible release notes do not mention the Pal owner-ATK interaction or the separate Pal-damage reduction. Platform release history only; not mechanic-level evidence.  
    https://apps.apple.com/kr/app/id6467117398

15. **Taiwan Apple App Store — `菇勇者傳說` version history:** records version 2.0.24 on 21 January 2025 and version 2.0.23 on 20 December 2024. The visible release notes do not mention the Pal owner-ATK interaction or the separate Pal-damage reduction. Platform release history only; not mechanic-level evidence.  
    https://apps.apple.com/tw/app/id6466405648

16. **Southeast Asia Apple App Store — `Legend of Mushroom: Rush - SEA` version history:** records version 2.0.22 on 26 January 2025 (generic performance optimization) and version 2.0.21 on 31 December 2024. The visible release notes do not mention the Pal owner-ATK interaction or the separate Pal-damage reduction. Platform release history only; not mechanic-level evidence.  
    https://apps.apple.com/sg/app/legend-of-mushroom-rush-sea/id6473259128

17. **Theria Games — Global-facing update/leak digest, 24 January 2025 section:** documents a contemporaneous Global-facing content/optimization update, but the material located does not explicitly confirm the Pal owner-ATK interaction or removal of the separate debuff-caused Pal-damage reduction. Third-party digest; absence is not proof of non-deployment.  
    https://theriagames.com/legend-of-mushroom/guides/leaks

18. **攻略DB — Japanese 14 January 2025 update summary:** reports `戦闘中の仲間ダメージは、キャラの攻撃変化に影響されます` (“during combat, companion damage is affected by changes in the character's ATK”). Secondary update summary; earliest Japanese record located for this owner-ATK linkage, not proof of the exact first deployment.  
    https://gm-db.com/kinoden_jp/30490

19. **4399 official forum — `1月26日不停服更新公告` (posted 25 January 2024 for the 26 January update):** explicitly names Family Brawl and states that its consecutive-win Debuff received HP decay and more granular attribute-attenuation tiers from 3 to 21 consecutive wins. The notice does not list the attenuated attributes or percentages.  
    https://bbs.4399.cn/thread-view-tid-43016685


20. **兼杜いちろう — Guide for Clan Leaders: How to Fight in Clan Brawl (9 March 2024):** reproduces an in-game Japanese Family Brawl hint screenshot explicitly listing ATK and DEF reductions of 30%, 50%, 80% and 99% at 3, 5, 7 and 10+ consecutive wins. The guide is a secondary publication; the screenshot is a direct in-game artifact for the historical Japanese client, not a first-party update notice.  
    https://note.com/ichiro2077/n/n8f3583268378?hl=en  
    Screenshot: https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200

21. **4399 official forum — `天空一声巨响，驭魂师闪亮登场！` (posted 12 July 2024):** states that companions synchronize the player's Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG attribute values at battle start. ATK is not among the named attributes; this does not prove the absence of a separate owner-ATK dependency.  
    https://bbs.4399.cn/thread-view-tid-45500549

**Research status:** in-game source-attribution routes assessed as unavailable; China has first-party evidence for a Family Brawl-specific consecutive-win attribute debuff (26 January 2024), battle-start synchronization of four named Pal attributes (12 July 2024), owner-ATK linkage (22 November 2024) and removal of the debuff-caused companion-damage attenuation effective after 3 January 2025. The 26 January notice does not enumerate the attenuated attributes; the July sync list does not name ATK. Japan has a 9 March 2024 in-game hint screenshot reproduced by a player guide that explicitly shows Family Brawl ATK/DEF tiers, plus secondary 2025 update records for owner-ATK linkage and removal and an official App Store record corroborating removal. South Korea, Taiwan, Southeast Asia and Global have version chronology but no mechanic-level confirmation located in this pass. SYS-002 functional owner-ATK inheritance is approved by MOD-FB-004; immutable owner-stat snapshot-reference architecture is approved by MOD-FB-005; the generic StatSnapshot schema and dedicated OwnerStatSnapshotId binding are approved by MOD-FB-006; implementation-level revision/cache/hash/retention/failure details remain pending. Current European source-game behavior, exact regional rollout dates and source-game calculation path remain unresolved.  
**Evidence policy:** EVID-FB-001 approved.  
**Mechanic-level owner decision:** MOD-FB-004 functional owner-ATK inheritance approved; MOD-FB-005 immutable owner-stat reference architecture approved; MOD-FB-006 StatSnapshot schema and OwnerStatSnapshotId binding approved; implementation details pending.  
**Implementation:** `not_started`.  
**Tests:** `not_executed`.
