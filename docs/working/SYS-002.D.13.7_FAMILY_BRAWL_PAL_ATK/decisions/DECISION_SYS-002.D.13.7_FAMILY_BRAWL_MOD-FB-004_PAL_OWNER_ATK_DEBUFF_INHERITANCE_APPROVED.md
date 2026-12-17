# Decision record — MOD-FB-004
## Family Brawl ATK debuff inheritance through the Pal owner-ATK reference

**Decision ID:** MOD-FB-004  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl / Pal damage interaction  
**Owner approval:** 17 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Approved decision

The Family Brawl consecutive-win ATK debuff shall affect Pal-originated damage indirectly through the effective ATK of the Pal's owner, as consumed by the Pal damage calculation.

The modifier is eligible in the owner's `PAL_OWNER_ATTACK_REFERENCE` stat-resolution context. This is a context-specific owner-stat dependency; it does **not** make the Pal the subject of the owner's modifier and does **not** make the Family Brawl ATK group a direct Pal-source modifier.

The rule is normative for SYS-002 V1. It is an owner-approved design decision informed by the historical source-game research; it is not a claim that the current Global/European Legend of Mushroom client has been verified to behave identically.

## 2. Normative functional rules

1. Player-originated offensive actions continue to resolve the participating player's ATK with the Family Brawl ATK debuff eligible, under `PLAYER_OFFENSE`.
2. For Pal damage calculations, the owner's ATK dependency is resolved through `PAL_OWNER_ATTACK_REFERENCE` with the owner's ordinary eligible ATK contributions **and** the active `FAMILY_BRAWL_ATTACK_DEBUFF` contribution.
3. The Pal remains the actual action source: `ActionSourceActorId` identifies the Pal, while `ActionOwnerActorId` identifies the participating player. These identities must not be collapsed.
4. The Family Brawl ATK debuff is not applied directly to the Pal actor, the Pal's own offensive statistics, or the Pal's source-actor identity.
5. The same Family Brawl ATK debuff must not be applied a second time to the Pal attack-final coefficient, the Pal-specific damage multiplier, or a separate Pal-damage-reduction layer.
6. The Family Brawl DEF debuff remains governed by the existing target-based `TARGET_DEFENSE_AT_IMPACT` rule. This decision does not apply the owner's DEF debuff to their Pals.
7. The existing FB-DEC-05 tier values, tier replacement semantics and daily reset remain unchanged.

## 3. Amendment and precedence

This decision narrowly amends the following provisions of the previously approved decisions:

- **MOD-FB-002 §1.1 and §1.3:** the owner-ATK reference consumed by Pal damage no longer excludes `FAMILY_BRAWL_ATTACK_DEBUFF`. The exclusion of the modifier as a direct Pal-source/action modifier remains in force.
- **MOD-FB-003 §3.2:** `FAMILY_BRAWL_ATTACK_DEBUFF` is eligible in `PAL_OWNER_ATTACK_REFERENCE`.
- **MOD-FB-003 §4, invariant 3:** ownership alone does not transfer a modifier onto the Pal as an actor; however, the owner's ATK dependency consumed by Pal damage includes the Family Brawl ATK contribution as explicitly required by this decision.
- **MOD-FB-003 §5:** the Pal owner-ATK reference includes the Family Brawl ATK group. All other contextual cache-isolation and immutable-snapshot requirements remain in force.

Where one of those specific clauses conflicts with MOD-FB-004, MOD-FB-004 takes precedence. All other provisions of MOD-FB-002 and MOD-FB-003 remain approved and unchanged.

This is a narrow eligibility amendment. It does not introduce a new modifier group, statistic, action kind, resolution purpose, actor kind, payload type or persistence contract.

## 4. Anti-duplication invariant

For any one Pal damage calculation, the Family Brawl ATK debuff may contribute through the owner's `PAL_OWNER_ATTACK_REFERENCE` exactly once.

It must not also be applied as:
- a direct Pal-source ATK modifier;
- a reduction to the Pal attack-final coefficient;
- a reduction to the Pal-specific damage multiplier; or
- a separate debuff-caused Pal-damage penalty.

No independent evidence or owner decision currently authorizes any of those additional applications.

## 5. Snapshot and cache boundary — explicitly unresolved

This decision approves **which ATK contribution is eligible**, not when or how its value is captured.

The following remain subject to a separate technical specification and owner approval where they change an existing contract:

- whether the owner-ATK reference is resolved at Pal action engagement, at another snapshot boundary, or through a separately versioned dependency;
- how the resolved reference is represented in, or linked to, the immutable Pal `OffensiveSnapshot`;
- how cache identity and invalidation distinguish `PAL_OWNER_ATTACK_REFERENCE` from `PLAYER_OFFENSE`;
- how delayed impacts preserve the correct owner-ATK value without mutating an existing snapshot.

The existing D.13.5 immutable-snapshot rules, D.13.6 Pal source/owner distinction and MOD-FB-003 contextual cache-isolation requirements remain applicable. This decision does not approve a new snapshot field or alter the existing Pal snapshot schema.

## 6. Unchanged decisions and boundaries

- **FB-DEC-04 / FB-DEC-05:** the consecutive-win mechanism, SYS-002 V1 values (15/25/50/80%), tier replacement and daily reset remain unchanged.
- **MOD-FB-001:** independent multiplicative modifier groups remain unchanged.
- **MOD-FB-002:** player-source ATK eligibility, Pal direct-source exclusion, target-based DEF eligibility and all non-conflicting snapshot rules remain unchanged.
- **MOD-FB-003:** the `StatResolutionContext` structure, its three approved purposes, contextual eligibility model and cache-isolation requirements remain unchanged except for the owner-ATK eligibility amendment above.
- The Pal attack-final coefficient and Pal-specific damage multiplier remain distinct formula factors and do not receive this debuff under this decision.
- No Global/European source-game parity is asserted.
- The canonical GDD v1.3.0 remains unchanged until the relevant technical contracts are fully specified, reviewed and approved for canonical integration.

## 7. Traceability

- FB-PAL-ATK-AUD-001 — owner-ATK inheritance and Pal snapshot interaction audit.
- FB-PAL-ATK-TEST-001 — documentary observation and regional provenance protocol.
- EVID-FB-001 — Asian official-source fallback policy when specific Global first-party evidence is unavailable.
- FB-DEC-04 / FB-DEC-05 — consecutive-win ATK/DEF debuff mechanism, calibration and daily reset.
- MOD-FB-001 — independent multiplicative modifier groups.
- MOD-FB-002 — actor scope, Pal direct-source exclusion and snapshot boundary.
- MOD-FB-003 — contextual stat resolution and cache isolation.
- SYS-002.D.7 — owner-ATK dependency consumed by Pal damage calculations.
- SYS-002.D.13.5 / D.13.6 — immutable offensive snapshots and Pal source/owner identity.

## 8. Status

- Functional owner-ATK inheritance rule: `approved`.
- Direct Pal-source application: `excluded`.
- Duplicate application through Pal coefficients or a separate Pal-damage penalty: `excluded`.
- Owner-ATK snapshot timing and representation: `pending_technical_specification`.
- Cache identity/invalidation integration: `pending_technical_specification`.
- Implementation: `not_started`.
- Tests: `not_executed`.
- Canonical GDD: unchanged.
