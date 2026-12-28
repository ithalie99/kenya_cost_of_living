# Kenya Cost of Living Intelligence

An exploratory study of Kenya's consumer price index (CPI), with analysis code, methods notes and a Power BI report theme.

## Research question

How did Kenya's CPI and reported division contributions change from January 2024 through September 2026, and how can monthly fuel-price and exchange-rate series be compared descriptively with inflation?

## Key findings

- The CPI rose about 13.3% from January 2024 to September 2026.
- Food and Non-Alcoholic Beverages was the largest average contributor to annual inflation (January 2025 to September 2026).
- Transport's contribution grew the most, from 0.1 to 1.6 percentage points.
- Petrol and diesel changes moved closely with Transport CPI, but the relationship weakens sharply without April and May 2026.
- No stable relationship was found between the exchange rate and inflation.

These are observational results and do not show cause. Fuel prices are provisional. CPI describes a representative basket, not each household's costs.

## Contents

- `notebooks/`
  - `01_knbs_data_acquisition`: collecting KNBS reports and extracting CPI values
  - `02_cpi_exploratory_analysis`: CPI trends, divisions and contributions
  - `03_inflation_drivers_analysis`: fuel-price and exchange-rate comparisons
- `research/`: source links and a data dictionary
- `powerbi/`: report theme only, not the report

The notebooks are exploratory working records. Their outputs are cleared, but they contain some source values typed into the code and written interpretations. Source PDFs, datasets and the Power BI report are not included.

## Setup

Requires Python 3.12 or newer. In Windows PowerShell:

```powershell
git clone https://github.com/ithalie99/kenya_cost_of_living.git
cd kenya_cost_of_living
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

On macOS or Linux, activate with `source .venv/bin/activate`.

## Running the notebooks

A fresh clone will not run from start to finish, because the notebooks need local source and intermediate files that are not included. See [data sources](research/data_sources.md) and the [data dictionary](research/data_dictionary.md). The notebooks are numbered in the order they were developed.

## Data and licensing

Sources include the Kenya National Bureau of Statistics, the Energy and Petroleum Regulatory Authority and the Central Bank of Kenya; see the source register for the rest. Third-party material remains subject to its publishers' terms. This repository grants no rights to it.
