# SYS-002.D.13.7 — CLF-016
## IS-DEC-007 — Immutable Dependency Manifest and Recursive Closure

**Decision ID:** CLF-016-IS-DEC-007  
**Approval date:** 17 December 2026  
**Status:** approved_without_reservation  
**Scope:** Logical dependency-manifest schema, canonical direct-dependency ordering and recursive immutable dependency verification  
**Dependencies:** CLF-016-IS-AUD-001 (IS-AUD-016); CLF-016-IS-PROP-001; IS-DEC-002; IS-DEC-006  
**Implementation:** not_started  
**Tests:** not_executed

## 1. Owner approval

The owner approves IS-DEC-007 without reservation within the scope defined in this record.

## 2. Logical manifest schema

Each immutable typed root artifact with external dependencies MUST carry an embedded ImmutableDependencyManifest containing its required direct dependencies:

~~~text
ImmutableDependencyManifest
└── DirectDependencies: OrderedCollection<ImmutableArtifactDependency>
    └── ImmutableArtifactDependency
        ├── DependencyKey: OpaqueId
        ├── PayloadId: OpaqueId
        ├── PayloadType: OpaqueId
        ├── PayloadSchemaVersion: VersionId
        ├── CanonicalizationVersion: VersionId
        └── PayloadHash: HashDigest
~~~

An artifact with no external dependencies MUST carry an explicit empty DirectDependencies collection.

## 3. Normative manifest rules

1. Each entry identifies exactly one required direct dependency.
2. DependencyKey is a stable identifier for the dependency role/slot, is unique within the containing artifact and is assigned deterministically by that artifact's schema.
3. Entries MUST be ordered canonically by the canonical byte representation of DependencyKey. Dictionary, filesystem, database, serialization insertion or Unity iteration order is never authoritative.
4. The manifest contains logical artifact identity and integrity metadata, not physical storage locators. A resolver may change a physical location only if it returns content matching the exact declared identity, type, schema, canonicalization and hash.
5. The manifest is part of the containing artifact's canonical payload and is covered by that artifact's PayloadHash.
6. The manifest's structural schema is covered by the containing artifact's PayloadSchemaVersion. This decision does not introduce an independent manifest schema version.
7. Each dependency artifact carries its own manifest when it has further external dependencies. The transitive closure is verified recursively: the root hash binds its direct dependency hashes, and each child hash binds its own direct dependency hashes.
8. The dependency graph MUST be acyclic.
9. Missing, unresolved, mutable, unversioned, unsupported, cyclic or hash-mismatched required dependencies fail closed.
10. No dependency required for deterministic execution may be fetched through latest, current publication, mutable aliases or any other unpinned lookup.
11. Shared immutable dependencies may be referenced by multiple roots. Every occurrence MUST resolve to the same exact logical artifact identity and hash; conflicting content under one identity is an integrity failure.
12. ConfigurationSnapshotRef and ModePolicyArtifactRef remain independent roots with independent manifests and closures. Their combined execution dependency closure is the union of both recursive closures and any other separately pinned execution roots. The ModePolicy root is not silently nested inside the configuration root.

## 4. Integrity and verification boundary

The root artifact's content hash binds its direct dependency identities and hashes through the embedded manifest. Recursive verification establishes the complete transitive closure before admission or recovery. A valid root hash alone does not excuse a missing or unverifiable dependency.

This is a logical contract. It does not select JSON, binary encoding, database schema, content-addressing algorithm, cryptographic hash function, physical artifact registry or resolver technology.

## 5. Explicit non-decisions

This decision does not:
- approve the complete InputSet schema or its complete hash preimage;
- approve MOD-FB-005 or any mode-specific roster schema;
- define physical storage, resolver implementation, serialization or migration;
- choose a cryptographic algorithm;
- define operational retention durations or availability SLAs (covered logically, without operational calibration, by IS-DEC-008);
- authorize implementation or claim test execution.

## 6. Traceability

- CLF-016-IS-AUD-001 / IS-AUD-016: dependency-manifest schema and recursive closure.
- CLF-016-IS-PROP-001 / section 8.3: proposed immutable dependency manifest.
- IS-DEC-002: configuration snapshot closure completeness and typed immutable reference.
- IS-DEC-006: independent ModePolicy artifact root.

**Implementation:** not_started  
**Tests:** not_executed  
**Canonical GDD v1.3.0:** unchanged  
**Branch main:** unchanged
