# SYS-002 / Mush · CLF-016 handoff · 21 December 2026 — IS-DEC-036 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `ea7bf6ad05dce4db5e017c92b2cde5e00ec2a842`
- **Canonical main:** GDD v1.3.0; unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision — IS-DEC-036

The owner approved the standard automatic character policy: one independent 1B `ACTION_ACTIVATION_CHECK` per distinct equipped skill occurrence admitted for evaluation at that decision point; each check yields zero or one request for its own occurrence. Readiness alone grants no admission. Explicitly grouped or exclusive mechanics and existing scheduled work retain their pinned behavior. SCHED-006 remains in force.

**Explicitly open:** slot priority, tie order, unresolved producer edge cases and physical field bindings. No new schema field, transaction boundary or Scheduler phase is authorized.

See [IS-DEC-036](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md), [matrix §8.9](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#89-equipped-skills-ready-together), [audit §4.21](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#421-is-dec-036--equipped-skills-ready-together) and [proposal §7.2.28](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7228-equipped-skills-ready-together).

## Status

- IS-DEC-001 through IS-DEC-036: approved within their explicit scopes.
- IS-AUD-019: open.
- IS-AUD-020: resolved for standard equipped-skill check cardinality; slot/tie priority and remaining producer/physical bindings remain open.
- CLF-016 overall: `pending_validation`.
- Implementation: `not_started`.
- Tests: `not_executed`.
- No runtime pair or Unity execution is claimed.

## Exact next action

Continue with the remaining IS-AUD-020 producer edge cases and physical bindings, without reopening the approved check cardinality or inventing a slot/tie priority. Keep unrelated paused work paused.

## Model protocol

Recommended for the next task: M2 GPT-6.3 Astra Moyen for cross-document analysis; M3 GPT-6.3 Astra Élevé for a new critical deterministic decision; M0 GPT-6.2 Sol Instantané for mechanical checks. M1 GPT-6.2 Sol Moyen was appropriate for recording this owner approval. These are recommendations, not claims about the active picker setting. Astra Très élevé and Maximum require prior explicit authorization.
