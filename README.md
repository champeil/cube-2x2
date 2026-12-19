# 2x2 Cube Blitz — optimal solver

![2x2 Cube](docs/intro.png)

Exact fewest-turns solver for the 2x2x2 Rubik's cube in one Python file
(standard library only), built to the make.fun brief "2x2 Cube Blitz:
Fastest Optimal Solver" and kept as a reusable asset. Built and verified
locally; not submitted to make.fun (entry fee not paid).

## I/O contract

Input: line 1 is `T` (1..128); each of the next `T` lines is `N` (0..7)
followed by `N` moves from `U U' U2 R R' R2 F F' F2`, applied left to
right to a solved cube. Output: one integer per scramble — the fewest of
those nine moves that restore the cube. Half turns cost one turn (HTM);
there is no whole-cube rotation, so the DLB corner never moves. No move
sequence is output and there is no canonical tie-breaking.

In grading the batch is read from `/input/<id>.in` (or
`$MAKEFUN_INPUT_DIR`) and answers written to `/output/<id>.out` (or
`$MAKEFUN_OUTPUT_DIR`); with no input directory, stdin/stdout are used,
so it also works as a plain filter. Scrambles longer than the brief's
7 moves are answered exactly too (see below).

## Algorithm

Meet-in-the-middle against an embedded exact distance table:

- State: the seven movable corners packed into 35 bits — 5 bits per
  corner position, `cubie id | twist<<3`, where twist is the axis
  (0=y, 1=x, 2=z) of the cubie's U/D-colour sticker normal. A face turn
  permutes positions and swaps twist axes, so each of the nine moves is
  seven 32-entry field tables; applying a move is seven lookups.
- Table: every state within 5 turns of solved (12,224 states), generated
  by BFS. Depth counts 1/9/54/321/1847/9992 (and 50136/227536 at depths
  6–7 in testing) match the known 2x2 HTM distribution. States are
  packed as `(code << 3) | distance`, sorted, zlib-compressed and
  base64-embedded (decoded with `binascii.a2b_base64`; importing the
  `base64` module itself costs several ms). `main.py` is ~72 KB, well
  under the 1 MiB cap. A depth-6 table (62,360 states) was measured and
  rejected: ~206 KB compressed and ~2.7 ms to decode, which loses more
  cold-start time than the ~0.7 ms of brief-batch search it saves.
- Search: each scramble is reduced first (adjacent same-face turns
  merged/cancelled), giving an upper bound `B`, capped at the HTM
  diameter 11. A state outside the table is at distance ≥ 6, so
  `B ≤ 6` is already exact and `B = 7` needs only its nine neighbours
  checked for a depth-5 state (inverse of the last scramble move
  first). Longer scrambles BFS from the scrambled state, frontier
  grouped by last-turned face so same-face continuations are pruned,
  checking each new state against the table; at most five layers are
  needed (5 + 5 covers answers up to 10, and 11 is the diameter), so
  the answer is exact for any scramble length. Answers are memoised
  per state within a batch.
- Lookup: the decoded table is a sorted list searched with `bisect`,
  which builds in ~0.7 ms versus ~2.7 ms for a dict — the right trade
  for a brief batch (~1,000 lookups). A dict is built lazily only when
  a long search (bound ≥ 10, or a second bound ≥ 8) makes thousands of
  lookups, where it pays for itself many times over.

## Verification

- grade-local (process driver, Python 3.12 shim for 3.13): score 100,
  4/4 examples, L1 regrade reproduced byte for byte.
- Differential tests against an independent geometry model (cubies as
  position + sticker-normal vectors, 3D rotations): encoding agreement
  on 3,000 random sequences; answers vs an independent BFS meeting a
  depth-7 table on 600 brief-length and 120 long (8–25 move) scrambles,
  0 mismatches; greedy-descent solution paths of length equal to the
  answer exhibited for 300 scrambles.
- Embedded table regenerated from BFS and checked byte-identical to
  the blob in `main.py` (`cube-2x2-notes/build_table5.py`).

## Benchmark (local Python 3.12, shared machine, best-of, interleaved)

Before = previous depth-4-table version, after = this version
(`cube-2x2-notes/bench_opt.py`):

| batch | before | after |
|---|---|---|
| practice 122×7, in-process | 5.69 ms | 1.37 ms |
| brief 128×7 alt-face, in-process | 5.79 ms | 1.44 ms |
| bound-8 128×8 alt-face, in-process | 32.8 ms | 5.89 ms |
| long 128×25, in-process | 1,314 ms | 90 ms |
| hardest practical 128×25 at distance 10 | 7,767 ms | 331 ms |
| practice, cold process CPU (incl. interpreter) | 36.8 ms | 35.4 ms |

Cold-process overhead above an empty interpreter (~25.0 ms CPU) is
~10.5 ms, most of it source compile and table decode; the 2.2 s cap is
not a constraint at brief scale.
