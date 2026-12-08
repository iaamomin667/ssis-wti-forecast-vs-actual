# SSIS: Internal Forecast vs Market Data (Two-Source Mapping)

Maps an internal SQL Server forecast table against public WTI crude oil prices from FRED, reconciles them, flags data quality issues and loads one combined table for reporting.

## Sources
| Source | Type | Details |
|---|---|---|
| `dbo.internal_wti_forecast` | SQL Server | Internal planning forecasts from "Outlook App" and "Excel Tool" |
| `DCOILWTICO.csv` | Public data (FRED, St. Louis Fed) | Daily WTI spot price, Sep–Nov 2026 |

## Package flow
1. **Control Flow:** an Execute SQL Task truncates the target, then the Data Flow Task runs.
2. **Data Flow:**
   - Flat File Source (FRED CSV) and ADO NET Source (SQL)
   - Sort on date for each side
   - **Merge Join (full outer)** on `forecast_date = observation_date`
   - Derived Column calculates `variance_usd` and a `dq_flag`
   - ADO NET Destination loads `dbo.wti_forecast_vs_actual`, with `load_ts` for auditing

## Data quality rules
- **Missing forecast:** the internal value is NULL.
- **Market closed - no price:** an exchange holiday with no FRED price.
- **Missing in internal app / No market data:** a date exists in only one source.
- **Duplicate dates:** checked with SQL after the load.

## Results
| Check | Rows |
|---|---|
| Total internal records | 67 |
| Matched (OK) | 60 (90%) |
| Missing forecast | 5 |
| Market closed (Labor Day, Thanksgiving) | 2 |
| Duplicate dates | 9/1 and 9/2 (copied from Excel Tool) |

**Finding:** the variance isn't random. Internal forecasts ran about $23–$40 below the market price (about $30 on average), which points to an outdated price assumption in the source app.

**Recommendations:** add a unique key on forecast date, make the forecast value required, and refresh the price assumption before the next planning cycle.

## Tools
SSIS (SQL Server Integration Services Projects 2022+), Visual Studio 2026, SQL Server Express, T-SQL, FRED public data
