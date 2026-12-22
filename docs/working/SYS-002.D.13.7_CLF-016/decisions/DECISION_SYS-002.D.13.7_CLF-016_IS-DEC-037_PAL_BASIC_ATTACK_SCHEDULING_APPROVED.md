# CLF-016-IS-DEC-037 — Standard Pal basic attack scheduling

- **Decision ID:** CLF-016-IS-DEC-037
- **Date:** 22 December 2026
- **Status:** approved
- **Owner response:** « Validation et autorisation » to provisions A–E and full documentary integration and publication on the CLF-016 working branch.
- **Scope:** IS-AUD-020, standard automatic normal Pal attacks only.
- **Reviewed checkpoint:** `609d28b07c3b8452dd565970dd490fb1545db2fe`

## Context

D.13.6 defines independent Pal attack schedule state and an optional `ScheduledOperationId`. IS-DEC-035 verifies a scheduling link according to its declared role but leaves the standard choice between a direct check and distinct readiness work open. A direct check avoids an additional scheduled unit for derived availability. The owner selected option A.

## Approved provisions

1. **A — Direct scheduling link.** For a standard normal Pal attack, when its deadline is scheduled, `ScheduledOperationId` directly references its independent 1B `ACTION_ACTIVATION_CHECK`.
2. **B — Derived readiness.** The 1A availability verification is derived and creates no additional independent operation or durable step.
3. **C — Original binding.** Bind the check to its deployed Pal actor, local attack cycle, scheduling channel and deadline generation within the same combat. Preserve the separate owner relation and applicable deadline.
4. **D — Rescheduling.** An APS change retains the accrued progress and cycle identity. Invalidate the replaced deadline under IS-DEC-017 and IS-DEC-020.
5. **E — Recovery.** Preserve established operations and outcomes, including no selection, and their original continuation under IS-DEC-031/032/034/035. Preserve explicitly configured special mechanics and existing scheduled work. No silent splitting, recreation or renumbering on restore.

## Verification and example

At 1 attack/s, a rate doubling at 500 ms retains 50% progress. With the new rate unchanged, the remaining interval is 250 ms, so the valid deadline becomes 750 ms. The replaced 1000 ms deadline cannot execute. No duplicate attack for that cycle. Verify the same behavior across interruption and restoration. This is a reasoning example, not a Unity test.

## Boundaries

No slot or tie priority, `PAL_SKILL` emission rule, target selection, combo, cadence, new phase, physical storage encoding or transaction boundary is approved. Previous decisions remain unchanged. Other producer contracts and physical adapters remain open. Strict GENESIS is pre-execution. IS-AUD-019 and IS-AUD-020 remain open and partially resolved, respectively. CLF-016 remains `pending_validation`. Implementation `not_started`; tests `not_executed`.

## Sources

- [D.13.6.3 Pal attack schedule](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/609d28b07c3b8452dd565970dd490fb1545db2fe/docs/GDD/SYS-002_REFERENTIEL_V1.3.0/annexes/SPECIFICATIONS_DETAILLEES_D13.1_A_D13.6.md#L4955-L4969)
- [IS-DEC-035](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md)
- [Matrix §8.10](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#810-standard-pal-basic-attack-scheduling)

Publication authorized only on the CLF-016 working branch. No canonical release, merge, rebase or pull request authorized.
