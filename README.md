# 📊 Student Performance & Risk Analysis

An end-to-end data analysis and machine learning project that evaluates student performance across **Math**, **Reading**, and **Writing**, identifies academically at-risk students, and uses **Logistic Regression** to predict academic risk.

---

## 🎯 Project Objectives

* **Performance Analysis:** Calculate individual student averages and class-wide subject statistics.
* **Risk Identification:** Flag academically at-risk students using rule-based NumPy boolean masking.
* **Impact Analysis:** Investigate the relationship between test preparation courses and academic risk.
* **Data Preprocessing:** Apply categorical encoding (binary & ordinal) and feature scaling (Min-Max & Z-Score).
* **Predictive Modeling:** Train and evaluate a Logistic Regression classifier to predict student risk and estimate risk probabilities.
* **Reporting & Output:** Communicate insights through visualizations and export an analysis-ready dataset.

---
## 🗃️Dataset

The dataset contains performance information for 1,000 students.

## 📁 Dataset Overview

The dataset contains academic and demographic records for **1,000 students** (`StudentsPerformance.csv`).

| Feature | Type | Description |
| :--- | :--- | :--- |
| `math score` | Numerical | Student's score in Mathematics (0–100) |
| `reading score` | Numerical | Student's score in Reading (0–100) |
| `writing score` | Numerical | Student's score in Writing (0–100) |
| `test preparation course` | Categorical | Completion status (`completed` or `none`) |
| `lunch` | Categorical | Lunch plan type (`standard` or `free/reduced`) |
| `parental level of education` | Categorical | Highest education level attained by parents |
| `gender` | Categorical | Student's gender |
| `race/ethnicity` | Categorical | Student's demographic group |

---
  ## 🔄 Project Workflow

```text
Data Exploration ──▶ Risk Definition ──▶ Feature Prep & Scaling ──▶ Train/Test Split ──▶ Logistic Regression ──▶ Evaluation & Inference
