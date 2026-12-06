# Agent-facing text audit and regression check

Audit date: 2026-12-04. Baseline: `6fc93a3072def1986c1738a4063476837dfb5b7f`.
The audit was performed in an isolated worktree. The default branch was not
modified.

## Inventory

The tracked and candidate file inventories contain no `AGENTS.md`, skills,
Cursor rules, or separate architecture/specification documents. `README.md` is
the only agent-facing document.

The original README is 11,574 bytes. The table below counts complete text spans,
including line endings, blank lines, and Markdown delimiters. Categories are:

- **R**: restates implementation, tests, CI, or configuration.
- **M**: can be enforced mechanically.
- **J**: requires judgment.
- **—**: user-facing navigation, examples, or background.

Mixed spans list their categories without counting the same bytes twice.

| README lines | Bytes | Classification and content |
| --- | ---: | --- |
| 1–8 | 646 | — title, status/coverage/docs links, listing badge |
| 9–12 | 253 | J Guava serialization compatibility as the design goal |
| 13–20 | 525 | R Go version matrix and toolchain configuration; M Go 1.16 build and cgo prerequisite; J production toolchain choice and sizing compatibility |
| 21–26 | 350 | R bit storage, locking, zero seed, little-endian reads; M standard-library-only and Guava byte compatibility |
| 27–118 | 1,460 | — install and usage, serialization, and deserialization examples; M example API calls can be compile-checked, but the deserialization example uses an external input placeholder |
| 119–123 | 387 | M decode-size defaults, invalid structure, limit argument, and checks before allocation |
| 124–126 | 128 | J choosing a decode budget from memory and concurrency limits |
| 127–132 | 396 | M constructor size budget, error-rate, strategy, capacity, and hash-count limits |
| 133–137 | 262 | M concurrent operations, consistent snapshots, complete words; J avoiding value copies and sharing the pointer |
| 138–140 | 192 | J caller must not modify a slice while it is read; ownership and concurrency judgment |
| 141–156 | 1,092 | M empty keys, unsupported keys, return contracts, conversions, fixed-width integers, encoding table; J per-language funnel choice |
| 157–165 | 514 | M `PutChecked` contract; — example and import note; J application chooses rejection or encoding |
| 166–169 | 164 | M cross-type byte aliases, width differences, unprefixed encoding |
| 170–175 | 358 | J domain separation and authoritative verification; M compatibility with existing non-empty keys and support for empty keys |
| 176–180 | 376 | J workload limits, trust boundary, snapshot authentication |
| 181–186 | 251 | R old and new 32-bit algorithms sharing an ordinal; J serialized bytes alone cannot identify their source |
| 187–196 | 625 | M legacy compatibility, unchanged 64-bit behavior, structural validation; J reader choice, snapshot provenance, rebuild from original keys |
| 197–205 | 230 | M local race, vet, and bounded-fuzz commands |
| 206–214 | 668 | R Guava fixture and Murmur3 corpus coverage; M vectors, offsets, input immutability, bit patterns, and existing Java fixtures |
| 215–221 | 301 | M Java fixture regeneration command; J trusted JDK and agreed Guava jar |
| 222–229 | 533 | R CI and Dependabot behavior; M pinned actions/CLI, read-only permissions, separate coverage jobs; J maintenance and authorization boundaries |
| 230–236 | 477 | R fuzz duration, workers, build constraints, artifacts; M budget, timeouts, inventory generation |
| 237–246 | 412 | M toolchain, module, and imported-package inventory; J deployed toolchain and platform |
| 247–251 | 317 | M regenerate after changes and run the scanner; J dependency reachability and authoritative inventory choice |
| 252–267 | 657 | — benchmark example and historical measurements |
| **Total** | **11,574** | README remains 11,574 bytes; no production text was removed |

The original text remains available at `6fc93a3:README.md`.

## Historical regression

The audit checked GitHub issue #24, PR #25, the open pull requests, and the
relevant Git and test history. Issue #24 and PR #25 establish a useful sizing
and cgo-compatibility task, but PR #25 changed comments only and is not treated
as a reproduced code bug.

Git history contains a concrete regression: commit `60d52c3` changed
`GetBytes` to return a byte-slice key without copying it. The existing
`TestGetBytes` verifies byte equality but not storage identity. The new
`TestGetBytesReusesByteSlice` checks both. The same test file was replayed
against the parent of `60d52c3` and against `60d52c3`:

- Parent revision: failed because `GetBytes` returned an empty result.
- Fixed revision: passed.

Existing Guava fixture, reference-hash, migration, concurrency, and bound
tests already cover their respective behaviors, so no duplicate tests were
added.

## Verification

The following checks pass on Go 1.27.4, darwin/arm64:

- `go test -race -count=1 ./...`
- `go vet ./...`
- `gofmt -l utils_test.go` (no output)
- `git diff --check`
- 30-second bounded fuzz with two workers: 2,057,640 executions, no failure
- `govulncheck -test ./...` using CI-pinned v1.8.0: no vulnerabilities found

## Blind evaluation status

The evaluation protocol planned three fresh isolated executions for each of
three text conditions, with a fixed model and budget, hidden mapping,
independent judge, and automatic probes. The environment available for this
audit cannot verify startup/global/host injection, record all real file reads,
or restrict the judge to anonymous artifacts.

Therefore **0 of 9 planned trials produced evidence**, no scores were assigned,
and no median or causal conclusion is claimed. No production documentation was
removed. Candidate condition files and the pre-registration remain local,
ignored audit artifacts and are not part of this pull request.
