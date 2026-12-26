# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-044 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `cc84d87d107273b4421a46934448f86257682b68`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision

The owner approved A–F and authorized integration and publication in direct response to the combined request. For actual new independent `EFFECT_EXPIRATION` occurrences from one scheduling event, including preparation where applicable, preserve distinct event history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline phase-0 ties. Identify each logical expiry once by its original responsible occurrence, scheduling scope and deadline. Verify effect-owned versus independently expiring shield ownership under IS-DEC-017, establish complete original membership and bind the recipient before allocation. An effect-owned deadline uses `EffectGeneration`; an independent shield deadline uses its shield instance and `Generation`. Do not duplicate shared deadlines or collapse distinct owners by timestamp. Among remaining eligible tied expirations, use ascending stable recipient `ActorSortKey`. For one recipient, use the logical order of original source emissions establishing deadlines in that event under the pinned policy covering all competing effects and independent shields. For replacements use the emission scheduling the replacement. For multiple deadlines from one emission require its declared relative output order where needed. A local position alone cannot compare unrelated producers. No blanket effect-first or shield-first priority. Require complete order before any new `OperationId` or `OperationOrdinal` assignment. Missing required ranks or ambiguous, conflicting or cyclic evidence require specific resolution before allocation. Never infer creation priority from absorption order, application age, ID spelling, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Restore original assignments, order evidence, generations, outcomes and verified continuation without reranking survivors, recreation or new allocations on verified retry. Proven supersession prevents execution while missing generation evidence invalidates the verification path under IS-DEC-017. Preserve existing fallback, phase-0 execution, causal FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, duration, eligibility, absorption or lifecycle policy.

See [IS-DEC-044](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md), [review](specifications/AUDIT_CLF-016_IS-AUD-020_EFFECT_EXPIRATION_CREATION_REVIEW.md), [matrix §8.17](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#817-effect-expiration-creation-order), [audit §4.29](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#429-is-dec-044--effect-expiration-creation-order), [proposal §7.2.36](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7236-effect-expiration-creation-order), data schemas 1.23 and Recoverable Execution 0.25.

## Status

- IS-DEC-001 through IS-DEC-044 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Concrete unresolved emissions and other producer orders, special cases and physical bindings remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Engine tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by auditing same-event creation order for actual new independent `COOLDOWN_READY_CHECK` operations, especially simultaneous ability slots, shared cooldown groups and independently scheduled charges or channels. Distinguish derived readiness from independent checks and verify original scheduling authority and generation. Determine existing pinned order and residual ties for owner arbitration. Preserve IS-DEC-017/031/035/040/042/043/044, original assignments and causal rules. Other producer orders, PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for critical arbitration. M1 GPT-6.2 Sol Moyen for documentary integration. Recommendations do not claim the active picker setting.
