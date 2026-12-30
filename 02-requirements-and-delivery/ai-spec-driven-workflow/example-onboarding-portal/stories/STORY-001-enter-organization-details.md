---
type: story
id: STORY-001
title: Enter and confirm organization details
source_feature: FEAT-001
status: draft
approved_by:
approved_date:
---

# Story: Enter and confirm organization details

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator at a new customer organization,
I want to enter my organization's account details in a guided step and review them before saving,
so that I can finish the first setup step without help from staff.

## Acceptance criteria
- **Given** I am on the account details step, **when** I leave a required field blank and continue, **then** the step does not advance and the missing field is marked with a clear message.
- **Given** I have filled in all required fields, **when** I continue, **then** a confirmation page shows every entered detail before anything is saved.
- **Given** I am on the confirmation page, **when** I choose to go back and edit, **then** my entries are kept and I can change them.
- **Given** I confirm the details, **when** the save completes, **then** the step is marked complete.

## Requirements traced
- REQ-1

## Notes
- Which account fields are required is an open question in the spec (data fields).

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
