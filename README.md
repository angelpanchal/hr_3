
# Retail Sales Analysis Dashboard

## 1. Project Overview

The **Retail Sales Analysis Dashboard** is a data analytics and business intelligence project developed using Microsoft Power BI.

The project focuses on analysing retail sales data to understand business performance, customer purchasing behaviour, product performance, revenue generation and profitability.

The analysis uses customer information, order details, product categories, geographical data and payment methods to identify meaningful business insights through interactive visualizations.

## 2. Project Objectives

The main objectives of this project are:

- Analyse overall retail sales and business performance.
- Calculate total revenue, cost and profit.
- Identify top-performing products and categories.
- Analyse sales performance across different regions and states.
- Understand customer segments and purchasing patterns.
- Evaluate different payment methods.
- Analyse monthly and yearly sales trends.
- Compare order statuses and delivery performance.
- Evaluate the impact of discounts on revenue and profit.
- Analyse salesperson performance.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Microsoft Excel | Dataset storage and data inspection |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and business calculations |
| Excel (.xlsx) | Source data format |

## 4. Project Structure

The project contains the following files:

```text
Retail-Sales-Analysis/
│
├── hr_3.xlsx
├── new.pbix
└── README.md
```

## 5. Dataset Description

**Dataset Name:** hr_3.xlsx

The dataset contains retail transaction information, including customer details, product information, sales, revenue, costs and profit.

### Dataset Information

| Description | Details |
|---|---|
| Total Records | 1,012 |
| Total Columns | 21 |
| Unique Order IDs | 1,000 |
| Unique Customers | 245 |
| Unique Products | 16 |
| Unique Categories | 6 |
| Unique Regions | 5 |
| Data Format | Excel (.xlsx) |

### Column Description

| Column Name | Description |
|---|---|
| OrderID | Unique order identification number |
| OrderDate | Date when the order was placed |
| ShipDate | Date when the order was shipped |
| CustomerID | Customer identification number |
| CustomerSegment | Customer classification |
| Region | Geographical sales region |
| City | Customer or order city |
| Product | Name of the purchased product |
| Category | Product category |
| Quantity | Number of units ordered |
| UnitPrice | Selling price per unit |
| Discount | Discount applied to the order |
| Revenue | Revenue generated from the order |
| Cost | Cost associated with the order |
| Profit | Profit generated from the order |
| PaymentMethod | Payment method used |
| Salesperson | Name of the salesperson |
| OrderStatus | Current order status |
| sales | Additional sales-related numerical field |
| State | State associated with the order |
| Column | Additional numerical column |

## 6. Dataset Categories

### Customer Segments
- Consumer
- Corporate
- Home Office

### Sales Regions
- North
- South
- East
- West
- Central

### Product Categories
- Electronics
- Accessories
- Furniture
- Office Supplies
- Sports
- Bags

### Payment Methods
- Cash on Delivery
- Credit Card
- Debit Card
- UPI
- Net Banking

### Order Status
- Delivered
- Shipped
- Processing
- Cancelled

### Product Information

The dataset includes 16 different products, such as:

- Laptop
- Smartphone
- Tablet
- Headphones
- Keyboard
- Printer
- Office Chair
- Bookshelf
- Running Shoes
- Backpack
- Notebook
- Smartwatch

## 7. Data Cleaning and Preparation

The following data preparation activities are included in the project workflow:

- Checked dataset structure and column names.
- Identified missing values.
- Checked duplicate records.
- Reviewed numerical and categorical data types.
- Verified date columns.
- Checked unique customer and order IDs.
- Reviewed product categories and geographical information.
- Prepared data for Power BI visualization.

### Data Quality Summary

| Data Quality Check | Result |
|---|---:|
| Total Records | 1,012 |
| Total Columns | 21 |
| Missing Values | 32 |
| Duplicate Rows | 12 |
| Unique Order IDs | 1,000 |
| Unique Customers | 245 |
| Unique Products | 16 |

**Data Quality Observations:**

- Missing values are present in City, PaymentMethod, Salesperson and State columns.
- Each of these four columns contains 8 missing values.
- The dataset contains 12 fully duplicated rows.
- The additional `Column` field contains zero in all records and should be reviewed before analysis.

Missing values and duplicate records should be handled appropriately before calculating final business metrics.

## 8. Key Business Calculations

The following calculations can be used to analyse retail sales performance.

### Total Revenue

```DAX
Total Revenue = SUM('hr_3'[Revenue])
```

### Total Profit

```DAX
Total Profit = SUM('hr_3'[Profit])
```

### Total Cost

```DAX
Total Cost = SUM('hr_3'[Cost])
```

### Total Orders

```DAX
Total Orders = DISTINCTCOUNT('hr_3'[OrderID])
```

### Total Quantity Sold

```DAX
Total Quantity = SUM('hr_3'[Quantity])
```

### Average Order Value

```DAX
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

### Profit Margin

```DAX
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
) * 100
```

### Total Customers

```DAX
Total Customers =
DISTINCTCOUNT('hr_3'[CustomerID])
```

*Note: Replace `hr_3` in the DAX formulas with the actual table name used in Power BI if it is different.*

## 9. Dashboard Analysis

The dataset supports the following areas of business analysis:

### 1. Sales Performance Analysis
- Total revenue
- Total profit
- Total cost
- Total orders
- Total quantity sold
- Average order value

### 2. Product Analysis
- Revenue by product
- Profit by product
- Sales by product category
- Top-performing products
- Category-wise performance

### 3. Customer Analysis
- Customer distribution by segment
- Consumer, Corporate and Home Office analysis
- Customer purchasing patterns
- Customer contribution to revenue

### 4. Regional Sales Analysis
- Revenue by region
- Profit by state
- City-wise sales performance
- Geographical sales distribution

### 5. Payment Method Analysis
- Orders by payment method
- Revenue by payment method
- Customer payment preferences

### 6. Order Analysis
- Delivered orders
- Shipped orders
- Processing orders
- Cancelled orders
- Order date and shipping date analysis

### 7. Salesperson Analysis
- Sales by salesperson
- Profit contribution
- Salesperson performance comparison

### 8. Discount and Profit Analysis
- Discount analysis
- Revenue comparison
- Cost and profit comparison
- Profit margin analysis

## 10. How to Run the Project

Follow these steps to open the Power BI project:

1. Download the project files.
2. Install Microsoft Power BI Desktop.
3. Open the `new.pbix` file.
4. If required, update the Excel source file path in Power Query.
5. Check the data types and column names.
6. Apply the required data cleaning steps.
7. Click on the **Refresh** option.
8. Explore the interactive dashboard and available filters.

## 11. Business Benefits

This project helps businesses to:

- Monitor overall sales performance.
- Identify profitable products and categories.
- Understand customer purchasing behaviour.
- Compare regional sales performance.
- Evaluate salesperson contributions.
- Monitor order processing and delivery status.
- Understand the relationship between discounts and profitability.
- Make better business decisions using data-driven insights.

## 12. Conclusion

The Retail Sales Analysis Dashboard demonstrates the practical use of data analytics and business intelligence in the retail industry.

By analysing customer information, product categories, sales transactions, revenue, costs and profit, the project transforms raw data into meaningful business insights.

Microsoft Power BI provides an interactive platform to explore sales performance, identify business opportunities and support informed decision-making.

---

## Project Information

| Details | Information |
|---|---|
| Project Name | Retail Sales Analysis Dashboard |
| Domain | Retail and Sales Analytics |
| Primary Tool | Microsoft Power BI |
| Dataset | hr_3.xlsx |
| Report File | new.pbix |
| Data Format | Excel (.xlsx) |
| Total Records | 1,012 |
| Total Columns | 21 |
| Dashboard Type | Interactive Business Intelligence Dashboard |

**Developed using Microsoft Power BI.**
