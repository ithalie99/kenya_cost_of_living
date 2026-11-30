# Kenya Cost of Living Intelligence

This repository contains selected analysis code, methods documentation, and the Power BI report theme for a study of Kenya's consumer price index (CPI). It is a code-and-methods sample, not a packaged dataset or a ready-to-open dashboard.

## Research question

How did Kenya's CPI and reported division contributions change from January 2024 through September 2026, and how can monthly fuel-price and exchange-rate series be compared descriptively with inflation?

The analysis is observational. Co-movement and correlation do not establish cause and effect. CPI describes price changes for a representative basket and does not measure each household's personal cost of living.

## Public repository contents

- `notebooks/`: analysis and extraction code. Notebook outputs have been cleared from these public copies.
- `research/data_sources.md`: official source links and acquisition guidance.
- `research/data_dictionary.md`: descriptions of the local input files expected by the notebooks.
- `powerbi/Kenya Cost of Living Theme.json`: visual theme only; the Power BI report itself is not included.

No source PDFs, processed datasets, research extracts, generated charts, written results report, or Power BI report are distributed here. The data used in the original local analysis may be subject to third-party reuse terms that have not been confirmed. This repository does not grant rights to third-party materials.

## Sources and local data

The notebooks are not guaranteed to run from a fresh clone: they rely on source documents or intermediate files that are intentionally not bundled. See [the source register](research/data_sources.md) for official publication links and [the data dictionary](research/data_dictionary.md) for expected local input names and fields.

Before downloading, extracting, redistributing, or publishing source-derived data, review the publisher's terms and obtain permission where needed. Keep downloaded source files and generated data in the ignored local `data/` directory. Do not commit raw or processed data unless reuse rights have been confirmed.

## Setup

Use Python 3 and install the pinned dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Then review each notebook and its required local inputs before running it. Notebook execution may create local data or analysis outputs; these are excluded by `.gitignore`.

## Fuel analysis caveat

The local research included a provisional Nairobi fuel-price comparison. Its source intervals were not all verified against original EPRA notices. That analysis and its outputs are not included in this public version.

## Licensing

No license is provided for third-party data or source publications. Do not assume that public availability permits redistribution or relicensing. Any license added later should clearly distinguish original code and documentation from third-party material.
