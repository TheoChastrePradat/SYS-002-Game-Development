# SYS-002.D.13.7 — CLF-016
## Owner-approved gameplay scope clarification — Molten Ruins and Blazing Cave

**Approval date:** 16 December 2026  
**Status:** `approved_without_reservation`  
**Scope:** correction of the game-mode reference used during FC-AUD-010 research  
**Implementation:** `not_started`  
**Tests:** `not_executed`

## 1. Owner confirmation

The owner explicitly confirmed that **Molten Ruins** and **Blazing Cave / Lava Behemoth** are two distinct game activities.

This approval establishes their distinct identities only. It does not approve any new `OutcomeKind`, payload schema, `ModePolicyId`, `CombatInstance` boundary, or `MatchSession` / `EventSession` contract.

## 2. Distinct gameplay references

### 2.1 Molten Ruins

The available gameplay documentation describes Molten Ruins as a PvE dungeon in which the player progresses through five successive boss stages. It is documented separately from the family Lava Behemoth activity.

References:
- Theria Games, *Legend of Mushroom Molten Ruins Dungeon* (25 July 2024): https://theriagames.com/legend-of-mushroom/guides/molten-ruins-dungeon
- Theria Games, *Legend of Mushroom: Dungeons* (20 February 2025): https://theriagames.com/legend-of-mushroom/guides/dungeons
- Guides by Grace, *Nightmare Dungeons* (Molten Ruins section): https://turquoise-magenta-598g.squarespace.com/nightmare-dungeons

### 2.2 Blazing Cave / Lava Behemoth

The available gameplay documentation describes Blazing Cave as the family activity in which a player attacks the Lava Behemoth. The documented activity includes individual attack opportunities, family damage ranking, and family-claimable chests associated with boss thresholds.

References:
- Theria Games, *Legend of Mushroom Family*: https://theriagames.com/legend-of-mushroom/guides/family
- Guides by Grace, *Blazing Cave*: https://guidesbygrace.uk/blazing-cave

The sources describe individual attack opportunities and family-level aggregation. They do **not**, by themselves, establish whether the underlying technical implementation uses a shared simultaneous combat instance. That architectural question remains open and must not be inferred from the family ranking/reward layer.

## 3. Approved disposition

- `Molten Ruins` and `Blazing Cave / Lava Behemoth` are distinct game-mode references.
- They must not be represented as one combined mode or one shared mode identity in the game-mode catalogue.
- The previous working label `Boss de lave (Molten Ruins) — PvE multijoueur` is identified as a conflation and must not be propagated as a valid description.
- Molten Ruins is to be researched as its own dungeon progression.
- Blazing Cave / Lava Behemoth is to be researched as its own family-associated boss activity.
- Any exact combat-result payloads, terminal conditions, and orchestration boundaries remain pending separate research and explicit owner approval.

## 4. Impact on FC-AUD-010

This clarification resolves the **source-reference conflation**, but it does not close FC-AUD-010.

FC-AUD-010 remains open until the mode-specific output payload contracts are identified and traced to `OutcomePayload.PayloadType` and `PayloadSchemaVersion`. The snapshot's `ModeOutcomeInputs` remains a separate input payload and must not be substituted for the candidate's output payload.

## 5. Status boundary

This decision is a gameplay-scope clarification only. It does not change:
- any previously approved CLF-016 decision or invariant;
- the `FinalizationCandidate` or `CombatResult` schema;
- `SYS-002.D.13.7` implementation status (`not_started`);
- test status (`not_executed`);
- canonical GDD v1.3.0 on `main`.

The decision is recorded on the CLF-016 working branch and is not a new canonical GDD release.
