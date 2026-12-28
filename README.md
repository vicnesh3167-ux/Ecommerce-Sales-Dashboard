# Ecommerce-Sales-Dashboard

**1. Project Overview and Objective**
The Ecommerce Sales Analysis project is an end-to-end business intelligence workflow built in Microsoft Power BI. The primary objective of this project is to take raw transactional e-commerce data from an Excel workbook (Ecommerce_Sales_Data_TakeHome.xlsx), clean and transform it into an analysis-ready format, build a relational star-schema data model with calculated DAX measures, and design an interactive three-page dashboard saved as Ecommerce_Sales_Charts. Across four sequential modules, the report enables stakeholders to track key performance indicators (KPIs), evaluate customer and product performance across regions, and analyze discounting, profitability, and delivery efficiency.


**2. Module 1: Data Loading and Schema Understanding**
In the first module, you establish the foundational data inside Power BI Desktop by importing the Excel workbook Ecommerce_Sales_Data_TakeHome.xlsx. After loading the file, you select all four worksheets—Customers, Dates, Products, and Sales—so that each serves a distinct role in the analytical model.

Sales (Fact Table): This table records every order transaction at the line-item level. It contains Row ID (Whole Number), Order ID (String), Order Date, Ship Date, Delivery Date, Ship Mode (String), Customer ID (String), Product ID (String), Quantity (Whole Number), and Discount (Decimal).

Customers (Dimension Table): This table stores customer demographic and geographic attributes. It includes Customer ID (String), Customer Name (String), Segment (String), Country (String), City (String), State (String), Postal Code (Whole Number), and Region (String).

Products (Dimension Table): This table holds product catalog details and pricing. It consists of Product ID (String), Category (String), Sub-Category (String), Product Name (String), and List price (Whole Number).

Dates (Dimension Table): This calendar table supports time-intelligence and trend analysis. It contains Date (DateTime), Day Name (String), Day (Whole Number), Week (Whole Number), Month (Whole Number), Quarter (Whole Number), and Year (Whole Number).

Once all four sheets are loaded, the Power BI file is saved as Ecommerce_Sales_Charts and submitted for Module 1.


**3. Module 2: Data Transformation in Power Query**
In the second module, you open Ecommerce_Sales_Charts and navigate to Home → Transform Data to launch the Power Query Editor. All transformations in this stage are applied to the Sales table to enrich transaction records and prepare them for modeling and financial calculations.

Create the Discount Category Conditional Column: Select the Sales table, go to Add Column → Conditional Column, and name the new column Discount Category. You categorize each transaction's discount rate using the following logic: if Discount = 0%, label it "No Discount"; else if Discount <= 10%, label it "Low"; else if Discount <= 25%, label it "Medium"; otherwise, label it "High".

Merge Sales with Products: Perform a Left Join merge between Sales and Products using Product ID as the matching key. When expanding the merged Products column, unselect Product ID to avoid duplicating the key column.

Merge the Result with Customers: Perform a second Left Join merge between the updated Sales table and Customers using Customer ID as the matching key. When expanding the merged Customers column, unselect Customer ID to keep the table clean.

Create the Product Amount Custom Column: Go to Add Column → Custom Column and create Product Amount, calculated by multiplying Quantity by the product's List price ([Quantity] * [List price]). This represents the gross revenue before any discount is applied.

Create the Sales Amount Custom Column: Create a second custom column named Sales Amount, calculated by subtracting the discount amount from Product Amount ([Product Amount] - ([Product Amount] * [Discount])). This represents the net sales revenue per line item.

After verifying the transformations, click Home → Close & Apply to load the updated data back into the Power BI model, then save and submit the file.

**4. Module 3: Data Modeling, Relationships, and Core DAX Measures**
In the third module, you structure the tables into a proper star schema so that filters propagate accurately across visuals, and you build core business metrics using Data Analysis Expressions (DAX).

Table Relationships
Using Sales as the central fact table, you establish Many-to-One (* : 1) relationships with each of the three dimension tables:

Sales ↔ Products on Product ID

Sales ↔ Customers on Customer ID

Sales ↔ Dates connecting Order Date in Sales to Date in Dates

Unique Transaction Entity
Inside Power Query (Transform Data), select the Sales table and add a custom column named Order_Line_ID using the formula [Order ID] & "-" & [Product ID]. This creates a unique composite identifier for each product line within an order.

Core DAX Measures (Home Table: Sales)
Returning to Report View, select Modeling → New Measure and create the following foundational measures stored in the Sales table:

Total Sales: Calculates the total net revenue as the sum of Sales Amount (SUM(Sales[Sales Amount])).

Total Quantity Sold: Calculates the total number of units sold (SUM(Sales[Quantity])).

Total Orders: Counts the unique number of orders placed (DISTINCTCOUNT(Sales[Order ID])).

AOV (Average Order Value): Divides Total Sales by Total Orders using the safe DIVIDE function (DIVIDE([Total Sales], [Total Orders])).

AIPO (Average Items per Order): Divides Total Quantity Sold by Total Orders using DIVIDE (DIVIDE([Total Quantity Sold], [Total Orders])).

Total Customers: Counts the unique customers from the Customers table (DISTINCTCOUNT(Customers[Customer ID])).

ARPC (Average Revenue per Customer): Divides Total Sales by Total Customers using DIVIDE (DIVIDE([Total Sales], [Total Customers])).

**5. Module 4: Advanced Measures and Dashboard Visualization**
In the fourth module, you create unfiltered ("All") benchmark measures, profitability and logistics metrics, and assemble a three-page interactive dashboard. Every visual across all three pages is given a border and aligned cleanly for readability.

Unfiltered & Discount Measures (Home Table: Sales)
To allow side-by-side comparison between filtered selections and overall business totals, you create:

Total Sales All, Total Quantity Sold All, Total Orders All, AOV All, AIPO All, Total Customers All, and ARPC All, which wrap or derive from the base metrics while removing product/report filter context as required.

Total Sales All, Total Quantity Sold All, Total Orders All, AOV All, AIPO All, Total Customers All, and ARPC All, which wrap or derive from the base metrics while removing product/report filter context as required.

Total Discount Given: Calculated with:
CALCULATE(SUMX(Sales, Sales[Discount] * Sales[Product Amount]), ALL(Products))

**Page 1: KPIs**
Rename Page 1 to KPIs and place a header text box at the top reading "ECommerce Performance - Key Performance Indicators".

KPI Cards: Display 14 card visuals—seven for the overall ("All") metrics (Total Sales All, Total Quantity Sold All, Total Orders All, AOV All, AIPO All, Total Customers All, ARPC All) and seven for the filtered metrics (Total Sales, Total Quantity Sold, Total Orders, AOV, AIPO, Total Customers, ARPC).

Slicer: Add a Vertical List slicer using Product Category and Product Sub-Category so users can dynamically filter the report.

Table Visual: Display Sub-Category, Total Orders, and Total Sales for granular category-level comparison.

Line Chart: Track performance over time with the Date Hierarchy (Year, Quarter, Month) on the X-axis, Total Sales on the primary Y-axis, and Total Quantity Sold on the secondary Y-axis.

**Page 2: Customer & Product**
Create a new page named Customer & Product with the header "ECommerce Performance - Customer & Product Segment".

Stacked Bar Chart — "Total Sales by Regional Customers": Plots Total Sales on the X-axis, Customers Segment on the Y-axis, and Region as the Legend.

Stacked Bar Chart — "Total Sales by Regional Products": Plots Total Sales on the X-axis, Product Category on the Y-axis, and Region as the Legend.

Card (New) — Customer Segment Breakdown: Displays Total Customers, Total Orders, and Total Sales, broken down by Customers Segment as categories.

Card (New) — Product Category Breakdown: Displays Total Customers, Total Orders, and Total Sales, broken down by Products Category as categories.

**Page 3: Order & Profit Analysis**
Create a new page named Order & Profit Analysis with the header "ECommerce Performance - Order & Profit Analysis". First, add one calculated column and four new measures in the Sales table:

Calculated Column — Delivery Time: Computes the difference in days between Delivery Date and Order Date, formatted as a Whole Number.

Measure — Total Profit: [Total Sales] - SUMX(Sales, Sales[Discount] * Sales[Product Amount])

Measure — Profit Margin: [Total Profit] / [Total Sales]

Measure — Average Discount: AVERAGE(Sales[Discount])

Measure — Average Delivery Time: AVERAGE(Sales[Delivery Time])

Then populate the page with the following visuals:

KPI Cards: Display Total Profit and Profit Margin.

Discount Gauge Visual: Shows Average Discount as the Value, with Min of Discount as the Minimum value and Max of Discount as the Maximum value.

Discount vs. Category Matrix: Uses Discount (sorted descending) as Rows, Product[Category] as Columns, and Total Orders as Values.

Donut Chart — "Distribution of orders by shipping method": Uses Ship Mode as the Legend and Total Orders as the Values.

Delivery Time Gauge Visual: Shows Average Delivery Time as the Value, with Min of Delivery Time as the Minimum value and Max of Delivery Time as the Maximum value.


**6. Project File Structure**
The final Module 4 submission is saved as a Power BI Project (.pbip) package containing separated definition folders for version control and maintainability:Ecommerce_Sales_Charts.pbip: The main Power BI project entry point.Ecommerce_Sales_Charts.Report/: Stores the report metadata, theme resources (Fluent2 base theme and Frontier built-in theme), and the three page definitions containing every visual's JSON configuration.Ecommerce_Sales_Charts.SemanticModel/: Stores the Tabular Model Definition Language (.tmdl) files for Sales, Customers, Products, and Dates, along with relationships.tmdl, model.tmdl, and the local data cache.   
