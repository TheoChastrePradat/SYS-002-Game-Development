# Repository workflow

**Repository:** `TheoChastrePradat/SYS-002-Game-Development`  
**Default branch:** `main`  
**Policy status:** active and enforced by GitHub repository ruleset  
**Last reviewed:** 17 December 2026

## 1. Protected integration branch

`main` is the canonical integration branch. It contains only reviewed and accepted project state.

All changes to `main` must arrive through a Pull Request (PR). Direct pushes to `main` are blocked by the active repository ruleset. The policy is technically enforced.

## 2. Branch lifecycle

1. Start every work item from the latest `main`.
2. Create a dedicated branch for one coherent scope.
3. Keep research, proposals, approved decisions and canonical specifications distinct.
4. Commit incremental work to that branch.
5. Open a PR targeting `main`.
6. Review the diff, references, decision status and validation evidence.
7. Merge only after the PR checklist is satisfied.
8. Delete the feature branch after merge when it is no longer needed. Preserve long-lived research branches only when they still contain active, unmerged work.

### Branch naming

Use a short, descriptive, lowercase name:

- `docs/<topic>` — documentation, GDD and audit work;
- `feat/<topic>` — new functionality;
- `fix/<topic>` — corrections;
- `refactor/<topic>` — structural changes without intended behavior change;
- `test/<topic>` — tests and validation;
- `chore/<topic>` — repository maintenance and tooling.

A branch should address one coherent change. Avoid combining unrelated workstreams in one PR.

## 3. Pull Request policy

Every PR must:

- target `main`;
- state its purpose and scope;
- list the important files and contracts affected;
- distinguish approved decisions from proposals and research observations;
- identify source-game evidence with region, client version and date when relevant;
- state implementation and test status accurately;
- explain any change to an already-approved decision;
- contain no unrelated changes.

A PR is the review and audit boundary. Opening a PR does not itself approve its content.

### Approval model

This is currently an individually maintained repository. The active GitHub ruleset requires a PR but **zero mandatory approving reviews**, avoiding a deadlock where the sole maintainer cannot approve their own PR.

The owner must still perform a deliberate self-review of every PR before merging. If collaborators are later added, the approval requirement should be reconsidered.

### Merge strategy

Prefer **Squash and merge** to keep `main` readable and each accepted work item represented by one integration commit.

Linear history should be required by the ruleset. Rebase merge remains technically compatible with linear history, but squash is the project convention.

## 4. GitHub repository ruleset for `main`

The following **branch ruleset is active** on the default branch. Its configuration was read back from GitHub after activation on 17 December 2026:

| Setting | Required value |
|---|---|
| Ruleset name | `Protect main — PR required` |
| Enforcement status | `Active` |
| Target branches | Include the default branch (`main`) |
| Require a pull request before merging | Enabled |
| Required approving reviews | `0` |
| Require conversation resolution | Disabled initially |
| Require status checks | Disabled until CI checks exist |
| Require linear history | Enabled |
| Block force pushes | Enabled |
| Restrict deletions | Enabled |
| Bypass list | Empty — no bypass actors |

Do not add an administrator, role, team or GitHub App to the bypass list. The objective is to make the PR path mandatory, including for repository administrators.

GitHub's rulesets support a PR requirement without mandatory approvals. This is appropriate for the current single-maintainer workflow.

The repository is public, so branch rulesets are available on GitHub Free. Repository administrators can create and activate them.

### Verified activation record

- Ruleset ID: `29840028`.
- Ruleset name: `Protect main — PR required`.
- Enforcement: `active`.
- Target: `~DEFAULT_BRANCH` (currently `main`).
- Required approving reviews: `0`.
- Required conversation resolution: `false`.
- Required status checks: none configured yet.
- Allowed merge methods: `merge`, `squash`, `rebase`; project convention remains **Squash and merge**.
- Bypass actors: none (`current_user_can_bypass: never`).
- PR #2 was merged into `main` on 17 December 2026 using Squash and merge; merge commit `bd6f20c01b9ae6f2614217124081e76c43cfe67d`.

The ruleset was read back from the GitHub API after the owner confirmed its creation. The default branch is also reported as protected.

Official GitHub documentation:
- [Creating rulesets for a repository](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
- [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)

## 5. CI and automated validation

No required CI status check is specified yet. Do not configure a required check until the corresponding GitHub Actions workflow exists, has run successfully on a PR, and its exact check name has been verified.

When CI is introduced, add required checks for the relevant scope, for example:

- documentation links and Markdown validation;
- schema or contract consistency checks;
- unit and integration tests;
- build validation.

A check must be deterministic and maintained. Avoid making a required check depend on an unavailable external service.

## 6. Canonical GDD governance

- The canonical GDD remains on `main`.
- Working drafts remain under `docs/working/` until explicitly accepted.
- Approval of a decision record does not imply implementation.
- `not_started`, `not_executed`, `pending`, `proposed` and calibration states must not be silently promoted.
- An approved decision is amended only through an explicit owner-approved decision record and a consistency review of dependent specifications.
- Historical branches are not merged wholesale. Relevant files are migrated selectively, with their provenance and approval status preserved.

## 7. Branch and PR completion criteria

A work item is complete for integration only when:

- its scope is coherent and documented;
- affected references and links are valid;
- no unapproved decision is presented as normative;
- source evidence is version- and region-qualified;
- implementation and test states are truthful;
- the PR diff contains only intended files;
- the owner has reviewed the final diff;
- the PR is merged into `main`.

**Current repository state:** the workflow document and PR template were merged through PR #2. The `main` ruleset is active and enforced. Automated status checks remain intentionally unconfigured until CI workflows exist.
