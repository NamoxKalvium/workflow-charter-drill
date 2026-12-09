# Branching Strategy — workflow-charter-drill

This document defines how branches are named, protected, created and retired in the `workflow-charter-drill` repository. It is part of the Workflow Charter (see `WORKFLOW-CHARTER.md`). The audit in `AUDIT.md` shows what happened before these rules existed: branches called `johns-feature`, `wip-payments` and `new-ui`, and 33 commits pushed straight to `main`.

## 1. Branch naming convention

Every branch name communicates three things: the type of work, a ticket/issue reference, and a short description — in kebab-case, all lowercase.

Format: `<prefix>/<ticket>-<short-description>`

| Prefix | Used for | Example |
|--------|----------|---------|
| `feature/` | New functionality | `feature/42-user-authentication` |
| `bugfix/` | Non-urgent bug repair | `bugfix/87-cart-total-rounding` |
| `hotfix/` | Urgent production fix | `hotfix/critical-payment-null` |
| `release/` | Preparing a version for shipping | `release/v2.4.0` |
| `chore/` | Maintenance with no user impact | `chore/update-node-dependencies` |

Forbidden: personal names (`johns-stuff`), `wip-*`, `final`, `test123`, `update` — a branch that does not follow the convention is renamed before its PR is reviewed.

Create a branch from `main`:

```bash
git checkout main
git pull origin main
git checkout -b feature/42-user-authentication
```

## 2. Protected branches

`main` is protected. (Any `staging` / integration branch, if the team adds one, gets the same protection.) Protection is configured by a repository admin in GitHub: **Settings → Branches → Add branch protection rule** for `main`.

| Setting | Value |
|---------|-------|
| Require a pull request before merging | ON |
| Required approvals | 2 |
| Dismiss stale pull request approvals when new commits are pushed | ON |
| Require status checks to pass before merging (lint, test, build, security scan) | ON |
| Require branches to be up to date before merging | ON |
| Allow force pushes / Allow deletions | OFF |
| Restrict who can push directly to `main` | Nobody — not even admins (no bypass) |

Nothing reaches `main` without a reviewed PR and green gates. Direct pushes, force pushes and admin bypasses are all disabled.

## 3. Branch lifecycle

1. Create the branch from an up-to-date `main`.
2. Work in small, focused commits using Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`).
3. Open a pull request early — a draft PR is fine while work is in progress.
4. Pass review (2 approvals) and all validation gates.
5. Merge, then delete the branch the same day.

Rules:

- **Maximum branch age: 14 days** for feature branches. On day 10 the branch owner is asked to split the work or open the PR; after day 14 a stale branch is closed or split into smaller PRs.
- **Sync with `main` at least every two days** so the branch never drifts far from production code:

```bash
git fetch origin
git merge origin/main        # or: git rebase origin/main
```

- The branch owner is responsible for resolving merge conflicts and for deleting the branch after merge:

```bash
git branch -d feature/42-user-authentication
git push origin --delete feature/42-user-authentication
```

## 4. Commit standards

We follow **Conventional Commits**:

- `feat:` for new features
- `fix:` for bug fixes
- `chore:` for maintenance
- `docs:` for documentation changes
- `hotfix:` for urgent production fixes (see WORKFLOW-CHARTER.md, "Hotfix Process")

Bad messages from the old history — "fix", "update", "stuff", "working", "ok now", "try this" — are not acceptable. A commit message must say what changed and why.

## 5. Pull request requirements

- Must use the PR template (`.github/PULL_REQUEST_TEMPLATE.md`).
- Requires successful CI/CD pipeline execution (all required status checks green).
- Requires at least **2 approvals**, including the relevant CODEOWNERS for touched paths.
- No merge conflicts allowed.
- Draft PRs are for work in progress and are never merged.

## 6. Release process

- Every merge to `main` that is released is tagged with a semantic version (e.g. `v1.0.0`, `v1.3.0`). See WORKFLOW-CHARTER.md, "Release Practices", for the versioning rules, tagging commands and release checklist.
- Releases are generated via GitHub Actions upon tagging.
