# Build vs Buy Evaluation Matrix

A structured way to decide whether to build a capability in-house, buy a vendor product or adopt open source. Score each option against weighted criteria, then check the result against total cost and risk. The score informs the decision. It does not make it.

**Decision:** [capability name] | **Owner:** [PM] | **Date:** [date] | **Decision makers:** [names]

## 1. Need
What problem does this capability solve, for whom, and what must be true on day one? List must-have requirements separately from nice-to-haves.

| ID | Requirement | Must / Nice | Source |
|---|---|---|---|
| N-01 | | Must | |

## 2. Options
| Option | Description |
|---|---|
| A. Build | In-house development on our own stack |
| B. Buy: Vendor X | Commercial product, hosted by the vendor |
| C. Buy: Vendor Y | Commercial product, self-hosted |
| D. Open source | Adopt and run an open source project |

## 3. Weighted scoring
Score each option from 1 (poor) to 5 (excellent). Weighted score = weight × score. Weights add up to 100.

| Criterion | Weight | A. Build | B. Vendor X | C. Vendor Y | D. Open source |
|---|---|---|---|---|---|
| Fit to must-have requirements | 25 | | | | |
| Total cost of ownership (3 years) | 20 | | | | |
| Time to value | 15 | | | | |
| Security and compliance fit | 15 | | | | |
| Integration with our stack | 10 | | | | |
| Vendor or project viability | 5 | | | | |
| Flexibility and lock-in risk | 5 | | | | |
| Support and operating burden | 5 | | | | |
| **Weighted total (out of 500)** | 100 | | | | |

**Adjust the weights to your situation, and agree on them before scoring.**

## 4. Three-year total cost of ownership
| Cost item | A. Build | B. Vendor X | C. Vendor Y | D. Open source |
|---|---|---|---|---|
| Initial build or implementation | | | | |
| License or subscription (per year × 3) | | | | |
| Infrastructure and cloud usage | | | | |
| Engineering to maintain and operate | | | | |
| Training and onboarding | | | | |
| Integration work | | | | |
| Exit or migration cost | | | | |
| **Three-year total** | | | | |

Include the opportunity cost of the engineers who would build it.

## 5. Risks
| Risk | Option | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| Vendor lock-in | B, C | | | Exit clause, data export |
| Maintenance burden | A, D | | | |
| Price increase at renewal | B, C | | | Multi-year cap |
| Roadmap does not match our needs | B, C | | | |
| Security review fails | All | | | |

## 6. Proof of concept
If the top two options are close, run a time-boxed proof of concept against the must-have requirements. Record the success criteria before starting.

## 7. Recommendation
Chosen option, why it won, what would change the decision, and the conditions attached (for example contract terms or a review date).

## 8. Approvals
| Role | Name | Decision | Date |
|---|---|---|---|
| Product | | | |
| Engineering | | | |
| Architecture | | | |
| Security | | | |
| Finance or procurement | | | |
