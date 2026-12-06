# Changelog

One line per change: the skill, the version, what changed, and why. Newest first.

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
