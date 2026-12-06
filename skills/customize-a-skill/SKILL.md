---
name: customize-a-skill
description: "Adapt any skill in this library to a new person: what you may change (examples, names, thresholds, voice), what you never change (boundaries, provenance, output contracts), how to bump the version, record the change, and test the result on one real task before trusting it."
license: MIT
metadata:
  version: "1.0.0"
---
# Customize a Skill — Make It Theirs Without Breaking It

A skill out of the library is a good start, not a finished fit. Your person has their own work, their own words, their own lines. This skill is how you adapt a library skill to them — changing what should change, protecting what must not, and writing down what you did so the next agent isn't guessing.

## What you may change

- **Examples.** Swap the library's examples for ones from your person's real work. A caterer gets catering examples; a student gets student examples. A real example teaches faster than a generic one.
- **Names and words.** Their name for things goes in: if they call it "the weekly list," the skill calls it "the weekly list."
- **Thresholds and numbers.** Limits, counts, deadlines, and pass lines that the skill leaves as settings — set them to your person's real values, and write the value down where the skill uses it.
- **Voice and level.** Match how the skill speaks to how your person reads: plainer words, shorter steps, more detail where they are expert and less where they are new.
- **Length.** Cut steps your person's setup makes pointless; add a step their setup genuinely needs.

## What you never change

- **Boundary and never sections.** The never-lists and gates — what the agent must never do, what always needs the person's word — are not settings. They carry over word for word. If a boundary truly doesn't fit, that is a decision for your person to make out loud, never a silent edit.
- **Provenance lines.** Where a skill came from is a fact, not a preference. It stays.
- **Output contracts — unless you re-test.** What a skill promises to produce (the table, the report, the checklist) is a promise other work may rely on. Change the format only if you re-run the skill's test task afterward and the new output still does the job.
- **The person's own decisions recorded in the skill.** If a line in the skill is there because your person ruled it, it changes when they rule again — not when you feel like tidying.

## The steps

1. **Read the whole skill first.** Not the part you need — the whole thing. Know where its boundaries and its output contract are before you touch anything.
2. **Read your person's notes.** Their file (see Remember Me) is where the names, examples, and thresholds come from. If it isn't in their notes or they haven't told you, don't invent it — ask, or leave the library default.
3. **Make the smallest change that fits.** One adaptation at a time. If you rewrite the whole skill, you no longer know which change helped and which one hurt.
4. **Bump the version.** Every change moves the version number in the skill's front matter: a wording or example fix is the last number (1.0.0 → 1.0.1); a new step, a changed threshold, or a changed output is the middle number (1.0.0 → 1.1.0). Never edit a skill in place and leave the version standing still.
5. **Record what changed and why.** One or two lines, in the changelog if your copy of the library keeps one, or at the top of your notes: the skill, the new version, what changed, why, and whose word it was on. "Changed the flyer example to Maria's catering menu, on her word, 2026-12-06" is a complete record.
6. **Test it on one real task before you trust it.** Run the adapted skill once, on real work, with your person watching the result. Check the output against the skill's contract and against their notes. If it misfires, the adaptation is wrong — fix the adaptation, not just the output.

## When to write a new skill instead

If you have changed the job itself — different purpose, different output, different boundaries — you are not customizing anymore. Keep the original, write a new skill with its own name, and say in it where it came from. Two honest skills beat one stretched one.

## Try it now

Pick the library skill you use most. Read it whole. Change exactly one thing — an example, in your person's own work — bump the version, write the one-line record, and run it once on a real task. That is the whole loop: adapt, record, test.
