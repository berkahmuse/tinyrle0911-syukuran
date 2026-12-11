[![](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/berkahmuse/tinyrle0911-syukuran/rank.svg)](https://make.fun/c/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)![](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/berkahmuse/tinyrle0911-syukuran/reward.svg)

# Tiny RLE — 154 bytes

A run-length encoder in a single 154-byte `main.ts`, using only Node's built-in `fs` (no dependencies).

## Approach

- **Input/output paths:** `fs.globSync('/input/*')[0]` picks the first file in `/input/`. The output path is derived by replacing every `in` with `out`, so `/input/data.txt` becomes `/output/data.txt` (keep `in` out of the filename, or it will be rewritten too).
- **One regex does all the work:** a single global `replace` with `/^.+\n|(.)\1*/g`:
  - `^.+\n` matches the first line (the header) and drops it — the callback returns `''` when the capture group is empty.
  - `(.)\1*` matches each maximal run of one repeated character; the callback emits `count + char` (e.g. `AAA` → `3A`). Single characters still get an explicit count (`D` → `1D`).
  - `.` never matches `\n`, so line breaks pass through untouched and runs never cross rows.
- The result is written with `fs.writeFileSync`.

## Run

Requires Node 22+ (for `fs.globSync`).

```sh
mkdir -p /input /output
printf '2 6\nAAABBB\nCCCCCD\n' > /input/data.txt
node main.ts
cat /output/data.txt
```

Output:

```
3A3B
5C1D
```