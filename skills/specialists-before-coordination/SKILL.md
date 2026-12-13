---
name: specialists-before-coordination
description: "Build or train each part of a multi-part system solo to measured competence before adding a separately judged coordination stage. Use when designing multi-agent systems or modular pipelines, or diagnosing failures that cannot be localized."
---

# Specialists Before Coordination

## Purpose
In any multi-part system, build or train each part **solo, to measured competence, first**. Coordination between the parts is a second, separate stage — with its own training, its own reward (improvement over the solo system), and its own failure budget. Never train coordination on top of incompetent parts, and never let coordination work masquerade as part-level competence.

## When to use
- Designing any multi-agent system, modular pipeline, or team-of-specialists workflow.
- Diagnosing a multi-part system whose failures can't be localized: if solo competence was never measured, start there.

## When not to use
- Genuinely monolithic tasks with no meaningful decomposition — forcing parts into existence adds coordination cost with nothing to coordinate.
- As a reason to delay integration forever: Stage I ends at a measured line, not at perfection.

## Workflow
1. Decompose into parts, each with solo tasks that are independently checkable.
2. **Stage I — solo competence.** Train/build each part alone on its own task distribution. Measure per-part performance, stratified (see stratified scoring). Gate: every part above its pre-set solo line. A part below the line is fixed or replaced before anything proceeds.
3. Freeze the parts, or slow their change rate to near zero. Coordination tuned against moving parts never converges and never diagnoses.
4. **Stage II — coordination as its own stage.** Add the coordination machinery as separate modules (reference selection, history summarization, correction — see dynamic reference selection, significant-shift summaries, confidence-gated correction). Train/tune them against one reward: baseline-delta improvement over the frozen solo system (see baseline-delta scoring).
5. **Modular maintenance.** A part may be retrained or replaced without retraining the whole — but coordination is re-validated after any part change, every time.
6. Report both levels forever after: solo scorecard per part, and coordination delta, as separate numbers. Never merge them into one system score.

## Output contract
- The solo scorecard: per part, per stratum, against its gate line.
- The coordination delta report: solo-system performance vs coordinated performance on identical items.
- A coordination gain that coincides with a solo regression is reported as what it is: not a gain.

## Failure modes
- **End-to-end from day one.** Nothing is diagnosable; every failure is everywhere. This is the default failure this skill exists to prevent.
- **Load-bearing compensation.** Coordination quietly papering over a broken part until the compensation *is* the system. The solo scorecard exists to catch this; keep taking it.
- **Silent part swaps.** A part is retrained or replaced and coordination is assumed to transfer. It is re-validated, or the system's numbers are historical fiction.

## Operating rules
1. Competence is per-part and measured, or it is asserted.
2. Coordination earns its existence the same way references do: by beating the solo baseline.
3. Modularity is a maintenance property, not an aesthetic one: parts replaceable, coordination re-validated, both levels reported.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the two-stage training design (§4.2): Stage I supervised training of each specialist in isolation (with per-system accuracy reported), Stage II a separately trained coordination layer, enabling modular retraining of individual parts. Adapted here as a domain-general method.*
