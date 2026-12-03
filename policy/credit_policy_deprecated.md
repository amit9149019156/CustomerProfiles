# Customer Account Tiering Policy (RETIRED)

- Policy version: **v2.4**
- Status: **Deprecated - superseded by v3.2 on 2026-01-01**
- Effective date: 2024-07-01
- Retirement date: 2025-06-30

> WARNING: kept for audit history only. Do not use these bands for current reviews.

## Legacy bands

| Band | Condition |
| --- | --- |
| Priority | `annual_contract_value >= 400000` |
| Standard | `annual_contract_value >= 150000` |
| Basic | all other accounts |

Legacy adjustment: if `overdue_invoices_12m > 3`, drop the account one band
(Priority -> Standard, Standard -> Basic, Basic stays Basic).
