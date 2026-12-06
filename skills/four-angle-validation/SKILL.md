---
name: four-angle-validation
description: "A simulator, generator, or synthetic-data source is not validated by one metric. Validate from **four complementary angles**: (i) **pattern reproduction** — known structured patterns come back with order and timing intact; (ii) **expert judgment** — domain experts rate realism and coherence, blind to source; (iii) **counterfactual consistency** — under changed interventions, outputs move plausibly and stay internally consistent; (iv) **downstream transfer** — tasks run on the generated output perform near their real-input performance. Each angle catches failures the other three cannot see."
license: MIT
metadata:
  version: "1.1.0"
---

# Four-Angle Validation

## Purpose
A simulator, generator, or synthetic-data source is not validated by one metric. Validate from **four complementary angles**: (i) **pattern reproduction** — known structured patterns come back with order and timing intact; (ii) **expert judgment** — domain experts rate realism and coherence, blind to source; (iii) **counterfactual consistency** — under changed interventions, outputs move plausibly and stay internally consistent; (iv) **downstream transfer** — tasks run on the generated output perform near their real-input performance. Each angle catches failures the other three cannot see.

## When to use
- Before trusting any generator/simulator's output in downstream work.
- When a single headline metric is being offered as proof of quality.

## When not to use
- For outputs with a mechanical ground truth that settles the question directly — check them, don't validate them four ways.
- When no genuine experts exist for angle (ii): say so and mark the angle unmet rather than staffing it with the generator's own authors.

## Workflow
1. Name the claim the generator must support, in one sentence. The angles test the claim, not the generator in general.
2. Build one test per angle, each with its pass line set **in advance**.
3. **Pattern reproduction:** select known pattern instances from grounded data; compare structure — event order, phase progression, trigger timing/values (see [event-chain-fidelity](../event-chain-fidelity/SKILL.md)) — not just pointwise values.
4. **Expert judgment:** blind the source (real vs generated interleaved), collect ratings on named dimensions (realism, coherence), report per-dimension means and the spread.
5. **Counterfactual consistency:** run the probe (see [counterfactual-consistency-probe](../counterfactual-consistency-probe/SKILL.md)); record direction, magnitude, and invariance verdicts.
6. **Downstream transfer:** run the real downstream task/classifier on generated input vs real input; report the performance degradation delta.
7. Verdict: all four angles reported, each against its pass line. A failed angle **bounds the claim** — it is never averaged away by the other three.

## Output contract
- The four-angle report: per-angle method, pass line, result. Transfer degradation stated as a number against a stated bound. A short sample report ships with this skill: [four-angle-report.example.md](assets/four-angle-report.example.md).

## Failure modes
- **Angles that share one test set.** Treat correlated evidence as correlated; where possible use independent tests and report overlap.
- **Unblinded experts.** A rater who knows which output is synthetic is rating their prior, not the output.
- **Counterfactuals without a plausibility standard.** "It changed" is not consistency; the standard is set before the run.
- **The averaged verdict.** Three passes and a failure is a bounded claim, not a 75% pass.

## Operating rules
1. Angles are evidence, not ceremony: each must be capable of failing the claim.
2. The claim shrinks to what the angles support — never the reverse.
3. Re-validate on change: a generator update invalidates the old four angles, it does not inherit them.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the multi-angle evaluation framework (§1, §2): objective pattern reproduction, expert (physician) judgment, counterfactual simulation, and AI-based abstraction via downstream classifiers, with transfer degradation generally within 0.04 AUROC.*
