# Testing

How each kind of test in this repository is run, what it covers and where it runs in CI.

| Technique | Bug class caught here |
|---|---|
| [Unit tests](../internal) | Wrong features, scores and storage of each package on Linux, macOS and Windows |
| [End-to-end tests](../e2e/atago) | Changed output, errors and exit codes of the real `omokage` binary |
| [Regression corpus](../cmd/debimate_regression_test.go) | Real blog posts where the score stops telling genre and voice apart, or moves when only the topic changes |
| [Property-based tests](../internal/profile/property_test.go) | Scores outside 0-100 and a draft that does not match itself |
| [Metamorphic tests](../internal/profile/property_test.go) | Profiles that depend on the order of the corpus, and metrics moved by CRLF or a byte order mark |
| [Fuzzing](../internal/feature/extractor_test.go) | Panics on malformed Markdown, configuration and terms |
| [Mutation testing](../.github/workflows/mutation.yml) | Tests that run changed code without checking its result |
| [Benchmarks](../bench) | Slower `train` and `check` on large corpora |

## Unit tests

```shell
make test
```

The Go tests of every package. CI runs them on Linux, macOS and Windows (`.github/workflows/unit_test.yml`).

`cmd/debimate_regression_test.go` trains on real blog posts and checks, through the same `train` and `check` a user runs, that technical posts score above diary posts, that swapping only the topic words of a post barely moves its score, that rewriting its voice drops the score, and that `doctor` flags a corpus that mixes the two genres. It runs with the unit tests.

## End-to-end tests

```shell
make test-e2e
```

[atago](https://github.com/nao1215/atago) runs the real `omokage` binary from the scenarios in `e2e/atago/`. `e2e/runner` builds the binary into a sandbox and points `OMOKAGE_HOME` and the working directory of each scenario into it, so your own profiles are never read. CI runs the suite on Linux, macOS and Windows (`.github/workflows/e2e_test.yml`); `make coverage` runs it with a coverage-instrumented binary and merges the result with the unit tests (`.github/workflows/coverage.yml`).

## Property-based and metamorphic tests

`internal/profile/property_test.go`, written with [rapid](https://github.com/flyingmutant/rapid). The generator builds documents from Japanese and English sentences, punctuation, list items, headings and blank lines.

| Property | Kind |
|---|---|
| A document compared with itself scores 100%, and so does a draft against a corpus made only of copies of it | property |
| Every comparison and score is within 0..100 | property |
| The profile of a corpus, and the score of a draft against it, do not depend on the order of the documents | metamorphic |
| The same text with CRLF line endings, or with a leading UTF-8 byte order mark, measures the same | metamorphic |

Every `go test` draws 100 cases per property; the nightly `rapid properties` job of `.github/workflows/fuzz.yml` draws 20 000. A failure prints the seed and writes the case under `internal/profile/testdata/rapid/`.

```shell
go test ./internal/profile -run '^TestProperty' -rapid.checks=20000
```

## Fuzzing

`go test` runs every `Fuzz*` target over its seed corpus and `testdata/fuzz/`. `.github/workflows/fuzz.yml` discovers the targets and fuzzes each for five minutes every night.

| Target | Input |
|---|---|
| `FuzzExtractText` (`internal/feature/extractor_test.go`) | Markdown and plain text of a draft |
| `FuzzParseRoundTrip` (`internal/config/config_test.go`) | `omokage.toml` |
| `FuzzNormalizeKey`, `FuzzScanCandidates` (`internal/term/term_test.go`) | Term preference keys and the text scanned for them |

```shell
go test -run '^$' -fuzz '^FuzzExtractText$' -fuzztime 1m ./internal/feature
```

## Mutation testing

[gomagi](https://github.com/nao1215/gomagi) changes one expression at a time and runs the tests that cover it; a mutant that no test notices (lived) points at code whose result nothing checks. `.github/workflows/mutation.yml` mutates the whole module on every pull request that touches Go code and every Sunday; the full run took about seven minutes on a 32-CPU machine with `--workers 4`. gomagi stops a test process whose resident memory passes 4096 MiB (`--memory-limit`), so a mutant that allocates without bound counts as killed instead of taking the runner down. The 8 GiB `ulimit -v` the gremlins job needed for the `cmd` tests, which load the kagome dictionary and SQLite, capped address space; resident memory stays under the default, and a run of `./cmd` with the default gave the same outcome for every mutant as one with 8192 MiB.

```shell
go install github.com/nao1215/gomagi/cmd/gomagi@latest
gomagi run --workers 4 ./...
```

Baseline, 2026-11-19, gremlins v0.6.0, the whole module: 547 killed, 344 lived, 5 timed out, 135 not covered; test efficacy (killed / (killed + lived)) 61.39%, mutator coverage 86.84%. Most lived mutants are in the floating-point scoring of `internal/profile/profile.go` (100) and `internal/feature/extractor.go` (93), where a changed constant or comparison moves a score without crossing the bounds the tests assert. The score is a record to compare later runs with, not a gate: some lived mutants are equivalent to the original code.

The first gomagi run (2026-12-01, gomagi v0.1.0): 651 killed, 564 lived, 75 not covered, 7 timed out; mutation score 53.58%. gomagi applies more mutators than gremlins does by default, so the counts are not comparable with the gremlins baseline.

## Benchmarks

```shell
make bench
make bench-compare
```

[himorime](https://github.com/nao1215/himorime) measures the binary end to end from `bench/himorime.yaml`. On a pull request `.github/workflows/bench.yml` builds the base and the head and measures them in interleaved rounds on the same runner; see `bench/README.md`.
