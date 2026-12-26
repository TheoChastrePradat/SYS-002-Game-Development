# CLF-016-IS-DEC-043 — Within-kind operation creation order

- **Decision ID:** CLF-016-IS-DEC-043
- **Date:** 26 December 2026
- **Status:** approved
- **Owner response:** « Je valide » in direct reply to the request to approve provisions A–F, their full documentary integration and publication on CLF-016.
- **Scope:** IS-AUD-020, residual same-kind creation-order evidence for the six reviewed independent operation kinds from one scheduling event.
- **Reviewed checkpoint:** `43bbb985595f911ee89b77c4b95bd87fa90063fb`

## Context

The [review](../specifications/AUDIT_CLF-016_IS-AUD-020_WITHIN_KIND_CREATION_REVIEW.md) establishes that original occurrence identity does not itself prove a creation priority. IS-DEC-042 establishes mixed operation creation order within its scope. The additional evidence rules below specify when a residual within-kind order is justified.

## Approved provisions

1. **A — Scope.** Cover actual new independent occurrences of the six kinds listed in the evidence table from one scheduling event, including preparation where applicable. Preserve all mandatory producer constraints, special mechanics, IS-DEC-041/042, original assignments and distinct event history.
2. **B — Source binding.** Verify complete original membership and distinguish the producer occurrence, applicable scope, channel or slot and individual emission using the relevant evidence in the table below. A reference, a verified retry and a derived check add no new body. Do not split atomic work.
3. **C — Selection.** Apply IS-DEC-042 to eligible occurrences. For a residual same-kind tie require an explicit pinned relative emission order or a unique order reproducible from a pinned business rule and original facts. The rule must cover all competing producers. A local output position has meaning within its declared scope only. A unique choice needs no additional rank.
4. **D — Forbidden assumptions.** Actor and root roles, identifier spelling, generation numbers, local counters, physical traversal, memory order, future outcomes, new allocations and random draws confer no implicit priority. A source position may be used only when its ordering semantics are established by the applicable producer policy.
5. **E — Failure and recovery.** Prove the complete order before allocation. Missing, conflicting, cyclic or insufficient precedence prevents ambiguous allocation and requires specific resolution. Preserve applicable capacity checks, atomicity and recovery fallback. Verify original membership, order, assignments, outcomes and continuation without reallocation or sorting surviving work anew.
6. **F — Boundaries.** Keep the seven-component execution key, causal admission and FIFO, SCHED-006 and transaction boundaries. No new counter, physical field, phase, eligibility, timing, configuration priority list or global ratification. Concrete producer orders that cannot be derived remain open for separate arbitration.

## Evidence by kind

Each row describes a potential tie after all mandatory predecessors and IS-DEC-042 time and phase comparisons. Original occurrences may be established logically before runtime identities exist.

| Kind | Existing evidence and limits | Residual question for the pinned producer |
|---|---|---|
| `EFFECT_EXPIRATION` | Recipient and applicable root. Effect-owned expiry uses its effect generation. An independently expiring shield uses its own instance and generation. One deadline must never produce duplicate expiry bodies. | Which of two distinct expirations on the same recipient is emitted first? A generation proves validity only within its scope. |
| `COOLDOWN_READY_CHECK` | Holder, exact ability or cooldown group, independent charge or channel and applicable generation. Count only separate scheduled work. | What orders two independent slots of one holder? Equipped activation slot precedence under IS-DEC-040 concerns a different operation. |
| `RESOURCE_REGEN_TICK` | Holder, resource slot, channel and due occurrence. A derived readiness check adds no operation. | What orders simultaneous emissions for distinct resource slots? No lexical slot priority is established. |
| `ACTION_IMPACT` | Executor, actual root, action and original impact occurrence. Independent projectiles have separate identities. Components and targets within an atomic AoE retain their internal contract. | What orders two equal-time projectiles from one action? Use declared emission order when mandatory. An impact ID alone supplies no priority. |
| `EFFECT_TICK` | Source, applicable root, effect occurrence, tick channel and generation. Committed tick ordinals advance on commitment within a channel. | What orders two independent channels? Their local counts do not provide a common creation rank. |
| `COMBAT_LIFECYCLE_CHECK` | Individual subject or explicitly global scope, original check and applicable policy. An autonomous system check has no root. | If the policy actually emits multiple checks, what orders them? Execution comparison of absent ranks gives no automatic creation priority to an individual or global check. |

## Verification cases

Suppose one event emits two independent projectiles P and Q from one action with equal scheduled time, phase priority, action priority, root sequence and actor sort key. Assume no other allocations and next independent ordinal 41. Two possible assignments are P=41, Q=42 or Q=41, P=42. Both advance the counter to 43. The execution key now selects different first impacts. If the first installs a debuff affecting subsequent impacts, this choice can change the outcome. This conditional example establishes why a missing rule matters. It grants no ability or new effect.

If a pinned profile requires Q before P, retain Q=41 and P=42 for either traversal. After Q completes, P keeps 42. A snapshot of P alone cannot establish the complete emission history. Original evidence must support verification. If the source contains only an unordered pair, no new assignment is justified under IS-DEC-042 F. An unverifiable recovery path follows existing fallback.

These are documentary reasoning cases only. No new acceptance scenario has been ratified and no Unity tests have been executed.

## Boundaries

IS-DEC-043 establishes the scoped evidence requirements for within-kind creation order. Concrete unresolved producer orders, other unresolved or special-case interleaving, special producer rules and physical bindings remain open. IS-AUD-019 remains open and IS-AUD-020 partially resolved. CLF-016 is `pending_validation`. Implementation `not_started`. Tests `not_executed`.

## Sources

[Scheduler contracts](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/5b67859b1cd69fc7e3e98792924a810f134944df/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L75-L92) · [AoE and execution key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/5b67859b1cd69fc7e3e98792924a810f134944df/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2092-L2142) · [Projectile identity](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/5b67859b1cd69fc7e3e98792924a810f134944df/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2324-L2331) · [Mutation timing](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/5b67859b1cd69fc7e3e98792924a810f134944df/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4533-L4548) · [GENESIS matrix](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#815-mixed-operation-creation-order)

[IS-DEC-012](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) · [IS-DEC-013](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) · [IS-DEC-014](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-016](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) · [IS-DEC-017](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) · [IS-DEC-019](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) · [IS-DEC-020](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) · [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) · [IS-DEC-028](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) · [IS-DEC-029](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) · [IS-DEC-031](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) · [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · [IS-DEC-041](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) · [IS-DEC-042](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md)
- [Matrix §8.16](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#816-within-kind-operation-creation-order)

Publication authorized only on CLF-016. No canonical release, merge, rebase or pull request authorized.
