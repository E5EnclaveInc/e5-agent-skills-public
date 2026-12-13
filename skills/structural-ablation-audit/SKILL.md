---
name: structural-ablation-audit
description: "Audit what each input source earns by removing one source at a time and measuring the performance delta on identical items. Use periodically on mature prompts, modules, or agents, and before adding a new input source."
---

# Structural Ablation Audit

## Purpose
Learn what each input actually earns. Systematically remove **one information source at a time** — a context block, a reference stream, a history input, a tool — and measure the performance delta on identical items. Keep what earns its tokens. Cut what doesn't, on evidence rather than intuition.

## When to use
- Periodically, on any mature prompt/module/agent whose inputs accreted over time.
- Before adding a new input source: the audit table is also the baseline the newcomer must beat.

## When not to use
- On a system still changing daily — audit a stable configuration or the deltas describe a system that no longer exists.
- With item sets too small to resolve the deltas you care about.

## Workflow
1. Freeze the item set, the scorer, and all settings. Items are checkable and stratified (see stratified scoring).
2. Run the full configuration. This is the reference row.
3. For each input source, one at a time: remove exactly that source, rerun identical items, record per-item and aggregate error.
4. Compute the delta per removal, overall and per stratum.
5. Assign dispositions:
   - **Keep** — removal hurts: the source earns its cost.
   - **Cut** — removal is neutral: the source was rent without earnings.
   - **Investigate** — removal *helps*: the source was actively harmful, and the interesting question is why it was there.
6. Check the strata before finalizing any cut: a source neutral overall may be load-bearing on one rare stratum.
7. Re-audit after any major change to items, model, or sources. An ablation table has an expiry date.

## Output contract
- The ablation table: per source — full-config error, ablated error, delta (overall + strata), disposition.
- The resulting configuration, with cut sources removed and the table kept as the receipt.

## Failure modes
- **Removing two sources at once.** Interactions vanish and blame can't be assigned. One at a time, always.
- **Noise read as verdict.** A delta inside run-to-run variation is not evidence. Repeat or enlarge before disposing.
- **Eternal tables.** Last quarter's audit blesses this quarter's different system. Re-audit on change.
- **Auditing only the average.** The paper's own pattern: a removal's cost concentrated in the most volatile subsystems while the aggregate barely moved. Strata first, cuts second.

## Operating rules
1. Every input source is a hypothesis: "this earns its place." The audit is the experiment.
2. A neutral source is cut, not kept for comfort — context spent on nothing is context stolen from something.
3. The table is a receipt: keep it with the configuration it describes.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the structural prompt ablations (§2, Fig. 9): removing one information source at a time (base information, treatment, summary, residual history) from each module and measuring the error delta per system. Adapted here as a domain-general method.*
