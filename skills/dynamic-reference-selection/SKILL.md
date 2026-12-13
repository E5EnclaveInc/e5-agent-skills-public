---
name: dynamic-reference-selection
description: "Make per-step selection of which reference streams enter a worker's context deliberate, logged, budgeted, and judged by outcome improvement. Use in multi-agent or multi-source work where references sometimes help and sometimes dilute."
---

# Dynamic Reference Selection

## Purpose
When a worker can pull context from several other streams — other agents, corpora, tools, prior runs — *which* references enter context is a per-step decision with measurable consequences, not a fixed pipeline wired once by intuition. This skill makes the selection deliberate, logged, and judged by the improvement it causes.

## When to use
- Multi-agent or multi-source work where context from other streams sometimes helps and sometimes dilutes.
- Any standing "always include X" habit that has never been priced.

## When not to use
- When there is exactly one possible reference, or when the reference set is tiny and uniformly relevant — selection machinery costs more than it earns.
- Without a scorer. Unjudged selection is just discretion with extra steps.

## Workflow
1. Enumerate the candidate reference set, with the cost of each (tokens, latency, attention).
2. Give the selector a compressed decision state, never the raw firehose: the current task state, a significant-shift summary of history (see significant-shift summaries), and the active constraints/interventions.
3. The selector picks a subset for this step — learned policy, heuristic, or human — and the pick is logged with its grounds.
4. Score every pick by baseline-delta (see baseline-delta scoring): did the referenced run beat the unreferenced run on the same work?
5. Promote what earns: sources accumulate an earned-delta ledger. A source with sustained ≤ 0 delta leaves the candidate set.
6. Cap the reference budget. Context is spent, not free; the selector optimizes improvement per unit of context, not coverage.

## Output contract
- The selection log (state, pick, grounds, outcome delta per pick).
- The per-source earned-delta ledger, and the current candidate set with any removals and their numbers.

## Failure modes
- **Reference everything.** Context bloat buries the signal the references were meant to add, and every downstream step pays for it.
- **Fixed references by intuition.** A pipeline wired once encodes one day's guess as permanent architecture.
- **Selector rewarded for agreement.** If picks are judged by whether the worker liked them rather than whether outcomes improved, the selector learns flattery.
- **Stale state.** Selection decisions made on outdated summaries reference the wrong world. The summary feeding the selector is part of the mechanism; keep it current.

## Operating rules
1. Every reference pays rent, measured in outcome delta. No rent, no residency.
2. The pick is a decision: logged, grounded, and reviewable like any other decision.
3. Selection is state-dependent by design — the right references at step 3 are not the right references at step 30.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Correlator (§4.2.2): a policy agent that selects, per step and per state, which external streams a worker references, trained on the improvement those references cause. Adapted here as a domain-general method.*
