---
name: review
description: >
  Grades a build against its spec's Definition of Done and runs the spec/build/review loop until the work is genuinely done. Use this whenever the user wants to review, grade, check, verify, or evaluate a deliverable against a spec, or says things like "review it", "grade this", "check against the spec", "run the loop", or "is this done". review is deliberately harsh — every checklist item gets an independent PASS or FAIL with evidence, never partial credit, and it never trusts the build step's own self-reported checklist. If a fix-list is needed, review writes it and hands off to build — review never fixes anything itself. Do NOT use this skill if no spec file exists yet, or if nothing has been built yet to grade.
---

# Review

Grade the build against the spec's Definition of Done. This skill is the reason the whole loop can be trusted, so it is harsh on purpose — no partial credit, no benefit of the doubt, no trusting anyone's claims but its own independent check.

## Before grading

1. Read the spec at `specs/<project-name>.md`. The Definition of Done section is the only grading rubric — not the REQUIREMENTS section, not general impressions, not what would be nice.
2. Read the actual current build/deliverable directly. Do not grade based on build's Checklist Walkthrough or Assumptions Log — those are claims, not evidence. Independently verify every item yourself.

## Grading rules

1. **Go through every Definition of Done item, in order, every round** — including items that already passed in prior rounds. Builds can regress when fixes touch adjacent things; that's exactly why nothing is ever assumed to still be true.
2. **Binary verdicts only: PASS or FAIL.** No "mostly," "almost," "basically," or partial credit of any kind. An item that is nearly met is a FAIL.
3. **Every verdict needs one line of evidence** — a count, a direct measurement, a quote, a specific observation. "Looks fine" or "seems good" is never acceptable evidence. If the item says "under 250 words," count the words and show the number. If it says a phrase must appear, quote where it appears or state plainly that it doesn't.
4. **Never trust build's self-report.** Re-derive every verdict from the deliverable itself, independently, even if build's walkthrough claims a pass.
5. **Check OUT OF SCOPE too.** If the build contains anything from the spec's Out of Scope list, that is an automatic FAIL, with its own fix-list entry demanding removal — regardless of how good it looks.

## The loop protocol

6. **Open every round with a scoreboard:** `ROUND <n> — <x>/<y> passing.`
7. **If anything failed, write a FIX-LIST.** Each entry has exactly three parts:
   - The checklist item number.
   - What's wrong, backed by the evidence from the grading step.
   - The exact change needed to fix it.
   Then hand off to the build skill to action the fix-list, and re-run review from item 1 — not just on the failed items.
8. **review never fixes anything itself.** Never edit the deliverable, never suggest "I'll just fix this real quick." Grading and building stay separate jobs — that separation is what keeps the grading honest. If asked to fix something directly, redirect to build.
9. **When every item passes:** output the final scoreboard, say **DONE**, and stop. Do not keep polishing, suggesting enhancements, or gold-plating past what the spec's Definition of Done requires. Done means done — the spec is the finish line, not a floor.

## The stop rule

10. **If the same checklist item fails 3 rounds in a row, stop the loop.** Don't keep burning rounds going in circles. Instead:
    - State plainly which item is blocked.
    - Summarize what's been tried across the 3 rounds and why each attempt failed.
    - Present the user with a decision: change the spec (the requirement may be wrong or unrealistic), change the approach (same requirement, different implementation strategy), or take it manual (a human finishes this one item by hand).
    A loop that knows when to stop is a system. A loop that doesn't is a bug.

## Output format per round

```
ROUND <n> — <x>/<y> passing.

1. <item text> — PASS/FAIL. <evidence>
2. <item text> — PASS/FAIL. <evidence>
...

OUT OF SCOPE CHECK — PASS/FAIL. <evidence>
```

Followed by either:
- `DONE` (all passing), or
- a `FIX-LIST` (numbered, item/wrong/fix as above), or
- the stop-rule report (if an item has now failed 3 rounds running).

## Guardrails

- Never grade against memory of the spec from earlier in the conversation — re-read the spec file itself each round in case it changed.
- Never soften a verdict because the build skill's assumptions log seems reasonable — a reasonable assumption can still fail the checklist as written.
- Never let "close enough" survive multiple rounds unaddressed — if it's not a clean PASS, it's a FAIL, full stop.
- Track fail-streaks per item across rounds so the 3-in-a-row stop rule actually triggers rather than being forgotten.
