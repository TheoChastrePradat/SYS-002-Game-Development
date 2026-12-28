# IS-DEC-051 — PAL_SKILL producer admission, scheduling and recovery

- **Project:** SYS-002.D.13.7 · CLF-016
- **Audit:** IS-AUD-020
- **Status:** approved
- **Owner approval:** 28 December 2026
- **Scope:** dispositions A–G exactly as approved by the owner
- **Supersedes:** none
- **Latest approved decision:** IS-DEC-051

## Decision

The owner approves the seven dispositions below for the scoped handling of automatic Pal skill producers in CLF-016. This decision supplements, and does not reopen, earlier approved decisions or gameplay rules.

### A — Configuration and identity

For each deployed Pal, resolve its own combat actor, immutable owner, instance, Pal definition and profile version. Bind each effective automatic ability occurrence to its original definition and pinned skill profile, including trigger, conditions, applicable cost, cooldown, limits, target policy, effects, event permissions and dependencies. Require complete evidence for executable work. An unresolved required profile cannot silently disappear. Do not create a skill from a deployment effect, owner class extension or combo alone.

### B — Trigger evidence

Declare the trigger and its original occurrence. For a timer, verify combat-time anchor, independent cooldown and due state without attack-speed scaling. For a threshold, verify eligible event identities, accumulated progress, crossing, consumption and reset or carry policy. Include combos only when authorized. For an owner event, verify owner, exact event and qualifying boundary. Preserve configured deduplication, reentrancy, limits and simultaneous-trigger handling. No default trigger, interval, threshold, reset or catch-up.

### C — Route and cardinality

Require the pinned producer contract to specify the actual work emitted per admitted occurrence, including grouping, exclusive alternatives and whether the result is an ordinary activation, a justified causal output, deferred independent work or a change internal to an existing atomic unit. Require an explicit mapping for any other path. Count each real operation body once. A reference, readiness predicate or verified retry adds none. Do not infer one check per profile or allocate both an immediate and an independent body for the same work. Distinct authorized downstream impacts and ticks retain their own contracts.

### D — Simultaneity and commitments

Preserve D.9.6 simultaneous ability operation and independent cooldowns. For ordinary work the executing Pal shares one SCHED-006 allowance with its own ordinary basic attack at that instant. Each other Pal and the owner have distinct allowances. A verified child or reaction follows its own rules. Missing classification cannot establish exemption. Require an explicit compatible disposition for competing ordinary work, with no silent dropping, rescheduling, extra commitment or artificial conversion into a reaction. If a profile demands incompatible ordinary successes, resolve the conflict before enabling that path. Revalidate at commitment and preserve prior outcomes.

### E — Order and allocation

Preserve SCHED-005 and the standard subsequence. For an independent 1B path require its explicit relationship to every competing category and ability, the applicable ActionPriority, Pal executor, legitimate root role and verified 1C continuation. Require a unique pinned original emission order where needed before allocation. Verify execution dependencies against the unchanged seven-component key. Apply IS-DEC-042 to covered mixed work and shared identities, IS-DEC-027/028/029 to actual immediate admissions and FIFO, and existing capacity and atomicity rules. No default fifth rank or fallback by profile traversal, ID, future outcome or RNG.

### F — Resolution and lifecycle

Keep original source, executor, owner, root lineage, target policy, applicable snapshots, generations and authorized RNG decisions. Preserve atomic batches and causal closure. Apply IS-DEC-047/048 only to actual independent impacts or periodic effect ticks in scope. A skill cooldown does not itself establish an effect tick. On owner DEATH_PENDING apply PAL-007 and CLF-012, cancel remaining unstarted Pal work as required, respect LIFE-011 for admitted reactions, retain resolved facts and apply MOD-019/020 to existing effects.

### G — Recovery and boundaries

At strict GENESIS preserve opening assignments with no pre-executed work or immediate queue entries. At the durable cut recover original trigger progress, consumed events, cooldowns, emissions, assignments, selections, outcomes, ordinary commitment evidence and exact phase or causal continuation. Verified retries reuse established results. Never recount hits, replay an owner event, charge twice, reopen a phase or rerank survivors. Apply existing fallback for inadequate evidence. No new gameplay skill, timing, rank, quota, phase, physical field or transaction boundary. Concrete producer policies and IS-AUD-019 adapters remain open.

## Explicit non-decisions and limits

This decision does not define concrete skill priorities, timer intervals, thresholds, reset/carry values, new skills, new exemptions from SCHED-006, a new Scheduler category or rank, a new seven-component key, physical fields, storage adapters, transaction boundaries, new acceptance tests, implementation behavior beyond the approved logical contract, or global CLF-016 validation. Concrete producer mappings, ambiguous cross-producer order and IS-AUD-019 physical recovery bindings remain open.

## Dependencies

IS-DEC-027, IS-DEC-028, IS-DEC-029, IS-DEC-032, IS-DEC-033, IS-DEC-034, IS-DEC-037, IS-DEC-042, IS-DEC-047, IS-DEC-048 and IS-DEC-050 remain in force. D.9.6, SCHED-005/006, PAL-007/008, LIFE-011, CLF-012 and MOD-019/020 are preserved.

## Implementation and verification status

- Documentary integration: approved and required within the CLF-016 working branch.
- Runtime implementation: not_started.
- Engine tests: not_executed.
- CLF-016 global validation: pending_validation.
