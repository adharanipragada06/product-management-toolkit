---
type: feature
id: FEAT-006
title: Security, audit and reliability foundation
source_spec: SPEC-001
status: draft            # draft | approved
approved_by:
approved_date:
---

# Feature: Security, audit and reliability foundation

*Fictional example. The company, numbers and details are invented to show the workflow.*

## Description
The portal uses the existing sign-in system and data standards, logs every setup action, keeps entered information safe during failures, and works with assistive technology.

## Value
Protects customer data and trust, and makes the other features safe to release. It is a precondition for all three success measures.

## Requirements covered
- NFR-1
- NFR-2
- NFR-4
- NFR-5

## Acceptance criteria
- Sign-in uses the existing system. Security team sign-off is obtained before release.
- Every action in REQ-1 to REQ-5 appears in the log with who did it and when.
- No information already entered is lost in failure testing.
- The portal meets WCAG 2.1 AA in an accessibility review.

## Dependencies
- The company's existing sign-in system
- Security and privacy review

## Size and priority
| Size (XS to XL) | Priority | Notes |
|---|---|---|
| M | Must |  |
