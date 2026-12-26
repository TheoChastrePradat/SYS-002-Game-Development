# SYS-002.D.13.7 — CLF-016 working documents

This directory contains **working drafts and audit records** for the Recoverable Execution design.

- The canonical GDD release remains v1.3.0 on `main`.
- Nothing in this directory is a new canonical GDD release.
- Approved owner decisions are identified explicitly in decision records.
- Draft schemas remain subject to coherence review; audit recommendations are integrated only after explicit owner approval.
- Implementation remains `not_started`; tests remain `not_executed`.

## Current state

| Artifact | Status |
|---|---|
| CombatCheckpoint decisions CP-DEC-01 to CP-DEC-08 | approved |
| [CombatCheckpoint schema](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) draft 0.3 and [audit](specifications/AUDIT_CLF-016_COMBATCHECKPOINT_DRAFT.md) 0.3 | `pending_coherence_review` after the IS-DEC-010 alignment |
| CombatAbortRecord decisions ABR-DEC-01 to ABR-DEC-08 | approved |
| CombatAbortRecord schema draft 0.4 and audit 0.5 | coherence_review_passed (ABR 0.4 baseline); IS-DEC-026 evidence bindings pending |
| ABR-INV-020 | inherited_approved_from_CP-INV-023 |
| TerminalStateSnapshot decisions TSS-DEC-01 to TSS-DEC-07 | approved |
| TerminalStateSnapshot schema draft 0.5 and audit 0.2 | coherence_review_passed |
| FinalizationCandidate audit 1.0 and schema draft 1.2 | FC-DEC-01 to FC-DEC-09 and FC-INV-009 to FC-INV-030 approved; FC-AUD-008 and FC-AUD-009 resolved; FC-AUD-010 open for mode-specific output payload traceability |
| Molten Ruins / Blazing Cave scope clarification | approved as distinct gameplay references; per-mode result contracts remain pending |
| Product V1 game-mode scope | Family Brawl included; Family Siege / « Siège des ruines » deferred out of V1 |
| Family Brawl FB-DEC-01 | approved functional structure; detailed lane mechanics, state carry-over, streak debuff, edge cases and scoring remain under audit |
| Family Brawl FB-DEC-02 | approved two-queue survivor model; exact scheduler cadence and edge-case handling remain under audit |
| Family Brawl FB-DEC-03 | winner HP carry-over approved; current Global/European version verification pending |
| Family Brawl FB-DEC-04 | approved functional consecutive-win mechanism; numerical calibration and daily reset specified by FB-DEC-05 |
| Family Brawl FB-DEC-05 | approved SYS-002 V1 calibration: 3–4 = 15%, 5–6 = 25%, 7–9 = 50%, 10+ = 80% ATK/DEF; counter and debuff reset at each daily confrontation |
| Family Brawl FB-DEC-06 | approved lane identity: one LaneSequenceId per complete lane, containing two distinct FamilyQueueId queues; duel participants share the lane ID and come from opposing queue IDs |
| Family Brawl FB-DEC-07 | approved daily lifecycle: first durable duel admission atomically transitions READY to IN_PROGRESS; subsequent eligible duels may be admitted in any lane; COMPLETED blocks new admissions; completion predicate remains open |
| Family Brawl MOD-FB-001 | approved independent multiplicative ATK/DEF debuff groups; basis-point magnitudes; no base-stat mutation |
| Family Brawl MOD-FB-002 | approved player-action ATK scope, Pal offensive exclusion, player-target DEF scope and snapshot boundary |
| Family Brawl MOD-FB-003 | approved `StatResolutionContext`, three resolution purposes, eligibility-by-context and effective-stat cache isolation |
| Family Brawl MOD-FB-004 | approved participant daily-state contracts, daily initialization/reset gate, derived tier and exactly-once atomic lane-result application; lifecycle transition semantics extended by FB-DEC-07 |
| Family Brawl MOD-FB-005 | proposed versioned combat-initialization payload with ParticipantId-to-FamilyQueueId-to-ActorId binding; roster reference corrected in draft to a distinct immutable typed-payload reference; owner approval and CLF-016 compatibility review pending |
| Family Brawl research audit draft 1.4 | FB-DEC-01/02/03/04/05/06/07 and MOD-FB-001/002/003/004 approved; version-aware source research added; Japanese Pal ATK/debuff divergence flagged; current Global/European Pal interaction, owner-ATK snapshot bridge, completion predicate, lane reassignment and no-winner edge cases remain open |
| [CLF-016 InputSet audit](specifications/AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md) 0.53 | IS-DEC-001 through IS-DEC-046 approved only in scope. IS-AUD-019 open; IS-AUD-020 partially resolved for standard class and equipped-skill check cardinality and standard Pal and character basic attack scheduling, and same-event relative creation order for the four standard categories across actors and categories; mixed creation order for seven independent kinds and scoped shared identity interleaving approved under IS-DEC-042; within-kind evidence requirements approved under IS-DEC-043. IS-DEC-044 settles scoped effect expiration creation order. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. Concrete unresolved emissions and other producer ties, special cases and physical bindings remain open. |
| [CLF-016 InputSet proposal](specifications/PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md) 0.53 | Initial closure, queue separation, phase states, strict GENESIS and the single-source rule approved within scope. The complete contract remains under review. |
| [IS-DEC-010](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) | Approved on 18 December 2026 for `NOT_STARTED`, `IN_PROGRESS`, `CLOSED` and the [initial Scheduler values](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#82-strict-pre-execution-genesis). |
| [IS-DEC-011](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-011_SCHEDULER_ORDER_KEY_SINGLE_SOURCE_APPROVED.md) | Approved on 18 December 2026 for one source per ordering component and operation category. |
| [IS-DEC-012](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-012_SCHEDULER_ORDER_KEY_SOURCES_APPROVED.md) | Five logical sources approved on 18 December 2026. Physical adapters remain open. |
| [IS-DEC-013](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-013_ABSENT_RANK_ORDER_APPROVED.md) | Approved on 18 December 2026 for comparison of present and legitimately absent root and actor ranks. |
| [IS-DEC-014](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-014_OPERATION_ORDERING_ROLES_APPROVED.md) | Approved on 18 December 2026 for actor and root roles in the seven independent operation kinds. |
| [IS-DEC-015](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-015_COMBAT_TIME_ORIGIN_APPROVED.md) | Approved on 18 December 2026 for immutable origin and restored logical time. Deadlines stay fixed. |
| [IS-DEC-016](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-016_OPERATION_REFERENCES_APPROVED.md) | Approved on 18 December 2026 for scoped operation references and resolution at GENESIS and later checkpoints. |
| [IS-DEC-017](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-017_GENERATION_SCOPES_APPROVED.md) | Approved on 18 December 2026 for generation ownership and replaceable deadline validation. |
| [IS-DEC-018](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-018_DETERMINISTIC_COUNTERS_APPROVED.md) | Approved on 18 December 2026 for the common counter key, preservation and restoration of the next value. |
| [IS-DEC-019](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-019_COMBAT_SEQUENCES_APPROVED.md) | Approved on 18 December 2026 for eight combat sequences and common allocation rules. |
| [IS-DEC-020](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-020_RUNTIME_IDENTITIES_AND_LOCAL_CYCLES_APPROVED.md) | Approved on 18 December 2026 for six combat identities and two local sequences. |
| [IS-DEC-021](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-021_CURRENT_EXECUTION_ORDINAL_APPROVED.md) | Approved on 18 December 2026 for the last committed domain event ordinal or absence when the journal is empty. |
| [IS-DEC-022](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-022_ACTION_COMMIT_ORDINAL_APPROVED.md) | Approved on 18 December 2026 for strictly increasing action commitment order per combat. |
| [IS-DEC-023](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md) | Approved on 18 December 2026 for first value 1 and unit increments in four sequences for new combats. |
| [IS-DEC-024](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-024_SEQUENCE_CAPACITY_APPROVED.md) | Approved on 18 December 2026 for capacity and atomic checks on the four sequences in IS-DEC-023. |
| [IS-DEC-025](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-025_CAPACITY_FAILURE_LIFECYCLE_APPROVED.md) | Approved on 18 December 2026 for lifecycle disposition of a mandatory capacity block after admission. |
| [IS-DEC-026](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-026_CAPACITY_FAILURE_EVIDENCE_APPROVED.md) | Approved on 18 December 2026 and confirmed on 19 December 2026 for four capacity incident codes, scoped attempt semantics and verifiable evidence. |
| [InitialState to GENESIS field matrix](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md) 0.47 | [Ordering rule](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#74-evidence-for-the-ordering-key) approved within scope. [Five source choices](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#75-sources-for-the-five-indirect-values) approved. [Comparison of absent ranks](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#76-operation-categories-and-missing-roles) approved. [Seven role mappings](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-roles-by-operation-kind) approved. [Time origin](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-source-of-the-combat-time-origin) approved. [Operation references](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-operation-references) approved. [Generation scopes](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-generation-scopes) approved. [Counter keys and values](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-deterministic-sequence-counters) approved. [First eight sequence namespaces](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-namespace-inventory-and-allocation-scopes) approved. [Additional identities and cycles](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-additional-identities-and-local-cycles) approved. [Event ordinal projection](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-interpretation-of-currentexecutionordinal) approved. [Action commit ordinal](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-action-commit-ordinal) approved. [Four numeric sequences](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-numeric-rules-for-four-combat-sequences) approved. [Capacity and exhaustion](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-and-exhaustion-rules) approved. [Lifecycle response](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-lifecycle-response-to-capacity-failure) approved. [Capacity failure evidence](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-failure-evidence) approved. [causal admission and ordering](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-causal-admission-and-ordering) approved. [Same-event comparator](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-order-within-one-triggering-event) approved. [producer order evidence](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-producer-order-evidence) approved. [phase progress after GENESIS](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#83-approved-phase-progress-after-genesis) approved. |
| [CLF-016 data-schema](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_DATA_SCHEMAS_DRAFT.md) 1.25 and [Recoverable Execution](specifications/SPECIFICATION_SYS-002.D.13.7_CLF-016_RECOVERABLE_EXECUTION_DRAFT.md) 0.27 | Shared cursor aligned with IS-DEC-010. Scoped capacity failure lifecycle integrated under IS-DEC-025. Scoped incident semantics integrated under IS-DEC-026; evidence fields pending. IS-DEC-027 through IS-DEC-032 integrated as logical recovery constraints. IS-DEC-033 integrated for the four-category relative order and selected request continuation; IS-DEC-034 integrated for activation check evidence. IS-DEC-035 integrated for original producer bindings and creation-order evidence. IS-DEC-036 integrated for equipped-check cardinality; IS-DEC-037 integrated for direct standard Pal basic attack activation and derived readiness. IS-DEC-038 integrated for direct standard character basic attack activation, derived readiness and recovery of progress and outcomes. IS-DEC-039 integrated for standard class skill cardinality, original grant and version binding, and exact recovery. IS-DEC-040 integrated for scoped same-event same-actor same-deadline equipped-slot creation order. IS-DEC-041 integrated for same-event relative creation order across the four standard categories and executors. IS-DEC-042 integrated for scoped same-event mixed independent creation order and shared independent/causal identity allocation. IS-DEC-043 establishes the scoped evidence requirements for within-kind creation order. IS-DEC-044 establishes scoped same-event effect expiration creation order by recipient rank and pinned source emissions. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. Concrete unresolved emissions, other producer orders, unresolved or special-case interleaving, special producer rules and physical bindings remain open. No global ratification or migration. |
| [IS-DEC-027](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md) | Approved on 19 December 2026 for one-to-one operation identity, chain-local ranks, FIFO and recovery. |
| [IS-DEC-028](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-028_SAME_EVENT_ORDER_APPROVED.md) | Approved on 19 December 2026 for ordering within one triggering event and rejection of ambiguous groups. |
| [IS-DEC-029](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-029_PRODUCER_ORDER_EVIDENCE_APPROVED.md) | Approved on 19 December 2026 for conditional evidence retention and verification of the full original admission group. |
| [IS-DEC-030](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md) | Approved on 19 December 2026 for phase-local durable step counting, resets, closure and retries. |
| [IS-DEC-031](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-031_PHASE_1_CONTINUATION_APPROVED.md) | Approved on 19 December 2026 for phase 1 work units and exact continuation evidence. |
| [IS-DEC-032](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-032_SCHED_006_RECOVERY_APPROVED.md) | Approved on 19 December 2026 for recovery evidence and atomic enforcement of SCHED-006. |
| [IS-DEC-033](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#86-approved-phase-1-category-precedence) · IS-AUD-020 | Approved on 21 December 2026 for four-category precedence in 1B and preservation of relative order in 1C. |
| [IS-DEC-034](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#87-approved-activation-check-evidence) · IS-AUD-020 | Approved on 21 December 2026 for activation check provenance, conditional mixed-producer separation, multiple outputs and exact recovery. [IS-DEC-034](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-034_ACTIVATION_CHECK_EVIDENCE_APPROVED.md) is the decision record. |
| [IS-DEC-035](specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#88-approved-producer-bindings-before-allocation) · IS-AUD-020 | Approved on 21 December 2026 for the four original producer sources, scheduling links and creation order before allocation. [IS-DEC-035](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-035_PRODUCER_BINDINGS_APPROVED.md) is the decision record. |
| [IS-DEC-036](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-036_EQUIPPED_SKILL_CHECKS_APPROVED.md) · IS-AUD-020 | Approved on 21 December 2026: one independent 1B activation check per distinct equipped occurrence admitted for evaluation under the standard automatic character policy; each yields zero or one request. Explicit grouped/exclusive mechanics are preserved. No slot priority or tie order is approved. |
| [IS-DEC-037](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-037_PAL_BASIC_ATTACK_SCHEDULING_APPROVED.md) · IS-AUD-020 | Approved on 22 December 2026: standard Pal basic attack deadline links directly to the independent 1B activation check. Derived 1A readiness adds no independent operation or step; preserve cycle, progress, generation and established work under the pinned rules. |
| [IS-DEC-038](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-038_CHARACTER_BASIC_ATTACK_SCHEDULING_APPROVED.md) · IS-AUD-020 | Approved on 22 December 2026: scheduled standard character basic attack uses one directly linked independent 1B check, derived 1A availability, individual generation binding, immediate opening under existing conditions, zero-APS suspension and exact recovery including fractional intervals. Refusal preserves availability. Physical state adapter, cycle identification and exact re-evaluation delay are open. |
| [IS-DEC-039](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-039_CLASS_SKILL_CHECKS_APPROVED.md) · IS-AUD-020 | Approved on 22 December 2026: one independent 1B check per admitted distinct effective class-skill grant and zero or one request. Preserve the original grant, definition and versioned profile, special mechanics and exact recovery evidence. No new grant or tie priority. |
| [IS-DEC-040](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-040_EQUIPPED_SKILL_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. Ascending original slot order for standard equipped checks of one actor created by one scheduling event for one deadline, before allocation. Preserve original ordinals and the Scheduler key. No absolute slot priority or other tie rule. |
| [IS-DEC-041](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-041_STANDARD_ACTIVATION_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026: same-event standard activation creation order by logical deadline, approved category, stable executor rank and pinned producer-specific order before allocation. Preserve original assignments, execution key and special rules. Other-operation interleaving and residual ties remain open. |
| [IS-AUD-020 mixed operation creation review](specifications/AUDIT_CLF-016_IS-AUD-020_MIXED_OPERATION_CREATION_REVIEW.md) | IS-DEC-042 A–G approved on 26 December 2026; review retained as decision provenance. |
| [IS-DEC-042](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-042_MIXED_OPERATION_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. Preserve mandatory precedence; order available independent occurrences by deadline, phase and subphase, then scoped cross-kind ties. Shared identity allocation preserves causal admission and the existing atomic boundary. Residual ambiguity requires arbitration. |
| [IS-AUD-020 within-kind creation review](specifications/AUDIT_CLF-016_IS-AUD-020_WITHIN_KIND_CREATION_REVIEW.md) | IS-DEC-043 A–F approved on 26 December 2026. Review retained as decision provenance. |
| [IS-DEC-043](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-043_WITHIN_KIND_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. Residual same-kind ties require pinned relative emission order or unique reproducible order from original source facts. No implicit priority, and concrete unresolved orders require arbitration. |
| [IS-AUD-020 effect expiration review](specifications/AUDIT_CLF-016_IS-AUD-020_EFFECT_EXPIRATION_CREATION_REVIEW.md) | IS-DEC-044 A–F approved on 26 December 2026. Review retained as decision provenance. |
| [IS-DEC-044](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-044_EFFECT_EXPIRATION_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. Scoped same-event expiry ties use stable recipient rank then pinned source emission order. Preserve ownership, generation validity, mandatory precedence and original allocations. Other unresolved emissions require arbitration. |
| [IS-AUD-020 cooldown readiness review](specifications/AUDIT_CLF-016_IS-AUD-020_COOLDOWN_READY_CHECK_CREATION_REVIEW.md) | IS-DEC-045 A–G approved on 26 December 2026. Review retained as decision provenance. |
| [IS-DEC-045](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-045_COOLDOWN_READY_CHECK_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. IS-DEC-045 establishes scoped same-event cooldown readiness creation order by holder rank, original slots for entirely standard individual equipped cohorts, and pinned emission order otherwise. Preserve complete original cohort, precedence, assignments and exact recovery. |
| [IS-AUD-020 resource regeneration review](specifications/AUDIT_CLF-016_IS-AUD-020_RESOURCE_REGEN_TICK_CREATION_REVIEW.md) | IS-DEC-046 A–G approved on 26 December 2026. Review retained as decision provenance. |
| [IS-DEC-046](decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-046_RESOURCE_REGEN_TICK_CREATION_ORDER_APPROVED.md) · IS-AUD-020 | Approved on 26 December 2026. IS-DEC-046 establishes scoped same-event resource regeneration creation order by stable holder rank and pinned emission order within one holder, independent of later gain. Preserve complete original membership, mandatory precedence, assignments, suppression boundaries and exact recovery. |
| [IS-AUD-020 action impact review](specifications/AUDIT_CLF-016_IS-AUD-020_ACTION_IMPACT_CREATION_REVIEW.md) | IS-DEC-047 A–G proposed for owner review. IS-DEC-046 remains the latest approved decision. |
| CombatResult | pending_audit |
| CLF-016 overall | pending_validation |

[PASSATION_SYS-002_2026-12-26_CLF016_ACTION_IMPACT_CREATION_REVIEW.md](PASSATION_SYS-002_2026-12-26_CLF016_ACTION_IMPACT_CREATION_REVIEW.md) is the latest continuation point. Historical passations remain available for provenance.

**Owner instruction · 19 December 2026.** Before each task, state the recommended M0–M3 tier, model and reasoning effort under the [Mush model protocol](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/78bed437f2bdc93d15964b318388b3a8b1fa5916/docs/working/MODEL_SELECTION_PROTOCOL_DRAFT.md). Distinguish the recommendation from the reported active setting. Obtain prior explicit owner authorization for Astra Très élevé or Maximum.


## Conversation continuity protocol

This is the operational continuity rule for the working dossier. A previous conversation title (for example, “Mush part5”) is a useful historical hint, but is not the source of truth.

### Proactive checkpointing — default operating rule

Because a conversation instance may end or become unavailable without advance notice, checkpointing is **always enabled by default**. It is not conditional on the owner announcing that the session is ending.

1. Keep the project recoverable throughout the work. After each coherent unit of progress (owner-approved decision, completed audit finding, material specification update or milestone), synchronize the affected working artifacts and commit them to the appropriate working branch.
2. Refresh the latest passation whenever an approved decision, next task, material status or branch state changes. The passation must describe the last durable repository state, not uncommitted conversational context.
3. Before a potentially disruptive operation (branch switch, merge, rebase, migration, deletion or bulk rewrite), record the current branch and HEAD, define the intended scope and preserve a recoverable checkpoint. Do not perform destructive or ambiguous operations without explicit owner approval.
4. At every explicit interruption, pause or natural stopping point, run the full close procedure: inspect the working tree and changed files, synchronize the README and latest passation, commit the coherent state, verify the remote branch HEAD and report the exact commit and continuation pointer.
5. If synchronization or commit fails, state precisely what remains uncommitted and where the work stands. Never describe an unverified or failed write as saved.
6. Never merge into `main` automatically. Integration continues to require the repository PR/review workflow.

This rule reduces the amount of work that can be lost if an instance disappears unexpectedly. It cannot guarantee a final checkpoint after a truly abrupt termination; therefore durable checkpoints must be made during the work, not deferred until the end.

### At the beginning of every new instance

1. Read the latest dated passation linked above.
2. Verify the live working-branch HEAD, `main` HEAD, merge base and ahead/behind/divergence state.
3. Read the referenced decision records and the exact audit/proposal/schema sections named in the passation.
4. Treat explicit owner decision records as authoritative; never infer approval from a draft, a summary or an earlier assistant message.
5. Do not merge, rebase or migrate a legacy working branch wholesale without a deliberate scope review.

### At the end of every work session

1. Record each new owner approval in a dedicated decision record with its exact scope and explicit non-decisions.
2. Align the relevant audit, proposal and this README with the new decision status.
3. Create a dated passation containing the branch/commit state, approved decisions, unresolved issues, exact next task and implementation/test status.
4. Commit the synchronized working artifacts to the appropriate working branch.
5. Do not merge into `main` automatically; use the repository PR/review workflow when a coherent work package is ready.

Use the latest passation URL as the opening pointer for the next conversation. Naming the previous instance is supplementary, not sufficient on its own.

## Branch separation — 17 December 2026

The legacy branch `docs/clf-016-recovery-drafts-2026-12-16` remains the working dossier for CLF-016 and its related Family Brawl records. It has not been merged into `main`; its documents remain under `docs/working/` and do not constitute a canonical GDD publication.

The Pal ATK interaction audit has been separated into a new branch created directly from the current `main`:

- `docs/sys-002-family-brawl-pal-atk`
- Working package: `docs/working/SYS-002.D.13.7_FAMILY_BRAWL_PAL_ATK/`
- Audit: `AUDIT_FAMILY_BRAWL_PAL_ATK_INTERACTION_DRAFT.md`, version 0.1, `under_audit`.

The approved baseline records MOD-FB-001, MOD-FB-002, MOD-FB-003, FB-DEC-04 and FB-DEC-05 were copied into the new branch **without content changes**; their blob hashes were verified identical to the records on this legacy branch. This migration does not create new decisions or alter their approval status.

No pull request or merge has been created. The canonical GDD v1.3.0 and `main` remain unchanged.
