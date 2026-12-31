# Superstore Sales & Shipping Analysis Dashboard (Microsoft Excel)

<img width="1354" height="762" alt="Dashboard" src="https://github.com/user-attachments/assets/22b576ad-0456-4c67-91f9-4846f2fc69c2" />


## Project Overview
This project analyzes four years of retail sales data (**2015–2018**) from a US Superstore (`train.csv`). The goal is to evaluate revenue performance across regions, customer segments, and product categories, while tracking shipping efficiency to support better business decisions.

## Dataset Summary
* **File:** `train.csv`
* **Total Records:** 9,800 line items across **4,922 unique orders**
* **Unique Customers:** 793
* **Time Period:** January 3, 2015 – December 30, 2018
* **Columns (18):** Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Postal Code, Region, Product ID, Category, Sub-Category, Product Name, Sales

## Key Business KPIs
* **Total Sales:** $2,261,536.78
* **Average Order Value (AOV):** $459.48
* **Average Sales per Line Item:** $230.77 (Median: $54.49)
* **Average Shipping Time:** 3.96 days

## Tools & Excel Skills Used
* **Data Cleaning:** Standardized date formats (`Order Date` & `Ship Date`), checked for duplicates (0 found), and identified/imputed **11 missing `Postal Code` values** (all belonging to *Burlington, Vermont*).
* **Feature Engineering:** Created a `Shipping Days` column (`Ship Date - Order Date`) and extracted `Order Year` / `Order Month` for trend analysis.
* **Formulas:** `SUMIFS`, `AVERAGEIFS`, `COUNTIFS`, `IF/IFS`, `TEXT`
* **Analysis & Visualization:** Pivot Tables, Pivot Charts, Slicers (Region, Segment, Category, Year), and Conditional Formatting.

## Key Insights
1. **Top-Performing Category:** **Technology** leads revenue at **$827,455.87** (~36.6% of total sales), followed by **Furniture** ($728,658.58) and **Office Supplies** ($705,422.33).
2. **Regional Performance:** The **West** region generated the highest sales (**$710,219.68**), closely followed by the **East** ($669,518.73). The **South** region had the lowest revenue (**$389,151.46**).
3. **Customer Segments:** **Consumer** accounts for just over half of total revenue (**$1,148,060.53**), ahead of **Corporate** ($688,494.07) and **Home Office** ($424,982.18).
4. **Top vs. Bottom Sub-Categories:**
   * *Top 3:* **Phones** ($327,782.45), **Chairs** ($322,822.73), and **Storage** ($219,343.39).
   * *Bottom 3:* **Fasteners** ($3,001.96), **Labels** ($12,347.73), and **Envelopes** ($16,128.05).
5. **Shipping Breakdown:** **Standard Class** is the most frequently used mode (5,859 line items), while **Same Day** accounts for only 538.

## Business Recommendations
* **Double down on the West & East while investigating the South:** Replicate top-performing promotions from the West region in the South to close the ~$321K revenue gap.
* **Bundle low-selling items:** Pair low-revenue Office Supplies (*Fasteners, Labels, Envelopes*) as add-ons with high-volume items (*Phones, Chairs, Storage*) to lift average order value.
* **Grow Corporate & Home Office accounts:** Since Consumer already drives over 50% of revenue, targeted B2B discounts can diversify income and reduce reliance on a single segment.

## How to Explore This Project
1. Download the Excel workbook from this repository.
2. Open the **`Dashboard`** tab first to view the interactive visual report.
3. Use the **Slicers** to filter metrics by Region, Category, Segment, and Year.
4. Check the **`Analysis`** and **`Cleaned Data`** tabs to inspect the Pivot Tables and formulas behind the charts.
