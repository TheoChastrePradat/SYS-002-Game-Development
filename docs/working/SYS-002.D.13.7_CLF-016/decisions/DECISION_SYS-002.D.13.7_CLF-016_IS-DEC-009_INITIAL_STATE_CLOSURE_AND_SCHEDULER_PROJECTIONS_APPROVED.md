# SYS-002.D.13.7 — CLF-016
## IS-DEC-009 — Initial-State Closure and Scheduler Operation Projection

**Decision ID:** CLF-016-IS-DEC-009  
**Approval date:** 18 December 2026  
**Status:** approved_without_reservation  
**Scope:** Closure-completeness of the generic initial combat state and authoritative operation-body / scheduler-reference separation  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-018); CLF-016-IS-PROP-001; CP-AUD-004; CP-AUD-005; CP-INV-020; GDD D.13.1–D.13.6; SCHED-018  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approved the proposed design principle with the explicit response: « Je valide. »

Approval is limited to the normative scope in this record. It does not ratify the complete InputSet schema or any unrelated open CLF-016 contract.

## 2. Normative decisions

### 2.1 Closure-complete initial state

1. `InputSet.InitialState` MUST be a closure-complete representation of all execution-relevant runtime state required to initialize and deterministically replay the combat.
2. Every required runtime object and dependency MUST either be represented in the initial state or be resolved through an exact immutable, typed, versioned and content-verifiable reference covered by the applicable approved dependency-root contracts.
3. Recovery and replay MUST NOT reconstruct required initial state from mutable live state, a mutable `latest` lookup or an unpinned current configuration.
4. The initial-state model MUST reuse the applicable logical contracts already established in GDD D.13.1–D.13.6. It MUST NOT introduce a competing mutable actor/action/effect/scheduler model.
5. The precise field-by-field adapters, nullability rules and mapping of every D.13.1–D.13.6 record into `InputSet.InitialState` remain subject to the continuing coherence audit.

### 2.2 Authoritative scheduled-operation bodies

1. `InputSet.InitialScheduledOperations` is the authoritative collection of complete initial `ScheduledOperation` records, using the canonical D.13.1.3 contract and canonical scheduler ordering.
2. `InputSet.InitialSchedulerState.PendingOperations` and `InputSet.InitialCausalQueue` are ordered reference projections to operation bodies in `InitialScheduledOperations`; they MUST NOT contain duplicate operation bodies.
3. Every pending-operation reference MUST resolve to exactly one operation body in `InitialScheduledOperations`. A dangling, ambiguous or multiply resolved reference invalidates the InputSet.
4. The ordinary pending-operation projection and the immediate causal-operation projection MUST be disjoint, consistently with the already approved `CP-INV-020` queue-separation invariant.
5. The canonical ordering of each projection MUST be consistent with the applicable Scheduler ordering contract. Collection insertion order, database order, filesystem order or Unity iteration order is never authoritative.
6. An empty initial causal queue is represented as an explicit empty collection, not inferred from absence.

## 3. Invariant disposition

- `IS-INV-004` is approved within the scope of closure-complete initial-state capture and immutable dependency resolution. Its field-level adapters remain subject to coherence review.
- New invariant `IS-INV-021` is approved: `InitialScheduledOperations` is the sole authoritative body collection; `PendingOperations` and `InitialCausalQueue` are ordered, disjoint reference projections whose references resolve exactly once to those bodies.

## 4. Explicit non-decisions

This decision does NOT:

- ratify the complete generic InputSet logical record or all SCHED-018 input mappings;
- approve every field, nullability rule, cardinality or adapter in `InitialState`;
- resolve the exact GENESIS scheduler phase/cursor semantics or the `PhaseState` enum discrepancy between the CP-AUD-005 recommendation and the current data-schema draft;
- approve the mode-initialization payload presence policy or MOD-FB-005;
- approve the complete InputSet hash preimage, canonicalization algorithm or cryptographic algorithm;
- finalize the CommandStream header, per-command payload envelope or initial command cursor;
- decide pre-RUNNING invalid-input lifecycle behavior;
- decide the empty GENESIS RNG-ledger integrity representation or CombatSeed generation policy;
- choose physical storage, serialization, compression or retention durations;
- authorize implementation or claim test execution.

## 5. Traceability

- `IS-AUD-018`: initial-state closure and scheduler operation projection.
- `CP-AUD-004`: transitive closure of all runtime objects required for restoration.
- `CP-AUD-005` and `CP-INV-020`: resumable Scheduler cursor and disjoint ordinary/causal queues.
- GDD D.13.1.3: canonical `ScheduledOperation` record.
- GDD D.13.2–D.13.6: existing action, damage, modifier, effect and Pal runtime contracts.
- SCHED-018: deterministic combat input and replay equivalence.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged