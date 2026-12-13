---
name: significant-shift-summaries
description: "Compress long histories into short structured summaries only at significant shifts — named triggers such as threshold crossings, regime changes, and verdict flips — and make the summary store the history later steps read, with raw logs archived for verification. Use when a process history outgrows what a step can read."
---

# Significant-Shift Summaries

## Purpose
Long histories — runs, lessons, trajectories, logs — are compressed into short structured summaries, but **only at significant shifts**, not on a fixed schedule. The summaries are stored, retrievable, and become the history that later steps actually read. Raw logs stay archived for verification; they stop being the working context.

## When to use
- Any process whose history outgrows what a step can read (long-running agents, staged training, longitudinal records).
- Wherever raw transcripts or logs are currently stuffed into context by default.

## When not to use
- Short histories that fit comfortably and exactly — summarization only loses information there.
- Where every entry is individually load-bearing (legal-grade records): summarize for navigation, never as the record of truth.

## Workflow
1. Define "significant" per stream **in advance**, as named triggers: threshold crossings, regime changes, first occurrences, verdict/status flips, error-class debuts. Triggers are written down; vibes are not a trigger.
2. A summarizer watches the stream. On a trigger it emits one entry in a fixed schema: what changed, from what to what, when, and why it matters.
3. Entries append to a summary store keyed to the stream. The store is the retrievable history; raw history remains on disk, unloaded.
4. Downstream steps read the summary store. Raw records are pulled only to verify a specific claim the summary makes.
5. Keep the summarizer lightly adapted: a small amount of format training or few-shot examples for schema compliance. Do not over-train it — its general summarization judgment is the asset.
6. Audit periodically: sample stretches of raw history and check trigger recall (did every significant shift get an entry?) and precision (did entries fire on trivia?). A missed shift is a defect in the trigger set; fix the set, not just the entry.

## Output contract
- The trigger set, written.
- The summary store, with its compression ratio against raw history.
- Audit results: trigger recall and precision on sampled history.
- Downstream check: performance with summaries as context vs raw history, by baseline-delta scoring. Summaries that cost accuracy they were meant to save get redesigned.

## Failure modes
- **Summarizing everything.** The store becomes a second raw log with extra steps and less truth.
- **Triggers too tight.** Nothing ever qualifies; the store is empty and steps fall back to raw logs anyway.
- **Free-prose entries.** Downstream steps can't parse them reliably; the schema is the contract.
- **Editorial drift.** Summaries quietly adding interpretation beyond the record. An entry reports the shift; judgment lives elsewhere and is labeled when present.

## Operating rules
1. The trigger set is the skill. Everything else is bookkeeping.
2. Summaries are the working memory, never the evidence. Any claim that matters gets verified against the raw record.
3. Compression is a means; the end is that later steps reason over the *shape* of the history instead of drowning in it.

*Provenance: harvested 2026-10-25 from Chang et al., "Organ-Agents: Virtual Human Physiology Simulator via LLMs," arXiv:2508.14357v1 — the Analyzer (§4.2.2): an agent that monitors all streams, summarizes notable changes when significant shifts occur, stores them for later retrieval as context, and is adapted only lightly for schema-compliant formatting. Adapted here as a domain-general method.*
