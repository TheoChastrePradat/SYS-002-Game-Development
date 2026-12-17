# SYS-002.D.13.7 — CLF-016
## IS-DEC-005 — Canonical RNG Decision-Key Identity and Idempotency

**Decision ID:** CLF-016-IS-DEC-005  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Canonical RNG decision-key reuse, identity separation and deterministic idempotency  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-014); CLF-016-IS-PROP-001; GDD D.13.3; IS-DEC-003; IS-DEC-004  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-005 without reservation within the scope defined in this record.

## 2. Canonical decision key

1. The durable ledger's `CommittedRandomDecisionRecord.DecisionKey` reuses the canonical GDD type `CombatRandomDecisionKey`.
2. CLF-016 must not introduce an independent competing `StableDecisionKey` model.
3. The canonical key retains the GDD fields and semantics:

~~~text
CombatRandomDecisionKey
├── CombatSeed
├── RngAlgorithmVersion
├── ActionId
├── ImpactId?
├── TriggerEventId?
├── DecisionKind
├── DecisionOrdinal
└── TargetActorId?
~~~

4. The key identifies a logical probabilistic decision. Its construction is based on stable gameplay causality, not logging level, callback count, Unity iteration order or a global mutable draw index.

## 3. Identity and ordinal separation

The following values have distinct responsibilities and must not be conflated:

| Value | Responsibility |
|---|---|
| `DecisionKey` | Identifies the logical RNG decision and its deterministic outcome. |
| `DecisionId` | Identifies the durable committed decision record. |
| `DecisionOrdinal` | Distinguishes logical decisions within the canonical decision-key contract. |
| `DecisionLedgerOrdinal` | Orders committed records within one durable `DecisionLedgerId`. |

## 4. Idempotency and uniqueness

1. One logical `DecisionKey` maps idempotently to one durable `DecisionId` and one committed result.
2. Re-evaluating the same key returns the already committed result; it does not create a second decision record or a new random outcome.
3. Reusing the same key with conflicting record content or result is an integrity conflict. It must not overwrite the existing record or silently select one result.
4. `DecisionOrdinal` allocation is deterministic within its declared scope and independent of diagnostics, callback order and Unity iteration.
5. No global mutable draw counter/index may act as an alternative source of decision identity.
6. An ineligible decision does not exist and therefore has no `DecisionKey`, `DecisionId`, ledger ordinal or RNG result.

## 5. Explicit non-decisions

This decision does not:

- redefine the canonical `CombatRandomDecisionKey` field semantics already specified by GDD D.13.3;
- choose the global RNG algorithm or cryptographic hash algorithm;
- define the exact storage representation of the decision ledger;
- choose the empty GENESIS ledger-prefix integrity value;
- authorize implementation or claim test execution.

## 6. Traceability

- GDD D.13.3, section 11: canonical `CombatRandomDecisionKey`, eligibility and same-seed/same-key/same-outcome semantics.
- GDD D.13.3.7 / SCHED-013 to SCHED-018: deterministic replay and RNG identity.
- CLF-016 data-schema draft: `CommittedRandomDecisionRecord`.
- CLF-016-IS-AUD-001 / IS-AUD-014: `StableDecisionKey` / `CombatRandomDecisionKey` type mismatch.
- IS-DEC-003 and IS-DEC-004: immutable random context and durable ledger boundary.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
