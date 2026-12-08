# Monthly Cohort Retention Analysis Using SQL

## 📌 Project Overview

This project focuses on building a Monthly Cohort Retention Table using MySQL. It analyzes customer purchasing behaviour by grouping customers based on their first purchase month and tracking how many customers return in subsequent months.

The main goal is to understand customer retention, repeat purchases, and customer loyalty through cohort analysis.

## 🎯 Project Objectives

- Identify each customer's first purchase month.
- Group customers into monthly cohorts.
- Calculate monthly customer retention percentages.
- Track repeat purchases over time.
- Build a monthly cohort retention table.
- Understand customer purchasing behaviour.
- Identify customer retention trends and patterns.

## 🛠️ Tools and Technologies

- MySQL 8.0
- MySQL Workbench
- SQL
- Common Table Expressions (CTEs)
- CASE Statements
- Date Functions
- Aggregate Functions

## 📂 Dataset Description

The project uses a sample sales order dataset.

### Orders Table

| Column Name | Description |
|---|---|
| OrderID | Unique order identification |
| CustomerID | Unique customer identification |
| OrderDate | Date of customer purchase |
| Amount | Purchase amount |

## 📊 Project Workflow

### Step 1: Database Creation
Created a MySQL database named `Cohort_Analysis`.

### Step 2: Data Preparation
Created the Orders table and inserted sample customer transaction records.

### Step 3: First Purchase Identification
Identified the first purchase date for each customer using MIN().

### Step 4: Cohort Assignment
Grouped customers according to their first purchase month.

### Step 5: Customer Activity Analysis
Tracked customer purchases across different months using SQL date functions.

### Step 6: Retention Calculation
Calculated monthly active customers and retention percentages.

### Step 7: Cohort Retention Table
Generated a monthly cohort retention table to compare customer retention over time.

## 📈 Retention Formula

**Customer Retention Rate:**

Retention Rate = (Customers Returning in a Month / Original Cohort Customers) × 100

## 📚 SQL Concepts Used

| SQL Concept | Purpose |
|---|---|
| WITH (CTE) | Organizing complex queries |
| MIN() | Finding first purchase |
| DATE_FORMAT() | Extracting cohort month |
| TIMESTAMPDIFF() | Calculating month differences |
| COUNT(DISTINCT) | Counting unique customers |
| CASE | Creating monthly retention columns |
| GROUP BY | Grouping customer cohorts |
| LEFT JOIN | Combining cohort and retention data |
| ROUND() | Formatting retention percentages |

## 💡 Key Business Insights

- Identified customer retention patterns across monthly cohorts.
- Analyzed repeat purchase behaviour.
- Compared retention performance between different customer groups.
- Identified changes in customer loyalty over time.
- Demonstrated how businesses can use cohort analysis to improve customer engagement.

## 🏆 Project Outcome

Successfully created a Monthly Cohort Retention Table using MySQL and calculated customer retention percentages across different months.

This analysis provides useful insights into customer loyalty, repeat purchases, and customer behaviour.

## 📁 Project Files

```text
Monthly-Cohort-Retention-Analysis/
│
├── Cohort_Retention.sql
├── README.md
└── Screenshots/
    ├── Customer_First_Purchase.png
    ├── Cohort_Retention_Table.png
    └── Retention_Heatmap.png
```

## 👨‍💻 Author

Created as part of my Data Analytics learning journey.

## 📝 Conclusion

This project helped strengthen my SQL skills and practical understanding of customer cohort analysis and retention measurement. It demonstrates how SQL can transform raw order data into meaningful business insights and support data-driven decision-making.
