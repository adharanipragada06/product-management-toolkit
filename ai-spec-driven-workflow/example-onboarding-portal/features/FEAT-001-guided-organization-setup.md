---
type: feature
id: FEAT-001
title: Guided organization setup
source_spec: SPEC-001
status: approved
approved_by: Archana Dharanipragada
approved_date: 2026-12-20
---

# Feature: Guided organization setup

*Fictional example. The company, numbers and details are invented to show the workflow.*

## Description
An administrator completes the first part of setup in guided steps: confirming the organization's account details, inviting team members and assigning each a role.

## Value
Gets customers through the core setup steps without waiting for a staff member. It moves the time-to-first-use and self-completion measures.

## Requirements covered
- REQ-1
- REQ-2
- REQ-3

## Acceptance criteria
- Account details are entered in a guided step. Required fields cannot be left blank and a confirmation page shows the details before saving.
- Team members can be invited by email, one at a time or from a list. Invalid addresses are flagged and not sent.
- Every invitation has a role from the defined list, and the role can be changed before the invitation is accepted.

## Dependencies
- FEAT-006 (sign-in, audit logging and data protection must exist first)

## Size and priority
| Size (XS to XL) | Priority | Notes |
|---|---|---|
| M | Must |  |
