Large Messy Employee Data Analysis
📌 Overview

This project demonstrates data cleaning, analysis, and visualization using Python (Pandas, NumPy, Matplotlib).
The dataset (large_messy_employee_data.csv) is intentionally messy with missing values, infinite values, inconsistent labels, and duplicates.
The script (data.py) processes the dataset, cleans it, and performs analysis to generate insights.

📂 Files in this Repository

large_messy_employee_data.csv → Raw messy dataset (200 employees).

data.py → Python script for cleaning, filtering, grouping, visualization, and feature creation.

cleaned_large_messy_employee_data.csv → Final cleaned dataset after preprocessing.

🚀 How to Run

Clone the repository:

git clone https://github.com/your-username/employee-data-analysis.git
cd employee-data-analysis


Install required libraries:

pip install pandas numpy matplotlib


Run the analysis script:

python data.py

🔎 Key Steps in Analysis
1. Data Cleaning

Converted numeric columns safely

Replaced NaN and Inf values

Fixed inconsistent labels (Department)

Filled missing values with mean/median/defaults

Removed duplicates

2. Filtering & Selection

High salary IT employees (Salary > 100,000)

Employees who joined after 2020

3. Grouping & Aggregation

Average salary per department

Employee distribution per city

Maximum experience per department

4. Visualization

Bar Chart: Average Salary by Department

Pie Chart: Employee distribution by City

Scatter Plot: Age vs. Salary

5. Advanced Analysis

New feature: Salary per Year of Experience

Top 5 employees by efficiency

📊 Example Insights

Sales and IT employees generally earn higher salaries.

Most employees are concentrated in major cities like Mumbai, Delhi, and Bangalore.

Efficiency metric highlights top performers by salary-to-experience ratio.

🔮 Future Improvements

Add outlier detection (remove unrealistic salary values).

Build interactive dashboards (Plotly, Power BI, Tableau).

Apply Machine Learning models (predict salaries, attrition risk).

⚡ This project is designed for practicing real-world messy dataset handling and learning data analysis workflows with Python.
