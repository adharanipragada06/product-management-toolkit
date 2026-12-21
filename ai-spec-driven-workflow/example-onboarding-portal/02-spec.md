---
type: spec
id: SPEC-001
title: Customer self-service onboarding portal
source_intent: INT-001
status: Approved            # draft | approved
approved_by: Archana Dharanipragad  
approved_date: 12/20/26
---

# Spec: Customer self-service onboarding portal

*Fictional example. The company, numbers and details are invented to show the workflow.*

## Overview
The portal lets a new customer administrator set up their organization without waiting for staff. It guides them through account details, team invitations, role assignment and a bulk data import, shows their progress, and offers help inside each step. When something cannot be handled automatically, the administrator can ask for staff help from the exact step where they are stuck. The portal also records the events needed to measure the three success measures in the intent.

## Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| REQ-1 | An administrator can enter and confirm their organization's account details in a guided step. | Must |
| REQ-2 | An administrator can invite team members by email, one at a time or in bulk. | Must |
| REQ-3 | An administrator can assign each invited member a role from a defined list of roles. | Must |
| REQ-4 | An administrator can download an import template and upload existing customer data from a standard spreadsheet file. | Must |
| REQ-5 | The portal validates an upload before importing it, shows errors by row, and lets the administrator correct and re-upload. | Must |
| REQ-6 | The portal shows a progress view that lists every setup step and its status. | Must |
| REQ-7 | An administrator can leave setup and resume later from the same step with entered information kept. | Should |
| REQ-8 | Each step shows help content that explains what is needed and why. | Must |
| REQ-9 | An administrator can request staff help from any step, and the request includes the step, its status and any error shown. | Must |
| REQ-10 | When an upload cannot be processed automatically, the portal explains why and offers to route it to staff. | Should |
| REQ-11 | The portal marks setup complete and records the customer's first successful use of the product. | Must |
| REQ-12 | The portal records step completion times and staff help requests so the success measures can be reported. | Must |
| REQ-13 | Customer success managers can view the setup status of each of their customers. | Should |

## Non-functional requirements
| ID | Requirement | Measure |
|---|---|---|
| NFR-1 | Access uses the company's existing sign-in system, and customer data is handled under existing security and privacy standards. | Security team sign-off before release |
| NFR-2 | Every setup action is logged with who did it and when. | 100% of actions in REQ-1 to REQ-5 appear in the log |
| NFR-3 | Validation of an upload completes quickly enough for an administrator to wait. | Up to 10,000 rows validated within 2 minutes |
| NFR-4 | A failure or lost connection does not lose information already entered. | No data lost in failure testing |
| NFR-5 | The portal is usable with assistive technology. | Meets WCAG 2.1 AA in an accessibility review |

## Acceptance criteria
| Requirement | Acceptance criteria |
|---|---|
| REQ-1 | Required fields cannot be left blank. A confirmation page shows the entered details before they are saved. |
| REQ-2 | Invitations sent individually or from a list each produce an email to the right address. Invalid addresses are flagged and not sent. |
| REQ-3 | A member cannot be invited without a role. The administrator can change a role before the invitation is accepted. |
| REQ-4 | The template can be downloaded from the portal. Uploading a file in the template format starts validation. |
| REQ-5 | A file with errors shows the row number and the reason for each error. A corrected file can be uploaded again without starting setup over. Nothing is imported until validation passes. |
| REQ-6 | Every step shows one of not started, in progress or complete. The status changes as soon as the administrator finishes a step. |
| REQ-7 | After leaving mid-step and returning, the administrator lands on that step with earlier entries still present. |
| REQ-8 | Every step has help text visible without leaving the page. |
| REQ-9 | A help request can be sent from every step. The staff member who receives it sees the step, its status and any error message. |
| REQ-10 | An upload that fails automatic processing shows a plain-language reason and a route-to-staff option. Choosing it creates a staff task. |
| REQ-11 | When all required steps are complete the portal shows a completion message. The first successful use is recorded with a date and time. |
| REQ-12 | A report lists, for each customer, the time of each step, the contract signed date, the first successful use and the number of staff help requests. |
| REQ-13 | A customer success manager sees only the customers assigned to them, each with step statuses. |

## Dependencies
- The company's existing sign-in system.
- The support or ticketing system that receives staff help requests.
- Content for the in-step help text, written and maintained by customer success.
- Security and privacy review of how customer data is stored and imported.

## Out of scope
- Changes to pricing, contracts or billing.
- Onboarding for individual end users. This covers organization administrators only.
- Integrations with third-party systems.
- Migration of data from legacy systems that need custom work.
- Languages other than English in the first release.

## Open questions
- Which roles and permissions must be configurable at setup, and which can wait until after go-live?
- Which data fields does the standard import file include, and which are required?
- The 10,000-row limit in NFR-3 is an assumption. What is the largest realistic customer import?
- How exactly is "first successful use" defined, and which event in the product counts?
- Which channel do staff help requests arrive in, and what response time should customers expect?
- Who owns and updates the in-step help content?
- How long is customer upload data kept after the import finishes?
