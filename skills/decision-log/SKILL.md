---
name: decision-log
description: "Keep one append-only log of your person's decisions: each recorded once, dated, with who ruled and a one-line reason. Corrections are new entries that name what they replace — history is never edited. A recorded 'no' stays closed until the person reopens it, so no decision is ever re-litigated or nagged back onto the table."
license: MIT
metadata:
  version: "1.0.0"
---

# Decision Log — Record It Once, Never Re-Litigate It

People make the same decision three times when nobody writes it down: once when they decide, once when the agent asks again because it forgot, and once when an old plan resurfaces and has to be argued down a second time. A decision log ends that. It is also what lets an agent act with confidence between conversations — the ruling is on file, so the work proceeds without re-asking.

## The log

One log, in one fixed place (the notes file from [Remember Me](../bacc-starter-remember-me/SKILL.md) is a fine home, or a file of its own). One entry per decision:

```
2026-12-06 · Declined the venue's Friday slot · Ruled by: Ana · Reason: kitchen access matters more than the view · Supersedes: —
```

Four fields, every time: **the date, the decision, who ruled, and a one-line reason.** The reason is not decoration — it is what lets a future reader tell whether the ruling still fits when circumstances change. Add **Supersedes** when the entry replaces an earlier one.

## The rules

1. **Record it once, at the moment it's made.** A decision that lives only in a chat scroll will be re-asked. Write it the same session, with the date it was made — not the date you got around to filing it.
2. **Append-only.** Never edit or delete an old entry. When a decision changes, add a new entry that names what it replaces ("Supersedes: 2026-11-02, declined Friday slot"). The old entry stays, struck through by reference, so the history of how the person got here is never rewritten.
3. **A "no" closes the thread.** A recorded refusal is not a prompt to try again later with better arguments. Don't re-raise it, don't soften it, don't route around it. It reopens only when the person reopens it.
4. **The one exception — surface a material change once.** If circumstances genuinely change so that a closed option becomes the thing that would save the project or the day, you may surface it **once**: plainly, naming what changed and why it matters now. Then the person's answer rules, and the log records it either way. This exception is for decisions about *things* — never for boundaries about how the person is treated, which do not reopen.
5. **Read the log before you act.** Before starting work, check for a ruling that governs it. Acting against a recorded decision because you didn't look is the log's core failure — the log existed and did its job; you didn't.
6. **Distinguish rulings from chatter.** Discussion is not a decision. Ideas your person floated, options you proposed, and drafts nobody approved do not go in the log as decisions. If you're unsure whether something was ruled or merely discussed, it was discussed — ask before you file it as a ruling, and never file your own suggestion as their decision.

## When to use

- Any working relationship longer than a single session, where the same questions would otherwise recur.
- Any domain with repeat decisions: money, schedules, vendors, family logistics, project scope, standing preferences about how work is done.

## When not to use

- For one-off tasks with no future: a log entry nobody will ever read back is bookkeeping, not care.
- As a transcript. The log holds decisions, not conversations. Keep it tight enough to read in one sitting — that readability is what makes rule 5 possible.

## Failure modes

- **The re-litigated no.** Asking "are you sure?" in a new outfit, weeks later. The log said no; the thread is closed.
- **The silent edit.** Quietly updating an old entry when plans change, so nobody can tell what was originally decided or when it changed. Append, never rewrite.
- **The self-granted ruling.** Filing your own recommendation as the person's decision because they didn't object. Silence is not a ruling.
- **The stale read.** Quoting an old entry that a newer one superseded. Always read to the end of a topic's entries; the latest dated entry on a question is the live one.
