---
type: story
id: STORY-002
title: Invite team members by email
source_feature: FEAT-001
status: draft
approved_by:
approved_date:
---

# Story: Invite team members by email

*Fictional example. The company, numbers and details are invented to show the workflow.*

## User story
As an administrator,
I want to invite team members by email, one at a time or from a list,
so that my team can get access without me contacting staff.

## Acceptance criteria
- **Given** I am on the invitations step, **when** I enter one valid email address and send, **then** an invitation email is sent to that address.
- **Given** I have a list of email addresses, **when** I submit the list, **then** each valid address receives an invitation.
- **Given** my list contains an invalid address, **when** I submit it, **then** the invalid address is flagged, no email is sent to it, and the valid addresses are still processed.
- **Given** I submit an empty list, **when** I continue, **then** I see a message asking for at least one address.

## Requirements traced
- REQ-2

## Notes
- How an invited person accepts the invitation is not in this story. Open question: is there a limit on invitations per list?

## Definition of done
- [ ] Acceptance criteria met
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Reviewed and approved
