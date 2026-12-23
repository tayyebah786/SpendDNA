# SpendDNA – Personal Finance Analysis

## Overview
SpendDNA is a Python-based personal finance analysis project that explores bank transaction data to understand spending patterns, vendor activity, monthly cash flow, and unusual transactions.

The project uses Python fundamentals, Pandas, NumPy, and Matplotlib to transform transaction data into meaningful financial insights.

## Objectives
- Clean and organise transaction data.
- Identify vendors from transaction descriptions.
- Categorise transactions.
- Analyse income and expenses.
- Understand monthly spending patterns.
- Explore spending behaviour by time of day.
- Detect unusual spending transactions.
- Generate a final financial dashboard.

## Features

1. **Data Ingestion & Cleaning** – Import, inspect, and clean transaction data.
2. **Vendor Extractor** – Identify vendors from transaction descriptions.
3. **Category Tagger** – Assign categories to transactions.
4. **Spending Overview** – Calculate key financial statistics.
5. **Monthly Spending Trends** – Explore spending patterns over time.
6. **Time-of-Day Analysis** – Analyse transactions across different time periods.
7. **Spending Anomaly Detection** – Identify statistically unusual transactions using the IQR method.
8. **Monthly Trend Analysis** – Compare monthly income, expenses, and net cash flow.
9. **Final Financial Dashboard & Insights** – Present charts and key findings.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Jupyter Notebook

## Dataset
The project analyses bank transaction data covering January to June 2024.

The dataset contains transaction dates, descriptions, amounts, balances, transaction types, and other relevant fields.

**Note:** The original private banking dataset is not included in this public repository.

## Project Results

- Total transactions analysed: 1,310
- Total income: ₹5,09,774
- Total debit outflows: ₹16,78,901
- Overall net cash flow: -₹11,69,127
- Highest spending month: March 2024
- Lowest spending month: February 2024
- Unusual transactions identified: 159

*Note: Debit outflows may include transfers and investments, so they should not automatically be interpreted as consumption expenses. Anomalies are statistical outliers, not evidence of fraud.*

## Project Screenshots

### Spending Overview
![Spending Overview](Screenshots/spending_overview.png)

### Category Analysis
![Category Analysis](Screenshots/category_analysis.png)

### Monthly Trends
![Monthly Trends](Screenshots/monthly_trends.png)

### Time-of-Day Analysis
![Time Analysis](Screenshots/time_analysis.png)

### Anomaly Detection
![Anomaly Detection](Screenshots/anomaly_detection.png)

### Final Dashboard
![Final Dashboard](Screenshots/final_dashboard.png)

## How to Run
1. Download `SpendDNA_TayyebahKhan.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook.
4. Upload your own transaction dataset when prompted by the notebook.
5. Run all cells.

## Learning Outcomes
- Practical Python data analysis.
- Data cleaning and preprocessing.
- String operations and vendor extraction.
- Data categorisation.
- Exploratory data analysis.
- Statistical anomaly detection.
- Data visualisation.
- Financial data interpretation.

## Author
Created as a personal Python data analysis project.
