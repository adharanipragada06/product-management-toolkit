---
name: create-spec
description: Use when an approved intent exists and the user wants the specification. Reads the intent, checks it is approved, and produces a draft spec with numbered requirements and acceptance criteria. Stops if the intent is not approved.
---

# Create a spec

The spec is stage 2 of 4: intent, spec, features, stories. It turns the approved intent into testable requirements.

## Inputs
- The path to an intent file, such as `01-intent.md`.
- The template at `02-requirements-and-delivery/ai-spec-driven-workflow/templates/02-spec-template.md`.

## Approval gate (do this first)
Read the front matter of the intent. Continue only if `status` is `approved` (ignore capital letters, so `Approved` counts) and `approved_by` is not empty. Otherwise stop, say which condition failed, and do not write any file.

## Steps
1. Read the intent in full.
2. Write requirements that deliver the desired outcome and move the success measures. Number them REQ-1, REQ-2 and so on, and mark each must, should or could. Add non-functional requirements as NFR-1 and so on, each with a measure.
3. Write at least one testable acceptance criterion per requirement.
4. Keep inside the intent's scope. Put anything beyond it under "Out of scope". Put every assumption or unanswered question under "Open questions". Do not invent details.
5. Set `source_intent` to the intent id and `status: draft`. Leave approval fields empty.
6. Save as `02-spec.md` next to the intent.
7. Self-check: each success measure in the intent is supported by at least one requirement, each requirement has acceptance criteria, and no requirement falls outside the scope. List any gap.

## Rules
- Never set `status: approved`.
- Finish by telling the user where the file is and that `create-features` will only run once the spec is approved.
