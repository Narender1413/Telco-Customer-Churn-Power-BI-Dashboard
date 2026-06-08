Project Structure
Telco-Customer-Churn-Dashboard/
│
├── Data/
│   └── Telco_Customer_Churn.csv
│
├── Dashboard/
│   └── Telco_Customer_Churn.pbix
│
├── Images/
│   ├── Dashboard_Page1.png
│   ├── Dashboard_Page2.png
│   ├── Dashboard_Page3.png
│   └── Dashboard_Page4.png
│
├── README.md
│
└── Documentation/
    └── Project_Report.pdf
    project workflow
    Data Collection
      ↓
Data Cleaning
      ↓
Data Transformation
      ↓
Exploratory Data Analysis
      ↓
Power BI Dashboard Development
      ↓
Business Insights Generation
      ↓
Strategic Recommendations

# 📊 Telco Customer Churn Analysis Dashboard

![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Churn%20Prediction-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

# 📖 Project Overview

This project focuses on analyzing customer churn behavior in a telecommunications company using Power BI.

The dashboard provides actionable insights into customer demographics, service subscriptions, contract types, payment methods, and churn risk factors to help businesses improve customer retention strategies.

---

# 🎯 Business Problem

Customer churn is one of the biggest challenges for telecom companies.

The objective of this project is to:

- Identify customers likely to churn
- Discover key churn drivers
- Analyze customer demographics
- Evaluate service usage patterns
- Measure revenue impact
- Recommend retention strategies

---

# 📊 Dataset Information

| Feature | Description |
|----------|------------|
| CustomerID | Unique Customer ID |
| Gender | Male / Female |
| SeniorCitizen | Senior Citizen Status |
| Partner | Has Partner |
| Dependents | Has Dependents |
| Tenure | Customer Lifetime (Months) |
| PhoneService | Phone Subscription |
| InternetService | DSL / Fiber Optic / No Internet |
| OnlineSecurity | Security Service |
| TechSupport | Technical Support |
| Contract | Contract Type |
| PaymentMethod | Payment Method |
| MonthlyCharges | Monthly Bill Amount |
| TotalCharges | Total Revenue Generated |
| Churn | Customer Left or Stayed |

---

# 📈 Dashboard Pages

## 👥 Page 1: Customer Demographics Analysis

### KPIs

- Total Customers: 7,043
- Churned Customers: 1,869
- Churn Rate: 26.54%
- Average Monthly Charges: $64.76
- Average Tenure: 32.37 Months

### Visualizations

- Customer Distribution by Gender
- Senior Citizen Churn Analysis
- Customer Tenure Distribution
- Churn Rate by Tenure Segment
- Monthly Charges vs Tenure
- Contract Churn Funnel

### Key Findings

✅ Senior citizens have higher churn risk

✅ New customers churn more frequently

✅ Month-to-Month customers show highest churn

---

## 📡 Page 2: Service & Internet Analysis

### Visualizations

- Internet Service vs Churn
- Phone Service Distribution
- Streaming Services Analysis
- Online Security Impact
- Tech Support Impact
- Add-On Service Analysis

### Key Findings

✅ Fiber Optic users have highest churn rate (41.9%)

✅ Customers without Online Security churn nearly 3x more

✅ Tech Support significantly improves retention

✅ Customers with partners and dependents churn less

---

## 💳 Page 3: Contract & Payment Analysis

### Visualizations

- Contract Type Analysis
- Payment Method Analysis
- Revenue Contribution
- Paperless Billing Analysis
- Monthly Charges Comparison

### Key Findings

| Contract Type | Churn Rate |
|---------------|-----------|
| Month-to-Month | 42.7% |
| One Year | 11.3% |
| Two Year | 2.8% |

✅ Electronic Check customers have highest churn

✅ Long-term contracts generate higher customer lifetime value

---

## 🎯 Page 4: Churn Prediction & Key Drivers

### Visualizations

- Revenue Loss Analysis
- Risk Matrix
- Churn Driver Analysis
- Customer Segmentation
- Retention Opportunity Analysis

### Key Findings

- Total Revenue: $16.06 Million
- Revenue Lost Due To Churn: $2.86 Million

### Highest Risk Segment

- Fiber Optic Users
- Month-to-Month Contracts
- Electronic Check Customers
- No Online Security

---

# 🔍 Exploratory Data Analysis (EDA)

Performed detailed analysis on:

### Data Cleaning

- Removed missing values
- Corrected data types
- Handled null Total Charges
- Created calculated measures

### Feature Analysis

- Customer Demographics
- Service Usage
- Billing Behavior
- Revenue Analysis
- Churn Segmentation

---

# 📊 Key Business Insights

### High-Risk Customers

🔴 Month-to-Month Contract Holders

🔴 Fiber Optic Customers

🔴 Electronic Check Users

🔴 Customers Without Online Security

🔴 Customers Without Tech Support

🔴 New Customers (0–12 Months)

---

### Low-Risk Customers

🟢 Two-Year Contract Customers

🟢 Long-Term Customers

🟢 Auto-Payment Users

🟢 Customers With Tech Support

🟢 Customers With Online Security

---

# 💡 Business Recommendations

### Retention Strategies

1. Promote Long-Term Contracts
2. Offer Loyalty Discounts
3. Encourage Auto Payments
4. Bundle Online Security Services
5. Improve Customer Onboarding
6. Target Fiber Optic Customer Retention
7. Increase Tech Support Adoption

### Expected Results

✅ Reduce Churn Rate

✅ Increase Customer Lifetime Value

✅ Improve Customer Satisfaction

✅ Increase Revenue Retention

---

# 🛠️ Tools & Technologies

| Tool | Purpose |
|--------|---------|
| Power BI | Dashboard Development |
| Power Query | Data Transformation |
| DAX | KPI Calculations |
| Excel | Data Source |
| Python | Data Analysis |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Visualization |
| Machine Learning | Churn Prediction |

---

# 📌 Project Workflow

```text
Data Collection
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Power BI Dashboard Design
        ↓
Business Insights
        ↓
Recommendations
```

# 📈 Project Results

| Metric | Value |
|----------|---------|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Churn Rate | 26.54% |
| Total Revenue | $16.06M |
| Revenue Lost | $2.86M |

---

# 🚀 Future Enhancements

- Churn Prediction Machine Learning Model
- Customer Segmentation using Clustering
- Explainable AI (SHAP)
- Real-Time Dashboard Integration
- Automated Retention Recommendations

---

# 👨‍💻 Author

## K. Narender

🎓 B.Tech – Artificial Intelligence & Machine Learning

📧 Email: narenderkasam1314@gmail.com

📱 Mobile: +91 6300338713

💼 LinkedIn: www.linkedin.com/in/kasam-narender

🐙 GitHub: https://github.com/Narender1314

---

## ⭐ If you found this project useful, please give it a Star!
