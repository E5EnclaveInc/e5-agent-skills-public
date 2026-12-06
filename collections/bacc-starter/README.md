# BACC Starter Library — Six Skills for New Agents

Built for the BACC AI Power Class, December 6, 2026 — a first introduction to AI, for people who have at most used free ChatGPT or the $20 version of Claude. Each skill is a short, plain-language guide your agent can follow. No jargon, no assumed knowledge, every skill tryable on a phone. Every skill tells the agent to tailor its work to the person using it: read what it knows about you first, match your level, use your words and your examples, and never assume a fact about you it hasn't been told.

## The six skills

| Skill | What it does |
|---|---|
| [First Prompts](../skills/bacc-starter-first-prompts/SKILL.md) | Talk to your agent so it understands you the first time: who you are, what you want, what good looks like, one job at a time. |
| [Remember Me](../skills/bacc-starter-remember-me/SKILL.md) | Give your agent a memory: one notes file with who you are, what you care about, and what you decided — and what never goes in it. |
| [Turn Talk Into Lessons](../skills/bacc-starter-turn-talk-into-lessons/SKILL.md) | Turn any long conversation into a class: sort the transcript by theme, make a study guide with a quiz, keep every fact tied to its timestamp. |
| [Make Pictures and Video](../skills/bacc-starter-make-pictures-and-video/SKILL.md) | Make pictures, video, and music: describe it plainly, keep one reference for consistency, look at it before you share it. |
| [Automate One Boring Job](../skills/bacc-starter-automate-one-boring-job/SKILL.md) | Automate one repeated job: write the steps down once, check the first run yourself, then let it run on a schedule. |
| [Check Before You Ship](../skills/bacc-starter-check-before-you-ship/SKILL.md) | Check anything before it goes out: read it back, verify names, numbers, and dates, one human look before sending or publishing. |

Start with First Prompts. It is the skill every other skill stands on. Then Remember Me. Then pick the one that matches the job in front of you.

## Install

Each skill is one folder with a `SKILL.md` inside. Copy the folder you want into your agent's skills location, or install with an Agent Skills-compatible installer:

```
npx skills add E5EnclaveInc/e5-agent-skills-public -s 'bacc-starter-*' -a '*' -y
```

Review a skill before you run it. Nothing in this library sends a message, spends money, submits a form, or publishes anything on its own — those always need your word.

## Where these came from

These six are distilled from E5 Enclave Inc.'s working agent library and from the classroom build of December 5–6, 2026 — the five-hour conversation about economic parity that became six lessons, and the program that turns each Sunday's show into the next week's class. The worked example in Turn Talk Into Lessons is that real room: the fiber-optics pay, the Academy's 35,000 applicants, the 16-to-20 plan. The rules in Check Before You Ship are the same gates the working library runs on, written for a first-timer.

## License

MIT. Copyright 2026 E5 Enclave Inc. See the repository [LICENSE](../../LICENSE).
