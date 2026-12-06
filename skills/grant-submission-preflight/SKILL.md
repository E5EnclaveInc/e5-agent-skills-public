---
name: grant-submission-preflight
description: "Preflight a grant or program application form before its deadline by inventorying every required field at package time, filling each field from the verified record, and staging the few user-only items as one early gate."
license: MIT
metadata:
  version: "1.1.0"
---
# Grant and Program Submission Preflight

## Purpose

Preflight a grant or program application form before its deadline: inventory every required field when the application package is built — not on submission day — fill each field from the verified record, and stage the few items only the applicant can supply as one early gate. The deadline discipline is the point: everything the form will ask is known while there is still time to act on it.

## When to use

- Preparing a grant, program, or fellowship application that has a fixed form and a hard deadline.
- Any application where some answers already exist in the applicant's records and a few items can only come from the applicant.

## When not to use

- When there is no fixed form or no deadline — this is a form-and-deadline discipline, and without both there is nothing to preflight.
- As authorization to submit. This skill prepares the package. Submitting still needs the applicant's explicit word, every time.

## Set up your record first

This skill runs on a small record system. If you don't have one yet, build it before the first application — it takes an hour, and every application after the first gets faster. If you are brand new to keeping records, start with the beginner form of the same system: one notes file with who the applicant is, what they care about, and what they decided — see [Remember Me](../bacc-starter-remember-me/SKILL.md). The four pieces:

- **The verified record.** Your one trusted place for facts about the applicant that have been checked against a source — a prior filing, a certificate, an official letter, the applicant's own confirmed statement. A fact is verified when you can name where it came from. If a fact isn't in the record with a source, it isn't verified yet.
- **A canonical answer.** The one approved wording for a fact that comes up again and again — a legal name, a work-authorization status, a founding date, a mission sentence. Written once, checked once, then reused word for word, so ten applications never give ten slightly different answers.
- **A standing order.** A decision the applicant made once, in advance, that covers a whole class of judgment calls — for example, a decide-don't-ask order: "for fields the record already answers, decide from the record and note the choice; don't ask me again." A standing order is what lets you fill a field without a fresh question. It is always changeable by the applicant, and every choice you make under it gets noted.
- **The package log.** One running note per application: which fields were filled, where each answer came from, what was decided under a standing order, and what is still missing. You write in it the same session you do the work, so the next application — or the next agent — can see exactly what happened.

One rule ties the pieces together, the **check-first rule**: before you ask the applicant anything, check the record. Ask only what the record doesn't answer.

## Inventory the form at package time

- Open the actual submission form and list every required field, upload, and attestation when the application package is built, not on submission day.
- If a form in the package is one your side runs — an intake, a letter-of-support form, a waitlist alongside the application — the house protocol for standing it up is the **E5 Form Protocol** (`@e5enclave/e5fp`, repository: `IAMGODIAM/e5-form-protocol`): define it once; submissions land in an append-only EventLog you own. Forms the funder runs are inventoried, never rebuilt.

- Record each field with its exact wording, its format limit, and where its answer will come from.

- Treat a gate condition that defers the field walk to submission time as a defect and move the walk to package time.

- Check for fields the package draft does not mention, such as demo links, founder videos, exact financial figures, and beneficiary counts.

- Use the field-inventory sheet that ships with this skill — one row per field: [field-inventory.md](assets/field-inventory.md).

## Fill from the verified record first

- Fill every field the verified record already answers before asking the user anything, following the check-first rule in memory, prior filings, and canonical answers.

- Never ask the user a question the filed record answers, such as work authorization or citizenship where a standing canonical answer exists.

- Decide judgment call fields from the verified record where a standing decide-don't-ask order covers them, and note the choice in the package log as changeable.

- Never invent a figure, experience, or stance for a field the record does not cover.

## Stage the user-only gate early

- Collect the fields only the user can supply into one list, such as an exact bank balance, a founder video file, or lived experience wording in their own voice.

- Present that list once, as a single staged gate, while time remains to act on it before the deadline.

- Name the deadline and the exact items still missing in that one gate instead of repeating partial asks across the deadline evening.

- Verify that every file the form requires actually exists on this machine, and flag any deck or attachment that cannot be found while there is still time to rebuild it.

## Submit and confirm

- Submit only with the applicant’s explicit authorization, when no required field is empty or invented; capture the confirmation text or reference the portal returns.

- Report a missed deadline plainly with the fields that blocked it, and keep the completed package and field inventory together for the next cycle.

- Add any new user-only field type the form revealed to the package checklist the same session, so the next application inventories it at package time.

## Alternatives for better results

- Walk a saved copy or preview of the form when the live form cannot open until the submission window, and recheck the inventory against the live form before submitting.

- Run the preflight again after any gate review adds conditions, because a new condition can introduce a field the first inventory missed.

## Output contract

- The completed field inventory: every required field, its source, and its status (filled from the record / staged as user-only / still missing).
- The package log for the application, with every standing-order choice noted as changeable.
- On submission: the confirmation text or reference the portal returns, kept with the package.

## Failure modes

- **Inventory at submission time.** Walking the form on deadline day turns every surprise field into a crisis. The walk happens at package time or the preflight has failed before it starts.
- **Asking what the record answers.** Every question the filed record already answers spends the applicant's attention and teaches them to ignore the real gate when it comes.
- **Inventing to fill a gap.** A plausible figure with no source is worse than an empty field flagged early — it can be submitted, and it can be checked.
- **The scattered gate.** User-only items dripped out as partial asks across the deadline evening, instead of one staged list presented while time remained.
- **The missing file.** A required deck or attachment that does not exist on this machine, discovered at submit time instead of at inventory time, when it could still have been rebuilt.
