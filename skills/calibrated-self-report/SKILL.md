---
name: calibrated-self-report
description: "Calibrate a system's self-reported confidence against realized error per confidence band before letting confidence drive gating, routing, escalation, or correction. Use when a model's confidence will drive a decision or is currently taken at face value."
---

# Calibrated Self-Report

## Purpose
A system's self-reported confidence is worthless until it tracks its realized error. This skill calibrates the report: collect (confidence, actual error) pairs on checkable work, measure the gap per confidence band, fit the reporting standard, and only then let confidence act as a control signal — gating, routing, escalation, correction.

## When to use
- Any system whose confidence will drive a decision (see confidence-gated correction).
- Anywhere a model's "I'm sure" is currently taken at face value.

## When not to use
- On work with no mechanical or expert verdict — there is no realized error to calibrate against.
- As a one-time exercise. Calibration drifts; treat it as a maintained instrument.

## Workflow
1. Choose checkable items with real verdicts (mechanical checker, execution, or scored expert review). Stratify them by difficulty (see stratified scoring); easy-only calibration is fiction.
2. Elicit confidence with every answer: one fixed scale, one fixed position in the output format, no prose hedges.
3. Record the pairs. Bin by reported confidence; compute mean realized error per bin.
4. Measure the calibration gap per bin. Set the reporting standard from the fit — the reference target is **confidence ≈ e^(−|error|)**: near-certain only when error is near zero, decaying as error grows.
5. Correct the reporter: if training, add a calibration term (confidence vs the inverse-error target) alongside the task loss, weighted so it disciplines the report without degrading the work; if prompting, supply the measured bin table as the reporting standard and require confidence in the calibrated format.
6. Re-measure on fresh items. Confidence graduates to a control signal only when per-bin gaps sit inside the stated tolerance.
7. Re-check on a schedule and after any model, prompt, or protocol change.

## Output contract
- The calibration curve: reported confidence vs realized error per bin, on held-out items — never a single summary number.
- The stated tolerance band, and the verdict: inside it (confidence is a control signal) or outside it (confidence is decoration; no gate may consume it).

## Failure modes
- **Prose confidence.** "Fairly confident" cannot be binned, fitted, or gated. Numbers in a fixed format or nothing.
- **Calibrated to the average.** A reporter that says 0.7 on everything can be "calibrated on average" and useless per item. Judge per bin and per item.
- **Gating on unproven confidence.** Consuming the signal before step 6 inverts the skill: the gate inherits every bias the calibration was meant to remove.
- **Frozen calibration.** The mapping was true last month, on that item mix. Drift is the default, not the exception.

## Operating rules
1. Confidence is a measurement, not a mood. It is scored like any other output.
2. No downstream mechanism may consume confidence until calibration is demonstrated on the current item mix.
3. Report the curve. A calibration claim without bins is an anecdote.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Stage I constraint loss (§4.2.1): a confidence-calibration term aligning predicted confidence with the inverse-error target c̃ = exp(−|ŷ − y|), trained jointly with the task loss. Adapted here as a domain-general method.*
