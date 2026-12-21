# Status snapshot

**Last re-run on `main` `1ca95d0`, 2026-12-21.** If that is not the tip, re-run each
`[M]` command before you quote it. This file goes stale faster than anything else: a stale line here
is quoted as authority. Fix it here first, then the issue, then tell whoever holds the old value.

| Mark | Meaning |
| --- | --- |
| **[M]** | measured: the command and the commit are given; re-run it |
| **[?]** | unverified: a reading or a report not yet reproduced |
| **[X]** | retracted: wrong, kept so the old value is not re-quoted |

## Gates

| Gate | Result | Command | Commit |
| --- | --- | --- | --- |
| build | **[M]** exit 0 | `go build ./...` | `1ca95d0` |
| vet | **[M]** exit 1, 1 finding: `internal/post/repository/mongo/post.go:99:18` unkeyed fields | `go vet ./...` | `1ca95d0` |
| test | **[M]** exit 0, 0 tests (64 packages "no test files") | `go test ./...` | `1ca95d0` |
| frontend lint | **[?]** not run (needs `npm install`) | `cd frontend && npm run lint` | |
| CI | **[M]** none: no `.github/workflows` | `ls .github/workflows` | `1ca95d0` |

## Figures

- Test files outside `frontend/`: 0 **[M]** `find . -name '*_test.go' -not -path './frontend/*' | wc -l` on `1ca95d0`

## Known red

- `go vet ./...` fails on `internal/post/repository/mongo/post.go:99` (not traced to a commit, no issue yet).

## Corrections (do not re-quote)

- **[X]** "`go test ./...` is green": it passes with 0 tests, so it proves nothing (found by counting `*_test.go`).
