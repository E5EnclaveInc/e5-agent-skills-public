---
name: event-chain-fidelity
description: "For generated sequences — plans, trajectories, simulations, narratives of events — pointwise accuracy is not enough. The chain itself must match reality's structure: the same events, **in the same order**, with phases progressing coherently and triggers firing at approximately the right times and values. This skill grades the chain, not just the points."
license: MIT
metadata:
  version: "1.1.0"
---

# Event-Chain Fidelity

## Purpose
For generated sequences — plans, trajectories, simulations, narratives of events — pointwise accuracy is not enough. The chain itself must match reality's structure: the same events, **in the same order**, with phases progressing coherently and triggers firing at approximately the right times and values. This skill grades the chain, not just the points.

## When to use
- Evaluating any sequential generation against grounded reference sequences.
- As angle (i) of [four-angle-validation](../four-angle-validation/SKILL.md).

## When not to use
- For unordered outputs (sets, single values) — there is no chain to grade.
- When reference chains cannot be extracted by a stated rule; an impressionistic reference produces an impressionistic grade.

## Workflow
1. Define the event-extraction rule once: what counts as an event, a phase boundary, a trigger. Apply the identical rule to reference and generated chains — extraction asymmetry rigs the grade.
2. Extract the reference chain from grounded data: events, order, phase boundaries, trigger values/times.
3. Extract the generated chain the same way.
4. Score, per chain:
   - **Event recall / precision** — which reference events appear; which generated events are invented.
   - **Order agreement** — are shared events in the reference's order?
   - **Phase progression** — do phases advance coherently, or does the chain stall, skip, or regress?
   - **Trigger deviation** — for matched triggers, the timing and value distance from reference.
5. Name the **first divergence point** on every failing chain. Divergence location is the diagnostic; the score is only the headline.
6. Feed divergence points and their classes into the residual history (in your experiment log).

## Output contract
- The chain scorecard: per-chain and aggregate recall/precision, order agreement, trigger deviations (mean and max), against tolerances stated before scoring. A scorecard template with simple scoring guidance ships with this skill: [chain-scorecard.md](assets/chain-scorecard.md).
- The first-divergence list, by chain.

## Failure modes
- **Pointwise-only scoring.** A chain can sit close to the reference at every sampled time and still have the wrong events in the wrong order. That is a wrong chain with a good average.
- **"All the events occurred."** Order is content. A chain with correct events in swapped order has failed at the thing chains are for.
- **Tolerance creep.** Trigger tolerances widened after seeing deviations. Tolerances are set before scoring or the scorecard is advocacy.

## Operating rules
1. Same extraction rule on both sides, always.
2. Structure first, values second: report order and phase verdicts ahead of numeric closeness.
3. The first divergence point is where debugging starts; grade with that in mind.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the critical event-chain evaluation (§2): simulated chains credited for preserved event order, coherent phase progression, and minimal deviation in trigger timing and values.*
