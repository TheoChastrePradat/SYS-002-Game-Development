# SYS-002.D.13.7 — Family Brawl Pal ATK Interaction

**Working branch:** `docs/sys-002-family-brawl-pal-atk`  
**Base:** `main`  
**Base commit at branch creation:** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`  
**Main advancement since branch creation:** PR #2 and PR #3 merged; `main` is 2 commits ahead of this branch. The intervening changes are confined to repository workflow files; this branch's seven existing files are under `docs/working/` and do not overlap. Final PR mergeability will be checked before integration.  
**Audit status:** `under_audit`  
**Audit version:** `1.1`  
**Observation protocol:** `FB-PAL-ATK-TEST-001 v0.9` (documentary research only; regional provenance enforced)  
**Current target client:** Android Europe `3.0.103.12637` (owner-reported 17 December 2026)  
**Owner approval for this audit:** `none`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

## Purpose

This work package audits the interaction between the Family Brawl consecutive-win ATK debuff and Pal-originated damage, with particular attention to:

- the owner-ATK dependency used by Pal damage;
- actor/source/owner eligibility;
- the distinction between an indirect owner-ATK reduction and a separate Pal-damage reduction;
- the immutable offensive-snapshot boundary for Pal actions;
- the possible divergence between SYS-002's approved decisions and historical Japanese Legend of Mushroom behavior.

## Scope boundary

This branch does not reopen the complete Pal damage formula, Pal critical mechanics, target DEF, Pal scheduling, or all Family Brawl rules. Those topics are considered only where they materially affect the owner-ATK dependency or snapshot boundary.

No approved SYS-002 decision is amended by this audit. External game evidence is non-normative until the owner explicitly arbitrates it.

## Baseline decision records

The following already-approved decision records were migrated **without content changes** from the legacy CLF-016 working branch into this branch so the audit has its decision dependencies available from a clean `main` base:

- `MOD-FB-001` — independent multiplicative modifier groups;
- `MOD-FB-002` — Family Brawl modifier eligibility, Pal exclusion and snapshot boundary;
- `MOD-FB-003` — contextual stat resolution;
- `FB-DEC-04` — consecutive-win debuff mechanism;
- `FB-DEC-05` — SYS-002 V1 debuff calibration and daily reset.

Their original owner-approval dates and status fields are preserved. This migration is not a new approval and does not alter their normative content.

## Documents

- [Pal ATK interaction audit](specifications/AUDIT_FAMILY_BRAWL_PAL_ATK_INTERACTION_DRAFT.md)
- [Replay observation protocol — draft](specifications/PROTOCOL_FAMILY_BRAWL_PAL_ATK_OBSERVATION_DRAFT.md)
- [MOD-FB-001](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-001_INDEPENDENT_MULTIPLICATIVE_GROUPS_APPROVED.md)
- [MOD-FB-002](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-002_ACTOR_SCOPE_PAL_EXCLUSION_AND_SNAPSHOT_APPROVED.md)
- [MOD-FB-003](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-003_CONTEXTUAL_STAT_RESOLUTION_APPROVED.md)
- [FB-DEC-04](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-04_CONSECUTIVE_WIN_DEBUFF_MECHANISM_APPROVED.md)
- [FB-DEC-05](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-05_DEBUFF_CALIBRATION_AND_DAILY_RESET_APPROVED.md)

## Chinese first-party historical findings

The owner has approved three historical research conclusions, recorded in the audit as:
- `CHN-FB-001`: the 17 November 2023 Chinese official update states that in-combat companion damage is affected by the consecutive-win battle debuff. The bullet does not name Family Brawl or another specific mode; mode-specific scope is not established by this record alone.
- `CHN-FB-002`: a 22 November 2024 Chinese official update explicitly states that companion damage is affected by changes in the protagonist's ATK. The 10 January 2025 announcement retrospectively confirms a previous ATK-linkage adjustment but does not explicitly identify the November update as that exact adjustment.
- `CHN-FB-003`: the same announcement states that the separate debuff-caused reduction of companion damage in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update.

These are Chinese-service historical findings only. They do not automatically establish equivalent behavior or rollout dates in South Korea, Japan, Taiwan, Southeast Asia or the Global ecosystem (Europe/Americas). China is the first research priority; each other region and client version is tracked separately.

Official sources:
- https://bbs.4399.cn/thread-view-tid-42218246
- https://mxdzz.4399sy.com/site2020mb/news/index?classify_id=81&id=1291
- https://bbs.4399.cn/thread-view-tid-47156532
- https://bbs.4399.cn/thread-view-tid-47594736

Japanese update summaries (secondary):
- https://gm-db.com/kinoden_jp/30490
- https://gm-db.com/kinoden_jp/31119
Japanese App Store release note:
- https://apps.apple.com/jp/app/id6473767344

## Regional evidence status

The audit now contains a region-by-region deployment evidence matrix:
- **China:** direct first-party records for the 2023 consecutive-win/companion interaction, the 22 November 2024 owner-ATK linkage and the 3 January 2025 removal of the separate debuff-caused companion-damage reduction.
- **Japan:** a 14 January 2025 secondary update record documents owner-ATK linkage; a 23 January summary reports removal of the separate Pal-damage reduction; the official App Store 2.0.34 note (14 February) corroborates the removal. Exact server-side effective dates remain unproven.
- **South Korea, Taiwan and Southeast Asia:** dated App Store release histories found around January 2025, but no mechanic-level Pal ATK/debuff confirmation located.
- **Global (Europe/Americas):** no first-party mechanic-level confirmation located. The current European Android behavior remains unknown.

Store publication dates are not treated as server-side effective dates. Missing changelog entries are not treated as proof that a mechanic was absent.

## Owner-confirmed replay limitation

The owner confirms that replays display damage (red) and regeneration (green), but overlapping combat numbers do not reliably identify whether a hit came from the player or a Pal. The owner also confirms that even a one-Pal loadout leaves too many numeric indicators for reliable attribution. These are recorded as `OBS-FB-UI-001` and `OBS-FB-UI-002`. Replay-only quantitative Pal-hit measurement is therefore classified as infeasible; replays remain qualitative evidence only. The owner confirms that the Battle Report in the current European client only replays the combat video and provides no source-specific damage statistics. This is recorded as `OBS-FB-UI-003`; the replay and report-screen routes are both closed for quantitative player-versus-Pal damage attribution. The research therefore proceeds through regional update notes and documented formula studies. The Chinese first-party chronology and Japanese January 2025 update records are most consistent with indirect inheritance through the character's in-combat ATK, while a separate Pal-damage reduction was removed. This is a working interpretation, not a fully proven reconstruction of the internal formula. The damage formula distinguishes attacker ATK, the Pal/companion attack-final coefficient and the Pal-specific damage multiplier as separate terms; the current European build's exact behavior remains unverified.

## Repository rules

1. Research observations, hypotheses, design proposals and owner-approved decisions remain separate.
2. No amendment to MOD-FB-002 or MOD-FB-003 is made without explicit owner approval.
3. No new Pal modifier group, snapshot field, stat-resolution purpose or calculation stage is assumed.
4. The canonical GDD v1.3.0 on `main` remains unchanged while this branch is under review.
5. Implementation remains `not_started`; tests remain `not_executed`.
6. The branch is eligible for a Pull Request only after its audit and any resulting decision records have passed owner review and cross-document consistency checks.
