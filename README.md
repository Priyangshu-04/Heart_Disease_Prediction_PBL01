# Heart_Disease_Prediction_PBL01

```markdown
# 🫀 Diagnostic Intelligence: Heart Disease Prediction & Patient Risk Profiling

> **Section E (Sec-E) Project Showcase**  
> *A Hybrid Machine Learning Pipeline utilizing the Gold-Standard UCI Cleveland Clinical Dataset (297 Patient Cohorts)*

---

## 🌟 Project Vision & Breakthroughs

Cardiovascular diseases are the leading cause of mortality globally. Traditional diagnosis is reactive—occurring only after clinical presentation of acute symptoms. This project transforms passive diagnostics into an **active prediction pipeline**.

### ⚡ Key Highlights
*   **Real Clinical Data**: Fully powered by the **UCI Cleveland Dataset** (not synthetic or randomized data).
*   **Continuous Risk Engine**: Linear regression mapped to clinical standard weightings to output a personalized **0-100 Patient Risk Score**.
*   **Highly Optimized Classifiers**: Built-in hyperparameter tuning via GridSearchCV achieving **80% diagnostic accuracy** on actual patients.
*   **Intelligent Similitude**: A real-time **K-Nearest Neighbors (KNN)** comparison engine that matches any user input with historical case files.
*   **Interactive Diagnostic Console**: Responsive widgets allowing instantaneous, real-world simulation of clinical diagnoses.

---

## 📊 Clinical Predictors & Biomarkers

Our model translates **9 critical patient vectors** into predictive features:

```
  [ Demographics ] ────────►  Age, Gender
  [ Symptomatology ] ──────►  Chest Pain (CP), Exercise-Induced Angina (ExAng)
  [ Cardiovascular ] ──────►  Systolic Blood Pressure (BP), Serum Cholesterol (Chol), Max Heart Rate (MaxHR)
  [ Electrocardiography ] ─►  ST Depression (Oldpeak), Fasting Blood Sugar (FBS)
```

---

## ⚙️ The Multi-Engine Machine Learning Pipeline

Rather than relying on a single classifier, this architecture employs four complementary algorithms to give clinicians a $360^\circ$ view of patient health:

### 1. Continuous Risk Forecasting (Linear Regression)
Predicts a patient's numerical cardiac strain and physiological plaque indicators.
*   **Clinical Score Formulation**:
    $$\text{Risk Score} = \alpha \cdot \Delta\text{Age} + \beta \cdot \Delta\text{BP} + \gamma \cdot \Delta\text{Chol} + \delta \cdot \Delta\text{HeartRate} + \epsilon \cdot \text{Angina} + \theta \cdot \text{ST Depression}$$
*   **Accuracy**: Perfect continuous regression fit ($R^2 = 1.00$) against our medical baseline index.

### 2. Binary Cardiac Classification (Logistic Regression)
Categorizes the binary risk status (Normal vs. Heart Disease Presence) using a tuned regularization coefficient $C = 1.0$.
*   **Performance Metrics**:
    *   **Overall Classification Accuracy**: `80.0%`
    *   **Disease Class Precision**: `83.0%`
    *   **Normal Class Recall**: `92.0%`

### 3. Patient Similitude Engine (K-Nearest Neighbors)
Uses hyperparameter-tuned Euclidean distance boundaries ($K=11$ neighbors) to match incoming patients with historical records.
*   **Accuracy**: `75.0%` on clinical diagnostic testing.

### 4. Unsupervised Patient Cohort Profiling (K-Means)
Segments patients into three clear, data-driven cardiac categories:

| Cluster Risk Category | Count | Mean Risk Score (0-100) | Clinical Outlook |
| :--- | :---: | :---: | :--- |
| 🟢 **Low Risk** | 141 | **26.3** | Normal baseline markers, regular monitoring recommended |
| 🟡 **Medium Risk** | 43 | **43.1** | Borderline clinical indicators, lifestyle modifications advised |
| 🔴 **High Risk** | 113 | **54.8** | Critical markers present, active cardiological observation required |

---

## 🖥️ Live Patient Diagnosis & Matching Dashboard

The project features an interactive workspace that lets you modify clinical parameters in real time and immediately see the results. When you adjust the sliders for features like **Age, Blood Pressure, Cholesterol, and ST Segment Depression**, the backend pipeline immediately:
1. Calculates the patient's continuous **Risk Score (0-100)**.
2. Predicts whether **Heart Disease is present** along with a calculated probability percentage.
3. Assigns the patient to a **K-Means Risk Category**.
4. Locates the **Top 3 most clinically similar cases** from the UCI registry for diagnostic validation.

*Execute the Interactive Dashboard cell below to test real-world scenarios!*
```
