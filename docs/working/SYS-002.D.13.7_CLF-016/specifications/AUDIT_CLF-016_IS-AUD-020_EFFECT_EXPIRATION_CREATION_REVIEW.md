# CLF-016 · IS-AUD-020 · EFFECT_EXPIRATION creation review

26 December 2026 · Reviewed checkpoint `d6875e784d50446929d2e34ce3294efec4f41f9f` · IS-DEC-044 A–F pending owner arbitration

## Finding

For one scheduling event, IS-DEC-042 selects among occurrences whose mandatory predecessors are already placed. A tie can survive deadline and phase comparisons between two new phase-0 expirations. IS-DEC-043 requires evidence covering every competing producer. The reviewed contracts establish ownership, validity and execution roles. They supply no universal relative creation order for those ties. Specific pinned contracts may already settle them.

The seven-component execution key uses an assigned OperationOrdinal. For two phase-0 operations with the same first five components, reversing their original ordinal assignments reverses the selected first operation. No particular gameplay outcome follows without further effect rules. DMG-013 and D.13.4 §15.2 order eligible shields for absorption. Importing that order into scheduling would introduce an unapproved priority and would leave mixed effect and shield ties unresolved.

## Existing contracts

| Situation | Required interpretation |
|---|---|
| Effect-owned finite expiry | Bind the original effect occurrence and EffectGeneration. A linked shield referencing this same deadline adds no second operation. |
| Independently expiring shield | Bind the shield occurrence and its Generation under the pinned contract. Two distinct deadlines can share recipient and timestamp. Never deduplicate by time alone. |
| No finite expiry or verified retry | Do not infer new scheduled work from the presence of an instance or a second reference. Preserve actual existing work. |
| Refresh before expiry | The same effect can retain identity while its previous expiry becomes obsolete. Verify combat, generator kind, exact producer and channel before comparing generations. Independent tick scheduling retains its own policy. |
| Missing generation evidence | A matching generation allows remaining eligibility checks. Proven supersession prevents execution. Missing or conflicting evidence invalidates the verification path and cannot establish supersession. |
| Boundary and lifecycle | Effect validity is half-open. Phase 0 handles expiry before a new application at that boundary. A new application there creates a new instance. Preserve natural shield expiry, depletion and forced break as distinct outcomes. |
| Ordering roles | IS-DEC-014 binds the recipient and applicable originating root. An explicitly autonomous effect has no root. Preserve these roles and the existing execution comparator. |

## IS-DEC-044 proposed provisions

These are proposed Mush design choices. No approval or implementation is recorded here.

1. **A — Scope.** Cover actual new independent `EFFECT_EXPIRATION` occurrences from one scheduling event, including preparation where applicable. Preserve distinct event history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving a residual equal-deadline phase-0 tie.
2. **B — Membership.** Identify each logical expiry once by its original responsible occurrence, scheduling scope and deadline. Verify effect-owned versus independent shield ownership under IS-DEC-017. Establish the complete original group and bind the recipient before allocation. Do not duplicate shared deadlines or collapse distinct owners by timestamp.
3. **C — Across recipients.** Among remaining eligible tied expirations, use ascending stable recipient ActorSortKey. This is a proposed explicit creation rule. It never overrides mandatory precedence or alters the execution key.
4. **D — Within one recipient.** Use the logical order of the source emissions that establish the deadlines in that event, as defined by the pinned policy across all competing effects and independent shields for this recipient. For a replacement use the emission scheduling the replacement. If one emission produces multiple deadlines, require its declared relative output order where needed. A local position alone cannot compare unrelated producers. No blanket effect-first or shield-first priority.
5. **E — Insufficient evidence.** Require the complete order before any new OperationId or OperationOrdinal assignment. Missing required ranks, ambiguous, conflicting or cyclic evidence require specific resolution before allocation. Never infer priority from absorption order, application age, ID spelling, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity.
6. **F — Recovery and boundaries.** Preserve original assignments, order evidence, generations, outcomes and verified continuation. No reranking survivors, recreating work or consuming new allocations on verified retry. Preserve existing fallback, phase-0 execution, causal FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, duration, eligibility, absorption or lifecycle policy.

## Review cases

- One event creates three separate deadlines at 5 s. Recipient A has stable rank 1 and B rank 2. A's pinned emissions place independent shield S before effect E. B has one effect B1. With no other precedence or allocations and next ordinal 41, the proposed order gives S=41, E=42, B1=43. An isolated enumeration of all six input permutations produced that one sequence using recipient rank and declared position. This checks only the example.
- If S instead shares E's effect-owned deadline, only E and B1 need new assignments. If A's two independent producers each declare local position 1 without a common order, do not allocate the ambiguous group.
- If mandatory precedence requires B1 before S and S before E, retain B1, S, E even though A has the lower actor rank. Previously scheduled work from distinct events retains its assignments.
- An effect refreshed before 5 s may replace generation 1 due at 5 s with generation 2 due at 8 s. The proven stale entry cannot expire the refreshed effect. Another shield at generation 1 supplies no evidence about this effect. On recovery after S has completed in the original three-operation example, E retains 42 and B1 retains 43.

## Sources and status

[Scheduler](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L75-L92) · [Shield contracts](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L113-L115) · [Effect contracts](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L145-L152) · [Shield instances and absorption](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L3131-L3185) · [Effect validity](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4201-L4254) · [Refresh and boundary](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4310-L4367) · [Execution key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/d6875e784d50446929d2e34ce3294efec4f41f9f/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2122-L2142) · [GENESIS matrix](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#4-effects-tick-schedules-and-shields)

[IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) · [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) · [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) · [IS-DEC-020](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) · [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) · [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) · [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md)

IS-DEC-043 remains the latest approved InputSet decision. IS-AUD-019 open, IS-AUD-020 partially resolved, CLF-016 `pending_validation`. Implementation `not_started`. Engine tests `not_executed`. No new acceptance scenario ratified.
