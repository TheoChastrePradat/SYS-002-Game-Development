# SYS-002.D.13.7 — CLF-016
## IS-DEC-003 — Combat Random Context

**Decision ID:** CLF-016-IS-DEC-003  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Immutable RNG seed and decision-ledger identity captured by InputSet  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-013); CLF-016-IS-PROP-001; IS-DEC-001  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-003 without reservation within the scope defined in this record.

## 2. Approved logical contract

The InputSet contains one `CombatRandomContext`:

~~~text
CombatRandomContext
├── CombatSeed: DeterministicSeed
└── DecisionLedgerId: OpaqueId
~~~

### 2.1 CombatSeed

1. `CombatSeed` is an immutable deterministic value, not an identifier.
2. The exact seed bytes are captured in the InputSet and preserved unchanged across retries and recovery.
3. The allowed seed length and interpretation are governed by the pinned `VersionEnvelope.RngAlgorithmVersion`.
4. Recovery must never generate or substitute a replacement seed for an existing combat.

### 2.2 DecisionLedgerId

1. `DecisionLedgerId` is a stable opaque identity for the durable RNG decision ledger associated with this `CombatId`.
2. It identifies the ledger; it is not the seed and does not identify the RNG algorithm.
3. The InputSet captures the exact `DecisionLedgerId` used by the corresponding GENESIS checkpoint.
4. The value is immutable for the lifetime of the combat.

### 2.3 Version and integrity boundary

1. `RngAlgorithmVersion` remains authoritative in the existing `VersionEnvelope`; it is not duplicated inside `CombatRandomContext`.
2. Both the exact `CombatSeed` value and `DecisionLedgerId` are included in `InputSetHash`.
3. Every recovery attempt reuses the same seed, ledger identity and pinned RNG algorithm version.

## 3. Explicit non-decisions

This decision does not:

- select the policy or entropy source used to generate a new combat seed;
- select the exact allowed byte lengths independently of `RngAlgorithmVersion`;
- define the RNG algorithm or its versioned interpretation;
- define the durable decision-ledger record schema or empty-prefix integrity representation;
- authorize implementation or test execution.

## 4. Traceability

- GDD D.13.3.7 / SCHED-013 to SCHED-018: deterministic combat input and keyed RNG reproducibility.
- CLF-016-IS-AUD-001 / IS-AUD-013: RNG seed and decision-ledger separation.
- CLF-016-IS-PROP-001, sections 3.1 and 3.2.2: InputSet and CombatRandomContext proposal.
- IS-DEC-001: existing VersionEnvelope remains the authority for `RngAlgorithmVersion`.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
