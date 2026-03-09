# Lifestyle Disease Prediction Web App

A multi-disease prediction system built with Python, Django, and Machine Learning. Predicts the risk of Lung Cancer, Brain Stroke, Chronic Kidney Disease (CKD), and Liver Disease from patient health data.

---

## About the Project

Lifestyle diseases are responsible for a majority of global deaths. Early detection can significantly improve outcomes. This project builds individual ML models for four diseases and integrates them into a single full-stack Django web application with risk score display and health recommendations.

---

## Tech Stack

- **Language:** Python
- **Framework:** Django
- **Machine Learning:** Scikit-learn, Pandas, NumPy
- **Feature Selection:** SelectKBest
- **Database:** MySQL
- **Models:** Logistic Regression, Random Forest, Decision Tree, KNN

---

## Diseases Covered

| Disease | Dataset | Key Features Used |
|---------|---------|------------------|
| Lung Cancer | cancer patient data sets.csv | Age, smoking, symptoms |
| Brain Stroke | brain_stroke_new.csv | BMI, glucose, hypertension |
| Chronic Kidney Disease (CKD) | CKD_Dataset.csv | Blood pressure, creatinine, albumin |
| Liver Disease | Liver_data.csv | Bilirubin, enzymes, proteins |

---

## How It Works

1. Patient data is entered through the Django web form
2. SelectKBest selects the most relevant features per disease
3. Trained ML model predicts disease risk
4. App displays a risk score with health recommendations

---

## Project Structure

```
Lifestyle-Disease-Prediction/
│
├── BRAIN STROKE/
│   ├── BRAIN_STROKE_ML_MODELS.ipynb
│   └── brain_stroke_new.csv
├── CKD/
│   ├── CKD_ML.ipynb
│   └── CKD_Dataset.csv
├── LIVER/
│   ├── LiverDisease_ML.ipynb
│   └── Liver_data.csv
└── LUNG CANCER/
    ├── LUNG CANCER.ipynb
    └── cancer patient data sets.csv
```

---

## Skills Demonstrated

- Multi-class and binary classification
- Feature selection using SelectKBest
- Model training and evaluation (accuracy, precision, recall)
- Full-stack Django web development
- MySQL database integration
- End-to-end ML pipeline development
