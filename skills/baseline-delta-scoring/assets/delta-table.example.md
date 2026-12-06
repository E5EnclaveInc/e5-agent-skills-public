# Delta Table — a worked example

**Aid under test:** a pre-ship checklist scaffold the grader reads before scoring each answer.
**Items:** 12 short written answers, scored against the same rubric in both arms. Error = fraction of rubric points missed (0 = perfect, 1 = everything missed).
**Settings:** same grader, same rubric, same items. The only change between arms is the aid.
**Noise line, set in advance:** a mean delta smaller than ±0.03 on 12 items is inside noise — no verdict either way.

## Per-item error

| Item | Stratum | Baseline error | Aided error |
|---|---|---|---|
| 1 | easy | 0.40 | 0.30 |
| 2 | easy | 0.20 | 0.20 |
| 3 | hard | 0.60 | 0.40 |
| 4 | easy | 0.30 | 0.30 |
| 5 | hard | 0.50 | 0.30 |
| 6 | easy | 0.10 | 0.10 |
| 7 | hard | 0.40 | 0.30 |
| 8 | hard | 0.70 | 0.50 |
| 9 | easy | 0.30 | 0.20 |
| 10 | easy | 0.20 | 0.30 |
| 11 | hard | 0.60 | 0.40 |
| 12 | hard | 0.40 | 0.30 |

## The delta — r = error_baseline − error_aided

| Stratum | Baseline mean | Aided mean | r | Reading |
|---|---|---|---|---|
| All 12 items | 0.39 | 0.30 | **+0.09** | Beyond the noise line |
| Easy (6 items) | 0.25 | 0.23 | +0.02 | Inside noise — no verdict |
| Hard (6 items) | 0.53 | 0.37 | **+0.17** | The gain lives here |

## Disposition

**Keep** — with the stratum noted. The aid earns its place on hard items and does nothing measurable on easy ones; the honest claim is "helps where the work is hard," not "helps." Twelve items is a first read, not a verdict for all time: re-run at 40 items before treating the aid as permanent, and re-run whenever the grader, the rubric, or the aid itself changes.

*Logged in the experiment log with this table, per the skill's operating rules.*
