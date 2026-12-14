# Build test: can Gitea v1.13.0 still be built and tested in December 2026?

**Date:** 2026-12-14 · **Method:** GitHub Actions matrix, two runs: 9 jobs each, 5 Go versions × Linux x86-64 and macOS Apple Silicon. Workflow: [`.github/workflows/build-test-gitea.yml`](../../.github/workflows/build-test-gitea.yml). Raw logs from both runs are committed next to this file, because Actions artifacts expire after 90 days. · **Scope:** the worked-example snapshot of this project. A learner is onboarded onto a 2020 codebase and asked to fix real issues that were fixed upstream later.

## Why this is published

This test ran on free GitHub-hosted runners, against a codebase that the Gitea maintainers and contributors wrote and gave away. The full results are here so that anyone pinning an old Gitea, or any old Go project, for teaching, archaeology, forks or reproducibility can skip the guesswork. Everything below can be checked against the logs in `run-49271199208/` and `run-49274207068/`, or reproduced by re-running the workflow.

## Answer

**Yes. v1.13.0 is usable as a snapshot, on any Go from 1.15 to 1.27, on Linux and on Apple Silicon, with one exception and a short known-failures list.**

- **The build succeeds on all 9 combinations**, in 62–110 seconds, using the vendored dependencies (`-mod=vendor`). No patch to Gitea's source or `go.mod` was needed.
- **54 of 56 test packages pass everywhere.** The 2 failing packages contain **4 failing tests**. Each fails the same way on Go 1.15, the snapshot's own era, as on Go 1.27, so none is a Go toolchain regression. All four fail because the world outside the code has moved on since 2020:

  | Test | Package | Cause | Kind |
  |---|---|---|---|
  | `Test_SSHParsePublicKey` (subtest `dsa-1024/SSHKeygen`) | `models` | The runner's `ssh-keygen` no longer accepts DSA keys | System tool drift |
  | `Test_calcFingerprint` (subtest `dsa-1024/SSHKeygen`) | `models` | Same | System tool drift |
  | `TestGetUserHeatmapDataByUser` | `models` | The fixture action is dated 2020-10-20 and the heatmap only counts the last 365 days | Clock drift |
  | `TestGitHubDownloadRepo` | `modules/migrations` | Calls the live GitHub API. The live data changed, and unauthenticated calls hit rate limits | Live external dependency |

- **The exception: Go 1.22 on macOS 26.** Ten test binaries in `modules/...` abort before running, with `dyld: missing LC_UUID load command`. The build itself still succeeds. Go 1.17, 1.20 and 1.27 on the same runner image do not abort. **Use the current Go release on Macs.**

## Environment

| | Linux | macOS |
|---|---|---|
| Runner | `ubuntu-latest`, X64 | `macos-latest`, ARM64 (Apple Silicon), Darwin 25.6.0 (macOS 26) |
| Go versions | 1.15.15, 1.17.13, 1.20.14, 1.22.12, 1.27.5 | 1.17.13, 1.20.14, 1.22.12, 1.27.5. There is no darwin/arm64 Go before 1.16 |
| git | 2.56.1 | 2.56.1 |
| OpenSSH | OpenSSH_10.2p1 Ubuntu-2ubuntu3.8 | OpenSSH_10.5p1, LibreSSL 3.3.6 |
| Snapshot | `git clone --depth 1 --branch v1.13.0`, then a local branch (see "Correction" below); 173 MB on Linux, 166 MB on macOS; `vendor/` present; `go.mod` says `go 1.14` | same |
| Build tags | `sqlite sqlite_unlock_notify` (cgo SQLite) | same |

## Results

Run 2 ([49274207068](https://github.com/hionnode/virtual-company/actions/runs/49274207068)) is the one to read. Run 1 ([49271199208](https://github.com/hionnode/virtual-company/actions/runs/49271199208)) had a test-harness mistake, described below.

"ok" and "FAIL" count Go packages, as `go test` prints them. "no tests" are packages without test files.

| OS / Go | Build | Build time | `modules/...` ok · FAIL · no tests | `services/...` | `models/...` + `routers/...` |
|---|---|---|---|---|---|
| Linux / 1.15.15 | ✅ | 72 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| Linux / 1.17.13 | ✅ | 73 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| Linux / 1.20.14 | ✅ | 65 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| Linux / 1.22.12 | ✅ | 85 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| Linux / 1.27.5 | ✅ | 62 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| macOS / 1.17.13 | ✅ | 93 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| macOS / 1.20.14 | ✅ | 98 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |
| macOS / 1.22.12 | ✅ | 98 s | **30 · 10 · 36** (9 aborted with LC_UUID) | 8 · 0 · 2 | 7 · 1 · 15 |
| macOS / 1.27.5 | ✅ | 110 s | 39 · 1 · 36 | 8 · 0 · 2 | 7 · 1 · 15 |

`go vet ./...` passed on every combination. The workflow's summary counter also counts `--- FAIL` lines, which is why `summary.txt` shows higher "fail" numbers than this table; the table counts packages only.

## The failures, one by one

### 1–2. DSA keys: `Test_SSHParsePublicKey`, `Test_calcFingerprint` (`models`)

The tests run each sample key through two paths: Go's own parser and the system `ssh-keygen`. Only the `dsa-1024/SSHKeygen` subtests fail:

```
fail to parse public key: exec(2:SSHKeyGenParsePublicKey) failed: exit status 255(<nil>) stdout:  stderr: /tmp/gitea_keytest417270676 is not a public key file.
```

**Cause:** OpenSSH 9.8 (2024-07-01) "disables DSA by default at compile time", and OpenSSH 10.0 (2025-04-09) "removes support for the weak DSA signature algorithm" [1]. Both runners ship OpenSSH 10.x. The Go-native subtests for the same key pass. **Not a Gitea bug, and not a Go issue.** It would fail on any up-to-date machine.

### 3. Heatmap: `TestGetUserHeatmapDataByUser` (`models`)

```
invalid action count: did the test data became too old?
expected: 1
actual  : 0
```

The test author anticipated this in the assertion message. The fixture expects an action at timestamp `1603152000` (2020-10-20 00:00 UTC) [2]. `GetUserHeatmapDataByUser` at v1.13.0 filters with `created_unix > now - 31536000`, that is, the last 365 days [3]. The test started failing around 2021-10-20, about ten months after the release. **Clock drift.** Faking the clock does not fix it easily, because Go reads time directly from the kernel.

### 4. Live GitHub: `TestGitHubDownloadRepo` (`modules/migrations`)

This test migrates the real repository `go-gitea/test_repo` through the live GitHub API. It failed for two reasons:

- **The data changed.** Where the call succeeded, milestone `1.0.0`'s deadline came back as 2019-11-11 **00:00** UTC, against the 2019-11-11 **08:00** UTC hard-coded in the test (an 8-hour difference, `ext: 63709056000` vs `63709027200` in the log). Whether the stored milestone or GitHub's serialisation changed is not established.
- **Rate limits.** Unauthenticated calls from shared runner IPs got `403 API rate limit exceeded`. On one macOS job the client waited out the limit for over 11 minutes (670 s) before failing.

**A test that depends on someone else's live service can't be graded on.**

### macOS 26 + Go 1.22: `missing LC_UUID load command`

On `macos-latest` with Go 1.22.12, ten test binaries in `modules/...` die before running a single test:

```
dyld[4629]: missing LC_UUID load command in .../openid.test
dyld[4629]: missing LC_UUID load command
signal: abort trap
FAIL	code.gitea.io/gitea/modules/auth/openid	0.007s
```

The affected packages are `auth/openid`, `generate`, `git`, `log`, `nosql`, `process`, `secret`, `sync` and `util`. `migrations` also fails, but for the reason above. **The build of the `gitea` binary itself succeeds.** What we found in Go's issue tracker:

- [golang/go#68678](https://github.com/golang/go/issues/68678): "cmd/link: LC_UUID not generated by go linker, resulting in failure to access local network on macOS 15". The 1.22 backport ([#69991](https://github.com/golang/go/issues/69991), Go 1.22.9) added the ability to emit LC_UUID behind a linker flag, not by default [4].
- [golang/go#78012](https://github.com/golang/go/issues/78012): the same `dyld ... missing LC_UUID load command` abort in Go's own test binaries on macOS 26 under Go 1.25, fixed in Go 1.26 [4].

**Not explained:** why Go 1.17 and 1.20 on the same runner image don't abort, while 1.22.12 does. The logs show it, but we have no explanation, and we found no issue that covers 1.22 on macOS 26 specifically. The practical advice holds either way: **use current Go on macOS 26.**

## Correction: one failure was ours

In run 1, a fifth test failed on every combination: `TestGetLatestCommitTime` in `modules/git`, with `parsing time "" ...`. At v1.13.0 it calls `git for-each-ref --sort=-committerdate refs/heads/` on the checkout itself [5]. A `git clone --branch <tag>` leaves a detached HEAD with **no** `refs/heads/`, so the output was empty. Run 2 adds `git checkout -b snapshot-v1.13.0` after cloning, and the test passes on all 9 combinations. Run 1's logs are kept as evidence.

**Lesson for snapshot setup:** check out a snapshot as a branch, not a bare tag. Some codebases inspect their own git state in tests.

## What this means

### For the learner's day one

- **Setup works, and it's a realistic onboarding task:** clone, create a branch, `go build -mod=vendor -tags 'sqlite sqlite_unlock_notify'`, run the unit tests. About 1–2 minutes of build on a CI-class machine.
- **The four known failures are a feature, not a blocker.** Real teams keep a list of known-failing or quarantined tests. The snapshot's README should list these four with their causes. Day one can then include "why do these fail on your machine?" as the first investigation, with the answers above as the check.
- **Mac users:** current Go (1.27.x here). Avoid 1.22.

### For the system (prompt 02, ticket validation)

- **Exclude known failures from grading.** The "fails before the fix, passes after" check must run with these four tests excluded, or with a recorded baseline of failures taken at the snapshot and subtracted.
- **Network tests are never graded.** `TestGitHubDownloadRepo` shows why: live data drifts and rate limits hit. Prompt 02 already requires offline validation; this is the concrete case.
- **Clock-dependent fixtures exist.** Any ticket whose fix touches time-windowed queries needs a check that its tests don't expire.
- **Record tool versions** (`git`, `ssh`, C compiler) in the snapshot pack, not just Go's. Two of the four failures are about a system tool, not Go.

### Not tested here

- Integration tests (`integrations/`) and databases other than SQLite (MySQL, PostgreSQL, MSSQL).
- Packages outside `modules/`, `services/`, `models/` and `routers/` (for example `cmd/`).
- Running the built `gitea` binary as a server and clicking through it.
- Windows.

## Reproduce

Run the workflow from the Actions tab (`workflow_dispatch`, input `ref`, default `v1.13.0`), or locally:

```sh
git clone --depth 1 --branch v1.13.0 https://github.com/go-gitea/gitea.git && cd gitea
git checkout -b snapshot-v1.13.0
go build -mod=vendor -tags 'sqlite sqlite_unlock_notify' -o gitea .
go test -mod=vendor -tags 'sqlite sqlite_unlock_notify' ./modules/... ./services/... ./models/... ./routers/...
```

Expect the four failures above, plus the LC_UUID aborts if you are on macOS 26 with Go 1.22.

## Files

- `run-49271199208/results-<os>-go<version>/`: run 1 (tag clone with no branch)
- `run-49274207068/results-<os>-go<version>/`: run 2 (the one to read)
- Each folder holds `env.txt`, `summary.txt`, `build.log`, `vet.log` and `test-*.log`.

## References

1. OpenSSH release notes, 9.8 ("This release disables DSA by default at compile time.") and 10.0 ("This release removes support for the weak DSA signature algorithm…") — https://www.openssh.org/releasenotes.html [P]
2. Gitea v1.13.0, `models/user_heatmap_test.go`, test case `{2, 1, '[{"timestamp":1603152000,"contributions":1}]'}` — https://github.com/go-gitea/gitea/blob/v1.13.0/models/user_heatmap_test.go [P]
3. Gitea v1.13.0, `models/user_heatmap.go`, `And("created_unix > ?", (timeutil.TimeStampNow() - 31536000))` — https://github.com/go-gitea/gitea/blob/v1.13.0/models/user_heatmap.go [P]
4. Go issues #68678, #69991 (1.22.9 backport, flag-based), #78012 (macOS 26 test binaries, fixed in 1.26) — https://github.com/golang/go/issues/68678 , https://github.com/golang/go/issues/69991 , https://github.com/golang/go/issues/78012 [P]
5. Gitea v1.13.0, `modules/git/repo.go` `GetLatestCommitTime` and `modules/git/repo_test.go` — https://github.com/go-gitea/gitea/blob/v1.13.0/modules/git/repo.go [P]
