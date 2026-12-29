# CLF-016 · IS-AUD-020 · Transversal closure review

28 December 2026 · Reviewed checkpoint `ec76e92374a8982b1ba08240e73c119daea7ffa1` · Documentary finding · No new owner decision

## Disposition

Keep **IS-AUD-020 partially resolved**. All seven independent kinds have scoped creation rules. The rules identify when to stop an ambiguous allocation. They do not prove that every supported producer supplies a unique original order or that a durable cut can recover all required evidence. IS-AUD-019 remains open for field adapters. IS-DEC-053 is now the latest approved decision.

The [audit §4.20](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md#L373-L378) requires independent verification of order and initial phase evidence. The review compares [matrix §§7–8](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L200-L1054), proposal §§7.2.33–41, [schemas](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md#L208-L249) and [recoverable execution](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md#L256-L274) with the decisions below. The two French drafts carry the same scoped creation rules. Their presence does not establish a physical representation.

## Coverage by independent operation kind

Read each row after establishing actual new membership, mandatory predecessors and the applicable deadline and phase context under [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) and [IS-DEC-043](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md). A derived check, duplicate reference or verified retry adds no allocation. Apply the [ordering roles](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L274-L292) in their declared scope.

| Kind | Approved creation rule | Evidence still needed for a concrete collision |
|---|---|---|
| EFFECT_EXPIRATION | [IS-DEC-044](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) ranks recipients. | For one recipient, order the emissions establishing effect and independent shield deadlines. A shared expiry counts once. A generation establishes validity only. |
| COOLDOWN_READY_CHECK | [IS-DEC-045](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) ranks holders. Original slot order applies to a wholly standard individual equipped cohort. | Prove original cohort membership. A shared timer or independent charge can require a common emission order even if only equipped timers survive. |
| RESOURCE_REGEN_TICK | [IS-DEC-046](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) ranks holders. | Resolve the original order across pools and channels of one holder. A later gain or capped balance cannot supply it. |
| ACTION_ACTIVATION_CHECK | [IS-DEC-041](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) orders standard checks by deadline, category, executor and applicable producer order. Class, equipped, character basic and Pal basic are covered. | Two distinct admitted class grants can tie. Special producers need explicit mappings. Pal basic uses the Pal executor. |
| ACTION_IMPACT | [IS-DEC-047](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-047_ACTION_IMPACT_CREATION_ORDER_APPROVED.md) compares action priority, actual root sequence and executor. | Repeated independent projectiles can tie on all three. Preserve original emission order and atomic target batches. |
| EFFECT_TICK | [IS-DEC-048](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-048_EFFECT_TICK_CREATION_ORDER_APPROVED.md) compares action priority, applicable root and source actor. | Multiple channels can share those ranks. Recover deadline-setting emissions, generations and phase anchors. The recipient cannot substitute for the source. |
| COMBAT_LIFECYCLE_CHECK | [IS-DEC-049](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-049_COMBAT_LIFECYCLE_CHECK_CREATION_ORDER_APPROVED.md) compares action priority, applicable root and subject with proven absence handling. | Multiple global checks may require a common emission order. Verify execution dependencies before allocation and preserve finalization history. |

## Three limits on closure

### 1. Standard class grants and special producers

[IS-DEC-039](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) permits two checks if two distinct effective grants are explicitly admitted. Take one executor, one scheduling event, one deadline and equal category and priority. Both roots are legitimately absent. Assigning ordinals 41 and 42 to grants X and Y in either order leaves the same next ordinal 43. The earlier check changes. A grant ID or traversal cannot choose between them. The case is conditional. No second grant is inferred for a current class. A pinned producer order would resolve it. [Matrix §8.12](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L864-L877).

[D.13.6 §7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5111-L5127) requires an explicit Pal skill definition with activation condition, applicable cost, cooldown and complete effects. It supplies no generic cadence. [IS-DEC-033](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-033_PHASE_1_CATEGORY_PRECEDENCE_APPROVED.md) preserves SCHED-005 and gives no additional PAL_SKILL rank. A profile reference alone cannot establish whether a skill competes in 1B, follows another trigger path or is unavailable. For each supported policy, identify its actual path, admissibility, cardinality, relative order, commitment treatment and recovery evidence. Keep manual and other special producers separate unless a verified mapping applies.

### 2. Creation, execution and causal admission

The [seven-component execution key](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2125-L2142) compares time, phase, action priority, root, actor, ordinal and ID. An earlier creation ordinal cannot override an earlier component. For two eligible lifecycle checks with equal earlier ranks, subject A ranked 2 precedes B ranked 3 in ascending execution order even if B was created first. A required B-before-A execution dependency needs a proven prerequisite or explicit resolution before allocation. Do not infer death order or a winner from IDs.

**Isolated enumeration.** Use one synthetic event, a common deadline and one independent occurrence per row above. E is expiry in phase 0, C and R are readiness and regeneration in 1A, A is standard activation in 1B, I and T are a non-class impact and tick in phase 3, L is a check assigned phase 5 in this fixture. [Phase reference](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1914-L1920). No gameplay emission or universal lifecycle phase is inferred.

For every permutation, remove an eligible occurrence in the earliest available phase/subphase, resolving equal-phase choices by IS-DEC-042. Recompute eligibility after each removal. Block if work remains without an eligible occurrence. The following are results of an isolated ordering exercise, independent of engine code.

| Mandatory creation constraints | Result | Traversals |
|---|---|---|
| None | E C R A I T L | 5,040 / 5,040 |
| R before C and T before I | E R C A T I L | 5,040 / 5,040 |
| C before R and R before C | Block before allocation | 5,040 / 5,040 |

**Shared identities.** Take independent C before R and immediate Q before S in one event. With no mixed precedence, IS-DEC-042 gives C R Q S for identity allocation. With the sole additional mandatory edge C before S, enumerating all 24 permutations leaves five legal extensions of those edges alone. They are CRQS, CQRS, CQSR, QCRS and QCSR. The partial mixed case needs a pinned completion. Choosing the first traversal would bypass IS-DEC-042 E. Demand is four shared identities, two independent ordinals and two chain-local admissions. If any required capacity is insufficient, publish no partial group. A verified retry consumes nothing further.

Under [IS-DEC-027](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md), [IS-DEC-028](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) and [IS-DEC-029](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md), verify trigger rank, producer occurrence and output position for competing siblings. Pending Q and S execute in admission FIFO before the next independent operation. A descendant admitted by Q joins behind S. The independent comparator cannot order that queue. Preserve atomic AoE work and causal closure.

### 3. Evidence at GENESIS and after commit

- [Queue closure](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L218-L228) requires unique bodies by combat and operation, independent classification from producers and exactly one correct reference per pending body. Reject a body missing from both queues, duplicate membership or an unverified generation. Matching snapshots can share the same wrong order.
- [Strict GENESIS](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L626-L639) starts at the combat origin in phase 0, NOT_STARTED, step count zero, no active chain and an explicitly empty causal queue. If only a 1B check is due, retain it with no phase-0 next pointer. A due selectable expiry instead requires the first verified phase-0 ID.
- [Phase continuation](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L647-L699) preserves the completed prefix, selections, no-selection outcomes, prior commitments and pending requests. Resume 1C without reopening 1B. A lost acknowledgement after a successful ordinary commitment cannot free the same actor's allowance at that instant. Never reconstruct the original cohort from survivors. Apply the existing recovery fallback when a cut cannot be verified.
- [IS-AUD-019 dependencies](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L79-L125) include character attack progress, action accounting, resource commit evidence and cooldown/resource adapters. [System-origin evidence](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ec76e92374a8982b1ba08240e73c119daea7ffa1/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#L166-L198) cannot be inferred from two absent origin IDs. A proven logical rule can stand while its storage binding remains open. Missing evidence for a particular schedule still prevents verified recovery.

## Initial continuation plan before IS-DEC-050–052

Start with the same-event class-grant tie under IS-DEC-039/041. Inventory supported grant sources and distinguish a unique existing order, an explicitly exclusive case and an actual unresolved tie. If a new rule is needed, submit it for owner arbitration. Then review special producer paths including PAL_SKILL, cross-producer emissions and partial mixed precedence. Trace each supported case to its durable source or a reproducible derivation, with IS-AUD-019 dependencies identified separately. Reassess closure against those results.

No new priority, grant, eligibility, counter, phase, field or acceptance scenario is approved here. CLF-016 remains `pending_validation`. Implementation `not_started`. Engine tests `not_executed`.

## Update after IS-DEC-051 approval — 28 December 2026

The owner approved IS-DEC-051 A–G. PAL_SKILL now has a scoped logical contract for producer identity, trigger evidence, operation routing/cardinality, simultaneity subject to SCHED-006, mixed-order evidence, lifecycle preservation and exact recovery. This closes the owner-arbitration gap for those general constraints only. It does **not** close concrete producer mapping, skill-specific priority, cross-producer residual emission, physical recovery adapters or IS-AUD-019. IS-AUD-020 therefore remains partially resolved and CLF-016 remains `pending_validation`. Implementation remains `not_started`; engine tests remain `not_executed`.

## Concrete PAL_SKILL traceability — 28 December 2026

The [candidate inventory](AUDIT_CLF-016_IS-AUD-020_PAL_SKILL_TRACEABILITY.md) found no complete pinned producer or demonstrated collision. Pieuvre de Pirate requires separate source-event clarification.

## Cactus Bébé qualification — 28 December 2026

The [technical trace](AUDIT_CLF-016_IS-AUD-020_CACTUS_BABY_REVIEW.md#6-technical-trace) shows why counting commitments and counting first eligible hits can select different parents. IS-DEC-052 selects the latter. No extra scheduling rank is needed.


## Cactus Bébé owner decision — IS-DEC-052 approved — 28 December 2026

The owner validated and authorized dispositions A–E. [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md) fixes the functional interpretation for CACTUS_BABY: instance-local normal-attack counting; one credit on the first eligible successful hit; no credit for a fully evaded attack; at most one credit per multi-projectile parent; no extra credit for combo children; bonus damage attached as a dependent component to the third qualifying impact; exactly-once consumption and recoverable outcome. No independent Scheduler body is introduced.

This owner decision closes the prior arbitration gap for these five functional points. It does not establish a concrete versioned ability profile or physical persistence adapter. Bonus magnitude/type/formula, target selection, stacking/reapplication and lifecycle across despawn/redeployment remain open. Other Cactus variants and Pieuvre de Pirate are out of scope. IS-AUD-020 remains partially resolved; IS-AUD-019 remains open. Implementation remains not_started; engine tests remain not_executed.

**Current continuation.** Apply IS-DEC-053 for confirmed hits with zero effective HP loss. Verify the pinned profile, event-to-impact binding and recovery adapter. Cross-producer emissions and residual mixed orders remain under review.

## CACTUS_BABY hit eligibility — approved IS-DEC-053

[IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md) closes the stated hit eligibility arbitration. For CACTUS_BABY, an otherwise eligible confirmed hit counts even if fully absorbed by a shield, under ordinary damage immunity, or with zero effective HP damage. Evaded, invalidated and absolutely invulnerable blocked impacts do not count. No implicit protection bypass. Preserve IS-DEC-052 parent cardinality, same-impact dependent delivery, consumption and recovery. No change to Scheduler ordering or quota. Obtain pinned profile and original occurrence, then continue concrete producer traceability, including the separate Pieuvre de Pirate source-event discrepancy. No other variant or physical adapter is approved.
