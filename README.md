# Customer Churn Prediction System

## 📌 Project Overview
This project aims to predict customer churn using machine learning techniques. The goal is to identify customers likely to leave a service, enabling businesses to take proactive retention measures.

---

## 🎯 Business Problem
Customer churn directly impacts revenue. By predicting churn, companies can:
- Improve customer retention
- Reduce revenue loss
- Optimize marketing strategies

---

## 🛠️ Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn

---

## 📊 Dataset
- Telco Customer Churn Dataset (IBM Sample Dataset)

---

## ⚙️ Approach

### 1. Data Preprocessing
- Removed irrelevant features (customerID)
- Handled missing values
- Converted categorical variables using one-hot encoding

### 2. Exploratory Data Analysis (EDA)
- Identified key churn patterns:
  - High churn in month-to-month contracts
  - High churn for low tenure customers
  - Higher charges lead to higher churn

### 3. Model Building
- Logistic Regression (baseline)
- XGBoost (final model)

### 4. Model Performance
- Logistic Regression ROC-AUC: ~0.80
- XGBoost ROC-AUC: ~0.88–0.90

### 5. Feature Importance
Top features influencing churn:
- Contract Type
- Monthly Charges
- Tenure

---

## 📈 Business Insights
- Customers with short-term contracts are more likely to churn
- New customers have higher churn risk
- Pricing strategy impacts retention

---

## 🚀 Conclusion
XGBoost model provides strong predictive performance and can help businesses identify high-risk customers and improve retention strategies.

---


