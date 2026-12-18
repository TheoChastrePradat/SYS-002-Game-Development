# SYS-002.D.13.7 — CLF-016
## IS-DEC-025 — Lifecycle response to sequence capacity failure

- **Decision ID** `CLF-016-IS-DEC-025`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the [lifecycle proposal in matrix 0.19 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/41f67b3560026d5446b4771aabec20e1d22967c6/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-lifecycle-response-to-capacity-failure). This clarification applies to mandatory transitions after admission when the four sequences governed by [IS-DEC-024](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) cannot satisfy required demand.

## 2. Lifecycle and recovery

- Honor existing terminal status and idempotent committed retries first. A successful FinalCommit can use the last event ordinal for `COMBAT_FINALIZED`. Consuming the last value is legal. Continue otherwise legal work with zero demand on an exhausted sequence.
- Reject a mandatory transaction that cannot fit atomically. Preserve the last durable boundary and lifecycle status. Use the existing technical availability progression `EXECUTING` → `INTERRUPTED` → `RECOVERING`. Never skip, shrink or split required work to fit.
- Verify scopes, counters, demands and pinned rules. Assess lawful recovery paths under R05, including eligible earlier checkpoints or complete replay as applicable. Preserve valid checkpoints and verified prefixes. Do not rewind for capacity or repeat identical failures without new evidence. Missing or contradictory evidence follows ordinary recovery review.
- In this specific case, complete recovery requires verifiable restoration and the ability to execute the next mandatory transition. Resume if a lawful continuation exists. A valid restored point can coexist with a blocked continuation.

## 3. Terminal restriction

Establish all five conditions before using `AbortCommit` for capacity failure:

1. A mandatory transition cannot execute within the approved capacities.
2. Its allocation demand and corresponding sequence states are verified.
3. All lawful recovery paths have been assessed.
4. Every lawful continuation demonstrably reproduces the unavoidable block and no complete verifiable continuation remains.
5. No terminal result or prior terminal abort is already durable.

Use the existing atomic and idempotent `AbortCommit` and unique technical `CombatAbortRecord` outside `DomainEventLog` under [ABR-DEC-01 to ABR-DEC-08](DECISION_SYS-002.D.13.7_CLF-016_COMBATABORTRECORD_ABR-DEC_APPROVED.md). Preserve verified recovery evidence and `LastVerifiedDurablePoint`. No `CombatResult`, finalization event, outcome, rewards, progression or restart with the same combat identity follows. An existing terminal state remains authoritative.

## 4. Exclusions

Exhaustion alone never authorizes abort. Optional inputs, pre-admission failures, incident code values, attempt evidence representation, retry limits, compensation policies, physical encoding and other numeric sequences remain outside this approval. This scoped clarification does not globally ratify R01–R07, CLF-016 or any remaining InputSet contract. See [matrix §7.7](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-lifecycle-response-to-capacity-failure).
