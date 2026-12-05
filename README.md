# SynthData | Sales & Marketing Analytics

**End-to-end Python analytics portfolio project**  
Vanesa Piccirillo · December 2026

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-Explore_Now-26A69A?style=for-the-badge&logo=plotly&logoColor=white)](https://nesap.github.io/synthdata-python-analytics/dashboard.html)

![Python](https://img.shields.io/badge/Python-3.13-285A72) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-26A69A) ![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Dashboard-285A72)

## Overview

This capstone was successfully completed as part of the **Data Analytics with Python** program (80 hours), offered by Talento Tech through the Ministry of Education of the Buenos Aires City Government. SynthData is a simulated business. The project applies a complete analytics workflow to sales, customer and marketing datasets, with the aim of supporting commercial decision-making through validated KPIs, exploratory analysis and interactive visualizations.

## Executive dashboard

![SynthData interactive dashboard, all categories](assets/dashboard-preview.png)

[Download the interactive HTML dashboard](dashboard.html) and open it in a browser. It works offline without Python. Use the category dropdown to update the four panels and headline KPIs together; hover over charts to inspect values. GitHub's file preview may show HTML source rather than render the dashboard. Alternatively, enable GitHub Pages and open the published `dashboard.html` page.

[View the Electronics filter screenshot](assets/dashboard-electronics.png)

## Key results

| KPI | Result |
|---|---:|
| Original sales records | 3,035 |
| Valid sales transactions | 2,998 |
| Units sold | 19,495 |
| Total revenue | 1,467,093.52 MU |
| Average revenue per transaction | 489.36 MU |
| Products analyzed | 30 |
| High-performing products | 14 |
| Customer records assessed | 567 |
| Marketing campaigns | 90 |

MU = monetary units; the currency is not specified in the source data. All figures describe a simulated business rather than actual company results.

## Analytical workflow

1. **Data collection and profiling:** load three source CSVs, inspect types, missing values and duplicates, and calculate preliminary sales with Python dictionaries.
2. **Data quality:** normalize text, parse prices and dates, remove 35 duplicate sales and quarantine two incomplete records without imputing revenue.
3. **Commercial analysis:** calculate transaction, product, category and time-based KPIs; define high performance as revenue at or above the average product revenue (48,903.12 MU).
4. **Data integration:** aggregate sales and marketing to product level, validate join cardinality and reconcile totals to prevent duplicated revenue or campaign costs.
5. **Statistical analysis:** measure central tendency and dispersion, compare distributions and calculate Pearson correlations at transaction and product levels.
6. **Reporting:** build a consolidated product summary, static visualizations and a four-panel interactive Plotly dashboard.

## Business insights

- Home appliances led category revenue (505,299.63 MU, 34.44% of the total), followed by electronics (482,577.80 MU) and home decor (479,216.09 MU). The mix is relatively balanced.
- The table lamp (*Lámpara de mesa*) was the highest-revenue product (82,276.38 MU), followed by headphones and microwave ovens.
- May had the highest monthly revenue (143,727.25 MU), while June had the lowest (108,480.17 MU). Q1 was the strongest quarter. A single year does not establish recurring seasonality.
- Price and quantity have almost no linear correlation (r = −0.002). Quantity and revenue have a stronger positive association (r = 0.773), partly because revenue is defined as price × quantity.
- Product-level marketing cost and revenue have a weak positive correlation (r = 0.242). This is not proof of advertising effectiveness or causal impact.

### Exploratory analysis

![Transaction revenue distribution and top products](assets/sales-eda.png)

### Correlation analysis

![Pearson correlation heatmaps](assets/correlations.png)

Additional figures: [time trends](assets/time-trends.png) · [advanced statistical visualizations](assets/statistical-visualizations.png).

## Recommendations and limitations

- Track inventory and availability of leading products; collect cost-of-goods data before judging profitability.
- Investigate monthly variation alongside promotions, stock and pricing information.
- Validate required sales fields and IDs at entry.
- Align campaign measurement windows, confirm monetary units and collect attribution data before evaluating ROI or ROAS.

The sales period is January–December 2024, while campaign records extend into February 2025. There is no customer-to-sale key, campaign attribution, confirmed common currency or product cost data. The analysis is descriptive, not a causal model or a claim of commercial impact.

## Technology stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook · Google Colaboratory

## Repository structure

```text
synthdata-python-analytics/
├── README.md
├── SynthData_Analytics.ipynb       # English notebook with executed outputs
├── dashboard.html                  # Standalone interactive dashboard
├── assets/                         # Dashboard screenshots and statistical figures
├── outputs/product_summary.csv     # Aggregated product-level results
├── data/README.md                  # Source data instructions and schema
├── requirements.txt
└── .gitignore
```

## Reproduce the analysis

The notebook includes outputs calculated from the original course data. To rerun it, obtain authorized copies of the three source files and place them in `data/` (see [data instructions](data/README.md)). The original files are deliberately excluded from this repository.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook SynthData_Analytics.ipynb
```

Run the notebook from the repository root. Alternatively, open it in Google Colab and upload the three authorized CSVs when prompted. The notebook regenerates the product summary, charts and dashboard. The browser screenshots are included as a preview and are not regenerated by the notebook.

## Data privacy and provenance

The original course datasets were supplied for educational use; redistribution authorization has not been verified. Raw files, customer-level records, names, identifiers, individual incomes, private Drive links and certificate identification details are not included. Only aggregate results and commercial visualizations are retained. Confirm permission to share these derived materials before publishing the repository publicly.

The source product labels are retained in Spanish to preserve their original meaning; the analysis, category labels, documentation and chart titles are in English.

## Author

**Vanesa Piccirillo** · Data Analytics with Python capstone portfolio
