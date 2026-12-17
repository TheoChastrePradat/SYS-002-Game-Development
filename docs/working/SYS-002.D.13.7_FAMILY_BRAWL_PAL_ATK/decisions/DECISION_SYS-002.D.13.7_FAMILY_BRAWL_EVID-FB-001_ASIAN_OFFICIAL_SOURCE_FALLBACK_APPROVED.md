# Decision record — EVID-FB-001
## Regional source-of-truth policy when Global official evidence is unavailable

**Decision ID:** EVID-FB-001  
**Status:** approved  
**Approval scope:** SYS-002.D.13.7 — Family Brawl / Pal ATK source-game research  
**Owner approval:** 17 December 2026  
**Implementation:** not_applicable  
**Tests:** not_applicable

## 1. Approved decision

When no sufficiently specific first-party Global source is available for a source-game mechanic under investigation, SYS-002 research shall use the best available first-party official Asian source records as the reference for reconstructing that mechanic.

The regional evidence shall be handled as follows:

1. **China is the primary historical reference** for reconstructing the original Chinese-service chronology and first-party mechanics announcements.
2. **Japan, South Korea, Taiwan and Southeast Asia are independent regional evidence streams.** Their official records shall be used to corroborate, qualify or identify regional differences. They shall not be assumed to be identical to the Chinese service or to one another.
3. **Global first-party evidence takes precedence for claims specifically about Global deployment** whenever sufficiently specific evidence becomes available. An Asian source remains valid evidence of the Asian implementation, but does not by itself prove Global rollout or parity.
4. If official Asian sources conflict, the conflict shall be preserved and assessed by region, mode, client/version, publication date and stated effective date. The research shall not manufacture a single universal rule from incompatible regional records.
5. Every adopted source-game claim must retain its regional provenance, source class, exact wording or faithful translation, supported conclusion and limitations.

This policy authorizes Asian official records to serve as the best available source-game reference when Global official evidence is absent. It does **not** assert that the current Global/European client necessarily implements the same behavior.

## 2. Decision boundary

EVID-FB-001 is an evidence-selection and source-game reconstruction policy. It does not itself:

- amend MOD-FB-001, MOD-FB-002 or MOD-FB-003;
- change Family Brawl modifier eligibility;
- approve the application of the streak debuff through the Pal owner-ATK dependency;
- approve a separate Pal-damage modifier, a new modifier group or a new snapshot field;
- establish a snapshot boundary or implementation detail;
- authorize implementation or claim that tests have been executed.

Any mechanic-level change to an already-approved SYS-002 decision requires a separate, explicit owner-approved decision record and a cross-document consistency review.

In particular, MOD-FB-002 remains authoritative until it is explicitly amended or superseded. The Asian source-game evidence may justify proposing such an amendment, but EVID-FB-001 does not make that amendment implicitly.

## 3. Rationale

The source-game research needs a consistent arbitration rule when the target Global service does not publish sufficiently detailed official change records. The original Chinese service provides the earliest historical evidence located for the mechanics under review. Other Asian services provide additional official regional records, but their independent rollout histories must remain visible.

This policy allows SYS-002 to pursue source-faithful reconstruction using the strongest available official evidence without presenting unverified Global parity as fact.

## 4. Traceability

- FB-PAL-ATK-AUD-001 — regional source-game evidence audit.
- FB-PAL-ATK-TEST-001 — documentary observation and regional provenance protocol.
- MOD-FB-002 — existing Family Brawl modifier eligibility, Pal exclusion and snapshot boundary; unchanged by this decision.
- MOD-FB-003 — existing contextual stat-resolution decision; unchanged by this decision.

## 5. Status

- Evidence-selection policy: `approved`.
- Mechanic-level owner-ATK arbitration: `pending`.
- MOD-FB-002 / MOD-FB-003: unchanged and authoritative.
- Implementation: `not_started`.
- Tests: `not_executed`.
