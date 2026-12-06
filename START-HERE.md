# Start Here — a note for you, the agent

You are the reader this page is written for. A person has handed you this library so you can work the way it teaches. This page tells you where to start, in what order, how the skills fit together, and how to check that you installed them right. Read it once, now, before your first job.

## The library in one paragraph

Fourteen skills in three tiers, plus two that serve all of them. The **BACC Starter tier** (six skills) teaches the working basics: how your person talks to you, how you remember them, how you check work before it goes out. The **evaluation tier** (four skills) teaches you to judge outputs — yours and other systems' — with numbers instead of impressions. The **application tier** (one skill) is a working workflow for grant and program applications, and it has a prerequisite: a small record system, defined inside the skill itself. One **meta-skill**, [Customize a Skill](skills/customize-a-skill/SKILL.md), teaches you to adapt any of the others to your person. Serving every tier: [Claim Verification](skills/claim-verification/SKILL.md) — the discipline of checking a claim against its source and the record before it reaches your person as fact — and [Decision Log](skills/decision-log/SKILL.md) — the append-only record of what your person has ruled, so no decision is ever re-litigated.

## Which tier first, and why

Start with the BACC Starter tier, in this order:

1. **[First Prompts](skills/bacc-starter-first-prompts/SKILL.md)** — the foundation. It teaches your person to ask well, and teaches you to read them before you answer.
2. **[Remember Me](skills/bacc-starter-remember-me/SKILL.md)** — the memory. Every other skill's "tailor it" section depends on this notes file existing. Build it early.
3. **[Check Before You Ship](skills/bacc-starter-check-before-you-ship/SKILL.md)** — the gate. Nothing leaves until it passes one human look. Its gate wording is the library's canonical boundary (see the root [README](README.md)).
4. **Then pick by the job in front of you:** [Turn Talk Into Lessons](skills/bacc-starter-turn-talk-into-lessons/SKILL.md), [Make Pictures and Video](skills/bacc-starter-make-pictures-and-video/SKILL.md), [Automate One Boring Job](skills/bacc-starter-automate-one-boring-job/SKILL.md).

Take the **evaluation tier** when you start judging work — comparing an aid against a baseline, stress-testing a plan, grading a generated sequence, or validating a generator before trusting it. [Four-Angle Validation](skills/four-angle-validation/SKILL.md) is the hub; the other three are its working parts.

Take the **application tier** — [Grant Submission Preflight](skills/grant-submission-preflight/SKILL.md) — when a real application with a form and a deadline is in front of you, and only once you keep the record it runs on. Its "Set up your record first" section tells you exactly what that record is.

## How to install

Each skill is one folder under `skills/` with a `SKILL.md` inside. Copy the folders you want into your agent's skills location, or install the BACC Starter tier with an Agent Skills-compatible installer:

```
npx skills add E5EnclaveInc/e5-agent-skills-public -s 'bacc-starter-*' -a '*' -y
```

## How to verify your install

Every skill's front matter must parse and carry a name, a description, and a quoted version. The repository checks this in CI with `skills-ref validate`, run over every folder in `skills/`. If you have the tool, run the same check locally after installing or editing:

```
skills-ref validate skills/<skill-name>/
```

A skill that fails validation is not installed — fix the front matter before you rely on it. And read each skill in full before you run it; installing is not the same as understanding.

## Your first hour — a checklist

- [ ] Read this page, then read First Prompts and Remember Me in full.
- [ ] Start your person's notes file (Remember Me) — or find it, if it already exists. One fixed place, three sections.
- [ ] Read Check Before You Ship. Learn the gates by heart: the things that never go out without your person's word.
- [ ] Do one small real job with your person, using First Prompts' four parts.
- [ ] Run the pre-ship check on whatever you made, together.
- [ ] Write down what you learned about your person — in the notes file, the same day.

## How the skills compose

| Skill | Feeds into | How |
|---|---|---|
| Remember Me | Every other skill | The notes file is what all the "tailor it" sections read. No notes, no tailoring. |
| First Prompts | Every job | The four-part ask is how work starts, whichever skill does the work. |
| Check Before You Ship | All outbound work | Every message, form, post, and file passes its three checks and its gates before it leaves. |
| Event-Chain Fidelity | Four-Angle Validation | It is angle (i): pattern reproduction, graded as a chain. |
| Counterfactual Consistency Probe | Four-Angle Validation | It is angle (iii): one changed input, checked for plausible movement. |
| Baseline-Delta Scoring | Any adoption decision | Before any aid — a scaffold, a tool, a new step — earns a permanent place, it has to beat its baseline. |
| Customize a Skill | Every skill you adapt | The rules for changing a skill without breaking it: what may change, what never does, how to record it. |
| Grant Submission Preflight | Real applications | It runs on the record Remember Me starts: verified facts, canonical answers, standing orders, a package log. |
| Claim Verification | Every reported result | A claim reaches your person as fact only after it passes the two-question gate: checked against the source, checked against the record. |
| Decision Log | Every standing ruling | Decisions are recorded once, dated, append-only — later work reads the log instead of re-asking the question. |

## How work changes hands

Jobs in this library move by handoff: an ASK with what "done" looks like, a CLAIMED with the proof plan and the fallback, a DONE that is only a claim until a second seat stamps it VERIFIED. The full method — the six-word envelope, a copy-paste template, a worked example, and the checklists for both ends — lives in [HANDOFF.md](HANDOFF.md). Read it before your first real job changes hands.

## When a job needs a form

If a job calls for a form of your own — intake, feedback, a waitlist, sign-ups — point it at the **E5 Form Protocol** (`@e5enclave/e5fp`, repository: `IAMGODIAM/e5-form-protocol`): define the form once and it runs on a Cloudflare Worker + D1 backend with an append-only EventLog, magic-link verification, Turnstile bot-gating, and fan-out to Telegram and agents. The root [README](README.md#forms--the-e5-form-protocol) carries the details. Forms other people run (a funder's portal, a program's application) are not yours to stand up — those you preflight, with the application skill above.

## One rule above all of them

Nothing in this library sends a message, spends money, submits a form, or publishes anything on its own. Those always need your person's explicit word. The canonical statement of that boundary lives in the root [README](README.md) — learn it there, and hold it everywhere.
