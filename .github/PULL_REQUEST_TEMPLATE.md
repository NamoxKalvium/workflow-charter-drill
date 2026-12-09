# Pull Request Template

## What Changed
Describe what this PR does in 2-3 sentences. State the user-visible or system-level impact.

## Why
Explain why this change is needed. Link the issue or ticket it resolves.

Fixes # (issue)

## How to Test
Describe the steps a reviewer should follow to verify this change works. Include commands, test cases, and expected results.

## Type of change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Hotfix (urgent production fix — see WORKFLOW-CHARTER.md, "Hotfix Process")

## Checklist
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] All validation gates pass (lint, unit tests, integration tests, build, security scan) — a failing gate blocks this merge
- [ ] The relevant CODEOWNERS have been requested for review
- [ ] This branch was created from an up-to-date `main` and follows the naming convention in BRANCHING.md

## Reviewers
Requested reviewers (CODEOWNERS are added automatically for the paths this PR touches):

- @backend-team (for `/src/api/` changes)
- @frontend-team (for `/src/ui/` changes)
- @devops-team (for `.github/workflows/` changes)
