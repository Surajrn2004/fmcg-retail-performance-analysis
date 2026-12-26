# fmcg-retail-performance-analysis
An Excel-based analysis of FMCG retail sales, profitability, customer loyalty and inventory replenishment.
# FMCG Retail Performance & Operations Analysis

An Excel-based data analytics project exploring retail sales performance, profitability, customer loyalty patterns, geographical performance and inventory replenishment across multiple retail locations.

![FMCG Dashboard](assets/fmcg_dashboard.png)

## Project Overview

This project analyzes an Indian FMCG retail dataset containing **100,000 transaction records** from 2024.

The analysis focuses on understanding how revenue and profitability vary across cities, product categories, store formats and sales channels. It also examines customer loyalty transaction patterns and identifies inventory records requiring replenishment.

An interactive Excel dashboard was developed using PivotTables, PivotCharts, calculated fields, KPI summaries and slicers to provide a consolidated view of retail performance and operations.

## Business Problem

Retail businesses need to monitor more than just total sales. Understanding profitability, geographical performance, customer purchasing patterns and inventory conditions is equally important for making informed operational decisions.

The business problem addressed in this project is:

**"How can an FMCG retailer evaluate sales performance, understand profitability across different business segments, examine customer loyalty patterns and identify inventory replenishment risks to support better retail operations?"**

The analysis aims to identify performance differences, understand operational patterns and highlight potential areas for improvement using transaction-level data.

## Project Objectives

- Evaluate overall revenue and margin performance.
- Identify monthly variations in sales and profitability.
- Compare revenue across geographical locations.
- Examine transaction distribution by customer loyalty status.
- Compare revenue and margin percentages across product categories.
- Understand revenue distribution across store formats and sales channels.
- Identify records requiring inventory replenishment based on stock thresholds.
- Present the findings through an interactive Excel dashboard.

## Dataset Overview

| Detail | Description |
|---|---|
| Dataset | Indian FMCG Retail Sales, Customer & Inventory (2024) |
| Total Records | 100,000 transactions |
| Time Period | January–December 2024 |
| Cities | 8 |
| Product Categories | 8 |
| Brands | 8 |
| Store Formats | 3 |
| Sales Channels | 3 |
| Payment Modes | 4 |

### Key Dataset Fields

The dataset includes transaction identifiers, invoice dates, city, store format, product category, brand, sales channel, payment mode, units, cost price, selling price, revenue, cost, margin, margin percentage, stock on hand, reorder level, supplier lead time and customer attributes.

## Tools & Techniques

- Microsoft Excel
- Data cleaning and preparation
- Excel formulas and calculated fields
- PivotTables and PivotCharts
- KPI calculations
- Interactive slicers
- Dashboard design and data visualization

## Data Preparation & Validation

The original transaction data was organized into a separate cleaned-data worksheet for analysis.

The preparation process included:

- Standardizing customer gender categories into readable labels.
- Creating a duplicate invoice identification flag.
- Validating revenue against units multiplied by selling price.
- Validating cost and margin calculations.
- Checking margin percentage calculations.
- Extracting year, month, month number and quarter from invoice dates.
- Creating revenue-per-unit and margin-per-unit fields.
- Grouping customer ages into age categories.
- Calculating the difference between stock on hand and reorder level.
- Creating inventory status and reorder flags.

### Data Quality Observations

- The cleaned worksheet contains 100,000 transaction records.
- All 100,000 records passed the revenue, cost, margin and margin-percentage calculation checks.
- 62 repeated invoice IDs were identified, affecting 124 flagged records.
- 40,081 records had missing customer-age values and were assigned to an Unknown age group.
- Duplicate records were flagged for investigation rather than removed.

These observations are considered when interpreting the results.

## Dashboard Overview

The interactive dashboard provides four KPI cards, six analytical visualizations and three slicers.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | ₹39.34 Million |
| Total Margin | ₹7.87 Million |
| Overall Margin % | 20.02% |
| Reorder Risk % | 1.73% |

The overall margin percentage is calculated as total margin divided by total revenue.

Reorder risk represents the percentage of transaction records meeting the stock reorder condition.

### Dashboard Visualizations

#### 1. Monthly Revenue & Margin Trend

**Chart Type:** Line Chart

Compares monthly revenue and total margin throughout 2024.

**Purpose:**
- Understand monthly fluctuations in sales and profitability.
- Identify higher and lower performing periods.
- Examine the relationship between revenue and margin trends.

#### 2. City Sales Performance

**Chart Type:** Horizontal Bar Chart

Compares total recorded revenue across eight Indian cities.

**Purpose:**
- Identify geographical differences in sales performance.
- Compare revenue contribution across cities.
- Highlight locations for further business investigation.

#### 3. Transaction Distribution by Loyalty Status

**Chart Type:** Pie Chart

Compares transaction records associated with loyalty members and non-members.

**Purpose:**
- Understand the distribution of transactions by loyalty status.
- Examine the contribution of loyalty and non-loyalty transactions.
- Identify opportunities for further customer retention analysis.

#### 4. Category Revenue & Profitability

**Chart Type:** Combined Column and Line Chart

Combines category revenue with margin percentage.

**Purpose:**
- Compare sales contribution across product categories.
- Evaluate profitability alongside revenue.
- Identify categories that may require further pricing or cost analysis.

#### 5. Store Format & Channel Integration

**Chart Type:** Stacked Column Chart

Compares revenue across Express, Super and Hyper store formats, segmented by Online, Offline and Omnichannel sales.

**Purpose:**
- Understand revenue distribution across store formats.
- Compare the contribution of different sales channels.
- Identify differences in retail channel performance.

#### 6. Inventory Replenishment Risk

**Chart Type:** Doughnut Chart

Shows the proportion of records classified as Reorder Needed and Not Needed.

**Purpose:**
- Monitor records where stock on hand is at or below the reorder level.
- Identify potential replenishment requirements.
- Support inventory monitoring and stock management.

### Interactive Features

The dashboard includes three interactive slicers:

- City
- Category
- Store Format

These filters allow users to explore different geographical locations, product categories and store formats dynamically.

## Key Findings & Insights

### 1. Overall Sales and Profitability

- Total recorded revenue was approximately ₹39.34 million.
- Total margin was approximately ₹7.87 million.
- Overall margin percentage was 20.02%.

The results provide a consolidated view of revenue and margin performance across the dataset.

### 2. Monthly Performance

- August recorded the highest monthly revenue at approximately ₹3.38 million.
- February recorded the lowest monthly revenue at approximately ₹3.14 million.
- August also recorded the highest total monthly margin.

Overall revenue remained relatively stable across the year.

### 3. Geographical Performance

- Kolkata recorded the highest revenue at approximately ₹4.999 million.
- Delhi followed at approximately ₹4.985 million.
- Bengaluru recorded the lowest revenue among the eight cities at approximately ₹4.824 million.

The relatively small difference suggests that revenue was distributed fairly evenly across the monitored cities.

### 4. Customer Loyalty

- Approximately 29.72% of transaction records were associated with loyalty members.
- Non-member transactions accounted for approximately 70.28%.
- Average revenue per transaction was similar across both groups.

The available data does not demonstrate a substantial difference in transaction value associated with loyalty status.

### 5. Category Performance

- Fruits recorded the highest category revenue at approximately ₹4.99 million.
- Grocery recorded the highest margin percentage at approximately 20.14%.
- Dairy recorded the lowest revenue among the compared categories, at approximately ₹4.79 million.

Overall, category-level margins were closely grouped around 20%.

### 6. Store Format & Sales Channels

- Hyper stores recorded the highest revenue among store formats at approximately ₹13.23 million.
- Omnichannel recorded the highest revenue among the three sales channels at approximately ₹13.16 million.
- Revenue differences between formats and channels were relatively small.

### 7. Inventory Replenishment

- 1,729 transaction records (1.73%) were classified as Reorder Needed.
- 98,271 records (98.27%) were classified as Not Needed.
- The reorder condition was based on stock on hand being less than or equal to the reorder level.

This provides an initial view of replenishment requirements based on recorded stock thresholds.

## Business Recommendations

Based on the observed patterns, the following areas deserve further investigation:

1. **Sales Performance Monitoring:** Continue monitoring monthly revenue and margin trends alongside promotions, pricing changes and seasonal demand indicators to understand the reasons behind monthly variations.

2. **Geographical Strategy:** Evaluate city-level transaction volumes, average order values and category demand before making decisions about regional marketing or expansion.

3. **Customer Loyalty:** Examine repeat purchasing behaviour and customer retention to understand whether loyalty programmes are generating long-term value.

4. **Category Profitability:** Review product pricing, procurement costs and product mix to identify opportunities for improving margins across categories.

5. **Channel Optimization:** Compare channel operating and fulfilment costs before making investment decisions based on revenue alone.

6. **Inventory Monitoring:** Prioritize records flagged for replenishment and investigate supplier lead times and product-level stock requirements to reduce potential stock availability issues.

## Limitations

- The analysis covers a single year, so multi-year growth and long-term seasonal patterns cannot be established.
- Repeated invoice IDs were identified and require further investigation.
- Approximately 40.08% of transaction records have missing customer-age information.
- The loyalty analysis is based on transaction records rather than unique customers because a distinct customer identifier is unavailable.
- Reorder risk is based on stock thresholds and does not directly measure actual stock-outs or lost sales.
- The dataset does not establish causal relationships between sales performance, customer behaviour and operational factors.
- Findings should be interpreted in the context of the dataset's source and data-quality limitations rather than as verified performance of an actual retailer.


## How to Explore This Project

1. Open or download the Excel dashboard workbook from the repository.
2. Open it using Microsoft Excel or compatible spreadsheet software.
3. Navigate to the Dashboard worksheet.
4. Use the City, Category and Store Format slicers to explore different segments.
5. Review the KPI cards and visualizations to understand overall retail performance.

## Conclusion

This project demonstrates how transaction-level retail data can be organized and analyzed to understand sales, profitability, customer loyalty patterns and inventory replenishment indicators.

The findings highlight relatively balanced performance across cities, product categories, store formats and sales channels, while identifying opportunities for further investigation into customer retention and inventory management.

The interactive Excel dashboard provides a consolidated view of retail operations and supports data-driven business exploration.
