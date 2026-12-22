# SYS-002 / Mush · CLF-016 handoff · 22 December 2026 — IS-DEC-038 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `36a0e2a83eda1c0f30f24906606ce89bd71ef282`
- **Canonical main:** GDD v1.3.0; `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision — IS-DEC-038

The owner approved A–F and authorized full documentary integration and publication. For standard automatic character `BASIC_ATTACK`, each scheduled attack deadline directly references one independent 1B `ACTION_ACTIVATION_CHECK`. Phase-1A availability verification is derived work and adds no independent operation or durable step. The schedule belongs to the executing character's individual attack state, with verifiable original producer identity and active deadline generation in the combat and scheduling channel (IS-DEC-017/035). Preserve accrued progress on APS changes, immediate first attack when the existing combat conditions are met, and suspension at zero APS (D.5.1–2). Under SCHED-006 and SCHED-011/012, a refused engagement does not consume acquired availability; re-evaluation follows the next admissible logical decision point with current eligibility checked, without reopening a closed phase or repeating an ordinary commitment at the same timestamp. Restore the original programmed operations, established outcomes and progress, including the information required for the fractional-interval accumulator, under IS-DEC-031/032/034/035. A proven superseded deadline cannot execute; missing evidence follows existing fallback. The physical shape of the character schedule, the cycle identifier mechanism, exact re-evaluation delay and storage are open. IS-DEC-037 remains scoped to standard Pal attacks and its opening policy is unchanged.

See [IS-DEC-038](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md), [matrix §8.11](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#811-standard-character-basic-attack-scheduling), [audit §4.23](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#423-is-dec-038--standard-character-basic-attack-scheduling), [proposal §7.2.30](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7230-standard-character-basic-attack-scheduling), data schemas 1.17 and Recoverable Execution 0.19.

## Status

- IS-DEC-001 through IS-DEC-038: approved within their explicit scopes.
- IS-AUD-019: open.
- IS-AUD-020: partially resolved; remaining producer cases, same-category slot/tie priority and physical field adapters open.
- CLF-016 overall: `pending_validation`.
- Implementation: `not_started`.
- Tests: `not_executed`.

## Exact next action

Continue IS-AUD-020 by reviewing standard automatic class-skill producer binding and check cardinality, including whether the effective class grant uniquely establishes an emission and how genuinely grouped/exclusive mechanics affect it. Do not alter the approved standard character and Pal basic attack scheduling, equipped-check cardinality, or category priority. Keep slot/tie order, PAL_SKILL and physical adapters open pending their own reviews.

## Model protocol

Recommended next: M2 GPT-6.3 Astra Moyen for cross-document analysis; M3 GPT-6.3 Astra Élevé for a new critical deterministic decision; M0 GPT-6.2 Sol Instantané for mechanical checks. M1 GPT-6.2 Sol Moyen recommended for documentary recording of this approval. Recommendations do not claim the active picker setting. Astra Très élevé and Maximum require prior explicit authorization.
