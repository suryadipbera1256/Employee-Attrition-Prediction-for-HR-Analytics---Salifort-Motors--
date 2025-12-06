# 👥 Employee Attrition Prediction for HR Analytics – Salifort Motors  

Predictive modeling to forecast employee attrition and help organizations retain talent by identifying at-risk employees.

---

## 📖 Project Overview  

Employee turnover is a major challenge for businesses. High attrition causes loss of experience, increased hiring cost, and disruption of workflows.  
This project analyzes historical HR data to build classification models that predict whether an employee is likely to leave (attrite), thereby helping HR teams make proactive retention decisions.  

---

## 🎯 Objectives  

- Perform exploratory data analysis (EDA) on employee data to uncover patterns associated with attrition  
- Engineer meaningful features (e.g. job role, experience, compensation, work-life balance indicators) for predictive modeling  
- Train and evaluate multiple machine learning models for attrition prediction  
- Compare model performance using metrics: **Accuracy, Precision, Recall, F1-score, ROC-AUC**  
- Analyze overfitting via train/test performance gap and learning curves  
- Provide recommendations on features most strongly associated with attrition risk  

---

## 🗂 Dataset  

- Contains employee data from Salifort Motors — demographics, job role, compensation, experience, satisfaction, etc.  
- Target label: `Attrition` (binary — Yes / No)  
- Data preprocessing done: missing value handling, categorical encoding, normalization / scaling, outlier removal  

---

## 🧪 Methodology & Workflow  

1. **Data Cleaning & Preprocessing**  
   - Handle missing values, correct data types  
   - Encode categorical variables (OneHot / Label encoding)  
   - Normalize / scale numeric fields  
   - Remove or treat outliers  

2. **Exploratory Data Analysis (EDA)**  
   - Analyze distributions, correlations, attrition rates across features  
   - Visualize relationships (e.g. salary vs attrition, job role vs attrition)  

3. **Feature Engineering**  
   - Derive new features if applicable (e.g. years in company, role_seniority, work_life_balance_score)  
   - Drop highly correlated or irrelevant features  

4. **Model Training & Selection**  
   - Tried multiple classification algorithms (e.g. Logistic Regression, Random Forest, XGBoost — adjust as per your code)  
   - Use stratified train/test split (e.g. 80/20)  
   - Perform hyper-parameter tuning (GridSearch / RandomSearch) if implemented  

5. **Evaluation & Overfitting Check**  
   - Evaluate using Accuracy, Precision, Recall, F1-score, ROC-AUC  
   - Compare train vs test metrics to assess overfitting  
   - Plot learning curves or validation curves if available  

6. **Insights & Feature Importance Analysis**  
   - Determine which features contribute most to attrition prediction  
   - Provide actionable insights for HR (e.g. job level, satisfaction, overtime, salary, tenure)  

---

## 📊 Model Performance & Metrics  

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | Notes |
|-------|----------|-----------|--------|----------|---------|-------|
| *Baseline / First Model* | e.g. 86% | 0.84 | 0.82 | 0.83 | 0.89 | Basic model as baseline |
| *Best Model (e.g. XGBoost / Random Forest)* | **≈ 90–95%** | **~0.90–0.93** | **~0.88–0.92** | **~0.89–0.91** | **~0.94–0.96** | Final tuned model showing good generalization |

> ⚠️ *Note:* Replace the example numbers above with the actual results from your experiments for accuracy and transparency.

---

## 💡 Key Findings & Business Value  

- Identified top predictors of attrition (e.g. salary, job satisfaction, work-life balance, tenure, job role)  
- Enabled early detection of employees at risk — giving HR teams time to intervene (raise, reassign, counselling)  
- Helps reduce turnover costs, improve retention, and maintain organizational stability  
- Demonstrates value of data-driven HR analytics in real-world corporate settings  
