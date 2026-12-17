# Decision record — MOD-FB-003
## Contextual stat resolution for Family Brawl modifier eligibility

**Decision ID:** MOD-FB-003  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl  
**Owner approval:** 16 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Approved decision

The Modifier Engine shall resolve actor statistics against an explicit `StatResolutionContext`. Modifier eligibility must be evaluated against the actual subject, source actor, action owner, action kind and resolution purpose. A statistic resolved for one purpose must not be reused in another context when the eligible contribution set differs.

The context is a runtime input to stat resolution. It is not a persistent actor attribute, a new combat statistic, or a separately persisted game-mode state.

## 2. Context contract

The approved conceptual context is:

```text
StatResolutionContext
├── StatSubjectActorId
├── ActionSourceActorId
├── ActionOwnerActorId
├── ActionKind
└── ResolutionPurpose
```

Field semantics:

| Field | Normative meaning |
|---|---|
| `StatSubjectActorId` | Actor whose statistic is being resolved |
| `ActionSourceActorId` | Actual actor that originates the action; it must not be substituted by its owner |
| `ActionOwnerActorId` | Logical owner of the action source, when applicable |
| `ActionKind` | Existing canonical action kind; this decision does not add action kinds |
| `ResolutionPurpose` | Explicit stat-resolution purpose, using one of the approved values below |

The three approved `ResolutionPurpose` values are:

- `PLAYER_OFFENSE`
- `PAL_OWNER_ATTACK_REFERENCE`
- `TARGET_DEFENSE_AT_IMPACT`

## 3. Normative context semantics

### 3.1 `PLAYER_OFFENSE`

- The statistic subject is the participating player character.
- The actual action source is that same player character.
- The Family Brawl `FAMILY_BRAWL_ATTACK_DEBUFF` group is eligible.
- This context is used for player-originated offensive actions, including normal attacks, skills, combos and other eligible player-originated actions.
- The offensive value is captured under the existing player-action snapshot boundary approved by MOD-FB-002.

### 3.2 `PAL_OWNER_ATTACK_REFERENCE`

- The statistic subject is the Pal's owner.
- The actual action source is the Pal actor.
- The action owner is the Pal's owner, consistent with the existing `SourceActorId` / `OwnerActorId` distinction in D.13.6.
- The owner's ordinary effective ATK contributions remain eligible.
- The `FAMILY_BRAWL_ATTACK_DEBUFF` group is explicitly ineligible for this reference.
- This is the owner-ATK dependency consumed by Pal damage calculations. It does not replace the Pal's own offensive statistics or its own `OffensiveSnapshot`; Pal-specific offensive modifiers remain governed by D.13.6. D.7 specifies that the Pal damage calculator consumes character snapshots, so the exact representation of this context-specific owner-ATK reference in the immutable snapshot/reference consumed by the calculator remains an integration item, not a field approved by this decision.

### 3.3 `TARGET_DEFENSE_AT_IMPACT`

- The statistic subject is the actual target actor whose DEF is being resolved.
- The action source is the actual source actor of the incoming action; its owner, if any, remains a separate context field.
- When the subject is the participating player character, `FAMILY_BRAWL_DEFENSE_DEBUFF` is eligible.
- Eligibility is independent of whether the incoming action originates from an opposing player or an opposing Pal.
- The participant's own Pals and unrelated actors do not receive the participant's DEF debuff.
- Target DEF is resolved dynamically at impact under MOD-FB-002; it is not frozen into the attacker's offensive snapshot.

## 4. Eligibility and ownership invariants

1. `ActionSourceActorId` always identifies the actor that actually performs/originates the action. It must not be collapsed into `ActionOwnerActorId`.
2. Modifier eligibility is evaluated from the complete stat-resolution context and the modifier's declared predicate; ownership alone does not make a modifier eligible.
3. A Pal's ownership does not transfer the owner's Family Brawl ATK debuff to Pal-originated damage.
4. A participant's Family Brawl DEF debuff follows the participant as the target, regardless of the incoming source actor.
5. The context must preserve all ordinary eligible owner contributions for `PAL_OWNER_ATTACK_REFERENCE`; it excludes the Family Brawl ATK group, not the owner's ordinary ATK contributions generally.

## 5. Cache isolation and snapshot compatibility

- Effective-stat cache identity must include the resolution purpose and all context dimensions that can change the eligible contribution set, or provide an equivalent isolation guarantee.
- A value resolved for `PLAYER_OFFENSE` must not be reused as the `PAL_OWNER_ATTACK_REFERENCE` value, or vice versa, when their eligible modifier sets differ.
- Cache invalidation/recomputation for future resolutions must not mutate an already-created `OffensiveSnapshot`.
- Player offensive snapshots continue to capture the context-resolved, Family-Brawl-adjusted ATK at the existing engagement boundary.
- Pal actions continue to capture their own Pal offensive statistics and eligible Pal modifiers under D.13.6; any owner-ATK dependency used by Pal damage calculation is resolved through `PAL_OWNER_ATTACK_REFERENCE`, without the Family Brawl ATK group. D.7 currently specifies that the Pal damage calculator consumes character snapshots; the exact representation of the context-specific owner-ATK reference in the immutable snapshot/reference consumed by that calculator remains to be audited and is not approved as a new snapshot field here.
- Target DEF remains dynamic at impact through `TARGET_DEFENSE_AT_IMPACT`.

## 6. Compatibility and boundaries

This decision formalizes the functional context contract for the existing Character Stats / Modifier Engine. It does not approve:

- a persistent database schema for `StatResolutionContext`;
- new `ModifierContribution` fields or a new modifier operation;
- new actor kinds, statistics, `ActionKind` values, result types, payload types or payload versions;
- a specific cache implementation, key serialization or storage technology;
- implementation, executed tests or publication to the canonical GDD.

The context contract must be checked against the existing D.7 owner-`final_attack` dependency and the D.13.5/D.13.6 stat and snapshot contracts before implementation.

## 7. Traceability

- FB-DEC-04 / FB-DEC-05: participant-scoped consecutive-win tiers, replacement and daily reset.
- MOD-FB-001: independent multiplicative Family Brawl ATK/DEF groups.
- MOD-FB-002: player-source ATK eligibility, Pal offensive exclusion, player-target DEF eligibility and snapshot boundary.
- SYS-002.D.13.5: modifier contributions, eligibility predicates, effective-stat aggregation, cache invalidation and immutable offensive snapshots.
- SYS-002.D.13.6: distinct Pal `SourceActorId` and `OwnerActorId`, Pal offensive statistics and Pal snapshots.
- SYS-002.D.7: owner ATK dependency consumed by Pal damage calculations.
