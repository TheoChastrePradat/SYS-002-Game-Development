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

| Tier | Preferred model family | Default effort | Typical Mush work |
|---|---|---|---|
| **M0 — Routine** | GPT-6.2 Sol (or the fastest general model actually exposed) | Instant | Formatting, renaming, simple summaries, mechanical link checks, source-preserving transcription |
| **M1 — Standard** | GPT-6.2 Sol | Medium | Documentation from explicit sources, ordinary code edits, test scaffolding, routine repository inspection and consistency checks |
| **M2 — Advanced** | GPT-6.3 Astra, where available; otherwise GPT-6.2 Sol | Medium, escalating to High | Multi-file reasoning, non-trivial C# / Unity design, schema review, debugging with competing hypotheses, audit synthesis |
| **M3 — Critical** | GPT-6.3 Astra, where available | High; Extra High only if the active picker offers it and the task warrants it | Architecture-level trade-offs, deterministic simulation and recovery semantics, concurrency/atomicity invariants, irreversible migration planning, high-impact contradiction analysis, independent final audit |

The table is a routing default, not a claim that every account exposes every model/effort pair. If the named model is absent, use the nearest available configuration only for non-critical work; for M3, pause and report the missing capability rather than silently downgrading.

### Assignment rule

Choose the tier by the **risk and reasoning complexity of the next bounded work unit**, not by the overall importance or size of Mush.

Examples:

- Reformatting an already-approved decision record: M0 or M1.
- Transcribing an owner-approved decision into the correct document without changing meaning: M1, with source comparison.
- Auditing a multi-file CLF-016 invariant: M2.
- Resolving a contradiction that could change deterministic combat replay or persistence semantics: M3, followed by explicit owner arbitration where a proprietary choice is required.

## 4. Model and effort selection matrix

The current OpenAI model-selection documentation distinguishes model family from reasoning effort. It describes **GPT-6.2 Sol** as a conversational, multi-step model and **GPT-6.3 Astra** as suited to demanding work such as reviewing several reports or debugging code across files. The picker may also show the broader **GPT-6** family and legacy model choices. Exact labels, model access and effort levels depend on the account, workspace, interface and rollout.

For this repository workflow, use the following mapping as the initial operational default:

- **GPT-6.2 Sol / Instant:** M0.
- **GPT-6.2 Sol / Medium:** M1.
- **GPT-6.3 Astra / Medium or High:** M2, selected according to task complexity.
- **GPT-6.3 Astra / High:** M3 baseline; use Extra High only if the active picker explicitly offers it and the risk justifies the additional reasoning budget.
- **GPT-6 Pro / Pro reasoning:** optional escalation only for accounts or workspaces that explicitly expose it. It is not assumed to be available, and it is not required by the M3 definition.

The prior CLF-016 instance reportedly used **GPT-6.3 Astra with High reasoning**. Record this as historical configuration evidence only. It supports the M3 baseline as a candidate, but does not prove that Astra High is available in every interface or necessary for every task.

### Product terminology and access caveats

- **Sol and Astra are model variants, not reasoning levels.** Instant, Medium, High and Extra High are effort settings; their availability is model- and plan-dependent.
- The label **GPT-6** in the picker can map to GPT-6 Sol, while a distinct **GPT-6.2** label can map to GPT-6.2 Sol in interfaces with separate Chat and Work selectors. Record the exact label shown in the active interface.
- OpenAI's current help documentation says that GPT-6.3 Astra is intended for demanding multi-report analysis and cross-file debugging. Access and available effort levels vary. Do not assume Astra or Extra High is exposed in every Chat, Work or Codex surface.
- GPT-6 Pro is a model/access tier, not a synonym for the ChatGPT Pro subscription. Do not use “Astra Pro” as a generic label for GPT-6.3 Astra or assume access to GPT-6 Pro. The active picker is authoritative.
- Higher reasoning can consume more of the included usage allowance. The protocol therefore reserves High/Extra High for work where the risk justifies it.

Official reference: [Choosing a model in ChatGPT](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt) (checked 19 December 2026).

Before each substantial work unit, record the exact model and effort labels visible in the active picker. If the picker uses a single combined selector, record the resulting model/effort pair shown by ChatGPT rather than inferring it from a generic label.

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
- [ ] GPT-6.2 Sol / GPT-6.3 Astra are distinguished from effort settings, and Pro access is not assumed.
- [ ] Historical GPT-6.3 Astra / High use is correctly treated as historical evidence, not a blanket default.
- [ ] The protocol does not alter any SYS-002 decision or CLF-016 approval boundary.
- [ ] The protocol is reviewed in a dedicated PR before integration.

**Current status:** draft only; not owner-approved; not canonical; no paused Mush task is resumed by this document.
