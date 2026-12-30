# Technical Requirements and API Spec Template

Turns approved business requirements into requirements engineering can build and test against. Fill one per capability. The **Compliance** column links each line to a regulatory or policy control.

**Capability:** [name] | **Business requirement IDs:** [R-001, R-002] | **Owner:** [PM] | **Tech lead:** [name]

## 1. Business context
One paragraph: the user need and the business outcome.

## 2. Functional requirements
| ID | Requirement | Business req | Priority | Acceptance criteria | Compliance / control |
|---|---|---|---|---|---|
| TR-001 | | R-001 | Must | Given / When / Then | e.g. audit logging |

## 3. Data model
| Entity | Field | Type | Required | Validation | Source of truth | Sensitive data? (PII / financial / none) |
|---|---|---|---|---|---|---|
| | | | | | | |

**Relationships and lifecycle:** how records are created, changed, archived and deleted. Note retention rules.

## 4. API specification
| Endpoint | Method | Purpose | Auth | Request | Response | Errors |
|---|---|---|---|---|---|---|
| `/v1/orders` | POST | Create an order | OAuth 2.0 | JSON body | 201 + order ID | 400, 401, 409, 422 |

**API standards:** versioning, pagination, idempotency keys, rate limits, naming, deprecation policy.

**Example request / response**
```json
{ "customerId": "C-1001", "items": [{ "sku": "A-17", "qty": 2 }] }
```

## 5. Integrations
| System | Direction (in / out / both) | Method (API / event / file) | Frequency | Owner | Failure handling |
|---|---|---|---|---|---|
| | | | | | |

## 6. Non-functional requirements
| Area | Requirement | Measure |
|---|---|---|
| Performance | | e.g. p95 under 300 ms |
| Availability | | e.g. 99.9 percent |
| Scalability | | |
| Security | | authn, authz, encryption, secrets |
| Observability | | logs, metrics, traces each feature must emit |
| Accessibility | | |

## 7. Compliance and audit
| Control | Applies to | Evidence produced | Owner |
|---|---|---|---|
| | | | |

## 8. Traceability
Business requirement → technical requirement → story → test case → release. Keep IDs consistent.

## 9. Open questions and risks
| Item | Owner | Due |
|---|---|---|
| | | |
