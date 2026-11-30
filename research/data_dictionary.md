# Data Dictionary

## Availability and study conventions

This public repository does not include raw source documents, processed datasets, or research extracts. The file names and fields below describe local inputs used by the notebooks; they are not files distributed with this repository. Their formats may need to be recreated or adapted when sources are acquired.

- Main analysis window: January 2024–September 2026.
- CPI and exchange-rate baseline: December 2023, used where a preceding month is needed.
- Geography: Kenya for CPI and exchange rates; Nairobi for the provisional fuel analysis.
- CPI index change: `100 * (end_index / start_index - 1)`. Do not add monthly or annual inflation rates to estimate cumulative change.
- Division contribution is measured in percentage points and is distinct from a division's inflation rate.

## Expected local inputs

### `data/processed/kenya_monthly_cpi.csv`

Expected to contain the monthly headline CPI series.

| Field | Meaning |
|---|---|
| `reference_month` | CPI reference month in `YYYY-MM` format |
| `overall_cpi` | National overall CPI index |
| `annual_inflation_pct` | Published 12-month headline inflation rate |
| `source_file` | Source report filename |
| `extraction_method` | Extraction or verification method |
| `source_url` | Publisher's release or source page |

### `data/processed/kenya_cpi_divisions.csv`

Expected to contain monthly COICOP division measures.

| Field | Meaning |
|---|---|
| `reference_month` | CPI reference month in `YYYY-MM` format |
| `division` | COICOP expenditure division |
| `weight_pct` | Division weight, percent |
| `monthly_change_pct` | Published month-on-month division change |
| `annual_change_pct` | Published year-on-year division change |
| `source_file` | Source report filename |
| `extraction_method` | Extraction or verification method |

### `data/processed/kenya_cpi_official_contributions.csv`

Expected to contain official division contribution observations.

| Field | Meaning |
|---|---|
| `reference_month` | Contribution reference month |
| `division` | Standardized COICOP division |
| `core_contribution_pp` | Published core contribution, percentage points |
| `noncore_contribution_pp` | Published non-core contribution, percentage points |
| `total_contribution_pp` | Contribution measure used in analysis |
| `source_file` | Source report filename |
| `raw_division` | Division label as extracted |
| `raw_row` | Original extracted row text |
| `noncore_was_dash` | Whether the source represented non-core contribution with a dash |
| `noncore_analysis_pp` | Numeric value used in analysis, with source-dash handling documented |

### `data/processed/cbk_usd_kes_monthly_2023_2026.csv`

Expected to contain the CBK monthly average USD/KES exchange rate.

| Field | Meaning |
|---|---|
| `date` | First calendar day of the reference month |
| `usd_kes` | Monthly average KES per USD |
| `usd_kes_change` | Absolute month-to-month change |
| `usd_kes_pct_change` | Month-to-month percentage change |
| `source` | Source institution |

### `research/epra_nairobi_monthly_fuel_prices_provisional.csv`

An optional local input for exploratory fuel analysis. Expected fields include monthly average petrol, diesel, and kerosene prices (`*_avg_kes_litre`), observed and expected day counts, `needs_source_review`, `uses_secondary_source`, and the month.

This series is provisional. EPRA maximum retail prices are regulated ceilings, not transaction averages. Confirm every pricing interval against original notices before relying on or redistributing derived results. The fuel series is Nairobi-specific while Transport CPI is national; pricing cycles may not align with calendar months.

## Provenance and validation

For any locally acquired data, retain the publisher, exact release/table title, URL, publication and retrieval dates, original filename, checksum, unit, geography, observation period, extraction method, and revision notes. Validate manual or OCR extraction against the source publication. Keep source vintages and document transformations.

See [the source register](data_sources.md) for official publication links and reuse cautions. The repository does not supply these inputs or grant rights to redistribute them.
