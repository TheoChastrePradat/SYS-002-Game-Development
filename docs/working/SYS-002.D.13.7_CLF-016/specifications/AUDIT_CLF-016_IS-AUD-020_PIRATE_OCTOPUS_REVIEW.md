# CLF-016 · IS-AUD-020 · Pirate Octopus producer review

29 December 2026 · Opened on working checkpoint 209a295e22d3bb26096f52250b408fb877753262 · Documentary audit only

## Evidence update · 2 January 2027

| Source | Deployment bonus | Periodic effect |
|---|---|---|
| Owner's initial description, corroborated by the [French LOM Theory entry](https://lomtheory.com/fr/database-items/pirate-octopus) | +60% combo damage | Every three combos, extra damage equal to 60% of current combo damage |
| Owner's French in-game screenshot (1000016003.webp, Immortel, Lv.10, received 2 January) | +72% combo damage | Every three combos visible. Remaining line clipped. Amount unverified. |

The owner reports level scaling. The observed difference is 12 percentage points for the deployment bonus. Keep the two rates separate by profile and level. Neither a shared curve nor linear interpolation follows from these observations. The separate 100% combo coefficient in the stat panel does not fill the missing tooltip line. The catalogue does not specify a level or build. Receipt date does not establish capture date, region or client version.

The tooltip supports a periodic combo condition for this display. Do not mix in normal attacks from D.9.4, the legacy 200% value or the removal preview. D.10.1 agrees on cadence. Its wording alone cannot establish an independent attack. The actor whose combos qualify, success boundary, damage snapshot and execution route still need evidence. The [Pal index](https://lomtheory.com/fr/pals-database) and [skill index](https://lomtheory.com/fr/skills-database) are secondary references supplied by the owner. Catalogue membership does not determine PAL_SKILL admission.

## Original finding · 29 December 2026

The Pirate Octopus source-event discrepancy is real and remains unresolved. The reviewed material contains three materially different descriptions:

1. D.9.4 T035 places Pirate Octopus in a generic example of effects triggered every X normal attacks.
2. D.10.1 T041 describes the Octopus family as increasing combo damage and triggering extra attacks every three combos. Its catalogue table repeats +60% combo damage and an extra attack every three combos.
3. The cited Mobi.gg catalogue describes +60% combo damage and, every three combos, +200% additional damage. It does not describe a separate attack operation. A historical TheriaGames adjustment preview from 4 September 2024 says the earlier Octopus effect “every 3 combos deals 200% Basic ATK DMG” was changed to “60% Combo DMG” alone.

No pinned, complete Pirate Octopus runtime profile, current in-game tooltip capture, or original combat trace was found in the reviewed repository. Consequently, the current trigger, the current existence of the periodic effect, and the precise output route cannot be asserted.

## Evidence and authority boundary

### Internal GDD

| Source | Evidence | Audit consequence |
|---|---|---|
| GDD V1.3.0, chapter 9, SYS-002.D.9.4 T035, lines 659–664 | Pirate Octopus is named alongside Chaton as an example of a skill triggered after X normal attacks. The examples “3 or 5 attacks” are generic and do not assign a numeric threshold to Pirate Octopus. The same section says combo events accelerate a hit counter only when the ability allows them. | This is not sufficient to bind Pirate Octopus to a normal-attack counter or to threshold 3. |
| GDD V1.3.0, chapter 10, SYS-002.D.10.1 T041, lines 425–455 | The owner-provided family description says Octopuses increase combo damage and trigger extra attacks every three combos. | More specific than the generic D.9.4 example, but “extra attack” still needs to be reconciled with the actual ability text and damage route. |
| GDD V1.3.0, chapter 10, SYS-002.D.10.1 formalization, lines 489–521 | The catalogue table records Pirate Octopus as +60% combo damage and an extra attack every three combos. The source paragraph cites Mobi.gg and Guides by Grace as external catalogues. | This is a working catalogue observation, not a pinned runtime definition or proof of a separate CombatAction. |
| GDD V1.3.0, chapter 9, lines 789–824 | Hit Counter Scheduler accumulates eligible events; combo events may feed the counter only when permitted by the individual ability definition. | The event eligibility must be explicit. A generic hit counter cannot decide whether a combo counts. |

### External catalogue and version evidence

- [Mobi.gg — Meilleurs acolytes Legend of Mushroom](https://mobi.gg/fr/astuces/meilleurs-acolytes-legend-of-mushroom/) was updated 28 July 2026. Its Pirate Octopus row states +60% combo damage and +200% additional damage every three combos. This supports a combo-based periodic damage description, not necessarily a separate attack action.
- [TheriaGames — The Latest Legend of Mushroom Leaks](https://theriagames.com/legend-of-mushroom/guides/leaks) records a 4 September 2024 adjustment preview: Octopus “+60% Combo DMG, every 3 combos deals 200% Basic ATK DMG” → “60% Combo DMG”. The page labels this an adjustment preview and directs readers to verify final content in-game. It is historical evidence of a reported removal, not proof of the current live state.
- [Talk Android — Sacred Hunter Build Guide](https://www.talkandroid.com/93630-sacred-hunter-build-guide-legend-of-mushroom/) describes the next combo damage as increased after every three successful combos. This is supplementary community guidance and is not a version-pinned authority.

These sources cannot be silently merged. They may reflect different game versions, regional/server states, translation choices, or an outdated catalogue. The repository currently has no pinned evidence resolving those possibilities.

## Runtime contract trace

### Action and event identity

The D.13.6.4 annex defines PAL_BASIC_ATTACK as an ordinary autonomous action and PAL_COMBO_ATTACK as a child action created from an eligible normal Pal attack. The combo is not a second ordinary commitment by the same Pal at that timestamp. PAL-004 permits one combo decision per eligible normal Pal attack, treats combo projectiles as independent impacts, and prohibits recursive combos.

The CombatEvent envelope retains EventId, EventKind, SourceActorId, OwnerActorId, ActionId, RootActionId, CausedByEventId and DamageComponentId. The initial event catalogue lists hit-confirmation, evasion, invalidation and damage events, but does not define a dedicated COMBO_CONFIRMED kind. A concrete producer must therefore bind the combo to its exact PAL_COMBO_ATTACK ActionId and qualifying impact evidence; RootActionId alone is not enough to distinguish the normal parent from its combo child.

For a Pal-origin event, SourceActorId identifies the deployed Pal and OwnerActorId identifies its owner. Do not attribute an owner-origin event to the Pal, or merge different Pal instances merely because they share an owner.

### Profile completeness

PAL-008 requires a complete PalCombatProfile. Relevant bindings include the profile version, Pal instance and owner, ComboProfileId, PalSkillProfileIds, NativeDeploymentEffectIds, targeting, owner dependency and validation status. The profile list alone does not establish a trigger, threshold, output count or Scheduler admission.

The prior concrete PAL_SKILL traceability inventory found no complete pinned producer. This audit preserves that limitation for Pirate Octopus.

### Scheduler and damage route

SCHED-006 permits one ordinary activation per actor and timestamp. The existing combo child is already part of the parent attack's causal chain and does not create another ordinary commitment.

Therefore:

- A passive +60% combo-damage modifier is a deployment effect; it creates no hit counter or independent Scheduler operation.
- A periodic bonus attached to a qualifying combo impact should be represented as a dependent damage component of that existing combo resolution, if the pinned ability definition confirms that interpretation. It must not be modelled as a new ordinary action merely because a guide uses the words “extra damage”.
- A genuinely separate attack would require explicit evidence of a separate action body, source, target policy, damage profile, emission cardinality, creation order and SCHED-006 disposition. The current evidence does not establish such an action.
- A normal-attack counter must not be substituted for a combo counter, or vice versa, without a versioned ability definition.

## Competing producer interpretations · 29 December baseline

| Model | Trigger | Output | Status |
|---|---|---|---|
| A. Deployment modifier only | None | +60% combo-damage modifier | Supported by the historical adjustment preview; current state unverified. |
| B. Combo-threshold bonus | Three qualifying combo events | Additional damage attached to the triggering or next combo | Supported by the D.10 family description and current Mobi.gg catalogue, but timing and damage formula are not pinned. |
| C. Separate extra attack | Three qualifying combo events | A distinct attack/action | Suggested by the phrase “extra attack” in D.10, but not established by the current external wording or a runtime trace. |
| D. Normal-attack threshold | X eligible normal attacks | Special effect | Appears in the generic D.9.4 example; not a sufficiently specific Pirate Octopus binding. |

No model is approved by this audit. Model B is the best-supported candidate for the periodic effect's source event, but cannot be promoted to a runtime rule without current in-game/profile evidence.

## Proposed audit dispositions — not approved

### A — Identity and version pinning

Resolve one exact Pirate Octopus definition and variant, PalDefinitionId, PalInstanceId, owner, profile version, ability/effect IDs and provenance. Distinguish the always-on deployment modifier from any separate triggered ability. Missing profile evidence must not be interpreted as an empty ability list or as permission to invent a producer.

### B — Source event

Resolve whether the periodic effect is absent, combo-triggered, or normal-attack-triggered. If combo-triggered, bind it to a qualifying PAL_COMBO_ATTACK occurrence and define the success boundary using the original ActionId and impact evidence. Do not use the normal attack parent, a generic hit count, or owner events as substitutes.

### C — Counter and threshold

If the periodic ability exists, establish the exact threshold, qualifying event, counting unit, first crossing, consumption, reset/carry policy, simultaneous event behavior and reentrancy. Decide whether one multi-projectile combo parent contributes once or whether another explicit rule applies. Do not count each combo projectile as a separate combo by default.

### D — Output semantics and cardinality

Classify the output as (1) a modifier, (2) a dependent damage component on an existing combo impact, or (3) a distinct action. Pin damage type, magnitude/formula, target, snapshot timing, critical eligibility, stacking/reapplication and whether the bonus applies to the threshold-crossing combo or the next combo. Do not infer a new PAL_SKILL or attack from the phrase “extra damage”.

### E — Scheduler and ordering

For a modifier or dependent component, preserve the existing PAL_COMBO_ATTACK causal chain and do not add a Scheduler body or ordinary commitment. For a proven separate action, require an explicit producer route, operation identity/cardinality, target and order evidence, and a compatible SCHED-006 disposition. Apply IS-DEC-041/042 and the existing causal FIFO/order contracts where applicable. No new rank or quota exemption is proposed.

### F — Lifecycle and recovery

Preserve Pal instance, owner, profile version, original combo ActionId, qualifying impact EventIds, counter progress, threshold crossing, consumption, output identity, damage result and causal links. Recovery must resume from the exact pre- or post-consumption state without recounting a combo, duplicating damage or creating a second operation. Apply PAL-007 and the existing owner lifecycle rules to pending work.

### G — Documentary acceptance cases

The audit should cover: normal attack without a combo; first and second qualifying combos; threshold crossing; a combo with multiple projectiles; all impacts evaded or invalidated; one confirmed impact with other projectiles skipped; a combo that deals zero HP damage because of protection; recovery immediately before and after threshold consumption; owner DEATH_PENDING before an unstarted output; and a profile containing only the +60% deployment modifier.

These are proposed audit cases, not executed engine tests or approved gameplay rules.

## Evidence required to close the functional ambiguity

Obtain the unclipped Lv.10 effect, region, client build and capture date. For a short trace start at combat entry with Pirate Octopus deployed. Identify actors and order normal attacks, combos, impacts and extra damage through the third combo and the following attack. Include a normal attack without a combo so the two thresholds diverge. If all attacks combo, the sequence alone cannot distinguish the counters.

Where available, compare source, ActionId, RootActionId and causal impact/component identities. A common root or two floating damage numbers alone cannot distinguish dependent damage from a separate action. Record missing evidence explicitly. Apply IS-DEC-051 and keep IS-DEC-052/053 exclusive to CACTUS_BABY.

Until then, do not implement a Pirate Octopus counter, periodic PAL_SKILL, independent attack, damage formula or cooldown.

## Disposition

IS-AUD-020 Pirate Octopus review updated on 2 January 2027. Documentary discrepancy established; producer remains unresolved. No new IS-DEC number is created or approved. No canonical GDD, prior decision, Scheduler rank, quota, physical schema or implementation is changed by this audit. No engine tests were executed.

IS-AUD-020 remains partially resolved · IS-AUD-019 open · CLF-016 pending_validation · implementation not_started · engine tests not_executed.
