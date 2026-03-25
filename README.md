# 🎯 Student Dropout Risk Prediction ML System
### YHills Edutech Pvt Ltd — Data Science Internship (Jul 2024 – Aug 2024)

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-orange?style=flat&logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat&logo=pandas)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=flat)
![Internship](https://img.shields.io/badge/YHills%20Edutech-Internship-purple?style=flat)

---

## 🚀 Problem Statement

Student dropout is a major challenge in EdTech platforms, leading to reduced course completion rates, revenue loss, and poor user engagement.

This project builds a **machine learning system** to predict student dropout probability based on engagement behavior — enabling early intervention and retention strategies.

---

## 🎯 Objective

- Predict student dropout using classification models
- Identify key drivers of disengagement
- Generate actionable risk scores for intervention

---

## 🧠 ML System Pipeline

```
Raw Data → Data Cleaning → EDA → Feature Engineering → Model Training → Evaluation → Risk Scoring → Business Action
```

---

## 📊 Dataset

| Property         | Detail                          |
|------------------|---------------------------------|
| Records          | 2,500 students                  |
| Features         | 19                              |
| Target Variable  | `dropped_out` (1=Dropout, 0=Completed) |
| Domain           | EdTech                          |

---

## 🔍 Key Insights (EDA)

- Dropout rate ~ **84%** → severe class imbalance
- **Top predictors:**
  - Engagement Score
  - Login Frequency
  - Assignment Completion Rate
- **Critical pattern:** Students with **< 2 logins/week** and **< 30% progress by Week 3** show the highest dropout risk

---

## ⚙️ Feature Engineering

Created a composite **Engagement Score** to capture overall student activity:

```python
engagement_score = (
    (login_days_per_week / 7 * 30) +
    (videos_watched_pct * 0.25) +
    (assignment_completion_rate * 0.25) +
    (quiz_score_avg * 0.20)
)
```

---

## 🤖 Model Training & Evaluation

### Models Used
- Logistic Regression
- Random Forest
- Gradient Boosting

### Approach
- Stratified Train-Test Split
- 5-Fold Cross Validation
- Metrics: ROC-AUC, Precision, Recall

---

## 📈 Results

| Model               | Accuracy | ROC-AUC  |
|---------------------|----------|----------|
| Logistic Regression | 84.2%    | **0.75** |
| Random Forest       | 84.4%    | 0.72     |
| Gradient Boosting   | 83.6%    | 0.70     |

**👉 Selected Model: Logistic Regression** (best ROC-AUC + interpretability)

### 🎯 Why ROC-AUC?
Accuracy is misleading due to class imbalance (~84% dropout). ROC-AUC measures the model's ability to distinguish between dropout and non-dropout students — making it a more reliable evaluation metric.

---

## 🚨 Risk Scoring System

| Risk Level | Probability  | Action                          |
|------------|--------------|---------------------------------|
| 🔴 High    | ≥ 0.70       | Immediate mentor intervention   |
| 🟡 Medium  | 0.40 – 0.69  | Email reminders & nudges        |
| 🟢 Low     | < 0.40       | Normal engagement               |

---

## 💡 Business Impact

- Early identification of high-risk students
- Improved retention strategy via data-driven decisions
- Actionable intervention planning for academic teams
- Potential increase in overall course completion rates

---

## ⚙️ ML Engineering Highlights

- Built an end-to-end ML pipeline from raw data to risk scoring
- Applied feature engineering & model optimization techniques
- Used stratified cross-validation for reliable performance estimation
- Generated probability-based predictions suitable for decision systems

---

## 🚀 Future Improvements (Production Roadmap)

- [ ] Deploy model via **FastAPI** REST endpoint
- [ ] Build interactive UI using **Streamlit**
- [ ] Containerize application with **Docker**
- [ ] Track experiments with **MLflow**
- [ ] Deploy on **AWS** (EC2 / S3)

---

## 📁 Project Structure

```
yhills-student-dropout-prediction-ml-system/
│
├── data/                  # Raw and processed datasets
├── notebooks/             # EDA and model development notebooks
├── src/                   # Source code (pipeline, features, model)
├── models/                # Saved model artifacts
├── outputs/               # Risk scores, evaluation reports
└── README.md
```

---

## 🛠️ Tech Stack

| Category        | Tools                              |
|-----------------|------------------------------------|
| Language        | Python 3.10                        |
| Data Processing | Pandas, NumPy                      |
| ML Framework    | Scikit-learn                       |
| Visualization   | Matplotlib, Seaborn                |
| Task Type       | Binary Classification              |

---

## 📌 Internship Context

Completed as part of the **Data Science Internship at YHills Edutech Pvt Ltd** (Jul 2024 – Aug 2024)
✔ Verified via **Wipro DICE**

---

## 👤 Author

**Ajaya Kumar Pradhan**
*Data Analyst | Machine Learning Enthusiast*

> *"Turning student behavior data into actionable intelligence using Machine Learning."*
