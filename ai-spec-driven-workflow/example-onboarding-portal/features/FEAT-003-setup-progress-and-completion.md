---
type: feature
id: FEAT-003
title: Setup progress, resume and completion
source_spec: SPEC-001
status: draft            # draft | approved
approved_by:
approved_date:
---

# Feature: Setup progress, resume and completion

*Fictional example. The company, numbers and details are invented to show the workflow.*

## Description
An administrator sees every setup step and its status, can leave and come back to the same place with entries kept, and sees a completion message when all required steps are done.

## Value
Gives administrators clarity on what is left, which reduces stalls and questions to staff. It moves the self-completion and time-to-first-use measures.

## Requirements covered
- REQ-6
- REQ-7
- REQ-11

## Acceptance criteria
- Every step shows not started, in progress or complete, and the status updates as soon as the step is finished.
- After leaving mid-step and returning, the administrator lands on the same step with earlier entries still present.
- When all required steps are complete a completion message is shown. Recording the first successful use is delivered in FEAT-005.

## Dependencies
- FEAT-001 and FEAT-002 (the steps being tracked)

## Size and priority
| Size (XS to XL) | Priority | Notes |
|---|---|---|
| M | Must |  |
