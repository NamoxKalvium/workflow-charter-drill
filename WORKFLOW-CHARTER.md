# Workflow Charter — workflow-charter-drill

A documented, team-agreed set of rules governing how code is created, reviewed, validated, merged, released and rolled back in this repository. This charter exists because of the problems documented in `AUDIT.md`: 33 commits pushed directly to `main`, meaningless commit messages, hotfixes with no review, and no versioning at all.

The charter covers four areas:

| Charter section | What it defines |
|---|---|
| Branch Policies | How branches are named, protected, and retired — see `BRANCHING.md` |
| PR and Review Rules | What every PR must contain and who must approve it |
| Validation Gates | Automated checks that must pass before any merge |
| Release Practices | How versions are tagged, deployed, and rolled back |

This charter is an engineering agreement, not a policy handed down by management. The team adopts it, and the team enforces it — through branch protection and required status checks, not through good intentions.

## Branch Policies

Full rules live in `BRANCHING.md`. In short:

- Branch names use the format `<prefix>/<ticket>-<short-description>`: `feature/42-user-authentication`, `bugfix/87-cart-total-rounding`, `hotfix/critical-payment-null`, `release/v2.4.0`, `chore/update-node-dependencies`.
- `main` is protected: pull request required, 2 approvals, stale approvals dismissed on new commits, required status checks, no direct pushes, no force pushes, no admin bypass.
- Maximum branch age is 14 days; branches sync with `main` at least every two days.
- Merged branches are deleted the same day.

## Pull Request Standards and Review Rules

- Every PR uses the template in `.github/PULL_REQUEST_TEMPLATE.md`: What Changed, Why, How to Test, Checklist, Related Issues.
- Every PR needs **2 approvals**, including the CODEOWNERS for every path it touches (`.github/CODEOWNERS`).
- Reviewers must check: logic correctness and edge cases, test coverage, security implications of external input, and whether the description matches the code.
- Reviewers must not approve without reading the code, block on style preferences not covered by the linter, or leave comments without suggesting a fix.
- Reviews are completed within **two business days**.
- A draft PR signals work in progress and is never merged.

## Validation Gates

A validation gate is an automated check that must pass before a pull request is allowed to merge. Gates catch problems before they reach a reviewer. The gates are defined in `.github/workflows/pr-validation.yml` (jobs `lint` and `test`) and are marked as **required status checks** in the repository settings — a gate that is not marked required does not block anything, so this step is mandatory.

| Gate | What it checks | Runs when | If it fails |
|---|---|---|---|
| Linting | Code style, syntax errors, unused variables | Every push | The PR does not merge |
| Unit Tests | Individual functions and modules behave correctly | Every push | The PR does not merge |
| Integration Tests | Components work together correctly end-to-end | On PR open and update | The PR does not merge |
| Build Check | The application compiles and packages successfully | On PR open and update | The PR does not merge |
| Security Scan | Known vulnerabilities in dependencies, secret leakage | On PR open and update | The PR does not merge |

**The non-negotiable rule: if a validation gate fails, the PR does not merge.** There are no exceptions — not for deadlines, not for end of day, not for managers. Force-merging and disabling a failing gate are both forbidden. A team that bypasses gates on Fridays will find most of its production incidents happen on Fridays.

## Release Practices

Every release is tagged with a Semantic Version, `vMAJOR.MINOR.PATCH`:

| Component | When it increments | Example |
|---|---|---|
| MAJOR | Breaking change that changes how the product works for existing users | `v1.0.0` to `v2.0.0` |
| MINOR | New feature added in a backward-compatible way | `v1.2.0` to `v1.3.0` |
| PATCH | Bug fix that does not change the existing interface | `v1.2.3` to `v1.2.4` |

Tagging a release creates a permanent, named point in history:

```bash
git tag -a v1.3.0 -m "release: v1.3.0 - add bulk discount to checkout"
git push origin v1.3.0
```

Release checklist — all items must be true before a release is tagged:

- All validation gates pass on the release branch
- All required reviewers have approved the release
- Release notes list every user-facing change since the previous tag
- The release branch was created from an up-to-date `main`

## Rollback Readiness

When a release causes problems in production, the charter defines two rollback methods and when to use each.

### Method 1 — `git revert` (default for shared-branch problems)

`git revert` creates a new commit that undoes the changes from a specific commit. It preserves the full history, so it is safe on a shared branch:

```bash
git revert a3f891c
git commit -m "revert: undo v1.3.0 release - payment page crash"
git push origin main
```

Use this when the problem is caused by one identifiable commit or PR.

### Method 2 — Redeploy from a previous tag (widespread failures)

If the problem is widespread and a revert is not straightforward, deploy the previous known-good release tag instead. Because every release is tagged, the team always has a named, tested version to go back to — this is why the "no versioning" problem in the audit (zero tags in seven months) was so dangerous.

The default is `git revert`. Switch to redeploying a previous tag when the failure is widespread, the bad commit cannot be isolated, or reverting would take longer than redeploying.

## Hotfix Process

When a critical bug is found in production, never push a fix directly to `main` — that is exactly what broke the payment page (see AUDIT.md, problem 3: commits `6e9a3f2` and `8db72f8`).

```bash
git checkout main
git checkout -b hotfix/critical-payment-null
```

Fix the bug on the hotfix branch, open a PR with expedited (but real) review, let all validation gates run, merge, tag a PATCH release, and deploy. Even under pressure, a hotfix goes through a branch, a PR and the gates.
