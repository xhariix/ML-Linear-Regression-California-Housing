🏠 California Housing Price Prediction (Linear Regression)

📌 Overview

This project implements a baseline Linear Regression model to predict Median House Value in California districts.
The complete workflow — EDA, feature selection, model training, evaluation, and interpretation — is implemented entirely inside a Jupyter Notebook.

This project focuses on correct ML methodology and interpretability, not over-optimization.

🎯 Problem Type

Regression

Target Variable: MedHouseValue (Median House Value)

📊 Dataset

Source: sklearn.datasets.fetch_california_housing

Each row represents a California district

Median values are used to reduce the effect of outliers

🔍 Exploratory Data Analysis (EDA)

All EDA steps were performed inside the notebook, including:

Dataset structure & data types

Missing value checks

Feature–target relationships

Correlation analysis

Visualization of key features

📌 Example visualization:

🧠 Feature Selection

Based on correlation analysis, the following features were selected for the baseline model:

MedInc — Median Income

AveRooms — Average number of rooms

HouseAge — Median house age

Target: MedHouseValue

⚙️ Model Pipeline (Notebook-Based)

The entire ML pipeline is implemented step-by-step in the notebook:

Train–test split (80/20)

Feature scaling using StandardScaler

Linear Regression model training

Evaluation using R² score

Model coefficient interpretation

Actual vs Predicted analysis

📈 Results

R² Score: ~0.50

The model captures general housing price trends but underestimates high-value houses due to dataset price capping and linear model limitations.

📌 Prediction performance:

🧪 Tools & Libraries

Python

NumPy

Pandas

Matplotlib

Scikit-learn

📌 Notes

All modeling and analysis are intentionally kept inside the notebook for clarity.

This project represents a baseline Linear Regression model.

Further model enhancements are outside the current scope.

✅ Project Status

✔ Completed baseline Linear Regression
✔ Proper EDA and evaluation