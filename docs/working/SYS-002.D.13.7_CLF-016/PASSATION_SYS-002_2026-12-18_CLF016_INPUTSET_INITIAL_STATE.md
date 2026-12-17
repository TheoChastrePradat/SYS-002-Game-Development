# SYS-002 — Session handoff
## Mush continuation — 18 December 2026

**Status:** ready_for_next_instance  
**Project:** SYS-002 / Mush — Idle RPG  
**Repository:** `TheoChastrePradat/SYS-002-Game-Development`  
**Working branch:** `docs/clf-016-recovery-drafts-2026-12-16`  
**Parent commit before this handoff commit:** `3fa591c94a2e0ee29062065d73774b8077409bd7`  
**Canonical branch at handoff:** `main` — `dcee5a201ae16281e770a9a5a5d0bf0df89590de`  
**Merge base:** `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`  
**Canonical release:** GDD v1.3.0; unchanged

> This document is the authoritative continuation point for the next conversation instance. The conversation title “Mush part5” is historical context only; repository artifacts and this passation are the source of truth.

## 1. Repository and branch state

- The CLF-016 dossier remains on the legacy working branch `docs/clf-016-recovery-drafts-2026-12-16`.
- Immediately before the 18 December synchronization sequence, the branch comparison against `main` was `diverged`, with 285 commits ahead and 2 behind; merge base `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`.
- The synchronization sequence recorded IS-DEC-009, aligned the InputSet audit/proposal/README and created this passation; a follow-up commit aligned the proposal's audit dependency pointer to draft 0.7. The next instance MUST recalculate the live ahead/behind/divergence state before any branch operation.
- The latest repository verification before this metadata refresh recorded working HEAD `97e0ecc9ee21bf933ec59a17b97f1dc40a91d66e`, `main` HEAD `dcee5a201ae16281e770a9a5a5d0bf0df89590de`, and `diverged` at 290 commits ahead / 2 behind (merge base `11c3aefa39bafa45cd9b28b403e5756ca1ad95e8`). This passation metadata refresh itself adds another working-branch commit; these counts are historical, not a value to reuse. Recalculate the live comparison at the next session.
- The two newer `main` commits include the repository workflow/ruleset work. Do not merge or rebase the legacy dossier wholesale. The branch is intentionally kept separate while the working documents remain under `docs/working/`.
- `main` is protected by the active `Protect main — PR required` ruleset. Direct pushes are blocked; integration must use a reviewed Pull Request.
- No PR or merge was created by this session. No canonical GDD content was changed.
- The Pal ATK research package remains on its separate branch `docs/sys-002-family-brawl-pal-atk`.


## GitHub PR branch cleanup — verified 18 December 2026

- No Pull Requests are currently open.
- `chore/github-pr-workflow` is the source branch of PR #2, which was merged into `main` on 17 December 2026.
- `chore/record-main-ruleset-activation` is the source branch of PR #3, which was merged into `main` on 17 December 2026.
- GitHub still displays “Compare & pull request” suggestions because these source branches remain present after their PRs were merged. They are cleanup candidates, not unmerged work.
- Neither branch was deleted during this session. Deletion remains subject to explicit owner approval; retain the merged PRs and commit history.
- The separate working branches `docs/clf-016-recovery-drafts-2026-12-16` and `docs/sys-002-family-brawl-pal-atk` are not cleanup candidates and must not be deleted or merged wholesale.

## 2. Owner decision recorded in this session

### CLF-016-IS-DEC-009 — approved

The owner approved the following design principle:

- `InputSet.InitialState` must be a closure-complete representation of all execution-relevant initial runtime state, reusing existing D.13.1–D.13.6 contracts rather than introducing a competing mutable model.
- `InitialScheduledOperations` is the authoritative collection of complete `ScheduledOperation` bodies.
- `InitialSchedulerState.PendingOperations` and `InitialCausalQueue` are ordered, disjoint reference projections to those bodies; each reference resolves exactly once.

The approval is deliberately bounded. It does not ratify the complete InputSet schema, all field-level adapters, the GENESIS phase/cursor contract, MOD-FB-005, the CommandStream, the global hash contract or implementation.

Decision record: `decisions/DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-009_INITIAL_STATE_CLOSURE_AND_SCHEDULER_PROJECTIONS_APPROVED.md`.

## 3. Current InputSet document state

- Audit: `AUDIT_CLF-016_INPUTSET_AND_MODE_INITIALIZATION_DRAFT.md`, draft 0.7, under audit, partial owner approval IS-DEC-001 through IS-DEC-009.
- Proposal: `PROPOSAL_CLF-016_INPUTSET_SCHEMA_AND_MODE_INITIALIZATION_CONTRACT.md`, draft 0.7, partially owner-approved only within the explicit scopes of IS-DEC-001 through IS-DEC-009.
- CLF-016 data-schema draft: 1.3; no structural change made in this session.
- Existing approvals IS-DEC-001 through IS-DEC-008 remain unchanged. IS-DEC-009 adds only the initial-state closure and operation-projection decision.
- `MOD-FB-005` remains proposed and unapproved.
- The complete InputSet contract remains non-normative and under coherence review.

## 4. Explicit open issues — do not silently resolve

1. **Field-level InitialState mapping:** map every actor, action, resource, cooldown, effect, tick, shield, modifier contribution, offensive snapshot, Pal schedule and extension field to the existing D.13.1–D.13.6 contracts and the GENESIS checkpoint. Define adapters, identity constraints, nullability and reference closure.
2. **Scheduler phase/cursor discrepancy:** CP-AUD-005's accepted recommendation distinguishes `NOT_STARTED`, `IN_PROGRESS` and `CLOSED`, while the current data-schema draft uses `OPEN` and `CLOSED`. Reconcile this explicitly; do not treat the enums as synonyms or alter an approved decision by interpretation.
3. **GENESIS projection:** finish field-by-field equality checks from InputSet to `CombatCheckpoint.StateSnapshot`, `SchedulerSnapshot`, `CausalQueueSnapshot`, RNG cursor, command cursor and `VersionEnvelope`.
4. **Mode initialization:** approve or amend the optional-single `ModeInitializationInputs` envelope and its required/optional/forbidden policy; reconcile `PayloadBody` naming with other schemas. MOD-FB-005 remains blocked until generic compatibility is established.
5. **Integrity:** approve the complete InputSet hash preimage and canonicalization boundary. No cryptographic algorithm or physical encoding has been selected.
6. **CommandStream:** finalize immutable header, envelope version, per-command payload type/schema, command canonicalization, initial accepted/applied cursor and exact recovery prefix.
7. **Preparation lifecycle:** decide invalid-input disposition before RUNNING and the exact GENESIS/PREPARING/RUNNING transition.
8. **RNG genesis:** decide the integrity representation for the empty GENESIS decision-ledger prefix and the CombatSeed generation policy. Neither has an implicit default.
9. **Other CLF-016 work:** CombatResult audit remains pending; FC-AUD-010 remains open for mode-specific output payload traceability; Family Brawl MOD-FB-005 and gameplay research questions remain separate and unapproved.

## 5. Next exact work item

Continue **CLF-016-IS-AUD-001 — InitialState-to-GENESIS coherence audit**.

Recommended order:

1. Build a field-by-field mapping matrix between `InputSet.InitialState` and the existing canonical runtime contracts in D.13.1–D.13.6.
2. For each collection, classify the data as an authoritative body, immutable reference, derived projection or reconstructible cache; identify its identity and closure rules.
3. Verify that every Scheduler reference resolves to exactly one `InitialScheduledOperations` body and that ordinary and immediate causal queues remain disjoint.
4. Reconcile the phase/cursor discrepancy using the approved CP-AUD-005 / CP-DEC-05 boundary.
5. Only then proceed to the remaining InputSet decisions and full-schema coherence review.

Do not implement Unity/C# code. Do not claim tests were executed.

## 6. Status

| Area | Status |
|---|---|
| CLF-016 overall | `pending_validation` |
| InputSet audit | `under_audit`, draft 0.7 |
| InputSet proposal | `proposed_for_owner_review`, draft 0.7, partial approval |
| IS-DEC-001 to IS-DEC-009 | `approved` within their explicit scopes |
| Complete InputSet schema | `not_approved` |
| MOD-FB-005 | `not_approved` |
| Implementation | `not_started` |
| Tests | `not_executed` |
| Canonical GDD v1.3.0 / `main` | unchanged |

## 7. Conversation continuity rule

Use this repository passation, not the name of the previous conversation, as the primary continuation pointer.

### Proactive checkpointing — default operating rule

Checkpointing is always enabled by default because an instance may become unavailable without warning. Do not wait for the owner to announce the end of a session.

1. After each coherent unit of progress (approved decision, closed audit finding, material specification update or milestone), synchronize the affected artifacts and commit them to the appropriate working branch.
2. Update the latest passation whenever approved decisions, the next task, material status or branch state changes. It must reflect the last durable repository state.
3. Before branch switches, merges, rebases, migrations, deletions or bulk rewrites, record the current branch/HEAD and preserve a recoverable checkpoint. Obtain explicit owner approval for destructive or ambiguous operations.
4. At every explicit pause or natural stopping point, run the full close procedure: inspect changes, update README/passation, commit, verify the remote HEAD and report the exact continuation pointer.
5. If a write or commit fails, report the exact unsaved state; never claim it was synchronized.
6. Never merge into `main` automatically; use the PR/review workflow.

This minimizes potential loss from abrupt instance termination but cannot guarantee a final write after an unannounced hard stop. Durable checkpoints must therefore be created throughout the work.

At the beginning of each new instance:

1. Read the latest dated passation linked from the CLF-016 working `README.md`.
2. Verify the live working-branch HEAD, `main` HEAD, merge base and ahead/behind/divergence state.
3. Read the referenced decision records and the exact audit/proposal/schema sections named in the passation.
4. Treat explicit owner decision records as authoritative; do not infer approval from a draft, summary or previous assistant message.
5. Do not merge, rebase or migrate a legacy working branch wholesale without a deliberate scope review.

At the end of each work session:

1. Record each new owner approval in a dedicated decision record with exact scope and explicit non-decisions.
2. Align the relevant audit, proposal and working README with the new decision status.
3. Create a dated passation containing branch/commit state, approved decisions, unresolved issues, exact next task and implementation/test status.
4. Commit the synchronized working artifacts to the appropriate working branch.
5. Do not merge into `main` automatically. Use the repository's PR and review workflow when a coherent work package is ready.

Suggested opening message for a new instance:

> Reprenons SYS-002/Mush à partir de la dernière passation indiquée dans le README du dossier CLF-016. Vérifie d'abord l'état réel de GitHub et les documents référencés. Applique le protocole de continuité, respecte les décisions approuvées et reprends au prochain travail exact sans supposer que l'instance précédente est entièrement accessible.

---

**Historical conversation reference:** “Mush part5”.  
**This handoff supersedes the 16 December passation as the latest continuation pointer; it does not replace or rewrite that historical record.**