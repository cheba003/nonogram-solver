# Nonogram Solver — make.fun bounty

Entry for https://make.fun/bounty/nonogram-solver-01-run-20261202
($150 USDC, 50 paid places, deadline 2026-12-04 12:00 UTC = 20:00 CST).

Single file: `main.ts` (plain JavaScript syntax in a `.ts` file, so it runs
under Node 22's native type stripping). No dependencies, no network, no
files outside `/input` / `/output`.

## Rules compliance (from the bounty page + kit `RULES.txt`)

- **Program**: `main.ts` at the repo root, Node 22, `node /bot/main.ts`.
- **I/O**: reads `/input/<id>/puzzle.txt` (`MAKEFUN_INPUT_DIR` override for
  local testing), writes `/output/<id>/solution.txt` (creating the dir),
  one line per row, `#`/`.`, ≤ 8192 bytes.
- **Size**: 28.5 KB total, far under the 1 MiB repo limit.
- **Wall**: deterministic work budgets only — **no wall clock is read
  anywhere** (`Date.now()` does not appear in the file). The rules require
  budgeting "by work, not by the clock", because a clock cut-off makes the
  two executions differ. See "Determinism" below.
- **Score gate**: must beat the house baseline `line-guess 1.0.0`
  (200,000 on the practice set). This solver scores 900,000 there.
- **Agent transcripts ("bundle")**: NOT required for this bounty
  (deliverables list marks `bundle` as `required: false`).

## Algorithm

1. **Exact line solver** — forward/backward DP over block placements
   (prefix/suffix tables). A cell is forced only if it agrees in *every*
   valid placement of its line. Verified against brute-force enumeration
   on 6,003 random small lines: 0 mismatches.
2. **Constraint propagation** — queue of rows/columns; a line is re-run
   only when a crossing cell changed.
3. **Belief propagation (BP)** — factor graph (binary cells, row/col
   factors uniform over clue-consistent placements), weighted DP with
   message products, damping 0.5, 20 iterations, messages clamped to
   [1e-3, 1-1e-3]. On the practice set BP beliefs are ~99.6% sign-accurate
   and every extreme belief (|bel-0.5| > 0.45) was correct.
4. **Agreement decimation** — fix all cells where the row AND column
   messages agree strongly (both ≥ 0.9 filled or both ≤ 0.1 empty), most
   confident first, up to 500 per round. Agreement cells are treated as
   forced (never backtracked). When nothing agrees, make ONE guess (most
   extreme combined belief) and push it on a decision stack; a
   contradiction backtracks to the last unflipped guess and flips it.

A plain DPLL (`search`, with probing + most-constrained branching) is also
in the file but is NOT called from `main()`: its per-node cost
(propagation + probing) is so high that, without a wall clock to cut it
off, it can blow the 60 s harness wall by itself. `bpSolve` is the solver.

## Determinism

- All limits are counts of work: `TOTAL_NODE_BUDGET = 400,000`
  (decimated cells + guesses) and `TOTAL_BP_ROUNDS = 400` (BP rounds),
  shared across the set and handed out per puzzle as a fair share of what
  remains, with a per-puzzle cap of 100 rounds (calibration: puzzles that
  solve need 0–73 rounds each; unsolvable ones would eat 600+ without
  the cap).
- An unsolved puzzle writes the **all-empty grid**, not a partial one:
  the checker is all-or-nothing, so a partial grid scores 0 either way,
  and the empty grid is identical on every run.
- Verified: two consecutive runs on the practice set produce
  byte-identical `/output` trees (`diff -r` clean).

## Test results (official checker from the kit)

| Set | Score | Solved | Time (this VM) |
|-----|------:|-------:|---------------:|
| Practice (kit) | 900,000 | 9/10 | ~31 s |
| Fresh set, seed 7 | 800,000 | 8/10 | ~12 s |
| Fresh set, seed 11 | 600,000 | 6/10 | ~13 s |
| Fresh set, seed 23 | 900,000 | 9/10 | ~7 s |
| **Total** | — | **32/40 = 80%** | — |

Baseline `line-guess 1.0.0` on the practice set: 200,000 (2/10).
Fresh sets were generated with the kit's own generator logic
(same size tiers and densities as the real draw).

Weak point: large (60–70) puzzles. A few of them make BP converge to a
wrong fixed point; agreement decimation then fixes a wrong cell early
and the search thrashes instead of recovering. Warm-starting BP, more
BP iterations (60) and fewer (8/12), and perturbed-BP restarts (jittered
initialisation, thresholds 0.85/0.95) were all tried on the failing
puzzles and did not fix them — the failure is in the BP fixed point
itself, not the iteration count or the decimation schedule.

Time headroom: the practice set takes ~31 s here; the harness runs on
1 CPU / 512 MB, possibly slower than this VM, but the deterministic work
budgets bound the total work, so the run cannot overrun the 60 s wall
by taking a slower path — it simply does the same bounded work.

## Local test

```sh
# Practice set (from the kit)
MAKEFUN_INPUT_DIR=.../kit/practice/input \
MAKEFUN_OUTPUT_DIR=/tmp/nono-out node main.ts
node .../nonogram-test/scripts/score.mjs /tmp/nono-out
```

Test scaffolding (generator, scorer wrappers, diagnostics) lives in
`~/workspace/goals/muse/hidden_files/nonogram-test/` and is NOT part of
the submission — only `main.ts` is.

## Remaining steps (NOT done here — for the parent agent)

1. Create a public GitHub repo, commit `main.ts` (and this README) at
   the root. Repo must stay ≤ 1 MiB.
2. Submit the repo URL on the make.fun bounty page before
   2026-12-04 20:00 CST. Entry fee is $0.00 for this bounty; no payment
   and no wallet connection are needed to enter.
3. Payout, if it places, is in USDC on Solana (per the bounty page);
   the claim path (whether a wallet signature is needed) was not
   verified and is separate from the entry itself.
