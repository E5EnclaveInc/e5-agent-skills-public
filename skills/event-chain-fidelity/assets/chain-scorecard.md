# Chain Scorecard

One scorecard per evaluation run. Fill one row per chain, then the aggregate. **State every tolerance before scoring** — a tolerance set after seeing the deviations is advocacy, not measurement.

**Run:** [what generated the chains]  **Date:** [date]  **Extraction rule:** [the one rule used on both reference and generated chains]

## Tolerances, stated in advance

- Trigger timing tolerance: [e.g., within ±1 step of the reference time]
- Trigger value tolerance: [e.g., within ±10% of the reference value]
- Minimum order agreement to pass a chain: [e.g., 0.90]

## How each metric is scored

- **Event recall** = matched reference events ÷ total reference events. (Of the events that really happened, how many did the chain produce?)
- **Event precision** = matched generated events ÷ total generated events. (Of the events the chain produced, how many really happened?)
- **Order agreement** = pairs of shared events in the reference's order ÷ all pairs of shared events. Example: 5 shared events make 10 pairs; if one pair is swapped, order agreement is 9 ÷ 10 = 0.90.
- **Trigger deviation** = for each matched trigger, the distance between the generated and reference timing (or value). Report the mean and the worst (max) — the worst one is usually the story.
- **Phase progression** = one verdict per chain: *clean* (phases advance in order), *stall* (a phase repeats or drags), *skip* (a phase is missing), *regress* (the chain goes back a phase). Name the phase where it happened.
- **First divergence point** = the earliest event where the generated chain leaves the reference. This is where debugging starts; record it for every failing chain.

## Per-chain scores

| Chain | Recall | Precision | Order agreement | Trigger deviation (mean / max) | Phase verdict | First divergence point |
|---|---|---|---|---|---|---|
| [chain 1] | | | | | | |
| [chain 2] | | | | | | |

## Aggregate

| Metric | Score | Tolerance / pass line | Verdict |
|---|---|---|---|
| Recall (mean) | | | |
| Precision (mean) | | | |
| Order agreement (mean) | | | |
| Trigger deviation (mean / max) | | | |

## First-divergence list

- [Chain]: first divergence at [event], class: [missing event / invented event / swapped order / early trigger / late trigger / phase fault]

*Structure first, values second: report the order and phase verdicts ahead of numeric closeness.*
