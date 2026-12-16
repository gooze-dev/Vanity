# The `calc` story

The running example for the docs (see "Tell it as a story" in `../rules/writing.md`). Every
output below is real: gooze v1.9.0 and goozels v0.4.2 on Go 1.27.5, 2026-12-16. The code lives in
`examples/calc/`, and `npm run record:casts` (`scripts/record-casts.mts`) records every step
below into `public/casts/` (`calc-*.cast`); copy outputs from there instead of writing them by hand. If gooze output changes, rerun the steps and update
this file and the pages that quote it.

## Code

`calc/calc.go` (the bound checks are on lines 10 and 13):

```go
// Package calc has small helpers for numeric input.
package calc

// InRange reports whether n is inside the range [lo, hi].
//
// Both bounds are inclusive: InRange(0, 0, 10) and
// InRange(10, 0, 10) are true, InRange(11, 0, 10) is false.
// It expects lo <= hi.
func InRange(n, lo, hi int) bool {
	if n < lo {
		return false
	}
	if n > hi {
		return false
	}
	return true
}
```

`calc/calc_test.go` before: the tests never try a value exactly on a bound.

```go
package calc

import "testing"

func TestInRange(t *testing.T) {
	tests := []struct {
		n, lo, hi int
		want      bool
	}{
		{5, 0, 10, true},
		{-3, 0, 10, false},
		{42, 0, 10, false},
	}
	for _, tt := range tests {
		if got := InRange(tt.n, tt.lo, tt.hi); got != tt.want {
			t.Errorf("InRange(%d, %d, %d) = %v, want %v", tt.n, tt.lo, tt.hi, got, tt.want)
		}
	}
}
```

The fix: two boundary cases, added to the table.

```go
		{0, 0, 10, true},  // lower bound is inside
		{10, 0, 10, true}, // upper bound is inside
```

## 1. Preview: `gooze run --estimate ./...`

```text
 PATH          │ MUTATIONS
───────────────┼───────────
 calc.go       │     7
───────────────┼───────────
 TOTAL FILES 1 │     7
```

## 2. First run: `gooze run ./...` (from the score line on)

```text
Mutation score: 71.43% (5 killed, 2 survived; 0 cached, 7 tested)
Time: 0.21s, testing mutants 0.18s: <0.01s of tests per mutant; slowest package . (0.022s of tests), slowest mutant calc.go:13 (<0.01s)
```

## 3. Read it: `gooze report view`

```text
 PATH          │ MUTATIONS │ KILLED │ SURVIVED │ NOT COVERED │ TIMEOUT │ ERROR │  SCORE
───────────────┼───────────┼────────┼──────────┼─────────────┼─────────┼───────┼────────
 calc.go       │         7 │      5 │        2 │           0 │       0 │     0 │ 71.43%
───────────────┼───────────┼────────┼──────────┼─────────────┼─────────┼───────┼────────
 TOTAL FILES 1 │         7 │      5 │        2 │           0 │       0 │     0 │ 71.43%

Survivors (2):
calc.go:10: survived (comparison): if n < lo { -> if n <= lo {
calc.go:13: survived (comparison): if n > hi { -> if n >= hi {

Mutation score: 71.43% (5 killed, 2 survived)
```

Same state in the editor or an agent hook: `goozels check calc.go` (also for `calc_test.go`):

```text
calc.go:1:1: warning: gooze: score 71.43% — 5 killed, 2 survived
calc.go:10:2: warning: gooze: surviving comparison mutant — tests still pass with `if n < lo {` → `if n <= lo {`
calc.go:13:2: warning: gooze: surviving comparison mutant — tests still pass with `if n > hi {` → `if n >= hi {`
```

Why they survive: no test calls `InRange` with `n` equal to `lo` or `hi`, so `<` and `<=`
(and `>` and `>=`) give the same answers for every input the tests use.

## 4. Kill the survivors: add the boundary tests, run again

```text
Mutation score: 100.00% (7 killed, 0 survived; 0 cached, 7 tested)
Since the stored results: 2 survivors killed, 0 still alive, 0 newly surviving.
Killed: calc.go:10 (comparison), calc.go:13 (comparison).
Time: 0.21s, testing mutants 0.18s: <0.01s of tests per mutant; slowest package . (0.025s of tests), slowest mutant calc.go:13 (<0.01s)
```

```text
 PATH          │ MUTATIONS │ KILLED │ SURVIVED │ NOT COVERED │ TIMEOUT │ ERROR │   SCORE
───────────────┼───────────┼────────┼──────────┼─────────────┼─────────┼───────┼─────────
 calc.go       │         7 │      7 │        0 │           0 │       0 │     0 │ 100.00%
───────────────┼───────────┼────────┼──────────┼─────────────┼─────────┼───────┼─────────
 TOTAL FILES 1 │         7 │      7 │        0 │           0 │       0 │     0 │ 100.00%

No survivors.

Mutation score: 100.00% (7 killed, 0 survived)
```

## 5. Run again without changes: everything is cached

```text
Mutation score: 100.00% (7 killed, 0 survived; 7 cached, 0 tested)
```

```text

 PATH          │ MUTATIONS │ CACHE
───────────────┼───────────┼──────────
 calc.go       │     7     │ cached
───────────────┼───────────┼──────────
 TOTAL FILES 1 │     7     │ 7 CACHED

7 of 7 mutations are in cached files and will not be re-tested; use --no-cache to re-test everything.
```

## Notes

- The 7 mutations are 4 `comparison` and 3 `boolean` (comparison subsumption, v1.9.0+, keeps
  only `<=` and `!=` for `<`, and `>=` and `!=` for `>`). For other operators (arithmetic,
  numbers, logical, unary) use a second small example and say so.
- Avoid a `Clamp`-style function for this story: there `if n < lo { return lo }` mutated to
  `n <= lo` is an equivalent mutant (same result when `n == lo`) and no test can kill it.

## Narrowed runs: diff mode, `--run`, `--mutagens`

`npm run record:narrowed-casts` (`scripts/record-narrowed-casts.mts`) records these in `/tmp/calc`.

- Diff mode (`calc-diff-*`, `diff-*`): a git repo whose `main` has the starting tests and a
  full run as the baseline (71.43%); the branch `boundary-tests` adds the two boundary tests.
  `gooze run --diff main` tests all 7 mutations (the test file changed) and scores
  `100.00% (7 killed, 0 survived; 0 cached, 7 tested; changed lines since main)` into
  `.gooze-reports/run/`; the main reports stay at 71.43% until `gooze report merge`.
- One function at a time (`calc-func-*`): calc grows a second function below `InRange`
  (lines 10 and 13 don't move), whose test kills all 10 of its mutants (8 arithmetic,
  2 numbers):

```go
// Percent returns part as a whole percentage of total, rounded down.
// It expects total > 0.
func Percent(part, total int) int {
	return part * 100 / total
}
```

  A full run is `88.24% (15 killed, 2 survived; 0 cached, 17 tested)`. With the lower bound case
  added, `gooze run --run '^InRange$'` is `85.71% (6 killed, 1 survived; 0 cached, 7 tested;
  functions matching ^InRange$)`; with both, 100%. After `gooze report merge`, `calc.go` is
  partial (7 results, because the test file changed) until the next full run (17 tested, 100%).
  `goozels check calc.go` then starts with `gooze: partly tested (functions matching ^InRange$)
  — score 100.00% — 7 killed; rerun the whole file: gooze run .` (`calc-func-goozels-check`).
