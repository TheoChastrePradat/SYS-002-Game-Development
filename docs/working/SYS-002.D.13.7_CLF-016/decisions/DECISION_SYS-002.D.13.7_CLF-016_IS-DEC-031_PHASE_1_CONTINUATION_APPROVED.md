# CLF-016-IS-DEC-031 · Phase 1 continuation

- **Status** `approved` by the owner on 19 December 2026
- **Owner response** « validation » in direct reply to the proposed progression and exact recovery of subphases 1A, 1B and 1C.
- **Scope** SYS-002.D.13.7 · CLF-016 · IS-AUD-020, partially resolved
- **Sources** [Reviewed matrix §8.4](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/dac86b57252dd75f6490d0dcc220afb777a7d774/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#84-proposed-phase-1-continuation) · [review handoff](../PASSATION_SYS-002_2026-12-19_CLF016_PHASE_1_REVIEW.md) · [IS-DEC-010](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-010_SCHEDULER_PHASE_STATES_AND_GENESIS_CURSOR_APPROVED.md) · [IS-DEC-030](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-030_PHASE_PROGRESS_APPROVED.md)

## Decision

| Subphase | Work and counting rule | Continuation at a durable boundary |
|---|---|---|
| 1A · `TIME_READINESS` | Count each separately completed `RESOURCE_REGEN_TICK` or `COOLDOWN_READY_CHECK` once, with its own operation outcome. A derived readiness or lock check adds zero. | Verify the completed work and next eligible operation against the slot, generation, timestamp and pinned order. Never credit a committed tick twice. |
| 1B · `ACTION_SELECTION` | Count each independently committed `ACTION_ACTIVATION_CHECK` once, including a durable no-selection outcome. Pure candidate evaluation adds zero. | Preserve which checks finished, their ordered selected requests or explicit no-selection outcomes, and the next check or end. Selection consumes no activation cost and grants no commitment. |
| 1C · `ACTION_COMMIT` | Revalidate each pending request against current state. Count each successful separate `ActionCommit` once. A rejection grants no action commitment ordinal. Count a rejected check only if it completes its own distinct durable Scheduler operation under §8.3. | Verify the processed outcomes and next pending request or end. A confirmed rejection must not become a fresh request on recovery. Preserve applicable actor and timestamp guards. Reuse an existing successful result on retry. |

**Cursor.** For phase 1, `NOT_STARTED` means enter 1A and `CLOSED` excludes further work at that instant in this phase. For `IN_PROGRESS`, require exactly one verifiable continuation comprising the current subphase and the next independent unit or explicit end of that subphase. Retain the completed prefix and outstanding choices in the applicable deterministic order, with stable references to the original evidence. A transition requires completion of the preceding subphase. Never reopen it. Preserve any active causal chain and its suspended continuation. Process that chain first, then recheck the independent candidate. No request is made executable in two queues.

**Durability.** Bind the cursor, effects, outcomes and remaining work to the same durable boundary. Reuse existing records if they uniquely establish the continuation under frozen rules. Otherwise preserve the missing evidence atomically before exposing that boundary. A purely speculative choice lost before commit restarts from the previous proven point. A durable transition into 1C must account for all selected requests, including an explicit empty result. Never recompute committed choices from later state or repeat a committed draw. Missing or conflicting proof invalidates the recovery candidate under the existing fallback. No guessing from `PhaseStepOrdinal`, `NextOperationId` or queue length.

**Example.** One resource tick commits at count 1. Pure entry into 1B leaves 1. A separate activation check selects request A and commits at 2. Pure entry into 1C leaves 2 and A pending. Before commitment, a crash restores A pending at 2. After commitment, a lost acknowledgement returns the established result at 3. No second charge occurs.

**Scope.** No new transaction, mandatory checkpoint between subphases, priority table, actor limit, RNG policy, physical field layout, lifecycle change or global contract approval. Existing rules for durable operation outcomes and phase transitions remain intact.

Earlier approved decisions retain their scopes. The scope exclusions above remain controlling. Physical field bindings, concrete priority values and actor commitment guard policy remain open for their own reviews. Implementation `not_started`, tests `not_executed`, full CLF-016 `pending_validation`.
