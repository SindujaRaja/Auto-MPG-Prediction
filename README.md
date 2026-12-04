# 🚗 Auto Fuel Efficiency Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting vehicle fuel efficiency using Machine Learning regression algorithms.

The objective is to analyze different vehicle characteristics and develop predictive models to estimate fuel efficiency based on multiple input features.

Nine regression approaches were implemented and compared to identify the best-performing model.

## 🎯 Problem Statement

Fuel efficiency is an important factor in evaluating vehicle performance.

This project uses historical vehicle data to predict fuel efficiency based on engine specifications, vehicle weight, acceleration and other characteristics.

## 📂 Dataset Information

- Dataset: Auto Fuel Efficiency Dataset
- Total Records: 398
- Total Features: 9
- Target Variable: `fuel_efficiency`

### Input Features

- Cylinders
- Displacement
- Engine Power
- Weight
- Acceleration
- Model Year
- Origin

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

1. Data Loading and Inspection
2. Exploratory Data Analysis (EDA)
3. Missing Value Investigation
4. Duplicate Value Detection
5. Statistical Analysis
6. Correlation Analysis
7. Outlier Detection using IQR
8. Feature Selection
9. Train-Test Split
10. Feature Scaling
11. Model Training
12. Hyperparameter Tuning
13. Model Evaluation and Comparison

## 🤖 Machine Learning Algorithms

The following regression approaches were implemented:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. K-Nearest Neighbors (KNN) Regressor
5. Support Vector Regression (SVR)
6. Decision Tree Regressor
7. Random Forest Regressor
8. AdaBoost Regressor
9. Gradient Boosting Regressor

### Hyperparameter Optimization

GridSearchCV with 5-fold cross-validation was used to tune model hyperparameters.

## 📊 Model Evaluation

The models were evaluated using:

- R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

### Model Comparison

The following values are reported in the notebook's model comparison table:

| Model | Testing R² | Testing RMSE |
|---|---:|---:|
| SVR (Tuned) | 0.9189 | 2.0878 |
| Random Forest | 0.9149 | 2.1394 |
| KNN (Tuned) | 0.9013 | 2.3036 |
| Gradient Boosting | 0.9000 | 2.3190 |
| AdaBoost (Tuned) | 0.8856 | 2.4802 |
| Decision Tree (Tuned) | 0.8564 | 2.7791 |
| Linear Regression (Tuned) | 0.8475 | 2.8632 |
| Ridge Regression (Tuned) | 0.8473 | 2.8649 |
| Lasso Regression (Tuned) | 0.8440 | 2.8960 |

**Best reported model:** Tuned Support Vector Regression (SVR)

- Testing R² Score: 0.9189
- Testing RMSE: 2.0878

*Note: Results are taken from the notebook's comparison table and should be validated against the individual model evaluation outputs.*

## 📁 Project Structure

```text
Auto-MPG-Prediction/
│
├── Auto_Fuel_Efficiency_Prediction.ipynb
├── Autofuel_efficiency.csv
├── README.md
└── requirements.txt
```

## ⚙️ Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/SindujaRaja/Auto-MPG-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Auto-MPG-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells.

## 🎓 Key Learnings

- Performed exploratory data analysis on vehicle datasets.
- Applied data cleaning and preprocessing techniques.
- Implemented multiple regression algorithms.
- Used feature scaling and hyperparameter optimization.
- Evaluated and compared machine learning model performance.
- Identified the best-performing model based on evaluation metrics.

## 👩‍💻 Author

**Sinduja Raja**

GitHub: [SindujaRaja](https://github.com/SindujaRaja)