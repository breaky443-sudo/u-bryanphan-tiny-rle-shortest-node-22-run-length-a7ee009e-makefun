[![Bounty](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/breaky443-sudo/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e-makefun/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/breaky443-sudo/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e-makefun/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

# Tiny RLE — Shortest Node 22 Run-Length Encoder

`main.ts` reads the single test case from `/input/<id>.in` and writes the
run-length encoding to `/output/<id>.out`.

Algorithm: one regex pass over the whole file. `^.*\n` drops the first line
(the count `T`); then `/(.)\1*/g` matches each maximal run of one letter —
`.` never matches a newline, so runs never cross lines — and replaces it with
its length followed by the letter (`AAABBC` → `3A2B1C`). Runs of any length
are written whole in decimal, so a 10,000-letter run becomes `10000Z`.
Node.js 22 standard library only.
