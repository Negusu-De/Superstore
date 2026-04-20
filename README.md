# 🛒 Superstore Sales Analysis Project

**Kaggle:-** https://www.kaggle.com/code/nigusudemelash/superstore 
## Project Overview
This project is a comprehensive data analysis of a retail Superstore dataset using the **Python Pandas** library. The goal was to perform end-to-end data processing—from initial exploration and cleaning to advanced feature engineering and visualization—to extract actionable business insights regarding profitability and sales trends.

## Objectives
* **Data Cleaning:** Handle encoding issues and standardize data types.
* **Feature Engineering:** Derive new metrics like `Profit Margin` and time-based features.
* **Exploratory Data Analysis (EDA):** Identify top-performing categories, regions, and customer segments.
* **Visualization:** Create intuitive charts to communicate findings to stakeholders.

## Tech Stack
* **Language:** Python 3.x
* **Library:** Pandas (Core Data Manipulation)
* **Visualization:** Matplotlib & Seaborn
* **Environment:** Kaggle / Jupyter Notebook

## Project Structure
The analysis is divided into 8 key tasks:
1.  **Load & Explore:** Initial inspection of 9,994 rows and 21 columns.
2.  **Data Cleaning:** Standardized dates and verified zero missing values.
3.  **Feature Engineering:** Extracted Months/Years and calculated Profit Margins.
4.  **GroupBy & Aggregation:** Summarized sales by Category and Profit by Region.
5.  **Pivot Tables:** Analyzed multi-dimensional relationships (Category vs. Region).
6.  **Data Splitting & Merging:** Simulated relational database structures.
7.  **Data Visualization:** Line charts for trends, bar charts for comparisons, and pie charts for segments.
8.  **Final Analysis:** Summary of the "Most Profitable" vs. "Least Performing" areas.

## Key Insights
* **The Table Trap:** The "Tables" sub-category generates high sales but results in a net loss of over **$17,000**.
* **Regional Efficiency:** The **West Region** is the most profitable, while the **Central Region** struggles with the lowest profit despite decent sales volume.
* **Seasonality:** Sales consistently spike during the **Q4 holiday season** (November-December).
* **Profit Leader:** **Technology** is the highest-performing category, driven specifically by **Copiers** and **Phones**.

## How to Run
1.  Clone this repository.
2.  Ensure you have `pandas` and `matplotlib` installed: `pip install pandas matplotlib seaborn`.
3.  Open the `.ipynb` file in Jupyter Notebook or VS Code.
4.  Make sure the `Sample - Superstore.csv` file is in the same directory (use `encoding='latin1'` when reading).

## License
This project is for educational purposes as part of a Pandas Hands-On Project.
