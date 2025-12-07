
---

### 🟦 Project 4 – Customer Churn Analysis

**Repo:** `customer-churn-analysis-pbi`

```markdown
# Customer Churn Analysis – Power BI

## 📌 Overview
This dashboard explores customer churn patterns and helps understand key churn drivers.

## 🎯 Objectives
- Measure churn rate
- Identify high-risk customer segments
- Support retention strategy with data

## 🧰 Tech Stack
- Power BI
- Power Query
- DAX

## 🧮 Key DAX

```DAX
Customer Count = COUNT(Customer[CustomerID])

Churned Customers =
CALCULATE(
    COUNT(Customer[CustomerID]),
    Customer[Churn] = "Yes"
)

Churn Rate =
DIVIDE([Churned Customers], [Customer Count])
