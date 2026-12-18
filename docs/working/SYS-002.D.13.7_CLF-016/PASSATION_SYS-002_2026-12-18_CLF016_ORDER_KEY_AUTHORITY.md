# SYS-002 / Mush · CLF-016 handoff · 18 December 2026

- **Work item** `CLF-016-IS-AUD-001` · IS-AUD-020 · InitialState to GENESIS
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Decision commit and parent of this proposal** [`760a91b91effd48ac6ad10927afd466a5f6d32e0`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/760a91b91effd48ac6ad10927afd466a5f6d32e0) · `diverged` · 296 ahead / 2 behind before this review
- **Verified main** `dcee5a201ae16281e770a9a5a5d0bf0df89590de` · canonical GDD v1.3.0 unchanged
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`

## 1. Decision recorded

The working branch advanced from `d3b291cfac78b11c4d6f7d2cabae7b5ec99b3bd6` (295 ahead / 2 behind) to the verified decision commit above. The [previous handoff](PASSATION_SYS-002_2026-12-18_CLF016_GENESIS_CURSOR_APPROVED.md) requested review of a single source per ordering component. The owner replied « Oui je valide. » on 18 December 2026. [IS-DEC-011](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) records that approval and its exclusions. For each category of independent operation, derive a value when immutable evidence and pinned rules determine it uniquely. Otherwise keep its assignment once with its logical owner and resolve it by scoped identity. Reject missing, ambiguous or conflicting evidence for that path. Never switch sources on restore.

[IS-DEC-009](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) keeps one authoritative collection of operation bodies with disjoint ordered queue references. [IS-DEC-010](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) preserves the three phase states and strict pre-execution GENESIS in [matrix §8.2](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#82-strict-pre-execution-genesis). Earlier decisions stand. No field layout, missing-role comparison or allocation scheme was approved.

## 2. Synchronized documents

| Document | Disposition |
|---|---|
| [InputSet audit 0.13](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) §4.20 and [proposal 0.13](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) §§7.2.2–7.2.4 and 9.2–9.4 | IS-DEC-001 through IS-DEC-011 approved only in scope. |
| [Field matrix 0.6](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) §§7–8 | IS-AUD-020 partially resolved. Only the rule in §7.4 is approved for ordering evidence. §§7.5–7.7 remain proposals. |
| [Checkpoint audit 0.3](specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) §5 and [data-schema 1.4](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) §3.2 | Unchanged. CombatCheckpoint draft 0.3 still awaits coherence review. |
| [Recoverable Execution 0.6](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) §8.3 and R05 | No change to the cursor, recovery paths or approval boundaries. |

## 3. Exact next work

Resume **IS-AUD-020** at [matrix §7.5](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#75-proposed-sources-for-the-five-indirect-values) and [proposal §7.2.4](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#724-proposed-binding-of-the-five-indirect-values). **The next decision concerns these five sources only.** Should the two priorities be derived from the pinned ordering policy, and should the root action, designated actor and scheduled operation respectively own any non-reproducible root sequence, actor key and operation ordinal within the combat? Preserve the direct time and ID on the operation. IS-DEC-011 alone does not approve these choices.

After arbitration, review [the seven operation kinds and missing roles](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#76-operation-categories-and-missing-roles). Check the three-operation counterexample before selecting a placement for a genuinely absent rank. Review [clock, references, generations and counters](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#77-clock-references-generations-and-counters) separately. Keep the allocation algorithm, physical adapters, later phase progress and causal admission order open. Use [D.13.1.3 and D.13.3 §§2–9](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) and [CLF-013 §14](../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md).

Then continue IS-AUD-019 for matrix §§3–6 and review the CP-INV-007 / R05 wording in §9 without changing approved decisions. IS-AUD-002 and IS-AUD-005 remain open. No instantiated InputSet/GENESIS pair was available. The complete InputSet and MOD-FB-005 remain unapproved, FC-AUD-010 open and CombatResult pending audit. CLF-016 stays `pending_validation`, implementation `not_started` and tests `not_executed`.

## 4. Continuity

Use the commit containing this handoff as the continuation point. Follow the [working README](README.md). Recheck branch HEAD, main, merge base and divergence on resumption. Record each explicit approval with its exclusions, synchronize the affected documents and handoff, inspect the diff, commit on this branch and verify the remote HEAD. Report the exact commit, handoff URL and any unsaved change. Preserve a checkpoint before disruptive operations. No PR, merge, rebase or migration was performed. Keep Pal ATK research on its separate branch. Never merge into `main` automatically.
