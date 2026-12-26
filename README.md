# Italian Justice System Workload (2003-2024)

A national exploratory analysis of 22 years of pending civil and criminal proceedings in Italy, their population-adjusted pressure and the composition of civil litigation.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/lucalullo/italy-justice-system-workload-2003-2024)

[Kaggle dataset](https://www.kaggle.com/datasets/lucalullo/italy-justice-system-workload-2003-2024) · [GitHub repository](https://github.com/lucalullo/italian-justice-system-analysis) · [Original notebook](italian-justice-system-workload-2003-2024.ipynb)

[![Civil and criminal pending cases per 100,000 residents in 2003 and 2007, with descriptive workload trends across 2003-2024.](project-infographic.png)](project-infographic.png)

[View full-size infographic](project-infographic.png)

## Overview

Three tables combine national justice statistics and resident population, as documented in the notebook. The analysis distinguishes civil and criminal proceedings, including criminal cases before Justices of the Peace, and uses per-100,000-resident indicators alongside counts.

## Methodology

- Load and inspect `civile.csv`, `penale.csv` and `indicatori.csv`; each contains 22 yearly rows.
- Plot national pending civil cases and pending criminal cases including Justice of the Peace cases.
- Compare civil and criminal pending-case counts per 100,000 residents.
- Compare the shares of ordinary civil litigation (SICID) and enforcement/insolvency proceedings (SIECIC).

```text
Ministry of Justice + ISTAT data
    → Three national annual tables
    → Counts + rates per 100,000 residents
    → Civil case shares + trend interpretation
```

## Observed results

The archived notebook reports these descriptive patterns for the full 2003-2024 period:

- Civil pending cases increase toward a peak around 2009, followed by a prolonged decline and a small rise in the final year.
- Criminal pending cases increase toward the mid-2010s and subsequently decline, particularly toward the end of the series.
- Population-adjusted civil pressure stays higher than criminal pressure; both decline over the later part of the observed period.
- Ordinary civil litigation remains the dominant category, with enforcement and insolvency cases comprising the smaller share.

The saved table previews also show the exact early-period examples below. These are not end-of-series figures.

| Indicator | 2003 | 2007 |
| --- | ---: | ---: |
| Pending civil proceedings | 4,597,480 | 5,294,561 |
| Pending criminal proceedings, incl. Justice of the Peace | 1,397,928 | 1,542,244 |
| Pending civil cases per 100,000 residents | 8,039.47 | 9,048.87 |
| Pending criminal cases per 100,000 residents | 2,444.51 | 2,635.83 |

Evidence: cells 4-6 (table previews), 7-10 (charts) and 11 (notebook interpretation).

## Getting started

### Requirements

Python 3, pandas, Matplotlib, Jupyter Notebook and IPython. The existing requirements file records the main dependencies; it is not a version lock.

For local study, install the main dependencies in a suitable Python environment:

```bash
python -m pip install -r requirements.txt
```

### Data and execution

Download [Italy Justice System Workload (2003-2024)](https://www.kaggle.com/datasets/lucalullo/italy-justice-system-workload-2003-2024). The notebook identifies the Italian Ministry of Justice and ISTAT as the original data sources.

| File | Contents |
| --- | --- |
| `civile.csv` | Pending civil proceedings by judicial level |
| `penale.csv` | Criminal proceedings, totals including and excluding Justice of the Peace |
| `indicatori.csv` | Population, workload per 100,000 residents and composition indicators |

The original paths are under `/kaggle/input/datasets/lucalullo/italy-justice-system-workload-2003-2024/`. The CSV files are not included.

For hosted or local study, open the archived notebook with the dataset attached. For local execution, start Jupyter in the project directory:

```bash
jupyter notebook
```

Open [italian-justice-system-workload-2003-2024.ipynb](italian-justice-system-workload-2003-2024.ipynb). If paths, dependencies or runtime settings need adjustment, use a separate working copy. Keep the archived export unchanged.

## Repository structure

```text
italian-justice-system-analysis/
├── README.md
├── project-infographic.png
├── italian-justice-system-workload-2003-2024.ipynb
├── requirements.txt
└── .gitignore
```

## Documentation

- [Project infographic](project-infographic.png) - visual overview, results and interpretation.
- [Original notebook](italian-justice-system-workload-2003-2024.ipynb) - archived implementation and saved outputs. Cell references in this README and infographic use one-based notebook positions, including Markdown cells. The Kaggle link may show a newer revision unless a specific version is linked.

## Limitations

- A pending-case stock is not a measure of processing time, clearance rate or judicial efficiency.
- National aggregates conceal differences between territories and court levels; changes in reporting are not evaluated.
- The labels for composition indicators describe case shares, not validated measures of social conflict or economic distress.
- Charts and trend descriptions are exploratory; no formal causal reform analysis or forecast is provided.
- The period ends in 2024; no later workload is inferred.

## Project status

Archived notebook experiment. The repository preserves the original Kaggle export, including its code, metadata and saved outputs. The documentation describes the archived run; it does not report a new experiment.

## Related projects

- [Italy Water Losses & Global AI Water Use](https://github.com/lucalullo/italy-water-losses-global-ai-water-use-analysis)
- [Global Emissions and Temperature](https://github.com/lucalullo/global-emissions-and-temperature-1950-2024)

## License

No repository-level license is specified. Third-party data and dependencies are subject to their respective terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
