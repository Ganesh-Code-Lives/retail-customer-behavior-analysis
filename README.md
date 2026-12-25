# Customer Shopping Behavior Analysis (Python, SQL, Power BI)

**Author:** Ganesh Mamidisethy  
**Tools:** Python (`pandas`) · SQL (`PostgreSQL`) · Power BI

An end-to-end data analysis project exploring **3,900 retail customer transactions** across 50 U.S. states, 25 products, and 4 categories (**$233,081 total revenue**). It follows a straightforward industry workflow: clean data in Python, answer business questions with SQL, visualize KPIs in Power BI, and summarize actionable recommendations in a report.

---

## Project Overview

1. **Data Cleaning & Feature Engineering (Python):** Loaded `customer_shopping_behavior.csv` in pandas, filled 37 missing `Review Rating` values using category medians, standardized columns to `snake_case`, created `age_group` and `purchase_frequency_days`, and removed the redundant `promo_code_used` column.
2. **Business Analysis (SQL):** Wrote 10 PostgreSQL queries using `GROUP BY`, subqueries, CTEs, `CASE` statements, and `ROW_NUMBER()` to uncover revenue drivers, customer segments, discount dependency, and subscription trends.
3. **Visualization (Power BI):** <img width="1477" height="803" alt="image" src="https://github.com/user-attachments/assets/6927c737-890a-4883-9bfa-bb9a13da0aa2" />
Interactive dashboard (`customer_behavior_dashboard.pbix`) tracking KPIs ($59.76 AOV, 3.75 avg rating, 27% subscribers) with slicers for gender, category, subscription status, and shipping type.
4. **Summary Report (PDF):** 1-page overview report (`Customer_Shopping_Behavior_Report.pdf`) highlighting findings and business recommendations.

---

## Key Metrics & Charts

| Metric | Value |
| --- | --- |
| **Total Transactions** | 3,900 |
| **Total Revenue** | $233,081 |
| **Average Purchase Amount** | $59.76 |
| **Average Review Rating** | 3.75 / 5.0 |
| **Subscribers** | 1,053 (27%) |
| **Top Revenue Category** | Clothing ($104,264) |
| **Top Revenue Age Group** | Young Adult, ages 18–31 ($62,143) |

![Revenue by Category](revenue_by_category.svg)

![Revenue by Age Group](revenue_by_age_group.svg)

---

## Key Insights & Recommendations

- **Revenue by Gender:** Male customers generated **$157,890** (2,652 orders, $59.54 avg) vs. Female customers at **$75,191** (1,248 orders, $60.25 avg).
- **Subscription Opportunity:** Only **958 of 3,476 repeat buyers** (>5 previous purchases) are subscribed (**27.6%**). Converting the remaining 2,518 repeat buyers is a strong retention opportunity.
- **Customer Loyalty Segments:** **Loyal** (11+ prior purchases): **3,116** | **Returning** (2–10): **701** | **New** (1): **83**.
- **Discount Dependency:** **839 customers** used a discount and still spent above the $59.76 average. *Hat* (50.0%), *Sneakers* (49.7%), and *Coat* (49.1%) have the highest discount rates — review blanket discounting to protect margins.
- **Shipping Preference:** Express shipping averages **$60.48** per order vs. **$58.46** for Standard shipping.
- **Top-Rated Products:** Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), and T-shirt (3.78).
- **Data Quality Note:** In this dataset, all subscribers and discount users are Male — collect balanced demographic tracking before drawing causal conclusions about subscription lift.

---

## Project Files

```text
├── customer_shopping_behavior.csv             # Raw dataset (3,900 rows x 18 cols)
├── customer_shopping_cleaned.csv              # Cleaned dataset (3,900 rows x 19 cols)
├── Customer_Shopping_Behavior_Analysis.ipynb  # Python EDA & data cleaning notebook
├── customer_behavior_sql_queries.sql          # 10 PostgreSQL business queries
├── customer_behavior_dashboard.pbix           # Interactive Power BI dashboard
├── Customer_Shopping_Behavior_Report.pdf      # 1-page project summary report
├── revenue_by_category.svg                    # Category revenue chart
├── revenue_by_age_group.svg                   # Age group revenue chart
├── requirements.txt                           # Python dependencies
├── LICENSE                                    # MIT License
└── README.md
```

---

## How to Run Locally

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the Jupyter notebook
# Open Customer_Shopping_Behavior_Analysis.ipynb to clean data and export customer_shopping_cleaned.csv

# 3. Run SQL queries (PostgreSQL)
# Optionally set PG_PASSWORD env variable to load data from the notebook, then run customer_behavior_sql_queries.sql

# 4. Open Dashboard
# Open customer_behavior_dashboard.pbix in Power BI Desktop
```

## License
MIT License — see [LICENSE](LICENSE).
