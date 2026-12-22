# CLF-016-IS-DEC-039 — Standard class skill checks

- **Decision ID:** CLF-016-IS-DEC-039
- **Date:** 22 December 2026
- **Status:** approved
- **Owner response:** « Validation et autorisation » to provisions A–F and full documentary integration and publication on the CLF-016 working branch.
- **Scope:** IS-AUD-020, standard automatic class skill checks.
- **Reviewed checkpoint:** `2c1c8885d57b350dd4bbf17a2acbdbca134e30ff`

## Context

The four class-family contracts in D.12 distinguish class-granted active skills from equipped skills, applicable versions, awakening extensions and associated impacts or effects. The Warrior example explicitly replaces the former definition on class evolution. IS-DEC-035 established effective class grant binding and deterministic creation-order evidence. The owner now approves the standard check cardinality and the binding and recovery rules below.

## Approved provisions

1. **A — Independent checks.** Each distinct effective automatic class-skill grant admitted for evaluation at a decision point produces one independent 1B `ACTION_ACTIVATION_CHECK`.
2. **B — Selection cardinality.** Each standard check produces zero or one activation request for that grant. Readiness alone does not grant admission.
3. **C — Original binding.** The check references the executing actor, effective grant, applicable definition, versioned profile and original scheduling occurrence under the pinned configuration and IS-DEC-035.
4. **D — Evolution and effects.** Evolutions replacing an earlier definition, awakening extensions, multiple impacts and associated effects do not create an additional activation check merely by existing.
5. **E — Explicit special mechanics.** Preserve expressly grouped, exclusive and particular mechanics and their pinned rules. No additional order among class skills is introduced.
6. **F — Recovery.** Preserve original scheduled checks, established outcomes, selected requests and verified ordering, without renewed selection or duplication. Apply IS-DEC-031/032/034/035 to the original evidence and SCHED-006 to commitments.

## Verification cases

- Warrior promotion uses the effective definition for new scheduling. Earlier scheduled work and established evidence remain intact on restoration.
- An Archer awakening or a Mage area attack does not multiply the initial standard check purely by adding effects or targets.
- A Spirit Channeler class skill is distinct from the autonomous checks of deployed Pals.
- If two distinct independent class grants are explicitly configured and both admitted, there are two standard checks, with the existing creation-order requirements and SCHED-006. This does not authorize an extra class grant.
- After selection or commitment, restore the original request or established outcome and continuation without repeat selection or consumption.

These are documentary reasoning cases, not executed tests or new approved acceptance scenarios.

## Boundaries

No additional class skill entitlement, slot or tie priority, physical field layout, scheduling delay, new phase, transaction boundary, RNG, target, impact or awakening mechanic is approved. IS-DEC-033/034/035 and the earlier producer decisions retain their scopes. Other producer policies, particular group mechanics, and physical bindings remain open. IS-AUD-019 is open, IS-AUD-020 partially resolved, CLF-016 `pending_validation`. Implementation `not_started`; tests `not_executed`.

## Sources

- [Warrior class evolution](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/2c1c8885d57b350dd4bbf17a2acbdbca134e30ff/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L687-L742)
- [Archer class skill and awakening](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/2c1c8885d57b350dd4bbf17a2acbdbca134e30ff/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2012-L2023)
- [Mage skill and profiles](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/2c1c8885d57b350dd4bbf17a2acbdbca134e30ff/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2498-L2514)
- [Spirit Channeler class skill and awakenings](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/2c1c8885d57b350dd4bbf17a2acbdbca134e30ff/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/12_classes_specialisations_competences_et_eveils.md#L2891-L2917)
- [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md)
- [Matrix §8.12](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#812-standard-class-skill-checks)

Publication authorized only on the CLF-016 working branch. No canonical release, merge, rebase or pull request authorized.
