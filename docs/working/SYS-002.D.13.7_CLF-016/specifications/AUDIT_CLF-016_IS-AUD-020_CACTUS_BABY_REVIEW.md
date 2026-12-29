# CLF-016 · IS-AUD-020 · Cactus Bébé qualification

28 December 2026 · Reviewed parent `b5bc77cab2505f50482974e878b3e71679de3cb5` · Documentary review only

[IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md) settles the source, counting event, cardinality, dependent output and recovery. Sections 1–2 preserve the evidence before arbitration. Section 6 traces the approved rule at `13f14329cf0a774ad6c03193356564592645cef0`. [IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md) settles the stated confirmed-hit eligibility cases (29 December 2026). No complete profile or recorded occurrence was identified.

## 1. Evidence and limits

| Source | Established | Limit |
|---|---|---|
| [Owner prescription T040](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L421-L439) | The Cactus family, explicitly including Cactus Bébé, inflicts additional damage every three normal attacks. | The text does not identify whose attacks qualify or whether success is required. |
| [Taxonomy and catalogue](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L468-L503) | The taxonomy mentions extra attacks. The specific entry says additional damage. | The generic label cannot establish a second action. |
| [Registry example](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L626-L643) | `CACTUS_BABY`, `PERIODIC_NORMAL_ATTACK_DAMAGE`, `EVERY_N_NORMAL_ATTACKS`, threshold 3. | A variant example is not an ability ID. Damage type, value and stacking remain open. The word PERIODIC establishes no timer or EFFECT_TICK. |
| [D.9.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md#L859-L883) and [D.13.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5115-L5177) | Readiness, normal commitment, impacts and the first successful hit are distinct. A combo child creates no new normal attack. | The first-hit rule concerns combo evaluation. It does not select the Cactus counting event. No separate combo credit is evidenced. |
| [PalCombatProfile](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5503-L5551) and [IS-DEC-051](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-051_PAL_SKILL_PRODUCER_ADMISSION_SCHEDULING_RECOVERY_APPROVED.md) | Binding requires the original owner, Pal, definition, version, skill and trigger evidence. | No inference from a deployment bonus or a family name. [PAL-008](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L165-L172) blocks incomplete execution. |

## 2. A trace that distinguishes the choices

Historical comparison with four normal actions and no prior credit. Only the right column applies under IS-DEC-052. The third credit triggers consumption in that same impact.

| Ordered observation | Count at ordinary commitment | Count at first eligible successful hit per parent |
|---|---|---|
| A commits and hits | 1 | 1 |
| B commits and is fully evaded | 2 | 1 |
| C commits | Third event here | 1 |
| C lands its first eligible hit | Already crossed | 2 |
| C lands a second projectile and generates a combo child | No further normal action | 2 |
| D commits and lands its first eligible hit | First crossing remains C | Third credit on D, then 0 |

The output may differ even without evasion if impacts land out of commitment order. For A, B and C committed in sequence but hitting in order A, C, B, the third commitment belongs to C and the third qualifying hit belongs to B. The counter therefore needs the original qualifying event order and stable parent identity. An impact count, an HP loss count and a normal action count are not interchangeable. [PAL-ACT-T001–010](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5619-L5628) supply comparison cases only.

## 3. Scheduler consequences

- **Dependent damage component.** The approved bonus adds zero Scheduler bodies and zero ordinary commitments. Preserve [component identity and policies](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2632-L2659), target, pre-impact references and stable [component order](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L3295-L3308). A lethal primary leaves zero effective HP damage for the dependent component. No implicit critical roll or recursion under [DMG-017/018](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L115-L120).
- Separate causal work and independent ordinary activation are excluded for this bonus. The parent keeps its own commitment. Its normal impacts and any authorized combo retain their existing handling.

## 4. Recovery checks

These are logical distinctions at existing durable cuts. They create no new persistence boundary.

| Evidence at the cut | Required continuation |
|---|---|
| Two credits and an unresolved normal attack | Keep two credits. Resume at the original continuation. Commitment alone cannot trigger the bonus. |
| Third qualifying hit | Consume three credits at the trigger. Preserve consumption and dependent outcome together under the existing impact boundary. No separate recoverable bonus job. |
| Output resolved or cancelled | Reuse the recorded outcome. Never replay damage, count another projectile for an already credited parent or give a replacement trigger on retry. |
| Owner enters DEATH_PENDING | Preserve resolved facts and apply [CLF-012](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md#L337-L362), PAL-007 and LIFE-011 to the remaining work. No invented refund. |

At strict GENESIS no combat event is pre-consumed. Missing required proof retains the existing fallback. IS-AUD-019 physical bindings remain open.

## 5. Owner decision — IS-DEC-052 approved

The owner explicitly validated and authorized the proposed dispositions A–E on 28 December 2026. They are no longer recommendations. The approved scope is CACTUS_BABY only.

- **A — Instance-local source:** only normal attacks by the deployed Cactus Bébé advance its own counter.
- **B — Successful-hit boundary:** count once on the first eligible successful hit; a fully evaded attack does not count.
- **C — Parent-action cardinality:** multi-projectile normal attacks count at most once; combo children do not count.
- **D — Dependent output:** attach the bonus to the third qualifying attack's impact as a dependent damage component. No independent activation or Scheduler body.
- **E — Exactly-once consumption/recovery:** consume three credits at the trigger and preserve the resolved impact, parent, qualifying hit and progress on recovery.

The complete approved record is [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md).

**Still open:** bonus magnitude and damage formula/type; target selection; stacking/reapplication; concrete versioned profile and physical recovery adapters. No independent PAL_SKILL, EFFECT_TICK or timer is created by this decision. Other Cactus variants and Pieuvre de Pirate are excluded.

[Prior inventory](AUDIT_CLF-016_IS-AUD-020_PAL_SKILL_TRACEABILITY.md) · IS-AUD-020 partially resolved · CLF-016 pending_validation · implementation not_started · engine tests not_executed.

## 6. Technical trace

28 December 2026 · Documentary audit of the branch tree and all 24 files under GDD V1.3.0. No engine execution.

### Definition and occurrence

1. **Variant.** The [registry example](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L626-L643) and [original example](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/references/HISTORIQUE_SOURCE_ORIGINAL.md#L14648-L14665) describe the same threshold. The only literal CACTUS_BABY matches in that release are those two examples. Neither supplies a populated [ability definition](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md#L1153-L1186). Match the deployed instance and owner to [PalDefinitionId, ProfileVersion and BasicAttackProfileId](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5503-L5551), then prove the ability binding and any applicable PalSkillProfileIds entry. A variant label cannot fill ability_id. [PAL-008](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L165-L172) prevents executable use of an incomplete profile.
2. **Parent.** Follow the original [PAL_BASIC_ATTACK](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5134-L5155) and its ordered impacts. Verify combat, deployed source, owner and actual ActionId. RootActionId alone can include a combo child. The combo decision does not establish a Cactus credit.
3. **Hit.** The [event model](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L449-L463) and [suggested kinds](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L511-L517) make HIT_CONFIRMED a candidate observation. Prove eligibility and link the original EventId and order to the exact ImpactId through verified payload or lineage. ImpactId is absent from the illustrated event envelope. A timestamp, final HP delta or post-resolution notification alone cannot select the original component in time. No concrete adapter or recorded combat trace was located.
4. **Output.** At the qualifying third hit attach one [identified component](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2632-L2659) to that impact with its original lineage and applicable target evidence. Capture required pre-impact references before primary damage. Apply §3. No new operation ID, scheduling ordinal, timer, tick or second ordinary success for this bonus. Damage value, type, scaling, critical policy, mitigation configuration, targeting and stacking require their own evidence.

### Eligibility boundary

The [hit table](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2731-L2745) and [DMG contracts](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/13f14329cf0a774ad6c03193356564592645cef0/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L101-L122) separate hit confirmation from effective damage. The right column records the approved eligibility under IS-DEC-053, limited to CACTUS_BABY.

| Observation | Consequence for CACTUS_BABY |
|---|---|
| Evaded or invalidated impact | No confirmed hit. A later eligible hit of the same uncredited parent can still qualify. |
| Absolute invulnerability blocking the hostile impact | No new hostile trigger from that blocked impact. No exception inferred. |
| Confirmed hit fully absorbed, under ordinary damage immunity or otherwise causing zero HP loss | Confirmation survives. Counts if otherwise eligible under IS-DEC-053 A–C. This grants no immunity bypass. |
| Already eligible third hit with lethal primary | Preserve the trigger. The dependent component deals zero effective HP damage. No replacement target or retry follows from that zero. |

With two credits, suppose a parent's first confirmed projectile is fully absorbed and its second reaches HP. IS-DEC-053 selects the first otherwise eligible confirmed impact. The historical positive-HP alternative would select the second and could make the bonus depend on its own result; it is excluded by this decision.

### Recovery exercise

Synthetic observations in one combat, with distinct deployed instances X and Y. Every hit labelled eligible is an input assumption. Letters are local parent labels. Both counters start at zero for this illustration.

| Observation | X | Y | New bonus |
|---|---:|---:|---|
| X.A eligible | 1 | 0 | — |
| X.B eligible | 2 | 0 | — |
| Y.A eligible | 2 | 1 | — |
| X.C projectile 1 evaded | 2 | 1 | — |
| X.C projectile 2 eligible | 0 | 1 | X.C projectile 2 |
| X.C projectile 3 eligible | 0 | 1 | — |
| X.C combo child | 0 | 1 | — |
| X.D eligible | 1 | 1 | — |

A standalone consistency check retained the credited parents, progress and resolved bonus list for each prefix of length 0 through 8. Re-presenting the last observation when present and continuing the suffix matched uninterrupted processing in 9/9 cases. Forgetting parent C after consumption would let projectile 3 advance the next cycle. These prefixes exercise logical idempotence only. They authorize no extra durable cut or storage layout and prove no physical recovery guarantee.

**Disposition.** IS-AUD-020 remains partially resolved. IS-AUD-019 still needs a versioned binding and proof of original hit-to-impact correlation across recovery. Obtain the profile and a recorded occurrence before claiming execution. IS-DEC-053 closes the listed eligibility cases for this variant alone.

## 7. IS-DEC-053 owner approval — integrated 29 December 2026

[IS-DEC-053](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-053_CACTUS_BABY_HIT_ELIGIBILITY_APPROVED.md) A–E are approved. For CACTUS_BABY, an otherwise eligible confirmed hit counts even if fully absorbed by a shield, under ordinary damage immunity, or with zero effective HP damage. Evaded, invalidated and absolutely invulnerable blocked impacts do not count. No implicit protection bypass. Preserve IS-DEC-052 parent cardinality, same-impact dependent delivery, consumption and recovery. No further owner approval is required for these cases. No damage magnitude, profile, lifecycle or physical adapter is supplied by the decision.

### Documentary consistency check

Seven synthetic cases start at two credits: full shield absorption, ordinary immunity, zero HP loss, positive HP loss, evasion, invalid target and blocked absolute invulnerability. The first four count at the original confirmed hit; the remaining three wait for a later eligible projectile of that same uncredited parent. Restoring the illustrative state, re-presenting the original occurrence and processing a later eligible projectile leaves exactly one bonus at the correct impact in 7/7 cases. This checks only the approved logical predicate and idempotence; not engine execution, damage calibration or physical recovery.
