# tiny-spreadsheet-01-run-20261201-entry

[![make.fun · tiny-spreadsheet-01-run-20261201](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/myfufufafa/tiny-spreadsheet-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/myfufufafa/tiny-spreadsheet-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-spreadsheet-01-run-20261201)

This entry is a TypeScript spreadsheet-formula evaluator built for Node 22, written for the tiny-spreadsheet bounty on make.fun. It reads one instance at a time, evaluates every formula cell, and writes the resulting values out in the exact format the grader expects. On the practice set it scores 1.000.000 (10/10).

The bounty offers a $150 prize pool with 50 paid places, so correctness and determinism are what matter most here — no guessing, no randomness, the same input always produces the same output.

## Run it

The grader runs `main.ts` with Node 22. For each instance the program writes its answers to `/output/<id>/values.txt`, one value per line, in cell order. The evaluation is fully deterministic, so re-running the same instance yields identical output.

Built for the [tiny-spreadsheet bounty on make.fun](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201).
