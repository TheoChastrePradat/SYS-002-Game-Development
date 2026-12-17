# SYS-002.D.13.7 — CLF-016
## IS-DEC-008 — No-Dangling-Reference Artifact Retention Guarantee

**Decision ID:** CLF-016-IS-DEC-008  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Logical durability and retention invariant for immutable artifacts and their transitive dependency closures  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-017); CLF-016-IS-PROP-001; IS-DEC-002; IS-DEC-006; IS-DEC-007; CLF-016 recovery records  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-008 without reservation within the scope defined in this record.

## 2. Normative no-dangling-reference invariant

1. Every immutable root artifact and every artifact in its recursively verified dependency closure MUST remain durably retrievable and verifiable for at least as long as any retained durable record that references or depends on it remains within its recovery, replay, result-verification or audit-retention period.
2. An artifact MUST NOT be deleted or garbage-collected while it is reachable, directly or transitively, from any retained root or record that requires it.
3. This guarantee applies, as relevant, to InputSet, authoritative daily/event scopes, CombatCheckpoint, TerminalStateSnapshot, FinalizationCandidate, CombatResult and every other retained durable record whose interpretation, restoration, replay or verification depends on the artifact.
4. Expiration or deletion of one parent record does not permit deletion of an artifact while another retained root or record still reaches it.
5. Garbage collection is permitted only after the retention policy has established that no retained root or record references the artifact directly or transitively.
6. The ModePolicyArtifactRef and its complete dependency closure MUST remain available for the lifetime of the authoritative daily/event scope and all retained combat records/results that require that policy for interpretation or verification.
7. A missing artifact fails closed even when its expected hash is known. The system MUST NOT substitute a newer configuration/policy, resolve a mutable current alias or reconstruct required content from mutable live state.

## 3. Retention relationship

Artifact retention follows reachability from retained durable roots, not merely the lifetime of the record that first created or uploaded the artifact. The no-dangling guarantee is therefore transitive and shared-reference aware.

The logical guarantee does not require that all artifacts use one physical storage system. It requires that every required artifact remain retrievable and verifiable through its declared immutable identity and integrity metadata.

## 4. Explicit operational non-decisions

This decision establishes the logical minimum only. It does not set:
- numeric retention durations or legal/compliance retention periods;
- archive tiers, storage classes or cold-storage policy;
- replication factor, geographic distribution or backup frequency;
- recovery-point or recovery-time objectives;
- availability/durability SLAs;
- physical garbage-collection algorithm, scheduling or implementation;
- cryptographic hash algorithm or serialization format.

Those operational choices must be specified separately without weakening the no-dangling-reference invariant.

## 5. Explicit non-decisions

This decision does not:
- approve the complete InputSet schema or the full CLF-016 contract;
- approve MOD-FB-005;
- authorize implementation or claim test execution.

## 6. Traceability

- CLF-016-IS-AUD-001 / IS-AUD-017: artifact retention and no-dangling-reference guarantee.
- CLF-016-IS-PROP-001: immutable configuration and ModePolicy roots and their dependency closures.
- IS-DEC-002: immutable typed artifact reference and closure completeness.
- IS-DEC-006: mandatory separately pinned ModePolicy artifact.
- IS-DEC-007: recursive dependency manifest and closure verification.
- CLF-016 recovery contracts: checkpoint, snapshot, candidate and result durability.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
