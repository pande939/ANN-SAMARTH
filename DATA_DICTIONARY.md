# Dataset Documentation

## Dataset Identity

| Property | Value |
|---|---|
| Name | Default of Credit Card Clients (Taiwan) |
| Provider | UCI Machine Learning Repository |
| URL | https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients |
| Original citation | Yeh, I.-C., & Lien, C.-H. (2009). *Expert Systems with Applications*, 36(2), 2473-2480 |
| File in repo | `data/uci_credit_default.csv` (converted from the original `.xls` for easy loading) |
| Rows × columns | 30,000 × 25 (24 raw variables incl. ID + target) |
| Observation window | Repayment history April–September 2005; target observed October 2005 |

## Proxy Data Acknowledgment (mandatory per assignment instructions)

This is **real, public, credible data — not synthetic** — but it is used here as a **proxy** for proprietary Indian fintech small-ticket loan data, which is not publicly available. Specifically:

- It models the same underlying phenomenon: **short-term, unsecured consumer credit default** driven by repayment behaviour.
- Absolute default rates, currency and borrower demographics will differ from Indian small-ticket fintech portfolios.
- All results should therefore be read as **directional evidence for the modelling workflow**, and re-validated on actual loan performance data before any production use.

## Variable Dictionary

| Variable | Type | Meaning |
|---|---|---|
| `ID` | identifier | Borrower ID (dropped during cleaning — not predictive) |
| `LIMIT_BAL` | numeric (NT$) | Sanctioned credit limit (10,000–1,000,000) |
| `SEX` | categorical | 1 = male, 2 = female |
| `EDUCATION` | categorical | 1 = graduate school, 2 = university, 3 = high school, 4 = others (codes 0/5/6 merged into 4) |
| `MARRIAGE` | categorical | 1 = married, 2 = single, 3 = others (code 0 merged into 3) |
| `AGE` | numeric | Borrower age in years (21–79) |
| `PAY_0` … `PAY_6` | ordinal | Repayment status in months Sep 2005 (`PAY_0`) back to Apr 2005 (`PAY_6`): −2 = no credit use, −1 = paid duly, 0 = revolving (minimum paid), 1–9 = months of delay |
| `BILL_AMT1` … `BILL_AMT6` | numeric (NT$) | Outstanding bill at end of each month (Sep → Apr) |
| `PAY_AMT1` … `PAY_AMT6` | numeric (NT$) | Amount actually repaid in each month (Sep → Apr) |
| `default payment next month` | **target** | 1 = default next month, 0 = repay; 22.12% positive class |

## Engineered Features (created in the notebook)

| Feature | Formula | Business meaning |
|---|---|---|
| `utilization_last` | `BILL_AMT1 / LIMIT_BAL`, capped [0, 2] | How stretched the borrower is on their limit |
| `avg_payment_delay` | mean of `PAY_0…PAY_6` | How chronically late the borrower is |
| `repayment_ratio` | Σ`PAY_AMT` / Σ`BILL_AMT`, capped [0, 2] | Repayment discipline over 6 months |

## Data Quality Checks Performed

- Missing values: **0** across all columns
- Duplicate rows: checked (no meaningful duplicates retained)
- Undocumented category codes (EDUCATION 0/5/6, MARRIAGE 0) merged into "others"
- Class balance: 6,636 defaults / 23,364 repaid → stratified split used
