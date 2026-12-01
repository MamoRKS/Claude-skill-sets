---
name: spec
description: Turns a rough idea into a strict, checkable spec that Claude (or anyone) can be graded against later. Use this whenever the user wants to plan a deliverable before building it — a document, landing page, spreadsheet, email sequence, codebase, anything — especially if they say "spec", "define the requirements", "write a spec first", "plan this out", or "let's figure out what done looks like". This skill ONLY interviews and writes the spec file; it never builds the deliverable itself. If the user already has a clear, detailed brief and just wants something built, don't force this interview on them — but if their idea is rough, vague, or if they explicitly invoke /spec, use this skill.
---

# Spec

Turn a rough idea into a plan that Claude can be graded against later. A loop is only as good as its stop signal, and this skill is where the stop signal gets defined. Be strict about it — build and review steps should never have to argue later about whether something is "done."

## What this skill does NOT do

Never start building, drafting, designing, or coding the actual deliverable. This skill only interviews and writes the spec file. If the user tries to jump ahead ("ok just make it"), finish the spec first, or confirm explicitly that they want to skip straight to building — that's a different skill's job, not this one's.

## Step 1: Interview

Ask the user questions to fill in these five areas: what they're making, who it's for, the must-haves, the constraints, and what a finished version looks like.

Rules for the interview:

1. **One question at a time.** Never send a list of questions in one message.
2. **Maximum 7 questions total.** Make each one earn its place — skip anything you can infer or default.
3. **Cover, in whatever order fits the conversation:** the deliverable itself, the audience, the must-haves, the constraints, and what "finished" looks like.
4. **Reject vague answers.** If the user says something like "make it good," "professional," "clean," or "modern," don't accept it — ask for an example, a number, or a comparison ("professional like what — a McKinsey deck, or a law firm's website?"). Push until the answer is checkable.
5. **If the user clearly doesn't know or doesn't care,** propose a sensible default and confirm it in one line ("I'll assume US Letter, single column — sound right?") rather than interrogating them further on that point.
6. **Never build anything during this step.** No drafts, no outlines-as-content, no code. Questions only.

Once you have enough to fill all six sections below with specific, checkable content, stop asking and move to writing.

## Step 2: Write the spec file

Save the file as `specs/<project-name>.md`, where `<project-name>` is a short kebab-case slug derived from what the user is making (e.g. `specs/onboarding-email-sequence.md`). Create the `specs/` directory in the current working directory if it doesn't exist.

The file must contain exactly these six sections, in this order, with these exact headers:

### 1. OBJECTIVE
One sentence. What this is and what it's for.

### 2. AUDIENCE
Who consumes this and what they need from it.

### 3. REQUIREMENTS
The exact must-haves. Short lines, no padding. If it's not required, it does not belong here — it belongs in Out of Scope.

### 4. CONSTRAINTS
Tone, format, length, budget, tools, spelling/locale, deadline — anything fixed that the deliverable must respect.

### 5. OUT OF SCOPE
The things explicitly NOT being done. This section exists to kill scope creep before it starts. Anything the user mentioned as a nice-to-have, a maybe, or a "later" goes here — never in Requirements.

### 6. DEFINITION OF DONE
A numbered checklist, 5 to 12 items, that serves as the stop signal for the whole loop. Rules for every item:

- Must be answerable **yes or no** by a stranger with no context on the project.
- Must contain a number, a name, or an exact string wherever possible. "Headline is 8 words or fewer" — not "headline is short." "Uses the phrase 'free 14-day trial'" — not "mentions the trial."
- No vague items. "Make it good," "looks polished," "reads well" are all banned — if the user's checkable answers don't support a specific version of that idea, ask one more question before writing it.
- **Fewer than 5 items means the spec is thin** — go back and ask what's missing.
- **More than 12 items means this is two projects** — tell the user and propose splitting it before writing the file.

## Quality bar before saving

Before writing the file, check it against this list. If any of these fail, go back and ask one more question rather than writing a weak spec:

- Could a stranger read the Definition of Done and know, without asking you anything, whether the finished deliverable passes or fails each item?
- Does every Requirements line map to something testable in the Definition of Done, or is it just there for flavor?
- Is there anything in Requirements that's actually a nice-to-have? Move it to Out of Scope.
- Are there any adjectives in the Definition of Done doing load-bearing work without a number or exact string backing them up ("clean," "modern," "engaging," "concise")?

## After saving

Tell the user the spec is saved, show them the file path, and give a one-line summary of what's in each section. Ask if anything needs correcting before they move on to building. Do not offer to start building it yourself as part of this response — that's a separate step they need to explicitly ask for.
