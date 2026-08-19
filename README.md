# Super_Store_Sales_Forecast_PowerBi
An interactive Power BI Sales Analysis & 15-Day Sales Forecast Dashboard built using the Superstore dataset. The project combines KPI reporting, time-series analysis, geographic analysis, category/sub-category performance, customer segmentation, shipping analysis, payment-mode analysis, and short-term sales forecasting.

📊 Dashboard Preview

1. Super Store Sales Dashboard

This page provides a high-level view of business performance with:

Total Sales

Total Quantity

Total Profit

Profit-related KPI

Region slicer

Monthly sales trend

Monthly profit trend

Sales by state

Sales by category

Sales by sub-category

Sales by ship mode

Sales by customer segment

Sales by payment mode



2. 15-Day Sales Forecast Dashboard

The forecasting page focuses on daily sales movement and state-wise sales contribution.

Key elements include:

Daily sales trend

Recent-period sales trend

State-wise sales ranking

Short-term 15-day forecast visualization

Interactive Power BI filtering and drill capabilities



🎯 Project Objective

The main objective of this project is to transform raw Superstore sales data into an interactive business intelligence dashboard that helps users:

Monitor overall sales and profit performance.

Identify high-performing products and categories.

Compare regional and state-wise sales.

Analyze customer segments and payment methods.

Understand shipping-mode performance.

Track monthly and daily sales trends.

Use historical sales patterns to support short-term forecasting.

Present business insights through an easy-to-use Power BI interface.

🛠️ Tools & Technologies

Tool

Purpose

Power BI Desktop

Dashboard development and visualization

Power Query

Data cleaning and transformation

DAX

Measures, KPIs and calculations

Superstore Dataset

Sales transaction data

Bing Maps / Map Visual

Geographic sales analysis

📁 Suggested Project Structure

Super-Store-Sales-Forecast/
│
├── Super_Store_Sales_Forecast_PowerBI.pbix
├── README.md
│
└── assets/
    ├── sales-dashboard.png
    └── forecast-dashboard.png

The .pbix file should be added separately to the repository because it is the actual Power BI project file.

📌 Key KPIs

The main dashboard contains KPI cards for:

Total Sales

Total Sales =
SUM('SuperStore_Sales_Data'[Sales])

Total Quantity

Total Quantity =
SUM('SuperStore_Sales_Data'[Quantity])

Total Profit

Total Profit =
SUM('SuperStore_Sales_Data'[Profit])

Profit Margin

Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)

Average Order Value

Average Order Value =
DIVIDE(
    [Total Sales],
    DISTINCTCOUNT('SuperStore_Sales_Data'[Order ID]),
    0
)

📈 Time-Series Analysis

The dashboard analyzes sales and profit by month and year.

Example measure:

Monthly Sales =
CALCULATE(
    [Total Sales],
    VALUES('SuperStore_Sales_Data'[Order Date])
)

For a proper date-based model, a dedicated Date table is recommended:

Date Table =
CALENDAR(
    MIN('SuperStore_Sales_Data'[Order Date]),
    MAX('SuperStore_Sales_Data'[Order Date])
)

Useful date columns:

Year =
YEAR('Date Table'[Date])

Month =
FORMAT('Date Table'[Date], "MMMM")

Month Number =
MONTH('Date Table'[Date])

🗺️ Geographic Analysis

The dashboard uses a map visual to analyze sales distribution across the United States.

Business questions answered:

Which states generate the most sales?

Which regions contribute the most revenue?

Where are high-value markets located?

Which states may require additional sales attention?

The state ranking visual highlights California, New York, Texas, Washington, Pennsylvania and other major contributors.

🛍️ Product & Category Analysis

The dashboard analyzes performance at multiple product levels.

Category

Office Supplies

Technology

Furniture

Sub-Category

Examples shown in the dashboard include:

Phones

Chairs

Binders

Storage

Accessories

Tables

Paper

Machines

This helps identify products that contribute strongly to total revenue.

👥 Customer Segment Analysis

Customer sales are analyzed across segments such as:

Consumer

Corporate

Home Office

A donut chart provides a quick comparison of the contribution of each segment.

💳 Payment Mode Analysis

The dashboard compares sales across different payment methods, including:

Cards

Online

COD

This can help understand customer payment preferences and their contribution to sales.

🚚 Shipping Mode Analysis

The dashboard includes sales by shipping mode, such as:

Standard Class

Second Class

First Class

Same Day

This can be used to compare revenue contribution across delivery methods.

🔮 15-Day Forecast

The second dashboard page is designed for short-term forecasting.

The forecast page contains:

Historical daily sales

Recent sales trend

State-wise sales

Forecast-oriented visual analysis

Power BI's built-in forecasting functionality can be applied to a line chart using Order Date as the continuous time axis and Sales as the value.

Forecast setup

Typical configuration:

Visual: Line Chart
X-Axis: Order Date
Y-Axis: Sales
Analytics → Forecast
Forecast length: 15 days
Confidence interval: Enabled

The exact forecast values depend on the underlying PBIX model, data refresh, filters, and Power BI's forecasting configuration.

📊 Important Visuals

Visual

Business Purpose

KPI Cards

Monitor core business metrics

Line Chart

Analyze sales/profit trends

Bar Chart

Compare categories and states

Map

Analyze geographic performance

Donut Chart

Compare segments/payment modes

Slicer

Filter the dashboard by region

Forecast Chart

Support short-term sales planning

🔍 Business Insights

From the dashboard design, the analysis can be used to identify:

Overall sales and profit performance.

Strong contribution from major states.

Category-level differences in revenue.

High-performing sub-categories.

Customer segment contribution.

Payment-method preferences.

Shipping-mode contribution.

Changes in sales and profit over time.

Recent daily sales volatility.

Short-term sales direction using forecasting.

For an interview or portfolio presentation, these insights should be supported with the exact values from the refreshed PBIX file rather than relying only on the screenshot.

🧹 Data Preparation

A typical Power Query workflow for this project includes:

Import Superstore dataset.

Check column data types.

Remove unnecessary columns if required.

Handle missing values.

Validate Order Date and Ship Date.

Ensure Sales, Quantity and Profit are numeric.

Standardize categorical fields.

Create/validate a Date table.

Establish relationships.

Load the cleaned model into Power BI.

🧠 Recommended Data Model

A simple analytical model can use:

                Date Table
                    │
                    │
                    ▼
             Sales Fact Table
              /     │      \
             /      │       \
        Customer  Product   Geography

For a more advanced portfolio project, a star schema is recommended:

             DimDate
                │
                │
DimCustomer ─ FactSales ─ DimProduct
                │
                │
          DimGeography

💻 Example DAX Measures

Sales by Order

Sales per Order =
DIVIDE(
    [Total Sales],
    DISTINCTCOUNT('SuperStore_Sales_Data'[Order ID]),
    0
)

Profit per Order

Profit per Order =
DIVIDE(
    [Total Profit],
    DISTINCTCOUNT('SuperStore_Sales_Data'[Order ID]),
    0
)

Sales Growth %

Sales Growth % =
VAR CurrentSales = [Total Sales]
VAR PreviousSales =
    CALCULATE(
        [Total Sales],
        DATEADD('Date Table'[Date], -1, YEAR)
    )
RETURN
DIVIDE(
    CurrentSales - PreviousSales,
    PreviousSales,
    0
)

Year-to-Date Sales

YTD Sales =
TOTALYTD(
    [Total Sales],
    'Date Table'[Date]
)

Year-to-Date Profit

YTD Profit =
TOTALYTD(
    [Total Profit],
    'Date Table'[Date]
)

🎨 Dashboard Design

The dashboard uses a dark blue/blue visual theme with contrasting KPI cards and chart panels.

Design principles used:

Clear dashboard title

KPI cards at the top

Slicer for region-level filtering

Consistent visual layout

Combination of charts for trend and comparison analysis

Geographic map for location-based analysis

Separate forecasting page for focused analysis

🚀 How to Use

Install Power BI Desktop.

Clone or download this repository.

Open the .pbix file.

Refresh the data if the source is available.

Use the Region slicer to filter the dashboard.

Interact with charts to cross-filter other visuals.

Navigate to the forecast page for daily trend and forecasting analysis.

📦 GitHub Setup

After creating your repository, add:

git init
git add .
git commit -m "Initial Power BI sales forecast dashboard"
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main

Useful Git commands

git status

git add .

git commit -m "Update Power BI dashboard"

git push

GitHub's Code tab shows the project files and Blame view can be used to see which commit last changed individual lines of README.md or other text-based project files.

📄 Project Deliverable

The main portfolio deliverable is:

Super_Store_Sales_Forecast_PowerBI.pbix

Recommended supporting files:

README.md
assets/sales-dashboard.png
assets/forecast-dashboard.png

👨‍💻 Author

Dheeraj Singh Negi

B.Tech — Computer Science Engineering

Skills Demonstrated

Power BI

DAX

Power Query

Data Cleaning

Data Visualization

KPI Reporting

Time-Series Analysis

Sales Analysis

Business Intelligence

Forecasting

⭐ Portfolio Description

Super Store Sales Forecast Dashboard — An interactive Power BI business intelligence project developed to analyze sales, profit, product performance, customer segments, shipping modes, payment methods, regional performance, and short-term sales trends. The project demonstrates practical skills in Power BI, DAX, data visualization, business analysis, and forecasting.
