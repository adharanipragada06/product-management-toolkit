# Operations and Compliance

Tools for releasing changes safely, keeping an audit trail and learning from incidents.

## Files in this folder

| File | What it is |
|---|---|
| `release-readiness-checklist.md` | A 15-item gate with owners, evidence and a go / no-go sign-off. A release is ready only when all required items are done or have an approved exception. |
| `change-enablement-approval-template.md` | A change request with risk rating, risk-based approvals and an append-only audit trail. |
| `incident-post-mortem.md` | A blameless review with timeline, root cause, detection metrics and action items. |
| `compliance-requirements-tracker.csv` | Tracks each regulatory or policy requirement to a control, evidence, owner and status. Opens in Excel or Google Sheets. |

## How they fit together
1. Track the requirements you must meet in the compliance tracker.
2. Before each release, work through the readiness checklist and attach evidence.
3. Raise a change request. Approvals scale with risk, and every step lands in the audit trail.
4. If something still goes wrong, run the post-mortem and feed the actions back into the checklist.

All sample data is fictional.
