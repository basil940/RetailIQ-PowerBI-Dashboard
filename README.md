# RetailIQ: Power BI Sales Dashboard

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Status](https://img.shields.io/badge/Status-Completed-green)

## Project Overview
Interactive Power BI dashboard built on 2,000 e-commerce orders (2022-2024).
This is the dashboard phase of the RetailIQ project. The same numbers were
first calculated in Google Sheets, MySQL and Python, and the dashboard
totals match all three.

- SQL analysis: [RetailIQ-SQL-Analysis](https://github.com/basil940/RetailIQ-SQL-Analysis)
- Python EDA: [RetailIQ-Python-EDA](https://github.com/basil940/RetailIQ-Python-EDA)

## Dashboard
![Dashboard](screenshots/dashboard.png)

## What the Dashboard Shows
| Visual | Question it answers |
|---|---|
| KPI cards | Total sales, profit, profit margin %, return rate % |
| Line chart | How have monthly sales moved from 2022 to 2024? |
| Bar chart | Which category sells most? |
| Column chart | Which region earns the most profit? |
| Matrix heatmap | Where does each category sell best by region? |
| Slicers | Filter everything by Region and Year |

## DAX Measures
- Total Sales, Total Profit, Total Orders
- Profit Margin % = Total Profit / Total Sales
- Avg Order Value = Total Sales / Total Orders
- Return Rate % = returned orders / total orders

## Key Insights
- Sales fell about 15% in 2023 and stayed flat in 2024
- Category sales are nearly equal (₹1.40M to ₹1.52M)
- West leads in profit (₹3.8L); South and East trail at about ₹3.0L
- West x Clothing is the strongest region-category cell (₹395K)
- About 1 in 5 orders is returned (21.2%)

*Note: the dataset is synthetic, so small differences between groups may be random noise.*

## Tools Used
- Power BI Desktop, DAX, Power Query

## Project Structure
```
RetailIQ-PowerBI-Dashboard/
├── README.md
├── data/retail_orders.csv
├── powerbi/RetailIQ_Dashboard.pbix
└── screenshots/dashboard.png
```

## How to Open
1. Download `powerbi/RetailIQ_Dashboard.pbix`
2. Open it in Power BI Desktop (free)
3. If the data source path breaks, use **Transform data → Data source settings** to point to `data/retail_orders.csv`

## Author
**Basil**, Aspiring Data Analyst
📍 Kochi, Kerala
🔗 [LinkedIn](https://www.linkedin.com/in/basil-paul94) | [GitHub](https://github.com/basil940)
