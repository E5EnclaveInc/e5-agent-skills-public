---
name: confidence-gated-correction
description: "Gate an independent residual corrector on a producer's self-estimated confidence: below a calibrated threshold, a corrector that never rewrites returns located, quantified residuals that are applied additively and logged. Use in sequential or multi-step generation where early errors compound and outputs carry or can carry a confidence estimate."
---

# Confidence-Gated Correction

## Purpose
A producer's output carries a self-estimated confidence. A separate corrector — configured or trained independently of the producer — fires only when confidence falls below a set threshold. It returns a **residual**: what is wrong, where, and by how much. The residual is applied to the original output; the corrector never rewrites, and the correction path never perturbs the producer.

## When to use
- Sequential or multi-step generation where early errors compound (forecasting, long derivations, staged plans, simulations).
- Outputs that already carry, or can be made to carry, a confidence estimate.

## When not to use
- Single-shot outputs with no downstream steps that could inherit the error.
- When confidence is uncalibrated — calibrate first (see calibrated self-report); an uncalibrated gate is noise with authority.
- When no grounded history exists for the corrector to estimate residuals from.

## Workflow
1. Require the producer to emit `(output, confidence)` jointly, in one structured record, every time.
2. Set the gate threshold from measured calibration data, not intuition. Record the threshold and the data behind it.
3. Confidence ≥ threshold: pass the output through untouched.
4. Confidence < threshold: invoke the corrector with a fixed input pack — the flagged output, the recent window of prior inputs/outputs, and the residual-history log (past corrections and their outcomes).
5. The corrector outputs only residual estimates, one per element: location, direction, magnitude. Any response that reads as a replacement output is rejected as malformed.
6. Apply additively: `final = original + residual`. Log the correction (input, residual, post-correction outcome) into the residual-history store.
7. Tune or train the corrector independently of the producer, on grounded records. Freeze it during producer updates; re-validate it after any producer change.

## Output contract
- The gate threshold and its calibration basis.
- Correction rate (share of outputs corrected) and post-correction vs pre-correction error on held-out items: the correction path must reduce error, or the gate/corrector is miscalibrated and is itself the defect.
- The residual log, append-only.

## Failure modes
- **Corrector becomes a second producer.** It starts rewriting instead of estimating residuals; independence and auditability are lost.
- **Gate fires on everything.** Threshold set without calibration data — correction cost on every item, and no signal left in the gate.
- **Corrector inherits the producer's blind spots.** Trained only on the producer's own outputs, it cannot see the errors the producer systematically makes.
- **Correction loops.** Correcting a correction compounds drift. One correction pass per output, capped.

## Operating rules
1. Independence is the point: the corrector must have no authorship stake in the output it corrects.
2. Residuals only — additive, located, quantified. A corrector that cannot say *where* and *by how much* has not corrected anything.
3. The gate is an efficiency property and a safety property at once: cheap outputs pass clean, doubtful outputs pay for scrutiny.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Compensator mechanism (§4.2.2): a post-hoc residual corrector, gated by the producer's confidence scores, trained independently of the producer, fed past-correction history. Adapted here as a domain-general method.*
