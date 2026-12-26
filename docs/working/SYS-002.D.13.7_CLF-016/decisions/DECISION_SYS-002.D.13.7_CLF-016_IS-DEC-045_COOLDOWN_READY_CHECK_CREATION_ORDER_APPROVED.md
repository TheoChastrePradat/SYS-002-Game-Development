# CLF-016 · IS-DEC-045 — Cooldown readiness creation order

- **Status:** approved by owner · 26 December 2026
- **Audit:** IS-AUD-020 (partially resolved)
- **Approval:** “Je valide” in direct response to the combined request to approve A–G and authorize documentary integration and publication on CLF-016.
- **Reviewed checkpoint:** `45f171c4774db1de0d8b59f4cecf1b51024d963d`
- **Review:** [provenance](../specifications/AUDIT_CLF-016_IS-AUD-020_COOLDOWN_READY_CHECK_CREATION_REVIEW.md)

## Approved provisions A–G

1. **A — Scope.** Cover actual new independent `COOLDOWN_READY_CHECK` operations from one scheduling event, including preparation where applicable. Preserve distinct event history, original assignments, special contracts and mandatory precedence. Apply IS-DEC-042/043 before resolving residual equal-deadline 1A ties.
2. **B — Membership.** Establish the complete original group and bind each scheduled occurrence to the holder and exact timer scope under IS-DEC-014/016/017. Count shared references once per actual operation. Retain independently scheduled charges and channels. Derived checks, references and verified retries produce no new allocation. This decision does not require independent scheduling for every timer.
3. **C — Across holders.** Among remaining eligible tied checks use ascending stable holder `ActorSortKey`. This explicit creation rule preserves all mandatory precedence and the execution key.
4. **D — Standard equipped timers.** For a holder whose entire same-event, same-deadline 1A cooldown cohort consists of standard individual equipped timers mapped one-to-one to distinct original equipment slots, use ascending original slot among eligible tied checks. Verify the cohort before allocation. Do not reclassify a mixed cohort as standard when some members leave the queue. This is a separate approved 1A rule.
5. **E — Other cohorts.** For shared groups, class timers, independent charges or channels, mixed cohorts and other cases, require a unique pinned logical order of the emissions establishing the deadlines across all competing sources for that holder. For replacement use the replacement emission. Use declared relative output order when one emission schedules several checks. Local indices alone cannot compare unrelated sources. No priority by lowest member slot or activation category.
6. **F — Safety.** Prove complete membership and order before any new OperationId or OperationOrdinal assignment. Missing ranks, ambiguous, conflicting or cyclic precedence require specific resolution before allocation. No fallback by identifier, generation magnitude, collection traversal, future outcomes or RNG. Preserve capacity checks and atomicity.
7. **G — Recovery and boundaries.** Preserve original evidence, assignments, generations, readiness outcomes and continuation without reranking survivors, replaying reductions or consuming new allocations on verified retry. Preserve fallback, causal FIFO, the seven-component key, SCHED-006/011/012 and existing phase and transaction boundaries. No new cooldown duration, charge policy, reduction semantics, eligibility, counter or physical field.

## Existing contracts and evidence

| Situation | Required interpretation |
|---|---|
| Commitment and rejection | Applicable cooldowns start at successful activation commitment. Rejection starts none. Preserve historical changes independently of later scheduling. |
| Separate 1A operation | Count one completed step for each separately completed check, with its own outcome. A derived readiness or lock check adds zero. A ready state alone does not establish an independent operation. |
| One shared timer | Multiple links to the same scheduled body create no additional operation. Do not infer one body per skill from membership alone. |
| Independent timers, charges or channels | Verify original holder, exact ability or shared group, applicable slot, charge or channel, occurrence and deadline. Independent scheduled occurrences remain distinct even at equal times. No charge model is introduced here. |
| Replacement | Compare captured generation in its exact combat, producer and channel scope. A proven superseded deadline cannot execute. Missing evidence invalidates the verification path. A match permits remaining eligibility checks. A 1B check shares a generation only when its scheduling contract says so. |
| Late readiness | A reduction to zero after phase 1 closes cannot reopen it or trigger immediate ordinary commitment. Respect SCHED-006/011/012 and remaining locks. No universal delay or retroactive 1A operation follows. |

## Illustrative review cases (not ratified acceptance scenarios)

- At one deadline, A has holder rank 1 and standard individual slots 3 and 1. B has rank 2 and slot 2. One event schedules all three checks. With next ordinal 41 and no other allocations or precedence, the illustrative result is A1=41, A3=42, B2=43. After completion of A1, A3 retains 42. A mandatory A3-before-A1 constraint changes initial creation to A3, A1, B2.
- An isolated ordering exercise covered all six input permutations in each of those two cases. Each produced one expected sequence. A mixed shared-group and individual pair lacking a common order and a cyclic pair both blocked allocation in the exercise. This covers the illustrative inputs only.
- If two equipped abilities reference one shared readiness operation G and a separate charge schedules H, there are two bodies. A pinned H-before-G emission order resolves the tie. Absent such evidence, neither the smallest member slot nor a charge number decides it.
- A reduction at 2 s moves a deadline from 6 s to 5.1 s in the documented Prophet example. The obsolete 6 s occurrence cannot grant availability again. A verified retry preserves the reduction and its outcome. An expired phase remains closed even when a reduction produces immediate readiness.

## Dependencies and sources

[Commit and scheduler contracts](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f171c4774db1de0d8b59f4cecf1b51024d963d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L54-L92) · [Prophet P5](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f171c4774db1de0d8b59f4cecf1b51024d963d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2360-L2382) · [Cooldown reduction](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f171c4774db1de0d8b59f4cecf1b51024d963d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1264-L1286) · [Phase 1](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f171c4774db1de0d8b59f4cecf1b51024d963d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1924-L1938) · [Closed phases](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/45f171c4774db1de0d8b59f4cecf1b51024d963d/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2161-L2201) · [GENESIS matrix](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#33-resourcestatesnapshot-and-cooldownstatesnapshot)

[IS-DEC-014](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) · [IS-DEC-016](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) · [IS-DEC-017](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) · [IS-DEC-019](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) · [IS-DEC-024](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) · [IS-DEC-031](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) · [IS-DEC-035](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) · [IS-DEC-040](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) · [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) · [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) · [IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md)

## Non-decisions and status

Concrete unresolved emissions, other producer orders, special cases and physical bindings remain open. No new gameplay, implementation, acceptance scenario or global CLF-016 ratification. IS-AUD-019 open; IS-AUD-020 partially resolved; CLF-016 `pending_validation`; implementation `not_started`; engine tests `not_executed`.
