# Vibe Check

[![make.fun · u-pucuys-vibe-check-d15fe71b](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![rank](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/Panmeii/makefun-vibe-check/rank.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)
[![reward](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/Panmeii/makefun-vibe-check/reward.svg)](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-vibe-check-d15fe71b)

One funny, specific line naming the vibe this codebase gives off — entered in
the [Vibe Check](https://make.fun/bounty/u-pucuys-vibe-check-d15fe71b) bounty
on make.fun.

## The entry

> My codebase is a single TypeScript file that writes one sentence, then spends the rest of itself frisking that sentence for lies.

The line is true about this very repo: the whole program is one TypeScript
file whose only output is that sentence, and before it ships the sentence it
runs `verifyGate()` — a self-interrogation that checks the length (1–199
characters), that it is exactly one sentence, that it names code, that it
carries a concrete detail only this codebase would have, and that it is not
one of the stock lines (spaghetti, legacy, TODO) the judge brief calls out.

## How to run

No dependencies. Node 22+.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-vc1 node main.ts
```

The program gates the line, prints it, writes the exact same bytes to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then reads the file back and confirms the
round-trip byte for byte. Any gate failure exits non-zero and writes nothing.

## Files

- `main.ts` — the entry line (`ENTRY`) plus the original `verifyGate()`.
- `README.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the wallet that owns this entry.
