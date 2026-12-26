# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-041 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `4565d8f37c5e18aa60edd0e0e52b597257c5ebfd`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision — IS-DEC-041

The owner approved A–H and authorized integration and publication in direct response to the combined request. For newly created standard automatic independent `ACTION_ACTIVATION_CHECK` operations admitted by the same scheduling event, determine relative creation order across categories and executing actors by ascending logical deadline, then IS-DEC-033 category precedence (`CLASS_SKILL`, `EQUIPPED_SKILL`, `BASIC_ATTACK`, `PAL_BASIC_ATTACK`), then stable candidate executor rank under IS-DEC-014 (the Pal itself, not its owner), then the applicable pinned producer-specific order. Apply IS-DEC-040 ascending original equipped slot for the same actor and deadline; residual ties such as multiple class grants require their own uniquely established rule. Establish complete admitted membership, original occurrences and unique relative order before any new `OperationId` or `OperationOrdinal` assignment under IS-DEC-035, preserving IS-DEC-024 atomic capacity checks. Preserve established order of distinct scheduling events and all original assignments. No fallback by memory order, container traversal, newly assigned identifiers or ordinals, future results or random draw. Restore original occurrences, order evidence, assignments and established outcomes without recreation or new allocation consumption. Only the four standard categories are covered; preserve special contracts and leave interleaving with other work using the shared allocation sequences and residual ambiguity subject to specific arbitration before ambiguous allocation. Keep the existing seven-component Scheduler execution key, IS-DEC-027/028 causal admission and FIFO, and SCHED-006 with IS-DEC-031/032/033 continuation. No new key, counter, phase, eligibility, timing or physical binding.

See [IS-DEC-041](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md), [matrix §8.14](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#814-standard-activation-creation-order), [audit §4.26](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#426-is-dec-041--standard-activation-creation-order), [proposal §7.2.33](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7233-standard-activation-creation-order), data schemas 1.20 and Recoverable Execution 0.22.

## Status

- IS-DEC-001 through IS-DEC-041 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Residual producer-specific ties, interleaving with other operation kinds, special producer rules and physical bindings remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by auditing same-event interleaving of new standard activation checks with other independently scheduled operation kinds sharing allocations (effect expiration, cooldown ready, resource regeneration, action impact, effect tick and lifecycle checks). Distinguish shared identity allocation for immediate causal admissions from ordinary scheduling comparison and preserve IS-DEC-027/028 FIFO. Preserve IS-DEC-035/040/041, original assignments and pinned special policies. Do not select any new interleaving rule without owner arbitration. PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for a new critical deterministic decision. M0 GPT-6.2 Sol Instantané for mechanical checks. M1 GPT-6.2 Sol Moyen recommended for documentary recording of this approval. Recommendations do not claim the active picker setting. Astra Très élevé and Maximum require prior explicit authorization.
