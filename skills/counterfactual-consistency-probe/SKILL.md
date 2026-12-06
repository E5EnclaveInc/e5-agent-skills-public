---
name: counterfactual-consistency-probe
description: "Test a model, simulator, or plan by changing **exactly one intervention** and rerunning: the outputs should move in the plausible direction, by a plausible amount, and everything the intervention should not touch should stay untouched. A failed probe limits confidence in the tested conditions; a pass does not prove causal understanding."
license: MIT
metadata:
  version: "1.1.0"
---

# Counterfactual Consistency Probe

## Purpose
Test a model, simulator, or plan by changing **exactly one intervention** and rerunning: the outputs should move in the plausible direction, by a plausible amount, and everything the intervention should not touch should stay untouched. A failed probe limits confidence in the tested conditions; a pass does not prove causal understanding.

## When to use
- Validating simulators and generators (angle (iii) of [four-angle-validation](../four-angle-validation/SKILL.md)).
- Stress-testing plans and forecasts before committing to them: "what changes if this one input changes?"

## When not to use
- When no plausibility standard can be stated in advance — an unjudgeable probe produces only anecdotes.
- On systems where a rerun is not reproducible enough to attribute the change to the intervention.

## Workflow
1. Run the baseline. Record outputs, and name the **invariants**: the outputs this intervention should not affect.
2. State the plausibility lines in advance: expected direction of movement for affected outputs, rough magnitude class, and the invariant list.
3. Change one intervention only — a dose, a budget, a constraint, a single input; account for stochastic variation through repeated runs. Rerun with everything else identical.
4. Check four things: **direction** (did affected outputs move the plausible way?), **magnitude** (plausible class, not merely nonzero?), **invariance** (did the untouched outputs actually stay put?), **internal consistency** (do the moved outputs still cohere with each other and with the unchanged parts?).
5. Where a grounded comparison exists — matched real cases under the alternative intervention — compare against it and report the distance.
6. Record per-intervention verdicts. Implausible movement is a finding about the system under test, never about the probe.

## Output contract
- The probe report: per intervention — baseline vs counterfactual outputs, direction/magnitude/invariance/consistency verdicts against the pre-stated lines. A worked example on a non-simulator subject — stress-testing a household budget plan — ships with this skill: [worked-example.md](assets/worked-example.md).

## Failure modes
- **Two changes at once.** The movement can no longer be attributed; the probe is void.
- **Self-judged plausibility.** The system that generated the output grading its own counterfactual is a circle. Plausibility lines come from outside: grounded data, domain rules, or an independent judge.
- **Invariants named after the fact.** Anything can look consistent post hoc. Invariants are written before the rerun or they do not exist.

## Operating rules
1. One intervention per probe. Discipline here is the entire evidentiary value.
2. A failed probe bounds the system's claim to the baseline conditions it was actually observed under.
3. Probes are cheap; commitments are not. Probe before committing, not after.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — counterfactual simulation under alternative intervention strategies, with outputs compared against matched real-world groups for plausibility and internal consistency (§2).*
