---
name: prune-master-files
description: Prunes resolved, superseded, and abandoned material out of Direction.md, Memory.md, and Glossary.md, preserving whatever it removes or replaces as an approved proposal in archived/. Use when the user asks to prune, clean up, compact, or shorten the master files, or says Direction.md, Memory.md, or Glossary.md has grown unwieldy — and offer it proactively when an experiment result answers all or part of a standing Open Question, when an approved proposal supersedes a line in Direction.md, when Working Context holds items pointing at notes that no longer exist, when Glossary.md contains stale, duplicate, or misleading entries, or when the master files have grown long enough that reading them in full is a chore. An item that is still live but has partly changed is updated rather than dropped, and an overlong or unclear one may be reworded without changing what it says.
---

# prune-master-files

## Purpose

`Direction.md`, `Memory.md`, and `Glossary.md` only ever grow. Decisions pile up, questions stay
open long after something answered them, and `## Working Context` keeps
leftovers from sessions gone by. That costs more than it looks — these files are repeatedly read by the vault's skills, so dead weight in them
is paid for again and again.

This skill removes what is *provably* finished and preserves it as an approved
proposal in `archived/`. Nothing is lost; it is moved off the hot path. An item
that is still live but has partly changed — a question half answered, a limit
that has moved — is updated rather than dropped whole, so what still holds stays
in the file. An item that is merely overlong or unclear may be reworded, too.

## What may be pruned, and under whose authority

This skill invents no permissions. Each target keeps the authority `AGENTS.md`
already assigns it.

| Target | Editing it is | Gate |
|---|---|---|
| `Memory.md` `## Working Context` | ordinary upkeep — `AGENTS.md` has stale items removed immediately | apply directly, but still record it |
| `Memory.md` `## Open Questions` | a *change* — `AGENTS.md` says do not auto-prune | proposal |
| `Direction.md` — **all sections**, including `## Topic`, `## Goal`, `## Confirmed decisions`, `## Scope`, `## Constraints` | a *change* — the baseline is never edited without an approved proposal | proposal |
| `Glossary.md` — **all sections and entries**, including definitions, source links, categories and organizational text | a *change* — existing codes and their meanings must remain traceable | proposal |

All of `Direction.md` and `Glossary.md` is eligible for removal, update,
rewording, or necessary structural cleanup under an approved proposal. For
`## Topic` and `## Goal`, reflect an already established decision or clarify
existing meaning; if the work requires deciding a new research direction rather
than recording an established one, offer `review-direction` instead.

For `Glossary.md`, correct stale definitions or source links, consolidate
redundant entries, and reorganize categories when useful. Preserve the meaning
and traceability of codes used in live or historical notes, experiments,
filenames, and results. An archived defining note alone is not evidence that a
code is obsolete. Remove an entry only with evidence that no dependent material
requires it, or when an equivalent retained entry preserves its meaning and
lookup path. Do not silently redefine or reuse a code. If safe cleanup would
require changes outside these master files, leave it unresolved and identify
the dependencies for a separate proposal.

## Out of scope

- **`Memory.md` `## Conventions`.** Standing rules; `AGENTS.md` says never
  auto-prune them. Change an item only when the user names it explicitly.
- **Notes in the pipeline folders.** A superseded note moves to `archived/`
  whole — ordinary vault work, not this skill.

## The evidence bar

"This looks old" is not a reason to remove anything. The skill records what has
already been settled — elsewhere in the vault, or by the user — and never
settles anything itself. Every proposed removal or update carries a verdict and
a link that proves it, and a verdict may cover a whole item or only part of one:

| Verdict | Evidence required |
|---|---|
| **Resolved** | the note, experiment result, or decision that answers it — `[[linked]]` |
| **Superseded** | the newer `Direction.md` line, or the approved proposal that replaced it |
| **Abandoned** | the archived note, or the direction revision that dropped that branch |
| **Expired** | what changed — a date passed, a resource limit moved, a tool went away |

**No evidence, no proposal.** An item that merely smells stale goes on the
`Unresolved` list and stays in the file. This rule is the whole reason the skill
is safe to run.

A rewording — an overlong or unclear item restated in fewer or plainer words —
needs no evidence, because it must not change what the item says. Label it as
a rewording so it is reviewed as one. In `Direction.md`, where a slight shift in
meaning moves the baseline, leave an item alone when in doubt.

## Procedure

### Phase 1 — survey and propose

1. **Read the targets in full** — `Direction.md`, `Memory.md`, and `Glossary.md`.
2. **Gather evidence.** Read `notes/`, `experiments/` (their `## Results` and
   `## Problems` especially), `references/`, the recent `journal/` reports, and
   `proposals/` plus `archived/` — those last two are where supersession is
   recorded.
3. **Classify every item** as one of:
   - `keep` — still live as written.
   - `remove` — finished; verdict + evidence.
   - `update` — part of it is finished or has changed; verdict + evidence, and
     the line as it will read.
   - `reword` — still live, but clearly overlong or unclear; the line as it will
     read, meaning unchanged.
   - `unresolved` — looks finished, but cannot be evidenced.
4. **Check the blast radius.** Before proposing any change to `Direction.md`
   or `Glossary.md`, check cross-references and dependencies across all three
   master files, live and archived notes, and relevant experiment metadata,
   filenames and tracked workspace code or registry entries. Check old and new
   code meanings, aliases, heading links, and collisions. If a change would
   break a dependency, drop it from the slate and say why. Treat consolidation
   as an update with evidence; meaning-preserving reorganization is a rewording
   and must preserve links. Never edit dependent notes or workspace files in
   this skill.
5. **Write one proposal** covering the whole run (template below), present it in
   chat, and **stop**. Nothing is edited in this phase.

### Phase 2 — execute on approval

6. **Apply the concrete edit** exactly as written, and nothing more.
7. **Sweep the `## Working Context` items** listed as direct-apply. They needed
   no approval, but they are in the proposal anyway so that one file records
   everything this run changed.
8. **Move the proposal to `archived/`**, keeping its filename. It is now the
   record of what changed in the master files and why.
9. **Report.** What changed in each file, where the record lives, and the
   `unresolved` list for the user to rule on.

## Proposal note template

`## Concrete edit` quotes every removed passage **verbatim**, and every updated
or reworded line both before and after. That is deliberate — once archived, this
proposal *is* the record, so it has to carry the full text rather than a line
reference.

```markdown
---
id: prop-NNNN
created: YYYY-MM-DD
tags: [proposal, prune]
source: "prune-master-files YYYY-MM-DD"
related: ["[[evidence-note]]"]
---

## Proposed change
<!-- What leaves or changes in which files, in one or two sentences. -->

## Target
`Direction.md`, `Memory.md`, `Glossary.md` (list only those affected)

## Concrete edit

### Direction.md — ## Confirmed decisions
> <the removed line, verbatim>

- **Verdict** — superseded
- **Evidence** — [[note-or-proposal]]; one line on how it replaced this.

### Memory.md — ## Open Questions
> <the removed question, verbatim>

- **Verdict** — resolved
- **Evidence** — [[exp-NNNN-...]] `## Results`; one line on what answered it.

### Memory.md — ## Open Questions (updated, not removed)
> **Before** — <the item as it stands, verbatim>
>
> **After** — <the item with only the evidenced part changed>

- **Verdict** — resolved in part
- **Evidence** — [[exp-NNNN-...]] `## Results`; what it settled, and where any
  new wording comes from.

### Memory.md — ## Working Context (applied directly, no approval needed)
> <the removed item, verbatim>

- **Verdict** — expired; what changed.

### Direction.md — ## Scope (reworded, meaning unchanged)
> **Before** — <the item as it stands, verbatim>
>
> **After** — <the same meaning, in fewer or plainer words>

- **Why** — what made it overlong or unclear.

### Direction.md — ## Topic or ## Goal (updated or reworded)
> **Before** — <original passage, verbatim>
>
> **After** — <revised passage>

- **Verdict / Why** — established decision with evidence, or meaning-preserving rewording.
- **Dependency check** — <affected links and notes, and why they remain valid>.

### Glossary.md — <section / code>
> **Before** — <original entry or passage, verbatim>
>
> **After** — <retained or revised text; omit for removal>

- **Verdict / Why** — <evidence for removal or update, or meaning-preserving rewording>.
- **Dependency check** — <where the code is used and how its meaning and links remain traceable>.

## Unresolved — needs your call
<!-- Items that look finished but could not be evidenced. Quote each, and say
     what would settle it. These stay in the files untouched. -->

## Status
Pending review.
```

If nothing is provably finished, say so plainly instead of manufacturing a
slate. "The master files are carrying their weight; here are two items I could not
settle either way" is a useful outcome.
