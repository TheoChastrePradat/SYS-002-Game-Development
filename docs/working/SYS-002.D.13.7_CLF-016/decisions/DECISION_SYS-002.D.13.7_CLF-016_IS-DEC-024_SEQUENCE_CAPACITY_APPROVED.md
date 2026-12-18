# SYS-002.D.13.7 — CLF-016
## IS-DEC-024 — Sequence capacity and atomic exhaustion checks

- **Decision ID** `CLF-016-IS-DEC-024`
- **Approval date** 18 December 2026
- **Status** `approved_without_reservation` within the scope below
- **Implementation** `not_started`
- **Tests** `not_executed`

## 1. Owner approval

The owner replied « validation » to the [capacity proposal in matrix 0.18 §7.7](https://github.com/TheoChastrePradat/SYS-002-Game-Development/blob/ee8c6d4b44c02bf2503cb5345cb2edb52dfa3c60/docs/working/SYS-002.D.13.7_CLF-016/specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#proposed-capacity-and-exhaustion-rules). This approval is limited to the four independent per-combat sequences in [IS-DEC-023](DECISION_SYS-002.D.13.7_CLF-016_IS-DEC-023_NUMERIC_SEQUENCE_RULES_APPROVED.md), each starting at 1 with unit increments.

## 2. Logical range and state

`RootActionSequence`, `OperationOrdinal`, `ExecutionOrdinal` and `ActionCommitRecord.CommitOrdinal` use 1 through `M = 9 223 372 036 854 775 807` inclusive (positive signed 64-bit values). For these four sequences only, extend IS-DEC-018 with two logical states.

- `AVAILABLE` carries the exact `NextValue` in range. This includes `M` before its assignment.
- `EXHAUSTED` has no numeric successor. Commit this state atomically with the single assignment of `M`. Never evaluate `M + 1`, wrap, clamp, renumber or reuse.

Preserve each state explicitly or derive it uniquely from verified evidence. Missing required evidence cannot establish exhaustion.

## 3. Transaction boundary

Resolve idempotent retries first. Determine the entire transaction's new demand per sequence. Zero demand leaves that sequence unchanged, including when exhausted. For every positive demand `k`, require `AVAILABLE` with `1 ≤ n ≤ M` and `k − 1 ≤ M − n` where `n` is the next value. Check all sequences before publishing any effect.

On success the last assignment is `n + (k − 1)`. Commit exhaustion at `M`, otherwise commit the successor. On failure reject the whole transaction without consuming any values or publishing partial effects. For example, three events requested with two values left preserve both values and any accompanying action rank, cost and cooldown.

## 4. Recovery and exclusions

Restore exhaustion faithfully. A valid checkpoint remains valid. Never rewind for capacity or emit a rejection event through an exhausted journal. An oversized batch can fail while values remain available.

This decision selects no lifecycle response, recovery disposition, incident code, other numeric domain, physical encoding or migration. See [matrix §7.7](../specifications/AUDIT_CLF-016_INPUTSET_GENESIS_MAPPING_DRAFT.md#approved-capacity-and-exhaustion-rules). CLF-016 remains `pending_validation`.
