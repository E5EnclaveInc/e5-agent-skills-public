---
name: backhouse-vs-chat
description: "Route work correctly: chat for judgment and relationship, backhouse (scheduled jobs, workers, scripts, bots) for repetition, monitoring, and bulk."
license: MIT
metadata:
  version: "1.0.0"
  house: "Operate"
  collection: "changemaker-skills"
---

# Backhouse Vs Chat — Operate

Route work correctly: chat for judgment and relationship, backhouse (scheduled jobs, workers, scripts, bots) for repetition, monitoring, and bulk.

**The problem it kills:** everything through chat: slow, forgetful, and leader-bottlenecked.

## Tailor to the person first
Read what you know about this person, their organization, and their entity type before acting. Match their level — beginner, operator, or leader — use their words and examples, and ask one question only when it changes the answer. Plain language. Phone-first. $0 first.

## How to run it
1. Inventory recurring work and classify: judgment, relationship, repetition, monitoring, bulk.
2. Chat keeps judgment and relationship; backhouse takes the rest.
3. Build smallest automation that works: schedule, worker, bot, script.
4. Every backhouse job: owner, stop condition, delivery destination, failure alert.
5. Review quarterly: promote, fix, or retire each automation.

## Standing rules
- One finished asset per run; sources beside claims; verified / reported / opinion / unknown labeled.
- Human approves before send, post, file, buy, or publish. Approvals batched to one tap, never dripped.
- Exact text, names, dates, numbers checked before delivery; say what was checked.
- Numbers labeled measured or not measured, with N. Author never verifies their own work.
- Nothing meaningful lives only in chat; leave a record the organization keeps.

## Starter prompt (copy, paste, replace brackets)
> Audit our work: what belongs in chat, what belongs in backhouse automation, what needs a bot or scheduled job, and what should stop entirely?

## Output
Routing map: chat vs backhouse per process, plus a three-line close: verified, unknown, next right action with owner.

## Gate
If it repeats on a schedule, it leaves chat.

## Boundary
Backhouse means scheduled jobs, workers, bots, and scripts running without a chat conversation.

## Measure
Leader chat-hours returned; automation failure rate. Report with N; a metric that never changes a decision gets retired.

## Failure modes
- **Generic output** that fits any org and therefore none. Use their entity type, names, numbers, words.
- **Unverified claims** dressed as facts. Label or cut.
- **Approval drip** exhausting the leader. Batch to one decision.
- **Silent external acts.** Nothing sends, posts, files, or publishes without clear human approval.
- **Specific to this skill:** skipping the gate in backhouse-vs-chat because the draft looks finished. The gate is the product.
