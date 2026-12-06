<div align="center">

# HANDOFF

[![skills](https://img.shields.io/badge/skills-14-blue)](#start-here)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![start here](https://img.shields.io/badge/start-START--HERE.md-orange)](START-HERE.md)
[![verification](https://img.shields.io/badge/claims-checked%20by%20read--back-purple)](#the-evidence)

</div>

**The beginner-friendly way to hand work to an agent — and get it back verified.**

A handoff is how a job moves from one pair of hands to another without anything getting lost: what the job is, what "done" looks like, what to do if it gets stuck, and what proof comes back. This library runs on handoffs. This page is the whole method, in plain words, with a template you can copy.

## The 60-second path

1. **Copy the template** below. Fill in the four lines — two minutes, no more.
2. **Hand it to your agent.** Paste it in the chat, or save it where your agent reads its jobs.
3. **When the work comes back, check the proof, not the promise.** The reply should name what was done and show the evidence.
4. **Stamp it.** If the proof holds up, the job is VERIFIED. If it doesn't, it goes back with one clear note about what's missing.

## Start here

- [START-HERE.md](START-HERE.md) — the agent's front door: which skill first, how to install, how to verify
- [README.md](README.md) — the library itself: every skill, the boundary, the E5 Form Protocol
- [Claim Verification](skills/claim-verification/SKILL.md) — why DONE and VERIFIED are different words
- [Decision Log](skills/decision-log/SKILL.md) — where the rulings from a handoff get recorded

## The envelope — six words that run every handoff

Every handoff, from a two-line ask to a week-long project, moves through the same states. Learn the six words and you can run any of them:

| Word | Plain meaning |
|---|---|
| **ASK** | The job, stated once, with what "done" looks like. |
| **CLAIMED** | "I've got it" — plus how I'll prove it, and what I'll do if I get stuck. |
| **DONE** | The worker says the work happened. This is a *claim*, not a fact yet. |
| **VERIFIED** | A different pair of eyes checked the proof and it held. Only now is it a fact. |
| **BLOCKED** | Stuck — with the reason named and what would unblock it. Never a silent stall. |
| **HANDOFF** | The job moves to someone else, carrying everything above with it. Nothing restarts from zero. |

Two rules ride on the envelope everywhere it goes:

- **The worker never stamps their own work VERIFIED.** A second seat — another agent, a checker, or you — reads the evidence and applies the stamp. Working alone, the floor is a fresh check against the source, labeled as self-checked.
- **BLOCKED is a respectable state.** A named block with a named unblocker is good work. A quiet stall is the only real failure.

## The template

Copy this. Four lines is a complete handoff:

```
TASK:        <the job, in one sentence>
DONE LOOKS LIKE: <what proves it — the file, the number, the screenshot, the reply>
IF STUCK:    <the fallback — try X, then ask; never guess past this line: ___>
BRING BACK:  <the evidence to return with the work>
```

## A filled example

```
TASK:        Make the spring flyer for the bakery class.
DONE LOOKS LIKE: a one-page PDF, class name + date + price on it, readable on a phone.
IF STUCK:    if the logo file won't open, use the text name instead and tell me; never invent a price.
BRING BACK:  the PDF, and one line saying which photo you used.
```

The reply comes back: **DONE**, with the PDF attached. You open it, the date and price match the class sheet — **VERIFIED**, and the ruling ("logo file is broken, use the text name") goes in the [decision log](skills/decision-log/SKILL.md) so the next flyer doesn't re-ask it.

## Checklists

**Before you hand off:**

- [ ] The task is one job, stated in one sentence.
- [ ] "Done looks like" names proof you can actually check.
- [ ] The fallback says what to do when stuck — and what never to guess.
- [ ] Anything with a deadline, a price, or a name on it is written down, not remembered.

**When the work comes back:**

- [ ] The evidence matches "done looks like" — open it, don't skim it.
- [ ] Numbers were checked against the source, not against the worker's summary.
- [ ] It gets its stamp: VERIFIED, or back with one clear note.
- [ ] Any ruling made along the way is in the decision log, dated.

## The rules that never move

- The boundary: an agent can prepare anything; sending, spending, submitting, and publishing always need the person's explicit word. The canonical statement lives in the [README](README.md#the-boundary--the-librarys-canonical-statement).
- A "no" recorded in the decision log stays closed until the person reopens it.
- A claim that hasn't been checked is labeled NOT MEASURED — never dressed up as a fact.

## The evidence

Every claim this library makes about itself is checkable in this repository: the skills are the files under [`skills/`](skills/), the changes are the [CHANGELOG](CHANGELOG.md), and the versions are in each skill's front matter, validated in CI with `skills-ref validate`. If a number on this page ever disagrees with the files, the files are right and this page gets corrected — that's the method working as intended.

---

*HANDOFF.md — the handoff method of the E5 Agent Skills library. Style and envelope adapted from the Chancellor project (`IAMGODIAM/chancellor`, `IAMGODIAM/chancellor-bridge`), where the same six words govern long-running agent work.*
