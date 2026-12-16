# Banking Transaction Data Quality & Analysis Report

**Project:** AI-Powered Data Quality & Data Analyst Agent  
**Dataset:** Sample Banking Transactions  
**Technology:** n8n, JavaScript, SQL, Supabase (project technology stack)

## 1. Project Overview

This project demonstrates an automated data quality assessment and transaction analysis workflow using synthetic banking transaction data.

The workflow identifies data quality issues, investigates duplicate transaction IDs, separates conflicting records for review, produces a validated clean dataset, and generates transaction-level business summaries.

## 2. Original Dataset

The source CSV contained:

- **30,050** banking transaction records.
- **8** columns:
  - `transaction_id`
  - `customer_id`
  - `transaction_date`
  - `transaction_type`
  - `amount`
  - `currency`
  - `merchant`
  - `status`

## 3. Data Quality Assessment

The initial assessment evaluated missing customer IDs, missing and invalid amounts, invalid transaction dates, and duplicate transaction IDs.

| Metric | Result |
|---|---:|
| Total records assessed | 30,050 |
| Passed records | 29,132 |
| Failed records | 918 |
| Data quality score | 97% |
| Missing customer IDs | 181 |
| Missing amounts | 88 |
| Invalid amounts | 179 |
| Invalid transaction dates | 90 |
| Duplicate transaction ID records | 390 |

*Note: Issue counts can overlap because a single transaction may contain multiple quality issues.*

## 4. Duplicate Investigation

Duplicate transaction IDs were grouped and classified by comparing complete transaction records.

| Classification | Groups |
|---|---:|
| Exact duplicate only | 49 |
| Conflicting duplicate only | 140 |
| Mixed exact and conflicting | 1 |
| **Total duplicate groups** | **190** |

The investigation identified:

- 49 exact-only groups.
- 141 groups containing conflicting versions.
- 390 records across all duplicate groups.
- 50 redundant exact copies across the duplicate groups, including one exact copy within the mixed group.

Conflicting records were not automatically resolved because the source dataset does not establish which version is authoritative.

## 5. Data Cleaning and Quarantine

The cleaning process retained one copy of each non-conflicting transaction and excluded entire conflicting transaction ID groups from the clean dataset.

| Record reconciliation | Records |
|---|---:|
| Original records | 30,050 |
| Conflicting records quarantined | 292 |
| Exact duplicate copies removed | 49 |
| **Final clean records** | **29,709** |

The reconciliation is complete:

**30,050 − 292 − 49 = 29,709.**

The clean dataset was validated with:

- Missing transaction IDs: 0
- Duplicate transaction IDs: 0

The quarantine review report contains 141 conflict groups covering 292 records. All remain pending review and unresolved.

## 6. Transaction Analysis

Analysis was performed on the 29,709 retained records.

### Transaction amount analysis

| Metric | Result |
|---|---:|
| Valid positive amounts | 29,444 |
| Missing amounts | 88 |
| Non-numeric amounts | 0 |
| Zero amounts | 118 |
| Negative amounts | 59 |
| Total invalid amount records | 265 |
| **Total valid transaction amount** | **$12,389,816.31** |

### Transaction type breakdown

| Transaction type | Records |
|---|---:|
| DEBIT | 16,946 |
| CREDIT | 12,703 |
| TRANSFER | 26 |
| CHARGEBACK | 18 |
| UNKNOWN | 16 |

Transaction types were standardized to uppercase to consolidate case variations.

### Transaction status breakdown

| Status | Records | Percentage |
|---|---:|---:|
| COMPLETED | 25,641 | 86.31% |
| PENDING | 2,035 | 6.85% |
| FAILED | 1,457 | 4.90% |
| REVERSED | 576 | 1.94% |
| **Total** | **29,709** | **100%** |

The completed transaction rate was **86.31%**.

## 7. Business Observations

1. The original dataset achieved a 97% data quality score, although 918 records failed at least one validation check.
2. Duplicate transaction IDs require more than simple deduplication: 141 groups contained conflicting transaction versions.
3. Quarantining conflicting records prevents uncertain financial data from entering downstream analysis.
4. The cleaned dataset contains 29,709 records with unique, non-missing transaction IDs.
5. Missing and non-positive amounts require additional attention before financial reporting.
6. The completed transaction rate was 86.31%, while pending, failed, and reversed transactions accounted for the remainder.

## 8. Limitations and Further Work

- The dataset is synthetic and does not represent a live banking system.
- Conflicting transactions require review against an authoritative source or approval by an authorized reviewer.
- The quarantine status represents identification and tracking, not resolution.
- The clean dataset retains some records with missing or invalid customer and amount information; transaction ID validation alone does not establish complete business validity.
- The current implementation uses rule-based validation and JavaScript analysis. Integration of an LLM-powered analyst agent and natural-language reporting can be developed as a subsequent enhancement.

## 9. Conclusion

The workflow demonstrates an end-to-end approach to banking transaction data quality assessment, duplicate investigation, conflict quarantine, dataset cleaning, validation, and transaction analysis.

It establishes a clear record-level reconciliation between the original dataset, retained clean records, and quarantined records.

The project illustrates practical data engineering and data management concepts, including data profiling, validation rules, duplicate classification, exception handling, data reconciliation, and business reporting.
