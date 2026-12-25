# Banking-Risk-Analytics
Banking Risk Analytics using Python, MySQL and Power BI

## Project Overview

Banking Risk Analytics is an end-to-end data analytics project developed using Python, MySQL, and Power BI.

The project analyses customer profiles, credit scores, loan portfolios, repayment performance, loan defaults, and transaction activities to identify potential banking risks and support data-driven decision-making.

**Note:** This project uses synthetic data created for educational and portfolio purposes. It does not contain actual customer or banking records.

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **Database:** MySQL
- **Data Visualization:** Microsoft Power BI
- **Data Transformation:** Power Query
- **Data Modelling & Calculations:** DAX
- **Version Control:** GitHub

## Dataset Description

The project contains five datasets:

| Dataset | Records | Description |
|---|---:|---|
| customers.csv | 3,000 | Customer demographic and account information |
| credit_score.csv | 3,000 | Credit scores and credit history |
| loans.csv | 4,200 | Loan applications and portfolio details |
| transactions.csv | 30,000 | Customer transaction records |
| loan_payments.csv | 25,200 | Loan repayment records |

**Total Records: 65,400**

## Project Workflow

1. Data exploration and inspection using Python.
2. Data cleaning and preprocessing.
3. Database creation and data import using MySQL.
4. SQL queries for business analysis.
5. Data modelling and transformation using Power BI.
6. DAX measures and calculated columns.
7. Interactive dashboard development.
8. Business insights and risk analysis.

## Power BI Dashboard Pages

### 1. Executive Risk Overview
- Total customers and loans.
- Total loan amount and outstanding balance.
- Loan default rate.
- Monthly loan portfolio trends.

### 2. Customer Risk Analysis
- Customer risk segmentation.
- Credit score distribution.
- Debt-to-income analysis.
- Customer demographic analysis.

### 3. Loan Portfolio Analysis
- Loan distribution by category.
- Loan status analysis.
- Loan amount and outstanding balance.
- Average interest rate analysis.

### 4. Default & Repayment Analysis
- Payment status distribution.
- Due amount versus paid amount.
- Repayment performance.
- Overdue payment monitoring.

### 5. Transaction & Fraud Risk Analysis
- Transaction status analysis.
- Transaction channel analysis.
- Transaction amount distribution.
- Rule-based suspicious transaction indicators.

### 6. Overall Banking Risk Dashboard
- Overall customer and loan risk overview.
- Portfolio default indicators.
- Repayment performance.
- Transaction monitoring.
- Management-level insights.

## Repository Structure

```text
Banking-Risk-Analytics/
│
├── Data/
│   ├── customers.csv
│   ├── credit_score.csv
│   ├── loans.csv
│   ├── transactions.csv
│   └── loan_payments.csv
│
├── Python/
│   └── Python notebooks and scripts
│
├── SQL/
│   └── MySQL scripts and analysis queries
│
├── PowerBI/
│   └── Banking_Risk_Analytics_Dashboard.pbix
│
├── Screenshots/
│   └── Power BI dashboard screenshots
│
└── README.md
```

## Key Business Analysis Areas

- Customer credit risk identification.
- Loan default and portfolio analysis.
- Repayment and overdue payment monitoring.
- Transaction channel and status analysis.
- Rule-based suspicious transaction monitoring.

## Important Methodology Notes

- Customer risk categories are based on demonstration rules using credit score, debt-to-income ratio, and previous default history. They are not official banking underwriting standards.
- Suspicious transactions are identified using a simple transaction-amount threshold. A flagged transaction does not confirm fraud.
- The repayment dataset contains six sampled instalments per loan, not a complete lifetime repayment schedule.
- Findings are intended for analytical demonstration, not actual credit or fraud decisions.

## Project Objective

The objective is to demonstrate practical skills in data analysis, SQL querying, data modelling, DAX calculations, dashboard development, and business reporting through an end-to-end banking analytics project.

## Author

**Surajit Das**

Data Analytics | MIS Reporting | Power BI | SQL | Advanced Excel

LinkedIn: [My LinkedIn Profile](https://linkedin.com/in/surajit93)
