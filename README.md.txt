🛒 Supermarket Sales Analysis (EDA Project)

A complete Exploratory Data Analysis (EDA) project on supermarket sales data — uncovering key business insights such as branch performance, customer behavior, and sales trends.

📘 Project Overview

This project analyzes a supermarket’s sales dataset to identify patterns, correlations, and performance drivers.
It includes data cleaning, transformation, visualization, and insight generation to support business decision-making.


🛠️ Tech Stack

Python Libraries: pandas, numpy, matplotlib, seaborn
IDE: Jupyter Notebook 
Dataset: Supermarket Sales CSV (supermarket_sales.csv)


🧹 Data Understanding & Preparation
| Step                         | Description                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **1. Import & Explore**      | Loaded dataset using `pandas`, checked data structure (`df.info()`, `df.describe()`).                           |
| **2. Handle Missing Values** | Filled missing numeric and categorical data with appropriate strategies (mean, median, mode, derived formulas). |
| **3. Data Type Conversion**  | Converted columns like `Date` → datetime, numeric fields to proper formats.                                     |
| **4. Feature Engineering**   | Extracted new columns — Year, Month, Day, Time Period, Profit Margin %.                                         |
| **5. Validation**            | Ensured data consistency, removed outliers, and verified post-cleaning integrity.                               |


📊 Insights & Visualizations

| #      | Insight Title                       | What It Reveals                                  | Visualization  |
| ------ | ----------------------------------- | ------------------------------------------------ | -------------- |
| 1️⃣    | **Total Sales by Branch**           | Which branch generates the highest total revenue | Bar Chart      |
| 2️⃣    | **Average Rating by Product Line**  | Customer satisfaction level across product lines | Horizontal Bar |
| 3️⃣    | **Sales by Payment Method**         | Most preferred customer payment type             | Pie Chart      |
| 4️⃣    | **Total Sales by Gender**           | Which gender contributes more to total sales     | Bar Chart      |
| 5️⃣    | **Sales by Day & Time Period**      | Peak business days and time slots                | Heatmap        |
| 6️⃣    | **Top Product Lines Across Months** | Monthly sales trend by product line              | Grouped Bar    |
| 7️⃣    | **Gross Income by Product Line**    | Product lines driving maximum profit             | Pie Chart      |
| 8️⃣    | **Best Performing Day**             | Day of week with highest total sales             | Bar Chart      |
| 9️⃣    | **Average Basket Size by Branch**   | Average number of items per transaction          | Bar Chart      |
| 🔟    | **Sales vs. Rating Correlation**    | Relation between sales and customer satisfaction | Scatter Plot   |
| 1️⃣1️⃣ | **Total Profit by Branch**          | Branch contributing the most to gross income     | Bar Chart      |


🧠 Key Learnings

Improved data preprocessing workflow with automated missing-value handling.
Enhanced storytelling using effective chart selection.
Understood business implications of customer behavior patterns.
Strengthened ability to build actionable insights from EDA.

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/supermarket-sales-analysis.git
   cd supermarket-sales-analysis
2. Install all dependencies
   pip install -r requirements.txt
3.Run the notebook or Python script
  jupyter notebook supermarket_sales_analysis.ipynb



✨ Author

Vinaya NR
📍 Data Enthusiast | Transitioning into AI & Analytics
🔗 “Turning data into decisions.”
