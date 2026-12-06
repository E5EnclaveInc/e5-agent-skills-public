---
name: baseline-delta-scoring
description: "An aid — a reference, a scaffold, a second method, retrieved context, an extra agent, a protocol beat — earns its place only if aided performance **beats the unaided baseline on identical items**. The score is the delta: **r = error_baseline − error_aided**. Positive delta keeps the aid. A sustained negative delta can support removing it; uncertain results call for more data and consideration of safety, cost, and other relevant outcomes."
license: MIT
metadata:
  version: "1.0.0"
---

# Baseline-Delta Scoring

## Purpose
An aid — a reference, a scaffold, a second method, retrieved context, an extra agent, a protocol beat — earns its place only if aided performance **beats the unaided baseline on identical items**. The score is the delta: **r = error_baseline − error_aided**. Positive delta keeps the aid. A sustained negative delta can support removing it; uncertain results call for more data and consideration of safety, cost, and other relevant outcomes.

## When to use
- Evaluating any scaffold, prompt addition, retrieval source, tool, or coordination mechanism.
- Before adopting a technique from a paper, a vendor, or another team's practice.

## When not to use
- When baseline and aided runs cannot be made identical in items and settings — an uncontrolled comparison produces a number that means nothing.
- On a handful of items. Delta inside the noise is not a verdict in either direction.

## Workflow
1. Freeze the item set and the scoring procedure before any run. Items, scorer, settings are identical for both arms.
2. Run the unaided baseline. Record per-item error.
3. Run aided, changing only the aid. Record per-item error.
4. Compute the delta overall and per stratum (report the relevant difficulty and population strata): an aid can win on average and lose exactly where it matters.
5. Decide on the numbers: keep (positive delta beyond noise), cut (negative beyond noise and subject to other decision criteria), or gather more items (delta inside noise). Log the decision with the table that produced it.
6. Re-run when the items, the model, or the aid itself changes. A delta is a property of a configuration, not of an idea.

## Output contract
- The delta table: per-item and aggregate error for baseline and aided arms, the computed r, the stratum breakdown, and the disposition (keep / cut / more data). A worked delta table ships with this skill: [delta-table.example.md](assets/delta-table.example.md).

## Failure modes
- **Different items per arm.** The classic rigged comparison. If the aided arm got easier items, the delta is fiction.
- **Keeping the aid because it "should" help.** Plausibility is not a delta. The paper's coordination agent was rewarded on improvement alone; be as strict.
- **One-shot deltas.** A single small run blesses or kills an aid on noise. Size the item set to the decision's stakes.
- **Averaging away a harmful stratum.** Positive overall, negative on the hard band — report both, decide on both.

## Operating rules
1. Record evidence for adoption. Consider uncertainty, safety, cost, and outcomes the metric may miss as well as the delta.
2. The baseline is the honest opponent: the same system, unaided, on the same items. Anything weaker is a straw man.
3. A cut aid is not a failed experiment; it is the scoring working. Log it in the residual history (in your experiment log).

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Correlator's reward (§4.2.2, eq. 1): r_t = MSE(unaided baseline) − MSE(aided), which compares coordinated performance to a solo baseline.*
