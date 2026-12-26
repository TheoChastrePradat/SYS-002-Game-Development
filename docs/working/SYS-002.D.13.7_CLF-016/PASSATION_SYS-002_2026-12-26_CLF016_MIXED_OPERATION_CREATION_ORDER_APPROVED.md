# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-042 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `29d8de4e374983b5ca875f398082667d04fc77e2`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision

The owner approved A–G and authorized integration and publication in direct response to the combined request. For new independent operations of the seven reviewed kinds (`EFFECT_EXPIRATION`, `COOLDOWN_READY_CHECK`, `RESOURCE_REGEN_TICK`, `ACTION_ACTIVATION_CHECK`, `ACTION_IMPACT`, `EFFECT_TICK`, `COMBAT_LIFECYCLE_CHECK`) from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments and pinned special contracts. Establish complete membership and all required precedence constraints before allocation, including original producer order and the IS-DEC-041 activation subsequence; require a unique pinned order within each kind where needed. Among occurrences whose required predecessors are already placed, choose the earliest logical deadline, then earliest applicable phase and subphase, repeating on the remaining occurrences. For equal deadlines and phase contexts where existing constraints leave a choice, use `COOLDOWN_READY_CHECK` before `RESOURCE_REGEN_TICK` in 1A and `ACTION_IMPACT` before `EFFECT_TICK` in 3. These conventions affect creation only; other unresolved collisions require specific arbitration. When one event emits both independent and immediate causal work with no pre-existing mixed precedence, assign shared `OperationId` values to independent work in the established order, then immediate causal work in approved admission order within the original atomic boundary. Preserve any mandated mixed order and require its unique pinned completion if partial. Do not compare causal operations using the independent execution key. Only independent operations consume `OperationOrdinal`; immediate causal admissions consume their chain-local `CausalAdmissionOrdinal` under IS-DEC-027/028, as well as `OperationId`. The four-sequence numeric and capacity rules of IS-DEC-023/024 do not prescribe an `OperationId` encoding or range. Resolve retries and verify full order and applicable capacity before publication. Missing evidence, conflicts, cycles or unresolved ties prohibit ambiguous allocation. No fallback by memory order, traversal, newly assigned identifiers, future outcomes or RNG. Preserve existing failure contracts. Retain or reproduce from verified evidence the complete original membership, order, assignments, outcomes and continuation without renumbering, recreation or repeated consumption. Preserve the existing seven-component execution key, causal FIFO, SCHED-006 and transaction boundaries. No new counter, phase or physical field.

See [IS-DEC-042](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md), [review](specifications/AUDIT_CLF-016_IS-AUD-020_MIXED_OPERATION_CREATION_REVIEW.md), [matrix §8.15](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#815-mixed-operation-creation-order), [audit §4.27](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#427-is-dec-042--mixed-operation-creation-order), [proposal §7.2.34](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7234-mixed-operation-creation-order), data schemas 1.21 and Recoverable Execution 0.23.

## Status

- IS-DEC-001 through IS-DEC-042 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Residual within-kind producer ties, other unresolved or special-case interleaving, special producer rules and physical bindings remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by auditing within-kind producer order, starting with multiple same-event effect expirations, cooldown and resource-slot occurrences, and then impact, tick and lifecycle occurrences. Determine which unique ordering follows from pinned producer rules and original occurrence evidence; preserve IS-DEC-035/041/042, the distinct causal admission rules and prior assignments. Identify remaining specific ties for owner arbitration. Special policies, PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for critical arbitration. M1 GPT-6.2 Sol Moyen for documentary integration. Recommendations do not claim the active picker setting.
