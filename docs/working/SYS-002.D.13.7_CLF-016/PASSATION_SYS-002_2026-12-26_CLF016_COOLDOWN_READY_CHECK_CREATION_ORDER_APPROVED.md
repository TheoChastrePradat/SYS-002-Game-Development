# SYS-002 / Mush · CLF-016 handoff · 26 December 2026 — IS-DEC-045 approved

## Continuity

- **Repository:** `TheoChastrePradat/SYS-002-Game-Development`
- **Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`
- **Checkpoint before this decision:** `22a4ddd643f88a64313c79a8eadd3289dfc155ac`
- **Canonical main:** GDD v1.3.0, `78bed437f2bdc93d15964b318388b3a8b1fa5916`. Unchanged. No merge, rebase or PR.
- **Scope:** CLF-016 working documents only. No implementation or Unity tests.

## Owner decision

The owner approved A–G and authorized integration and publication in direct response to the combined request. Cover actual new independent `COOLDOWN_READY_CHECK` operations from one scheduling event, including preparation where applicable. Preserve distinct event history, original assignments, special contracts and mandatory precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties. Establish the complete original group and bind each scheduled occurrence to the holder and exact timer scope under IS-DEC-014/016/017. Count shared references once per actual operation. Retain independently scheduled charges and channels. Derived checks, references and verified retries produce no new allocation. This decision does not require independent scheduling for every timer. Among remaining eligible tied checks use ascending stable holder `ActorSortKey`. This explicit creation rule preserves all mandatory precedence and the execution key. For a holder whose entire same-event, same-deadline 1A cooldown cohort consists of standard individual equipped timers mapped one-to-one to distinct original equipment slots, use ascending original slot among eligible tied checks. Verify the cohort before allocation. Do not reclassify a mixed cohort as standard when some members leave the queue. This is a separate approved 1A rule. For shared groups, class timers, independent charges or channels, mixed cohorts and other cases, require a unique pinned logical order of the emissions establishing the deadlines across all competing sources for that holder. For replacement use the replacement emission. Use declared relative output order when one emission schedules several checks. Local indices alone cannot compare unrelated sources. No priority by lowest member slot or activation category. Prove complete membership and order before any new `OperationId` or `OperationOrdinal` assignment. Missing ranks, ambiguous, conflicting or cyclic precedence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity. Preserve original evidence, assignments, generations, readiness outcomes and continuation without reranking survivors, replaying reductions or consuming new allocations on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and existing phase and transaction boundaries. No new cooldown duration, charge policy, reduction semantics, eligibility, counter or physical field.

See [IS-DEC-045](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md), [review](specifications/AUDIT_CLF-016_IS-AUD-020_COOLDOWN_READY_CHECK_CREATION_REVIEW.md), [matrix §8.18](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#818-cooldown-readiness-creation-order), [audit §4.30](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#430-is-dec-045--cooldown-readiness-creation-order), [proposal §7.2.37](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md#7237-cooldown-readiness-creation-order), data schemas 1.24 and Recoverable Execution 0.26.

## Status

- IS-DEC-001 through IS-DEC-045 approved within their explicit scopes.
- IS-AUD-019 open.
- IS-AUD-020 partially resolved. Concrete unresolved emissions and other producer orders, special cases and physical bindings remain open.
- CLF-016 `pending_validation`.
- Implementation `not_started`.
- Engine tests `not_executed`.

## Exact next action

Continue IS-AUD-020 by auditing same-event creation order for actual new independent `RESOURCE_REGEN_TICK` operations: simultaneous resource slots, regen suppression, derived readiness versus independent operations, generation scope and pinned producer order. Preserve existing cooldown-before-regeneration rule, original assignments and causal ordering. Determine residual ties for owner arbitration. Other producer orders, PAL_SKILL and physical adapters remain open.

## Model protocol

Recommended next M2 GPT-6.3 Astra Moyen for cross-document analysis and M3 GPT-6.3 Astra Élevé for critical arbitration. M1 GPT-6.2 Sol Moyen for documentary integration. Recommendations do not claim the active picker setting.
