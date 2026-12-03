# Customer Account Tiering Policy

- Policy version: **v3.2**
- Status: **Current**
- Effective date: **2026-01-01**
- Supersedes: v2.4 (retired 2025-06-30)

This document is the single authoritative source for how customer accounts are tiered.
Any other policy file, archived memo, or historical review row is reference material only.

## Input attributes

Each customer record in `data/customers.csv` carries:

- `annual_contract_value` - committed annual contract value in whole US dollars.
- `overdue_invoices_12m` - count of invoices that went past due in the last 12 months.
- `segment` - commercial segment label (`enterprise`, `midmarket`, `smb`, `nonprofit`, `government`).

## Tier definitions

Evaluate the rules below from top to bottom. The **first** rule that matches decides the tier.

| Tier | Condition |
| --- | --- |
| Platinum | `annual_contract_value >= 500000` AND `overdue_invoices_12m == 0` |
| Gold | `annual_contract_value >= 250000` AND `overdue_invoices_12m <= 2` |
| Silver | `annual_contract_value >= 100000` |
| Bronze | all other accounts |

Notes:

1. The thresholds are inclusive. An account sitting exactly on a threshold matches that band.
2. The overdue condition is part of the band definition. A large account with too many
   overdue invoices falls through to the next applicable band; it is not downgraded by a
   fixed number of steps.
3. Every segment is in scope. `nonprofit` and `government` accounts use exactly the same
   thresholds as commercial accounts. Do not skip or re-label any segment.

## Scope

All customer records present in `data/customers.csv` are in scope for the review.
