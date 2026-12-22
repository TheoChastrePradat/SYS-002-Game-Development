# CLF-016-IS-DEC-038 — Standard character basic attack scheduling

- **Decision ID:** CLF-016-IS-DEC-038
- **Date:** 22 December 2026
- **Status:** approved
- **Owner response:** « Je valide les dispositions A à F d’IS-DEC-038 et autorise leur intégration documentaire complète et leur publication sur la branche CLF-016. »
- **Scope:** IS-AUD-020, standard automatic normal character attacks only.
- **Reviewed checkpoint:** `36a0e2a83eda1c0f30f24906606ce89bd71ef282`

## Context

D.5.1–2 ratifies APS-based cadence, immediate first character attack when conditions are met, preservation of acquired progress during changes of speed, zero-APS suspension and fractional intervals. D.13.1.1 contains the generic `AttackScheduleState?`; the character-specific physical mapping is unresolved. IS-DEC-035 established producer evidence and IS-DEC-037 selected the direct link for standard Pal basic attacks. The owner now approves the character-specific logical contract below. The standard Pal full-interval opening rule remains unchanged.

## Approved provisions

1. **A — Direct scheduling link.** Each scheduled standard character basic attack deadline references directly one independent 1B `ACTION_ACTIVATION_CHECK`.
2. **B — Derived readiness.** Phase-1A availability verification remains derived work, with no additional independent operation or durable step.
3. **C — Original character binding.** The schedule belongs to the character's individual attack state, with verifiable original producer identity and active generation within its combat and scheduling channel under IS-DEC-017/035.
4. **D — Cadence.** Changes in APS preserve acquired progress. Preserve immediate first attack when existing combat conditions are met and suspension at zero APS under D.5.1–2.
5. **E — Refused engagement.** A refused commitment does not consume acquired availability. Re-evaluate at the next admissible decision point under SCHED-006/011/012 and existing eligibility constraints; never reopen a closed phase or repeat an ordinary commitment at the same actor/time.
6. **F — Recovery.** Preserve original scheduled operations, established outcomes and acquired progress, including information needed for fractional intervals, using IS-DEC-031/032/034/035. A proven superseded deadline cannot execute; preserve verified results on retry, and apply existing fallback when evidence is missing.

## Verification example

At 1,000 ms, one character has both a class skill and normal attack ready. The class skill commits first under the existing category precedence. The second ordinary commitment at that actor/time cannot succeed under SCHED-006. The normal attack retains acquired availability and is re-evaluated at the next admissible point. Interruption and restore preserve the same state and established outcomes. This is a documentary reasoning example, not a Unity test or a new approved acceptance test.

## Boundaries

No physical fields or storage, new cycle identifier mechanism, precise re-evaluation delay, new phase, transaction boundary, slot/tie priority, RNG, Pal opening rule, target or combo mechanic are approved. Existing explicit mechanics and earlier owner decisions remain unchanged. Other producer policies and physical field adapters remain open. IS-AUD-019 is open, IS-AUD-020 partially resolved, CLF-016 `pending_validation`. Implementation `not_started`; tests `not_executed`.

## Sources

- [D.5.1–2 cadence and time](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/36a0e2a83eda1c0f30f24906606ce89bd71ef282/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/05_cadence_vitesse_et_temps.md#L51-L139)
- [D.13.1.1 actor schedule](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/36a0e2a83eda1c0f30f24906606ce89bd71ef282/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L129-L139)
- [D.13.3 phase and ordinary commitment](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/36a0e2a83eda1c0f30f24906606ce89bd71ef282/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L1924-L1971)
- [IS-DEC-032](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md), [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md), [IS-DEC-037](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md)
- [Matrix §8.11](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#811-standard-character-basic-attack-scheduling)

Publication authorized only on the CLF-016 working branch. No canonical release, merge, rebase or pull request authorized.
