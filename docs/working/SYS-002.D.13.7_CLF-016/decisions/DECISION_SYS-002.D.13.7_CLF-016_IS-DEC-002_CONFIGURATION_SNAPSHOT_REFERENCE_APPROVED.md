# SYS-002.D.13.7 — CLF-016
## IS-DEC-002 — Configuration Snapshot Reference and Integrity Closure

**Decision ID:** CLF-016-IS-DEC-002  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Logical `ConfigurationSnapshotRef` contract and deterministic dependency closure  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-012); CLF-016-IS-PROP-001; IS-DEC-001  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-002 without reservation within the scope defined in this record.

## 2. Approved contract

### 2.1 Reference type and logical fields

`InputSet.ConfigurationSnapshotRef` uses the logical `ImmutableTypedPayloadReference` shape:

~~~text
ImmutableTypedPayloadReference
├── PayloadId: OpaqueId
├── PayloadType: OpaqueId
├── PayloadSchemaVersion: VersionId
├── CanonicalizationVersion: VersionId
├── PayloadHash: HashDigest
└── PayloadReference: PayloadReference
~~~

The reference identifies the exact immutable combat-configuration artifact. It is semantically distinct from `ImmutableInputReference`, which identifies the InputSet and carries the command-stream identity.

### 2.2 Field and integrity semantics

1. `PayloadId` is the stable identity of the referenced immutable configuration artifact.
2. `PayloadType` is a stable, resolvable discriminator for the combat-configuration snapshot family.
3. `PayloadSchemaVersion` identifies the data schema of the referenced artifact. It is distinct from the semantic `VersionEnvelope.ConfigurationVersion`.
4. `CanonicalizationVersion` identifies the canonical representation used to verify this artifact's `PayloadHash`. It is independent of the InputSet integrity canonicalization version unless a separate approved contract explicitly equates them.
5. `PayloadHash` must equal `VersionEnvelope.ConfigurationHash` exactly. Equality includes the complete logical hash value, including its algorithm identifier where represented and the digest bytes.
6. `PayloadReference` must resolve the exact durable immutable content. A physical locator alone is neither artifact identity nor proof of integrity.
7. The InputSet hash binds the logical reference identity and its type/schema/canonicalization/content-hash metadata. It excludes the mutable physical storage locator in `PayloadReference`.
8. The resolved configuration content must be verified against `PayloadHash` before it is used for admission, execution or recovery.

### 2.3 Deterministic dependency closure

The configuration snapshot must be closure-complete for deterministic recovery:

- Every transitive profile, definition or other configuration dependency required to interpret and execute the combat is either embedded in the snapshot or pinned through its own immutable, typed, versioned and content-verifiable reference.
- The root snapshot's immutable content must bind the dependency identities and their exact versions/content hashes, so that its verified content determines the dependency closure.
- Recovery must not resolve a dependency through a mutable `latest`, current-publication or equivalent live lookup.
- A missing, unavailable, mutable, unversioned or hash-mismatched required dependency fails closed; no substitute is silently selected.

The exact serialization/schema of a dependency manifest is not selected by this decision.

### 2.4 Mode policy artifact boundary

The exact `ModePolicyId` / `ModePolicyVersion` artifact must be resolvable immutably and must correspond to the semantic identity/version in `VersionEnvelope`.

This decision does not choose whether the ModePolicy artifact is embedded in the configuration snapshot's dependency closure or separately pinned through its own immutable typed reference. That placement remains an explicit open decision.

## 3. Explicit non-decisions

This decision does not:

- select the physical storage technology or locator format;
- define a retention duration or operational retention guarantee;
- define the exact dependency-manifest serialization/schema;
- decide the ModePolicy artifact's placement within or outside the configuration dependency closure;
- approve MOD-FB-005 or authorize use of the reference in any mode-specific roster payload;
- choose the global cryptographic hash algorithm;
- approve the complete InputSet schema or authorize implementation/tests.

## 4. Traceability

- GDD D.13.3.7 / SCHED-018: immutable configuration inputs for deterministic replay.
- CLF-016-IS-AUD-001 / IS-AUD-012: configuration artifact closure and reference integrity.
- CLF-016-IS-PROP-001, sections 3.2.1 and 6.1: proposed reference fields and InputSetHash boundary.
- IS-DEC-001: approved VersionEnvelope semantic authority.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
