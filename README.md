🚀 Project Overview

This project analyzes customer shopping behavior using transactional retail data to uncover patterns in spending, segmentation, product preferences, and subscription trends. The objective is to generate actionable business insights through Python, SQL, and Power BI.

🗂 Dataset Summary

Records: 3,900 transactions
Features: 18 columns

Includes:
Customer demographics (Age, Gender, Location, Subscription Status)
Purchase details (Category, Item, Amount, Season, Attributes)
Behavioral indicators (Discount Applied, Frequency, Ratings, Shipping Type)

🧹 Data Cleaning & Preparation (Python)

Performed using Pandas & NumPy:
Handled missing values in Review Rating via median imputation by category
Standardized column naming (snake_case)

Created engineered features:
age_group
purchase_frequency_days
Checked feature redundancy
Removed unnecessary columns (e.g., promo_code_used)

🛢 Database Integration

Connected Python workflow to PostgreSQL
Loaded cleaned dataset for SQL-driven analysis

🧠 Business Analysis (SQL)
Key business questions answered:
Revenue distribution by gender
Identification of high-spending discount users

Top-rated products
Shipping type vs purchase value
Subscribers vs non-subscribers comparison
Discount-dependent products
Customer segmentation (New / Returning / Loyal)
Top products per category
Repeat purchase & subscription correlation
Revenue contribution by age group

📈 Dashboard (Power BI)

Built an interactive dashboard featuring:
Sales & revenue KPIs
Customer segmentation visuals
Category & product performance
Discount & subscription insights

💡 Key Insights

Certain products heavily rely on discounts
Loyal customers contribute disproportionately to revenue
Subscribers show higher average spending
Age-group patterns influence purchase behavior

✅ Business Recommendations

Promote subscription benefits
Optimize discount strategies
Target high-value customer segments
Strengthen loyalty programs

🛠 Tools & Technologies

Python: Pandas, NumPy
SQL: PostgreSQL
Visualization: Power BI
Other: Excel (validation & checks)
