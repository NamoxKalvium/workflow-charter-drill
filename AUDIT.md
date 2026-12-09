# Repository Audit — workflow-charter-drill

**Scope:** all 36 commits on `main`, from `bfa77a3` ("initial") to `bca9c81` ("docs: establish project governance and finalize README"), 15 May 2026. Branches merged into main: `johns-feature`, `wip-payments`, `new-ui`. Governance files (`BRANCHING.md`, `CONTRIBUTING.md`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/workflows/`) only appeared in the final commit `bca9c81` — after seven months of ungoverned work.

## Problems found

### 1. Direct commits to main — no pull requests, no review
**Evidence:** 33 of the 36 commits landed directly on `main`: `efa0554` "fix", `1203ccd` "fix again", `143fe29` "update", `271cb60` "stuff", `e6a0ddf` "changes", `ba85772` "more stuff", `8d4ad7d` "misc", `40db27d` "last one", `cb3a80b` "actually last one", `afdfeeb` "final final". The only merges are local branch merges, not pull requests.
**Impact:** Anyone could push anything at any time; broken code reached production with no second pair of eyes.
**Fix:** Protect `main` — require a pull request, 2 approvals and passing status checks (see WORKFLOW-CHARTER.md, "Branch Policies").

### 2. Commit messages carry no information
**Evidence:** `efa0554` "fix", `143fe29` "update", `271cb60` "stuff", `c72f9a3` "working", `b31d0fd` "ok now", `032ca3b` "try this", `2c218f1` "done", `278c181` "testing". Only the last two commits (`bca9c81`, `3f23bf3`) use Conventional Commits.
**Impact:** `git log` cannot tell what changed, why, or which commit is safe to revert to; `git bisect` and release notes are useless.
**Fix:** Enforce Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`) via the PR template and review checklist.

### 3. Production hotfixes pushed straight to main
**Evidence:** `6e9a3f2` "hotfix payments" and `8db72f8` "payment fix urgent" (15 May 2026) were committed directly to `main` — no branch, no PR, no review, no validation gate.
**Impact:** The exact failure mode that broke the payment page: an unreviewed, untested change deployed straight to production.
**Fix:** Hotfix process in WORKFLOW-CHARTER.md — a `hotfix/` branch from `main`, expedited but real PR review, all gates still pass.

### 4. Branch names follow no convention
**Evidence:** Merged branches `johns-feature` (`50606a6`), `wip-payments` (`8e46283`), `new-ui` (`cf01783`); commit `9d727ed` "wip payment refactor" on a work-in-progress branch. No `feature/`, `bugfix/`, `hotfix/`, `release/` or `chore/` prefixes, no ticket numbers.
**Impact:** Nobody can tell from a branch name what it is, who owns it, or whether it is safe to delete.
**Fix:** Naming convention in BRANCHING.md — `feature/42-user-authentication`, `bugfix/87-cart-total-rounding`, `hotfix/critical-payment-null`, `release/v2.4.0`, `chore/update-node-dependencies`.

### 5. No pull request template — PRs had no structure
**Evidence:** `.github/PULL_REQUEST_TEMPLATE.md` did not exist until `bca9c81`. Changes arrived with no description of what changed, why, or how they were tested.
**Impact:** Reviewers had to reverse-engineer intent from diffs; reviews were slow and shallow.
**Fix:** `.github/PULL_REQUEST_TEMPLATE.md` with What Changed / Why / How to Test / Checklist sections.

### 6. No CODEOWNERS — nobody owned review of critical code
**Evidence:** `.github/CODEOWNERS` did not exist until `bca9c81`. Payment code (touched by `6e9a3f2` and `8db72f8`) had no designated reviewer.
**Impact:** Payment and API changes merged without the people who understand them ever being asked.
**Fix:** `.github/CODEOWNERS` maps `/src/api/`, payment paths, `.github/workflows/` and `/docs/` to owning teams.

### 7. No versioning, no releases, no rollback target
**Evidence:** No tags and no releases exist for the repository; the history contains no `vMAJOR.MINOR.PATCH` tag. There is no way to say which version is running in production.
**Impact:** When production broke, the team could not name a known-good version to redeploy; rollback meant guessing a commit hash.
**Fix:** Semantic Versioning and a release checklist in WORKFLOW-CHARTER.md (`git tag -a v1.3.0 -m "release: v1.3.0"`).

### 8. No validation gates before merge
**Evidence:** `.github/workflows/` (CI) only appeared in `bca9c81`; before that, no lint, test, build or security check ran on any push or PR.
**Impact:** Broken or vulnerable code could merge at any time, and the first person to notice was a user.
**Fix:** Required status checks in WORKFLOW-CHARTER.md — lint, unit tests, integration tests, build, security scan. A failing gate blocks the merge; there are no exceptions.

### 9. No documented workflow at all
**Evidence:** No `WORKFLOW-CHARTER.md`, `BRANCHING.md` or `CONTRIBUTING.md` existed for the first 34 commits; they all appeared only in `bca9c81`.
**Impact:** Every developer invented their own process — which is how the repository ended up with `johns-feature`-style branches and "fix again" commits.
**Fix:** This audit, BRANCHING.md and WORKFLOW-CHARTER.md now document the agreed workflow.

## Summary

| # | Problem | Evidence | Fixed by |
|---|---------|----------|----------|
| 1 | Direct commits to `main` | `efa0554`, `1203ccd`, `143fe29`, `271cb60`, `afdfeeb` | Branch protection in WORKFLOW-CHARTER.md |
| 2 | Meaningless commit messages | "fix", "update", "stuff", "ok now", "try this" | Conventional Commits |
| 3 | Hotfixes pushed to `main` | `6e9a3f2`, `8db72f8` | Hotfix process |
| 4 | No branch naming convention | `johns-feature`, `wip-payments`, `new-ui` | BRANCHING.md |
| 5 | No PR template | Missing until `bca9c81` | `.github/PULL_REQUEST_TEMPLATE.md` |
| 6 | No review ownership | Missing until `bca9c81` | `.github/CODEOWNERS` |
| 7 | No versioning or releases | Zero tags/releases | Release Practices |
| 8 | No validation gates | No CI until `bca9c81` | Required status checks |
| 9 | No documented workflow | No charter until `bca9c81` | WORKFLOW-CHARTER.md |
