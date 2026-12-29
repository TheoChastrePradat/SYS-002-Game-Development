# SYS-002 · CLF-016 · IS-AUD-020 Pirate Octopus audit · 29 December 2026

- Repository: TheoChastrePradat/SYS-002-Game-Development.
- Working branch: docs/clf-016-recovery-drafts-2026-12-16.
- Parent checkpoint: 209a295e22d3bb26096f52250b408fb877753262.
- Main: 78bed437f2bdc93d15964b318388b3a8b1fa5916.
- Merge base: 11c3aefa39bafa45cd9b28b403e5756ca1ad95e8.
- Branch status at checkpoint: 362 commits ahead, 3 behind; diverged. Do not merge or rebase this legacy working branch automatically.
- Prior continuation: [IS-DEC-053 Cactus Bébé passation](PASSATION_SYS-002_2026-12-29_CLF016_IS-DEC-053_CACTUS_BABY.md).

## Work completed

Opened the separate IS-AUD-020 audit for Pirate Octopus. Reviewed:
- GDD V1.3.0 chapter 9, including D.9.4 T035 and the hit-counter/eligible-event rules.
- GDD V1.3.0 chapter 10, including D.10.1 T041 and the Pirate Octopus family/catalogue descriptions.
- GDD V1.3.0 D.13.6 Pal action, combo, event and profile contracts.
- SCHED-005/006 and the prior IS-DEC-051 PAL_SKILL producer constraints.
- Existing IS-AUD-020 PAL_SKILL traceability and Cactus Bébé follow-up records.
- External secondary sources: Mobi.gg page updated 28 July 2026; TheriaGames 4 September 2024 adjustment preview; Talk Android community guide.

## Principal finding

The repository contains a genuine source-event and output-semantics discrepancy:
- D.9.4 generically names Pirate Octopus in a threshold of X normal attacks.
- D.10.1 describes +60% combo damage and an extra attack every three combos.
- Mobi.gg describes +60% combo damage and +200% additional damage every three combos.
- TheriaGames records a historical adjustment preview removing the periodic effect and leaving +60% combo damage.

The current live profile and version are not pinned. The current game behavior cannot be inferred by combining these descriptions. The best-supported candidate for a periodic trigger is a combo event, but it remains unconfirmed. “Extra damage” does not prove a distinct action.

## Technical constraints preserved

- PAL_COMBO_ATTACK is a child action of an eligible PAL_BASIC_ATTACK, not a second ordinary Scheduler commitment.
- Combo projectiles are independent impacts; the combo action itself is the counting candidate, subject to an explicit success boundary.
- The CombatEvent envelope preserves source, owner, ActionId, RootActionId, causal event and damage-component identity.
- SCHED-006 remains one ordinary activation per actor and timestamp.
- PAL-008 requires a complete, version-pinned PalCombatProfile; no populated Pirate Octopus producer profile was found.
- No new rank, quota exemption, event kind, physical field, independent PAL_SKILL or extra attack is approved.

## Current artifacts

- [Pirate Octopus audit](specifications/AUDIT_CLF-016_IS-AUD-020_PIRATE_OCTOPUS_REVIEW.md).
- [IS-AUD-020 PAL_SKILL traceability inventory](specifications/AUDIT_CLF-016_IS-AUD-020_PAL_SKILL_TRACEABILITY.md).
- [IS-AUD-020 PAL_SKILL general review](specifications/AUDIT_CLF-016_IS-AUD-020_PAL_SKILL_REVIEW.md).
- [IS-DEC-051](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-051_PAL_SKILL_PRODUCER_ADMISSION_SCHEDULING_RECOVERY_APPROVED.md).
- [IS-DEC-052](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md).
- [IS-DEC-053](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md).

## Next action

Obtain the current in-game Pirate Octopus details screenshot or versioned profile export. If the periodic effect exists, obtain a short combat trace that distinguishes combo success from normal attack success and establishes whether the bonus is attached to the combo or is a separate action. Then update the audit with evidence and submit only genuinely unresolved functional choices for owner approval.

## Status

IS-AUD-020 partially resolved · IS-AUD-019 open · CLF-016 pending_validation · implementation not_started · engine tests not_executed.

No owner decision was created or inferred. No canonical GDD or main-branch change was made.
