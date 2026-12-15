<div align="center">

![SpaceX Launch Analytics — interactive dashboard](docs/media/hero.svg)

**Interactive exploration of Falcon 9 launch and landing records**

[Explore the data](#dataset-at-a-glance) · [Run locally](#run-locally) · [Application design](#application-design) · [Companion capstone](https://github.com/TheRealDataBoss/spacex-capstone)

`Python` · `pandas` · `Plotly` · `Dash`

</div>

---

## Overview

A focused, browser-based analytical application built for the IBM Data Science capstone. It connects a historical launch-record dataset to two reactive visualizations, allowing the reader to examine landing outcomes across launch facilities, payload ranges and booster categories without rewriting a query.

## Dataset at a glance

![Historical dataset summary: 56 records, 24 positive outcomes, and site-level outcome rates](docs/media/dataset-summary.svg)

| Launch site | Records | Successful outcomes | Observed success proportion |
|---|---:|---:|---:|
| KSC LC-39A | 13 | 10 | 76.9% |
| VAFB SLC-4E | 10 | 4 | 40.0% |
| CCAFS SLC-40 | 7 | 3 | 42.9% |
| CCAFS LC-40 | 26 | 7 | 26.9% |
| **All records** | **56** | **24** | **42.9%** |

Counts are derived from the bundled [CSV](spacex_launch_dash.csv), using `class = 1` as the successful-outcome indicator. These are descriptive sample proportions, not causal estimates or current launch statistics. All records are counted; no rows were removed for this summary.

## Application design

```mermaid
flowchart LR
    A["Historical launch CSV"] --> B["pandas DataFrame"]
    B --> C["Site dropdown"]
    B --> D["Payload slider"]
    C --> E["Outcome distribution"]
    C --> F["Payload vs outcome"]
    D --> F
    E --> G["Plotly Dash interface"]
    F --> G
```

| Interaction | Analytical output |
|---|---|
| Select all launch sites | Distribution of successful records by site |
| Select one launch site | Success and failure counts for that site |
| Adjust the payload range | Filter the payload/outcome scatter plot |
| Inspect booster categories | Compare color-coded observations in the scatter plot |

> [!NOTE]
> The all-site pie chart shows the composition of **successful** records, not a site-specific success rate. The site-rate table above uses the appropriate denominator for each site.

## Run locally

From the repository root, use a Python environment with pandas, Plotly and Dash installed:

```bash
python -m pip install pandas plotly dash
python spacex-dash-app.py
```

Open the local URL printed by Dash. The application expects the CSV in its current working directory. Python 3.11 was specified in the original project instructions; the repository does not currently pin dependency versions.

## Repository map

| Artifact | Purpose |
|---|---|
| [spacex-dash-app.py](spacex-dash-app.py) | Dashboard layout and callbacks |
| [spacex_launch_dash.csv](spacex_launch_dash.csv) | Bundled historical launch data |
| [docs/media/](docs/media/) | Static visual documentation |

## Interpretation and scope

This is an educational exploratory application, not a production forecasting service. The binary outcome scatter plot supports descriptive comparison; it does not establish the effect of payload on landing success. The source code and dataset are preserved from the original project.

**Related work:** [SpaceX Data Science Capstone](https://github.com/TheRealDataBoss/spacex-capstone) — the broader collection, wrangling, exploratory analysis, mapping and modeling notebooks.

---

<div align="center">
<sub>THE REAL DATA BOSS &nbsp; / &nbsp; APPLIED ANALYTICS &nbsp; / &nbsp; HISTORICAL DATA</sub>
</div>
