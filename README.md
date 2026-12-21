<div align="center">

<img src="asssets/banner.svg" alt="Maharashtra Census Analytics Dashboard, 2001–2011" width="100%">

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0F172A?style=flat-square)
![Python](https://img.shields.io/badge/Python-Jupyter-3776AB?style=flat-square&logo=python&logoColor=white)
![Data](https://img.shields.io/badge/Data-Census%202001%20%7C%202011-2563EB?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)

[Overview](#overview) •
[Key Findings](#key-findings) •
[Dashboard](#dashboard-preview) •
[Getting Started](#getting-started) •
[Author](#author)

</div>

---

## Overview

This project examines how Maharashtra's population changed between the 2001 and 2011 Censuses. It turns census datasets into a three-page Power BI report with KPI cards, comparative charts and demographic breakdowns.

### Questions this project answers

- How much did the state's population grow over the decade?
- Did urban or rural areas contribute more to that growth?
- How is the population distributed across religious communities?
- How did each community's share change between 2001 and 2011?

---

## Key Findings

| Indicator | 2001 | 2011 | Change | Growth |
| :--- | ---: | ---: | ---: | ---: |
| **Total population** | 96,878,627 | 112,374,333 | +15,495,706 | 15.99% |
| **Rural population** | 55,777,647 | 61,556,074 | +5,778,427 | 10.36% |
| **Urban population** | 41,100,980 | 50,818,259 | +9,717,279 | 23.64% |
| **Urban share** | 42.43% | 45.22% | +2.79 pts | — |

<img src="asssets/growth.svg" alt="Animated chart of rural and urban population, 2001 and 2011" width="100%">

### Highlights

- **Growth was urban-led.** Urban areas accounted for about **62.7%** of the total population increase.
- **Urban growth outpaced rural growth.** The urban population grew at more than twice the rural rate (23.64% vs 10.36%).
- **The state became more urban.** The urban share rose from 42.43% to 45.22%.

<sub>Source: Census of India, 2001 and 2011.</sub>

---

## How the Project Works

```mermaid
flowchart LR
    A[Census data<br>2001 and 2011] --> B[Cleaning] --> C[Comparison] --> D[Power BI dashboard]
```

---

## Dashboard Preview

### 1. Maharashtra Overview

Total population, decadal growth and the rural–urban split.

<img src="screenshots/maharashtra_overview.png" alt="Maharashtra overview dashboard" width="100%">

### 2. Religion Analysis

Religion-wise population distribution, compared across 2001 and 2011.

<img src="screenshots/religion_analysis.png" alt="Religion analysis dashboard" width="100%">

### 3. Demographic Insights

Rural–urban shifts and changes in religion-wise population share.

<img src="screenshots/demographic_insights.png" alt="Demographic insights dashboard" width="100%">

---

## Tech Stack

| Tool | Purpose |
| :--- | :--- |
| **Power BI Desktop** | Report design and visualisation |
| **Power Query** | Data cleaning and transformation |
| **DAX** | Calculated measures and KPIs |
| **Python (Jupyter)** | Census comparison and analysis |
| **CSV** | Structured data storage |

---

## Repository Structure

```text
Maharashtra-Religion-Demographics-Census-Analysis/
├── dashboard/
│   └── Maharashtra_Religion_Demographics.pbix
├── data/
│   ├── census_2001_cleaned.csv
│   ├── census_2011_cleaned.csv
│   ├── maharashtra_population_comparison.csv
│   └── religion_comparison_2001_2011.csv
├── docs/
│   └── data_dictionary.md
├── notebooks/
│   └── 03_census_comparison.ipynb
├── screenshots/
│   ├── maharashtra_overview.png
│   ├── religion_analysis.png
│   └── demographic_insights.png
└── README.md
```

---

## Getting Started

**Prerequisite:** [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (Windows)

1. Clone the repository:

   ```bash
   git clone https://github.com/aditya280505/Maharashtra-Religion-Demographics-Census-Analysis.git
   ```

2. Open `dashboard/Maharashtra_Religion_Demographics.pbix` in Power BI Desktop.
3. Browse the report pages and use the filters to explore the data.

> **Note:** GitHub cannot render `.pbix` files. Use the screenshots above for a quick preview.

---

## Scope and Limitations

- The analysis compares two points in time (2001 and 2011), so it does not show year-by-year changes.
- The figures describe the population as recorded then and should not be read as current estimates.
- The report is descriptive. It shows what changed, not why.

---

## Author

**Aditya Pravin Borgaonkar**<br>
B.Tech, Computer Science Engineering (Artificial Intelligence & Analytics)<br>
Pune, Maharashtra, India

[![GitHub](https://img.shields.io/badge/GitHub-aditya280505-181717?style=flat-square&logo=github)](https://github.com/aditya280505)

---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
