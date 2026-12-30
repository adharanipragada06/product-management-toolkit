# A/B Test Plan and Results Template

## Part 1. Plan (approve before launch)
**Test name:** [name] | **Owner:** [PM] | **Engineering:** [name] | **Analyst:** [name]

### Hypothesis
"If we [change], then [metric] will [increase / decrease] by [amount] for [audience], because [reason]."

### Design
| Item | Detail |
|---|---|
| Control (A) | |
| Variant (B) | |
| Audience and eligibility | |
| Assignment unit (user / account / session) | |
| Traffic split | e.g. 50 / 50 |

### Metrics
| Type | Metric | Definition | Direction |
|---|---|---|---|
| Primary | | | |
| Secondary | | | |
| Guardrail (must not get worse) | | e.g. error rate, support tickets, latency | |

### Sample size and duration
| Item | Value |
|---|---|
| Baseline rate | |
| Minimum detectable effect | |
| Significance level | e.g. 0.05 |
| Power | e.g. 0.80 |
| Required sample per group | |
| Planned duration | at least one full business cycle |

### Decision rule (write this before the test runs)
- **Ship B** if the primary metric improves by at least [X] with significance and no guardrail regresses.
- **Keep A** if there is no significant difference or a guardrail regresses.
- **Iterate** if the result is mixed. Note what you would change.
- Do not stop early because the numbers look good. Do not change the metric mid-test.

### Risks and instrumentation check
Events tracked, sample-ratio check, novelty effect, overlapping tests.

## Part 2. Results
| Metric | A | B | Difference | Confidence interval | Significant? |
|---|---|---|---|---|---|
| | | | | | |

### Interpretation
What happened, and what did not. Segment findings (new vs returning, platform) labelled as exploratory.

### Decision
Ship / Keep / Iterate, with the reason and who approved it.

### Learnings and follow-ups
| Learning | Next action | Owner |
|---|---|---|
| | | |
