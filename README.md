# tiny-rle-solver

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/mhmadrfqh-fps/tiny-rle-solver/rank.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/mhmadrfqh-fps/tiny-rle-solver/reward.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Shortest Node 22 run-length encoder for the make.fun bounty "Tiny RLE: Shortest Node 22 Run-Length Encoder Wins". It reads the single input file, strips the header line, and run-length-encodes the rest — each run of identical characters becomes the run length followed by the character (e.g. `aaabbc` → `3a2b1c`). Golfed to 176 bytes (~167 bytes compressed), stdlib only, no dependencies.

## Run

```sh
node main.ts
```

With no arguments it reads the file from `/input/` and writes the encoded output to `/output/<id>.out`.

## License

MIT — see [LICENSE](LICENSE).
