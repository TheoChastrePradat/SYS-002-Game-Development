# SYS-002.D.13.7 — CLF-016
## IS-DEC-006 — Immutable ModePolicy Artifact Reference and Resolution

**Decision ID:** CLF-016-IS-DEC-006  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Mandatory immutable ModePolicy artifact root and immutable resolution of the semantic policy identity/version  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-015); CLF-016-IS-PROP-001; IS-DEC-001; IS-DEC-002; MOD-FB-004  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-006 without reservation within the scope defined in this record, selecting Model A: an immutable, version-locked policy-artifact catalog/resolver.

## 2. Separate immutable root

1. InputSet MUST contain a mandatory ModePolicyArtifactRef of type ImmutableTypedPayloadReference whenever VersionEnvelope.ModePolicyId and ModePolicyVersion are required.
2. ModePolicyArtifactRef is an independent immutable root alongside ConfigurationSnapshotRef.
3. The ModePolicy root MUST NOT be silently nested in, or included as a dependency of, the configuration root merely to make it retrievable. The two roots have separate semantic authorities, version dimensions, content hashes and dependency closures.
4. The complete logical reference metadata and PayloadHash are included in InputSetHash; the mutable physical locator carried by PayloadReference is excluded.
5. The policy artifact reference is required even when the resolved policy declares ModeInitializationInputs forbidden or optional. Artifact resolution is required to interpret the policy; payload presence is a separate policy rule.

## 3. Identity and integrity

1. PayloadId identifies the exact immutable artifact instance. It MUST NOT be assumed equal to ModePolicyId, which identifies the semantic policy family.
2. PayloadType is a registered, stable discriminator for the ModePolicy artifact family.
3. PayloadSchemaVersion identifies the artifact data schema and is distinct from semantic ModePolicyVersion.
4. CanonicalizationVersion identifies the canonical representation used to verify this artifact's own PayloadHash; it is independent of the configuration artifact and InputSet canonicalization versions.
5. The resolved artifact content MUST declare ModePolicyId and ModePolicyVersion exactly equal to the corresponding InputSet.VersionEnvelope fields.
6. Where an authoritative daily/event scope pins the semantic pair, the resolved artifact MUST also match that exact pair.
7. PayloadHash verifies the exact immutable policy artifact content, including its own dependency manifest. It is independent of VersionEnvelope.ConfigurationHash.

## 4. Approved resolution model — immutable version-locked catalog

1. An immutable, version-locked policy-artifact catalog/resolver maps each exact pair (ModePolicyId, ModePolicyVersion) to exactly one ImmutableTypedPayloadReference.
2. Once a pair has been mapped, its mapping MUST NOT be repointed, overwritten or rebound to another artifact identity or hash.
3. A second artifact identity or hash presented for the same semantic pair is an integrity conflict. The conflict MUST fail closed; no mapping is selected by recency, publication order or mutable alias.
4. The authoritative daily/event scope resolves the exact semantic pair through this catalog when the scope is initialized.
5. Each combat InputSet captures the exact resolved ModePolicyArtifactRef. All combats governed by that same pinned scope use the reference selected for that scope.
6. Recovery, checkpoint restore, replay and result verification MUST use the captured reference. They MUST NOT consult a mutable current catalog, latest alias or newer policy publication to reconstruct the reference.
7. The catalog/resolver's physical storage, serialization, replication and implementation are not selected by this decision.

## 5. Compatibility with MOD-FB-004

1. This decision deliberately preserves the approved FamilyBrawlDailyConfrontation record shape in MOD-FB-004, which pins ModePolicyId / ModePolicyVersion.
2. It does not add a ModePolicyArtifactRef field to FamilyBrawlDailyConfrontation and does not amend MOD-FB-004.
3. The immutable catalog/resolver provides the unique artifact resolution for the already-pinned semantic pair; the combat InputSet captures the resulting reference.

## 6. Failure semantics

A missing, ambiguous, mutable, repointed, unsupported or hash-mismatched policy artifact reference prevents preparation/admission or recovery. The system MUST NOT substitute a newer policy, infer the artifact from current configuration or reconstruct policy content from mutable live state.

## 7. Explicit non-decisions

This decision does not:
- approve MOD-FB-005;
- approve the complete InputSet schema or all of its hash/canonicalization rules;
- define a physical catalog, database, registry, serialization or storage provider;
- choose a cryptographic hash algorithm;
- define operational retention durations, availability SLAs or replication;
- authorize implementation or claim test execution.

## 8. Traceability

- CLF-016-IS-AUD-001 / IS-AUD-015: ModePolicy artifact identity and placement.
- CLF-016-IS-PROP-001 / section 3.2.2: separate mandatory ModePolicy artifact root and daily-scope resolution.
- IS-DEC-001: authoritative InputSet identity and VersionEnvelope reuse.
- IS-DEC-002: immutable typed-payload reference and configuration-root integrity.
- MOD-FB-004: authoritative Family Brawl daily scope and pinned semantic ModePolicy identity/version.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
