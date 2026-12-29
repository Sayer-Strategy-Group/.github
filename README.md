# .github

Org-wide defaults and the Sayer PR gate for every Sayer-Strategy-Group repo. This repo is public, so anyone can read everything in it. Put nothing private here.

## Defaults

Used by every repo that has no file of the same type:

- `PULL_REQUEST_TEMPLATE.md`: the pull request description the Sayer kit writes. The Linear issue line, the check result, what changed, decisions for the assignee to confirm, the review, and steps after merge.
- `.github/ISSUE_TEMPLATE/config.yml`: points people to Linear, where Sayer tracks work. Blank GitHub issues stay on for repos that still use them.

GitHub applies these defaults only while this repo is public, so it stays public. A repo replaces a default by adding its own file of that type.

## The PR gate

The gate runs on every PR push. It scans the PR's commits for secrets (gitleaks), then a Claude model reads the diff against the repo's `REVIEW.md`. The status check is named `gate / gate`, and branch rules require it.

The gate and its rules live in a private repo, so they are not public: each repo calls it from its own `.github/workflows/gate.yml` with `uses: Sayer-Strategy-Group/sayer-gate/.github/workflows/gate.yml@main`. This repo keeps only:

- `.github/workflows/gate.yml`: this repo's own gate. It calls `secret-scan.yml` and nothing else, because a public repo cannot call the private one.
- `.github/workflows/secret-scan.yml`: the gitleaks secret scan that gate runs.
- `workflow-templates/sayer-gate.yml` and `sayer-gate.properties.json`: the starter workflow GitHub offers a repo that has no gate yet.

The public git history of this repo still holds the older gate prompt. Only rules written after the move stay private (Linear INT-763).
