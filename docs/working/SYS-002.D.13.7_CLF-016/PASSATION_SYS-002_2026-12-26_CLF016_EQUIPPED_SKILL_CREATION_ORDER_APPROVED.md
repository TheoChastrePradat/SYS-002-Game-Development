# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-040 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `144c1f09586df7bc912b9f5442585827dba3236d`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision — IS-DEC-040

The owner approved A–G and authorized integration and publication in direct response to the combined request. For standard automatic `EQUIPPED_SKILL` checks of the same executing character admitted under IS-DEC-036 and created by the same scheduling event for the same deadline, use ascending original equipment-slot order as the explicit business rule for their relative creation order. Establish the original occurrences, membership and slot order under the pinned policy before assigning new `OperationId` and `OperationOrdinal` under IS-DEC-035. Preserve the established order of distinct scheduling events and all original ordinals. Keep the existing seven-component Scheduler order key and category precedence. The slot rule establishes relative creation order only within its scope and does not determine interleaving with unrelated allocations. Under SCHED-006 and IS-DEC-032, at most one ordinary commitment per executing actor and logical timestamp succeeds. Remaining requests follow existing revalidation and re-evaluation rules. Restore the original occurrence and slot evidence, original assignments and established outcomes and verified continuation without retrospective reordering. Preserve expressly grouped, exclusive and special mechanics and their pinned rules. Ambiguity outside the approved rule, including unresolved cross-producer interleaving, remains subject to specific arbitration under IS-DEC-035. No general slot-first execution priority, new ordering field, allocation sequence or eligibility is approved.

See [IS-DEC-040](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md), [matrix §8.13](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#813-standard-equipped-skill-creation-order), [audit §4.25](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#425-is-dec-040--standard-equipped-skill-creation-order), [proposal §7.2.32](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7232-standard-equipped-skill-creation-order), data schemas 1.19 and Recoverable Execution 0.21.

## Status

- IS-DEC-001 through IS-DEC-040 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Four standard producers covered and scoped equipped-slot creation order settled. Other tie cases, shared allocation interleaving, special producer rules and physical adapters remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by reviewing same-event creation order across actors and categories that share the same allocation sequence. Determine whether approved producer evidence establishes a unique order of new emissions and interleaving with other independently scheduled work. Distinguish creation order from execution comparison. Preserve IS-DEC-033 and IS-DEC-035/040, original assignments and existing special rules. Do not select any new tie policy without owner arbitration. PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for a new critical deterministic decision. M0 GPT-6.2 Sol Instantané for mechanical checks. M1 GPT-6.2 Sol Moyen recommended for documentary recording of this approval. Recommendations do not claim the active picker setting. Astra Très élevé and Maximum require prior explicit authorization.
