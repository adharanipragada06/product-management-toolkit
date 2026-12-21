---
type: story
id: STORY-003
title: Assign and change member roles
source_feature: FEAT-001
status: draft
approved_by:
approved_date:
---

# Story: Assign and change member roles

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to give every invited member a role from a defined list and change it before they accept,
so that each person gets the right level of access.

## Acceptance criteria
- **Given** I am inviting a member, **when** I try to send without choosing a role, **then** the invitation is not sent and I am asked to choose a role.
- **Given** I choose a role from the list, **when** I send the invitation, **then** the invitation carries that role.
- **Given** an invitation has not been accepted, **when** I change its role, **then** the new role replaces the old one.
- **Given** an invitation has already been accepted, **when** I view it, **then** the role cannot be changed from this step.

## Requirements traced
- REQ-3

## Notes
- Which roles and permissions must be configurable at setup is an open question in the spec.

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
