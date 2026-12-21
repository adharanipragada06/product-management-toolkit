---
type: story
id: STORY-005
title: See validation errors by row
source_feature: FEAT-002
status: draft
approved_by:
approved_date:
---

# Story: See validation errors by row

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to see the row number and reason for every error in my uploaded file,
so that I know exactly what to fix.

## Acceptance criteria
- **Given** I upload a file with errors, **when** validation finishes, **then** each error is listed with its row number and a reason.
- **Given** a file has errors, **when** validation finishes, **then** nothing from the file is imported.
- **Given** a file has no errors, **when** validation finishes, **then** I am told the file passed and can continue to import.

## Requirements traced
- REQ-5

## Notes
- None.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
