# .github

Org-wide defaults and the Sayer PR gate for every Sayer-Strategy-Group repo. This repo is public, so anyone can read everything in it. Put nothing private here.

## Defaults

Used by every repo that has no file of the same type:

- `PULL_REQUEST_TEMPLATE.md`: the pull request description the Sayer kit writes. The Linear issue line, the check result, what changed, decisions for the assignee to confirm, the review, and steps after merge.
- `.github/ISSUE_TEMPLATE/config.yml`: points people to Linear, where Sayer tracks work. Blank GitHub issues stay on for repos that still use them.

GitHub applies these defaults only while this repo is public, so it stays public. A repo replaces a default by adding its own file of that type.

## The PR gate

The gate runs on every PR push. It scans the PR's commits for secrets (gitleaks), then a Claude model reads the diff against the repo's `REVIEW.md`. The status check is named `gate / gate`, and branch rules require it.

- `.github/workflows/gate.yml`: the reusable workflow. Each repo calls it from its own `.github/workflows/gate.yml` with `uses: Sayer-Strategy-Group/.github/.github/workflows/gate.yml@main`.
- `gate/gate.py`: the AI step that gate.yml runs. It fails closed when the key or the API stops it.
- `.github/workflows/gate-self.yml`: runs the gate on this repo's own PRs.
- `workflow-templates/sayer-gate.yml` and `sayer-gate.properties.json`: the starter workflow GitHub offers a repo that has no gate yet.

The gate is moving to a private repo so its rules are not public (Linear INT-763). Until that lands, the files above are the live ones, and the move will update this README.
