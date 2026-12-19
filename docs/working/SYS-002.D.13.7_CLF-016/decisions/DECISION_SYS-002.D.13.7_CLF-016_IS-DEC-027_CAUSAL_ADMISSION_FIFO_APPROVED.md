# SYS-002.D.13.7 — CLF-016
## IS-DEC-027 — Immediate reaction identity, admission and FIFO recovery

- **Decision ID** `CLF-016-IS-DEC-027`
- **Approval date** 19 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « Oui je valide » to the [proposal and replay review in matrix 0.22 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/df90ad7e9a17b41a60d5304959e8e89a85ccbf9d/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-causal-admission-and-ordering). Approval covers one-to-one operation identity, chain-local admission order, FIFO and recovery guarantees for admitted immediate reactions.

## 2. Identity and order

1. Each admitted immediate reaction represented by one Scheduler operation uses one `OperationId` within `CombatId`. This also fulfils the draft `ReactionId` role. There is no second allocator. Keep one authoritative operation body and one causal queue reference under [IS-DEC-016](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md). Preserve the triggering event, required parent action, root and active chain links. Apply the existing trigger-specific eligibility, deduplication and reentrancy rules.
2. Within each new chain, `CausalAdmissionOrdinal` begins at 1 and advances by one per newly admitted operation. Under [IS-DEC-018](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md), the key is (`CombatId`, `CausalAdmissionOrdinal`, active chain identity). Allocate in the same commit as the triggering work, facts, admissions, queue changes and deduplication evidence. Order each atomic batch by increasing triggering event `ExecutionOrdinal`. Require a complete pinned deterministic producer order for siblings of one event. The precise comparator remains open.
3. Execute in increasing admission order. New descendants join the tail behind all earlier pending admissions. They cannot interrupt an atomic operation or AoE. Close the chain before independent work proceeds. Preserve existing continuation, death and invalidation constraints. No retrospective admission or phase reopening.

## 3. Recovery

Admission and resolution are separate commits. Retrying an already committed source or resolution reuses its durable outcome with no additional rank, operation, effect or RNG consumption. An interrupted uncommitted unit restarts from its prior durable boundary. Preserve the active chain, causal provenance, assigned ranks, exact pending order, deduplication state and next allocation together. Derive the next value only from complete verified evidence under pinned rules, otherwise store it once. Never infer it from queue length or surviving IDs. No rank reuse or renumbering. Strict GENESIS keeps an absent chain and empty causal queue.

For A(1) followed by B(2), if A admits C, the pre-commit state remains A(1), B(2) with next 3. After that commit restore B(2), C(3) with next 4. Inconsistent or unverifiable candidates follow existing recovery checks. A failed checkpoint alone cannot establish terminal abort.

## 4. Exclusions

This decision selects no same-event comparator, gameplay priority table, different reaction grouping, intra-AoE visibility, later phase numbering, physical representation, migration, capacity or overflow policy. The four-sequence limits and incident classifications in IS-DEC-024 to IS-DEC-026 do not extend to this local rank. IS-AUD-020 remains partially resolved. No global contract, implementation, acceptance test or canonical GDD change is approved.
