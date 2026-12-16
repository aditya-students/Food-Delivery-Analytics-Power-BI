# 🍔 Food Delivery Analytics Dashboard | Power BI

<p align="center">
  <b>End-to-End Business Intelligence & Data Analytics Project</b>
</p>

<p align="center">
  Transforming raw food delivery data into meaningful business insights using Microsoft Power BI, Power Query, DAX, and Data Modeling.
</p>

---

## 📌 Project Overview

This project focuses on building an **end-to-end Food Delivery Analytics Dashboard** using Microsoft Power BI, with a multi-table dataset inspired by food delivery platforms such as Zomato and Swiggy.

The goal is to analyze business performance across different dimensions, including **orders, revenue, customers, restaurants, cuisines, and delivery operations**.

The project involves data cleaning, transformation, dimensional data modeling, calculated columns, DAX measures, KPI development, and interactive dashboard creation.

The final report consists of **6 interactive dashboard pages**, each designed to answer specific business questions and help stakeholders make data-driven decisions.

### 🎯 Project Objectives

- Analyze overall business performance through key performance indicators (KPIs).
- Understand customer purchasing behavior and customer segmentation.
- Identify top-performing restaurants and popular cuisines.
- Evaluate revenue contribution across different cities.
- Analyze delivery efficiency, delays, and order cancellations.
- Identify business opportunities through interactive visualizations.
- Provide actionable recommendations to improve business performance.

---

## 🛠️ Tech Stack & Tools

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning, transformation, and ETL |
| DAX | Calculated columns, measures, and KPIs |
| Microsoft Excel | Source dataset |
| Data Modeling | Fact and dimension table relationships |
| Power BI Filters & Slicers | Interactive data exploration |

---

## 📊 Dashboard Preview

The report contains six major dashboard pages.

### 1️⃣ Executive Overview

<u>Objective:</u> Understand the overall business performance at a glance.

![Executive Overview](screenshots/01-executive-overview.webp)

**Key Features:**
- Total Revenue
- Total Orders
- Average Order Value
- Average Delivery Time
- Order Status Breakdown
- City-wise Revenue Analysis
- Top 10 Restaurants
- Revenue and Orders Trends
- Dynamic City Filter

**Business Value:** Helps management understand overall revenue performance, order distribution, delivery efficiency, and the contribution of different cities and restaurants.

### 2️⃣ Customer Analytics

<u>Objective:</u> Understand customer behavior, segmentation, and purchasing patterns.

![Customer Analytics](screenshots/02-customer-analytics.webp)

**Key Features:**
- New vs. Repeat Customer Analysis
- Total Customers
- Returning Customer Count
- Repeat Customer Percentage
- Orders by Customer Type
- Customer Signup Trend
- Top Customers by Revenue and Orders
- Table Booking Filter

**Business Value:** Helps identify customer segments, understand purchasing patterns, and develop strategies for customer retention and loyalty.

### 3️⃣ Restaurant Performance

<u>Objective:</u> Analyze restaurant performance based on cuisine, pricing, ratings, and order demand.

![Restaurant Performance](screenshots/03-restaurant-performance.webp)

**Key Features:**
- Cost Bucket vs. Orders
- Orders by Cuisine
- Average Rating by Cuisine
- Revenue by Top 10 Restaurants
- Restaurants by Rating Distribution
- Average Restaurant Rating
- Total Restaurants
- Revenue per Restaurant
- Average Votes
- Online vs. Offline Ordering Filter

**Business Value:** Helps identify popular cuisines, understand customer preferences, compare restaurant performance, and evaluate demand across different restaurant pricing segments.

### 4️⃣ Delivery & Operations

<u>Objective:</u> Evaluate delivery efficiency and identify operational bottlenecks.

![Delivery and Operations](screenshots/04-delivery-operations.webp)

**Key Features:**
- Delivery Status Breakdown
- On-Time vs. Late Orders
- City-wise Average Delivery Time
- Cancellation Analysis by City
- City-level Delivery Status Table
- Average Delivery Time
- Late Orders
- Late Delivery Percentage
- Cancelled Orders
- Year-wise Filters

**Business Value:** Helps identify cities with delivery challenges, monitor cancellation patterns, and understand where operational improvements may be required.

### 5️⃣ Advanced Insights

<u>Objective:</u> Enable dynamic KPI analysis and interactive exploration of business data.

![Advanced Insights](screenshots/05-advanced-insights.webp)

**Key Features:**
- Dynamic KPI Selection
- Average Delivery Time Analysis
- Average Order Value Analysis
- Orders Analysis
- Revenue Analysis
- Dynamic Trend Visualization
- Comparative Scatter Plot
- Power BI Q&A Visual

**Business Value:** Allows stakeholders to switch between different business metrics and explore trends without creating separate visualizations for every KPI.

### 6️⃣ Restaurant Details

<u>Objective:</u> Analyze the performance of an individual restaurant.

![Restaurant Details](screenshots/06-restaurant-details.webp)

**Key Features:**
- Restaurant-wise Selection
- Total Revenue
- Average Votes
- Average Rating
- Average Delivery Time
- Total Orders
- Delivery Status Breakdown
- Orders by Customer Type
- Revenue Trend
- Orders Trend

**Business Value:** Provides a detailed performance overview of individual restaurants and helps compare their revenue, customer demand, ratings, and delivery performance.

---

## 📂 Dataset Information

The project uses a multi-table Excel dataset containing four major tables.

| Table | Records | Description |
|---|---:|---|
| Orders | 200,000 | Order transactions and delivery information |
| Customers | 20,000 | Customer details and segmentation |
| Restaurants | 56,250 | Restaurant information, ratings, cuisines, and pricing |
| DateTable | 1,000 | Calendar information for time-based analysis |

### Important Columns

**Orders**
- OrderID
- RestaurantID
- CustomerID
- OrderDate
- OrderValue
- DeliveryTimeMins
- OrderStatus
- Quantity

**Customers**
- CustomerID
- CustomerName
- City
- SignupDate
- CustomerType

**Restaurants**
- RestaurantID
- RestaurantName
- OnlineOrder
- BookTable
- Rating
- Votes
- Location
- RestaurantType
- PrimaryCuisine
- CostForTwo
- City

**DateTable**
- Date
- Year
- MonthNo
- MonthName
- Quarter
- Day

📅 **Order Data Coverage:** 1 January 2023 – 26 September 2025.

---

## ⚙️ ETL Process & Data Cleaning

Before building the dashboards, the raw dataset was imported into Power BI and transformed using **Power Query**.

### Data Preparation Steps

1. Imported all four tables from the Excel workbook.
2. Inspected columns and identified data-quality issues.
3. Corrected data types, including dates, whole numbers, and numeric fields.
4. Cleaned and standardized fields used in the dashboard.
5. Handled inconsistent and missing restaurant information.
6. Created additional fields for city filtering, restaurant segmentation, and delivery status.
7. Loaded the transformed tables into the Power BI data model.

### Data Quality Challenges

- Missing restaurant ratings and votes.
- Inconsistent restaurant and cuisine information.
- Invalid or unusually long city values.
- Incorrect or inconsistent data types.
- Missing values in selected restaurant attributes.

**Approach:** Applied appropriate cleaning and transformation steps to make the data suitable for analysis and visualization.

---

## 🏗️ Data Modeling

The project follows a dimensional data modeling approach using one fact table and three dimension tables.

### Model Structure

- **Fact Table:** Orders
- **Dimension Tables:** Customers, Restaurants, DateTable

```text
                Customers
                    |
                    |
                    |
Restaurants ---- Orders ---- DateTable
```

### Why This Approach?

- Separates transactional data from descriptive information.
- Reduces unnecessary duplication.
- Makes filtering and aggregation easier.
- Supports analysis across customers, restaurants, and dates.
- Improves the organization and maintainability of the Power BI model.

The intended relationships connect the dimension tables to the Orders fact table using their respective keys.

---

## 🧮 DAX – Calculated Columns

Calculated columns were created to introduce additional analytical categories and improve filtering.

### 1. Customer City Filter

```dax
FilterCity =
VAR val = 'Customer'[city]
VAR wordCount =
    LEN(val) - LEN(SUBSTITUTE(val, " ", "")) + 1
RETURN
IF(
    ISBLANK(val) || wordCount > 4 || LEN(val) > 50,
    BLANK(),
    val
)
```

**Purpose:** Removes blank and unusually long city values from the city filter.

### 2. Restaurant Cost Bucket

```dax
Cost Bucket =
SWITCH(
    TRUE(),
    Restaurants[CostForTwo] < 500, "Budget",
    Restaurants[CostForTwo] < 1000, "Mid Range",
    "Premium"
)
```

**Purpose:** Categorizes restaurants according to their approximate cost for two.

### 3. Restaurant Rating Bucket

```dax
Rating Bucket =
SWITCH(
    TRUE(),
    Restaurants[Rating] >= 4.5, "Excellent",
    Restaurants[Rating] >= 4.0, "Good",
    Restaurants[Rating] >= 3.0, "Average",
    "Low"
)
```

**Purpose:** Segments restaurants based on customer ratings.

### 4. Delivery Status

```dax
Delivery Status =
IF(
    Orders[DeliveryTimeMins] > 45,
    "Late",
    "On Time"
)
```

**Purpose:** Classifies orders based on a 45-minute delivery threshold.

### 5. Order Month

```dax
Order Month =
FORMAT(Orders[OrderDate], "MMM YYYY")
```

**Purpose:** Creates a month-year field for trend analysis.

---

## 📐 DAX – Important Measures

The following DAX measures were created to calculate business KPIs and support interactive analysis.

### 1. Core KPI Measures

```dax
Total Orders =
COUNT(Orders[OrderID])

Total Revenue =
SUM(Orders[OrderValue])

Avg Order Value =
DIVIDE([Total Revenue], [Total Orders])

Avg Delivery Time =
AVERAGE(Orders[DeliveryTimeMins])

Total Customers =
DISTINCTCOUNT(Orders[CustomerID])

Total Restaurants =
DISTINCTCOUNT(Restaurants[RestaurantID])
```

### 2. Order Status Measures

```dax
Delivered Orders =
CALCULATE(
    [Total Orders],
    Orders[OrderStatus] = "Delivered"
)

Cancelled Orders =
CALCULATE(
    [Total Orders],
    Orders[OrderStatus] = "Cancelled"
)

Cancellation % =
DIVIDE(
    [Cancelled Orders],
    [Total Orders]
)

Late Orders =
CALCULATE(
    [Total Orders],
    Orders[Delivery Status] = "Late"
)

Late Delivery % =
DIVIDE(
    [Late Orders],
    [Total Orders]
)
```

### 3. Customer Analytics Measures

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Orders[CustomerID]),
        CALCULATE(
            COUNT(Orders[OrderID])
        ) > 1
    )
)

Repeat Customer % =
DIVIDE(
    [Repeat Customers],
    [Total Customers]
)

Orders Per Customer =
DIVIDE(
    [Total Orders],
    [Total Customers]
)
```

### 4. Restaurant Performance Measures

```dax
Revenue per Restaurant =
DIVIDE(
    [Total Revenue],
    [Total Restaurants]
)

Avg Rating =
AVERAGE(Restaurants[Rating])

Avg Votes =
AVERAGE(Restaurants[Votes])
```

### 5. Time Intelligence Measures

```dax
Revenue YTD =
TOTALYTD(
    [Total Revenue],
    DateTable[Date]
)

Orders YTD =
TOTALYTD(
    [Total Orders],
    DateTable[Date]
)

Revenue Previous Month =
CALCULATE(
    [Total Revenue],
    DATEADD(DateTable[Date], -1, MONTH)
)

Revenue Growth % =
DIVIDE(
    [Total Revenue] - [Revenue Previous Month],
    [Revenue Previous Month]
)
```

**Note:** DateTable should be marked as the official date table in Power BI, with a valid relationship to Orders[OrderDate].

---

## 📈 Key Business Insights & Findings

Based on the supplied dataset, the following business findings were identified.

### Overall Business Performance

| KPI | Result |
|---|---:|
| 💰 Total Revenue | ₹164.91 Million |
| 📦 Total Orders | 200K |
| 👥 Total Customers | 20K |
| 🏪 Restaurants in Dataset | 56.25K |
| 🛒 Average Order Value | ₹824.57 |
| 🚴 Average Delivery Time | 44.55 Minutes |

### Order Status Analysis

| Order Status | Orders | Percentage |
|---|---:|---:|
| Delivered | 160,227 | 80.11% |
| Cancelled | 19,947 | 9.97% |
| Delayed | 19,826 | 9.91% |

**Insight:** Approximately 80% of orders are delivered successfully, while cancellations and delayed statuses represent additional opportunities for operational improvement.

### Delivery Performance

| Metric | Result |
|---|---:|
| Average Delivery Time | 44.55 Minutes |
| Orders Above 45 Minutes | 96,236 |
| Late Delivery Percentage | 48.12% |

**Insight:** Almost half of the orders exceed the project's 45-minute delivery threshold. Delivery efficiency should therefore be a major operational priority.

### Customer Segmentation

| Customer Type | Customers | Percentage |
|---|---:|---:|
| New | 9,945 | 49.73% |
| Returning | 8,052 | 40.26% |
| Premium | 2,003 | 10.02% |

**Insight:** New customers account for almost half of the customer base, while Returning and Premium customers together represent approximately 50.28%.

> Note: The 50.28% figure represents the combined Returning and Premium customer categories. It is not the same as the repeat-purchase measure calculated from order history.

### Additional Business Observations

- Average Order Value is approximately ₹825, providing a baseline for analyzing customer spending.
- Delivery performance is close to the 45-minute threshold.
- Nearly 48.12% of orders exceed the delivery threshold.
- Cancellation and delayed order statuses each account for approximately 10% of orders.
- Customer acquisition and retention both deserve attention.
- Restaurant-level analysis can help identify high-performing and underperforming businesses.

---

## 💡 Business Recommendations

Based on the analysis, I would recommend the following actions to improve business performance.

### 1. 🚴 Improve Delivery Efficiency

Since 48.12% of orders exceed the 45-minute delivery threshold, the business should prioritize reducing delivery delays.

**My Recommendations:**
- Identify cities with the highest average delivery time.
- Analyze peak-hour delivery performance.
- Optimize delivery partner allocation.
- Investigate restaurant preparation delays.
- Monitor delivery performance regularly.

**Expected Business Impact:** Better customer experience, improved delivery efficiency, and potentially higher customer satisfaction.

### 2. 📉 Reduce Order Cancellations

Cancellations account for approximately 10% of total orders.

**My Recommendations:**
- Identify cities with high cancellation volumes.
- Analyze cancellation patterns by restaurant.
- Investigate common operational reasons.
- Improve order confirmation and preparation processes.
- Monitor cancellation rates regularly.

**Expected Business Impact:** Improved order fulfilment and reduced loss of potential revenue.

### 3. 👥 Improve Customer Retention

New customers represent approximately 49.73% of the customer base.

**My Recommendations:**
- Introduce first-to-second-order incentives.
- Develop loyalty programs for returning customers.
- Offer personalized recommendations.
- Analyze customer ordering frequency.
- Monitor customer retention over time.

**Expected Business Impact:** Increased repeat purchases and stronger customer relationships.

### 4. ⭐ Focus on Premium Customers

Premium customers represent approximately 10% of the total customer base.

**My Recommendations:**
- Analyze their average order value.
- Identify their preferred cuisines.
- Provide personalized offers.
- Introduce exclusive loyalty benefits.
- Monitor their ordering frequency.

**Expected Business Impact:** Better customer engagement and opportunities to increase customer lifetime value.

### 5. 🍽️ Optimize Restaurant Partnerships

Cuisine and cost-segment analysis can help identify where customer demand is concentrated.

**My Recommendations:**
- Identify high-demand cuisines.
- Compare Budget, Mid Range, and Premium restaurant segments.
- Identify restaurants with strong ratings and order volume.
- Improve visibility for high-performing restaurants.
- Support restaurants with consistently weak customer experience indicators.

**Expected Business Impact:** Better restaurant partnerships and improved demand allocation.

### 6. 📊 Introduce Regular Performance Monitoring

Business stakeholders should regularly monitor:

- Total Revenue
- Total Orders
- Average Order Value
- Cancellation Percentage
- Late Delivery Percentage
- Average Delivery Time
- Customer Retention
- Restaurant Performance

**Expected Business Impact:** Faster identification of business issues and better data-driven decision-making.

---

## ⚠️ Project Limitations & Considerations

- The analysis is based on the available dataset and its existing columns.
- Revenue is calculated using OrderValue and should not be interpreted as net profit.
- The project does not currently include commission, delivery costs, refunds, discounts, or customer acquisition costs.
- The 45-minute delivery threshold is a project-defined classification.
- Source-level `Delayed` status and calculated `Late` delivery status are separate measures.
- Restaurant data contains missing and inconsistent values that require careful cleaning.
- The repeat-customer KPI should be aligned with the customer segmentation definition before final reporting.

---

## 🚀 Future Enhancements

Some improvements I would like to introduce in future versions:

- Add profitability and contribution margin analysis.
- Include month-over-month and year-over-year comparisons.
- Implement customer cohort and retention analysis.
- Add customer lifetime value calculations.
- Introduce city-level delivery SLA monitoring.
- Add more advanced restaurant performance metrics.
- Improve geographic data standardization.
- Publish the dashboard to Power BI Service.
- Configure scheduled data refresh.
- Implement role-level access for different stakeholders.

---

## 📁 Repository Structure

```text
Food-Delivery-Analytics-PowerBI/
│
├── README.md
│
├── screenshots/
│   ├── 01-executive-overview.webp
│   ├── 02-customer-analytics.webp
│   ├── 03-restaurant-performance.webp
│   ├── 04-delivery-operations.webp
│   ├── 05-advanced-insights.webp
│   └── 06-restaurant-details.webp
│
├── report/
│   └── food-delivery-analytics.pbix
│
├── data/
│   └── dataset.xlsx
│
└── .gitignore
```

---

## ▶️ How to Run This Project

1. Clone or download this repository.

2. Install **Microsoft Power BI Desktop**.

3. Open the `.pbix` file from the `report` folder.

4. If required, update the Excel source path in Power Query.

5. Refresh the dataset.

6. Explore the six interactive dashboard pages.

7. Use the available filters, slicers, and KPI selectors to analyze the business.

---

## 👨‍💻 Author

**Aditya Bhosale**

Aspiring AI & Data Science Engineer

Interested in Data Analytics, Machine Learning, Business Intelligence, and building data-driven solutions.

---

## ⭐ If You Find This Project Useful

If you find this project interesting, feel free to **⭐ Star this repository**.

Your feedback and suggestions are always welcome!

---

<p align="center">
  <b>Turning Data into Insights. Turning Insights into Decisions. 🚀</b>
</p>

**Disclaimer:** This is an educational and portfolio project built using a food delivery dataset inspired by real-world platforms. The analysis and recommendations are based on the available dataset and should not be interpreted as actual business performance figures of Zomato or Swiggy.
