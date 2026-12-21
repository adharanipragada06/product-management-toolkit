---
type: story
id: STORY-007
title: Route an unprocessable upload to staff
source_feature: FEAT-002
status: draft
approved_by:
approved_date:
---

# Story: Route an unprocessable upload to staff

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to be told why my file cannot be processed and to send it to staff,
so that I am not stuck when automatic validation cannot handle my file.

## Acceptance criteria
- **Given** an upload cannot be processed automatically, **when** the failure occurs, **then** I see a plain-language reason.
- **Given** I see that reason, **when** I choose to route the upload to staff, **then** a staff task is created.
- **Given** a staff task was created, **when** I return to the step, **then** I can see that the request was sent.

## Requirements traced
- REQ-10

## Notes
- Which channel staff requests arrive in is an open question in the spec.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
