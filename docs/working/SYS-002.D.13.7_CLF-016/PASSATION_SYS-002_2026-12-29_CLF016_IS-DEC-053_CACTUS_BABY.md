# SYS-002 · CLF-016 · IS-DEC-053 confirmed-hit eligibility · 29 December 2026

- Repository: TheoChastrePradat/SYS-002-Game-Development. Working branch: docs/clf-016-recovery-drafts-2026-12-16. Verified parent: `621e3d6b1b5b7a8725ca053774c3d53db8a687bf`.
- Main: `78bed437f2bdc93d15964b318388b3a8b1fa5916`; merge base: `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`; before this checkpoint 361 ahead, 3 behind. Check live refs before further work.
- [IS-DEC-053](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md) A–E explicitly approved and authorized by the owner. Integrated only for CACTUS_BABY. [Prior passation](PASSATION_SYS-002_2026-12-28_CLF016_CACTUS_BABY_TRACE.md).
- For CACTUS_BABY, an otherwise eligible confirmed hit counts even if fully absorbed by a shield, under ordinary damage immunity, or with zero effective HP damage. Evaded, invalidated and absolutely invulnerable blocked impacts do not count. No implicit protection bypass. Preserve IS-DEC-052 parent cardinality, same-impact dependent delivery, consumption and recovery.
- [Technical trace](specifications/AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md), PAL_SKILL reviews, InputSet audit/proposal 0.60, GENESIS matrix 0.54, data schemas 1.32 and Recoverable Execution 0.34 aligned. Seven synthetic eligibility and retry cases passed; engine tests not_executed.
- No earlier decision changed. No canonical GDD modification, implementation, physical schema, merge, rebase or PR.
- IS-AUD-020 partially resolved; IS-AUD-019 open; CLF-016 pending_validation; implementation not_started.
- Next: trace Pieuvre de Pirate source-event discrepancy under IS-DEC-051 separately. Keep the missing CACTUS_BABY versioned profile, hit-to-impact correlation, damage configuration, targeting, stacking and physical recovery adapter as open dependencies; seek owner arbitration only for an unresolved functional choice supported by evidence.
