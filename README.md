# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Riel666/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Riel666/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

SqueezeShot: a lossless PNG re-encoder that rewrites each 1280×720 screenshot as
small as it can, pixel for pixel. `main.ts` (Node 22, standard library only)
decodes the input, then screens candidate writings — palette (colour type 3)
when the image holds at most 256 colours, grey / grey+alpha / RGB / RGBA with a
tRNS key when one transparent value can stand in for the alpha channel — each
under several per-row filter choices (one fixed filter, the minimum-sum
heuristic, the fewest-distinct-pairs heuristic, and brute force: every filter
weighed by zlib at level 4 over the 32 KiB written before the row). Every
candidate is weighed by zlib at level 6 plus its PLTE/tRNS chunk bytes; the
winner is written with zlib at level 9. No network, no clock, fully
deterministic: the same input always yields the same bytes.

## Run it

```sh
node main.ts
# reads /input/<id>/image.png, writes /output/<id>/image.png
```

## Validation

Kit grade-local on the practice set (8 screenshots, Node 24 process driver):

- score **703,324** of 1,000,000 (flat 718.4 / 742.3, rich 705.5 / 674.2,
  alpha 674.4 / 701.4, grey 696.3 / 714.2), all 8 instances answered,
  pixel-exact; the house baseline (fixed-paeth) scores 420,399 on the same set
- two executions reproduced byte for byte
- local run of the set takes about 10 s on this machine (60 s wall budget)

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
