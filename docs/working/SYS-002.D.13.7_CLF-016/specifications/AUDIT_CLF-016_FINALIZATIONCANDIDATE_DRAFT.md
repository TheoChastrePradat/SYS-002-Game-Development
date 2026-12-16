# SYS-002.D.13.7 — CLF-016
## Audit 04 — FinalizationCandidate
**Audit version:** 1.0  
**Status:** owner_arbitration_complete; coherence_review_partial  
**Owner arbitration:** FC-DEC-01 to FC-DEC-09 approved without reservation  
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
| FC-AUD-001 | Candidate identity/idempotence needs a complete conflict rule | Resolved by approved FC-DEC-01 / FC-INV-009 to FC-INV-011 |
| FC-AUD-002 | Snapshot reference is by ID only | Resolved by approved FC-DEC-02 / FC-INV-012 |
| FC-AUD-003 | Semantic policy versions are incomplete/ambiguous | Resolved by approved FC-DEC-03 / FC-INV-013, FC-INV-014, FC-INV-024 and FC-INV-025 |
| FC-AUD-004 | OutcomePayload discriminator and schema constraints are underspecified | Resolved by approved FC-DEC-04 / FC-INV-015 to FC-INV-017 and FC-INV-026 to FC-INV-028 |
| FC-AUD-005 | `ResultVersionCandidate` semantics are not fully defined | Version allocation drift between candidate and final result; **resolved by approved FC-DEC-05 / FC-INV-018** |
| FC-AUD-006 | Candidate hash canonicalization and coverage are underspecified | Resolved by approved FC-DEC-06 / FC-INV-019 and FC-INV-020 |
| FC-AUD-007 | Candidate persistence and finalization cursor need one atomic boundary | Resolved by approved FC-DEC-07 / FC-INV-021 to FC-INV-023 |
| FC-AUD-008 | Candidate snapshot-hash reference is not mapped to the snapshot schema's integrity field | **Resolved by approved FC-DEC-08 / FC-INV-029:** exact copy of `TerminalStateSnapshot.PayloadHash` |
| FC-AUD-009 | Durable candidate-commit identity is not represented unambiguously | **Resolved by approved FC-DEC-09 / FC-INV-030:** `CandidateId` is the durable commit identity and idempotency key; no separate `CandidateCommitId` |
| FC-AUD-010 | Mode-specific outcome payload schema provenance is not traced | The former conflation of Molten Ruins and Blazing Cave has been corrected by an owner-approved scope clarification; approved per-mode output payload schemas are still not identified or traced to the candidate envelope. Snapshot `ModeOutcomeInputs` remains a distinct input payload |

## 4. Owner decisions and approved dispositions

### FC-DEC-01 — Identity and idempotence

**Decision: APPROVED without reservation.** Owner confirmation received. The five requirements below are accepted as normative within this audit scope.

Approved:
- At most one canonical durable candidate per `FinalizationId`.
- `CandidateId` is stable for the logical candidate.
- A retry with the same finalization, snapshot and semantic/calculation versions returns the existing candidate.
- The same candidate identity with different canonical content is an integrity conflict.
- A different candidate under the same `FinalizationId` is prohibited unless a separately approved migration/recalculation protocol exists.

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

**Decision: APPROVED without reservation.** Owner confirmation received. The requirements below are normative within this audit scope.

Approved:
- `FinalizationCandidateCommit` atomically persists the complete immutable `FinalizationCandidate`, its durable commit identity, and the durable finalization-step cursor/status marking CLF-006 step 4 as committed.
- Before transaction commit, no partial candidate is authoritative and the durable cursor/status must not indicate that step 4 is complete.
- After commit, the candidate and step-4 cursor/status are both durable; retries return the same candidate and do not repeat outcome determination.
- The operation is idempotent and fenced by the active writer epoch; a writer whose authority has expired or been superseded cannot commit.
- Candidate commit does not publish `COMBAT_FINALIZED`, set `CombatLifecycleStatus = FINALIZED`, create or expose a public `CombatResult`, trigger rewards/progression, or authorize any external side effect. Those effects remain exclusively behind `FinalCommit`.

### FC-DEC-08 — Exact snapshot-hash mapping

**Decision: APPROVED without reservation.** Owner confirmation received. The following clarification is normative.

Approved:
- `FinalizationCandidate.TerminalStateSnapshotHash` is an exact copy of `TerminalStateSnapshot.PayloadHash` from the committed snapshot identified by `TerminalStateSnapshotId`.
- The ID/hash pair pins the exact immutable snapshot consumed by candidate calculation; any mismatch blocks candidate creation or validation as an integrity failure.
- The snapshot hash is copied as-is, not recomputed under the candidate's canonicalization version. No duplicate hash field is added to `TerminalStateSnapshot`.
- The snapshot's canonicalization and concrete hash algorithm remain governed by the global integrity contract.

### FC-DEC-09 — Candidate commit identity

**Decision: APPROVED without reservation.** Owner confirmation received. The following clarification is normative.

Approved:
- `CandidateId` is both the stable identity of the logical candidate and the durable identity/idempotency key of `FinalizationCandidateCommit`.
- The atomic transaction associates that `CandidateId` with the complete immutable candidate and the durable CLF-006 step-4 cursor/status.
- A retry with the same `CandidateId` and same canonical content returns the existing candidate/commit; reuse with different canonical content is an integrity conflict.
- No separate `CandidateCommitId` field is introduced. The atomicity, active-writer-epoch fencing, and no-publication-before-`FinalCommit` requirements of FC-DEC-07 remain unchanged.

## 5. Approved invariants

FC-INV-009 to FC-INV-011 are approved as the direct invariants of FC-DEC-01. FC-INV-012 is approved as the direct invariant of FC-DEC-02. FC-INV-013, FC-INV-014, FC-INV-024 and FC-INV-025 are approved as the direct invariants of FC-DEC-03. FC-INV-015, FC-INV-016, FC-INV-017 and FC-INV-026 to FC-INV-028 are approved as the direct invariants of FC-DEC-04. FC-INV-018 is approved as the direct invariant of FC-DEC-05. FC-INV-019 and FC-INV-020 are approved as the direct invariants of FC-DEC-06. FC-INV-021 to FC-INV-023 are approved as the direct invariants of FC-DEC-07. FC-INV-029 is approved as the direct invariant of FC-DEC-08. FC-INV-030 is approved as the direct invariant of FC-DEC-09.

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
- **FC-INV-021 (APPROVED):** The complete immutable candidate, its durable commit identity, and the CLF-006 step-4 finalization cursor/status are committed atomically.
- **FC-INV-022 (APPROVED):** A committed candidate is immutable; recovery/retry returns that same candidate and never recalculates the outcome from post-snapshot runtime state.
- **FC-INV-023 (APPROVED):** Candidate existence alone cannot publish `COMBAT_FINALIZED`, set `FINALIZED`, create/expose a public result, trigger settlement/rewards/progression, or authorize any external side effect; these remain behind `FinalCommit`.
- **FC-INV-024 (APPROVED):** Semantic versions (`ModePolicyVersion`, independent `OutcomeDeterminationPolicyVersion`, `RulesetVersion`) are distinct from `CalculationProfileVersion`, which identifies the deterministic algorithmic profile.
- **FC-INV-025 (APPROVED):** Later updates to a policy or calculation profile never retroactively change the references or content of a committed candidate.
- **FC-INV-026 (APPROVED):** Every outcome payload declares an explicit `PayloadType` and immutable `PayloadSchemaVersion`.
- **FC-INV-027 (APPROVED):** Any incompatibility among payload type/schema/body, outcome kind, mode policy, or applicable policy versions blocks candidate validation.
- **FC-INV-028 (APPROVED):** Payload canonicalization is deterministic and conforms to the declared payload schema version and its mode contract.
- **FC-INV-029 (APPROVED):** `TerminalStateSnapshotHash` is exactly equal to the `PayloadHash` of the committed snapshot identified by `TerminalStateSnapshotId`; any mismatch blocks candidate creation or validation.
- **FC-INV-030 (APPROVED):** `CandidateId` is the durable identity and idempotency key of `FinalizationCandidateCommit`, atomically associated with the complete candidate and step-4 cursor/status; no separate `CandidateCommitId` is defined.
## 6. Post-integration coherence review

The checks below have been performed against the working data-schema draft 1.2 and the recoverable-execution draft 0.5. No owner-approved decision or invariant is reopened by this review.

### 6.1 Passed checks

1. **Result-version continuity — PASS.** `FinalizationCandidate.ResultVersionCandidate` and `CombatResult.ResultVersion` are both `PositiveInteger`. FC-INV-018 requires the candidate value to be copied unchanged by `FinalCommit`; CR-INV-009 preserves the result version for the downstream CLF-008 idempotency key. The semantic and structural contracts are compatible.
2. **Calculation profile — PASS.** FC-INV-013, FC-INV-014, FC-INV-024 and FC-INV-025 distinguish the deterministic algorithmic `CalculationProfileVersion` from semantic policy versions, require immutable resolution, and prohibit retroactive mutation.
3. **Finalization sequence and recovery — PASS.** The approved CLF-006 sequence determines the candidate at step 4, after the immutable snapshot at step 3 and before cancellation/cleanup at steps 5–6; `FinalCommit` remains step 7. FC-DEC-07 makes the step-4 candidate and its durable cursor atomic, idempotent and fenced. This is consistent with the recoverable-execution R06 requirement that each finalization step have stable identity, durable state and idempotent recovery.
4. **Shared integrity-policy boundary — PASS at logical-contract level.** `TerminalStateSnapshot` and `FinalizationCandidate` each declare a record-specific `CanonicalizationVersion` and a content hash (`PayloadHash` and `CandidateHash`, respectively). Both defer the concrete cryptographic algorithm to the single global integrity contract; neither introduces a competing algorithm definition. The global integrity contract and physical encoding remain pending specification and are not claimed as implemented.
5. **Snapshot hash field mapping — PASS.** FC-DEC-08 / FC-INV-029 define `FinalizationCandidate.TerminalStateSnapshotHash` as the exact copied value of `TerminalStateSnapshot.PayloadHash` for the committed snapshot identified by `TerminalStateSnapshotId`. The mapping is explicit and does not create a second hash field or recompute the snapshot hash under the candidate's canonicalization version.
6. **Durable candidate-commit identity — PASS.** FC-DEC-09 / FC-INV-030 define `CandidateId` as the durable identity and idempotency key of `FinalizationCandidateCommit`. The same atomic transaction binds it to the complete candidate and step-4 cursor/status; no separate `CandidateCommitId` is needed. This is consistent with FC-DEC-07 and the stable candidate identity in FC-DEC-01.

### 6.2 Open coherence finding

7. **Mode-specific outcome payload traceability — OPEN (FC-AUD-010).** The candidate's `OutcomePayload` is the calculated result payload. The snapshot's `ModeOutcomeInputs` is an input payload and is not interchangeable with it. The shared envelope is specified, but the approved mode contracts defining each output payload type/schema have not yet been identified and cross-checked against the candidate's `PayloadType` and `PayloadSchemaVersion`. No mode-specific body fields are invented in CLF-016.

   **Owner-approved gameplay-reference clarification (16 December 2026).** The owner confirmed that `Molten Ruins` and `Blazing Cave / Lava Behemoth` are distinct activities. The former is documented as a PvE dungeon with five successive boss stages; the latter is documented as the family-associated Lava Behemoth activity with individual attack opportunities and family-level damage ranking/rewards. The previous working label that conflated `Boss de lave (Molten Ruins)` as a multiplayer activity is rejected. This resolves the gameplay-reference conflation only; it does not establish a shared simultaneous combat instance or approve any output payload schema. See `decisions/DECISION_SYS-002.D.13.7_CLF-016_GAME_MODE_SCOPE_CLARIFICATION_APPROVED.md`. References: https://theriagames.com/legend-of-mushroom/guides/molten-ruins-dungeon ; https://theriagames.com/legend-of-mushroom/guides/dungeons ; https://theriagames.com/legend-of-mushroom/guides/family ; https://guidesbygrace.uk/blazing-cave.

FC-AUD-008 and FC-AUD-009 are resolved by owner-approved FC-DEC-08 / FC-DEC-09 and integrated invariants FC-INV-029 / FC-INV-030. FC-AUD-010 remains the sole open coherence finding. These clarifications do not revoke FC-DEC-01 to FC-DEC-07 or FC-INV-009 to FC-INV-028.

## 7. Status

- Audit findings FC-AUD-001 to FC-AUD-009: resolved by approved decisions.
- FC-AUD-010: open targeted coherence finding (mode-specific output payload traceability).
- FC-DEC-01 to FC-DEC-09: approved without reservation.
- FC-INV-009 to FC-INV-030: approved.
- Schema integration: complete for all owner-approved FC decisions and invariants in working schema draft 1.2.
- Coherence review: partially passed; final closure is pending FC-AUD-010 in section 6.2.
- Implementation: not_started.
- Tests: not_executed.