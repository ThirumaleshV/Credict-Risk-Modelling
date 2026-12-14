# 🏦 Lauki Finance – Credit Risk Modelling

## 📌 Project Overview

Lauki Finance – Credit Risk Modelling is a Machine Learning project designed to assess the creditworthiness of loan applicants by predicting their probability of default.

The project uses historical customer, loan, and credit bureau information to develop a Logistic Regression classification model.

Based on the applicant's financial information and credit history, the application predicts:

- **Default Probability:** Probability that a customer may default on their loan.
- **Credit Score:** A calculated credit score ranging from 300 to 900.
- **Credit Rating:** Classification of the applicant into Poor, Average, Good, or Excellent categories.

The trained model is integrated into an interactive Streamlit web application, allowing users to enter customer information and receive credit risk predictions.

---

## 🎯 Business Problem

Financial institutions face the challenge of identifying customers who are likely to default on their loans.

Approving loans for high-risk customers can increase financial losses, while rejecting creditworthy customers can result in missed business opportunities.

This project aims to build a machine learning solution that helps assess customer credit risk using historical financial and credit-related information.

## 🎯 Project Objectives

- Predict the probability of loan default.
- Identify important factors influencing credit risk.
- Handle class imbalance in the dataset.
- Improve model performance through hyperparameter optimization.
- Convert predicted default probabilities into credit scores.
- Deploy the trained model using Streamlit.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost |
| Imbalanced Data Handling | Imbalanced-learn |
| Hyperparameter Optimization | Optuna, RandomizedSearchCV |
| Model Persistence | Joblib |
| Web Application | Streamlit |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

---

## 📂 Dataset Description

The project uses three datasets:

1. **customers.csv** – Contains customer-related information.
2. **loans.csv** – Contains loan-related information.
3. **bureau_data.csv** – Contains credit bureau and credit history information.

The three datasets are merged using the common `cust_id` column to create a consolidated dataset for model development.

### Target Variable

`default`

- **0 – Non-Default:** Customer did not default on the loan.
- **1 – Default:** Customer defaulted on the loan.

---

## ⚙️ Project Workflow

The project follows a complete Machine Learning workflow.

### 1. Data Collection and Integration

- Load customer, loan, and bureau datasets.
- Merge datasets using `cust_id`.
- Understand the dataset structure and data types.

### 2. Data Cleaning

- Identify missing values.
- Handle missing data.
- Identify and handle outliers.
- Remove unwanted records based on business conditions.

### 3. Exploratory Data Analysis (EDA)

Perform exploratory data analysis to understand relationships between customer attributes and loan defaults.

Visualizations include:

- Distribution plots.
- Box plots.
- Count plots.
- Correlation heatmaps.
- Default distribution analysis.

### 4. Feature Engineering

Create additional features to improve the predictive capability of the model.

Important engineered features include:

- **Loan-to-Income Ratio (LTI):** Loan amount divided by customer income.
- **Delinquency Ratio:** Measures the customer's delinquency history.
- **Average DPD per Delinquency:** Measures the average number of days past due per delinquency.

### 5. Feature Selection

Apply different techniques to identify relevant features.

- Variance Inflation Factor (VIF) for multicollinearity analysis.
- Weight of Evidence (WOE).
- Information Value (IV).
- Correlation analysis.

### 6. Feature Encoding and Scaling

- Apply One-Hot Encoding to categorical variables.
- Use `drop_first=True` to avoid redundant dummy variables.
- Align training and testing feature columns.
- Apply MinMaxScaler to numerical features.
- Handle remaining missing values using SimpleImputer.

### 7. Handling Class Imbalance

Experiment with different approaches to handle imbalanced target classes.

- Random Undersampling.
- SMOTE-Tomek.

### 8. Model Development

Experiment with multiple classification algorithms.

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Baseline and final classification model |
| Random Forest | Tree-based classification |
| XGBoost | Gradient boosting classification |

### 9. Hyperparameter Optimization

Use different optimization techniques to improve model performance.

- RandomizedSearchCV.
- Optuna.

The optimization process focuses on improving the F1-score through cross-validation.

### 10. Model Evaluation

Evaluate the model using different classification and credit risk evaluation metrics.

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- Gini Coefficient.
- KS Statistic.
- Decile Analysis.
- Rank Ordering.

### 11. Credit Score Calculation

Convert the predicted default probability into a credit score between 300 and 900.

The calculation is based on the non-default probability.

**Credit Score Formula:**

`Credit Score = 300 + (1 - Default Probability) × 600`

| Credit Score | Rating |
|---|---|
| 300 – 499 | Poor |
| 500 – 649 | Average |
| 650 – 749 | Good |
| 750 – 900 | Excellent |

### 12. Model Deployment

- Save the trained Logistic Regression model.
- Save the fitted MinMaxScaler and feature information.
- Load the saved model using Joblib.
- Build an interactive Streamlit application.
- Accept customer information through input fields.
- Display default probability, credit score, and credit rating.

---

## 📊 Model Performance

The model evaluation notebook reports the following results:

| Evaluation Metric | Result |
|---|---:|
| ROC-AUC | 0.98 |
| Gini Coefficient | 0.96 |

These results indicate strong discrimination between default and non-default customers on the evaluated test dataset.

Other evaluation techniques include classification reports, decile analysis, rank ordering, and KS statistics.

---

## 📁 Project Structure

```text
Credit-Risk-Modelling/
│
├── Dataset/
│   ├── customers.csv
│   ├── loans.csv
│   └── bureau_data.csv
│
├── artifacts/
│   └── model_data.joblib
│
├── app/
│   ├── main.py
│   └── prediction_helper.py
│
├── credict_risk_model.ipynb
│
├── requirements.txt
│
└── README.md
```

*Note: Update this structure if your actual GitHub folder organization differs.*

---

# 🚀 Installation and Setup

Follow these instructions to run the project on your local machine.

## Prerequisites

Make sure you have installed:

- Python 3.10 or later.
- Git.
- Visual Studio Code or any Python IDE.

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git https://github.com/ThirumaleshV/Credict-Risk-Modelling.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Credit-Risk-Modelling
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Streamlit Application

```bash
streamlit run app/main.py
```

The application will open in your default browser.

If it does not open automatically, use the local URL displayed in your terminal.

---

## 🌐 Live Application

**Streamlit Deployment:** 

[Add your deployed Streamlit application URL here]

---

## 💻 Application Features

The Streamlit application provides the following input fields:

| Input | Description |
|---|---|
| Age | Customer's age |
| Income | Annual customer income |
| Loan Amount | Requested loan amount |
| Loan Tenure | Loan repayment duration in months |
| Average DPD | Average days past due |
| Delinquency Ratio | Customer delinquency ratio |
| Credit Utilization Ratio | Credit utilization percentage |
| Open Loan Accounts | Number of active loan accounts |
| Residence Type | Owned, Rented, or Mortgage |
| Loan Purpose | Education, Home, Auto, or Personal |
| Loan Type | Secured or Unsecured |

After entering the information, click **Calculate Risk** to generate the prediction.

The application displays:

1. Default Probability.
2. Credit Score.
3. Credit Rating.

---

## 🔮 Future Improvements

Potential improvements for this project include:

- Implement additional machine learning algorithms.
- Improve feature selection and model optimization.
- Introduce model explainability using SHAP.
- Develop a model monitoring system.
- Improve the Streamlit application interface.
- Implement an API using FastAPI.
- Add automated model retraining.

---

## 👨‍💻 Author

**Thirumalesh V**

MSc Data Science and Analytics  
Garden City University

**GitHub:** [ThirumaleshV](https://github.com/ThirumaleshV)

---

## ⚠️ Disclaimer

This project is developed for educational and learning purposes as part of Machine Learning practice.

The predictions and credit scores generated by this application are experimental and should not be used as the sole basis for actual financial or lending decisions.