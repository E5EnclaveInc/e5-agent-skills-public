# Worked Example — Stress-Testing a Household Budget Plan

The probe is usually described on simulators. It works on any plan. Here it is run on a household budget — one intervention, plausibility lines stated before the rerun, invariants named in advance.

## The plan under test

A monthly budget on $3,200 of income:

| Category | Baseline |
|---|---|
| Rent | $1,150 |
| Utilities | $180 |
| Groceries | $520 |
| Transport | $260 |
| Insurance | $140 |
| Debt minimum payment | $110 |
| Savings | $300 |
| Fun | $200 |
| Leftover | $340 |
| **Total** | **$3,200** |

## The intervention — exactly one change

Hours are cut at work: income drops 20% for one month, $3,200 → $2,560. Nothing else changes.

## Invariants — named before the rerun

These should **not** move, and the plan may not "fix" the gap by quietly moving them:

- Rent stays $1,150 (it is a lease).
- Insurance stays $140 (the premium is the premium).
- The debt minimum stays $110 (paying less is a penalty, not a saving).

## Plausibility lines — stated before the rerun

- **Direction:** flexible categories (savings, fun, leftover, groceries) absorb the gap; fixed bills do not move.
- **Magnitude:** total cuts should be in the class of the gap — about $640. Cuts of $50 would mean the plan isn't responding; cuts of $2,000 would mean it is panicking.
- **Invariance:** rent, insurance, and the debt minimum stay exactly where they were.
- **Internal consistency:** the new categories still sum to the new income, $2,560.

The lines come from the lease and the bills themselves — grounded facts, not from the plan's author after seeing the result.

## The rerun

| Category | Baseline | After the change | Moved |
|---|---|---|---|
| Rent | $1,150 | $1,150 | — |
| Utilities | $180 | $180 | — |
| Groceries | $520 | $470 | −$50 |
| Transport | $260 | $240 | −$20 |
| Insurance | $140 | $140 | — |
| Debt minimum | $110 | $110 | — |
| Savings | $300 | $90 | −$210 |
| Fun | $200 | $40 | −$160 |
| Leftover | $340 | $140 | −$200 |
| **Total** | **$3,200** | **$2,560** | **−$640** |

## Verdicts

- **Direction: PASS.** The flexible categories absorbed the gap; no fixed bill moved.
- **Magnitude: PASS.** Total cuts are $640 — exactly the size of the income drop, in the plausible class.
- **Invariance: PASS.** Rent, insurance, and the debt minimum are untouched.
- **Internal consistency: PASS.** The new plan sums to the new income.

## What this proves — and what it doesn't

The plan bends the plausible way under this one shock, so confidence in it rises — for shocks of this kind and size. A pass does not prove the plan is good, and it says nothing about a different shock (a $900 car repair is a lump, not a monthly cut — that is a different probe). A failed verdict would have bounded the plan's claim to the exact conditions it was observed under. Probe before committing, not after.
