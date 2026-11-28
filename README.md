# png-squeeze

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/nowithyouu-pixel/png-squeeze/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/nowithyouu-pixel/png-squeeze/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

A lossless PNG optimizer for the [make.fun png-squeeze bounty](https://make.fun/c/png-squeeze-01-run-20261127): it rewrites each 1280×720 RGBA screenshot as the smallest valid PNG it can, pixel for pixel.

## Run

```sh
node main.ts
```

It reads `/input/<id>/image.png` for every instance directory and writes `/output/<id>/image.png`, creating the output directories itself. `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the paths. Node 22, standard library only, no network, no clock reads, no randomness — the same input always writes the same bytes.

## How it squeezes

- **Colour reduction** — a palette (type 3, entries ordered transparent-first, then by count or by luminance) when the image holds at most 256 colours; grey (type 0) or grey+alpha (type 4) when every pixel is grey; RGB (type 2) when every pixel is opaque; a tRNS key instead of an alpha channel when every non-opaque pixel shares one transparent value.
- **Filter choice** — every row unfiltered and every row Paeth are built as candidates. Grey channel forms also get a brute-force search: each row is tried under all five filters and kept under the one whose deflate of that row, against the 32 KiB written before it, is smallest (run only where the level-6 best is already large enough for the saving to matter).
- **Deflate** — candidates are screened by zlib at level 6, and the winner is written at level 9 under three (memLevel, strategy) settings, keeping the smaller stream.

## Practice-set result

On the kit's practice set, verified exact (pixel-for-pixel) with the kit's own decoder, mean **705 points** per instance — **705,000** total — against the house baseline's **420,375** on the same set. Whole-set runtime about 6–7 s locally.
