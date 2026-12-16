# AI-Powered Data Quality & Data Analyst Agent

An n8n-based banking transaction data quality and analysis project built with JavaScript. The workflow profiles a synthetic banking dataset, detects duplicate transaction IDs, separates conflicting records for review, produces a clean dataset, and summarizes transaction activity.

## Project objectives

- Assess the quality of incoming banking transaction data.
- Identify missing and invalid values.
- Detect and classify exact and conflicting duplicate transaction IDs.
- Keep conflicting transaction groups out of the clean dataset for review.
- Validate the cleaned dataset.
- Produce transaction amount, type, and status summaries.

## Technology used

- **n8n** — workflow orchestration
- **JavaScript** — data validation, duplicate investigation, cleaning, and analysis
- **CSV** — source transaction dataset

> The current workflow uses rule-based checks and JavaScript analysis. LLM-powered natural-language analysis is a possible future enhancement, not a capability claimed as completed here.

## Repository structure

```text
AI-Data-Quality-Analyst-Agent/
├── README.md
├── data/
│   └── sample_banking_transactions.csv
├── documentation/
│   ├── data_dictionary.md
│   └── final_project_report.md
├── screenshots/
└── workflows/
```

## Dataset

The synthetic source CSV contains **30,050 records** and eight fields:

| Field | Description |
|---|---|
| `transaction_id` | Transaction identifier |
| `customer_id` | Customer identifier |
| `transaction_date` | Transaction date |
| `transaction_type` | Transaction category |
| `amount` | Transaction amount |
| `currency` | Currency code |
| `merchant` | Merchant name |
| `status` | Transaction status |

See [`documentation/data_dictionary.md`](documentation/data_dictionary.md) for the data dictionary.

## Workflow summary

1. **Read and extract** — load the CSV into n8n.
2. **Data quality checks** — assess missing customer IDs, missing and invalid amounts, invalid dates, and duplicate transaction IDs.
3. **Data quality summary** — aggregate the row-level validation results.
4. **Duplicate investigation** — group repeated transaction IDs and classify exact duplicates and conflicting versions.
5. **Duplicate conflict analysis** — summarize the fields that differ across conflicting groups.
6. **Clean data generation** — retain one copy of non-conflicting records and exclude conflicting transaction ID groups.
7. **Clean data validation** — verify that the clean output has no missing or repeated transaction IDs.
8. **Quarantine review report** — track conflicting groups as pending review and unresolved.
9. **Transaction analysis** — summarize valid amounts, transaction types, and transaction statuses.

## Results

### Original data quality assessment

| Metric | Result |
|---|---:|
| Original records assessed | 30,050 |
| Passed records | 29,132 |
| Failed records | 918 |
| Data quality score | 97% |
| Missing customer IDs | 181 |
| Missing amounts | 88 |
| Invalid amounts | 179 |
| Invalid transaction dates | 90 |
| Duplicate transaction ID records flagged | 390 |

Issue counts can overlap because one record can have more than one issue.

### Duplicate investigation

| Duplicate group classification | Groups |
|---|---:|
| Exact duplicate only | 49 |
| Conflicting duplicate only | 140 |
| Mixed exact and conflicting | 1 |
| **Total duplicate ID groups** | **190** |

There were 141 groups containing conflicting versions. Duplicate groups contained 390 records in total.

### Cleaning and reconciliation

| Reconciliation item | Records |
|---|---:|
| Original records | 30,050 |
| Conflicting records quarantined | 292 |
| Exact duplicate copies removed from non-conflicting groups | 49 |
| **Final clean records** | **29,709** |

**Reconciliation:** 30,050 − 292 − 49 = 29,709.

The clean dataset validation reported:
- Missing transaction IDs: **0**
- Duplicate transaction IDs: **0**

### Transaction analysis on the clean dataset

| Amount metric | Result |
|---|---:|
| Valid positive amounts | 29,444 |
| Missing amounts | 88 |
| Non-numeric amounts | 0 |
| Zero amounts | 118 |
| Negative amounts | 59 |
| Total invalid amount records | 265 |
| **Sum of valid positive transaction amounts** | **$12,389,816.31** |

| Transaction type | Records |
|---|---:|
| DEBIT | 16,946 |
| CREDIT | 12,703 |
| TRANSFER | 26 |
| CHARGEBACK | 18 |
| UNKNOWN | 16 |

| Transaction status | Records | Percentage |
|---|---:|---:|
| COMPLETED | 25,641 | 86.31% |
| PENDING | 2,035 | 6.85% |
| FAILED | 1,457 | 4.90% |
| REVERSED | 576 | 1.94% |
| **Total** | **29,709** | **100%** |

## Important data-handling decisions

- Exact duplicate copies are reduced to one retained record when all versions of a transaction ID are identical.
- If a transaction ID has conflicting record versions, the entire group is excluded from the clean dataset and sent for review.
- Conflicting financial records are **not automatically resolved** because this dataset does not establish which version is authoritative.
- The quarantine report tracks 141 conflict groups covering 292 records. Their review status remains **PENDING REVIEW** and their resolution remains **UNRESOLVED**.
- The clean dataset has unique, non-missing transaction IDs, but it still contains some records with missing or invalid customer and amount information. It should not be interpreted as fully business-valid.

## Limitations and future enhancements

- The source data is synthetic and is not connected to a live banking system.
- Conflicting records need comparison with an authoritative source and review by an authorized person.
- The current implementation is rule-based; it does not yet provide an LLM-powered analyst agent.
- Possible future enhancements include SQL-based analysis, persistent storage, an LLM interface for natural-language questions, and automated report generation.

## Detailed report

See [`documentation/final_project_report.md`](documentation/final_project_report.md) for the consolidated project report.

## Disclaimer

This is a learning and portfolio project using synthetic banking transaction data. It is not intended for production banking, financial decisions, or regulatory reporting.
