---
type: intent
id: INT-001
title: Customer self-service onboarding portal
status: Approved            # draft | approved
approved_by: Archana Dharanipragada
approved_date: 12/20/2026
---

# Intent: Customer self-service onboarding portal

*Fictional example. The company, numbers and details are invented to show the workflow.*

## Problem or opportunity
New business customers wait about two weeks to go live because every setup step runs through a staff member: account creation, user invitations, data import and configuration. Customer success and support teams spend most of their time on repeat setup work, and customers often stall waiting for answers. Growth is making this harder, since each new customer adds the same manual workload.

## Who is affected
- New business customers, mainly the administrators who set up their organization's account.
- Customer success managers, who guide each setup.
- Support agents, who answer setup questions in the first weeks.

## Desired outcome
A new customer administrator can complete setup on their own, in guided steps, and reach their first successful use of the product without waiting for staff. Staff step in only for exceptions.

## Success measures
| Measure | Baseline | Target |
|---|---|---|
| Time from signed contract to first successful use | 14 days | 3 days |
| Share of customers completing setup without staff help | 20% | 70% |
| Setup-related support tickets per new customer in the first 30 days | 6 | 2 |

## Scope
**In scope**
- Guided setup for a new organization: account details, invitations for team members, and role assignment
- Bulk import of existing customer data from a standard file
- A progress view showing which steps are complete
- Help content inside the setup flow
- A way for customers to ask for staff help from within the flow

**Out of scope**
- Changes to pricing, contracts or billing
- Onboarding for individual end users (this covers organization administrators only)
- Integrations with third-party systems
- Migration of data from legacy systems that need custom work

## Constraints and assumptions
- Customer data must be handled under the company's existing security and privacy standards.
- The portal reuses the existing sign-in system rather than introducing a new one.
- Assumes most customers can supply their data in a standard spreadsheet format.
- Assumes the first release serves English-speaking customers only.

## Risks and open questions
- Some customers have complex data that will not import cleanly. How much do we handle automatically, and what goes to staff?
- Which roles and permissions must be configurable at setup, and which can wait until after go-live?
- Will customers trust a self-service flow for sensitive setup, or will many still ask for staff to do it?
- Who owns the content of the in-flow help, and how is it kept current?

## Stakeholders
| Role | Name or group | Decision needed |
|---|---|---|
| Product owner | Product management | Scope and priority |
| Customer success lead | Customer success | Which steps customers can complete alone |
| Security and privacy | Security team | Data handling approval |
| Support lead | Support | Escalation path from the portal |
