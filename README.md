# Tiny Spreadsheet Evaluator — tiny-spreadsheet-01

[![make.fun](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/competitions/tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/myfufufafa/tiny-spreadsheet-01-run-20261201-entry/rank.svg)](https://make.fun/competitions/tiny-spreadsheet-01-run-20261201)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/myfufufafa/tiny-spreadsheet-01-run-20261201-entry/reward.svg)](https://make.fun/competitions/tiny-spreadsheet-01-run-20261201)

Entry for the [make.fun bounty "tiny-spreadsheet-01"](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
($150, 50 paid places, entries close 4 Dec 2026 05:00 WIB).

## The idea

A spec-exact formula spreadsheet evaluator in a single `main.ts` (Node 22,
stdlib only): a golfed evaluator source compressed with Brotli and embedded
as a Base64 blob, decompressed and run at startup. It matches the kit
reference (`sheet.mjs`) cell-for-cell — practice score 1,000,000 (10/10),
fuzzed against the reference over 3,500 workbooks (~240,000 cells) with
0 mismatches. Small by design: the board is won on perfect score +
smallest size, so the whole evaluator ships as one compressed payload.

## Run

```sh
node main.ts   # evaluates the workbook set, deterministic output
```

Deterministic: two runs produce byte-identical output. Standard library only.

## Files

- `main.ts` — entrypoint; Brotli+Base64 evaluator payload (4,258 B)
- `LICENSE` — MIT (kit starter license)
