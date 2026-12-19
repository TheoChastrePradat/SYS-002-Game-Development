# CLF-016-IS-DEC-028 · Order within one triggering event

- **Status** `approved` by the owner on 19 December 2026
- **Owner response** « Je valide. » to the three-component ordering key and rejection of ambiguous ties.
- **Scope** SYS-002.D.13.7 · CLF-016 · IS-AUD-020, partially resolved
- **Provenance** [Reviewed proposal](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/1c0a6756c2c718bec82f3cd7100160ba3d36dcfb/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-order-within-one-triggering-event) · [previous handoff](../PASSATION_SYS-002_2026-12-19_CLF016_CAUSAL_ADMISSION_FIFO.md) · [IS-DEC-027](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-027_CAUSAL_ADMISSION_FIFO_APPROVED.md)

## Decision

Apply this rule only to distinct eligible immediate outputs of one confirmed triggering event. First resolve eligibility, reentrancy, deduplication and exclusive choices under the applicable mechanics. Keep the order across triggering events and the FIFO of IS-DEC-027.

Use `VersionEnvelope.EventOrderingPolicyVersion` with frozen rules and configuration. Before allocating any new `OperationId` or `CausalAdmissionOrdinal` for the group, determine the complete ascending lexicographic key for every output.

1. **Trigger definition rank.** Use the explicit unique position for each competing `TriggerDefinitionId` in the applicable context. Respect approved gameplay precedence. Identifier spelling confers no priority.
2. **Producer occurrence rank.** Within that definition, order actual pre-existing instances using the pinned producer list or a uniquely reproducible order. An actor alone may host multiple instances.
3. **Output position.** Within that occurrence, use the declared deterministic emission sequence, including required target or component order. A singleton has one position.

These positions are logical. No new persistent sequence is introduced. Exclude new identities and admission ranks, future results, random draws for sorting, thread order, hash enumeration, queue position and the ordinary Scheduler key from tie-breaking.

## Validation and recovery

Reject the affected atomic unit before publication if a required binding is missing, policies conflict or distinct outputs share a full key. Do not silently drop an output or infer an automatic abort. Preserve committed evidence on retry. A verified retry returns the prior outcome. Check recovery against original facts and pinned source order without recomputing eligibility from later state. Apply the existing fallback if verification fails.

## Limits

No concrete priority list, source or target ordering, competing death-prevention or passive priority, eligibility rule, RNG policy, allocator, capacity, phase progression or storage field is approved here. [CLF-010 and CLF-011](../../../GDD/SYS-002_REFERENTIEL_V1.3.0/decisions/DECISION_SYS-002.D.13.7_CLF-001-015_APPROVED.md) retain their scope. No change to strict GENESIS or to earlier decisions. The full contracts, implementation and tests remain outside this approval.
