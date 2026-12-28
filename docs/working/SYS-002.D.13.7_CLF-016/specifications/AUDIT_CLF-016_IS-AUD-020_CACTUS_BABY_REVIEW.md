# CLF-016 · IS-AUD-020 · Cactus Bébé qualification

28 December 2026 · Reviewed parent `b5bc77cab2505f50482974e878b3e71679de3cb5` · Documentary review only

**The family rule is established. The exact counting event and output route remain open.** No populated, versioned ability binding or original combat occurrence was found in the V1.3.0 sources or CLF-016 working records. This review does not classify Cactus Bébé as an independent PAL_SKILL operation.

## 1. Evidence and limits

| Source | Established | Limit |
|---|---|---|
| [Owner prescription T040](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L421-L439) | The Cactus family, explicitly including Cactus Bébé, inflicts additional damage every three normal attacks. | The text does not identify whose attacks qualify or whether success is required. |
| [Taxonomy and catalogue](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L468-L503) | The taxonomy mentions extra attacks. The specific entry says additional damage. | The generic label cannot establish a second action. |
| [Registry example](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/10_acolytes_progression_invocations_et_persistance.md#L626-L643) | `CACTUS_BABY`, `PERIODIC_NORMAL_ATTACK_DAMAGE`, `EVERY_N_NORMAL_ATTACKS`, threshold 3. | A variant example is not an ability ID. Damage type, value and stacking remain open. The word PERIODIC establishes no timer or EFFECT_TICK. |
| [D.9.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/09_acolytes_modele_et_combat.md#L859-L883) and [D.13.6](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5115-L5177) | Readiness, normal commitment, impacts and the first successful hit are distinct. A combo child creates no new normal attack. | The first-hit rule concerns combo evaluation. It does not select the Cactus counting event. No separate combo credit is evidenced. |
| [PalCombatProfile](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5503-L5551) and [IS-DEC-051](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-051_PAL_SKILL_PRODUCER_ADMISSION_SCHEDULING_RECOVERY_APPROVED.md) | Binding requires the original owner, Pal, definition, version, skill and trigger evidence. | No inference from a deployment bonus or a family name. [PAL-008](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L165-L172) blocks incomplete execution. |

## 2. A trace that distinguishes the choices

Illustration only. Assume one eligible source, no earlier credit and three different normal actions. The table counts distinct parent actions. It compares two hypotheses without assuming a post-trigger reset.

| Ordered observation | Count at ordinary commitment | Count at first eligible successful hit per parent |
|---|---|---|
| A commits and hits | 1 | 1 |
| B commits and is fully evaded | 2 | 1 |
| C commits | Third event here | 1 |
| C lands its first eligible hit | Already crossed | 2 |
| C lands a second projectile and generates a combo child | No further normal action | 2 |
| D commits and lands its first eligible hit | First crossing remains C | Third event here |

The output may differ even without evasion if impacts land out of commitment order. For A, B and C committed in sequence but hitting in order A, C, B, the third commitment belongs to C and the third qualifying hit belongs to B. The counter therefore needs the original qualifying event order and stable parent identity. An impact count, an HP loss count and a normal action count are not interchangeable. [PAL-ACT-T001–010](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L5619-L5628) supply comparison cases only.

## 3. Scheduler consequences

- **Dependent damage component.** If the profile attaches the bonus to an existing impact, it adds zero Scheduler bodies and zero ordinary commitments. Preserve [component identity and policies](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2632-L2659), target, pre-impact references and stable [component order](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L3295-L3308). A lethal primary leaves zero effective HP damage for the dependent component. No implicit critical roll or recursion under [DMG-017/018](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L115-L120).
- **Separate causal work.** Prove the authorized parent, admission point, body count, target, snapshot and order relative to any combo or reaction. Apply IS-DEC-027–029 to admitted immediate work and IS-DEC-047 to actual independent impacts. A bonus label establishes no child exemption.
- **Independent ordinary activation.** Check [IS-DEC-032](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) using the actual executor and commitment timestamp. A basic attack committed by the same executor at that instant consumes the allowance. An impact arriving later does not itself prove that the later allowance is occupied. No new rank, automatic deferral or inferred priority. Prove membership and order under [IS-DEC-042](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) before allocation.

## 4. Recovery checks

These are logical distinctions at existing durable cuts. They create no new persistence boundary.

| Evidence at the cut | Required continuation |
|---|---|
| Two eligible parents credited, next attack committed but its impact pending | Preserve the selected event boundary. A commitment-based crossing must survive. Under a hit-based rule, keep the hit unresolved. |
| Crossing recorded, output pending | Match the original source, counter scope, consumed parent, selected impact or assigned bodies and reset or carry evidence. Resume only the outstanding work. |
| Output resolved or cancelled | Reuse the recorded outcome. Never replay damage, count another projectile for an already credited parent or give a replacement trigger on retry. |
| Owner enters DEATH_PENDING | Preserve resolved facts and apply [CLF-012](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/b5bc77cab2505f50482974e878b3e71679de3cb5/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md#L337-L362), PAL-007 and LIFE-011 to the remaining work. No invented refund. |

At strict GENESIS no combat event is pre-consumed. Missing required proof retains the existing fallback. IS-AUD-019 physical bindings remain open.

## 5. Owner decision — IS-DEC-052 approved

The owner explicitly validated and authorized the proposed dispositions A–E on 28 December 2026. They are no longer recommendations. The approved scope is CACTUS_BABY only.

- **A — Instance-local source:** only normal attacks by the deployed Cactus Bébé advance its own counter.
- **B — Successful-hit boundary:** count once on the first eligible successful hit; a fully evaded attack does not count.
- **C — Parent-action cardinality:** multi-projectile normal attacks count at most once; combo children do not count.
- **D — Dependent output:** attach the bonus to the third qualifying attack's impact as a dependent damage component. No independent activation or Scheduler body.
- **E — Exactly-once consumption/recovery:** consume the three credits once on durable resolution and preserve the parent, qualifying hit, counter and output outcome across recovery; no replay or duplicate credit.

The complete approved record is [IS-DEC-052](../decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md).

**Still open:** bonus magnitude and damage formula/type; eligibility details (including immunity, shields and zero effective HP damage); target selection; stacking/reapplication; concrete versioned profile and physical recovery adapters. No independent PAL_SKILL, EFFECT_TICK or timer is created by this decision. Other Cactus variants and Pieuvre de Pirate are excluded.

[Prior inventory](AUDIT_CLF-016_IS-AUD-020_PAL_SKILL_TRACEABILITY.md) · IS-AUD-020 partially resolved · CLF-016 pending_validation · implementation not_started · engine tests not_executed.
