# SYS-002.D.13.7 — Family Brawl Pal ATK Observation Protocol

## Replay observability assessment and alternative evidence route

**Protocol ID:** FB-PAL-ATK-TEST-001  
**Version:** 0.4  
**Reference date:** 17 December 2026  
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

Priority order:

1. **Official or regional update notes:** identify explicit changes to companion/Pal damage behavior. Every claim must retain the exact region, app version and mode named by the source. A Japanese note is not proof of identical European behavior.
2. **Community formula research with disclosed methodology:** use published formulas and controlled tests to identify distinct calculation terms. Record which cases were not tested and whether the author labels a mode-specific inference as probable.
3. **Cross-source consistency:** compare update notes with independently researched attack/damage formulas and Pal attribute synchronization notes. Do not treat a formula for general combat as proof of a Family Brawl-specific modifier.
4. **Current-client documentation:** use owner-supplied screenshots or visible stat descriptions only to establish what the European client exposes. The replay and Battle Report cannot supply Pal-specific damage values.
5. **Other game modes:** may help establish general Pal scaling or the meaning of a damage coefficient, but results from modes without the same consecutive-win debuff cannot establish Family Brawl behavior.
6. **Pal equipped versus unequipped comparisons:** not sufficient on their own because Pals can grant passive owner stats and other effects; aggregate duel damage cannot be attributed to the Pal attack channel.

No in-game quantitative measurement method is currently validated. No further replay sampling or Battle Report inspection is requested.

## 7. Formula decomposition to preserve during research

Treat the following as separate factors, based on the published Japanese formula research:

1. **Attacker ATK** — the attacking side's in-content ATK value; the January 2025 balance note says companion attacks were made responsive to the character's in-content ATK changes.
2. **Companion/Pal attack-final coefficient** — a separate attack-type coefficient that can be affected by in-combat buffs.
3. **Pal-specific damage multiplier** — an additional multiplier associated with the Pal or its action; the research notes that Pal multipliers are not displayed as ordinary percentages in the game.

The Family Brawl consecutive-win ATK debuff is most directly linked by the available source wording to factor 1. Do not assume it also modifies factors 2 or 3 without explicit evidence.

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
- Documentary research: **in progress**.
- Japanese source-game owner-ATK inheritance: **supported by update-note wording; exact internal bridge not independently verified**.
- Current European Android owner-ATK behavior: **unresolved**.
- Whether the Family Brawl streak debuff modifies the Pal attack-final coefficient or Pal-specific multiplier: **no supporting evidence located**.
- Snapshot timing: **unresolved**.
- Implementation: `not_started`.
- Tests: `not_executed`.
