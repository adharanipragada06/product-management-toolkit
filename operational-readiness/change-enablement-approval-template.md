# Change-Enablement Approval Template (with Audit Trail)

Every production change is requested, reviewed, approved and recorded before deployment. The audit trail at the bottom is append-only. Never edit an earlier entry. Add a correction as a new line.

## 1. Change request
| Field | Value |
|---|---|
| Change ID | CHG-[number] |
| Title | |
| Requested by / date | |
| Product / service | |
| Environment | Production / Staging |
| Change type | Standard (pre-approved) / Normal / Emergency |
| Planned window | start to end, time zone |
| Description and reason | |
| Linked items | release, tickets, pull requests |

## 2. Risk assessment
| Question | Answer | Rating (Low / Med / High) |
|---|---|---|
| Customer impact if it fails | | |
| Systems or data affected | | |
| Complexity | | |
| Past failures of similar changes | | |
| **Overall risk** | | |

## 3. Plan
| Section | Detail |
|---|---|
| Implementation steps | |
| Test and verification steps | |
| Rollback steps and time to roll back | |
| Communication plan | |
| Dependencies | |

## 4. Readiness evidence
| Evidence | Link | Verified by |
|---|---|---|
| Test results | | |
| Security scan | | |
| Release readiness checklist | | |

## 5. Approvals
Approval rules depend on risk. Low: technical approver. Medium: plus business owner. High: plus change board.

| Role | Name | Decision (Approved / Rejected / More info) | Comment | Date and time |
|---|---|---|---|---|
| Technical approver | | | | |
| Business approver | | | | |
| Security (if required) | | | | |
| Change board (high risk) | | | | |

## 6. Implementation record
| Field | Value |
|---|---|
| Implemented by | |
| Actual start / end | |
| Outcome | Successful / Rolled back / Failed |
| Post-change verification | |
| Incidents caused | |

## 7. Audit trail (append only)
| Timestamp | Actor | Action | Detail | Source (system or link) |
|---|---|---|---|---|
| | | Request created | | |
| | | Risk assessed | | |
| | | Approved / rejected | | |
| | | Deployment started | | |
| | | Deployment completed | | |
| | | Verified / closed | | |

**Retention:** keep change records for [period] to meet audit requirements.
