# Decision record — MOD-FB-001
## Independent multiplicative modifier groups for Family Brawl

**Decision ID:** MOD-FB-001  
**Status:** approved  
**Approval scope:** SYS-002 V1 — Family Brawl  
**Owner approval:** 16 December 2026  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Approved decision

Family Brawl ATK and DEF reductions are represented by two independent multiplicative modifier groups. They are applied after the ordinary aggregation of the participant's applicable statistical contributions. They do not mutate base statistics and do not join the ordinary global ATK/DEF bonus groups.

| Group ID | Target statistic | Operation | Meaning |
|---|---|---|---|
| `FAMILY_BRAWL_ATTACK_DEBUFF` | participant ATK projection | `GROUP_MULTIPLIER` | Independent ATK reduction |
| `FAMILY_BRAWL_DEFENSE_DEBUFF` | participant DEF projection | `GROUP_MULTIPLIER` | Independent DEF reduction |

## 2. Normative magnitude

Magnitudes are expressed in basis points (bps), where 10,000 bps = 100%.

| Consecutive wins in current daily confrontation | Reduction | Magnitude | Resulting factor |
|---:|---:|---:|---:|
| 0–2 | 0% | 0 bps | 1.00 |
| 3–4 | 15% | -1,500 bps | 0.85 |
| 5–6 | 25% | -2,500 bps | 0.75 |
| 7–9 | 50% | -5,000 bps | 0.50 |
| 10+ | 80% | -8,000 bps | 0.20 |

For each group, the aggregate factor is:

`factor = 1 + (sum(active_group_magnitudes_bps) / 10,000)`

The Family Brawl group is independent of ordinary ATK/DEF percentage groups. Its magnitude is replaced when the participant reaches a higher tier; tiers are not accumulated. The active tier and daily reset semantics remain governed by FB-DEC-05.

## 3. Evaluation order

1. Load the relevant reference statistics.
2. Resolve ordinary eligible contributions, including flat and base-percentage contributions.
3. Aggregate ordinary multiplicative groups.
4. Apply the relevant Family Brawl multiplicative group as a separate group.
5. Apply the statistic's validated bounds/quantization and publish the effective value.

The two Family Brawl groups are only eligible in the actor/statistic contexts defined by MOD-FB-002. A group must never be applied merely because the owner of an actor is a Family Brawl participant.

## 4. Compatibility

This decision uses the existing Modifier Engine operation `GROUP_MULTIPLIER`, explicit group identity, and contribution model. It does not authorize direct mutation of base attributes or in-place edits to cached effective statistics.

## 5. Boundaries

This decision does not approve:
- a new persistent data schema or database representation;
- a new `CombatResult`, `OutcomeKind`, `PayloadType`, or payload version;
- implementation, executed tests, or publication to the canonical GDD;
- any reduction to attributes other than ATK and DEF.

## 6. Traceability

- FB-DEC-04: consecutive-win mechanism and replacement of the prior tier.
- FB-DEC-05: SYS-002 V1 numeric calibration and daily reset.
- SYS-002.D.6.1: explicit modifier groups; additive contributions within a group and multiplicative independent groups.
- SYS-002.D.13.5: `GROUP_MULTIPLIER`, explicit modifier identity, aggregation order and immutable offensive snapshots.
- MOD-FB-002: actor/action/target eligibility and snapshot boundary.
