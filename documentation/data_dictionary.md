# Banking Transaction Dataset – Data Dictionary

## Project

AI-Powered Data Quality \& Data Analyst Agent

## Dataset file

`sample\_banking\_transactions.csv`

## Description

Synthetic banking-style transaction data generated for learning, workflow development,
data profiling, data-quality validation, and AI-assisted analytics. It contains no real
customer or banking information.

## Dataset size

30,050 rows (including 50 deliberately appended exact duplicate rows).

## Columns

|Column|Expected type|Description|Example|
|-|-|-|-|
|`transaction\_id`|String|Transaction reference; expected to be unique|`TXN0000001`|
|`customer\_id`|String|Synthetic customer identifier; should not be blank|`CUST00001`|
|`transaction\_date`|Date string|Transaction date, expected in `YYYY-MM-DD` format|`2026-04-15`|
|`transaction\_type`|String/category|Expected values: `CREDIT` or `DEBIT`|`CREDIT`|
|`amount`|Decimal|Transaction amount; expected to be present and greater than zero|`125.50`|
|`currency`|String/category|Currency code|`USD`|
|`merchant`|String|Synthetic merchant name|`Metro Grocery`|
|`status`|String/category|Transaction processing status|`COMPLETED`|

## Expected quality rules

1. `transaction\_id` must not be null and should be unique.
2. `customer\_id` must not be null or blank.
3. `transaction\_date` must be a valid date in `YYYY-MM-DD` format.
4. `transaction\_type` should be either `CREDIT` or `DEBIT`, consistently capitalized and trimmed.
5. `amount` must not be null and should be greater than zero.
6. Very large amounts should be flagged for review as potential anomalies, not automatically treated as errors.
7. `currency` should be a recognized three-letter currency code.
8. `merchant` should not be blank.
9. `status` should be one of `COMPLETED`, `PENDING`, `FAILED`, or `REVERSED`.
10. Exact duplicate rows should be identified.

## Intentionally planted data-quality issues

The dataset deliberately includes:

* Missing customer IDs.
* Missing, zero, and negative amounts.
* Invalid date strings.
* Inconsistent transaction-type casing and whitespace.
* Unexpected transaction types.
* Duplicate transaction IDs.
* Exact duplicate rows.
* Very large amount outlier candidates.

The precise counts should be calculated by the project's validation workflow rather than assumed from this document.

## Important

This is synthetic demonstration data only. It must not be represented as actual bank, customer,
or payment data.

