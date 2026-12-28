# IS-DEC-052 — Cactus Bébé normal-attack bonus counting and resolution

**Status:** approved by explicit owner authorization 28 December 2026  
**Scope:** CACTUS_BABY only  
**Parent audit:** IS-AUD-020 · CLF-016  
**Source baseline:** GDD v1.3.0, owner prescription T040

## Decision

The owner approves the following functional rules for Cactus Bébé:

1. **Counter ownership.** Only normal attacks performed by the deployed Cactus Bébé instance advance its own counter. The counter is instance-local; attacks by the player, another Pal or another Cactus do not contribute.
2. **Counting boundary.** A normal attack contributes exactly once, on its first eligible successful hit. A fully evaded attack contributes nothing. The counter advances on the qualifying hit, not merely on commitment.
3. **Multi-hit and combo exclusion.** A normal attack with multiple projectiles or hit events contributes at most one count, on the first eligible successful hit. Combo child actions do not contribute an additional count.
4. **Bonus delivery.** On the third qualifying normal attack, the additional damage is applied as a dependent damage component of that attack's qualifying impact. It does not create a separate ordinary activation, independent action commitment or Scheduler body.
5. **Consumption and recovery.** The three qualifying credits are consumed exactly once when the third-attack bonus is durably resolved for that impact. Recovery must preserve the counter progress, the parent attack identity, the qualifying hit, the consumption and the bonus outcome. A retry must neither replay the bonus nor count another projectile or combo child as a new normal attack.

## Explicit non-decisions

This decision does **not** set or infer:

- the numerical bonus, damage type, formula, critical behaviour or mitigation order beyond the existing shared damage contracts;
- the definition of eligibility for a successful hit, including immunity, shields, invulnerability, invalid targets or zero effective HP damage;
- target selection or retargeting;
- stacking, refresh, reapplication or behaviour across despawn, redeployment, replacement or multiple Cactus instances beyond the instance-local counter rule;
- any independent PAL_SKILL, EFFECT_TICK, timer or periodic Scheduler operation;
- concrete versioned ability/profile IDs, producer adapters, persistence field names or engine implementation details.

The T040 family prescription remains the evidence for the three-normal-attack cadence. This decision resolves the owner-selected functional interpretation for CACTUS_BABY; it does not claim that a complete versioned runtime profile or physical recovery adapter has already been found.

## Integration and verification

- Apply only to CACTUS_BABY; do not generalize automatically to other Cactus variants or Pieuvre de Pirate.
- Preserve the existing dependent damage component identity, target, impact ordering, lethal-primary handling, damage contracts and recovery rules.
- Do not add a Scheduler activation or operation for the bonus.
- Update the concrete PAL_SKILL traceability and IS-AUD-020 audit as documentary integration. Keep IS-AUD-019 open for physical adapters.
- Engine implementation and tests remain separate work and are not authorized or represented as completed by this decision.

**Owner authorization:** “Validation et autorisation” in response to the explicit A–E validation request on 28 December 2026.
