# SYS-002.D.13.7 — Family Brawl Pal ATK Observation Protocol

## Replay observability assessment and alternative evidence route

**Protocol ID:** FB-PAL-ATK-TEST-001  
**Version:** 0.3  
**Reference date:** 17 December 2026  
**Target client:** Legend of Mushroom — Android, Europe, `3.0.103.12637` (owner-reported)  
**Mode label observed:** `Bataille de clans` (French client; owner identifies this as Family Brawl)  
**Status:** `in_game_source_attribution_unavailable`  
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

## 6. Alternative evidence routes — constraints

Potential alternatives must be assessed before use:

1. **Official or regional update notes:** can establish documented rule changes, but only when the wording explicitly covers the relevant region, version and mode.
2. **Controlled community research:** may support a mechanism if the author documents the setup, variables and measurement method. Unqualified claims are not treated as proof.
3. **Other game modes with aggregate damage statistics:** may help study general Pal scaling, but aggregate player damage does not isolate Pal damage and cannot by itself establish Family Brawl debuff behavior.
4. **Pal equipped versus unequipped comparison:** not sufficient on its own. Removing Pals may also remove passive stat bonuses or other owner modifiers; aggregate damage differences cannot be attributed to the Pal damage channel unless these effects are independently controlled.
5. **Combat replay visual estimation:** rejected for quantitative source attribution under the current interface.

No alternative quantitative method is currently validated.

## 7. Evidence and decision gate

The audit may proceed using documentary evidence or a newly discovered source-specific report. Any proposed experiment must specify:
- the measured variable;
- how Pal-originated damage is identified independently of player damage;
- how owner ATK and Pal-specific coefficients are controlled separately;
- target DEF and mitigation controls;
- region, client version and mode;
- uncertainty and exclusion rules.

If source attribution cannot be independently established, the result must remain inconclusive. Aggregate damage, win/loss outcome or combat duration must not be presented as a direct Pal damage measurement.

No approved SYS-002 decision is amended until the owner reviews the evidence and explicitly approves a separate decision record.

## 8. Current status

- Replay UI limitation: **owner-confirmed**.
- One-Pal replay isolation: **owner-confirmed insufficient**.
- Replay-only quantitative Pal-hit test: **rejected as infeasible**.
- Battle Report quantitative attribution: **unavailable; video-only**.
- In-game source-attribution route: **closed for the current UI surfaces**.
- Battle Report screen source-specific breakdown: **not yet verified**.
- Documentary research: **in progress**.
- Owner-ATK pathway: **unresolved**.
- Pal-coefficient pathway: **unresolved**.
- Snapshot timing: **unresolved**.
- Implementation: `not_started`.
- Tests: `not_executed`.
