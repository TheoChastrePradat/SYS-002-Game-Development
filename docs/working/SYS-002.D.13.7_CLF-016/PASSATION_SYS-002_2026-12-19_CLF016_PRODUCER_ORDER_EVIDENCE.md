# SYS-002 / Mush · CLF-016 handoff · 19 December 2026

## Continuity

- **Repository** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Verified HEAD before this checkpoint** [`a216ca3759507891863195a2d6b4c5ec82e984f0`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/a216ca3759507891863195a2d6b4c5ec82e984f0) · 315 ahead / 3 behind
- **Verified main** `78bed437f2bdc93d15964b318388b3a8b1fa5916` · GDD v1.3.0
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`
- **Configuration** Owner-reported GPT-6.3 Astra Élevé, M3 for phase progress and deterministic replay. [Model protocol](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/working/MODEL_SELECTION_PROTOCOL_DRAFT.md) applied under explicit owner instruction. No exceptional escalation.
- **Continuation point** Use the commit introducing this handoff. Recheck live references and follow the [README](README.md). No merge, rebase or migration. No unrelated paused task resumed.

## Decision and scope

The owner replied « Valisation » directly to the question on solution C in the [previous handoff](PASSATION_SYS-002_2026-12-19_CLF016_SAME_EVENT_ORDER.md). This was read as approval of [IS-DEC-029](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) only. Preserve provenance and identify each producer and output. Reconstruct a position only if retained immutable source facts uniquely determine it. Otherwise retain minimal exact pre-allocation evidence in the same commit. Verify the full original admission group including resolved and invalidated operations. Keep [IS-DEC-027](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) and [IS-DEC-028](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) intact. Physical fields, retention duration, producer priorities and phase progression remain open.

## Task routing

Before each unit, state the recommended tier, model and effort. M0 uses GPT-6.2 Sol Instantané for mechanical checks. M1 uses GPT-6.2 Sol Moyen for recording an approval and routine GitHub operations. M2 uses GPT-6.3 Astra Moyen for cross-document review. M3 uses GPT-6.3 Astra Élevé for deterministic replay and phase progress. The most recent reported setting was Astra Élevé. The previous quota reading is historical. Recheck availability on resumption. Astra Très élevé and Maximum require prior explicit owner authorization.

## Sources and synchronization

Reviewed [D.13.3 §§4–9](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md), [CP-DEC-05](decisions/DECISION_SYS-002.D.13.7_CLF-016_COMBATCHECKPOINT_CP-DEC_APPROVED.md), [CP-AUD-005 and CP-INV-019–020](specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md), [IS-DEC-010](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md), [IS-DEC-018](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md), the causal admission decisions above and R03. The phase proposal follows the outstanding cursor question in IS-AUD-020.

This checkpoint includes the decision, README, this handoff, [InputSet audit 0.31 §4.20](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md), [proposal 0.31 §§7.2.21–22 and 9.22](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md), [matrix 0.25 §7.7](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-producer-order-evidence) and §8.3, [Recoverable Execution 0.11 §5.4](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) and [data-schema 1.8 §3.2](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). Checked source identities, scope, links, anchors, tables, unchanged §§8.1–8.2 and illustrative order, membership and retry cases outside the engine. No other uncommitted changes in scope. No interruption reported. Implementation `not_started`, tests `not_executed`, CLF-016 `pending_validation`.

## Exact next action

IS-AUD-020 remains partially resolved. At M3, obtain owner arbitration on [IS-DEC-030, matrix §8.3](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#83-proposed-phase-progress-after-genesis) and [proposal §7.2.22](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7222-proposed-phase-progress-after-genesis). Should `PhaseStepOrdinal` count each separately committed unit of phase work once, including local reaction processing, with zero increments for mere admission, pure transitions and retries? The proposed scope is one logical timestamp and phase per combat, across subphases, resetting only on a new pair. This is pending. No new transaction boundaries are proposed.

Keep producer bindings, numerical limits, concrete phase step mappings, intra-AoE visibility, IS-AUD-019, CP-INV-007 / R05, IS-AUD-002, IS-AUD-005, FC-AUD-010 and the outstanding coherence reviews open. InputSet and MOD-FB-005 remain unapproved as a whole. CombatResult still awaits audit.
