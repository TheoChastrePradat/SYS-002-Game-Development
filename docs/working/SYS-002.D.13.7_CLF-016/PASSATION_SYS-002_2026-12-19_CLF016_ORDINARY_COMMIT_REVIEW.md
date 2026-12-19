# SYS-002 / Mush · CLF-016 handoff · 19 December 2026

## Continuity

- **Repository** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Verified HEAD before this checkpoint** [`5012abc0b114cdd10761a00a87bb666dbbbe6ddb`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/5012abc0b114cdd10761a00a87bb666dbbbe6ddb) · 319 ahead / 3 behind
- **Verified main** `78bed437f2bdc93d15964b318388b3a8b1fa5916` · GDD v1.3.0
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`
- **Configuration** GPT-6.3 Astra Élevé confirmed by owner. Owner explicitly resumed IS-DEC-032 only and confirmed sufficient quota for this review. [Model protocol](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/working/MODEL_SELECTION_PROTOCOL_DRAFT.md) applies. No exceptional escalation.
- **Continuation point** Use the commit introducing this handoff. Recheck live references and follow the [README](README.md). No merge, rebase or migration. No unrelated paused task resumed.

## Findings and scope

The [previous handoff](PASSATION_SYS-002_2026-12-19_CLF016_PHASE_1_APPROVED_PAUSE.md) requested a review of the ordinary action guard. [Chapter 13, T147 and T150](../../GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md) confirms that SCHED-006 and the Pal contracts are approved. Preserve the existing one-ordinary-activation limit per executing actor and logical timestamp. A Pal is an autonomous executor. [IS-DEC-031](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) remains the latest InputSet approval. Its exclusion of a new limit leaves SCHED-006 intact. Previous decisions remain unchanged.

[IS-DEC-032](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#85-proposed-recovery-evidence-for-sched-006) is a proposal for recovery evidence only. A complete record must distinguish no prior ordinary success from one identified commitment. Selection, cancellation after success, child actions, owner identity and retries must be interpreted consistently with the original facts. No new priority, schema field, gameplay limit or implementation is approved.

## Sources and checks

Reviewed [D.13.1 §6, D.13.2 §§7 and 15–16, D.13.3 §§4 and 9 and D.13.6 §§6–8](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md), [CLF-001–015](../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md), [R03](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md), [IS-DEC-014](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md), [IS-DEC-022](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md), [IS-DEC-030](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) and IS-DEC-031. The canonical chapter and annex were verified against main and this working branch.

Updated the README, this handoff, [matrix 0.29 §8.5](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#85-proposed-recovery-evidence-for-sched-006), [audit 0.35 §4.20](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md), [proposal 0.35 §7.2.24](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7224-proposed-recovery-evidence-for-sched-006) and [schema 1.11 §3.2](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). Clarified the earlier §7.2.22 wording in light of §7.2.23 and corrected the SCHED-006 status in the schema. No decision records modified. Checked the diff, links, anchors, tables, preservation of §§8.1–8.4 and illustrative cases outside the engine. No other uncommitted changes in scope. Implementation `not_started`, tests `not_executed`, IS-AUD-020 partially resolved and CLF-016 `pending_validation`.

## Exact next action

After live verification and README review, obtain owner arbitration on [IS-DEC-032](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#85-proposed-recovery-evidence-for-sched-006) for the recovery key, verified coverage, atomic enforcement and retry behavior. The owner's consent to resume the audit grants no approval of the proposal. Leave all unrelated paused work untouched.

Announce recommendations before each unit. M0 GPT-6.2 Sol Instantané for mechanical checks, M1 GPT-6.2 Sol Moyen for routine GitHub operations and recording an approval, M2 GPT-6.3 Astra Moyen for cross-document review, M3 GPT-6.3 Astra Élevé for critical deterministic replay analysis. Astra Très élevé and Maximum require prior explicit authorization.

Keep producer bindings, numerical limits, remaining concrete phase step and physical mappings, intra-AoE visibility, IS-AUD-019, CP-INV-007 / R05, IS-AUD-002, IS-AUD-005, FC-AUD-010 and the outstanding coherence reviews open. InputSet and MOD-FB-005 remain unapproved as a whole. CombatResult still awaits audit.
