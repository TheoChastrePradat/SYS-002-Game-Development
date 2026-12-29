# IS-DEC-053 — Cactus Bébé confirmed-hit eligibility

**Status:** approved by explicit owner authorization; integrated 29 December 2026  
**Scope:** CACTUS_BABY only  
**Parent audit:** IS-AUD-020 · CLF-016  
**Dependencies:** [IS-DEC-052](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-052_CACTUS_BABY_BONUS_COUNTING_AND_RESOLUTION_APPROVED.md), [D.13.4 hit confirmation](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/621e3d6b1b5b7a8725ca053774c3d53db8a687bf/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L2731-L2745), [DMG-001–022](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/621e3d6b1b5b7a8725ca053774c3d53db8a687bf/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/chapitres/13_shared_combat_engine_contrats_transversaux.md#L101-L122)

## Approved dispositions

- **A — Shield absorption.** An otherwise eligible confirmed hit fully absorbed by a shield counts.
- **B — Ordinary damage immunity.** An otherwise eligible confirmed hit under ordinary damage immunity counts.
- **C — Zero effective HP damage.** An otherwise eligible confirmed hit counts even when it causes zero effective HP damage.
- **D — Excluded impacts.** An evaded impact, invalid target or impact blocked by absolute invulnerability does not count.
- **E — Protection policies.** No implicit bypass of protections. The bonus retains the applicable damage policies.

## Integration constraints

- Apply IS-DEC-052 unchanged: only normal attacks by the deployed instance, one credit per parent at the first qualifying hit, combo children excluded. Consume the three credits at the trigger; preserve the resolved outcome under the existing impact boundary.
- Hit eligibility is independent of positive HP loss; determine it at the verified hit boundary before damage resolution. No dependency on the bonus's own damage, no extra trigger when the bonus or later projectile resolves.
- The bonus is a dependent damage component of that same qualifying impact. The primary and dependent component retain their applicable immunity, shield, critical, dependency and ordering policies. Counting under ordinary immunity or shielding does not authorize bypass or guarantee damage. A lethal primary with zero effective dependent HP damage does not reopen a consumed trigger.
- No new independent Scheduler body, ordinary activation, ordinal, phase, timer, tick, RNG draw, recovery cut or physical field.
- Strict GENESIS does not pre-consume an occurrence. Recovery preserves original eligibility, parent/hit/impact evidence, progress, consumption and outcome; a retry never recounts or replays. Use the existing fallback if required evidence is absent.

## Limits

This decision determines only the stated eligibility cases for CACTUS_BABY. Bonus magnitude, damage type, scaling, critical policy, explicit mitigation profile, targeting, stacking, reapplication, deployment lifecycle and concrete versioned profile remain unresolved. No policy for other Cactus variants or Pieuvre de Pirate is inferred. IS-AUD-019 physical bindings remain open; IS-AUD-020 remains partially resolved. CLF-016 remains pending_validation; implementation not_started; engine tests not_executed.

**Owner authorization:** “Validation et autorisation” replying to the explicit request to approve A–E and authorize full documentary integration and publication on CLF-016. Subsequent “Vas y” confirms continuation.
