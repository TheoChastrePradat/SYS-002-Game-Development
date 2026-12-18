# SYS-002.D.13.7 — CLF-016
## IS-DEC-017 — Active generation ownership and deadline validation

- **Decision ID** `CLF-016-IS-DEC-017`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Validation » to the allocation of responsibilities and validation rules in [matrix 0.11 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/51c54a29d5d206090a857e8ac61151d51f13057f/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-generation-scopes).

## 2. Approved scope

For a replaceable deadline, resolve the active generation by combat, generator kind, exact producer identity and scheduling channel. Compare it with the generation captured by the scheduled operation. Equal numbers from different producers or channels are independent.

| Producer | Approved scope and active source |
|---|---|
| Effect or shield expiry | Use `EffectGeneration` for effect-owned expiry. For a shield with independent expiry use the shield instance and its `Generation`. Never create two expirations for one deadline. |
| Periodic effect | Use the effect instance and tick channel. An independently rescheduled channel owns its generation. Share the effect generation only if the pinned policy couples invalidation. |
| Cooldown or resource | Use the actor and exact ability, cooldown group or resource slot, including charge or channel when independently scheduled. |
| Pal attack readiness | Resolve the Pal’s own schedule and `ScheduleGeneration`. Check the cycle and operation link independently of the owner’s schedule. |
| Independent Scheduler generator | Use the scoped `OperationGenerations` entry only when the scheduling contract assigns ownership there. Otherwise its entries are projections of producer state. |

## 3. Validation

- Matching the active generation allows the remaining eligibility checks to proceed.
- A proven superseded deadline cannot execute. Reject a projection that presents it as executable.
- Missing, conflicting or ambiguous required generation evidence fails verification of that path. It cannot establish that the deadline is obsolete.
- Refreshing an effect preserves independent tick scheduling unless the pinned rules explicitly couple invalidation. Under [CP-AUD-005](../specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md), omitting obsolete physical entries must preserve counters and future order.

Keep [IS-DEC-016](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) for reference resolution. A valid operation ID alone cannot establish generation validity.

## 4. Exclusions

Counter allocation, numeric encoding, overflow, non-replaceable work and causal sibling ordering remain separate. [IS-AUD-020](../specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) remains partially resolved. No change to prior decisions, the canonical GDD v1.3.0 or the approval status of the complete InputSet, MOD-FB-005 and CLF-016. No implementation or tests authorized.
