# Customer Analytics and Exploratory Data Analysis

## 1. Project Overview

This project focuses on analyzing customer demographic and financial data using Python. The main objective is to understand customer patterns related to age, income, credit scores, credit utilization, loan balances, debt-to-income ratio, and payment behaviour.

The project uses Pandas, NumPy, and Matplotlib to perform data cleaning, exploratory data analysis, statistical analysis, and data visualization.

## 2. Project Objectives

- Analyze customer demographic information.
- Understand customer income distribution.
- Study credit score and credit utilization patterns.
- Analyze loan balances and debt-to-income ratios.
- Examine monthly payment behaviour.
- Identify customer delinquency patterns.
- Generate meaningful business insights.

## 3. Dataset Description

The project uses a customer financial dataset containing:

- Total Records: 500 customers
- Total Columns: 19

### Important Dataset Attributes

| Attribute | Description |
|---|---|
| Customer_ID | Unique customer identification |
| Age | Customer age |
| Income | Annual customer income |
| Credit_Score | Customer credit score |
| Credit_Utilization | Credit utilization ratio |
| Missed_Payments | Number of missed payments |
| Delinquent_Account | Delinquency status |
| Loan_Balance | Outstanding loan balance |
| Debt_to_Income_Ratio | Debt compared to income |
| Employment_Status | Customer employment status |
| Account_Tenure | Account duration |
| Credit_Card_Type | Type of credit card |
| Location | Customer location |
| Month_1 to Month_6 | Monthly payment behaviour |

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- VS Code

## 5. Project Workflow

1. Data Inspection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Customer Data Visualization
5. Statistical Analysis
6. Customer Segmentation
7. Business Insights and Conclusions

## 6. Data Cleaning Techniques

- Inspected dataset structure and data types.
- Checked missing values.
- Checked duplicate records.
- Handled missing values where required.
- Created a cleaned dataset.
- Saved the cleaned data as a CSV file.

## 7. Statistical Analysis

The following statistical measures were calculated:

- Mean
- Median
- Minimum
- Maximum
- Standard deviation
- Percentage distribution
- Customer group counts
- Correlation analysis

Customer segmentation was also performed based on age and income.

## 8. Data Visualization

Matplotlib was used to generate visualizations for understanding customer patterns.

The visualizations include:

- Customer age distribution
- Income distribution
- Credit score distribution
- Credit utilization
- Loan balance analysis
- Customer employment status
- Monthly payment behaviour
- Customer delinquency
- Income vs Credit Score
- Financial correlation matrix

## 9. Business Insights

Add the actual findings from the analysis performed in the Jupyter notebooks.

Examples of areas analyzed:

- Customer demographic distribution.
- Differences between high-income and low-income groups.
- Credit score patterns.
- Monthly late and missed payment behaviour.
- Customer delinquency patterns.
- Relationships between financial attributes.

## 10. Project Structure

```text
Customer_Analytics_and_EDA/
│
├── data/
│   ├── customer_financial.xlsx
│   ├── cleaned_customer_data.csv
│   └── customer_analysis_results.csv
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_customer_visualization.ipynb
│   └── 05_data_analysis.ipynb
│
├── outputs/
│   ├── charts/
│   └── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 11. Conclusion

This project demonstrates the use of Python libraries for customer financial data analysis. Through data cleaning, exploratory analysis, statistical calculations, and visualizations, the project helps identify customer patterns and understand financial behaviour.

The analysis provides useful insights into customer demographics, income, credit scores, payment behaviour, and delinquency.
## 12. Project Visualizations

### Customer Income Distribution

![Income Distribution](outputs/charts/income_distribution.png)