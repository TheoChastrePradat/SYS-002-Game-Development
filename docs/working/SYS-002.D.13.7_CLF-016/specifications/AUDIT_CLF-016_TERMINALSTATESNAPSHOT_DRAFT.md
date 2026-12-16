# SYS-002.D.13.7 — CLF-016
## Audit 03 — TerminalStateSnapshot
**Audit version:** 0.2  
**Status:** owner_decisions_approved; coherence_review_passed  
**Owner arbitration:** TSS-DEC-01 to TSS-DEC-07 approved without reservation  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Scope and baseline

This audit reviews the existing `TerminalStateSnapshot` schema in
`SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md` against the
approved Recoverable Execution model, the approved transactional boundaries,
and the existing combat lifecycle/finalization contract.

The current schema already defines:
- `TerminalStateSnapshotId`, `CombatId`, `FinalizationId`;
- `CapturedAtLogicalTimeUs`;
- `SourceEventExecutionOrdinal`, `SourceJournalHash`;
- `ModePolicyId`, `ModePolicyVersion`;
- `RulesetVersion`, `ConfigurationVersion`, `ConfigurationHash`;
- `ActorTerminalStates`, `ModeOutcomeInputs`;
- `SnapshotSchemaVersion`, `PayloadHash`, `CapturedAtUtc`.

This audit does not replace these fields. It proposes additional guarantees and
fields where the current schema is underspecified.

## 2. Architectural boundary

The snapshot is the immutable input to outcome determination. It is captured
after all causal reactions admitted for the terminal sequence have been
resolved and after required pending-death finalization, but before cancellation
of remaining independent operations and logical cleanup.

The snapshot is not a `CombatResult`, does not publish `COMBAT_FINALIZED`,
and does not authorize settlement, rewards, or progression. The
`FinalizationCandidate` remains a separate internal artifact derived only
from this snapshot and the versioned outcome policy.

## 3. Findings

| ID | Finding | Risk |
|---|---|---|
| TSS-AUD-001 | Identity/idempotence needs a conflict rule | Duplicate or divergent terminal snapshots for one finalization |
| TSS-AUD-002 | Source boundary lacks explicit commit identity/sequence | Event ordinal may be confused with transaction order |
| TSS-AUD-003 | Semantic version envelope is incomplete | Same payload can be interpreted under different outcome rules |
| TSS-AUD-004 | Actor roster completeness/canonical order is underspecified | Omitted or duplicated actors can alter outcome |
| TSS-AUD-005 | Mode payload needs a strict schema discriminator | Implicit defaults or unknown fields can alter outcome |
| TSS-AUD-006 | Hash canonicalization and coverage are underspecified | Integrity checks may disagree across implementations |
| TSS-AUD-007 | Snapshot persistence and finalization cursor need one atomic boundary | Crash can expose partial capture or repeat capture |

## 4. Owner decisions — approved

The owner explicitly confirmed all seven decisions TSS-DEC-01 through TSS-DEC-07 without reservation on 16 December 2026. They are integrated into data schema draft 0.5. The recommendations below are therefore accepted within their stated scope.

## 4A. Decision details

### TSS-DEC-01 — Identity and idempotence

Proposed:
- At most one committed `TerminalStateSnapshot` per `FinalizationId`.
- `TerminalStateSnapshotId` is stable for the logical capture.
- A retry for the same `FinalizationId` returns the committed snapshot.
- Reuse of the same identity with different canonical content is an integrity conflict.
- A different `FinalizationId` for the same `CombatId` is rejected unless a separately approved lifecycle contract explicitly permits a new finalization generation.

Decision: approved.

### TSS-DEC-02 — Durable source boundary

Add:
- `SourceCommitSequence`;
- `CaptureBoundary` with `GENESIS` or `POST_COMMIT`;
- `TerminalSnapshotCommitId`.

Retain `SourceEventExecutionOrdinal` and `SourceJournalHash`. Event execution ordinal
must never substitute for commit sequence.

Constraints:
- `GENESIS` requires no source commit sequence and identifies the empty/genesis journal boundary explicitly.
- `POST_COMMIT` requires a positive source commit sequence and an exact committed journal prefix.
- The journal hash and event ordinal must identify the exact durable prefix from which the snapshot was derived.
- The terminal snapshot commit is distinct from the source commit boundary.

Decision: approved.

### TSS-DEC-03 — Semantic version envelope

Record every version required to interpret the snapshot and calculate the
outcome, without duplicating versions already guaranteed by immutable,
content-addressed references.

Required semantic identities:
- snapshot schema version;
- mode policy ID and version;
- mode outcome payload schema version;
- ruleset version;
- configuration version and hash;
- outcome determination policy/version.

A serialization format version is required only if it is distinct from the
logical schema version. Unknown or incompatible versions block outcome
determination unless an explicitly approved compatibility/migration contract
exists.

Decision: approved.

### TSS-DEC-04 — Actor-state completeness

`ActorTerminalStates` must be a complete, unique, canonically ordered set of
all actors relevant to the mode's outcome at the capture boundary.

Constraints:
- Actor IDs are unique.
- Collection ordering is deterministic and specified.
- No outcome-relevant actor may be omitted.
- Actor life/presence states must agree with the committed domain prefix.
- Dead, removed, absent, and active states must not be conflated.
- No mutable post-snapshot runtime state may be consulted for outcome calculation.
- Mode-specific actor fields remain owned by the relevant mode contract, not invented by the shared engine.

Decision: approved.

### TSS-DEC-05 — Strictly discriminated mode inputs

Represent `ModeOutcomeInputs` as a versioned discriminated payload containing:
- `ModePolicyId`;
- `ModePolicyVersion`;
- `PayloadSchemaVersion`;
- `PayloadType`;
- `Payload`.

Each mode policy defines required fields, constraints, canonicalization,
unknown-field handling, and missing-field behavior. No implicit default may
change the result. Unknown or incompatible payload types/versions block
outcome determination.

Decision: approved.

### TSS-DEC-06 — Canonical integrity

Add `CanonicalizationVersion` to the integrity envelope.

The hash must cover the complete outcome-relevant snapshot payload and its
semantic version identities using a deterministic canonical encoding.
Collections must have defined ordering; null/missing distinctions must be
explicit; the hash field itself must be excluded from its own input.
Verification is mandatory before the snapshot is consumed.

Audit-only timestamps and diagnostic metadata must not affect gameplay outcome.
The algorithm identifier/format must be explicit or inherited from a single
approved global integrity contract; do not create a conflicting duplicate.

Decision: approved.

### TSS-DEC-07 — Atomic snapshot commit

`TerminalSnapshotCommit` atomically persists:
1. the immutable snapshot payload;
2. `TerminalSnapshotCommitId`;
3. its source journal/commit boundary reference;
4. the durable finalization-step cursor/status that records snapshot capture.

Before commit, no partial snapshot is authoritative. After commit, a retry
returns the existing snapshot and does not capture a second one. The commit
must be idempotent and fenced by the active writer epoch.

Decision: approved.

## 5. Proposed invariants

The following invariants were approved together with TSS-DEC-01 through TSS-DEC-07 and are integrated in schema draft 0.5.

- **TSS-INV-009:** A committed snapshot is unique per `FinalizationId`.
- **TSS-INV-010:** Repeated capture requests for a committed `FinalizationId` return the same snapshot identity and content hash.
- **TSS-INV-011:** A content mismatch for an existing `FinalizationId` is an integrity conflict and cannot overwrite the snapshot.
- **TSS-INV-012:** Source commit sequence, capture boundary, event execution ordinal, and journal hash describe one exact durable source prefix.
- **TSS-INV-013:** `GENESIS` and `POST_COMMIT` satisfy mutually exclusive nullability and sequence constraints.
- **TSS-INV-014:** All semantic versions required for interpretation and outcome determination are present and immutable.
- **TSS-INV-015:** Actor terminal states are complete, unique, canonically ordered, and consistent with the source prefix.
- **TSS-INV-016:** Mode outcome inputs conform exactly to the declared mode policy and payload schema.
- **TSS-INV-017:** Missing, unknown, or incompatible outcome inputs never receive implicit defaults.
- **TSS-INV-018:** Payload hash verification succeeds before any outcome consumer reads the snapshot.
- **TSS-INV-019:** Snapshot payload hash is computed from a canonical representation with an explicit canonicalization version.
- **TSS-INV-020:** Snapshot persistence and the finalization capture cursor are committed atomically.
- **TSS-INV-021:** A committed snapshot is immutable and is never replaced by a later runtime state.
- **TSS-INV-022:** The snapshot alone cannot publish a result, finalized event, settlement, reward, or progression update.
- **TSS-INV-023:** Outcome determination reads only the committed snapshot and the exact versioned policy it references.

## 6. Coherence review

The schema-level review was performed against the approved CLF-006 decision in
`DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md`, section 5, and the approved
cross-engine contracts. Results:

1. **CLF-006 ordering — passed.** The exact seven-step sequence is explicitly
   approved: causal reactions; pending deaths; terminal snapshot; outcome
   determination; cancellation of unstarted independent operations; logical
   cleanup; `COMBAT_FINALIZED` followed by journal freeze and final hash.
2. **Hash policy — schema coherence passed; algorithm remains open.** The
   schema pins canonicalization version and hash coverage without selecting an
   algorithm or duplicating a global integrity contract.
3. **Mode policy references — passed at schema level.** Semantic versions must
   resolve to immutable artifacts. Mode-specific payload contracts remain
   external to the shared schema.
4. **Actor roster — passed at schema level.** The roster is sourced from the
   authoritative combat participant set and filtered by the outcome-relevant
   actor policy of the selected mode. No mode-specific fields are invented.
5. **Finalization cursor — passed at contract level.** Snapshot payload,
   commit identity, source boundary and durable finalization cursor share one
   logical atomic commit; no storage technology is prescribed.

The snapshot schema is coherent with the existing `FinalizationCandidate`
shape: the candidate references the same `CombatId`, `FinalizationId` and
immutable `TerminalStateSnapshotId`; the mode policy and ruleset versions are
carried into the candidate. `CalculationProfileVersion` remains distinct
from the semantic mode policy version. No change to the candidate schema is
made during this audit.

The global hash algorithm, mode-specific payload definitions, and physical
storage/fencing strategy remain explicit downstream specifications, not
blockers to logical schema coherence.

## 7. Status

- Audit findings: documented.
- TSS-DEC-01 to TSS-DEC-07: approved without reservation and integrated.
- TSS-INV-009 to TSS-INV-023: approved and integrated.
- Schema integration: complete in data schema draft 0.5.
- Coherence review: passed at logical schema level; implementation-level choices remain open.
- Implementation: not_started.
- Tests: not_executed.
