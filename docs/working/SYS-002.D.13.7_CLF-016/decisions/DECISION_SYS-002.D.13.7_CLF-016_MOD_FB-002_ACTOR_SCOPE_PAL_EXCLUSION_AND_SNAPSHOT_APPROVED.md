# Decision record — MOD-FB-002
## Family Brawl modifier eligibility, Pal exclusion and snapshot boundary

**Decision ID:** MOD-FB-002  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl  
**Owner approval:** 16 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Approved decision

The Family Brawl ATK/DEF debuffs affect the participant's own player-character combat context only. They do not directly reduce Pal offensive power.

### 1.1 ATK scope

- Apply `FAMILY_BRAWL_ATTACK_DEBUFF` to offensive actions whose actual `SourceActorId` is the participating player character.
- This includes the player's normal attacks, skills, combos and other eligible player-originated offensive actions.
- Do not apply the group to Pal-originated attacks or Pal combos. Pal actor identity remains distinct from `OwnerActorId`.
- The owner's ordinary effective ATK contributions continue to feed the Pal damage formula. The Family Brawl ATK group is excluded from the owner-ATK reference consumed by Pal damage calculations.
- The owner ATK debuff does not become a Pal modifier merely because the Pal's `OwnerActorId` is the debuffed participant.

### 1.2 DEF scope

- Apply `FAMILY_BRAWL_DEFENSE_DEBUFF` to the participating player character's effective DEF when that character is the target of an impact.
- Resolve the debuffed DEF dynamically at impact, regardless of the source of the incoming action, including an opposing player's Pal.
- Do not apply the participant's DEF debuff to their own Pals, to the opponent, or to unrelated actors.

### 1.3 Snapshot boundary

- A player-originated offensive action captures the Family Brawl-adjusted ATK in its `OffensiveSnapshot` at the existing approved engagement boundary.
- A Pal-originated offensive action uses the owner's ATK reference with ordinary owner contributions but without the Family Brawl ATK group; its own Pal-specific modifiers continue to apply under D.13.6.
- A target player's Family Brawl-adjusted DEF is read dynamically at impact. It is not frozen in the attacker's offensive snapshot.
- A snapshot already created remains immutable. Later tier changes affect only subsequent eligible actions/impacts according to the existing snapshot contracts.

## 2. Daily state and CombatInstance lifecycle

- The consecutive-win counter and active tier belong to Family Brawl's participant-scoped daily mode state, not to a long-lived `CombatEffectInstance` or to a completed `CombatInstance`.
- When a duel is created, Family Brawl compiles the participant's currently active tier into the eligible temporary modifier contributions for that `CombatInstance`.
- At combat finalization, those CombatInstance-scoped contributions are removed under the existing cleanup contract; the Family Brawl daily state remains available to the lane orchestrator.
- A victory that advances the counter/tier affects the next eligible duel, never the duel that has just completed.
- At the beginning of each new daily confrontation, Family Brawl resets the participant's daily counter and active tier before creating that day's first `CombatInstance`, as required by FB-DEC-05. Wednesday, Thursday and Friday are independent scopes.

## 3. Architectural interpretation

The eligibility decision is based on the actual source actor for ATK and the actual target actor for DEF, not solely on ownership. This preserves the D.13.6 distinction between `SourceActorId` and `OwnerActorId`.

The Character Stats Engine / Modifier Engine must provide a context-appropriate owner-ATK reference for Pal damage calculations that excludes the Family Brawl ATK group while retaining ordinary owner contributions. A single universally debuffed `final_attack` value must not be reused indiscriminately for both player-originated actions and Pal damage calculations.

## 4. Boundaries and unresolved engineering detail

This decision establishes functional eligibility and temporal behavior. It does not yet approve:
- the concrete schema/field names for `ParticipantDailyState`, modifier contributions, or stat-resolution contexts;
- exact handling of unusual derived actions whose source attribution is indirect (for example, reflected damage or detached triggered components); these must preserve the engine's causal `SourceActorId` semantics and be checked during the remaining audit;
- persistence technology, transaction boundaries, storage, or result-payload changes;
- implementation or executed tests.

## 5. Traceability

- FB-DEC-02: survivor queue and successive CombatInstances.
- FB-DEC-04: participant-scoped consecutive-win mechanism and no retroactive application.
- FB-DEC-05: tier values and daily reset.
- MOD-FB-001: independent multiplicative groups and basis-point magnitudes.
- SYS-002.D.13.5: offensive snapshot at engagement, dynamic target DEF at impact, immutable snapshots, and modifier aggregation.
- SYS-002.D.13.6: Pal actor/owner identity separation and Pal use of owner offensive statistics.
