# 📊 Global Sales & Profitability: Executive Financial Intelligence
**Tools Used:** SQL (PostgreSQL), Microsoft Power BI, Excel

## 📌 Executive Summary
* **Problem:** The organization struggled to identify which specific combinations of Product Categories and Regions were driving the highest Net Profit versus high Revenue with low margins.
* **Solution:** Developed a multi-dimensional Power BI dashboard utilizing the "Superstore" dataset (9,000+ rows) to track Profit-over-Time, Regional performance, and Segmented Sales.
* **Impact:** Identified that while the **Technology** category drives the highest revenue, the **Tables** sub-category within Furniture was causing significant profit leakage due to high shipping costs and discounts.

---

## 🖼️ Dashboard Preview
![Executive Financial Dashboard](https://github.com/dennysproject/finance-report/blob/main/Executive%20Summary%20-%20Finance%20Report.png)
*Figure 1: Final Interactive Dashboard showing Profitability Trends (2014-2017)*

---

## 🔍 Key Business Insights
1.  **The Profit vs. Revenue Gap:** **Phones** and **Chairs** are the top revenue generators, but **Copiers** yield the highest profit margin per unit.
2.  **Regional Performance:** The **Western Region** consistently outperforms others in profit margin, while the **Central Region** suffers from high discount rates (averaging 20%+) which erodes net income.
3.  **Segment Trends:** The **Consumer Segment** accounts for 50% of total sales, yet the **Home Office** segment shows the fastest year-over-year growth rate.

---

## 🏗️ Data Engineering & Methodology
1.  **Data Cleaning (SQL):** * Handled inconsistent naming in the `City` and `State` columns.
    * Created a calculated column for `Profit Margin %` to normalize comparison across different product price points.
2.  **Data Modeling:** Established a Star Schema in Power BI, separating the flat CSV into a Fact Table (Orders) and Dimension Tables (Products, Customers, Geography) for optimized performance.
3.  **UI/UX Implementation:** * Implemented a **Z-Pattern layout** for quick executive scanning.
    * Applied **Conditional Formatting** (Red/Green indicators) to highlight regions falling below the 10% profit margin threshold.

---

## 🛠️ Technical Snippets (SQL)
```sql
-- Identifying the most profitable sub-categories per Region
SELECT 
    region, 
    sub_category, 
    SUM(sales) as total_sales, 
    SUM(profit) as total_profit,
    ROUND((SUM(profit) / SUM(sales)) * 100, 2) as margin_percentage
FROM superstore_sales
GROUP BY region, sub_category
HAVING SUM(profit) > 0
ORDER BY margin_percentage DESC;
