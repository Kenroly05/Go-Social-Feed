# Roadmap and resume protocol

The order of work, the decisions behind it, and how to pick it up after a compaction or a change of
person. **State lives in GitHub, not here:** run _Resume_ first; this file says what the state means.

## Resume (do this first, after any compaction)

```bash
git fetch origin && git log --oneline origin/main -10
gh run list --branch main --limit 3
gh pr list                                      # open, and whether Draft
gh issue list -l handoff              # then scripts/factory/handoff.sh --last <n>
gh issue list -l status:in-progress
scripts/factory/audit-issues.sh --summary
```

A branch with commits and no PR is lost work: open the PR. A "done" with no merged PR is not done.

## Owner decisions (dated, do not re-ask)

Keep rows in date order.

| Date | Decision |
| --- | --- |
| 2026-12-21 | Tracking is GitHub issues with one status label each and the board the GitHub Project (optional); handoff between sessions is a note on a `handoff` issue. |
| 2026-12-21 | Agent docs and the project README are written in English. |
| 2026-12-21 | The coordinator of a piece of work merges its PRs into `main` after verifying them (checks green on the exact SHA, merge pinned, content as described, landed afterwards), without asking per PR. It stops and asks for a red or missing checks, a conflict in a file the owner wrote, money, contracts, secrets, a real database, cluster or registry, force-push, or deleting data. (@factory `method/01` §13) |

## The queue (in order; status lives on each issue)

| # | Work | Issue | Why this order | Done when |
| --- | --- | --- | --- | --- |
| 1 | Fix the `go vet` finding in `post.go:99` | [?] no issue yet | makes vet a usable gate | `go vet ./...` exits 0 |
| 2 | Add CI running build, vet, test | [?] no issue yet | no CI exists | a workflow green on `main` |

## Open questions (owner)

- Should `go test ./...` stay a gate while no package has a test? [?] (no issue yet)
