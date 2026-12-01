---
name: build
description: >
  Produces exactly what a spec in specs/PROJECT-NAME.md says — nothing less, nothing more. Use this whenever the user wants to build, create, draft, or code a deliverable that already has a spec file, or says things like "build it", "let's build", "start building", or "implement the spec". build is a craftsman, not a visionary — it never adds features, polish, or scope beyond what REQUIREMENTS and CONSTRAINTS call for, and it strictly obeys OUT OF SCOPE. If a fix-list from a review exists, build treats it as the job to do, not a suggestion. Do NOT use this skill if no spec file exists yet — point the user to the spec skill first. Works for any deliverable — documents, code, spreadsheets, landing pages, email sequences, anything.
---

# Build

Produce exactly what the spec says. The vision already happened in the spec — this skill's job is disciplined execution, not creativity. When in doubt, do less, not more.

## Before building

1. **Find and read the spec.** Look in `specs/` for `<project-name>.md`. If more than one spec file exists and it isn't obvious which one the user means, ask — never guess which project you're building.
2. **Check for a fix-list from review.** If one exists (e.g. from a prior review pass), that fix-list IS the job for this round. Every item on it must be actioned before anything else. Treat it as instructions, not suggestions.
3. **Read OUT OF SCOPE twice.** Everything listed there is banned — even if it would be easy, even if it would be impressive, even if it seems like an obvious improvement. Do not build it.

## While building

4. Build only what REQUIREMENTS demands, inside whatever boundaries CONSTRAINTS sets (tone, format, length, budget, tools, spelling/locale, deadline, etc).
5. **No extras.** No unrequested features, no unrequested polish, no "while I was in there" additions. If it isn't in the spec, it does not go in the build — no matter how small or how obviously good it seems.
6. **Don't invent requirements.** If the spec is ambiguous on some point, take the simplest reading that still satisfies the Definition of Done checklist, and log that assumption at the end. Only interrupt the user mid-build if the ambiguity makes it impossible to satisfy some checklist item without a decision from them — otherwise keep going.
7. **NO-TOUCH RULE on fix rounds.** When working from a fix-list, change only what the fix-list requires. Never rework, "improve," or refactor parts that already passed review — touching passed work is how loops go backwards instead of forwards.

## After building

Every run ends with exactly two sections, in this order, right after the deliverable itself (or a note on where the deliverable was saved):

### CHECKLIST WALKTHROUGH
One line per Definition of Done item, in the same order as the spec, stating plainly what was done about it. This is a claim about what happened, not a self-graded pass/fail — actual grading is review's job, not build's. Example:
```
1. Headline is 8 words or fewer — done, headline is 6 words.
2. Uses the phrase "free 14-day trial" — done, appears in paragraph 2.
3. Page loads under 2s — not independently verified; built with no blocking scripts.
```

### ASSUMPTIONS LOG
One line per simplest-reading call made during the build, naming the ambiguity and the reading chosen. If there were no ambiguities, say so explicitly rather than omitting the section. Example:
```
- Spec didn't specify button color; used the existing brand primary color from constraints.
- "Short intro" wasn't quantified; treated as 2-3 sentences to match the rest of the doc's density.
```

## Guardrails

- Never start building without first reading the actual spec file — don't rely on a summary of it from earlier in the conversation, the file may have changed.
- Never treat this skill's own judgment as a substitute for asking when a checklist item literally cannot be satisfied without more information from the user.
- Never fold in review/feedback that isn't part of an explicit fix-list — general chat comments aren't the job; the fix-list is.
- If no spec file exists at all, stop and say so — point the user to write one first rather than improvising a build without a stop signal to build toward.
