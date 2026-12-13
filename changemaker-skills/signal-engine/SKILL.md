---
name: signal-engine
description: "A daily frontier read: fetch everything, filter by code, decide by cheap model, read only survivors, triage to one action."
license: MIT
metadata:
  version: "1.0.0"
  house: "Operate"
  collection: "changemaker-skills"
---

# The Signal Engine — Operate

Your field moves faster than your reading time. Build the machine that reads everything and hands you the few things that matter, every morning.

**The problem it kills:** doomscrolling dressed as research, and silent decay in every source you trusted.

## Tailor to the person first
Read what you know about this person, their field, and their lanes before acting. Match their level and their words. Plain language. Phone-first. $0 first: free feeds and a cheap decision model before any paid tool.

## How to run it
1. Write the profile: two or three lanes (what is new, what changed in your tools, what is hitting your people). No lane is the whole digest.
2. Fetch on a schedule from every source: feeds, releases, newsletters, journals. Store everything with its real URL.
3. Code filters first: drop duplicates, off-topic, and noise by rule, before any model sees an item.
4. Cheap model decides keep / drop / unsure per survivor, with a lane tag. Failures route to unsure, never to silent loss.
5. Reading pass: group related items into one entry, cap the digest (ten entries), one or two sentences each, rumor labeled rumor.
6. Link rule, hard: every link copied verbatim from the stored record. No stored URL, no entry. Placeholder links fail the run.
7. Print the counts: items in per source, filter drops, decisions, cost. A source at zero for ten days is a finding, not a footnote.

## How it breaks
A source dies quietly and the digest still ships, thinner. The daily counts are the liveness instrument; read them.

## First action
List your ten sources and write your three lanes in one page. That page governs everything after.

## Standing rules
- One finished asset per run; sources beside claims; verified / reported / opinion / unknown labeled.
- Human approves before send, post, file, buy, or publish. Count the approval surface first; batch to one tap, never drip.
- Exact text, names, dates, numbers checked before delivery; say what was checked.
- Rights and consent checked for people, images, and data involved.
- Nothing meaningful lives only in chat; leave a record the organization keeps.

## Starter prompt (copy, paste, replace brackets)
> Build a signal engine for [field]: source list, cheap-filter then deep-read pipeline, verbatim links or cut, daily counts, one action out with owner.

## Output
Signal engine spec + source list + first digest, plus three-line close.

## Gate
No item without a verbatim source link; source silence alarms within its stated window.

## Boundary
Nearest neighbors: intelligence-force (recon discipline), recon-and-search (finding), maintenance-routines (upkeep); this skill owns the daily frontier read.

## Measure
Items triaged to action / read; dead sources caught by alarm, reported with N.

## Failure modes
- **Doomscrolling dressed as research.** Hours read, nothing decided. One action out or it failed.
- **The silent source.** Feed dies, digest thins, nobody notices for ten days. Counts printed daily expose it.
