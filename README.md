# Tiny spreadsheet evaluator

[![make.fun · tiny-spreadsheet-01-run-20261201](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/tothimai196xx-lgtm/tiny-spreadsheet-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/tothimai196xx-lgtm/tiny-spreadsheet-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)

Evaluates every formula cell of a workbook under make.fun SPEC v1: refs/ranges, arithmetic, IF, SUM/AVERAGE/MIN/MAX/COUNT, VLOOKUP/INDEX/MATCH, CONCAT/LEFT/RIGHT/LEN, DATE/YEAR/MONTH/DAY, coercions, errors, #CIRC!. Method: precedence-climbing parser, static reference graph for cycles, memoised evaluation. The evaluator is Brotli-packed into `main.ts` (4,931 B) to keep the entry small. Measured: practice set 1000/1000; 200 generated instances + 12 adversarial workbooks, 0 mismatches vs the kit evaluator. Run: `node main.ts` reads /input, writes /output.
