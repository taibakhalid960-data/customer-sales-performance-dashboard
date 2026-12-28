Customer Sales Performance Dashboard

Project Overview
Developed an interactive Customer Sales Performance Dashboard using Microsoft Power BI to analyze sales performance and generate meaningful business insights.

The dashboard provides an overview of revenue, profit, profit margin, average order value, regional performance, product categories, and customer segments.

Tools & Technologies
- Microsoft Power BI
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Power Query

Dashboard Features

1. Key Performance Indicators (KPIs)
- Total Revenue
- Total Profit
- Average Order Value
- Profit Margin

2. Sales Analysis
- Revenue by Region
- Profit by Region
- Revenue by Product Category
- Profit by Product Category

3. Product Analysis
- Top 10 Products based on sales value

4. Trend Analysis
- Monthly Revenue Trend
- Monthly Profit Trend

5. Customer Segment Analysis
- Revenue distribution across Consumer, Corporate and Home Office segments.

6. Interactive Filters
- Region
- Product Category
- Customer Segment

DAX Measures

Total Revenue
```DAX
Total Revenue = SUM('Raw Data'[Order Value])
```

Total Profit
```DAX
Total Profit = SUM('Raw Data'[Profit])
```

Average Order Value
```DAX
Average Order Value = AVERAGE('Raw Data'[Order Value])
```

Profit Margin
```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Revenue], 0)
```

Business Insights
- Compared revenue and profit performance across different regions.
- Identified high-performing product categories.
- Analyzed the top-selling products.
- Evaluated monthly revenue and profit trends.
- Compared sales contribution across customer segments.

Project Deliverables
- Interactive Power BI dashboard (.pbix)
- Source dataset
- Dashboard screenshots
- Project documentation

Author
Taiba Khalid

Aspiring Data Analyst | Power BI | SQL | Excel | Python
