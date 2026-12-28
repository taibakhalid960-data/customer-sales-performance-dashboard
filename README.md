# Customer Sales Performance Dashboard

## Project Overview
An interactive Customer Sales Performance Dashboard built in Microsoft Power BI to explore revenue, profit, profit margin, average order value, regional performance, product categories, customer segments, top products, and monthly trends.

## Tools & Technologies
- Microsoft Power BI
- DAX
- Power Query
- Microsoft Excel

## Dashboard Features
- KPI cards: Total Revenue, Total Profit, Average Order Value, and Profit Margin
- Revenue and profit by region
- Revenue by product category
- Top 10 products by revenue
- Monthly revenue and profit trends
- Revenue by customer segment
- Interactive slicers for Region, Product Category, and Segment

## Data
The `Dataset` folder contains the source data exported from the `Raw Data` worksheet of the supplied Excel workbook. The dataset contains 50 order records.

## DAX Measures

```DAX
Total Revenue = SUM('Raw Data'[Order Value])
```

```DAX
Total Profit = SUM('Raw Data'[Profit])
```

```DAX
Average Order Value = AVERAGE('Raw Data'[Order Value])
```

```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Revenue], 0)
```

Format the Profit Margin measure as Percentage in Power BI.

## Key Findings
See [`Documentation/Key_Insights.md`](Documentation/Key_Insights.md) for findings calculated from the supplied workbook.

## Repository Structure
```text
customer-sales-performance-dashboard/
├── Dataset/
│   └── customer_sales_data.csv
├── PowerBI/
│   └── (add your .pbix file here)
├── Dashboard_Screenshots/
│   └── dashboard_overview.png
├── Documentation/
│   └── Key_Insights.md
├── .gitignore
└── README.md
```

## How to Use
1. Open Power BI Desktop.
2. Import `Dataset/customer_sales_data.csv`.
3. Create the DAX measures listed above.
4. Recreate or open the report after adding your `.pbix` file to the `PowerBI` folder.
5. Use the slicers to explore performance by region, category, and segment.

## Author
Taiba Khalid
