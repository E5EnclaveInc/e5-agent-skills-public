# Four-Angle Report — a sample

**Generator under test:** a tool that turns class transcripts into study guides.
**Claim it must support, in one sentence:** "The generated study guides are accurate enough to hand to students without a teacher re-checking every line."
**Pass lines:** set in advance, one per angle, below. A failed angle bounds the claim — it is never averaged away by the other three.

## Angle (i) — Pattern reproduction

- **Method:** 40 factual claims sampled from generated guides; each checked against the transcript it cites.
- **Pass line:** at least 95% of claims found in the transcript, and zero invented claims.
- **Result:** 39 of 40 claims found. One claim — a dollar figure — appears nowhere in the transcript.
- **Verdict: FAIL.** One invented claim breaks the line, however good the other 39 are.

## Angle (ii) — Expert judgment

- **Method:** two teachers rated 10 guides (5 generated, 5 teacher-written, interleaved and blind to source) on realism and coherence, 1–5 each.
- **Pass line:** generated guides average at least 4.0 on both dimensions.
- **Result:** realism 4.5, coherence 4.0.
- **Verdict: PASS.**

## Angle (iii) — Counterfactual consistency

- **Method:** one speaker's stated number in a transcript was changed, the guide regenerated, and the outputs compared. (Run with the counterfactual consistency probe.)
- **Pass line:** the guide's number changes to match, and nothing unrelated changes.
- **Result:** the number changed correctly — but one unrelated claim also changed wording and emphasis.
- **Verdict: FAIL** on invariance.

## Angle (iv) — Downstream transfer

- **Method:** two student groups quizzed from generated guides vs teacher-written guides on the same material.
- **Pass line:** the generated-guide group scores within 5 points of the other group.
- **Result:** within 2 points.
- **Verdict: PASS.**

## Overall verdict

The claim as stated is **not supported**. Two angles pass and two fail, and a failed angle bounds the claim: the guides read well and teach well, but they sometimes invent a figure and sometimes shift unrelated content. The claim shrinks to what the angles support: **"The generated guides are good drafts for a teacher to check — not handouts that skip the check."** Re-validate after any change to the generator; this report does not carry over.
