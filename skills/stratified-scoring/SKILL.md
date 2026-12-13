---
name: stratified-scoring
description: "Report performance by difficulty or severity stratum, never only in aggregate, with per-stratum counts, scores, and pass lines. Use for every performance report, evaluation, bake-off, and gate verdict, especially when deployment concentrates in hard cases."
---

# Stratified Scoring

## Purpose
Never report a performance number only in aggregate. Report by difficulty/severity stratum, always. Aggregates hide exactly the stratum where the system is failing — and real deployment conditions concentrate in the hard strata, not in the mean.

## When to use
- Every performance report, evaluation, bake-off, and gate verdict. This is a reporting discipline, not an occasional analysis.

## When not to use
- There is no "when not." If a sample is too small to stratify, the honest report says the strata are underpowered — it does not quietly revert to the aggregate.

## Workflow
1. Define the strata **before scoring**: difficulty bands, severity grades, item classes — with written assignment rules an independent scorer could apply.
2. Score per stratum and overall, from the same run.
3. Report the table. The headline is the worst stratum that matters, not the mean.
4. Set per-stratum pass lines where a stratum carries real risk; a gate can pass overall and fail on a stratum, and the stratum verdict governs.
5. Track strata over time. A stratum regression inside a flat aggregate is still a regression, and gets reported as one.
6. Validate under distribution shift the same way: when conditions change (new source, new population, new setting), re-score per stratum — degradation is rarely uniform.

## Output contract
- Every performance claim carries its stratum table: per-stratum n, score, and pass line where set.
- Aggregate-only claims are returned for rework.

## Failure modes
- **Post-hoc strata.** Bands drawn after seeing results can make any failure disappear. Strata are defined before scoring or the table is advocacy.
- **Over-fine strata.** Cells so small each is noise. Merge cells and say so; an honest coarse table beats a precise fiction.
- **Easy-stratum victories.** Aggregate improvement driven entirely by the easy band while the hard band rots. The table exists to catch exactly this; read it.

## Operating rules
1. The mean is a summary, not a verdict. The verdict lives in the strata.
2. Strata definitions are part of the instrument: versioned, written, stable across comparisons.
3. If you would not ship on the worst stratum's number alone, do not ship on the aggregate either.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — severity-stratified evaluation and external validation under distribution shift (§2): performance reported and held per severity stratum and per external cohort, never only in aggregate. Adapted here as a domain-general method.*
