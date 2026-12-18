# SYS-002 / Mush · CLF-016 handoff · 18 December 2026

- **Work item** `CLF-016-IS-AUD-001` · IS-AUD-020 · InitialState to GENESIS
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Verified parent** [`a8dbfa4c4ff0d5a5dc434b9b2fc33252f985de4f`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/a8dbfa4c4ff0d5a5dc434b9b2fc33252f985de4f) · `diverged` · 306 ahead / 2 behind before this checkpoint
- **Verified main** `dcee5a201ae16281e770a9a5a5d0bf0df89590de` · canonical GDD v1.3.0 unchanged
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`

## 1. Decision recorded

The [previous handoff](PASSATION_SYS-002_2026-12-18_CLF016_RUNTIME_IDENTITIES.md) requested review of the clock ordinal. The owner replied « validation » on 18 December 2026. [IS-DEC-021](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) approves the last committed domain event ordinal in the verified prefix, absent for an empty journal even at POST_COMMIT. Keep IS-DEC-011 to IS-DEC-014 for ordering, IS-DEC-015 for time, IS-DEC-016 for references, IS-DEC-017 for generations and IS-DEC-018 to IS-DEC-020 for counters and identities.

[IS-DEC-009](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md) keeps one authoritative collection of operation bodies with disjoint ordered queue references. [IS-DEC-010](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) preserves the three phase states and strict pre-execution GENESIS in [matrix §8.2](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#82-strict-pre-execution-genesis). Earlier decisions stand. Physical encoding and precise allocation algorithms remain open.

## 2. Synchronized documents

| Document | Disposition |
|---|---|
| [InputSet audit 0.23](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) §4.20 and [proposal 0.23](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) §§7.2.2–7.2.14 and 9.2–9.14 | IS-DEC-001 through IS-DEC-021 approved only in scope. |
| [Field matrix 0.16](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) §§7–8 | IS-AUD-020 partially resolved. Comparison and role mappings approved. Clock and references approved. Generation scopes approved. Counter structure approved. First eight sequences approved. Additional identities and cycles approved. Clock ordinal approved. Action commit ordinal open. |
| [Checkpoint audit 0.3](specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) §5 and [data-schema 1.4](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) §3.2 | Unchanged. CombatCheckpoint draft 0.3 still awaits coherence review. |
| [Recoverable Execution 0.6](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) §8.3 and R05 | No change to the cursor, recovery paths or approval boundaries. |

## 3. Exact next work

Resume **IS-AUD-020** at [matrix §7.7](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-action-commit-ordinal) and [proposal §7.2.14](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7214-proposed-action-commit-ordinal). **Owner review pending** for `ActionCommitRecord.CommitOrdinal` as a strictly increasing per-combat order of successful action commitments. Check [D.13.2 §§15–16](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) and [Recoverable Execution §5.1](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md). Keep transaction sequence and event ordinal distinct. No starting value, stride or exhaustion policy selected.

After arbitration, review [remaining producers and numeric allocation rules](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#77-clock-references-generations-and-counters) separately. Keep the allocation algorithm, physical adapters, later phase progress and causal admission order open. Use [D.13.1.3 and D.13.3 §§2–9](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md) and [CLF-013 §14](../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md).

Then continue IS-AUD-019 for matrix §§3–6 and review the CP-INV-007 / R05 wording in §9 without changing approved decisions. IS-AUD-002 and IS-AUD-005 remain open. No instantiated InputSet/GENESIS pair was available. The complete InputSet and MOD-FB-005 remain unapproved, FC-AUD-010 open and CombatResult pending audit. CLF-016 stays `pending_validation`, implementation `not_started` and tests `not_executed`.

## 4. Continuity

Use the commit containing this handoff as the continuation point. Follow the [working README](README.md). Recheck branch HEAD, main, merge base and divergence on resumption. Record each explicit approval with its exclusions, synchronize the affected documents and handoff, inspect the diff, commit on this branch and verify the remote HEAD. Report the exact commit, handoff URL and any unsaved change. Preserve a checkpoint before disruptive operations. No PR, merge, rebase or migration was performed. Keep Pal ATK research on its separate branch. Never merge into `main` automatically.
