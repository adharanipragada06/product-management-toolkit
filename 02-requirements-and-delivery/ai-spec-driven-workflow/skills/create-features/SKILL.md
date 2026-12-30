---
name: create-features
description: Use when an approved spec exists and the user wants features. Reads the spec, checks it is approved, and produces draft feature documents that together cover every requirement. Stops if the spec is not approved.
---

# Create features

Features are stage 3 of 4: intent, spec, features, stories. They group spec requirements into deliverable capabilities.

## Inputs
- The path to a spec file, such as `02-spec.md`.
- The template at `02-requirements-and-delivery/ai-spec-driven-workflow/templates/03-feature-template.md`.

## Approval gate (do this first)
Read the front matter of the spec. Continue only if `status` is `approved` (ignore capital letters, so `Approved` counts) and `approved_by` is not empty. Otherwise stop, say which condition failed, and do not write any file.

## Steps
1. Read the spec in full, including the intent it points to.
2. Group the requirements into features that a user would recognize as a capability. Keep each feature small enough to deliver on its own.
3. Create one file per feature in a `features` folder next to the spec, named `FEAT-001-short-name.md`, `FEAT-002-short-name.md` and so on.
4. In each feature, list the requirement ids it delivers, the value and the success measure it moves, feature-level acceptance criteria consistent with the spec, dependencies, and a size from XS to XL.
5. Set `source_spec` to the spec id and `status: draft`. Leave approval fields empty.
6. Self-check: every REQ and NFR appears in at least one feature, no feature adds scope that the spec does not have, and dependencies between features are listed. Report any requirement left uncovered.

## Rules
- Never set `status: approved`.
- Finish by telling the user which files were created and that `create-stories` will only run on a feature once it is approved.
