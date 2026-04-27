# Loan Risk Analysis & Default Prediction

## 📊 Overview

This project explores a loan dataset to analyze patterns in borrower behavior and predict whether a loan will be fully paid or not.

The workflow includes:

* Exploratory Data Analysis (EDA)
* Data preprocessing (handling categorical variables)
* Model training using Decision Tree and Random Forest classifiers
* Model evaluation and comparison

---

## 📁 Dataset Features

The dataset contains financial and behavioral attributes such as:

* FICO score
* Interest rate
* Debt-to-income ratio (DTI)
* Revolving balance and utilization
* Loan purpose (categorical)
* Credit policy status
* Loan repayment outcome (`not.fully.paid`)

---

## 📊 Exploratory Data Analysis

Key visualizations include:

* FICO score distributions by repayment status
* Loan purpose count plots
* Relationship between FICO score and interest rate
* Trend comparisons using regression plots

---

## ⚙️ Data Preprocessing

* Converted categorical feature (`purpose`) into numerical format using one-hot encoding
* Split data into training and testing sets (70/30 split)

---

## 🌳 Models Used

### Decision Tree

* Captures patterns in both classes
* Lower overall accuracy
* Better at detecting minority class (loan defaults)

### Random Forest

* Higher overall accuracy
* Strong performance on majority class
* Poor detection of minority class (defaults)

---

## 📈 Results

### Decision Tree

* Accuracy: ~73%
* More balanced predictions across classes

### Random Forest

* Accuracy: ~85%
* Very low recall for `not.fully.paid` (minority class)

---

## ⚠️ Key Insight

Although the Random Forest achieved higher accuracy, it failed to effectively identify loans that were not fully paid.

This highlights:

* Class imbalance in the dataset
* The limitation of accuracy as a sole evaluation metric

---

## 🧠 Conclusion

Model performance depends on the objective:

* If accuracy is the goal → Random Forest performs better
* If detecting risky loans is important → Decision Tree is more useful

Future improvements could include:

* Handling class imbalance (resampling or class weighting)
* Using alternative evaluation metrics

---

## 🛠️ Technologies Used

* Python
* Pandas
* Seaborn / Matplotlib
* Scikit-learn

---

## 📌 Author

Fatimah Al-Maqhawi
