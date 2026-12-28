# Logistic Regression – Customer Churn Prediction

## About the Project

This project implements Logistic Regression, a supervised Machine Learning algorithm used for classification.

The model predicts whether a customer is likely to leave a telecommunications service (Churn) or continue using it based on customer information and service-related features.

## Project Objective

The main objective is to build a classification model that identifies potential customer churn and evaluates its performance using standard classification metrics.

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains customer information such as:

- Customer demographics
- Account information
- Internet and phone services
- Contract details
- Monthly and total charges
- Customer churn status

**Target Variable:** Churn
- 0 – No Churn
- 1 – Churn

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Scikit-learn | Machine Learning |

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised learning algorithm used to predict categorical outcomes. In this project, it classifies customers into two categories: Churn and No Churn.

## Data Preprocessing

The following preprocessing techniques are applied:

1. Removal of unnecessary customer ID column.
2. Conversion of TotalCharges into numeric format.
3. Handling missing values using Simple Imputer.
4. Encoding categorical features using One-Hot Encoding.
5. Scaling numerical features using StandardScaler.
6. Splitting the dataset into training and testing sets.

## Model Evaluation

The model performance is evaluated using:

- **Accuracy:** Measures the overall percentage of correct predictions.
- **Precision:** Measures how many predicted churn cases are actually churn cases.
- **Recall:** Measures how many actual churn cases are correctly identified.

## Visualization

A bar chart is generated to display the predicted churn probabilities for the first 10 test records.

This visualization helps understand the model's confidence in identifying potential customer churn.

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Haripriyabaskar2008/ML-SKILLS.git
```

**2. Navigate to the project directory**

```bash
cd ML-SKILLS
cd "Logistic regression"
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib scikit-learn
```

**4. Run the Python program**

Open the project in VS Code or Jupyter Notebook and execute the Python file.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Logistic Regression.
- Performing data preprocessing.
- Handling numerical and categorical features.
- Applying One-Hot Encoding and Feature Scaling.
- Building classification models using Scikit-learn.
- Evaluating classification performance.
- Visualizing prediction probabilities.

## Author

**Hari Priya.B**

B.Sc. Computer Science with Artificial Intelligence

GitHub: [Haripriyabaskar2008](https://github.com/Haripriyabaskar2008)

---

*Part of my Machine Learning Skills development journey.*
