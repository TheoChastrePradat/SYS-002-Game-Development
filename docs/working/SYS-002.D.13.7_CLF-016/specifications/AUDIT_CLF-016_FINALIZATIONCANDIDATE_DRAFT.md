# SYS-002.D.13.7 — CLF-016
## Audit 04 — FinalizationCandidate
**Audit version:** 0.7  
**Status:** owner_arbitration_in_progress  
**Owner arbitration:** FC-DEC-01 to FC-DEC-06 approved; FC-DEC-07 pending  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Scope and baseline

This audit reviews `FinalizationCandidate` against the approved `CLF-006` sequence, the approved `TerminalStateSnapshot` draft 0.5, and `CLF-016-R06`'s recoverable finalization boundary.

The current schema defines:
- `CandidateId`, `CombatId`, `FinalizationId`;
- `TerminalStateSnapshotId`;
- `OutcomeKind`, `ModePolicyId`, `ModePolicyVersion`, `RulesetVersion`;
- `ResultVersionCandidate`, `OutcomePayload`, `CalculationProfileVersion`;
- `CandidateHash`, `CreatedAtUtc`.

The current invariants FC-INV-001 to FC-INV-008 already establish same-combat/finalization linkage, prohibit `ABORTED`, restrict calculation to the referenced snapshot and explicit versions, require immutability/idempotence for a durable candidate, prohibit public/settlement exposure, and preserve the candidate result version at final commit.

## 2. Architectural boundary

Under approved CLF-006, the outcome is determined at step 4 exclusively from the immutable `TerminalStateSnapshot` captured at step 3. Cancellation of unstarted independent operations and logical cleanup occur later at steps 5 and 6. The candidate must therefore be fully determined from the committed snapshot and pinned semantic/calculation versions; it must not read mutable runtime state after capture.

`FinalizationCandidate` is durable internal state, not a public result. It cannot authorize `COMBAT_FINALIZED`, `FINALIZED`, settlement, rewards, progression, or external side effects. Publication occurs only through the approved `FinalCommit` boundary.

## 3. Findings

| ID | Finding | Risk |
|---|---|---|
| FC-AUD-001 | Candidate identity/idempotence needs a complete conflict rule | Duplicate or divergent provisional outcomes |
| FC-AUD-002 | Snapshot reference is by ID only | Candidate may not independently prove which immutable snapshot content it consumed |
| FC-AUD-003 | Semantic policy versions are incomplete/ambiguous | Same snapshot may be evaluated under different outcome semantics |
| FC-AUD-004 | OutcomePayload discriminator and schema constraints are underspecified | Ambiguous payload interpretation or implicit defaults |
| FC-AUD-005 | `ResultVersionCandidate` semantics are not fully defined | Version allocation drift between candidate and final result; **resolved by approved FC-DEC-05 / FC-INV-018** |
| FC-AUD-006 | Candidate hash canonicalization and coverage are underspecified | Inconsistent integrity verification |
| FC-AUD-007 | Candidate persistence and finalization cursor need one atomic boundary | Crash can repeat or skip outcome determination |

## 4. Owner decisions proposed

### FC-DEC-01 — Identity and idempotence

**Decision: APPROVED without reservation.** Owner confirmation received. The five requirements below are accepted as normative within this audit scope.

Approved:
- At most one canonical durable candidate per `FinalizationId`.
- `CandidateId` is stable for the logical candidate.
- A retry with the same finalization, snapshot and semantic/calculation versions returns the existing candidate.
- The same candidate identity with different canonical content is an integrity conflict.
- A different candidate under the same `FinalizationId` is prohibited unless a separately approved migration/recalculation protocol exists.

Recommendation: accept.

### FC-DEC-02 — Exact snapshot pin

**Decision: APPROVED without reservation.** Owner confirmation received. The following requirements are accepted as normative within this audit scope.

Approved:
- Retain `TerminalStateSnapshotId` and add `TerminalStateSnapshotHash` copied from the committed snapshot.
- Candidate creation verifies the snapshot hash against the committed snapshot before calculation.
- The ID/hash pair pins the exact immutable input consumed by the candidate.
- The candidate cannot be rebound to another snapshot or to a later runtime state.

The cryptographic algorithm and canonicalization rules remain governed by the global integrity contract; this decision does not select or redefine them.

### FC-DEC-03 — Semantic and calculation version envelope

**Decision: APPROVED without reservation.** Owner confirmation received. The following requirements are accepted as normative within this audit scope.

Approved:
- Retain `ModePolicyId`, `ModePolicyVersion`, and `RulesetVersion`.
- Include `OutcomeDeterminationPolicyVersion` only when outcome determination is versioned independently from `ModePolicyVersion`.
- Preserve configuration and other version identities already contained in the pinned snapshot through `TerminalStateSnapshotId` + `TerminalStateSnapshotHash`; do not duplicate them in the candidate.
- `CalculationProfileVersion` identifies the deterministic calculation profile/algorithm and is distinct from all semantic policy versions.
- All references resolve to immutable versions. Unknown, unavailable, or incompatible versions block candidate calculation unless an explicitly approved, versioned compatibility/migration contract exists.
- Later policy/profile updates never mutate the version references or content of a committed candidate.

### FC-DEC-04 — Strict outcome payload

**Decision: APPROVED without reservation.** Owner confirmation received. The following requirements are accepted as normative within this audit scope.

Approved:
- `OutcomePayload` is a strictly discriminated, versioned typed payload with explicit `PayloadType`, `PayloadSchemaVersion`, and `PayloadBody`.
- The payload discriminator and schema must be consistent with `OutcomeKind`, `ModePolicyId`, `ModePolicyVersion`, and `OutcomeDeterminationPolicyVersion` when present.
- Each mode contract defines required fields, allowed types, validation constraints, canonicalization rules, and behavior for unknown or missing fields.
- A missing required field, unknown/incompatible field, or invalid discriminator/schema relationship blocks candidate validation; no implicit default may alter the outcome.
- `ABORTED` remains exclusively a lifecycle status and is forbidden as `OutcomeKind`.

### FC-DEC-05 — ResultVersionCandidate semantics

**Decision: APPROVED without reservation.** Owner confirmation received. The following requirements are accepted as normative within this audit scope.

Approved:
- `ResultVersionCandidate` is the exact `ResultVersion` value proposed for the eventual `CombatResult`; it is neither the `FinalizationCandidate` schema version nor a calculation/recovery attempt counter.
- The value is fixed and immutable when the canonical candidate is committed by `CandidateCommit`.
- `FinalCommit` copies the value unchanged into `CombatResult.ResultVersion`.
- Recovery, retry, or repeated processing cannot increment or otherwise alter the value.
- No public result-version allocation, publication, or external side effect occurs before `FinalCommit`.

### FC-DEC-06 — Canonical integrity

**Decision: APPROVED without reservation.** Owner confirmation received. The following requirements are accepted as normative within this audit scope.

Approved:
- Add immutable, resolvable `CanonicalizationVersion` to the candidate.
- `CandidateHash` covers `CanonicalizationVersion`, candidate identity (`CandidateId`, `CombatId`, `FinalizationId`), exact snapshot identity and hash, `OutcomeKind`, the complete typed `OutcomePayload`, all applicable semantic policy versions, `RulesetVersion`, `CalculationProfileVersion`, and `ResultVersionCandidate`.
- `CandidateHash` itself is excluded from its own preimage. Audit-only `CreatedAtUtc` is excluded because it does not determine the candidate outcome.
- Canonical representation is deterministic and selected by the declared `CanonicalizationVersion`.
- Verification is mandatory before `FinalCommit` consumes the candidate; any mismatch blocks finalization as an integrity failure.
- The concrete cryptographic hash algorithm is inherited from the single global integrity contract or explicitly identified there; this decision does not select or redefine an algorithm.

### FC-DEC-07 — Atomic candidate commit and visibility

`FinalizationCandidateCommit` atomically persists the immutable candidate, its commit identity, and the durable finalization-step cursor/status for CLF-006 step 4. Before commit, no partial candidate is authoritative. After commit, retries return the same candidate. Candidate persistence does not publish `COMBAT_FINALIZED`, set `FINALIZED`, or authorize external side effects. The commit is idempotent and fenced by the active writer epoch.

Recommendation: accept.

## 5. Proposed invariants

FC-INV-009 to FC-INV-011 are approved as the direct invariants of FC-DEC-01. FC-INV-012 is approved as the direct invariant of FC-DEC-02. FC-INV-013, FC-INV-014, FC-INV-024 and FC-INV-025 are approved as the direct invariants of FC-DEC-03. FC-INV-015, FC-INV-016, FC-INV-017 and FC-INV-026 to FC-INV-028 are approved as the direct invariants of FC-DEC-04. FC-INV-018 is approved as the direct invariant of FC-DEC-05. FC-INV-019 and FC-INV-020 are approved as the direct invariants of FC-DEC-06. FC-INV-021 to FC-INV-023 remain proposed and are not ratified until their respective owner decisions are accepted.

- **FC-INV-009 (APPROVED):** At most one canonical durable candidate exists per `FinalizationId`.
- **FC-INV-010 (APPROVED):** A retry with the same finalization, snapshot and version envelope returns the same candidate identity and hash.
- **FC-INV-011 (APPROVED):** Reuse of a candidate identity with different canonical content is an integrity conflict and cannot overwrite the candidate.
- **FC-INV-012 (APPROVED):** Candidate creation references the exact committed `TerminalStateSnapshotId` and matching `TerminalStateSnapshotHash`.
- **FC-INV-013 (APPROVED):** Candidate calculation reads only the committed snapshot and the exact immutable semantic/calculation versions it references.
- **FC-INV-014 (APPROVED):** Unknown or incompatible semantic/calculation versions block candidate calculation, unless an explicitly approved, versioned compatibility/migration contract applies.
- **FC-INV-015 (APPROVED):** Outcome payload discriminator, schema and body conform exactly to the selected mode and outcome kind and applicable policy versions.
- **FC-INV-016 (APPROVED):** Missing or unknown outcome fields never receive implicit defaults that alter the result; missing required or incompatible fields block validation.
- **FC-INV-017 (APPROVED):** `ABORTED` is never a candidate `OutcomeKind` and remains exclusively a lifecycle status.
- **FC-INV-018 (APPROVED):** `ResultVersionCandidate` is fixed and immutable at `CandidateCommit`, is the exact proposed `CombatResult.ResultVersion`, and is copied unchanged by `FinalCommit`; recovery/retry cannot increment it, and no public result-version allocation or external side effect occurs before `FinalCommit`.
- **FC-INV-019 (APPROVED):** Candidate hash uses a deterministic canonical representation identified by the immutable, resolvable `CanonicalizationVersion`; the version is included in the hash preimage.
- **FC-INV-020 (APPROVED):** Candidate hash verification succeeds before `FinalCommit` consumes the candidate; any mismatch blocks finalization as an integrity failure.
- **FC-INV-021:** Candidate persistence and the CLF-006 step-4 finalization cursor are committed atomically.
- **FC-INV-022:** A committed candidate is immutable and is never recalculated from post-snapshot runtime state.
- **FC-INV-023:** Candidate existence alone cannot publish a result, terminal event, settlement, reward, progression update, or external side effect.
- **FC-INV-024 (APPROVED):** Semantic versions (`ModePolicyVersion`, independent `OutcomeDeterminationPolicyVersion`, `RulesetVersion`) are distinct from `CalculationProfileVersion`, which identifies the deterministic algorithmic profile.
- **FC-INV-025 (APPROVED):** Later updates to a policy or calculation profile never retroactively change the references or content of a committed candidate.
- **FC-INV-026 (APPROVED):** Every outcome payload declares an explicit `PayloadType` and immutable `PayloadSchemaVersion`.
- **FC-INV-027 (APPROVED):** Any incompatibility among payload type/schema/body, outcome kind, mode policy, or applicable policy versions blocks candidate validation.
- **FC-INV-028 (APPROVED):** Payload canonicalization is deterministic and conforms to the declared payload schema version and its mode contract.

## 6. Open coherence checks

Before schema integration:
1. Verify structural consistency between `FinalizationCandidate.ResultVersionCandidate`, `CombatResult.ResultVersion`, and the `FinalCommit` copy contract; FC-DEC-05 has approved the semantic meaning, while cross-schema coherence remains to be checked.
2. Verify whether `OutcomePayload` fields are already defined by any approved mode contracts; do not invent mode-specific fields.
3. Confirm that `CalculationProfileVersion` identifies deterministic calculation semantics and can be resolved immutably.
4. Confirm the candidate commit boundary is compatible with CLF-006 step 4 and `CLF-016-R06` recovery.
5. Ensure the candidate hash uses the same canonicalization/integrity policy as `TerminalStateSnapshot` without duplicating an algorithm definition.

## 7. Status

- Audit findings: documented.
- FC-DEC-01 to FC-DEC-06: approved without reservation.
- FC-DEC-07: proposed; owner arbitration pending.
- FC-INV-009 to FC-INV-020 and FC-INV-024 to FC-INV-028: approved.
- FC-INV-021 to FC-INV-023: proposed; not ratified.
- Schema integration: partial; approved decisions FC-DEC-01 to FC-DEC-05 are reflected in the working schema draft; coherence review remains pending.
- Coherence review: pending.
- Implementation: not_started.
- Tests: not_executed.