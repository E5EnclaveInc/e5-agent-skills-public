---
name: crucible
description: "Prove a sourced deliverable before publishing: check every URL for liveness and real content, verify file-size and page-count claims against the cited files, ground dollar, date, and attribution figures against live sources, read back live state, and record every result in a gated verification ledger. Use before publishing or enshrining any archive, catalogue, research report, or page with external links and figures."
---

# Crucible Verification Gate

Text-only method: every gate below is a procedure to carry out with whatever
retrieval and file-inspection tools are at hand. No scripts are bundled or
required; the ledger is the receipt.

- Use this gate before publishing or enshrining any sourced deliverable, such as an archive, catalogue, research report, or page with external links and figures.

- Use this gate to vet untrusted source material before incorporating it.

- Verify against the source, never against the confidence of the author or another agent.

- Treat quality as the checklist, not the mood of the model.

## Run the source gates

- List the sources first, as an HTML file, a URL list, or a claims.json file of figures to check.

- Probe every URL for liveness and real content: it must resolve and return the expected material, not an error, login, or parked page.

- Settle size and page-count claims against the cited file itself: measure the actual file and compare with the claim.

- Check dollar, date, and attribution claims against live sources retrieved for the purpose, not against memory.

- Merge every result into a verification ledger (a structured record, rendered readably) that lists each item, its check, its status, and its evidence.

- Ship only PASS, MATCH, and SUPPORTED results.

- Reject BROKEN, MISMATCH, and CONTRADICTED results, attach the reason, and requeue the fix or cut the item.

- Hold NEEDS_EYES, NEEDS_SOURCE_CHECK, and UNVERIFIABLE results for a named decision instead of shipping them.

## Verify against live state before calling work complete

- Re-read the current live state after the work, not the plan, the dry run, or the intended state.

- Compare the readback against the current scene or record, including items the plan did not touch that share the space, band, page, or collection.

- Treat a dry run pass as a hypothesis only, because a live system can judge a destination, a file, or a placement against its current state under stricter rules than the dry run modeled.

- Audit the full inventory that could collide with the work before firing, and record the count audited beside the count placed.

- Stop and restate the result when the live readback differs from the intended result, and name the difference instead of using the word complete.

- Verify labels that carry meaning, such as compass orientation, stage order, or version, against an independent live view before reporting them as fact.

- Check the age of any snapshot, cache, or frozen knowledge file used as evidence, and report its date beside any claim drawn from it.

- Look at the finished artifact firsthand when it is visual, and record what the eye check found separately from what the mechanical checks found.

## Check deliverable specs at the receiving surface

- Read the size, dimension, and format requirements from the receiving form, portal, or publisher before producing the deliverable, not after delivering it.

- Record the required width, height, format, and maximum file size for each variant before generation or export.

- Probe each delivered file for its actual width, height, format, and file size, and compare each value against the recorded requirement.

- Stop the batch on the first mismatch, fix the export, and re-probe before producing further variants.

- Never present an upscale, a recompression, or a ratio change as the native ordered spec without recording that change and who decided it.

## Status taxonomy

- PASS, MATCH, and SUPPORTED mean verified and eligible to ship.

- BROKEN, MISMATCH, CONTRADICTED, and ERROR mean failed, rejected, and requeued.

- NEEDS_EYES means a 200 that reads like an error, login, or parked page, or a 401 or 403 that is likely a datacenter bot block on a real page.

- UNVERIFIABLE means the claim could not be settled mechanically.

- NEEDS_SOURCE_CHECK means the claim is not mechanically checkable and goes to live-source checking or to agent judgment.

## Doctrine baked in

- Verify against the source, never the confidence of the author.

- Keep what survives verification and exclude only what fails the evidence test, not what is merely unfavorable.

- Reject a failure instead of flagging it for later, attach the reason, requeue it, and run the gate again.

- Keep ledger.json append-only as the receipt of what was checked and what was caught.

## Alternatives for better results

- Run the live state readback through a second independent reviewer when the deliverable is a submission, a publish, or an irreversible placement.

- Shrink the first run to one proving unit, verify that unit live, and only then run the full batch.
