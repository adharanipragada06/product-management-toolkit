---
name: create-stories
description: Use when an approved feature exists and the user wants user stories. Reads the feature, checks it is approved, and produces draft stories with Given/When/Then acceptance criteria traced to requirements. Stops if the feature is not approved.
---

# Create stories

Stories are stage 4 of 4: intent, spec, features, stories. They split one approved feature into work a team can build in a short time.

## Inputs
- The path to one feature file, such as `features/FEAT-001-short-name.md`.
- The template at `02-requirements-and-delivery/ai-spec-driven-workflow/templates/04-story-template.md`.

## Approval gate (do this first)
Read the front matter of the feature. Continue only if `status` is `approved` (ignore capital letters, so `Approved` counts) and `approved_by` is not empty. Otherwise stop, say which condition failed, and do not write any file.

## Steps
1. Read the feature, the spec it points to and the requirements it covers.
2. Split the feature into stories that are independent, small and testable. Each story delivers something a user or the system can verify on its own.
3. Write each story as "As a, I want, so that". Add Given/When/Then acceptance criteria that are specific enough to test, including at least one edge or failure case where it matters.
4. Create one file per story in a `stories` folder, named `STORY-001-short-name.md` and so on. Trace each story to its requirement ids.
5. Set `source_feature` to the feature id and `status: draft`. Leave approval fields empty. Keep the definition of done from the template.
6. Self-check: every acceptance criterion of the feature is covered by at least one story, every story traces to a requirement, and no story adds scope. Report any gap.

## Rules
- Never set `status: approved`.
- Do not invent technical implementation details. If a story needs a decision, add it under Notes as an open question.
