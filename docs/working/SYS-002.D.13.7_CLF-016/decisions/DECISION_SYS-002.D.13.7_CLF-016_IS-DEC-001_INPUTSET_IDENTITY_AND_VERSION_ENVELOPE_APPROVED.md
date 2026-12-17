# SYS-002.D.13.7 — CLF-016
## IS-DEC-001 — InputSet Identity and Version Envelope

**Decision ID:** CLF-016-IS-DEC-001  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Generic immutable InputSet identity and version-envelope reuse  
**Dependencies:** CLF-016-IS-AUD-001; CLF-016-IS-PROP-001; CP-AUD-002; SCHED-018  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves the three decisions in this record without reservation.

This approval is deliberately limited to InputSet identity, CombatId reuse and VersionEnvelope reuse/equality. It does not approve the complete InputSet schema or any remaining field-level proposal.

## 2. Approved decisions

### 2.1 InputSetId

1. `InputSetId` is a required `OpaqueId`.
2. It identifies one immutable InputSet and does not change after creation.
3. It is unique within its declared identity namespace.
4. Repeating the same identity with the same canonical content is idempotent and resolves to the existing immutable InputSet.
5. Reusing the same identity with different canonical content is an integrity conflict; the existing content must not be overwritten or silently replaced.
6. Exactly one immutable InputSet is authoritative for a given `CombatId`.

### 2.2 CombatId

1. The InputSet reuses the existing logical type `CombatId`.
2. `CombatId` identifies the exact runtime combat instance and remains stable for its lifetime.
3. No competing `CombatInstanceId` alias or second combat-instance identity is introduced.
4. The InputSet and its GENESIS checkpoint must identify the same combat instance.

### 2.3 VersionEnvelope

1. The InputSet reuses the existing CLF-016 `VersionEnvelope`; no competing InputSet-specific envelope is introduced.
2. Its existing fields remain the authorities for engine, mode policy, outcome-determination policy when present, ruleset, configuration, event ordering and RNG semantics.
3. The semantic version fields in the InputSet and its CombatCheckpoint must match exactly:
   - `EngineVersion`;
   - `ModePolicyId`;
   - `ModePolicyVersion`;
   - `OutcomeDeterminationPolicyVersion`, including matching presence/absence;
   - `RulesetVersion`;
   - `ConfigurationVersion`;
   - `ConfigurationHash`;
   - `EventOrderingPolicyVersion`;
   - `RngAlgorithmVersion`.
4. `VersionEnvelope.SchemaVersion` is record-local. In the InputSet it identifies the InputSet schema; in the CombatCheckpoint it identifies the CombatCheckpoint schema. These schema versions are independent and are not required to be equal.
5. The InputSet schema version exposed by `DeterministicInputReference.InputSetSchemaVersion` must identify the referenced InputSet schema; the detailed field mapping remains part of the schema integration review.

## 3. Explicit non-decisions

This decision does not approve:

- the complete InputSet logical schema or its initial-state coverage;
- `ConfigurationSnapshotRef` or the immutable configuration artifact contract;
- `CombatRandomContext`, seed representation or RNG decision-ledger details;
- the common immutable typed-payload reference or typed-payload envelope;
- `ModeInitializationInputs`, its cardinality/presence policy or MOD-FB-005;
- the command-stream envelope, command schemas or hash/canonicalization algorithm;
- the complete InputSet hash preimage or physical storage representation;
- GENESIS lifecycle mapping or the disposition of invalid inputs before RUNNING;
- implementation or test execution.

## 4. Traceability

- GDD D.13.3.7 / SCHED-018: deterministic initial inputs and replay equivalence.
- CLF-016 data-schema draft: `CombatCheckpoint`, `DeterministicInputReference` and `VersionEnvelope`.
- CP-AUD-002: immutable genesis input requirement.
- CLF-016-IS-AUD-001: findings on the missing InputSet record and version dimensions.
- CLF-016-IS-PROP-001: proposed logical InputSet contract.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
