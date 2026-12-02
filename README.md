Datheon Data Analytics & Power BI Internship

Four data analytics and business intelligence projects completed for the Datheon 2026 Engineering Cohort (Data Analytics & Power BI Internship, 4-week virtual programme).

Author: Mohamed Marzook Fathima Rifa
Programme: BSc (Hons) Data Science (Top-Up), London Metropolitan University
Credential ID: DT-2026-33PXK (verify at datheon.in/verify)
Projects at a glance

# 	Project	Dataset	Tools	Main deliverables

1	Exploratory Data Analysis on Superstore Retail Sales	Superstore sales (about 10,000 order lines, 2015-2018)	Python (Pandas, Matplotlib, Seaborn), Jupyter, Excel	Jupyter Notebook, Excel workbook
2	Interactive Power BI Executive Sales & Profit Dashboard	Superstore sales	Power BI, DAX, Power Query	.pbix file and PDF export
3	Customer Cohort & Churn Analytics	Telco customer churn (7,043 customers)	Power BI, Python, Plotly	Power BI report, churn and retention charts
4	Corporate Financial & Margin Performance Dashboard	Microsoft Financial Sample (700 rows)	Power BI, DAX	.pbix file with variance and scenario analysis

# Repository structure

Datheon_Data_Analytics_-_Power_BI_Internship/
├── README.md
├── Task1_EDA/
│   ├── superstore_eda.ipynb
│   ├── Clean_Data.xlsx
│   └── superstore_sales.csv
├── Task2_PowerBI/
│   ├── superstore_EDA.pbix
│   └── superstore_EDA-pdf.pdf
├── Task3_Telco-Churn/
│   ├── data/telco_customer_churn.csv
│   ├── powerbi/telco_churn.pbix
│   └── visualizations/
└── Task4_Financial/
    ├── financial_sample.xlsx
    └── Financial_KPI_Dashboard.pbix
    
#  Task 1: Exploratory Data Analysis on Superstore Retail Sales

Objective: clean the raw sales data and analyse customer purchase volume, monthly seasonality, category revenue and discount sensitivity.

Data cleaning

The raw CSV (10,800 rows) had 806 extra rows from two other tables (People and Returns) appended below the orders. These were removed because they had no Category.
11 missing postal codes were all in Burlington, Vermont, so they were filled with 05401.
1 duplicate order line was removed (identical except for Row ID).
Order dates were parsed with an explicit month/day/year format, and Year, Month Num and Year-Month fields were created.
Result: 9,993 clean rows, total sales of $2,296,919, total profit of $286,409, overall margin of 12.5%.

Key findings

Furniture earns only a 2.5% margin, against about 17% for Office Supplies and Technology. Tables and Bookcases make a loss.
Discounts of 30% or more are loss-making. Those orders are about 16% of sales but lose roughly $135,000.
Sales are seasonal. September to December produce about 52% of yearly sales.
The Central region has the lowest margin (7.9%), against 14.9% in West.
Customers are concentrated. The top 20% of customers generate about 48% of sales.

Files: superstore_eda.ipynb (cleaning code, charts and annotated findings) and Clean_Data.xlsx (Power Query cleaning, PivotTables and charts).

To run the notebook

- bash
- pip install pandas matplotlib seaborn notebook
- jupyter notebook

Keep superstore_sales.csv in the same folder as the notebook, open superstore_eda.ipynb and choose Run All.

# Task 2: Interactive Power BI Executive Sales & Profit Dashboard

Objective: turn the Superstore data into an interactive executive dashboard.

Data model: a star schema with one fact table (Fact_Orders) and three dimensions: Dim_Customer (793 customers), Dim_Product (1,862 products) and Dim_Date (1,461 days). 32 Product IDs had more than one product name, so the product dimension keeps one row per ID.

DAX measures: Total Sales, Total Profit, Profit Margin %, Total Orders, Sales PY and YoY Sales Growth %.

Report pages

Executive Overview: KPI cards, a monthly sales trend, a category and sub-category treemap, a regional performance treemap, and date, region and year slicers.
Product Profitability: a matrix with conditional formatting, profit by sub-category, and profit by discount level.

Files: superstore_EDA.pbix and the PDF export superstore_EDA-pdf.pdf.

# Task 3: Customer Cohort & Churn Analytics

Objective: measure churn, group customers into tenure cohorts and contract types, and find the highest-risk segments.

Key findings

The overall churn rate is 26.5% (1,869 of 7,043 customers).
Contract type is the strongest driver: month-to-month customers churn at 42.7%, against 11.3% for one-year and 2.8% for two-year contracts.
Customers paying by electronic check churn at 45.3%, against 15% to 19% for other payment methods.
Churn falls steadily with tenure, from 47.4% in the first 12 months to 6.6% after 60 months.
The highest-risk group is new month-to-month customers, with a churn rate of 51.4% in their first year.

- Retention by tenure and contract type
- Retention heatmap
- Churn by contract type
- Churn by contract
- Churn across tenure groups
- Churn by tenure

Files: the Power BI report in powerbi/, the dataset in data/ and the charts in visualizations/.

Recommendation: offer incentives to move new month-to-month customers onto longer contracts, and encourage automatic payment methods.

#Task 4: Corporate Financial & Margin Performance Dashboard

Objective: model the income statement (Gross Sales, then Discounts, Net Sales, COGS and Gross Profit) and compare actual results with a budget across segments, countries and products.

Data: the Microsoft Financial Sample (700 rows, September 2013 to December 2014). Net Sales are $118.7M, Gross Profit is $16.9M, giving a 14.2% gross margin. The COGS ratio is 85.8% and the discount rate is 7.2%.

DAX measures: Total Gross Sales, Total Discounts, Total Net Sales, Total COGS, Gross Profit, Gross Profit %, COGS Ratio, Discount Rate, Segment Margin, budget and variance measures, and scenario measures.

Report pages

Financial Overview: KPI cards, a waterfall chart from Gross Sales to Gross Profit, quarterly trends, and margin by segment, product and country.
Variance Analysis: actual versus budget net sales by segment, country and product, and a COGS variance view by product.
Scenario Modelling: sliders for discount and COGS changes that show the effect on gross profit.

Key findings

The Enterprise segment is loss-making: its COGS is about 103% of net sales, giving a margin of about -3%. Channel Partners earn the highest margin, about 73%.
Margins fall as discounts deepen, from about 22% with no discount to about 9% in the High discount band.
In the variance analysis (Q4 2014 against Q4 2013 plus a 10% growth target), net sales are 23.4% above budget. Carretera and Paseo drive the gain, while Velo and Amarilla fall below budget.

Assumption: the dataset has no budget column, so the budget is defined as the same period last year plus a growth target (adjustable with a slider). This is only possible for September to December 2014, so the variance analysis is limited to Q4 2014. The scenario sliders assume that sales volume stays the same.

Files: financial_sample.xlsx and Financial_KPI_Dashboard.pbix.

Tools and skills
Python: Pandas, Matplotlib, Seaborn, Jupyter Notebook
Excel: Power Query, PivotTables, charts
Power BI: data modelling (star schema), DAX, what-if parameters, interactive dashboards
Practices: data cleaning and validation, checking totals at every stage, documenting assumptions

How to view the files
.ipynb notebooks display with their charts directly on GitHub.
.pbix files need Power BI Desktop (free, Windows).
.xlsx files open in Excel.

# Author
Mohamed Marzook Fathima Rifa, BSc (Hons) Data Science
