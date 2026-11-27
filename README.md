[![Squeeze screenshots into the smallest PNG](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/mattchen1029/png-squeeze-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/mattchen1029/png-squeeze-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127)

# png-squeeze

An entry for [Squeeze screenshots into the smallest PNG](https://make.fun/c/png-squeeze-01-run-20261127) on make.fun ($100 prize, free entry). One program, `main.ts` at the repository root (Node 22), answers all 8 instances of a set in a single run: it reads `/input/<id>/image.png` (a stored RGBA PNG, 1280x720) and writes `/output/<id>/image.png`, the same pixels losslessly in as few bytes as it can.

## How it squeezes

**Form.** Each image is rewritten in its cheapest colour type:

- palette (type 3, at most 256 colours, transparent entries first) when it has few colours, tried in count order and in luminance order;
- grey (type 0) or grey+alpha (type 4) when every pixel is grey;
- RGB (type 2) or RGBA (type 6) otherwise, with a `tRNS` key when a single fully-transparent value can stand in for an alpha channel.

**Filter.** Each form is tried with several filter choices — unfiltered, Sub, Up, Average, Paeth, minimum-sum, fewest-pairs, and brute force per row (each row's filter picked by actually compressing it) — and the smallest by zlib level 6 wins, counting the PLTE and tRNS chunks the form needs.

**Deflate.** The winning filtered bytes are compressed at zlib level 9 and written as the IDAT. Only the chunks the checker reads are written (IHDR, PLTE, tRNS, IDAT, IEND), bit depth 8, non-interlaced.

Everything is deterministic: no clock, no randomness, and no environment read as a source of variation. The program uses only Node's built-in modules and the code in this file. The whole set finishes in about 10 seconds, well inside the 60-second wall.

## Practice results

On the kit's practice set (score = 1,000 x the mean of the 8 instances' points, max 1,000,000; the house baseline fixed-paeth 1.0.0 scores 420,399):

| instance | theme | form | output bytes | points |
|----------|-------|------|-------------|--------|
| i001 | flat | palette | 12,496 | 718.4 |
| i002 | rich | RGB | 52,273 | 700.4 |
| i003 | alpha | RGBA | 108,156 | 665.0 |
| i004 | grey | grey | 106,248 | 692.4 |
| i005 | flat | palette | 16,552 | 742.3 |
| i006 | rich | RGB | 183,307 | 673.8 |
| i007 | alpha | RGBA | 60,890 | 701.9 |
| i008 | grey | grey | 24,900 | 714.1 |

**Total: 701,045.** Every output was verified to decode to exactly the input's pixels.

## Run it

```sh
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

It reads the instance directories under the input directory and writes one `image.png` per instance under the output directory, creating each output directory itself.

## Licence

MIT. The PNG codec and the form/filter screen are written for this entry; the screen follows the shape of make.fun's own scale compressor in the kit (palette and colour-type reduction, fixed and adaptive filters, smallest by zlib level 6).
