---
type: story
id: STORY-004
title: Download the import template and upload a file
source_feature: FEAT-002
status: draft
approved_by:
approved_date:
---

# Story: Download the import template and upload a file

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to download an import template and upload my existing customer data in that format,
so that I can bring my data in without manual entry.

## Acceptance criteria
- **Given** I am on the import step, **when** I choose to download the template, **then** I receive a spreadsheet template.
- **Given** I have a file in the template format, **when** I upload it, **then** validation starts.
- **Given** I upload a file that is not a spreadsheet, **when** the upload is checked, **then** I see a plain-language message and no validation runs.

## Requirements traced
- REQ-4

## Notes
- Requires FEAT-001 (organization exists) and FEAT-006. Which fields the template includes is an open question in the spec.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
