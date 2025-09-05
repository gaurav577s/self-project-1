# self-project-1
Predictive Customer Analytics Pipeline
# End-to-End Customer Analytics Pipeline

## 📌 Project Goal
The objective of this project was to perform a complete **end-to-end analysis of a large e-commerce dataset**, starting with raw transactional data and ending with a **high-performing machine learning model**. The workflow demonstrates a full range of data skills — from advanced database querying and business intelligence analysis to predictive modeling — solving real-world business problems along the way.

---

## ⚙️ Phase 1: Data Cleaning & Advanced SQL Analysis
We worked with the **Online Retail II dataset** from UCI (~1 million raw transaction records). Using **DuckDB** inside **Google Colab**, we created a clean dataset and extracted key insights.

**Data Cleaning Steps (SQL):**
- Removed rows without `CustomerID`.
- Filtered out canceled orders and transactions with zero quantity/price.
- Converted date fields into proper timestamps.
- Created a clean working table: `retail_clean`.

**Advanced SQL Insights:**
- **RFM Analysis (Recency, Frequency, Monetary):**
  - Used **CTEs** to compute RFM values and segment customers by purchase behavior.
- **Cohort Retention Analysis:**
  - Built a **retention matrix** to track monthly customer return rates, measuring customer loyalty and long-term business health.

---

## 🤖 Phase 2: Baseline Machine Learning Model
We moved from descriptive analysis to predictive modeling with Python.

**Feature Engineering:**
- Computed RFM values for each customer using Pandas.

**Model:**
- Trained a **Random Forest Regressor** (scikit-learn) to predict customer Monetary Value based on Recency & Frequency.

**Results:**
- **R² ≈ 0.16** → Poor performance (expected).
- Diagnosis:
  - Features too simplistic.
  - Spending data heavily skewed, limiting model performance.

---

## 🚀 Phase 3: High-Performance Model
We engineered a stronger solution to address the baseline model’s shortcomings.

**Feature Engineering:**
- Created new features:
  - `AvgItemsPerOrder` → Measures bulk buying.
  - `ProductVariety` → Measures product diversity in orders.

**Handling Skewed Data:**
- Applied **logarithmic transformation** to Monetary Value to reduce skewness and improve learning.

**Model Upgrade:**
- Switched to **XGBoost (Gradient Boosting)** for superior predictive power.
- Debugged and solved `XGBoostError` caused by infinite values by adding a data-cleaning step.

**Results:**
- **R² = 0.56**, **RMSE ≈ 674**
- Compared RMSE with the dataset’s standard deviation → Confirmed substantial improvement over naive guessing.

---

## 🏆 Final Outcome & Key Achievements
✅ Cleaned and managed a **large-scale messy dataset** into a reliable analysis-ready form.  
✅ Performed **portfolio-grade SQL analyses** (RFM & Cohort Retention).  
✅ Built, debugged, and systematically **improved a machine learning pipeline**.  
✅ Demonstrated a **true end-to-end workflow**: Data Engineering → BI Analytics → Predictive Modeling.  
✅ Achieved **strong, defensible results** that reflect real-world data science practices.  

---

## 📂 Tech Stack
- **SQL (DuckDB)** for data cleaning & advanced querying.  
- **Python (Pandas, scikit-learn, XGBoost, Colab)** for modeling.  
- **Google Colab** for flexible and collaborative development.  

---
