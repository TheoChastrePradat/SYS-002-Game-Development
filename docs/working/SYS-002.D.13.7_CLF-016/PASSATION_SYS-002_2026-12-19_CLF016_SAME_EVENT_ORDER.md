# SYS-002 / Mush · CLF-016 handoff · 19 December 2026

## Continuity

- **Repository** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch** `docs/clf-016-recovery-drafts-2026-12-16`
- **Verified HEAD before this checkpoint** [`1c0a6756c2c718bec82f3cd7100160ba3d36dcfb`](https://github.com/TheoChastrePradat/SYS-002-Game-Development/commit/1c0a6756c2c718bec82f3cd7100160ba3d36dcfb) · 314 ahead / 3 behind
- **Verified main** `78bed437f2bdc93d15964b318388b3a8b1fa5916` · GDD v1.3.0
- **Merge base** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`
- **Configuration** Owner-reported GPT-6.3 Astra Élevé, M3 for deterministic replay and ordering. [Model protocol](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/working/MODEL_SELECTION_PROTOCOL_DRAFT.md) applied under explicit owner instruction. No exceptional escalation.
- **Continuation point** Use the commit introducing this handoff. Recheck live references and follow the [README](README.md). No merge, rebase or migration. No unrelated paused task resumed.

## Decision and scope

The [previous handoff](PASSATION_SYS-002_2026-12-19_CLF016_CAUSAL_ADMISSION_FIFO.md) requested review of ordering within one event under [IS-DEC-027](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md). The owner replied « Je valide. » to the comparator and rejection of ambiguous ties. [IS-DEC-028](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) covers ascending definition rank, actual producer occurrence rank and output position before allocation. Reject missing bindings, policy conflicts and indistinguishable distinct outputs before publication. Verify original evidence on replay. All earlier decisions, FIFO and strict GENESIS remain intact. No concrete priority list, storage binding, complete contract or implementation approved.

## Task routing

At the owner's request, announce the tier, recommended model and effort before each unit. M0 uses GPT-6.2 Sol Instantané for mechanical checks. M1 uses GPT-6.2 Sol Moyen for recording an explicit approval and routine GitHub checks. M2 uses GPT-6.3 Astra Moyen for cross-document review. M3 uses GPT-6.3 Astra Élevé for the critical replay question in IS-DEC-029. These are recommendations. The owner reported Astra Élevé with 53% remaining in the five-hour window at the start of this unit. Recheck availability on resumption. Astra Très élevé and Maximum require prior explicit owner authorization.

## Sources and synchronization

Reviewed [D.13.1 §§8–13 and D.13.3 §§5–9](../../GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md), [CLF-010, CLF-011 and CLF-013 §14](../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md), [IS-DEC-016](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md), [IS-DEC-018](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md), [IS-DEC-019](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md), [IS-DEC-020](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) and [IS-DEC-026](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md). Trigger eligibility, deduplication and reserved gameplay priorities retain their original scope.

This checkpoint includes the decision, README, this handoff, [InputSet audit 0.30 §4.20](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md), [proposal 0.30 §§7.2.20–21 and 9.21](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md), [matrix 0.24 §7.7](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-order-within-one-triggering-event), [Recoverable Execution 0.10 §5.4](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) and [data-schema 1.7 §3.2](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md). Checked source identities, links, anchors, tables, scope and unchanged §8. Checked six permutations of P, Q, R and illustrative negative cases outside the engine. No other uncommitted changes in scope. No quota interruption reported. Implementation `not_started`, tests `not_executed`, CLF-016 `pending_validation`.

## Exact next action

IS-AUD-020 remains partially resolved. At M3, obtain owner arbitration on [IS-DEC-029 in the matrix](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-producer-order-evidence) and [proposal §7.2.21](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7221-proposed-producer-order-evidence). This proposed next step would verify the complete original admission group even after partial resolution. Derive only uniquely reproducible order components from retained immutable facts. Otherwise preserve the required pre-allocation evidence in the source commit. This proposal is pending and independent of the approved comparator.

Keep producer bindings, numerical limits, phase progress, intra-AoE visibility, IS-AUD-019, CP-INV-007 / R05, IS-AUD-002, IS-AUD-005, FC-AUD-010 and the outstanding coherence reviews open. InputSet and MOD-FB-005 remain unapproved as a whole. CombatResult still awaits audit.
