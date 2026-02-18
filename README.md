# customer_behavior_analysis
🛍️ Customer Shopping Behavior Analysis








📌 Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchase records across 18 features.

The objective is to uncover patterns in customer spending, subscription impact, discount dependency, and product performance to support strategic business decision-making.

This project demonstrates an end-to-end data analysis workflow:

✔ Data Cleaning
✔ Feature Engineering
✔ SQL-Based Business Analysis
✔ Interactive Dashboard Creation
✔ Business Recommendations

📊 Dataset Summary

📄 Total Records: 3,900

📊 Total Features: 18

⚠ Missing Values: 37 (Review Rating column)

Key Feature Categories

Customer Information

Age

Gender

Location

Subscription Status

Purchase Details

Item Purchased

Category

Purchase Amount

Season

Size

Color

Behavioral Metrics

Discount Applied

Previous Purchases

Frequency of Purchases

Review Rating

Shipping Type

🧹 Data Cleaning & Feature Engineering (Python – Pandas)

Loaded and explored dataset using Pandas

Handled missing values using category-wise median imputation

Standardized column names using snake_case format

Created new engineered features:

age_group

purchase_frequency_days

Removed redundant columns

Prepared dataset for SQL-based analysis

🗄️ Business Analysis Using SQL

Structured SQL queries were written to answer key business questions:

Revenue comparison by gender

Identification of high-spending discount users

Top 5 highest-rated products

Shipping type comparison

Subscriber vs non-subscriber revenue

Discount-dependent products

Customer segmentation (New, Returning, Loyal)

Top 3 products per category

Repeat buyers & subscription trends

Revenue contribution by age group

📈 Power BI Dashboard

An interactive Power BI dashboard was created to visualize:

Revenue distribution

Customer segmentation

Product performance

Subscription impact

Age group revenue contribution

Shipping behavior analysis

💡 Key Insights

Subscription customers generate higher overall revenue.

Loyal customers contribute significantly to total sales.

Certain products are highly discount-dependent.

Specific age groups drive major revenue share.

Express shipping users tend to spend more per transaction.

📊 Business Recommendations

Promote subscription benefits to increase recurring revenue.

Introduce loyalty programs for customer retention.

Optimize discount strategy to maintain profitability.

Target high-revenue customer segments with personalized campaigns.

🛠️ Tools & Technologies Used

Python (Pandas, NumPy)

SQL

Power BI

Excel

🎯 Conclusion

This project demonstrates practical data analysis skills including:

Data preprocessing

SQL-based business problem solving

Insight extraction

Dashboard development

Translating analysis into actionable recommendations


