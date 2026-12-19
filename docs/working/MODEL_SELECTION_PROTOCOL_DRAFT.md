# Mush / SYS-002 — Model Selection and Reasoning Protocol

**Status:** working draft — pending owner approval  
**Scope:** selection of ChatGPT model family and reasoning effort for work performed on Mush / SYS-002  
**Repository baseline:** `main` at `dcee5a201ae16281e770a9a5a5d0bf0df89590de` (17 December 2026)  
**Non-goal:** this document does not approve, amend, interpret or ratify any SYS-002 gameplay or architecture decision.

## 1. Purpose

Select the least expensive and least quota-intensive model configuration that can reliably complete each work unit, while preserving technical quality, decision provenance and recoverability.

Model identity and reasoning effort are separate selection dimensions:

- **Model** determines the capability profile used for the task.
- **Reasoning effort** determines how much deliberation is requested from that model.
- A high-capability model does not automatically require high reasoning effort.
- High reasoning effort is not a substitute for source inspection, reproducible checks, tests or owner approval.

The model configuration used by a task must be recorded in its work log or handoff when it materially affects the result. Do not infer model availability from a previous instance. Use only models and effort settings actually exposed in the active ChatGPT instance.

## 2. Governing principles

1. **Minimum sufficient configuration.** Start at the lowest tier that meets the task's acceptance criteria.
2. **Evidence before inference.** Inspect the current repository, canonical documents, decision records and relevant source evidence before making claims.
3. **Owner authority is absolute.** Only the project owner can approve a proprietary decision. A model's confidence, consensus or output is not approval.
4. **No silent promotion.** A proposal, audit recommendation, draft schema or model-generated conclusion must never be represented as approved.
5. **No quota-driven quality shortcut.** If the appropriate model or reasoning budget is unavailable, checkpoint and pause rather than silently downgrade a critical task.
6. **Recoverability by design.** Work is divided into small, durable units with explicit state, source references and next actions.
7. **No model lock-in.** Handoffs must describe the task and evidence, not rely on hidden reasoning or presumed memory of a previous instance.

## 3. Task classes and minimum reasoning tier

The tiers below are capability/effort classes, not promises about specific product model names.

| Tier | Preferred model | Default effort in this account | Typical Mush work |
|---|---|---|---|
| **M0 — Routine** | GPT-6.2 Sol | **Instantané** | Formatting, renaming, simple summaries, mechanical link checks, source-preserving transcription |
| **M1 — Standard** | GPT-6.2 Sol | **Moyen** | Documentation from explicit sources, ordinary code edits, test scaffolding, routine repository inspection and consistency checks |
| **M2 — Advanced** | GPT-6.3 Astra | **Moyen**; raise to **Élevé** for difficult multi-file or cross-system work | Multi-file reasoning, non-trivial C# / Unity design, schema review, debugging with competing hypotheses, audit synthesis |
| **M3 — Critical** | GPT-6.3 Astra | **Élevé** baseline; **Très élevé** only by justified escalation; **Maximum** as an exceptional last resort | Architecture-level trade-offs, deterministic simulation and recovery semantics, concurrency/atomicity invariants, irreversible migration planning, high-impact contradiction analysis, independent final audit |

This mapping reflects the model and effort options reported by the owner from the active ChatGPT picker on 19 December 2026. It is an account-specific availability snapshot, not a guarantee that every future instance or workspace exposes the same options.

### Assignment rule

Choose the tier by the **risk and reasoning complexity of the next bounded work unit**, not by the overall importance or size of Mush.

Examples:

- Reformatting an already-approved decision record: M0 or M1.
- Transcribing an owner-approved decision into the correct document without changing meaning: M1, with source comparison.
- Auditing a multi-file CLF-016 invariant: M2.
- Resolving a contradiction that could change deterministic combat replay or persistence semantics: M3, followed by explicit owner arbitration where a proprietary choice is required.

## 4. Model and effort selection matrix

The owner supplied a screenshot and a direct inventory of the active model picker on 19 December 2026. The visible choices are:

- **GPT-6.3 Astra:** Minimal, Moyen, Élevé, Très élevé, Maximum.
- **GPT-6.2 Sol:** Instantané, Moyen, Élevé, Très élevé.
- Other visible model choices: GPT-6.1 Terra and GPT-6 Luna. Their reasoning options and suitability for this protocol have not been established; do not assign them a tier without separate evaluation.

For this account, use the following default routing:

- **GPT-6.2 Sol / Instantané:** M0.
- **GPT-6.2 Sol / Moyen:** M1.
- **GPT-6.3 Astra / Moyen:** M2 baseline; raise to Élevé for difficult multi-file or cross-system work.
- **GPT-6.3 Astra / Élevé:** M3 baseline.
- **GPT-6.3 Astra / Très élevé:** exceptional M3 escalation when High has not resolved a clearly identified critical uncertainty.
- **GPT-6.3 Astra / Maximum:** last-resort, explicitly justified escalation; not a normal workflow setting.
- **GPT-6.2 Sol / Élevé or Très élevé:** available alternatives for non-critical work when appropriate, but not an automatic substitute for Astra on M2/M3 tasks.
- **GPT-6.1 Terra and GPT-6 Luna:** unclassified; do not use for project-critical tasks until separately evaluated.

The prior CLF-016 instance reportedly used **GPT-6.3 Astra with High reasoning**. This supports High as the practical M3 baseline, not a reason to run every task at that setting.

### Product terminology and access caveats

- **Sol, Astra, Terra and Luna are model labels; Instantané, Moyen, Élevé, Très élevé and Maximum are effort settings.** They are separate selection dimensions.
- The owner-provided picker snapshot is authoritative for the account on 19 December 2026. Re-check the active picker when a new instance, workspace or product surface is used.
- Do not infer that the same effort labels are available for every model. The owner's snapshot specifically reports different option sets for Astra and Sol.
- Do not use GPT-6.1 Terra or GPT-6 Luna for project-critical work until their capabilities and reasoning settings have been evaluated.
- Do not assume access to any model or effort setting not visible in the active picker.

### Selection sequence

1. Check the active instance's actual model and effort options.
2. Classify the bounded work unit using Section 3.
3. Select the least costly available model/effort combination that meets the tier.
4. If a required capability is missing, stop and request a deliberate upgrade/escalation; do not silently substitute a weaker configuration for critical analysis.
5. Record the selected configuration when beginning a substantial work unit.
6. Reassess only when the task scope or risk materially changes.

## 5. Escalation and de-escalation

### Escalate one tier when

- a contradiction remains after checking the authoritative sources;
- the task spans several interdependent subsystems or documents;
- the result depends on subtle ordering, determinism, concurrency, persistence or recovery guarantees;
- a proposed change may invalidate an approved invariant;
- two independent checks disagree;
- the current model cannot produce a complete, traceable argument.

Escalation notes must identify the unresolved question, evidence already checked, failed lower-tier attempt and the precise decision needed.

### Owner authorization required for exceptional effort escalation

**GPT-6.3 Astra / Très élevé and GPT-6.3 Astra / Maximum both require the owner's explicit prior authorization.** No model or operator may switch to either setting autonomously, even when it believes the task warrants escalation.

Before requesting authorization, provide:

1. The exact unresolved technical question or risk.
2. The evidence and checks already completed at the current effort.
3. Why GPT-6.3 Astra / Élevé was insufficient.
4. The proposed next setting (Très élevé or Maximum) and why that specific setting is proportionate.
5. The expected bounded output of the escalation.

Until the owner authorizes the escalation, continue only with safe work that fits the currently authorized tier, or checkpoint and pause. Do not silently substitute another model/effort configuration for a critical task.

### Use M3 only when

- the potential impact is architecture-wide or difficult to reverse;
- the work requires a rigorous adversarial review of invariants or failure modes;
- a previous M2 analysis found a concrete unresolved issue;
- an independent critical audit is explicitly warranted.

Do not use M3 merely because a task is long, because the previous instance used it, or because a user approval is expected.

### De-escalate when

A high-tier model has resolved the hard question and the remaining work is mechanical, bounded and source-preserving. Transfer the result as explicit artifacts and checks; do not require the high-tier model to perform routine transcription or formatting.

## 6. Quota and interruption lifecycle

Quota exhaustion is a controlled pause, not permission to improvise.

### Before substantial work

- Split work into independently reviewable units.
- Identify expected output files and acceptance criteria.
- Inspect the live branch and HEAD.
- Read the latest passation and relevant owner decision records.
- Avoid starting a unit that cannot be checkpointed safely within the available session.

### During work

- Save after each coherent unit, not only at session end.
- Keep the working README and latest passation synchronized when the next task, decision status or durable repository state changes.
- Prefer small commits on the dedicated working branch.
- Do not leave an approval, decision status or critical finding only in conversational context.

### On quota exhaustion or unexpected interruption

1. Stop initiating new work.
2. Do not claim completion for any unverified operation.
3. Record the last durable commit and exact branch HEAD.
4. List completed, partially completed and not-started work separately.
5. Identify any uncommitted changes and whether they are recoverable.
6. Record the exact next action and required source files.
7. Leave all unrelated paused tasks paused.
8. Resume only after the new instance verifies the live repository state and reads the handoff.

A quota reset does not itself authorize resumption. Resumption requires a deliberate start instruction or the owner's explicit approval of the next work unit.

## 7. Context and handoff contract

Every substantial handoff must contain:

- repository and branch;
- exact commit SHA / HEAD and base branch SHA;
- work item and bounded scope;
- model label and reasoning effort used, if known;
- canonical sources and decision-record links inspected;
- owner-approved decisions relevant to the task, with scope and exclusions;
- proposals and unresolved questions, clearly separated;
- files changed and validation actually performed;
- implementation and test status;
- quota/interruption state, if relevant;
- one exact next action;
- explicit statement of whether any work remains uncommitted.

A new instance must verify the live branch, `main`, merge base and divergence before continuing. A handoff is a navigation aid, not a substitute for live verification.

## 8. Decision governance and safety rails

The existing SYS-002 governance remains controlling:

- The owner is the final authority for proprietary decisions.
- The canonical GDD on `main` remains the source of truth.
- Working drafts remain under `docs/working/` and do not become canonical by being committed.
- An explicit owner approval applies only to the exact question and scope presented.
- Approval of one point does not approve adjacent proposals, schema fields, edge cases or implementation.
- Corrections must preserve provenance and supersession links.
- Never alter an approved decision to make a model-generated design appear coherent.
- If sources conflict, report the conflict and request arbitration; do not blend alternatives by intuition.
- Documentation approval does not imply implementation or test execution.

This protocol itself is a working proposal until the owner explicitly approves it. It must not be added to the canonical GDD or treated as a proprietary gameplay decision without that approval.

## 9. Repository workflow

Follow `docs/REPOSITORY_WORKFLOW.md`:

- work from a dedicated branch based on the latest `main`;
- keep this protocol isolated from CLF-016 and gameplay changes;
- open a Pull Request for review when the draft is ready;
- do not merge into `main` automatically;
- keep the protected `main` ruleset and existing review boundary intact.

## 10. Acceptance checklist for this protocol

- [ ] Owner confirms the task-tier definitions.
- [ ] Owner confirms the escalation and quota-pause rules.
- [ ] Active model/effort roster is populated from the actual model picker; no model availability is assumed.
- [ ] The account-specific model and effort inventory from 19 December 2026 is recorded accurately.
- [ ] Terra and Luna remain unclassified pending evaluation.
- [ ] Très élevé and Maximum are escalation-only settings, not routine defaults.
- [ ] Explicit prior owner authorization is required before either Très élevé or Maximum is selected.
- [ ] GPT-6.2 Sol / GPT-6.3 Astra are distinguished from effort settings, and Pro access is not assumed.
- [ ] Historical GPT-6.3 Astra / High use is correctly treated as historical evidence, not a blanket default.
- [ ] The protocol does not alter any SYS-002 decision or CLF-016 approval boundary.
- [ ] The protocol is reviewed in a dedicated PR before integration.

**Current status:** draft only; not owner-approved; not canonical; no paused Mush task is resumed by this document.
