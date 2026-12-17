# Repository workflow

**Repository:** `TheoChastrePradat/SYS-002-Game-Development`  
**Default branch:** `main`  
**Policy status:** documentation proposed; GitHub ruleset activation pending  
**Last reviewed:** 17 December 2026

## 1. Protected integration branch

`main` is the canonical integration branch. It contains only reviewed and accepted project state.

All changes to `main` must arrive through a Pull Request (PR). Direct pushes to `main` are prohibited once the repository ruleset described below is active.

The ruleset is not yet active. Until it is enabled in GitHub repository settings, this policy is documented but not technically enforced.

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

This is currently an individually maintained repository. The GitHub ruleset will require a PR but **zero mandatory approving reviews**, avoiding a deadlock where the sole maintainer cannot approve their own PR.

The owner must still perform a deliberate self-review of every PR before merging. If collaborators are later added, the approval requirement should be reconsidered.

### Merge strategy

Prefer **Squash and merge** to keep `main` readable and each accepted work item represented by one integration commit.

Linear history should be required by the ruleset. Rebase merge remains technically compatible with linear history, but squash is the project convention.

## 4. GitHub repository ruleset for `main`

Create one active **branch ruleset** with the following configuration:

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

### Activation path

1. Open the repository on GitHub.
2. Go to **Settings → Rules → Rulesets**.
3. Select **New ruleset → New branch ruleset**.
4. Enter the ruleset name above and set enforcement to **Active**.
5. Target the default branch.
6. Enable the branch protections listed in the table.
7. Leave the bypass list empty.
8. Create the ruleset.
9. Verify that the ruleset is active and targets `main`.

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

**Current repository state:** this workflow document and PR template are proposed on a dedicated branch. The `main` ruleset still requires manual activation in GitHub Settings.
