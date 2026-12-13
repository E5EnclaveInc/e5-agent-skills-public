---
name: public-export
description: Export internal agent skills to a public repository without leaking anything and without breaking CI — forensic inventory first, named identifier scrub, credential generalization to environment variables, spec validation, a zero-hit identifier battery, single-commit pushes, CI-green verification after every push, and a consumer install test. Use whenever publishing, open-sourcing, or updating a public skills or code repo from private sources.
---

# Public Export — Shipping Private Skills to a Public Repo

Private skill libraries accumulate private context: real account identifiers,
internal hostnames, home-directory paths, credential plumbing, and names that
were never meant to be public. Publishing them safely is a pipeline, not a
copy. Run the steps in order; no step skips.

## The pipeline

1. **Forensic inventory before touching anything.** Index the full corpus —
   every tree the material lives in — dedupe by content, and note licenses.
   Classify each item: original / adapted (attribution travels in the file) /
   vendored third-party (never launches under your name) / hold. The decision
   list for a human is short and explicit; everything else moves.
2. **Stage fresh, never edit production.** Build the export tree from scrubbed
   copies in a staging directory. Production sources stay untouched unless a
   human separately rules on a production-side scrub.
3. **Scrub in the export, with a named-scrub list.** Generic patterns are not
   enough: keep a per-skill list of the specific identifiers known to live in
   that source (account IDs, example entities, real addresses, internal
   hostnames, path prefixes, credential-plumbing imports) and verify each one
   is gone or parameterized.
4. **Credential generalization.** Anything that read private credential
   plumbing is rewritten to documented environment variables
   (`<SERVICE>_API_KEY` and the like), with a per-skill setup table in the
   SKILL.md. If a source calls an endpoint that cannot be verified against
   current public docs, remove the unverifiable part rather than shipping a
   guess.
5. **Conform and validate.** Frontmatter follows the Agent Skills spec: the
   `name` matches the directory, and the `description` (at most 1024
   characters) says what the skill does and when to use it. Validate every
   skill with a spec validator; zero failures is the gate, not a sample.
6. **Identifier battery on the full staged tree.** Search the whole tree for
   the categories that leak: government and tax identifiers, phone numbers,
   entity registration numbers, internal domains and hostnames,
   home-directory paths, private package names, API-key shapes, session or
   credential markers, and personal names or handles that should not appear
   publicly. Zero hits is the gate. Read any remaining hit in context before
   judging it — formatting strings and detector examples are not leaks, but
   document deliberate exceptions (for example in a SECURITY.md) rather than
   leaving them unexplained.
7. **Repo skeleton.** An install-first README with a generated skill index
   (a script generates it — never hand-maintain the table), a changelog,
   contribution notes, a security policy, a license, any marketplace or
   plugin manifest the ecosystem expects, and CI that runs validation plus a
   secret scan.
8. **Push as one commit.** Use a real git push, or the host's Git data API
   (blobs → tree → commit → ref update). Never push file-by-file through a
   per-file contents API: every commit fires CI, so N files means N runs and
   N notifications. Content-addressed blob syncs are idempotent and resume
   cleanly after network drops; add retry-with-backoff around API calls.
9. **Verify CI green — actually look.** After the push, read the CI runs for
   the new HEAD and confirm success before reporting anything. A pushed tree
   is not a shipped tree; contents can look right while every CI run fails.
10. **Verify the consumer path.** Do a fresh scratch install with the
    ecosystem's installer and count what lands. Confirm non-skills are not
    detected as skills: directory scanners discover any `SKILL.md`, so name
    authoring templates something else (e.g. `skill-template.md`) and keep
    them outside the skills tree.
11. **Discovery submissions.** File index requests with the ecosystem's
    directories and curated lists, following each one's contribution format
    exactly. Public text stays in the publishing institution's voice.
12. **Release.** Tag and publish release notes from the changelog once CI is
    green and the install test passes.

## CI secret-scan notes

- Check whether your secret scanner's hosted action has licensing terms for
  your repo type before relying on it; a scanner that refuses to run can
  look identical to a leak failure in notifications. Running the scanner's
  CLI directly in the workflow avoids that class of surprise.
- Handle false positives with a scoped allowlist (rule + path, with a
  comment saying why) — never by disabling the scan, and never by mangling
  readable code to appease it. Formatting constants in key-handling code are
  the classic case.
- Reproduce CI failures locally with the same tool and version before
  changing anything; the CI log is the ground truth.

## Hard rules

- Zero-hit battery and 100% validation before any push. No exceptions for
  "just docs."
- One commit per wave. If a push dies mid-run, check remote state before
  rerunning; content-addressed syncs are idempotent, per-file pushes are not
  resumable.
- Attribution for adapted work travels in the file, prominently. Vendored
  third-party work does not ship under your name at all.
- Held items stay held on their stated condition (authorship unconfirmed,
  decision pending) — a wave shipping is not implied consent to include them.
