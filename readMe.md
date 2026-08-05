# Spaceship Titanic Survival Prediction

## Overview

This repository contains an end-to-end machine learning solution for Kaggle's **Spaceship Titanic** competition. The objective is to predict whether passengers were transported to an alternate dimension after the spaceship encountered a spacetime anomaly.

The project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model development, evaluation, and Kaggle submission.

---

## Problem Statement

The Spaceship Titanic dataset contains demographic information, travel details, cabin assignments, and onboard spending records for passengers aboard an interstellar spacecraft.

The goal is to build a binary classification model that predicts whether a passenger was **Transported** (`True`) or **Not Transported** (`False`).

---

## Dataset

The dataset includes the following information:

- Passenger ID
- Home Planet
- CryoSleep Status
- Cabin Information
- Destination
- Age
- VIP Status
- Room Service Expenses
- Food Court Expenses
- Shopping Mall Expenses
- Spa Expenses
- VR Deck Expenses

Target Variable:

- `Transported`

---

## Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value Analysis
4. Feature Engineering
5. Data Preprocessing
6. Model Training
7. Cross Validation
8. Model Evaluation
9. Kaggle Submission

---

## Feature Engineering

The following features were engineered to improve model performance:

- Cabin decomposition into Deck, Cabin Number, and Side
- Passenger Group extraction
- Group Size calculation
- Total passenger spending
- CryoSleep consistency handling
- HomePlanet missing value imputation
- Cabin feature extraction

---

## Models Evaluated

- Random Forest Classifier
- Extra Trees Classifier
- CatBoost Classifier

The final submission was generated using **CatBoost** with engineered features and stratified cross-validation.

---

## Results

| Model | Public Kaggle Score |
|-------|--------------------:|
| Random Forest | 0.79167 |
| CatBoost | **0.80780** |
**Public Leaderboard Rank:** **175**

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Repository Structure

```
spaceship-titanic-prediction/
│
├── notebooks/
│   └── Spaceship_Titanic.ipynb
│
├── submissions/
│   └── submission.csv
│
├── images/
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/spaceship-titanic-prediction.git

cd spaceship-titanic-prediction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Download the competition dataset from Kaggle and place the files in the project directory before running the notebook.

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
notebooks/Spaceship_Titanic.ipynb
```

Run all cells to reproduce the results and generate a submission file.

---

## Future Improvements

Potential enhancements include:

- Hyperparameter optimization using Optuna
- SHAP-based model explainability
- LightGBM and XGBoost comparison
- Model ensembling
- Automated training pipeline
- Experiment tracking with MLflow

---

## Competition

Kaggle Competition:

https://www.kaggle.com/competitions/spaceship-titanic

---

## License

This project is released under the MIT License.
