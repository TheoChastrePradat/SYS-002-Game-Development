# SYS-002 / Mush · CLF-016 handoff · 18 December 2026

- **Work item** `CLF-016-IS-AUD-001` · InitialState to GENESIS
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Decision commit and parent of this review** [`c32c45eb39f5aefb5b6ea587f0875817acb86695`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/c32c45eb39f5aefb5b6ea587f0875817acb86695)
- **Verified main** `dcee5a201ae16281e770a9a5a5d0bf0df89590de` · GDD v1.3.0 unchanged
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`

## 1. Verified checkpoint

The [previous handoff](PASSATION_SYS-002_2026-12-18_CLF016_GENESIS_COHERENCE.md) requested a decision on the phase vocabulary and initial Scheduler state. The working branch moved from `1fdbf92fd2c1198f55b801c9987d5392cf2b85db` (293 ahead / 2 behind) to the verified decision commit above (294 ahead / 2 behind), still `diverged`. This follow-up records the next proposal. Use its containing commit and recheck both live HEADs, merge base and counts at resumption. No PR, merge, rebase or migration was performed. Keep Pal ATK research separate.

## 2. Decision recorded

[IS-DEC-010](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) records the owner’s reply « Oui je valide. » on 18 December 2026. Preserve `NOT_STARTED`, `IN_PROGRESS` and `CLOSED`. At the combat’s logical origin, GENESIS starts in phase 0 `EXPIRE_EFFECTS`, `NOT_STARTED`, with zero completed steps. The reaction chain is absent and the initial causal queue is explicitly `[]`. Keep all pending ordinary operations in canonical order. `NextOperationId` identifies the first independent operation due and selectable for that instant and phase, or is absent. Later admitted reactions remain recoverable.

This approval is limited to those points. [IS-DEC-009](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md), [CP-DEC-05](decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md) and prior decisions stand. No conversion of legacy `OPEN` or new lifecycle, command, RNG, hash, storage, mode or POST_COMMIT numbering policy is approved.

## 3. Synchronized documents

| Document | Review scope |
|---|---|
| [InputSet audit 0.11](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) and [proposal 0.11](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) | Audit §4.20 and proposal §§3.1, 7.2.2–7.2.3, 11 and 13. IS-DEC-001 through IS-DEC-010 approved only in scope. |
| [Field matrix 0.4](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) | §§7–8 separate the approved cursor from unresolved evidence. IS-AUD-020 remains partially resolved. The proposal in §7.4 has no owner approval. |
| [Checkpoint audit 0.3](specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) and [data-schema 1.4](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) | CP-AUD-005, audit §5 and schema §3.2 align. `CombatCheckpoint` draft 0.3 remains `pending_coherence_review`. |
| [Recoverable Execution 0.6](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) | §8.3 carries the initial Scheduler projection. R05 and the remaining clauses retain their previous approval boundaries. |

## 4. Exact next work

Resume **IS-AUD-020** at [matrix §7.4](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#74-evidence-for-the-ordering-key) and proposal §7.2.3. The review traced five indirect order-key values across action, effect, actor readiness and system work. A copied queue can agree with an incorrect pointer. The proposed rule assigns each key component one independently verifiable source per operation category. Derive it from frozen inputs and pinned rules if reproducible, otherwise retain its assignment once by scoped identity. **Owner review of that rule is pending.** Do not treat the reply to IS-DEC-010 as approval of this subsequent proposal.

After arbitration, specify the concrete carrier and scope for each value, handling of actorless and rootless work, combat time origin, references, generations and deterministic counters. Use [D.13.1.3 and D.13.3 §§2–9](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) and [CLF-013 §14](../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md). Preserve the GENESIS rule in §8.

Then continue IS-AUD-019 for §§3–6 and review the CP-INV-007 / R05 wording in §9 without changing approved decisions. IS-AUD-002 and IS-AUD-005 remain open. No instantiated InputSet/GENESIS pair was available. The complete InputSet and MOD-FB-005 remain unapproved, FC-AUD-010 open and CombatResult pending audit. CLF-016 stays `pending_validation`, implementation `not_started` and tests `not_executed`.

## 5. Continuity

Follow the [working README](README.md) at each start, completed unit and stop. Record only explicit approvals with their exclusions. Keep the affected drafts, README and latest handoff synchronized. Inspect the diff, commit on the working branch, verify the remote HEAD and report the exact continuation link. Report any unsaved change. Preserve a checkpoint before disruptive operations. Never merge into `main` automatically.
