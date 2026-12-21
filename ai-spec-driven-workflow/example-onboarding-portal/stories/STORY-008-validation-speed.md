---
type: story
id: STORY-008
title: Validate large files within the time limit
source_feature: FEAT-002
status: draft
approved_by:
approved_date:
---

# Story: Validate large files within the time limit

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want validation of a large file to finish in a reasonable time,
so that I can wait for the result instead of abandoning setup.

## Acceptance criteria
- **Given** a file of up to 10,000 rows, **when** I upload it, **then** validation completes within 2 minutes.
- **Given** validation is running, **when** it takes more than a few seconds, **then** I see that it is in progress.

## Requirements traced
- NFR-3

## Notes
- The 10,000-row limit is an assumption flagged in the spec. Confirm the largest realistic import.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
