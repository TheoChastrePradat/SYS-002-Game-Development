# SYS-002.D.13.7 — Family Brawl Pal ATK Interaction

**Working branch:** `docs/sys-002-family-brawl-pal-atk`  
**Base:** `main`  
**Base commit at branch creation:** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`  
**Main advancement since branch creation:** PR #2 and PR #3 merged; `main` is 2 commits ahead of this branch. The intervening changes are confined to repository workflow files; this branch's work-package documents are under `docs/working/` and do not overlap. Final PR mergeability will be checked before integration.  
**Audit status:** `under_audit`  
**Audit version:** `1.10`  
**Observation protocol:** `FB-PAL-ATK-TEST-001 v1.7` (documentary research only; regional provenance enforced)  
**Current target client:** Android Europe `3.0.103.12637` (owner-reported 17 December 2026)  
**Owner approval:** `EVID-FB-001 and MOD-FB-004/005/006 approved; StatSnapshot schema approved; implementation-level integration details pending`  
**Implementation:** `not_started`  
**Tests:** `not_executed`

## Purpose

This work package audits the interaction between the Family Brawl consecutive-win ATK debuff and Pal-originated damage, with particular attention to:

- the owner-ATK dependency used by Pal damage;
- actor/source/owner eligibility;
- the distinction between an indirect owner-ATK reduction and a separate Pal-damage reduction;
- the immutable offensive-snapshot boundary for Pal actions;
- the possible divergence between SYS-002's approved decisions and historical Asian Legend of Mushroom behavior.

## Scope boundary

This branch does not reopen the complete Pal damage formula, Pal critical mechanics, target DEF, Pal scheduling, or all Family Brawl rules. Those topics are considered only where they materially affect the owner-ATK dependency or snapshot boundary.

This audit's research does not itself amend approved decisions. EVID-FB-001 selects the best available regional source-game evidence but does not amend mechanic rules. MOD-FB-004 is the explicit owner-approved amendment to owner-ATK eligibility in MOD-FB-002/003. MOD-FB-005 approves the immutable owner-stat snapshot-reference architecture, and MOD-FB-006 approves the generic StatSnapshot schema plus the dedicated OwnerStatSnapshotId binding. Remaining implementation-level integration details are tracked across FB-PAL-ATK-TECH-001 and the companion revision/cache proposal FB-PAL-ATK-TECH-002. These decisions do not establish current Global/European source-game parity.

## Baseline decision records

The following already-approved decision records were migrated **without content changes** from the legacy CLF-016 working branch into this branch so the audit has its decision dependencies available from a clean `main` base:

- `MOD-FB-001` — independent multiplicative modifier groups;
- `MOD-FB-002` — Family Brawl modifier eligibility, Pal exclusion and snapshot boundary;
- `MOD-FB-003` — contextual stat resolution;
- `FB-DEC-04` — consecutive-win debuff mechanism;
- `FB-DEC-05` — SYS-002 V1 debuff calibration and daily reset.

Their original owner-approval dates and status fields are preserved. This migration is not a new approval and does not alter their normative content.

A separate owner-approved amendment, **MOD-FB-004**, was created on this branch on 17 December 2026. It supersedes only the prior exclusion of `FAMILY_BRAWL_ATTACK_DEBUFF` from `PAL_OWNER_ATTACK_REFERENCE`; the direct Pal-source exclusion remains. A second owner-approved decision, **MOD-FB-005**, approves the immutable owner-stat snapshot-reference architecture without approving a concrete field name or serialized schema.

## Documents

- [Pal ATK interaction audit](specifications/AUDIT_FAMILY_BRAWL_PAL_ATK_INTERACTION_DRAFT.md)
- [Owner ATK Snapshot Contract audit](specifications/AUDIT_OWNER_ATK_SNAPSHOT_CONTRACT_DRAFT.md)
- [Pal Owner ATK Snapshot Reference — technical specification draft](specifications/TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md)
- [Revision Ownership & Cache Invalidation — technical proposal draft](specifications/TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md)
- [Replay observation protocol — draft](specifications/PROTOCOL_FAMILY_BRAWL_PAL_ATK_OBSERVATION_DRAFT.md)
- [EVID-FB-001 — Asian official-source fallback policy](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_EVID-FB-001_ASIAN_OFFICIAL_SOURCE_FALLBACK_APPROVED.md)
- [MOD-FB-004 — Pal owner-ATK debuff inheritance](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-004_PAL_OWNER_ATK_DEBUFF_INHERITANCE_APPROVED.md)
- [MOD-FB-005 — Immutable owner-stat snapshot reference](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md)
- [MOD-FB-006 — StatSnapshot schema and dedicated Pal reference](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md)
- [MOD-FB-001](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-001_INDEPENDENT_MULTIPLICATIVE_GROUPS_APPROVED.md)
- [MOD-FB-002](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-002_ACTOR_SCOPE_PAL_EXCLUSION_AND_SNAPSHOT_APPROVED.md)
- [MOD-FB-003](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_MOD_FB-003_CONTEXTUAL_STAT_RESOLUTION_APPROVED.md)
- [FB-DEC-04](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-04_CONSECUTIVE_WIN_DEBUFF_MECHANISM_APPROVED.md)
- [FB-DEC-05](../SYS-002.D.13.7_CLF-016/decisions/DECISION_SYS-002.D.13.7_CLF-016_FAMILY_BRAWL_FB-DEC-05_DEBUFF_CALIBRATION_AND_DAILY_RESET_APPROVED.md)

## Chinese first-party historical findings

The audit records the following Chinese first-party historical findings:
- `CHN-FB-001`: the 17 November 2023 Chinese official update states that in-combat companion damage is affected by the consecutive-win battle debuff. The bullet does not name Family Brawl or another specific mode; mode-specific scope is not established by this record alone.
- `CHN-FB-002`: a 22 November 2024 Chinese official update explicitly states that companion damage is affected by changes in the protagonist's ATK. The 10 January 2025 announcement retrospectively confirms a previous ATK-linkage adjustment but does not explicitly identify the November update as that exact adjustment.
- `CHN-FB-003`: the same announcement states that the debuff-caused attenuation of companion damage in Mushroom Parking and Clan Brawl was removed, effective after the 3 January 2025 hot update.
- `CHN-FB-004`: a 26 January 2024 official notice explicitly confirms a Family Brawl consecutive-win debuff with tiered attribute attenuation and a separate HP-decay rule. The notice does not enumerate the attenuated attributes or percentages.
- `CHN-FB-005`: a 12 July 2024 official notice documents battle-start synchronization of Skill DMG, Skill Crit Rate, Skill Crit DMG and Boss DMG to companions. ATK is not listed, and its snapshot timing remains unresolved.

These are Chinese-service historical findings only. They do not automatically establish equivalent behavior or rollout dates in South Korea, Japan, Taiwan, Southeast Asia or the Global ecosystem (Europe/Americas). China is the first research priority; each other region and client version is tracked separately.

Official sources:
- https://bbs.4399.cn/thread-view-tid-42218246
- https://mxdzz.4399sy.com/site2020mb/news/index?classify_id=81&id=1291
- https://bbs.4399.cn/thread-view-tid-47156532
- https://bbs.4399.cn/thread-view-tid-47594736
- https://bbs.4399.cn/thread-view-tid-43016685
- https://bbs.4399.cn/thread-view-tid-45500549

Japanese in-game Family Brawl hint (community guide reproducing in-game screenshot):
- https://note.com/ichiro2077/n/n8f3583268378?hl=en
- https://assets.st-note.com/img/1709921448136-0fIaWI1Tzd.png?width=1200

Japanese update summaries (secondary):
- https://gm-db.com/kinoden_jp/30490
- https://gm-db.com/kinoden_jp/31119
Japanese App Store release note:
- https://apps.apple.com/jp/app/id6473767344

## Owner-approved evidence policy

**EVID-FB-001 — approved 17 December 2026.** If sufficiently specific first-party Global evidence is unavailable for a mechanic, official Asian records are the best available source-game reference for SYS-002. China is the primary historical reference; Japan, South Korea, Taiwan and Southeast Asia are tracked independently. This policy does not imply Global/European parity and does not itself amend mechanic-level decisions. MOD-FB-004 is the separate explicit owner-approved amendment to the narrow owner-ATK eligibility provisions in MOD-FB-002/003.

## Owner-approved mechanic decision — MOD-FB-004

**Status:** approved 17 December 2026.

The Family Brawl consecutive-win ATK debuff is eligible in the Pal owner's `PAL_OWNER_ATTACK_REFERENCE` stat-resolution context. Therefore, Pal damage is indirectly affected through the owner's effective ATK.

This does **not** make the Pal the modifier subject or apply the debuff directly to Pal-originated actions:
- the Pal remains `ActionSourceActorId`;
- the owner remains `ActionOwnerActorId`;
- the Family Brawl ATK group contributes once through the owner's ATK reference;
- it is not applied again to the Pal attack-final coefficient, Pal-specific damage multiplier or a separate Pal-damage penalty.

MOD-FB-004 narrowly amends MOD-FB-002 and MOD-FB-003 for functional eligibility. Capture timing follows the existing D.13.5/D.13.6 engagement snapshot contracts, MOD-FB-005 approves the immutable owner-stat snapshot-reference architecture, and MOD-FB-006 approves its semantic schema and dedicated reference. The approved StatSnapshot schema and OwnerStatSnapshotId binding are recorded in [FB-PAL-ATK-TECH-001 v0.5.0](specifications/TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md). Revision ownership and cache invalidation are proposed, not approved, in [FB-PAL-ATK-TECH-002 v0.1.0](specifications/TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md). Implementation remains `not_started`; tests remain `not_executed`.

Decision record: [MOD-FB-004 — Pal owner-ATK debuff inheritance](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-004_PAL_OWNER_ATK_DEBUFF_INHERITANCE_APPROVED.md).

## Owner-approved architecture decision — MOD-FB-005

**Status:** approved 17 December 2026.

Each Pal offensive action whose damage formula consumes the owner's `final_attack` must retain an immutable reference to the exact context-resolved owner-stat snapshot/result in its own `OffensiveSnapshot`. The reference is captured at that action's engagement boundary, after applicable activation effects and before impact scheduling. Impacts must not read mutable live owner ATK. The Pal must not maintain an independent persistent copy of owner ATK. Contextual cache isolation and revision provenance are mandatory.

The canonical GDD validates the Stat Snapshot component architecturally but does not define a separately referenceable immutable owner-stat result identity or retention lifecycle. MOD-FB-006 now approves the generic StatSnapshot semantic field set and the dedicated OwnerStatSnapshotId reference on the Pal OffensiveSnapshot. FB-PAL-ATK-TECH-001 v0.5.0 records the approved schema. FB-PAL-ATK-TECH-002 v0.1.0 proposes revision ownership and cache invalidation semantics but remains unapproved; concrete field types/serialization, cache encoding, hash composition, failure policy and post-combat retention details remain open.

Decision record: [MOD-FB-005 — Immutable owner-stat snapshot reference](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-005_IMMUTABLE_OWNER_STAT_SNAPSHOT_REFERENCE_APPROVED.md).

## Owner-approved schema decision — MOD-FB-006

**Status:** approved 17 December 2026.

The existing Character Stats Engine Stat Snapshot component uses a generic immutable StatSnapshot result identified by StatSnapshotId. Its approved semantic fields are CombatId, StatSubjectActorId, ActionSourceActorId, ActionOwnerActorId, ActionKind, ResolutionPurpose, CapturedAtUs, SubjectStatRevision, EligibleModifierSetRevision, ConfigurationVersion, ResolvedStatistics and SnapshotHash. For Pal owner-ATK dependency resolution, ResolvedStatistics must include final_attack.

The Pal OffensiveSnapshot uses a dedicated OwnerStatSnapshotId reference to that StatSnapshotId whenever its approved damage formula consumes the owner's final_attack. The field is absent for actions that do not consume that dependency. A generic dependency collection is not adopted for this scope.

Decision record: [MOD-FB-006 — StatSnapshot schema and dedicated Pal reference](decisions/DECISION_SYS-002.D.13.7_FAMILY_BRAWL_MOD-FB-006_STAT_SNAPSHOT_SCHEMA_AND_PAL_REFERENCE_APPROVED.md).

Technical specification: [FB-PAL-ATK-TECH-001 v0.5.0](specifications/TECHNICAL_SPECIFICATION_PAL_OWNER_ATK_SNAPSHOT_REFERENCE_DRAFT.md).

Revision/cache proposal: [FB-PAL-ATK-TECH-002 v0.1.0](specifications/TECHNICAL_SPECIFICATION_REVISION_OWNERSHIP_CACHE_INVALIDATION_DRAFT.md) — draft, not owner-approved.

## Regional evidence status

The audit now contains a region-by-region deployment evidence matrix:
- **China:** direct first-party records for the 2023 consecutive-win/companion interaction; a Family Brawl-specific tiered attribute debuff (26 January 2024); battle-start synchronization of four named Pal attributes, not including ATK (12 July 2024); owner-ATK linkage (22 November 2024); and removal of debuff-caused companion-damage attenuation effective after 3 January 2025.
- **Japan:** a 9 March 2024 player guide reproduces an in-game Family Brawl hint showing ATK/DEF reductions of 30/50/80/99% at 3/5/7/10+ wins; secondary January 2025 update records document owner-ATK linkage and removal of separate Pal-damage attenuation; the official App Store 2.0.34 note (14 February) corroborates removal. The hint is not a first-party publication; current Japanese parity and exact effective dates remain unproven.
- **South Korea, Taiwan and Southeast Asia:** dated App Store release histories found around January 2025, but no mechanic-level Pal ATK/debuff confirmation located.
- **Global (Europe/Americas):** no first-party mechanic-level confirmation located. The current European Android behavior remains unknown.

Store publication dates are not treated as server-side effective dates. Missing changelog entries are not treated as proof that a mechanic was absent.

## Owner-confirmed replay limitation

The owner confirms that replays display damage (red) and regeneration (green), but overlapping combat numbers do not reliably identify whether a hit came from the player or a Pal. The owner also confirms that even a one-Pal loadout leaves too many numeric indicators for reliable attribution. These are recorded as `OBS-FB-UI-001` and `OBS-FB-UI-002`. Replay-only quantitative Pal-hit measurement is therefore classified as infeasible; replays remain qualitative evidence only. The owner confirms that the Battle Report in the current European client only replays the combat video and provides no source-specific damage statistics. This is recorded as `OBS-FB-UI-003`; the replay and report-screen routes are both closed for quantitative player-versus-Pal damage attribution. The research therefore proceeds through regional update notes and documented formula studies. The Chinese first-party chronology is most consistent with Pal damage using the character's in-content ATK while a separate debuff-caused companion-damage attenuation was removed. A Japanese in-game hint screenshot reproduced by a player guide explicitly shows that the historical Japanese Family Brawl streak debuff reduces both ATK and DEF (30/50/80/99% at 3/5/7/10+ wins). These findings informed the owner's approval of indirect owner-ATK inheritance for SYS-002 in MOD-FB-004. The Chinese official January 2024 notice does not name the attenuated attributes, and the Japanese screenshot does not prove identical Chinese values or current Global behavior. The exact source-game post-3 January linkage remains qualified; SYS-002 capture timing and immutable owner-stat dependency-reference architecture/schema are approved under D.13.5/D.13.6 and MOD-FB-005/MOD-FB-006, while implementation-level revision, cache, hash, retention and failure details remain under technical specification. The damage formula distinguishes attacker ATK, the Pal/companion attack-final coefficient and the Pal-specific damage multiplier as separate terms; the current European build's exact behavior remains unverified.

## Repository rules

1. Research observations, hypotheses, design proposals and owner-approved decisions remain separate.
2. Apply EVID-FB-001 when selecting source-game evidence; preserve region/version provenance and do not infer Global parity.
3. MOD-FB-004 is the explicit owner-approved amendment to the narrow owner-ATK eligibility clauses in MOD-FB-002/003. MOD-FB-005 approves the immutable dependency architecture; MOD-FB-006 approves its StatSnapshot semantic schema and dedicated OwnerStatSnapshotId binding. Any further normative change requires a separate owner-approved decision.
4. No new Pal modifier group, stat-resolution purpose or calculation stage is introduced. Revision ownership and cache invalidation are proposed in FB-PAL-ATK-TECH-002 v0.1.0 but remain unapproved. Concrete language types, serialization, cache encoding, hash, retention and failure policy remain pending.
5. The canonical GDD v1.3.0 on `main` remains unchanged while this branch is under review.
6. Implementation remains `not_started`; tests remain `not_executed`.
7. The branch is eligible for a Pull Request only after its audit and any resulting decision records have passed owner review and cross-document consistency checks.
