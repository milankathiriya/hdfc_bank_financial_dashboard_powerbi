# 🏦 HDFC Bank Analytics Dashboard | Power BI Project

## 📌 Project Overview
This Power BI project simulates an enterprise-grade banking analytics solution for HDFC Bank. The dashboard provides a unified view of deposit performance, loan portfolio analysis, and branch-level performance monitoring through an interactive multi-page reporting experience.

The solution follows a Star Schema Data Model and enables business users to analyze banking KPIs across regions, zones, branches, products, and time periods.

---

# 🎯 Business Objectives

- Monitor Deposit Achievement against Targets
- Analyze Loan Portfolio Performance
- Track EMI Collections and Outstanding Balances
- Evaluate Branch-Level Performance
- Identify Top Performing Regions and Products
- Enable Data-Driven Banking Decisions

---

# 🗂 Dataset Structure

## Dimension Tables

### DimDate
- Date
- DateKey
- Day
- Month
- MonthName
- Quarter

### DimAccount
- AccountID
- BranchID
- CustomerName
- ProductCode

### DimProduct
- ProductCode
- ProductName

### DimBranch
- BranchID
- BranchName
- City
- Region
- Zone

---

## Fact Tables

### FactTransactions
Contains banking transaction information:

- TransactionID
- AccountID
- BranchID
- DateKey
- ProductCode
- TransactionType
- Amount

### FactLoanRepayments
Contains loan repayment details:

- RepaymentID
- AccountID
- BranchID
- DateKey
- ProductCode
- EMIAmount
- OutstandingBalance

### BranchDepositTargets
Contains branch-wise deposit targets used for performance tracking.

---

# ⭐ Data Model

The project uses a Star Schema model:

- Central Fact Tables:
  - FactTransactions
  - FactLoanRepayments

- Connected Dimensions:
  - DimDate
  - DimAccount
  - DimProduct
  - DimBranch

Benefits:

✅ Faster Report Performance  
✅ Simplified DAX Calculations  
✅ Better Scalability  
✅ Enterprise Reporting Standards

---

# 📊 Dashboard Pages

## 1️⃣ Deposits vs Targets Dashboard

### KPIs
- Total Deposits
- Deposit Target
- Achievement %
- Total Deposit Count

### Visuals
- Deposit KPI Cards
- Product-wise Deposit Distribution
- Monthly Deposit Trend
- Geographic Deposit Map
- Dynamic Key Insights

### Business Value
Track deposit growth and target achievement across branches and regions.

---

## 2️⃣ Loan Portfolio Dashboard

### KPIs
- Total Loan Book
- Active Loans
- EMI Collection
- Booked Loan %

### Visuals
- Loan Portfolio Treemap
- Outstanding Loan Trend
- Loan Exposure Map
- Key Insights Panel

### Business Value
Monitor loan growth, product performance, and outstanding balances.

---

## 3️⃣ Branch Performance Dashboard

### KPIs
- Total Branches
- Total Transactions
- Average Loan Amount
- Best Performing Zone

### Visuals
- Transaction Trend Analysis
- Transaction Type Distribution
- Branch Performance Scorecard
- Geographic Branch Network Map

### Business Value
Measure branch productivity and operational efficiency.

---

# 📈 Key Metrics

## Deposit Metrics
- Total Deposits
- Deposit Target
- Deposit Achievement %
- Deposit Count

## Loan Metrics
- Total Loan Book
- EMI Collection
- Outstanding Balance
- Active Loans

## Branch Metrics
- Total Transactions
- Average Loan Amount
- Best Performing Zone
- Regional Performance

---

# 🎛 Interactive Features

### Filters / Slicers
- Financial Year
- Quarter
- Month
- Region
- Zone
- Branch
- Product Type

### User Experience Features
- Cross Filtering
- Drill Down Analysis
- Dynamic KPI Updates
- Geographic Mapping
- Interactive Navigation Menu

---

# 🛠 Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Modeling
- Star Schema Design
- Interactive Visualizations

---

# 🚀 Skills Demonstrated

- Data Modeling
- Power Query Transformations
- Banking KPI Analysis
- Dashboard Design
- Business Intelligence Reporting
- Geographic Analytics
- Data Storytelling

---

# 📷 Dashboard & Data Model Preview

### Data Model
![Data Model](screenshots/ss_model_view.png)

### Deposits vs Targets Dashboard
- Deposit Achievement Tracking
- Product-wise Deposit Analysis
- Geographic Deposit Distribution
![Deposits Dashboard](screenshots/ss_page_1.png)

### Loan Portfolio Dashboard
- Loan Book Monitoring
- EMI Collection Analysis
- Loan Exposure Mapping
![Loan Dashboard](screenshots/ss_page_2.png)

### Branch Performance Dashboard
- Branch Scorecards
- Transaction Analytics
- Regional Performance Monitoring
![Branch Dashboard](screenshots/ss_page_3.png)

---

# 🏆 Project Highlights

✔ Multi-Page Banking Analytics Solution  
✔ Star Schema Data Model  
✔ Interactive Slicers & Navigation  
✔ KPI Driven Dashboard Design  
✔ Banking Domain Use Case  
✔ Executive-Level Reporting Experience  

---

## 👨‍💻 Author

**Milan Kathiriya**

Power BI | Data Analytics | Business Intelligence

