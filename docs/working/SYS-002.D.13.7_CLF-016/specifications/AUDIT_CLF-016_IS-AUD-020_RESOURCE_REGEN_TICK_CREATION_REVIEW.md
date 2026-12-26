# CLF-016 · IS-AUD-020 · RESOURCE_REGEN_TICK creation review

26 December 2026 · Reviewed checkpoint `f6294b681193b9a2030d6d8879d76f0b130c7002` · IS-DEC-046 A–G approved on 26 December 2026

## Finding

IS-DEC-042 places cooldown checks before regeneration for residual cross-kind ties in 1A. Two regeneration ticks can still tie. IS-DEC-014 identifies the resource holder for execution. IS-DEC-043 requires evidence for creation priority. Neither slot identity nor a link to an equipped ability establishes that priority. IS-DEC-045 covers cooldowns only. The reviewed contracts supply no general priority between resource slots. A common balance can serve several abilities, so equipment position cannot reliably order regeneration.

## Existing contracts and evidence

| Situation | Required interpretation |
|---|---|
| Kind | [Operation examples](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L403-L411) classify Prophet energy regeneration as `RESOURCE_REGEN_TICK` and Martial Sage periodic healing as `EFFECT_TICK`. Do not infer the operation kind from the word regeneration alone. |
| Eligibility | [Phase 1A](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1928-L1938) follows phase 0 expiry. [SCHED-ORDER-003](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2424) permits regeneration at the exact end of suppression, subject to remaining conditions. |
| Suppression | [Sacred Hunter](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2019-L2050) blocks applicable regeneration for four seconds, preserves accumulated energy and independent cooldowns and gives no catch-up. [Prophet P3](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/f6294b681193b9a2030d6d8879d76f0b130c7002/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2352-L2355) applies to equipped active skills using energy. Suppression overrides both reference and legacy bonuses. These facts alone establish neither the number of pools nor whether suppressed ticks are scheduled. |
| Identity | IS-DEC-016/017 require resolving the operation and, for replaceable deadlines, comparing captured and active generations in the exact combat, producer and channel scope. A match permits further checks. Proven supersession prevents execution. Missing or conflicting evidence fails verification of that path. |
| Progress | IS-DEC-031 counts each separately completed tick once with its outcome. A derived readiness or lock check adds zero. A zero gain alone proves neither completion nor absence of work. |
| Recovery | [Matrix §3.3](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#33-resourcestatesnapshot-and-cooldownstatesnapshot) proposes logical evidence including balance, phase, fractional remainder, next eligibility and operation reference where applicable. Physical adapters remain open. |

## IS-DEC-046 provisions as originally proposed

Historical proposal retained below. A–G approved by the owner on 26 December 2026. See [IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md). No implementation authorized.

1. **A — Scope.** Cover actual new independent `RESOURCE_REGEN_TICK` occurrences from one scheduling event, including preparation where applicable. Preserve distinct history, prior assignments, special contracts and mandatory producer precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties.
2. **B — Membership.** Establish the complete original group. Bind each due occurrence to its holder, pool definition, exact slot where applicable, scheduling channel, producer, deadline and applicable generation. Count multiple references to one scheduled operation once. Keep independent emissions distinct even for one balance. Preserve atomic grouped work. Derived checks and verified retries consume no new allocation.
3. **C — Across holders.** Among remaining eligible tied ticks use ascending stable holder `ActorSortKey`. Reconsider eligibility after each logical selection. This explicit creation rule preserves mandatory predecessors and the execution key.
4. **D — Within one holder.** Require a unique relative order for remaining competitors from the pinned policy governing the emissions that established the deadlines. Use the replacement emission for a replacement. A declared output position applies within its own scope. Require common evidence across competing pools, slots and channels. A unique choice needs no extra rank. No implicit priority follows from equipment position, slot spelling or resource category.
5. **E — Suppression.** Preserve original scheduling evidence independently of later gain. Apply suppression at the applicable evaluation boundary under the pinned contract. Preserve phase 0 expiry, existing balances and no catch-up under Sacred Hunter. Do not infer cancellation, suspension, a replacement, a new generation or a completed step from zero gain alone.
6. **F — Allocation.** Prove complete membership and order before any new `OperationId` or `OperationOrdinal`. Missing required ranks, ambiguous, conflicting or cyclic evidence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future gain or RNG. Preserve capacity checks and atomicity.
7. **G — Recovery and boundaries.** Restore original evidence, assignments, applicable generations, committed outcomes, balances and exact continuation without reranking survivors, replaying credits or allocating again on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and transaction boundaries. No new cadence, pool topology, credit formula, suppression scheduling policy, counter or physical field.

## Review cases

- At one deadline, A ranks before B. A has two independent ticks A1 and A2 and B has B1. The pinned rule prefers A2 over A1 when both are eligible. With next ordinal 41 and no other work, A2 receives 41, A1 receives 42 and B1 receives 43. After A2 completes, restore A1 at 42 without crediting A2 again.
- With a mandatory B1-before-A2 edge, only A1 and B1 initially compete. The order becomes A1, B1, A2. Here the local preference is a tie-break only. An unconditional A2-before-A1 edge would also constrain eligibility.
- An isolated ordering exercise covered all six input permutations for each of the two cases. All produced the stated sequence. Removing the common A ranking in the first case or introducing a two-way A cycle blocked allocation for every permutation. These checks cover illustrative inputs only.
- Assume an effective suppression from 2 s to 6 s with no renewal and otherwise eligible ticks at 5 s and 6 s. The first yields no energy. The second can grant its ordinary gain without backfill. The example assumes both ticks were scheduled. It establishes no general cadence.

## Sources and status

[IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) · [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) · [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) · [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) · [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) · [Within-kind matrix](AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#816-within-kind-operation-creation-order)

IS-DEC-046 is the latest approved decision. IS-AUD-019 open, IS-AUD-020 partially resolved, CLF-016 `pending_validation`. Implementation `not_started`. Engine tests `not_executed`. No new acceptance scenario ratified.
