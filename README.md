# E5 Agent Skills — Public Collection

A curated, MIT-licensed collection of reusable instructions for AI-assisted work, developed by E5 Enclave Inc. This first collection focuses on evidence-led evaluation and application preparation. The [BACC Starter Library](collections/bacc-starter/README.md) adds six beginner skills for new agents, built for the BACC AI Power Class. The skills are guides, not guarantees; match them to your own context and exercise human judgment.

**New agent? Start here: [START-HERE.md](START-HERE.md)** — which tier to take first and why, how to install, how to verify, a first-hour checklist, and how the skills compose.

**Handing off work? [HANDOFF.md](HANDOFF.md)** — the beginner-friendly handoff method: the six-word envelope (ASK · CLAIMED · DONE · VERIFIED · BLOCKED · HANDOFF), a copy-paste template, and the checklists for both ends of a job.

## Skills

- [Baseline-delta scoring](skills/baseline-delta-scoring/SKILL.md): compare an aid against a matched baseline and expose harms to subgroups.
- [Counterfactual consistency probe](skills/counterfactual-consistency-probe/SKILL.md): test how a model, simulation, or plan responds when one input changes.
- [Event-chain fidelity](skills/event-chain-fidelity/SKILL.md): evaluate the order and timing of generated event sequences.
- [Four-angle validation](skills/four-angle-validation/SKILL.md): evaluate generators using multiple complementary forms of evidence.
- [Grant submission preflight](skills/grant-submission-preflight/SKILL.md): inventory application requirements and ground responses in verified records.
- [Customize a skill](skills/customize-a-skill/SKILL.md): adapt any skill in this library to a new person — what to change, what never to change, and how to record it.
- [Claim verification](skills/claim-verification/SKILL.md): done is a claim, verified is a stamp — acceptance predicates, evidence, second seats, and MEASURED / NOT MEASURED labels.
- [Decision log](skills/decision-log/SKILL.md): record each decision once, dated, append-only — so no ruling is ever re-litigated and no "no" gets nagged back open.

- [Stratified Scoring](skills/stratified-scoring/SKILL.md): Report performance by difficulty or severity stratum, never only in aggregate, with per-stratum counts, scores, and pass lines.
- [Calibrated Self Report](skills/calibrated-self-report/SKILL.md): Calibrate a system's self-reported confidence against realized error per confidence band before letting confidence drive gating, routing, escalation, or correction.
- [Structural Ablation Audit](skills/structural-ablation-audit/SKILL.md): Audit what each input source earns by removing one source at a time and measuring the performance delta on identical items.
- [Specialists Before Coordination](skills/specialists-before-coordination/SKILL.md): Build or train each part of a multi-part system solo to measured competence before adding a separately judged coordination stage.
- [Residual History Input](skills/residual-history-input/SKILL.md): Keep a structured append-only log of errors, corrections, and outcomes, and feed the relevant slice back as context on later attempts.
- [Dynamic Reference Selection](skills/dynamic-reference-selection/SKILL.md): Make per-step selection of which reference streams enter a worker's context deliberate, logged, budgeted, and judged by outcome improvement.

- [Confidence Gated Correction](skills/confidence-gated-correction/SKILL.md): Gate an independent residual corrector on a producer's self-estimated confidence: below a calibrated threshold, a corrector that never rewrites returns located, quantified residuals that are applied additively and logged.
- [Significant Shift Summaries](skills/significant-shift-summaries/SKILL.md): Compress long histories into short structured summaries only at significant shifts — named triggers such as threshold crossings, regime changes, and verdict flips — and make the summary store the history later steps read, with raw logs archived for verification.
- [Storm Research](skills/storm-research/SKILL.md): Multi-perspective deep research adapting Stanford OVAL's STORM method (NAACL 2024): run five expert personas, map their contradictions, synthesize a sourced briefing, and peer-review it with confidence scores.
- [Crucible](skills/crucible/SKILL.md): Prove a sourced deliverable before publishing: check every URL for liveness and real content, verify file-size and page-count claims against the cited files, ground dollar, date, and attribution figures against live sources, read back live state, and record every result in a gated verification ledger.
- [Build Signal Engine](skills/build-signal-engine/SKILL.md): Build a personal signal engine from scratch - a system that reads every source someone cares about each day (changelogs and release notes, communities, feeds, videos, papers), makes a quick decision on every item, lets an LLM read only what survives, and delivers one short digest.
- [City Map Strategy](skills/city-map-strategy/SKILL.md): Use for content strategy and planning a marketing campaign at the quarterly level: build a city map (Grand Central anchor, at most 3 quarterly destinations, signal lines, passengers, format stops, cadence timetable) that works backwards from goals instead of content-first.
- [Eng Discipline](skills/eng-discipline/SKILL.md): Install the minimum rigorous engineering discipline for a sprint build: the tests that guard the contract, pull-request hygiene, issue-to-ship loops, and a five-line shipping policy, with everything else explicitly stripped.

- [Prototype Sprint](skills/prototype-sprint/SKILL.md): Ship the thinnest thing that proves the signal today — landing page plus signup, no database — then hand production engineering a clean handoff protocol instead of a pile of prototype.
- [Revenue Wedge](skills/revenue-wedge/SKILL.md): Design the fastest path from current assets to the first dollar — the wedge offer, its price, the named first buyer, and the payment method — on the thinnest stack that can accept payment.
- [Demand Mining](skills/demand-mining/SKILL.md): Mine public posts and conversations for problems people want solved; rank the themes by willingness-to-pay and speed-to-launch; attach each to an identifiable buyer, a contact path, and a price band.
- [Brand Sprint](skills/brand-sprint/SKILL.md): Run a time-boxed naming and visual-direction sprint for a new product or company — generate candidate names, score the best by domain, email format, and company-and-product brand fit, adjudicate by scored consensus, then ship the visual direction (voice, hero copy, CTAs, palette, logo directions, implementation-ready design brief).
- [Chief Of Staff](skills/chief-of-staff/SKILL.md): Run a chief-of-staff triage discipline — one intake surface, a standing triage routine across channels and inboxes, delegation to specialist agents, and a hard escalation contract so the human is interrupted only for money, product direction, or judgment calls.
- [Public Export](skills/public-export/SKILL.md): Export internal agent skills to a public repository without leaking anything and without breaking CI — forensic inventory first, named identifier scrub, credential generalization to environment variables, spec validation, a zero-hit identifier battery, single-commit pushes, CI-green verification after every push, and a consumer install test.

## BACC Starter Library

Six beginner skills for new agents, built for the BACC AI Power Class (December 6, 2026). Plain language, no jargon, every skill tryable on a phone. See the [library README](collections/bacc-starter/README.md).

- [First Prompts](skills/bacc-starter-first-prompts/SKILL.md): talk to your agent so it understands you the first time.
- [Remember Me](skills/bacc-starter-remember-me/SKILL.md): give your agent a memory it can use.
- [Turn Talk Into Lessons](skills/bacc-starter-turn-talk-into-lessons/SKILL.md): turn any long conversation into a class.
- [Make Pictures and Video](skills/bacc-starter-make-pictures-and-video/SKILL.md): make pictures, video, and music with your agent.
- [Automate One Boring Job](skills/bacc-starter-automate-one-boring-job/SKILL.md): automate one repeated job, check the first run, then let it run.
- [Check Before You Ship](skills/bacc-starter-check-before-you-ship/SKILL.md): one human look before anything goes out.

## The boundary — the library's canonical statement

Some things never go out without your explicit word, every single time: sending money, submitting a form or application, messaging another person, publishing to the public, and anything with your name signed to it. The agent can prepare all of it. It cannot send any of it. That line never moves.

This is the one canonical boundary statement for the whole library (its home is [Check Before You Ship](skills/bacc-starter-check-before-you-ship/SKILL.md)). Skills reference this statement rather than restating it; where a skill's own wording differs in detail, this statement governs.

## Forms — the E5 Form Protocol

When a job in this library needs a form — an intake, a feedback form, a waitlist, an application you run yourself — the house infrastructure is the **E5 Form Protocol** (`@e5enclave/e5fp`, repository: `IAMGODIAM/e5-form-protocol`). Define a form once and it stands up a Cloudflare Worker + D1 backend that validates submissions, writes an append-only EventLog, verifies by magic-link email, blocks bots with Turnstile, and fans out to Telegram and your agents. No SaaS, no lock-in, no per-seat billing — you own the data.

```bash
npm i @e5enclave/e5fp
```

A skill may prepare a form and point people at it. Submitting anything through one still sits behind the boundary above: the agent prepares, the person sends.

## Use

Each directory contains an Agent Skills `SKILL.md`. Copy a selected directory to your agent's skill location, or use an Agent Skills-compatible installer with this repository. Review instructions before running them. The application skill does not authorize submission, access to private data, or other external actions.

## Provenance and scope

This public collection is an independently curated export of E5's private skills library, not a GitHub fork of its private history. The four evaluation skills acknowledge a research inspiration within their own files; applicability to a new domain must be checked independently. The content is a starting point, not a certified evaluation tool or guarantee of outcomes.

Copyright 2026 E5 Enclave Inc. MIT license; see [LICENSE](LICENSE).
