# Banking Risk Analytics

### End-to-End Data Analytics Project Using Python, MySQL & Power BI

## Project Overview

Banking Risk Analytics is a data analytics project developed using Python, MySQL, and Microsoft Power BI.

The project focuses on analysing customer data, credit scores, loans, repayments, defaults, and transactions. The main goal is to identify possible banking risks and help make better business decisions.

This project covers data cleaning, data analysis, database management, SQL queries, data modelling, DAX calculations, and dashboard development.

**Note:** This project uses sample (synthetic) data for learning and portfolio purposes. It does not contain real customer or banking data.

---

## Project Objectives

- Analyse customer data and identify credit risks.
- Understand loan performance and outstanding balances.
- Analyse loan defaults and repayment records.
- Identify high-value transactions that may need further checking.
- Create interactive Power BI dashboards.
- Generate useful business insights from the data.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas & NumPy | Data handling and transformation |
| Matplotlib & Seaborn | Data visualisation |
| MySQL | Database management and SQL analysis |
| Microsoft Power BI | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and calculations |
| GitHub | Project storage and documentation |

---

## Dataset Description

This project contains five datasets:

| Dataset | Records | Description |
|---|---:|---|
| customers.csv | 3,000 | Customer information |
| credit_score.csv | 3,000 | Customer credit score details |
| loans.csv | 4,200 | Loan information |
| transactions.csv | 30,000 | Customer transaction records |
| loan_payments.csv | 25,200 | Loan repayment records |
| **Total** | **65,400** | **Total records** |

---

## Business Problems

This project aims to answer the following business questions:

1. **Customer Risk:** Which customers belong to Low, Medium, and High-risk categories?
2. **Loan Default:** Which loan categories have more default cases?
3. **Loan Portfolio:** What is the total loan amount and outstanding balance?
4. **Repayment Analysis:** How much loan amount has been paid, and how much is still due?
5. **Transaction Monitoring:** Which high-value transactions need further checking?
6. **Overall Banking Risk:** How can banks monitor customer, loan, repayment, and transaction risks in one dashboard?

---

## Project Workflow

1. Explore the datasets using Python.
2. Clean and prepare the data using Pandas.
3. Create a database and import data into MySQL.
4. Write SQL queries to analyse the data.
5. Clean and transform data using Power Query.
6. Create relationships between tables in Power BI.
7. Create DAX measures and calculated columns.
8. Build interactive Power BI dashboards.
9. Analyse the results and identify business insights.
10. Upload the project files to GitHub.

---

## Power BI Dashboard Pages

The Power BI report contains six dashboard pages.

### 1. Executive Risk Overview

- Total customers.
- Total loans.
- Total loan amount.
- Outstanding loan balance.
- Loan default rate.
- Monthly loan trends.

### 2. Customer Risk Analysis

- Customer risk categories.
- Credit score analysis.
- Debt-to-Income (DTI) analysis.
- Customer information.
- High-risk customer analysis.

### 3. Loan Portfolio Analysis

- Loan distribution by category.
- Loan status analysis.
- Loan amount analysis.
- Outstanding loan balance.
- Average interest rate.

### 4. Default & Repayment Analysis

- Payment status.
- Total paid amount.
- Total due amount.
- Repayment performance.
- Overdue payment analysis.
- Loan default analysis.

### 5. Transaction & Fraud Risk Analysis

- Transaction status.
- Transaction channel analysis.
- Transaction amount analysis.
- High-value transaction monitoring.
- Suspicious transaction indicators.

### 6. Overall Banking Risk Dashboard

- Customer risk overview.
- Loan portfolio overview.
- Loan default indicators.
- Repayment performance.
- Transaction risk monitoring.
- Overall banking risk summary.

---

## Key Business Insights

The project helps analyse the following areas:

1. **Customer Risk:** Understand how customers are divided into Low, Medium, and High-risk categories.
2. **Credit Risk:** Understand the relationship between credit scores, DTI ratios, and previous defaults.
3. **Loan Analysis:** Identify loan categories, outstanding balances, and default patterns.
4. **Repayment Analysis:** Understand paid amounts, due amounts, and overdue payments.
5. **Transaction Analysis:** Identify high-value transactions that need further checking.
6. **Overall Risk:** Monitor customer, loan, repayment, and transaction risks in one dashboard.

*Note: These are the main analysis areas of the project. Actual business findings with numbers and percentages will be added after checking the final dashboard results.*

---

## Key Analysis Areas

- Customer risk analysis.
- Credit score analysis.
- DTI ratio analysis.
- Loan portfolio analysis.
- Loan default analysis.
- Repayment and overdue payment analysis.
- Transaction analysis.
- Suspicious transaction monitoring.
- Overall banking risk reporting.

---

## Risk Calculation Rules

Customer risk categories are created using the following rules:

- **High Risk:** Credit Score below 580 OR DTI ratio of 0.60 or above OR previous default flag = 1.
- **Medium Risk:** Credit Score below 670 OR DTI ratio of 0.40 or above, if the customer does not meet the High Risk conditions.
- **Low Risk:** Customers who do not meet the High or Medium Risk conditions.

**Transaction Monitoring:**

- Transactions of ₹100,000 or above are flagged for further checking.
- A flagged transaction does not mean that fraud has actually happened.

**Other Notes:**

- The repayment dataset contains six sample instalments per loan, not the complete loan repayment history.
- These rules are used only for learning and project demonstration.
- They are not official banking rules or standards.
- The project should not be used for real loan approval or fraud decisions.

---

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
├── Python scripts/
│   └── Python notebooks and scripts
│
├── SQL queries and scripts/
│   └── MySQL scripts and analysis queries
│
├── Power BI Dashboard/
│   └── Banking_Risk_Analytics_Dashboard.pbix
│
├── Screenshots Of Dashboard/
│   └── Six Power BI dashboard screenshots
│
├── .gitignore
└── README.md
```

---

## Project Deliverables

- Python scripts for data cleaning and analysis.
- MySQL database and SQL queries.
- Power BI dashboard with six pages.
- Dashboard screenshots.
- Project documentation.

---

## Skills Demonstrated

- Python and Pandas.
- Data cleaning and data analysis.
- Exploratory Data Analysis (EDA).
- MySQL and SQL queries.
- Power Query and data transformation.
- Power BI data modelling.
- DAX measures and calculations.
- KPI development.
- Interactive dashboard creation.
- Business analysis and reporting.

---

## Author

**Surajit Das**

Data Analytics | MIS Reporting | Power BI | SQL | Advanced Excel

Location: Kalyani, Nadia, West Bengal, India

LinkedIn: [My LinkedIn Profile](https://www.linkedin.com/in/surajit93/)

GitHub: [Banking Risk Analytics Repository](https://github.com/Surajitdas93/Banking-Risk-Analytics)

---

*This project was created for learning, practical experience, and portfolio development.*
