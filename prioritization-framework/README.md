# Prioritization Framework

A transparent scoring model for ranking platform initiatives, so product, engineering and architecture agree on what comes first instead of picking what feels right.

## Files in this folder

| File | What it is |
|---|---|
| `Prioritization_Framework_Illustrative.xlsx` | The working workbook with formulas, drop-downs and a portfolio view. Download it to use it. |
| `weights.csv` | Every vector, tier and point value. GitHub shows it as a table. |
| `sample-initiatives.csv` | The ten sample initiatives with their inputs and scores. GitHub shows it as a table. |

## The problem it solves

On platform teams, product, engineering and architecture often disagree on priorities. Architecture groundwork sometimes has to come before visible value, and gut-feel picks don't improve customer or developer satisfaction. Scoring models can also lack data behind their inputs. This framework makes the trade-offs visible and the ranking repeatable.

## How it works

1. The product manager fills in the value vectors for each initiative and proposes an effort size.
2. The engineering manager or tech lead reviews and adjusts the effort size. Architecture reviews the other inputs with the product manager.
3. The sheet adds the points for each selected tier, then divides by the effort size to give one priority score. Higher score means higher priority.
4. Ties are broken by experience impact first, then cost benefit.
5. If a team can take two items in parallel, a tie is not a problem. If a team has no capacity, the tie-break decides.
6. Exceptions are allowed. Enter a negotiated rank with a written reason. Otherwise the framework order stands.

```
Priority score = (sum of value points across 11 vectors) / effort size
```

## The vectors and illustrative weights

The first six are the core model. The rest are optional extensions you can drop or reweight for your context. All points are placeholders.

| Vector | Tiers (points) |
|---|---|
| Initiative type | Strategic initiative (10); Fulfils a quarterly OKR (8); New capability (6); Enhancement (4) |
| Funding type | Capitalizable (4); Non-capitalizable (2) |
| Implementation type | New feature (6); Performance enhancement (5); Enhancement (4); Technical debt (3) |
| Cost benefit | $100K (2); $500K (5); $1M (8); $2M (10) |
| Experience impact | Paves the way for a coming feature (9); Reduces support tickets (7); Improves the experience (5); No direct impact (1) |
| Effort | XS (1); S (2); M (3); L (5); XL (8) |
| Strategic alignment | Tied to a company strategic goal (10); Supports a business-unit goal (7); Supports a team goal (4); Not tied to a goal (1) |
| Reach | Platform-wide (all teams) (10); Several value streams (7); One value stream (4); One team (2) |
| Enabler / dependency | Foundation that blocks other work (10); Enables several initiatives (6); Standalone (2) |
| Risk and compliance | Closes a security or audit gap (10); Reduces operational risk (6); No risk impact (1) |
| Evidence strength | Backed by data (NPS, tickets, telemetry) (10); Backed by direct user feedback (6); Opinion only (2) |
| Time sensitivity | Hard deadline or peak-season window (10); Soft target date (5); No date (1) |

## Sample ranking

Ten made-up initiatives, scored with the weights above:

| Framework rank | Initiative | Value stream | Value points | Effort | Score | Note |
|---|---|---|---|---|---|---|
| 1 | Automated config validation | Developer experience | 72 | S | 36.0 |  |
| 2 | Telemetry cost controls | Observability | 67 | S | 33.5 |  |
| 3 | Adoption dashboard refresh | Observability | 33 | XS | 33.0 |  |
| 4 | Self-service onboarding for new applications | Developer experience | 77 | M | 25.7 |  |
| 5 | Faster deployment pipeline | Delivery speed | 70 | M | 23.3 |  |
| 6 | Support runbook automation | Developer experience | 46 | S | 23.0 |  |
| 7 | AI skill for release notes | AI delivery | 48 | M | 16.0 |  |
| 8 | Audit evidence automation | Delivery speed | 76 | L | 15.2 |  |
| 9 | Shared library carve-out | Modernization | 79 | XL | 9.9 |  |
| 10 | Retire legacy build templates | Modernization | 49 | L | 9.8 | Override: moved to the top for a leadership demo |

## What the sample shows

- Small, well-evidenced items rise to the top because effort is the divisor.
- A large foundational item can score low even though other work depends on it. This is where a negotiated exception earns its place, with the reason written down.
- The weights drive the order, so teams should agree on them before scoring.

## How to use it

1. Download `Prioritization_Framework_Illustrative.xlsx` from this folder.
2. Upload it to Google Drive and open it with Google Sheets, or open it in Excel.
3. Review the **Weights** sheet and set the points to what your team would agree on.
4. Replace the sample initiatives on the **Prioritization** sheet with your own, using the drop-downs.
5. Check the **Portfolio view** sheet to see where effort is going by value stream.

## Important

This workbook is an illustrative example. The initiatives are made up, the weights are placeholders and it contains no real company data. Set your own weights before relying on the ranking.

## Tools used

Spreadsheet formulas (SUMIFS, RANK) and drop-down validation. No scripts or macros.
