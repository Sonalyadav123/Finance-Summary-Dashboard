# Finance Summary Dashboard | Power BI

## Project Overview

The **Finance Summary Dashboard** is an interactive financial reporting project designed to monitor revenue, expenses, and profit/loss performance across months, departments, categories, and payment methods.

The dashboard provides a consolidated view of financial performance and allows users to explore results using filters such as year, quarter, department, month, and payment method.

> **Project note:** The findings in this README are based on the dashboard shown in the project demonstration video. The underlying transaction-level dataset and PBIX file were not included with the video, so the analysis below should be treated as a visual dashboard review rather than an independently validated audit.

---

## Dashboard KPIs

| KPI | Displayed value |
| :--- | :--- |
| Revenue | 15.81M |
| Expense | 7.93M |
| Profit & Loss | 7.88M |
| Max Revenue | 2.50K |
| Max Expense | 1.25K |

### Key Financial Calculations

- **Profit / Loss:** Revenue − Expense
- **Displayed profit:** 15.81M − 7.93M = 7.88M
- **Approximate profit margin:** (7.88M ÷ 15.81M) × 100 = **49.84%**

The dashboard's `Max Revenue` and `Max Expense` cards display 2.50K and 1.25K respectively. Their exact business definitions (for example, maximum transaction amount or transaction count) should be confirmed from the underlying measure definitions before interpreting them.

---

## Business Insights

### 1. Overall Financial Performance

- The dashboard displays total revenue of **15.81M**.
- Total expenses are displayed as **7.93M**.
- The displayed profit/loss is **7.88M**.
- The approximate profit margin calculated from the displayed totals is **49.84%**.

**Business interpretation:** Revenue is approximately twice the displayed expenses. Management can monitor this relationship over time to understand whether profitability is improving or weakening.

### 2. Monthly Revenue and Expense

- Revenue is approximately **1.4M** in June and July, among the higher monthly values visible.
- November shows approximately **1.2M**, one of the lower revenue values visible.
- Monthly expenses appear to be approximately **0.6M–0.7M**.

**Business interpretation:** Compare months with lower revenue against their expense levels to identify periods where cost control or revenue generation may need attention.

### 3. Department-wise Profit/Loss

| Department | Displayed profit/loss |
| :--- | :--- |
| IT | 1.67M |
| Marketing | 1.59M |
| HR | 1.57M |
| Finance | 1.54M |
| Operations | 1.51M |

**Business interpretation:** IT has the highest displayed department value (1.67M), while Operations has the lowest (1.51M) among the five departments shown. The difference is approximately 0.16M.

### 4. Monthly Profit/Loss Trend

- The monthly chart displays values ranging from approximately **0.57M to 0.78M**.
- The plotted values appear to decline across the displayed category order.

**Business interpretation:** Investigate the months with lower profit/loss by comparing their revenue and expense values. Confirm the month sorting and date context in the source model before treating the chart as a chronological trend.

### 5. Category-level Analysis

The dashboard includes category-level revenue and expense visuals. These can help identify which categories contribute most to revenue and which categories account for a larger share of spending.

The exact category names and values are not sufficiently clear in the demonstration video to report them reliably.

---

## Dashboard Features

- Executive-level financial KPI cards
- Revenue analysis by month
- Expense analysis by month
- Revenue by category
- Expense by category
- Revenue and expense by department
- Profit/loss by department
- Monthly profit/loss trend
- Interactive slicers for:
  - Year
  - Quarter
  - Department
  - Month
  - Payment method
- Separate dashboard views for Overview, Revenue, Expense, and Profit & Loss

---

## Tools & Technologies

- **Microsoft Power BI** — dashboard visuals, KPI reporting, and interactive filtering
- **Data analysis** — revenue, expense, and profit/loss comparison
- **Business intelligence** — department-wise, category-wise, and time-based reporting

---

## Business Recommendations

1. Investigate the apparent decline in monthly profit/loss.
2. Compare revenue and expenses for lower-performing months.
3. Review department-level performance and understand the factors behind the difference between departments.
4. Monitor category-level expenses to identify possible cost-control opportunities.
5. Validate the definitions of the `Max Revenue` and `Max Expense` KPIs so that users interpret them correctly.

---

## How to Use This Project

1. Open the dashboard in Power BI Desktop if the `.pbix` file is available.
2. Use the Year and Quarter slicers to select the reporting period.
3. Filter by Department, Month, or Payment method.
4. Review the KPI cards and charts to understand how the selected filters affect financial performance.
5. Compare Revenue, Expense, and Profit & Loss views for a more complete analysis.

---

## Repository Contents

Suggested repository structure:

```text
Finance-Summary-Dashboard/
│
├── README.md
├── Finance.mp4
├── Dashboard-Screenshot.png
└── Finance-Summary-Dashboard.pbix
```

Only include the PBIX file, screenshot, or source dataset in the repository if you have those files and have permission to share them. The demonstration video alone does not contain the editable Power BI report or source transaction data.

---

## Limitations

- The reported figures are read from the dashboard demonstration and have not been reconciled against source transactions.
- Category-level labels and exact values are not clear enough in the video for reliable reporting.
- The meaning of the `Max Revenue` and `Max Expense` KPI cards needs confirmation.
- The monthly profit/loss chart's category order should be checked to ensure it represents chronological order.

---

## Conclusion

The Finance Summary Dashboard brings key financial metrics into one interactive report. It helps users review revenue, expenses, profitability, and department-level performance, while slicers support focused analysis across different reporting periods and business dimensions.

This project demonstrates practical business intelligence reporting and financial dashboard analysis using Power BI.
