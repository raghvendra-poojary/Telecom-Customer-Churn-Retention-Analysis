# Data

## Published aggregate CSVs

- [Customer status summary](customer_status_summary.csv) lists customer counts by outcome.
- [Churn by contract](churn_by_contract.csv) provides counts and rates by contract. The snapshot denominator includes all statuses. The known-outcome denominator includes stayed and churned customers.

## Local analysis inputs

| File | Role |
| --- | --- |
| `Customer_Data.csv` | Source for the SQL Server staging import into `dbo.stg_Churn` |
| `prod_Churn.xlsx` | Production export used by the notebook, with sheet `prod_Churn` |

Use authorized local copies. Keep the production workbook beside the Python notebook. The ranked outreach CSV is generated locally.
