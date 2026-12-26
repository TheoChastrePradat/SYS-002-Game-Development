# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-043 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `43bbb985595f911ee89b77c4b95bd87fa90063fb`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision

The owner approved A–F and authorized integration and publication in direct response to the combined request. For actual new independent occurrences of the six reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve mandatory producer constraints, special mechanics, IS-DEC-041/042, original assignments and distinct event history. Verify complete original membership, producer occurrence, applicable scope, channel or slot and individual emission using the relevant evidence for each kind. A reference, a verified retry and a derived check add no new body. Do not split atomic work. Apply IS-DEC-042 to eligible occurrences. For residual same-kind ties require an explicit pinned relative emission order or a unique order reproducible from a pinned business rule and original facts. The rule must cover all competing producers. A local output position has meaning within its declared scope only. A unique choice needs no additional rank. Actor and root roles, identifier spelling, generation numbers, local counters, physical traversal, memory order, future outcomes, new allocations and random draws confer no implicit creation priority. Use a source position only when its ordering semantics are established by the applicable producer policy. Prove complete order before allocation. Missing, conflicting, cyclic or insufficient precedence prevents ambiguous allocation and requires specific resolution. Preserve applicable capacity checks, atomicity and recovery fallback. Verify original membership, order, assignments, outcomes and continuation without reallocation or sorting surviving work anew. Keep the existing seven-component execution key, causal admission and FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, phase, eligibility, timing, configuration priority list or global ratification. Concrete producer orders that cannot be derived remain open for separate arbitration.

See [IS-DEC-043](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md), [review](specifications/AUDIT_CLF-016_IS-AUD-020_WITHIN_KIND_CREATION_REVIEW.md), [matrix §8.16](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#816-within-kind-operation-creation-order), [audit §4.28](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#428-is-dec-043--within-kind-operation-creation-order), [proposal §7.2.35](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7235-within-kind-operation-creation-order), data schemas 1.22 and Recoverable Execution 0.24.

## Status

- IS-DEC-001 through IS-DEC-043 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Concrete unresolved producer orders, special cases and physical bindings remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by auditing simultaneous effect-owned and independently scheduled shield expirations, starting with original source occurrence and generation validity. Determine whether existing pinned producer contracts settle relative creation order for actual new `EFFECT_EXPIRATION` operations from one event and identify residual ties for owner arbitration. Preserve IS-DEC-017, IS-DEC-035/042/043, original assignments and causal rules. Do not introduce specific gameplay priority without owner approval. Other producer orders, PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for critical arbitration. M1 GPT-6.2 Sol Moyen for documentary integration. Recommendations do not claim the active picker setting.
