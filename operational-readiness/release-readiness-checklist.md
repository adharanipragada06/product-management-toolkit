# Release Readiness Checklist

Complete before any production release. Every item needs an owner, a status and evidence. A release is ready only when all **Required** items are Done or have an approved exception.

**Release:** [name and version] | **Release date:** [date] | **Product owner:** [name] | **Release manager:** [name]

## Readiness score
Required items done: [ ] of [ ] = [ ] percent. **Gate: 100 percent of Required items, or a signed exception.**

| # | Area | Check | Required? | Owner | Status (Not started / In progress / Done / Exception) | Evidence (link) |
|---|---|---|---|---|---|---|
| 1 | Scope | Release scope and acceptance criteria approved | Yes | Product | | |
| 2 | Quality | Test plan executed, no open critical or high defects | Yes | QA | | |
| 3 | Quality | Regression and performance tests passed | Yes | QA | | |
| 4 | Security | Security scans clean or findings accepted by security | Yes | Security | | |
| 5 | Security | Secrets and access reviewed, threat model updated | Yes | Security | | |
| 6 | Compliance | Audit evidence captured, change record created | Yes | Compliance | | |
| 7 | Data | Data migrations tested with a rollback path | Yes | Engineering | | |
| 8 | Resilience | Backup verified, disaster recovery impact reviewed | Yes | Operations | | |
| 9 | Observability | Dashboards, alerts and logs in place | Yes | Operations | | |
| 10 | Rollback | Rollback plan written and rehearsed | Yes | Engineering | | |
| 11 | Operations | Runbook updated and on-call briefed | Yes | Operations | | |
| 12 | Support | Support team trained, FAQs and macros ready | Yes | Support | | |
| 13 | Documentation | User docs and release notes published | Yes | Product | | |
| 14 | Communications | Customer and internal announcements scheduled | No | Product | | |
| 15 | Business | Business approval to deploy | Yes | Business owner | | |

## Exceptions
| Item # | Reason | Risk | Compensating control | Approved by | Date |
|---|---|---|---|---|---|
| | | | | | |

## Go / no-go sign-off
| Role | Name | Decision (Go / No-go) | Date |
|---|---|---|---|
| Product | | | |
| Engineering | | | |
| QA | | | |
| Security | | | |
| Operations | | | |
| Business approver | | | |

## Post-release verification
| Check | Result | Time |
|---|---|---|
| Smoke tests passed | | |
| Error rate and latency normal | | |
| Business metrics normal | | |
| Support volume normal | | |
