# SYS-002.D.13.7 — Family Brawl Pal ATK Observation Protocol

## Replay-based experimental protocol

**Protocol ID:** FB-PAL-ATK-TEST-001  
**Version:** 0.1  
**Reference date:** 17 December 2026  
**Target client:** Legend of Mushroom — Android, Europe, `3.0.103.12637` (owner-reported)  
**Mode label observed:** `Bataille de clans` (French client; owner identifies this as Family Brawl)  
**Status:** `proposed`  
**Owner approval:** pending  
**Execution status:** `not_started`  
**Results:** none

---

## 1. Purpose

Define a reproducible method to investigate whether the Family Brawl consecutive-win ATK debuff affects Pal-originated damage through:

1. the owner's in-content ATK dependency;
2. a distinct Pal/companion final-damage coefficient;
3. both pathways; or
4. neither pathway.

This protocol is designed around the actual replay limitation reported by the owner: damage numbers are visible, but their source actor is not explicitly identified and multiple events overlap.

This protocol does not authorize any change to MOD-FB-001, MOD-FB-002, MOD-FB-003, FB-DEC-04 or FB-DEC-05.

## 2. Confirmed interface constraint

The owner confirms that Family Brawl replays allow individual duels to be reviewed and display numeric combat events. Red numbers represent damage and green numbers represent regeneration, according to the owner.

Two screenshots supplied on 17 December 2026 show:
- the French mode label `Bataille de clans`;
- replay timers at 01:59 and 01:53;
- dense, overlapping numeric events;
- concurrent combat/status labels such as Combo, Évasion and Blocage.

The owner reports that the overlap makes it difficult to distinguish player damage from Pal damage. The supplied screenshots do not show a source-specific actor label.

**Consequence:** red versus green distinguishes damage from regeneration, not player versus Pal. A damage number must never be attributed to a Pal solely because it appears near a Pal animation or has a particular color, magnitude or screen position.

The screenshots are direct evidence of the UI presentation and its observability limitation. They are not evidence of any internal damage formula or modifier behavior.

## 3. Evidence and attribution rules

Every candidate damage event must be assigned one of these source-attribution states:

| State | Required evidence | Permitted use |
|---|---|---|
| `confirmed` | Distinct Pal attack animation, a temporally coherent impact, one non-overlapping damage event, and no competing player/Pal/skill hit in the attribution window | Quantitative Pal-hit sample |
| `probable` | Pal animation is temporally associated with the number, but another source or overlap cannot be excluded | Qualitative note only; excluded from primary calculations |
| `unassigned` | Multiple simultaneous events, unclear animation, unreadable/overlapping numbers, or no defensible source link | Aggregate UI observation only |

Additional rules:

- Record hit type as `non_critical`, `critical` or `unknown`. Do not mix unknown/critical hits into a non-critical comparison.
- Record damage and regeneration separately. Regeneration is never a damage sample.
- Do not infer source from text such as Combo, Évasion, Blocage or Perforation d'armure; these labels describe combat events/statuses, not necessarily the source of a nearby number.
- Preserve the exact displayed number and suffix. Do not round or silently convert abbreviated values.
- If the replay cannot provide a non-overlapping event window, mark the event `unassigned`. Do not force attribution.

## 4. Phase 0 — Feasibility pilot

**Objective:** establish whether the current client can produce any defensibly attributable Pal damage events.

1. Record a continuous, unedited screen capture of one replay, beginning before the selected Pal's action and continuing through several attack cycles.
2. Use the highest stable native recording frame rate and resolution available. Do not use frame interpolation or edited slow motion as primary evidence.
3. Select one Pal whose active attack animation is visually discrete and distinguishable, if the available roster permits.
4. Reduce competing damage sources as far as the game legitimately allows:
   - use only one active Pal if the game permits;
   - avoid or disable other offensive Pal effects where possible;
   - avoid high-frequency multi-hit or area-of-effect skills where possible;
   - preserve the player's basic attack and other unavoidable sources as explicit confounders.
5. Do not change the player's loadout during the capture.
6. Review the original recording frame by frame and annotate candidate Pal attack and impact windows.
7. Classify each displayed damage number using Section 3.

**Feasibility gate:** proceed to quantitative comparison only if the recording yields repeatable `confirmed` Pal-hit events. If it yields only `probable` or `unassigned` events, report that replay-only source attribution is not feasible under that setup. Do not use aggregate damage to claim a Pal-specific result.

## 5. Phase 1 — Lock and record the combat configuration

For every replay, record:

### Player
- player identifier (pseudonym is sufficient);
- visible in-combat ATK, if available;
- equipment, talents, artifacts and active buffs relevant to ATK or damage;
- active skills and their order;
- any temporary stat effects.

### Pal
- Pal identity;
- level, rank, awakening and relevant upgrades;
- active/passive effect descriptions;
- Pal damage bonuses;
- whether other Pals are active;
- the attack animation selected for attribution.

### Opponent and mode
- opponent identity or stable pseudonym;
- opponent level and DEF, if visible;
- any known damage reduction, shield or resistance;
- Family Brawl win-streak count and debuff tier;
- exact combat/replay context;
- client region and version.

If a field is not visible or cannot be established, record `unknown`; do not infer it.

## 6. Phase 2 — Paired streak-debuff comparison

**Objective:** determine whether an active Family Brawl streak debuff is associated with a change in attributable Pal damage.

Compare:

- **Condition A:** no consecutive-win ATK debuff;
- **Condition B:** a documented active consecutive-win ATK debuff.

Hold constant, as far as the game permits:
- player build and visible stats;
- Pal identity and progression;
- Pal-specific damage bonuses;
- active skills and passive effects;
- target identity and DEF;
- combat timing and hit type.

Prefer the same opponent/target. If the target differs, record the difference and do not treat raw damage values as directly comparable unless equivalent DEF and mitigation are independently established.

Target sample: at least 10 `confirmed`, non-critical Pal hits per condition, collected across at least 3 replays per condition. This is a proposed minimum for an exploratory comparison, not a claim of statistical sufficiency. If the target cannot be reached, report the actual sample size and downgrade the result.

Where player-originated hits can also be attributed, collect a matched player-hit sample. This can help determine whether the change is shared, but it does not by itself identify the internal calculation term.

## 7. Phase 3 — Separate owner-ATK and Pal-coefficient pathways

A paired streak comparison alone cannot conclusively distinguish owner-ATK inheritance from a Pal-specific coefficient change.

To distinguish them, independent variation is required:

### Test A — Owner-ATK variation
Change an owner-ATK input while keeping Pal-specific damage bonuses fixed. Observe whether confirmed Pal hits change in a consistent direction and proportion.

### Test B — Pal-coefficient variation
Change a Pal-specific damage coefficient or bonus while keeping owner ATK fixed. Observe whether confirmed Pal hits change independently.

Only execute a test if the game exposes a legitimate, independently controllable variable and the other relevant inputs can be held constant. If the two variables cannot be varied independently, record the mechanism as unresolved.

Do not assume that a visible owner ATK stat is the exact internal snapshot value consumed by Pal damage.

## 8. Snapshot timing test

If the game permits a stat or buff change between Pal action initiation and impact:

1. identify a Pal action with a visible initiation and delayed impact;
2. capture an owner-ATK or Pal-coefficient change between those events;
3. compare repeated actions under the same setup;
4. record whether the impact follows the pre-change or post-change value.

A temporal observation is only suggestive unless the relevant values and impact event can be isolated. No snapshot boundary is inferred from animation timing alone.

## 9. Data sheet

Record one row per candidate event:

| Field | Description |
|---|---|
| `replay_id` | Unique replay reference |
| `client_version` | Exact installed build |
| `region` | Europe |
| `condition` | A / B / owner-ATK variation / Pal-coefficient variation |
| `streak_count` | Visible or otherwise confirmed streak count |
| `debuff_tier` | Exact tier/value or `unknown` |
| `player_build_id` | Reference to locked player configuration |
| `pal_id` | Pal identity |
| `opponent_id` | Opponent/target reference |
| `replay_timestamp` | Replay timer at event |
| `animation_id` | Observed Pal animation/action |
| `displayed_value` | Exact displayed damage value |
| `event_type` | Damage / regeneration |
| `hit_type` | Non-critical / critical / unknown |
| `source_attribution` | Confirmed / probable / unassigned |
| `overlap` | None / possible / definite |
| `confounders` | Concurrent skills, hits, shields or unknowns |
| `evidence_ref` | Video timestamp or screenshot reference |
| `notes` | Additional observations |

## 10. Analysis and interpretation

For matched, confirmed, non-critical Pal hits only, calculate the median damage for each condition:

`R_Pal = median(Pal damage | Condition B) / median(Pal damage | Condition A)`

If matched player hits are also confirmed, calculate the equivalent player ratio:

`R_Player = median(Player damage | Condition B) / median(Player damage | Condition A)`

Report sample size, median, spread, target comparability and all exclusions. Do not interpret a ratio when conditions are materially mismatched.

Interpretation constraints:

- Similar Pal and player ratios are consistent with a shared dependency, but do not prove that the owner-ATK term is the exact path.
- A Pal-only change is consistent with a Pal-specific coefficient effect, but does not prove it without independent coefficient variation.
- A change in aggregate duel damage without source-attributed hits cannot distinguish the two pathways.
- A single replay, a single hit, or an uncontrolled comparison is exploratory only.
- No conclusion may claim both pathways are active unless each is independently evidenced.

## 11. Stop conditions and decision gate

Stop and mark the replay-only experiment `inconclusive` if:
- no Pal hit can be classified as `confirmed`;
- the relevant Pal animation cannot be isolated from player/skill effects;
- the opponent/target or mitigation cannot be controlled sufficiently for comparison;
- owner ATK and Pal coefficient cannot be varied independently where pathway discrimination is required;
- the client does not expose the relevant stat, debuff tier or timing information.

An inconclusive replay test is a valid research outcome. It must not be converted into a design assumption.

No approved SYS-002 decision is amended until the owner reviews the evidence and explicitly approves a separate decision record.

## 12. Current execution status

- Replay UI limitation: **observed and owner-confirmed**.
- Feasibility pilot: `not_started`.
- Quantitative comparison: `not_started`.
- Owner-ATK pathway test: `not_started`.
- Pal-coefficient pathway test: `not_started`.
- Snapshot timing test: `not_started`.
- Implementation: `not_started`.
- Tests: `not_executed`.
