# Changelog

One line per change: the skill, the version, what changed, and why. Newest first.

## 2026-12-13 — Export B (7 skills)

- **confidence-gated-correction (new, v1.0.0).** Gate an independent residual corrector on a producer's self-estimated confidence: below a calibrated threshold, a corrector that never rewrites returns located, quantified residuals that are applied additively and logged.
- **significant-shift-summaries (new, v1.0.0).** Compress long histories into short structured summaries only at significant shifts — named triggers such as threshold crossings, regime changes, and verdict flips — and make the summary store the history later steps read, with raw logs archived for verification.
- **storm-research (new, v1.0.0).** Multi-perspective deep research adapting Stanford OVAL's STORM method (NAACL 2024): run five expert personas, map their contradictions, synthesize a sourced briefing, and peer-review it with confidence scores.
- **crucible (new, v1.0.0).** Prove a sourced deliverable before publishing: check every URL for liveness and real content, verify file-size and page-count claims against the cited files, ground dollar, date, and attribution figures against live sources, read back live state, and record every result in a gated verification ledger.
- **build-signal-engine (new, v1.0.0).** Build a personal signal engine from scratch - a system that reads every source someone cares about each day (changelogs and release notes, communities, feeds, videos, papers), makes a quick decision on every item, lets an LLM read only what survives, and delivers one short digest.
- **city-map-strategy (new, v1.0.0).** Use for content strategy and planning a marketing campaign at the quarterly level: build a city map (Grand Central anchor, at most 3 quarterly destinations, signal lines, passengers, format stops, cadence timetable) that works backwards from goals instead of content-first.
- **eng-discipline (new, v1.0.0).** Install the minimum rigorous engineering discipline for a sprint build: the tests that guard the contract, pull-request hygiene, issue-to-ship loops, and a five-line shipping policy, with everything else explicitly stripped.

## 2026-12-13 — Export C (6 skills)

- **prototype-sprint (new, v1.0.0).** Ship the thinnest thing that proves the signal today — landing page plus signup, no database — then hand production engineering a clean handoff protocol instead of a pile of prototype.
- **revenue-wedge (new, v1.0.0).** Design the fastest path from current assets to the first dollar — the wedge offer, its price, the named first buyer, and the payment method — on the thinnest stack that can accept payment.
- **demand-mining (new, v1.0.0).** Mine public posts and conversations for problems people want solved; rank the themes by willingness-to-pay and speed-to-launch; attach each to an identifiable buyer, a contact path, and a price band.
- **brand-sprint (new, v1.0.0).** Run a time-boxed naming and visual-direction sprint for a new product or company — generate candidate names, score the best by domain, email format, and company-and-product brand fit, adjudicate by scored consensus, then ship the visual direction (voice, hero copy, CTAs, palette, logo directions, implementation-ready design brief).
- **chief-of-staff (new, v1.0.0).** Run a chief-of-staff triage discipline — one intake surface, a standing triage routine across channels and inboxes, delegation to specialist agents, and a hard escalation contract so the human is interrupted only for money, product direction, or judgment calls.
- **public-export (new, v1.0.0).** Export internal agent skills to a public repository without leaking anything and without breaking CI — forensic inventory first, named identifier scrub, credential generalization to environment variables, spec validation, a zero-hit identifier battery, single-commit pushes, CI-green verification after every push, and a consumer install test.

## 2026-12-13 — Export A (6 skills)

- **stratified-scoring (new, v1.0.0).** Report performance by difficulty or severity stratum, never only in aggregate, with per-stratum counts, scores, and pass lines.
- **calibrated-self-report (new, v1.0.0).** Calibrate a system's self-reported confidence against realized error per confidence band before letting confidence drive gating, routing, escalation, or correction.
- **structural-ablation-audit (new, v1.0.0).** Audit what each input source earns by removing one source at a time and measuring the performance delta on identical items.
- **specialists-before-coordination (new, v1.0.0).** Build or train each part of a multi-part system solo to measured competence before adding a separately judged coordination stage.
- **residual-history-input (new, v1.0.0).** Keep a structured append-only log of errors, corrections, and outcomes, and feed the relevant slice back as context on later attempts.
- **dynamic-reference-selection (new, v1.0.0).** Make per-step selection of which reference streams enter a worker's context deliberate, logged, budgeted, and judged by outcome improvement.

## 2026-12-06 — Handoff pass

- **HANDOFF.md (new).** The handoff method as a proper front-door document, styled on the Chancellor project's README (`IAMGODIAM/chancellor`): badge row, the 60-second path, start-here links, the evidence section. Newbie-styled throughout: the six-word envelope (ASK · CLAIMED · DONE · VERIFIED · BLOCKED · HANDOFF) in plain words, a four-line copy-paste template, a filled example, and checklists for both ends of a job. Linked from README and START-HERE.

## 2026-12-06 — Practice pass (how the house actually works)

Added on the Chairman's question — what does the working practice behind this library have that the library didn't? Reviewed: 2026-12-06.

- **claim-verification (new, v1.0.0).** The verification discipline: DONE is a claim, VERIFIED is a stamp from a different seat (or a fresh check against the source); acceptance predicates and evidence; MEASURED / NOT MEASURED labels; the two-question gate (source? record?); "not found" claims must name their scopes; verify the critical foundation before the point of no return.
- **decision-log (new, v1.0.0).** One append-only log of rulings: date, decision, who ruled, one-line reason. A "no" closes the thread and is never re-litigated; a material change may be surfaced exactly once, plainly, and the answer rules. Discussion is never filed as a decision.
- **bacc-starter-first-prompts → 1.2.0.** New agent-facing section, "Be a sounding board, not a cheerleader": plain disagreement over performed agreement, correct a wrong fact once and kindly, label your uncertainty. The stance the whole practice runs on, placed in the foundation skill.
- **E5 Form Protocol pointers.** README, START-HERE, and grant-submission-preflight now point form-shaped work at the E5 Form Protocol (`@e5enclave/e5fp`).

## 2026-12-06 — Adoption pass

The library was audited for its stated purpose — new Muse agents customizing, onboarding with, and improving these skills — and this pass applies the audit's fixes. Reviewed: 2026-12-06.

- **START-HERE.md (new).** An agent-facing start-here path: which tier first and why, how to install, how to verify, a first-hour checklist, and a composition map of how the skills feed each other.
- **customize-a-skill (new, v1.0.0).** The meta-skill the library's purpose promises: what may change in a skill (examples, names, thresholds, voice), what never changes (boundaries, provenance, output contracts without re-testing), how to bump the version, record the change, and test the adapted skill on one real task.
- **grant-submission-preflight → 1.1.0.** Added Purpose, When to use, When not to use, Output contract, and Failure modes sections. Added "Set up your record first," defining the verified record, canonical answers, standing orders, the package log, and the check-first rule in beginner terms, with Remember Me named as the beginner form of the same system. Shipped the field-inventory template its workflow produces (`assets/field-inventory.md`).
- **BACC Starter six → 1.1.0 each.** Added a "Voices in this skill" convention near the top of each: lines to the agent are instructions; parts marked **Say:** are written for the person. Coaching passages are now marked; never-lists and gates are untouched in substance.
- **bacc-starter-remember-me → 1.1.0.** The notes file now has a fixed-place convention, and a filled sample ships with the skill (`assets/my-notes.example.md`).
- **bacc-starter-check-before-you-ship → 1.1.0.** The three checks now ship as a one-page checklist (`assets/pre-ship-checklist.md`). Its gate wording is named the library's canonical boundary statement in the root README; the wording itself is unchanged.
- **bacc-starter-turn-talk-into-lessons → 1.1.0.** Added a fallback for agents with no transcription tool (work from notes or a pasted transcript), and shipped the study-guide template (`assets/study-guide.template.md`).
- **bacc-starter-make-pictures-and-video → 1.1.0.** Added the degraded path for tools that can't take reference images: a written style block, with a three-line example.
- **bacc-starter-automate-one-boring-job → 1.1.0.** Added "When there is no schedule": what a schedule means on different setups, the run-it-when-asked fallback stated plainly, and the rule that a failed run must never fail quietly.
- **four-angle-validation → 1.1.0; counterfactual-consistency-probe → 1.1.0; event-chain-fidelity → 1.1.0.** Cross-references between the evaluation skills are now relative links instead of bare names. Shipped the described-but-absent artifacts: a sample four-angle report, a chain scorecard with scoring guidance, and a worked counterfactual example on a non-simulator subject (a household budget plan).
- **baseline-delta-scoring (stays 1.0.0).** Version string quoted for consistency; shipped the worked delta table its output contract describes (`assets/delta-table.example.md`).
- **README.md.** Links START-HERE.md near the top, lists Customize a Skill, and carries the one canonical boundary statement, with a note that skills reference it rather than restating it.
