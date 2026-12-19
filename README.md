# Medical Laboratory Performance Analytics

End-to-end analytics project built from `Medical_Lab_Looker_Studio_Ready.xlsx`
(3,000 laboratory orders, 4 branches, 6 test categories, 1 Jun - 30 Nov 2026, currency EGP).

## Deliverables

| File | What it is |
|---|---|
| `Medical_Lab_Dashboard.html` | Interactive 3-page dashboard (single self-contained file; works offline) |
| `Medical_Lab_Analysis_Workbook.xlsx` | Original workbook (unchanged) plus 13 documented analysis sheets driven by live formulas |
| `Medical_Lab_Analytical_Report.pdf` | 10-page report: summary, data prep, KPIs, revenue, branches, TAT, satisfaction, abnormal results, findings, recommendations |
| `Medical_Lab_Presentation.pptx` | 15-slide deck with native (editable) charts and speaker notes |
| `README.md` | This file |

## Key results

| KPI | Value |
|---|---|
| Total orders / unique patients | 3,000 / 1,480 |
| Net revenue | EGP 757,126.50 (EGP 252.38 per order) |
| On-time delivery rate | 65.33% (1,960 of 3,000) |
| Average turnaround time | 7.68 h (expected 7.29 h) |
| Average delay vs expected | 0.79 h over all orders; 1.83 h over delayed orders only |
| Average satisfaction | 4.11 / 5 |
| Abnormal / critical results | 29.4% / 4.2% |

Main findings: timeliness is the weak spot; home sample collection is on time only 32.9% of the time (walk-in 71.4%);
CBC and urine tests cause 39.5% of delays; branches are statistically indistinguishable on timeliness, satisfaction and abnormal rate.
Full detail and recommendations are in the PDF report.

## Data preparation

The original data were **not modified**. A 21-point audit (sheet `Data_Quality`) found no missing values, duplicates, whitespace or
label problems. Every derived field was recomputed independently and matched on all 3,000 rows. Points worth knowing:

* `Net_Revenue_EGP = Base_Price x (1 - Discount%) + Home_Visit_Fee` (the fee is not discounted).
* **SLA rule (inferred from the data, zero exceptions):** an order is on time when `Actual_TAT <= 1.15 x Expected_TAT`.
  This is why 773 on-time orders still have `Delay_Hours > 0`. The 15% tolerance is an inference, not a documented policy.
* `Abnormal_Flag` covers *Abnormal* results only; the 126 *Critical* results are reported separately.
* Satisfaction values run 2 to 5 (no 1s recorded).
* The three summary sheets in the source workbook were checked against the raw data and match exactly.

## Calculation definitions

| Metric | Formula |
|---|---|
| Total orders | count of `Order_ID` |
| Unique patients | distinct `Patient_ID` |
| Total revenue | sum of `Net_Revenue_EGP` |
| On-time rate | sum of `On_Time_Flag` / orders |
| Average turnaround | mean of `Actual_TAT_Hours` |
| Average delay | mean of `Delay_Hours` (all orders). The delayed-only variant is `AVERAGEIFS(Delay_Hours, On_Time_Flag, 0)` |
| Average satisfaction | mean of `Patient_Satisfaction` |
| Abnormal rate | sum of `Abnormal_Flag` / orders (critical rate = `Result_Status = "Critical"` / orders) |

The dashboard KPIs, workbook formulas and pandas calculations were cross-checked (407 dimension cells and all KPIs: 0 mismatches).

## Using the dashboard

1. Open `Medical_Lab_Dashboard.html` in any modern browser (no internet needed; all data and Chart.js are embedded).
2. **Pages:** use the tabs at the top - *1 Overview*, *2 Performance*, *3 Advanced*. The URL hash (`#overview`, `#performance`, `#advanced`) deep-links to a page.
3. **Filters (apply to every chart, table and KPI):**
   * *From / To* - date range.
   * *Branch* and *Test category* - tap chips to include or exclude; tap again to restore.
   * *Reset filters* - restores everything. On phones, the **Filters** button reveals the filter bar.
4. **Trend granularity:** on page 2, switch *Monthly / Weekly / Daily* for both the orders and revenue charts.
5. Hover (or tap) any chart element for exact values. Tables on page 3 colour the best value teal and the weakest amber.
   Turnaround time is not ranked across categories because each test has its own expected TAT.
6. The *Key insights* panel on page 3 is generated from the filtered data and updates with the filters.

Page contents:

* **1 Overview:** Total orders, unique patients, revenue, on-time rate, average TAT, average satisfaction; orders by branch; revenue, average delay and satisfaction by test category.
* **2 Performance:** orders over time; revenue trend; average TAT and on-time rate by branch; abnormal (and critical) rate by category.
* **3 Advanced:** revenue by branch; satisfaction by branch; branch comparison table; test-category table; on-time heat map (branch x category); walk-in vs home collection; satisfaction by SLA outcome; revenue by test; auto-generated insights.

Design: dark navy (`#0B1F3A`) and teal (`#14B8A6`) palette, responsive grid (desktop, tablet, phone), keyboard-focusable controls.

## Workbook guide

New sheets (teal tabs) sit beside the six original sheets (navy tabs). Nothing in the original sheets was changed. All new numbers are formulas
over `medical_lab`, so they recalculate if the data change: `KPI_Summary`, `Branch_Analysis`, `Category_Analysis`, `Monthly_Analysis`,
`VisitType_Analysis`, `Test_Analysis`, `Payment_Analysis`, `AgeGroup_Analysis`, `Branch_x_Category`, `Satisfaction_Drivers`, `Data_Quality`, `Data_Dictionary`, `README`.

## Reproducing the dashboard in Looker Studio

Looker Studio could not be accessed directly from this environment, so the dashboard was built as an interactive HTML application.
To recreate it in Looker Studio:

1. **Data source:** upload `Medical_Lab_Looker_Studio_Ready.xlsx` to Google Sheets, then in Looker Studio choose *Add data > Google Sheets > medical_lab*.
   Set `Order_Date` to *Date*, the revenue, TAT, delay and satisfaction fields to *Number*, and `On_Time_Flag` / `Abnormal_Flag` to *Number*.
2. **Calculated fields (create at data-source level):**

   | Name | Formula |
   |---|---|
   | On-Time Rate | `SUM(On_Time_Flag) / COUNT(Order_ID)` (format as %) |
   | Abnormal Rate | `SUM(Abnormal_Flag) / COUNT(Order_ID)` |
   | Critical Rate | `COUNT_DISTINCT(CASE WHEN Result_Status = "Critical" THEN Order_ID END) / COUNT(Order_ID)` |
   | Avg Delay (h) | `AVG(Delay_Hours)` |
   | Unique Patients | `COUNT_DISTINCT(Patient_ID)` |
   | Avg Order Value | `SUM(Net_Revenue_EGP) / COUNT(Order_ID)` |

3. **Theme and layout:** *Theme and layout > Customize*: background `#081A31`, card/panel `#0F2747`, text `#E8F0F8`, accent `#14B8A6`,
   secondary `#F59E0B`; font Inter or Roboto; canvas 1360 x 900 per page. Create three pages: *Overview*, *Performance*, *Advanced*.
4. **Page 1:** six scorecards (Record Count = Total Orders; Unique Patients; SUM Net_Revenue_EGP; On-Time Rate; AVG Actual_TAT_Hours; AVG Patient_Satisfaction).
   Bar charts: Branch x Record Count; Test_Category x SUM Net_Revenue_EGP; Test_Category x Avg Delay (h); Test_Category x AVG Patient_Satisfaction.
5. **Page 2:** time series (dimension `Order_Date`, granularity Month/Week/Day) for Record Count and SUM Net_Revenue_EGP; bar charts: Branch x AVG Actual_TAT_Hours,
   Branch x On-Time Rate; stacked bar: Test_Category x Abnormal Rate and Critical Rate.
6. **Page 3:** donut Branch x SUM Net_Revenue_EGP; bar Branch x AVG Patient_Satisfaction; two tables (Branch / Test_Category with Orders, Revenue, On-Time Rate,
   AVG TAT, Avg Delay, AVG Satisfaction, Abnormal Rate) using heatmap conditional formatting; pivot table Branch x Test_Category with On-Time Rate (heatmap);
   scorecard-style comparison of `Visit_Type`; bar chart `SLA_Status` x AVG Patient_Satisfaction.
7. **Filters:** add a *Date range control* (default: custom, 2026-06-01 to 2026-11-30), a *Drop-down list* on `Branch` and a *Drop-down list* (multi-select) on `Test_Category`.
   Make each control *report-level* (Setup > Make report-level) so it applies to all pages.
8. **Responsive:** in *Layout* choose *Fit to width* and keep chart widths in multiples of the 12-column grid so Looker Studio's mobile view stacks them cleanly.

## Limitations

* Six months of data: seasonality and year-on-year trends cannot be assessed.
* No cost, staffing or delay-cause data: revenue is not margin, and findings show *where* problems are, not *why*.
* All findings are associations from observational data; the illustrative scenarios (for example home collection reaching walk-in on-time performance) are not forecasts.
* Branch differences are small and not statistically significant (on-time p = 0.70; satisfaction p = 0.87; abnormal rate p = 0.82).

## Reproducibility

Charts in the report and deck, and the dashboard's embedded data, were generated from the `medical_lab` sheet with Python (pandas, matplotlib, reportlab) and Chart.js.
