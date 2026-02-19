# Pet Shop Sales: Pareto Principle (80/20 Rule) Analysis

## 🎯 Project Overview
This project applies the **Pareto Principle (80/20 Rule)** to pet shop sales data to identify customer revenue concentration. Using **Google BigQuery** and **Excel**, I analyzed how many customers are required to reach specific revenue milestones (50% and 80%).

## 💡 Key Findings
The analysis of **$116,490.24** in total revenue revealed the following concentration:

| Target Revenue % | Number of Customers | % of Customer Base | Cumulative Revenue |
| :--- | :--- | :--- | :--- |
| **50% Target** | 79 Customers | ~30.27% | $58,380.13 |
| **80% Target** | 150 Customers | ~57.47% | $93,249.30 |

> **Insight:** The data shows that revenue is moderately distributed. While the top ~30% of customers generate half the revenue, it takes nearly 58% of the customer base to reach the 80% mark, indicating a broader customer dependency than a traditional 80/20 split.

## 🛠️ Tech Stack & Implementation
* **Database:** Google BigQuery (SQL)
* **Visualization:** MS Excel (Power Query & Combo Charts)
* **Concepts:** Window Functions (`SUM OVER`), CTEs, Global Variables, and Data Aggregation.

## 📈 Analysis Methodology

### 🔵 SQL Logic (BigQuery)
The analysis was performed using a multi-stage Common Table Expression (CTE):
1. **`base_sales`**: Calculated individual transaction totals (`UnitPrice * Quantity`).
2. **`customer_sales`**: Aggregated revenue by `CustomerID`.
3. **`ranked`**: Utilized window functions to calculate running totals (`SUM OVER`) and total customer counts.
4. **`with_pct`**: Calculated the cumulative sales share and cumulative customer percentage.
5. **Final Output**: Filtered results using `MIN()` to find the exact threshold where the cumulative share met the target variable.

### 🟢 Excel & Power Query
I used Excel to bridge the gap between raw data and visual storytelling:
* **Power Query:** Imported and cleaned the sales data, creating calculated columns for `Cumulative Revenue` and `Sales Share %`.
* **Visualization:** Created a **Pareto Combo Chart** featuring:
    * **Clustered Columns:** Representing individual customer revenue.
    * **Line Graph (Secondary Axis):** Showing the cumulative percentage of sales.
    * **Target Threshold Line:** A constant line at 80% to visually identify the "cutoff" point.

![Pareto Chart Analysis](images/Pareto_Chart.png)

## 🚀 How to Replicate (BigQuery Setup)
To run this analysis in your own Google Cloud environment:
1. **Open BigQuery Console:** Navigate to Google Cloud Console -> BigQuery -> Studio.
2. **Create Project:** Create a new project and provide a Project Name and ID.
3. **Create Dataset:** Click the three dots next to your project, select "Create Dataset," and provide a Dataset ID and location.
4. **Upload Data:** Click on the dataset, select "Create Table," set "Source" to "Upload," and choose the local Excel/CSV data file.
5. **Run Script:** Copy the provided SQL script into the editor and execute.

## 📂 Project Structure
* **[SQL_Queries/](SQL_Queries/)**: Contains the `Pareto_Analysis.sql` file used in BigQuery.
* **[Data/](Data/)**: Includes the raw `pet_shop_sales.csv` dataset used for the analysis.
* **[Excel_Analysis/](Excel_Analysis/)**: Contains the Excel workbook with Power Query transformations and the final visualization.
* **[images/](images/)**: Stores the visualizations and screenshots used in this README.

## 🙏 Acknowledgments
A special thank you to **Mo Chen** for his excellent Udemy course, *"SQL Portfolio Project: Advanced Pareto Analysis"*, which provided the foundational logic for this study.