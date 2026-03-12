# 📊 Customer Segmentation & Cohort Retention Dashboard

## 📝 Project Overview
In the e-commerce industry, retaining existing customers is significantly more cost-effective than acquiring new ones. This project bridges the gap between raw transactional data and actionable marketing strategy. By leveraging **R for Machine Learning (K-Means Clustering)** and **Power BI for interactive data visualization**, this project identifies high-value "Champion" customers and tracks cohort retention over time to minimize churn.

## 🎯 Executive Summary & Business Impact
* **Engineered a machine learning segmentation model in R**, processing raw transactional data using RFM (Recency, Frequency, Monetary) metrics and K-Means clustering to categorize the user base into actionable business tiers.
* **Conducted advanced Cohort Analysis** to track customer lifecycle behavior, calculating Month-over-Month retention rates and repeat buyer percentages to identify critical drop-off points for marketing intervention.
* **Designed an interactive Power BI dashboard** utilizing custom DAX measures, dynamic scatter plots, and retention heatmaps to translate complex statistical outputs into an intuitive, executive-ready reporting tool.

---

## 📸 Dashboard Previews
*(Note: Upload screenshots of your Power BI dashboard to your GitHub repo and update the image links below!)*

### 1. Executive Summary & RFM Analysis
![Executive Summary Dashboard](
*Features interactive KPI cards, a segment distribution Treemap, and a dynamic Spend vs. Frequency scatter plot with custom tooltips.*

### 2. Cohort Retention Heatmap
![Cohort Retention Heatmap]
*Features actionable metrics like Avg. Month 1 Retention and a conditional formatting matrix to easily spot retention drop-offs.*

---

## 🛠️ Tech Stack & Tools
* **Data Processing & Machine Learning:** R (dplyr, lubridate, stats)
* **Analytical Frameworks:** RFM Analysis, K-Means Clustering, Cohort Analysis
* **Business Intelligence & Visualization:** Power BI, DAX
* **Version Control:** Git & GitHub

## 📂 Methodology
1. **Data Cleaning (R):** Handled missing values, formatted datetime columns, and aggregated transactional data down to the unique customer level.
2. **RFM Calculation:** Computed Recency (days since last purchase), Frequency (total number of orders), and Monetary Value (total spend) for each user.
3. **K-Means Clustering:** Applied the elbow method to determine the optimal number of clusters and assigned users to strategic marketing segments (e.g., Champions, At-Risk, Lost).
4. **Cohort Tracking:** Grouped customers by their acquisition month and calculated the percentage of users returning in subsequent months.
5. **Dashboard Development (Power BI):** Imported the processed CSV files, created relationships, and built custom DAX measures (Total Revenue, Avg Spend, Repeat Customer Rate) to power the interactive visuals.

## 🚀 How to Use This Repository
1. Clone the repository to your local machine.
2. The `data/` folder contains the processed CSV files used for the dashboard.
3. The R script `RFM_Segmentation_Code.R` contains the logic for data cleaning and K-Means modeling.
4. Open the `Ecommerce_Retention_Dashboard.pbix` file in Power BI Desktop to interact with the visualizations.

---
*If you have any questions about this project or the DAX formulas used, feel free to reach out!*
