---
name: create-intent
description: Use when the user wants to write the first document of the spec-driven workflow, an intent, from rough notes about a problem or opportunity. Produces a draft intent from the intent template. Never approves it.
---

# Create an intent

The intent is stage 1 of 4: intent, spec, features, stories. It states the problem and the desired outcome, not the solution.

## Inputs
- The user's notes or a short description of the problem.
- The template at `02-requirements-and-delivery/ai-spec-driven-workflow/templates/01-intent-template.md`.

## Steps
1. Read the user's notes and the template.
2. Check that you can fill these from what the user said: problem, who is affected, desired outcome, at least two success measures, scope in and out. If any are missing, ask at most five short questions in one message, then continue with the answers. Do not invent facts.
3. Fill every section of the template. Keep the problem and outcome free of solution detail. Put anything uncertain under "Risks and open questions".
4. Set `status: draft`. Leave `approved_by` and `approved_date` empty.
5. Choose the next free id (INT-001, INT-002, and so on) and save the file as `01-intent.md` in the folder the user names, or in a new folder named after the product.
6. Self-check: every template section is filled, success measures are measurable, and nothing in scope describes a specific solution. List any gap you could not close.

## Rules
- Never set `status: approved`. Approval is a human action: the reviewer edits `status`, `approved_by` and `approved_date`.
- Do not copy the user's notes word for word. Rewrite them into clear, concise wording.
- Finish by telling the user where the file is and that the next skill, `create-spec`, will only run once the intent is approved.
