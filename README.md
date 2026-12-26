# 📊Credit-Card-Financial-Dashboard
This project demonstrates the development of an interactive financial dashboard connected directly to a SQL database of customer and transaction records to deliver real-time insights. It tracks dynamic KPIs, live revenue trends, and customer spending behavior across key segments through intuitive drill-down views.

## 🎯 Project Objective

* To develop a comprehensive credit card weekly dashboard that provides real-time insights into key performance metrics and trends, enabling stakeholders to monitor and analyze credit card operations effectively
* Empowering stakeholders to track financial health instantly and make faster, data-backed decisions without manual reporting delays.


## 🧩 Dataset

The dataset contains two csv files.
1. Credit card data
2. Customer data


## 🛠️ Tech Stack

* SQL relational database

* Power BI, DAX, Power Query, Visualisation

* **Data Modeling:**

  * Create tables in SQL
  * Import CSV file into SQL

## DAX Queries

### 1. Age Group
```dax
AgeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[customer_age] < 30, "20-30",
    'public cust_detail'[customer_age] >= 30 && 'public cust_detail'[customer_age] < 40, "30-40",
    'public cust_detail'[customer_age] >= 40 && 'public cust_detail'[customer_age] < 50, "40-50",
    'public cust_detail'[customer_age] >= 50 && 'public cust_detail'[customer_age] < 60, "50-60",
    'public cust_detail'[customer_age] >= 60, "60+",
    "unknown"
)
```
### 2. Income Group
```dax
IncomeGroup = SWITCH(
    TRUE(),
    'public cust_detail'[income] < 35000, "Low",
    'public cust_detail'[income] >= 35000 && 'public cust_detail'[income] < 70000, "Med",
    'public cust_detail'[income] >= 70000,"High",
    "unknown"
)
```
### 3. Current & Previous week revenue & week-on-week growth
```dax
week_num2 = WEEKNUM('public cc_detail'[week_start_date])

Current_week_Revenue = CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2]))
)

Previous_week_Revenue = CALCULATE(
    SUM('public cc_detail'[Revenue]),
    FILTER(
        ALL('public cc_detail'),
        'public cc_detail'[week_num2] = MAX('public cc_detail'[week_num2])-1)
)

wow_revenue = DIVIDE(([Current_week_Revenue]-[Previous_week_Revenue]), [Previous_week_Revenue])
```

#  📅Visualisation - Power BI Interactive Dashboard

### Credit Card Transaction Report
<img width="1368" height="777" alt="image" src="https://github.com/user-attachments/assets/e159b447-fec0-4753-a2b5-0773388ac874" />

### Credit Card Customer Report
<img width="1368" height="774" alt="image" src="https://github.com/user-attachments/assets/b136db11-26dd-4422-b671-fa92d9fc868c" />

 
## 📈 Key Insights

* Overall revenue is 57M.
* Total interest earned is 8M.
* Total Transaction Amount is 45.5M.
* Male customers contribute $31M (~54.4%) in total revenue compared to $26M (~45.6%) from Female customers.
* Blue and Silver credit cards account for 93% of all transactions, showing that **mass-market entry and mid-tier cardholders** drive the overwhelming majority of platform volume.
* Top 3 states by Revenue: Texas, NY, and CA
* Overall Activation rate is 57.50%
* Overall Delinquent rate is 6.06%










  
