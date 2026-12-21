<div align="center">

<img src="asssets/banner.svg" alt="Maharashtra Census Analytics Dashboard, 2001–2011" width="100%">

<a href="#overview"><img src="https://img.shields.io/badge/Overview-10233F?style=for-the-badge" alt="Overview"></a>
<a href="#key-findings"><img src="https://img.shields.io/badge/Key%20Findings-10233F?style=for-the-badge" alt="Key Findings"></a>
<a href="#dashboard-preview"><img src="https://img.shields.io/badge/Dashboard-10233F?style=for-the-badge" alt="Dashboard"></a>
<a href="#getting-started"><img src="https://img.shields.io/badge/Getting%20Started-10233F?style=for-the-badge" alt="Getting Started"></a>
<a href="#author"><img src="https://img.shields.io/badge/Contact-10233F?style=for-the-badge" alt="Contact"></a>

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
├── asssets/          # README banner and chart
├── dashboard/        # Power BI report (.pbix)
├── data/             # Cleaned census and comparison files (CSV)
├── docs/             # Data dictionary
├── notebooks/        # Census comparison notebook
├── screenshots/      # Dashboard previews
└── README.md
```

---

## Getting Started

**Requirement:** [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (Windows)

**1. Clone the repository**

```bash
git clone https://github.com/aditya280505/Maharashtra-Religion-Demographics-Census-Analysis.git
```

**2. Open the report**

Open `dashboard/Maharashtra_Religion_Demographics.pbix` in Power BI Desktop.

**3. Explore**

Browse the report pages and use the filters to explore the data.

> [!NOTE]
> GitHub cannot display `.pbix` files. See [Dashboard Preview](#dashboard-preview) for a quick look.

---

## Scope and Limitations

| Area | What to keep in mind |
| :--- | :--- |
| **Time period** | Compares 2001 and 2011 only, with no year-by-year trend |
| **Currency** | Figures reflect the census years, not today's population |
| **Interpretation** | Shows what changed, not why it changed |

---

## Author

<div align="center">

### Aditya Pravin Borgaonkar

B.Tech, Computer Science Engineering (Artificial Intelligence & Analytics)<br>
Pune, Maharashtra, India

<a href="mailto:borgaonkaraditya1@gmail.com"><img src="https://img.shields.io/badge/Email-borgaonkaraditya1%40gmail.com-10233F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email borgaonkaraditya1@gmail.com"></a>
<a href="https://github.com/aditya280505"><img src="https://img.shields.io/badge/GitHub-aditya280505-10233F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub aditya280505"></a>

</div>
