# ✈️ Flight Delay Prediction and Operational Analysis

## 📌 Overview
Flight delays significantly impact passenger experience and airline operations. This project analyzes historical flight data to identify delay patterns, predict disruptions, and generate actionable insights for operational improvement.

---

## 🎯 Objectives
- Identify key drivers of flight delays through data analysis  
- Build predictive models for delay occurrence and duration  
- Provide actionable recommendations for airline operations  

---

## 📊 Dataset
- ~179,000 flight records  
- Features include carrier, airport, month, year, and delay components  

---

## ⚙️ Methodology
- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Classification model to predict delay occurrence  
- Regression model to estimate delay duration  
- SMOTE applied to handle class imbalance  
- Custom **Operational Adjustability Index (OAI)** to prioritize controllable delays  

---

## 🤖 Model Performance

### Classification (Random Forest)
- F1 Score: **0.91**  
- ROC-AUC: **0.77**

### Regression (Random Forest Regressor)
- R² Score: **0.83**  
- MAE: **2739 mins**

---

## 🔍 Key Insights
- Carrier and late aircraft delays are the primary contributors  
- Seasonal patterns show higher delays during peak months  
- Certain carriers and airports consistently show higher delay rates  

---

## 📌 Recommendations
- Improve aircraft turnaround efficiency  
- Allocate additional resources during peak months  
- Use predictive models for proactive delay management  

---