# Loan Approval Prediction

## 📌 Project Overview

This project focuses on analyzing applicant information and predicting whether a loan application will be approved or rejected using Machine Learning.

The project belongs to the **Finance** domain and follows a complete data science workflow including data exploration, data preprocessing, feature engineering, visualization, model training, model evaluation, and prediction.

## 🎯 Objective

The main objective is to build Machine Learning classification models that can predict loan approval based on applicant demographic, financial, credit history, and property information.

## 📊 Dataset

The dataset contains **614 applicant records** and **13 original columns**.

Important features include:

* Gender
* Married
* Dependents
* Education
* Self_Employed
* ApplicantIncome
* CoapplicantIncome
* LoanAmount
* Loan_Amount_Term
* Credit_History
* Property_Area
* Loan_Status

`Loan_Status` is the target variable.

## 🔎 Exploratory Data Analysis

The project performs several exploratory analyses, including:

* Dataset structure and information
* Descriptive statistics
* Missing-value analysis
* Loan approval distribution
* Gender distribution
* Education vs loan approval
* Credit history vs loan approval
* Property area vs loan approval
* Applicant income distribution
* Applicant income vs loan approval
* Loan amount distribution
* Applicant income vs loan amount
* Correlation analysis and heatmap

## 🛠️ Data Preprocessing

The following preprocessing steps were performed:

1. Duplicate-value checking
2. Duplicate removal
3. Missing-value handling
4. Median imputation for numerical variables
5. Mode imputation for categorical variables
6. Feature encoding using `LabelEncoder`

## ⚙️ Feature Engineering

Two additional features were created:

### Total Income

```text
TotalIncome = ApplicantIncome + CoapplicantIncome
```

### Income Loan Ratio

```text
IncomeLoanRatio = TotalIncome / LoanAmount
```

These features were used to provide additional information about the applicant's financial position.

## 🤖 Machine Learning Models

Three classification models were trained and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

The dataset was divided into:

* 80% training data
* 20% testing data

A stratified train-test split with `random_state=42` was used.

## 📈 Model Evaluation

The project evaluates the models using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

Feature importance was also analyzed using the Random Forest model.

## 🔮 Prediction

The notebook includes a sample applicant and uses the trained model to predict whether the applicant's loan application will be:

* **APPROVED**
* **REJECTED**

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook / Google Colab

## 📁 Project Structure

```text
Loan-Approval-Prediction/
│
├── Real_World_Data_Project.ipynb
├── train_u6lujuX_CVtuZ9i.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 How to Run

Clone the repository:

```bash
git clone https://github.com/iamsayansikder008/loan-approval-prediction.git
```

Move into the project directory:

```bash
cd loan-approval-prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
Real_World_Data_Project.ipynb
```

## 👨‍💻 Author

**Sayan Sikder**

GitHub: `iamsayansikder008`
