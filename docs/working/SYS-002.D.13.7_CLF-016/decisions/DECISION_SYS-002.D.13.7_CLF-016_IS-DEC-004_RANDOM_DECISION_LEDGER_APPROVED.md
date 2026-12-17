# SYS-002.D.13.7 — CLF-016
## IS-DEC-004 — Durable Random Decision Ledger and GENESIS Cursor

**Decision ID:** CLF-016-IS-DEC-004  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Durable RNG decision-ledger separation and exact GENESIS identity/cursor binding  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-013); CLF-016-IS-PROP-001; CLF-016 data-schema draft 1.2; IS-DEC-003  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-004 without reservation within the scope defined in this record.

## 2. Approved ledger boundary

1. The durable random decision records remain in a dedicated durable RNG decision ledger, outside the immutable InputSet and outside the CombatCheckpoint body.
2. The InputSet captures the ledger identity through `CombatRandomContext.DecisionLedgerId`.
3. The GENESIS checkpoint's `RandomDecisionLedgerCursor.DecisionLedgerId` must exactly equal the InputSet's `CombatRandomContext.DecisionLedgerId`.
4. The ledger exists at GENESIS with an empty committed decision prefix.
5. At GENESIS, `LastCommittedDecisionOrdinal` is absent. No committed decision record may be implied by a default ordinal.
6. The checkpoint stores the exact ledger cursor and its integrity proof; it does not duplicate the complete or potentially unbounded decision history.
7. Each committed decision record remains durable and is persisted atomically with the transaction that consumes/commits that decision, as required by the ledger contract.
8. An ineligible probabilistic decision does not exist and consumes no RNG result or ledger record.
9. Recovery resumes from the exact committed prefix identified by the checkpoint cursor; it must not regenerate or silently skip committed decisions.

## 3. Explicit non-decisions

This decision does not:

- choose the exact integrity value/encoding for an empty GENESIS ledger prefix;
- define the complete ledger storage schema, physical persistence technology or retention duration;
- choose the global hash algorithm;
- change the canonical RNG decision-key contract, which is addressed by IS-DEC-005;
- authorize implementation or claim test execution.

The empty-prefix integrity representation remains deliberately open. No implicit empty hash, null value, zero digest or other default is selected by this decision.

## 4. Traceability

- GDD D.13.3.7 / SCHED-013 to SCHED-018: keyed RNG and deterministic replay.
- CLF-016 data-schema draft: `RandomDecisionLedgerCursor` and `CommittedRandomDecisionRecord`.
- CLF-016-IS-AUD-001 / IS-AUD-013: seed and ledger identity separation.
- CLF-016-IS-PROP-001, section 3.2.2: GENESIS cursor and external durable ledger proposal.
- IS-DEC-003: immutable `CombatSeed` and `DecisionLedgerId` captured by InputSet.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
