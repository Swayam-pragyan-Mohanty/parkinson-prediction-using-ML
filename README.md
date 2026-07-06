# Parkinson's Disease Prediction using Machine Learning 🧠

This repository contains an end-to-end Machine Learning pipeline designed to predict the early onset of Parkinson's Disease. By analyzing clinical and biomedical voice measurements, the model distinguishes healthy individuals from those with Parkinson's with high precision.

## 📌 Project Overview
Parkinson's disease is a progressive nervous system disorder that affects movement. Early detection is critical for effective management, but traditional clinical diagnosis can be time-consuming. This project leverages classification algorithms to automate detection using non-invasive features, specifically targeting vocal degradation (dysphonia) which is often an early indicator of the condition.

## 📊 Dataset
The project utilizes the **Parkinson's Dataset** (commonly sourced from the UCI Machine Learning Repository). 
* **Total Samples:** 195 instances
* **Features:** 22 biomedical voice measurements (including fundamental frequency variations, jitter, shimmer, and noise-to-harmonic ratios).
* **Target Variable:** `status` (0 for healthy, 1 for Parkinson's Disease).

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3.x
* **Data Handling:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost (Optional: LightGBM)

## 🚀 Features
* **Exploratory Data Analysis (EDA):** Feature distribution plots, correlation heatmaps, and outlier detection.
* **Data Preprocessing:** Handled class imbalance using SMOTE (if applicable), feature scaling using `StandardScaler`, and train-test splits.
* **Model Training:** Implemented and compared multiple classifiers:
  * Support Vector Machines (SVM)
  * Random Forest Classifier
  * Logistic Regression
  * XGBoost Classifier
* **Hyperparameter Tuning:** Optimized models using `GridSearchCV` / `RandomizedSearchCV`.

## 📈 Results & Performance
The models were evaluated based on Accuracy, Precision, Recall, and F1-Score to ensure minimal false negatives.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Support Vector Machine | [0.XX] | [0.XX] | [0.XX] | [0.XX] |
| Random Forest | [0.XX] | [0.XX] | [0.XX] | [0.XX] |
| **XGBoost (Best)** | **[0.XX]** | **[0.XX]** | **[0.XX]** | **[0.XX]** |

*Note: Replace the bracketed values with your actual model results.*

## ⚙️ Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/parkinson-prediction-ml.git](https://github.com/your-username/parkinson-prediction-ml.git)
   cd parkinson-prediction-ml# Parkinson's Disease Prediction using Machine Learning 🧠

This repository contains an end-to-end Machine Learning pipeline designed to predict the early onset of Parkinson's Disease. By analyzing clinical and biomedical voice measurements, the model distinguishes healthy individuals from those with Parkinson's with high precision.

## 📌 Project Overview
Parkinson's disease is a progressive nervous system disorder that affects movement. Early detection is critical for effective management, but traditional clinical diagnosis can be time-consuming. This project leverages classification algorithms to automate detection using non-invasive features, specifically targeting vocal degradation (dysphonia) which is often an early indicator of the condition.

## 📊 Dataset
The project utilizes the **Parkinson's Dataset** (commonly sourced from the UCI Machine Learning Repository). 
* **Total Samples:** 195 instances
* **Features:** 22 biomedical voice measurements (including fundamental frequency variations, jitter, shimmer, and noise-to-harmonic ratios).
* **Target Variable:** `status` (0 for healthy, 1 for Parkinson's Disease).

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3.x
* **Data Handling:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost (Optional: LightGBM)

## 🚀 Features
* **Exploratory Data Analysis (EDA):** Feature distribution plots, correlation heatmaps, and outlier detection.
* **Data Preprocessing:** Handled class imbalance using SMOTE (if applicable), feature scaling using `StandardScaler`, and train-test splits.
* **Model Training:** Implemented and compared multiple classifiers:
  * Support Vector Machines (SVM)
  * Random Forest Classifier
  * Logistic Regression
  * XGBoost Classifier
* **Hyperparameter Tuning:** Optimized models using `GridSearchCV` / `RandomizedSearchCV`.

## 📈 Results & Performance
The models were evaluated based on Accuracy, Precision, Recall, and F1-Score to ensure minimal false negatives.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Support Vector Machine | [0.XX] | [0.XX] | [0.XX] | [0.XX] |
| Random Forest | [0.XX] | [0.XX] | [0.XX] | [0.XX] |
| **XGBoost (Best)** | **[0.XX]** | **[0.XX]** | **[0.XX]** | **[0.XX]** |

*Note: Replace the bracketed values with your actual model results.*

## ⚙️ Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/parkinson-prediction-ml.git](https://github.com/your-username/parkinson-prediction-ml.git)
   cd parkinson-prediction-ml