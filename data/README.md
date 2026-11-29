# Apple Health Dataset

Both notebooks read the same [hourly CSV](apple_health_hourly_research.csv) in this directory. It contains the author's own iPhone step history, published with the author's permission. The file contains hourly timestamps, calendar fields, step counts, and two lagged step counts. The source Apple Health XML export is kept outside the repository.

## Schema

| Column | Type | Meaning |
| --- | --- | --- |
| `datetime` | Timestamp | Start of the hourly interval, with no timezone field in the CSV |
| `date` | Date | Local calendar date of the interval |
| `hour` | Integer, 0–23 | Hour of the day |
| `dow` | Integer, 0–6 | Day of the week, starting with Monday |
| `year` | Integer | Calendar year used for the temporal split |
| `steps` | Non-negative number | Registered steps assigned to the current interval |
| `prev_steps` | Non-negative number or blank | Steps one hour earlier |
| `prev2_steps` | Non-negative number or blank | Steps two hours earlier |

The course snapshot includes one row per hour. During preparation, step intervals crossing hour boundaries were allocated proportionally by duration, so step totals can be fractional. Hours without recorded steps were filled with zero. Lags were computed on the continuous hourly series before filtering eligible hours, and the first rows with insufficient history have blank lag values.

## Local Setup

Follow [Getting Started](../README.md#getting-started) and run the notebooks locally. The recorded results depend on this course snapshot and the fixed 2023–2026 year splits. Keep raw exports and additional input files local. Clear saved notebook outputs before making changes for publication.
