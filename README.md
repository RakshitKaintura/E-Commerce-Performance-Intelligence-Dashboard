# E-Commerce Performance Intelligence Dashboard

Professional Power BI dashboard project built on the AdventureWorks dataset to analyze e-commerce sales performance, profitability, returns, customer behavior, and regional trends.

This project packages a reusable Power BI template, source datasets, and a presentation-ready report design for business stakeholders who need a high-level executive view as well as detailed drill-down analysis.

## Project Overview

The dashboard is designed to answer core commercial questions such as:

- How are revenue, profit, orders, and return rate trending over time?
- Which products and categories are driving growth or underperforming?
- Which regions and territories contribute the most sales?
- Which customer segments generate the highest value?
- What factors influence performance changes across products and customers?

The report combines summary KPIs with interactive analytical pages so users can move from executive monitoring to root-cause analysis in a single Power BI experience.

## Dashboard Pages

The Power BI report includes the following report views:

- `Executive Dashboard` for high-level KPI tracking and trend monitoring
- `Map` for territory, country, and continent-level geographic analysis
- `Product Details` for product/category performance drill-down
- `Customer Details` for customer-level behavior and value analysis
- `Key Influencers` for identifying drivers behind performance changes
- `Decomposition Tree` for guided root-cause exploration
- `Category Tooltip` for contextual category-level insights

## Report Preview

<p align="center">
  <img src="images/Executive_Dashboard.png" alt="Executive Dashboard (KPIs, trends, and category performance)" width="920" />
</p>

### Page Gallery

<table>
  <tr>
    <td>
      <img src="images/Map.png" alt="Map page (geo performance by region)" width="440" />
      <p><b>Map</b> — geographic performance by region.</p>
    </td>
    <td>
      <img src="images/Product_Page.png" alt="Product Details page (targets and profitability trends)" width="440" />
      <p><b>Product Details</b> — product-level KPIs, targets, and profit trends.</p>
    </td>
  </tr>
  <tr>
    <td>
      <img src="images/Customer_Detail.png" alt="Customer Details page (customer value and segmentation)" width="440" />
      <p><b>Customer Details</b> — customer value, segments, and top customers.</p>
    </td>
    <td>
      <img src="images/Decomposition_and%20_Key_Influencer.png" alt="Decomposition Tree & Key Influencers page (root-cause analysis)" width="440" />
      <p><b>Decomposition Tree &amp; Key Influencers</b> — guided root-cause analysis and drivers.</p>
    </td>
  </tr>
</table>

## Key Business Metrics

The model includes DAX measures focused on commercial performance, including:

- Total Revenue
- Total Profit
- Total Cost
- Total Orders
- Total Customers
- Sold Quantity
- Return Quantity
- Return Rate
- Average Retail Price
- Average Revenue Per Customer
- YTD Revenue
- Previous Month Revenue / Orders / Profit
- Revenue Target, Order Target, and Profit Target
- Rolling revenue and profit trend measures
- Adjusted Price, Adjusted Revenue, and Adjusted Profit for what-if style analysis

## Data Model

The report follows a star-schema style structure using fact and lookup tables.

### Fact Tables

- `Sales Data`
- `Returns Data`

### Dimension / Lookup Tables

- `Calendar Lookup`
- `Customer Lookup`
- `Product Lookup`
- `Product Categories Lookup`
- `Product Subcategories Lookup`
- `Territory Lookup`

### Supporting Tables

- `Measure Table`
- `Price Adjustment%`
- `Product Metric Selection`
- `Customer Metric Selection`
- `Product Category Sales (Unpivot Demo)`

## Dataset Summary

The repository includes CSV files used by the report template:

- Sales data for `2020`, `2021`, and `2022`
- Returns data
- Customer lookup data
- Product, category, and subcategory lookup data
- Calendar lookup data
- Territory lookup data

Approximate row counts:

- `Sales Data 2020`: 2,630 rows
- `Sales Data 2021`: 23,935 rows
- `Sales Data 2022`: 29,481 rows
- `Returns Data`: 1,809 rows

Combined, the model contains more than `56K` sales records across three years.

## Repository Structure

```text
E-Commerce Performance Intelligence Dashboard/
|-- AdventureWorks Report.pbit
|-- AdventureWorks Report.pdf
|-- DATASET/
|   |-- AdventureWorks Calendar Lookup.csv
|   |-- AdventureWorks Customer Lookup.csv
|   |-- AdventureWorks Product Categories Lookup.csv
|   |-- AdventureWorks Product Lookup.csv
|   |-- AdventureWorks Product Subcategories Lookup.csv
|   |-- AdventureWorks Returns Data.csv
|   |-- AdventureWorks Sales Data 2020.csv
|   |-- AdventureWorks Sales Data 2021.csv
|   |-- AdventureWorks Sales Data 2022.csv
|   |-- AdventureWorks Territory Lookup.csv
|   `-- Product Category Sales (Unpivot Demo).csv
`-- README.md
```

## Tools & Technologies

- `Power BI Desktop`
- `Power Query` for data preparation and transformation
- `DAX` for KPI, target, and rolling-period calculations
- `CSV` flat files as the data source layer

## How to Use

1. Open `AdventureWorks Report.pbit` in Power BI Desktop.
2. When prompted for data source paths, point Power BI to the files inside the `DATASET` folder.
3. Load the model and refresh the report.
4. Use the report pages to explore executive KPIs, regional performance, product trends, and customer insights.

If you only want to review the finished output, open `AdventureWorks Report.pdf`.

## Business Value

This dashboard demonstrates how BI can support:

- executive KPI reporting
- regional and product performance monitoring
- return-rate analysis
- customer profitability analysis
- interactive root-cause investigation
- presentation-ready storytelling for stakeholders

## Portfolio Highlights

This project showcases practical BI skills in:

- data modeling
- report design
- DAX measure creation
- business KPI framing
- interactive dashboard development
- analytical storytelling in Power BI

## Author

Created as a business intelligence and data analytics portfolio project using the AdventureWorks sample business domain.
