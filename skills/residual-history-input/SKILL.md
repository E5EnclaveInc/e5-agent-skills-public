---
name: residual-history-input
description: "Keep a structured append-only log of errors, corrections, and outcomes, and feed the relevant slice back as context on later attempts. Use for repeated-attempt work such as generation with correction, repairs, and iterative problem solving."
---

# Residual History as Input

## Purpose
Keep a structured log of errors and corrections — what was wrong, where, what correction was applied, whether it helped — and feed the relevant slice back as **first-class context on later attempts**. Error history is not an archive to be embarrassed by; it is an input the next attempt is measurably worse without.

## When to use
- Any repeated-attempt work: generation with correction, repairs, iterative problem solving, staged training.
- Anywhere diagnoses are currently written into logs that the working system never reads again.

## When not to use
- One-off tasks with no later attempts to inform.
- As a substitute for fixing a recurring error class — the log feeds attempts; recurring classes must also become rules, checks, or training content (step 5).

## Workflow
1. Define the residual record schema: item/output id · error location · error kind/class · magnitude · correction applied · post-correction outcome (helped / didn't / made worse).
2. Append on every detected error and every correction. The log is append-only; corrections to the log are new entries, never edits.
3. At attempt time, retrieve the relevant slice — same error class, same subsystem, recent window — sized to a stated context budget. Relevance is defined in advance, not improvised per attempt.
4. The attempt must reckon with the slice explicitly: which past residuals bear on this attempt, and what they change about the approach. Silent receipt is not use.
5. Mine the log periodically for recurring classes. A class that recurs becomes a rule, a mechanical check, or taught content. The log is a curriculum source, not only a memory.
6. Validate the practice by ablation (see structural ablation audit): remove the slice for a run and measure. If removal costs nothing, the slice selection — not the idea — is wrong; fix the selection.

## Output contract
- The append-only residual log, in schema.
- Per-attempt record: which slice was supplied and how it was reckoned with.
- Error-class recurrence trend: down over time, or explained.

## Failure modes
- **Written, never read.** The log becomes a museum. If no attempt consumes it, the skill is not running.
- **Fed whole.** The entire history crowds out the task itself. Relevance selection and a budget are part of the mechanism.
- **Outcomes not recorded.** Entries without post-correction results teach nothing about which corrections work — the corrector flies blind forever.
- **Blame entries.** The log describes errors and corrections, not culprits. The moment it becomes a personnel file, honest entries stop.

## Operating rules
1. An error that is not in the log will be made again at full price.
2. The slice is context, not scripture: the attempt may override a past correction — and says why when it does.
3. Recurrence is the signal. A single error is an event; the same class three times is a curriculum.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Compensator's residual-history input and its ablation (§4.2.2; §2 ablation results): removing the log of past corrections measurably raised errors, most in the most volatile subsystems. Adapted here as a domain-general method.*
