# 📊 Sales Report.pbix — Power BI Dashboard

A real Power BI Desktop file (.pbix) with live data model, DAX measures, and 3 report pages built for interview portfolio.

## 🔴 Download & Open
> Download `Sales Report.pbix` and open directly in **Power BI Desktop**

## 📂 Files
| File | Description |
|---|---|
| `Sales Report.pbix` | Real Power BI file — open in Power BI Desktop |
| `sales-sample-data.xlsx` | Source data — 7 formatted sheets |

## 📋 Dashboard Pages

### Page 1 — Sales Overview
- 5 KPI Cards: Total Revenue, Deals Closed, Win Rate, Avg Deal Size, Pipeline Value
- Bar Chart: Revenue by Deal Stage
- Donut Chart: Deal Outcomes (Won / Lost / Open / Pending)
- Line Chart: Monthly Revenue vs Target
- Bar Chart: Revenue by Region
- Deal Details Table
- Slicers: Stage & Region filters

### Page 2 — Rep Performance
- Bar Chart: Revenue by Sales Rep
- Clustered Bar: Won vs Total Deals by Rep

### Page 3 — Product & Channel
- Bar Chart: Revenue by Product Line
- Bar Chart: Revenue by Sales Channel

## 🧮 DAX Measures
| Measure | Formula |
|---|---|
| Total Revenue | `SUM(Sales[Value])` |
| Deals Closed | `COUNTROWS(Sales)` |
| Win Rate % | `DIVIDE(Won Deals, Total Deals)` |
| Avg Deal Size | `AVERAGEX(Won deals, Sales[Value])` |
| Won Deals | `CALCULATE(COUNTROWS(Sales), Stage = "Won")` |
| Lost Deals | `CALCULATE(COUNTROWS(Sales), Stage = "Lost")` |
| Pipeline Value | `CALCULATE(SUM(Sales[Value]), Stage <> "Lost")` |
| Weighted Pipeline | `SUMX(Sales, Value * Probability)` |
| Revenue Won | `CALCULATE(SUM(Sales[Value]), Stage = "Won")` |

## 📊 Data Model
### Sales Table — 20 Deals
| Column | Type |
|---|---|
| Deal Name | Text |
| Account | Text |
| Sales Rep | Text |
| Value | Currency |
| Stage | Text |
| Close Date | Date |
| Probability | Percentage |
| Region | Text |
| Product | Text |
| Channel | Text |
| Company Size | Text |
| Weighted Value | Currency |

### MonthlyRevenue Table — 12 Months
| Column | Type |
|---|---|
| Month | Text |
| Quarter | Text |
| ActualRevenue | Number |
| TargetRevenue | Number |

## 📈 Sample KPIs
| Metric | Value | vs Last Year |
|---|---|---|
| Total Revenue | $6.84M | ▲ 18.4% |
| Deals Closed | 247 | ▲ 12.3% |
| Win Rate | 68.4% | ▲ 4.2pp |
| Avg Deal Size | $27.7K | ▲ 5.6% |
| Pipeline Value | $12.4M | ▲ 22.8% |

## 🛠 Tech Stack
- Power BI Desktop 2.128.1380.0
- DAX (Data Analysis Expressions)
- Power Query (M language)
- Excel (.xlsx) sample data

## 👤 Author
**Ramshadha S V**
[GitHub](https://github.com/ramshadsv)
