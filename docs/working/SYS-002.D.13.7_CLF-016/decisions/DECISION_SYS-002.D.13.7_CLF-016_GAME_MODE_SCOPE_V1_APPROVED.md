# SYS-002 — Product V1 game-mode scope decision
## Owner-approved inclusion and deferral — Family Brawl / Family Siege

**Approval date:** 16 December 2026  
**Status:** `approved_without_reservation`  
**Scope:** first playable/product version of SYS-002  
**Implementation:** `not_started`  
**Tests:** `not_executed`

## 1. Owner decision

The owner explicitly decided:

- **Family Brawl** remains included in the first version of the game.
- **Family Siege**, referred to in the current GDD working taxonomy as **« Siège des ruines »**, is not to be implemented in the first version.

This is a product-scope decision. It does not remove Family Siege from the game's research/reference material and does not prevent its consideration for a later version.

## 2. Scope disposition

| Game mode | Product V1 disposition | Consequence |
|---|---|---|
| Family Brawl | `in_scope_v1` | Retain in the V1 feature set; research and formalize its mechanics and contracts before implementation |
| Family Siege / « Siège des ruines » | `deferred_out_of_scope_v1` | Do not implement or define V1 combat/result contracts for this mode; retain reference research for possible future scope |

## 3. Family Brawl — retained scope

Family Brawl remains part of V1.

This decision approves inclusion only. It does **not** newly ratify:
- the exact number, order, or topology of duels/lanes;
- the exact participant count or team composition;
- per-duel victory/defeat conditions;
- lane, match, family, season, or reward aggregation rules;
- any `OutcomeKind`, `PayloadType`, `PayloadSchemaVersion`, `ModePolicyId`, `CombatInstance`, `MatchSession`, or `EventSession` contract.

Those mechanics and contracts remain subject to source research, explicit proposals, and separate owner validation before acceptance.

## 4. Family Siege — deferred scope

For product V1:
- Family Siege / « Siège des ruines » is excluded from implementation.
- No V1 implementation tasks, combat-result payloads, mode policies, orchestration contracts, or tests are to be derived for this mode.
- Its previously gathered gameplay information may remain in research notes, clearly marked as deferred / out of V1 scope.
- Reintroduction requires a new explicit scope decision for a later version.

This deferral does not invalidate the game's reference taxonomy or assert that Family Siege does not exist in Legend of Mushroom.

## 5. Relationship to the canonical GDD

The canonical GDD v1.3.0 on `main` remains immutable. Its existing game-mode taxonomy is not silently rewritten by this decision.

This decision adds a release-scope layer for product V1:
- a mode can remain documented in the reference taxonomy while being deferred from product V1;
- V1 inclusion does not, by itself, approve detailed mechanics or implementation contracts;
- implementation and test status remain unchanged until work is actually performed.

## 6. Status boundary

- Family Brawl: `in_scope_v1; mechanics_pending_research_and_owner_validation`.
- Family Siege / « Siège des ruines »: `deferred_out_of_scope_v1`.
- `SYS-002.D.13.7` implementation: `not_started`.
- Tests: `not_executed`.
- Canonical GDD v1.3.0 on `main`: unchanged.
- This decision is recorded on the CLF-016 working branch and is not a new canonical GDD release.
