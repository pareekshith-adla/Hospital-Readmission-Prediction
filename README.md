# 🏥 Predicting 30-Day Hospital Readmissions Using Machine Learning

<p align="left">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green?style=for-the-badge)
![SHAP](https://img.shields.io/badge/Explainable%20AI-SHAP-purple?style=for-the-badge)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-red?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter)

</p>

## 📁 Repository Structure

```text
Hospital-Readmission-Prediction/
│
├── Hospital_Readmission_Prediction.ipynb
├── README.md
├── requirements.txt
│
├── images/
│
└── docs/
    └── README.md
```
---

# ⭐ Project Highlights

- Developed an end-to-end machine learning pipeline to predict **30-day hospital readmissions**.
- Analyzed **101,766 diabetic inpatient encounters** collected from **130 U.S. hospitals**.
- Performed comprehensive exploratory data analysis and healthcare-specific feature engineering.
- Built and compared **Logistic Regression, Random Forest, XGBoost, and Balanced XGBoost** models.
- Applied **SHAP Explainability** to identify the most influential clinical risk factors.
- Estimated potential hospital cost savings through business impact simulations.
- Selected **Balanced XGBoost** as the final model for identifying high-risk patients.

---

# 📖 Project Overview

Hospital readmissions represent one of the largest cost drivers in modern healthcare. Predicting patients at high risk of readmission enables hospitals to intervene earlier, improve patient outcomes, and reduce avoidable healthcare expenditures.

This project develops a complete machine learning workflow for predicting whether diabetic patients will be readmitted within **30 days** using demographic information, clinical characteristics, laboratory procedures, medications, and healthcare utilization history.

The project combines:

- Healthcare Analytics
- Machine Learning
- Explainable AI
- Business Intelligence
- Healthcare Cost Optimization

---

# 🏥 Business Problem

Hospital readmissions negatively impact:

- Patient outcomes
- Hospital quality metrics
- CMS reimbursement
- Healthcare operating costs

Accurately identifying high-risk patients before discharge allows healthcare providers to implement targeted intervention programs and reduce preventable readmissions.

---

# 🎯 Project Objectives

- Explore clinical factors associated with readmissions
- Engineer predictive healthcare features
- Compare multiple machine learning models
- Improve prediction of minority (readmitted) patients
- Explain predictions using SHAP
- Estimate financial impact of reducing readmissions

---

# 📊 Dataset

### Source

Diabetes 130-US Hospitals Dataset

### Dataset Size

- **101,766** hospital encounters
- **130** U.S. hospitals
- Years **1999–2008**

The dataset contains:

- Patient demographics
- Diagnoses
- Medications
- Laboratory procedures
- Hospital utilization
- Admission & discharge information
- Readmission outcomes

---

# 🔍 Exploratory Data Analysis

The project investigates:

- Patient demographics
- Age distribution
- Gender distribution
- Race distribution
- Readmission rates
- Length of stay
- Prior inpatient visits
- Emergency visits
- Outpatient visits
- Medication usage
- Laboratory procedures
- Diabetes diagnosis patterns

Key findings show that greater healthcare utilization and increased disease complexity significantly increase readmission risk.

---

# ⚙️ Data Cleaning & Feature Engineering

Major preprocessing included:

- Missing value treatment
- Feature selection
- Categorical encoding
- Binary target creation
- Clinical feature engineering
- Healthcare utilization indicators
- Risk factor generation

Engineered features represent:

- Disease burden
- Hospital utilization
- Clinical complexity
- Medication intensity
- Prior healthcare history

---

# 🤖 Machine Learning Models

Models evaluated:

- Logistic Regression
- Random Forest
- XGBoost
- Balanced XGBoost

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Precision-Recall AUC

---

# 🏆 Final Model

## ✅ Balanced XGBoost

Balanced XGBoost delivered the strongest performance for this highly imbalanced healthcare prediction problem.

### Advantages

- Improved minority-class detection
- Better recall for high-risk patients
- Highest ROC-AUC
- Strong balance between precision and sensitivity

### Final ROC-AUC

**0.676**

Balanced XGBoost was selected because healthcare applications prioritize identifying at-risk patients rather than maximizing overall accuracy.

---

# 🧠 Explainable AI (SHAP)

Model interpretability was performed using **SHAP (SHapley Additive Explanations).**

The explainability analysis identified the most influential clinical predictors including:

- Previous inpatient visits
- Length of hospital stay
- Number of diagnoses
- Laboratory procedures
- Medication burden
- Healthcare utilization history

SHAP provides transparent explanations for each individual prediction, increasing clinician trust in the model.

---

# 💰 Business Impact Analysis

Beyond prediction accuracy, this project evaluates the business value of predictive analytics.

The notebook includes:

- Cost savings simulations
- Intervention scenarios
- Hospital-level savings estimates
- Executive recommendations

These analyses demonstrate how early identification of high-risk patients can improve both clinical outcomes and operational efficiency.

---

# 📈 Executive Dashboard

The project concludes with an executive dashboard summarizing:

- Patient demographics
- Readmission trends
- Healthcare utilization
- Clinical risk factors
- Model performance
- Estimated business impact

The dashboard is designed for healthcare executives and clinical decision-makers.

---

# 🚀 Technologies Used

| Category | Technologies |
|-----------|--------------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Explainability | SHAP |
| Environment | Jupyter Notebook |

---

# 📂 Repository Structure

```text
Hospital-Readmission-Prediction/
│
├── Healthcare_Readmission_and_Cost_Optimization_Analytics.ipynb
├── README.md
├── requirements.txt
│
├── images/
│
└── docs/
```

---

# ▶️ Running the Project

Clone the repository

```bash
git clone https://github.com/pareekshith-adla/Hospital-Readmission-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Healthcare_Readmission_and_Cost_Optimization_Analytics.ipynb
```

---

# 📷 Project Screenshots

*(Add screenshots after completing the repository)*

- 📊 Exploratory Data Analysis
- 📈 Readmission Distribution
- 🔥 Correlation Heatmap
- 🤖 Model Comparison
- 📉 ROC Curve
- 🎯 Confusion Matrix
- 🧠 SHAP Summary Plot
- 📊 Executive Dashboard

---

# 🔮 Future Improvements

- Deep Learning approaches
- Temporal patient modeling
- Real-time clinical risk scoring
- Survival analysis
- FHIR integration
- Interactive Power BI dashboard
- Hospital deployment pipeline

---

# 👨‍💻 Author

**Pareekshith Reddy Adla**

🎓 Master of Science in Data Science  
Maryville University

Healthcare Data Analytics • Machine Learning • Clinical AI • Healthcare Data Engineering

---

⭐ **If you found this project interesting, consider giving it a Star!**
