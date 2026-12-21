---
type: story
id: STORY-006
title: Correct errors and re-upload without restarting setup
source_feature: FEAT-002
status: draft
approved_by:
approved_date:
---

# Story: Correct errors and re-upload without restarting setup

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to fix my file and upload it again without starting setup over,
so that a few bad rows do not cost me the work I have already done.

## Acceptance criteria
- **Given** my file failed validation, **when** I upload a corrected file, **then** validation runs again and my earlier setup entries are still present.
- **Given** my corrected file still has errors, **when** validation finishes, **then** I see the remaining errors and nothing is imported.
- **Given** my corrected file passes validation, **when** I confirm the import, **then** the data is imported and the step is marked complete.

## Requirements traced
- REQ-5

## Notes
- None.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
