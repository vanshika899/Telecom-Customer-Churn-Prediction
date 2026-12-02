# Telecom Customer Churn Prediction System

A Data Mining and Warehousing mini-project that analyzes telecom customer data and applies machine learning classification algorithms to predict customer churn using WEKA.

## Project Overview

Customer churn occurs when customers discontinue the services provided by a company. Predicting customer churn helps telecom companies identify customers who may leave and take appropriate retention measures.

This project uses data mining techniques to analyze customer characteristics, service subscriptions, contract details, and billing information to classify customers into two categories:

- **Churn = Yes:** Customer has left the company.
- **Churn = No:** Customer has continued using the services.

## Objectives

- Analyze telecom customer data and identify patterns associated with customer churn.
- Perform data preprocessing and handle missing values.
- Explore important customer attributes using WEKA visualizations.
- Apply multiple classification algorithms.
- Compare model performance using standard evaluation metrics.
- Identify the most suitable model based on the prediction objective.

## Technology Used

| Component | Technology |
|---|---|
| Data Mining Tool | WEKA 3.8.7 |
| Classification | J48, Naive Bayes, Random Forest |
| Dataset | IBM Telco Customer Churn |
| Evaluation | 10-Fold Cross-Validation |
| Data Format | CSV / ARFF |

## Dataset Description

The dataset contains **7,043 customer records** and 21 original attributes.

It includes information about:

- Customer demographics
- Account and contract details
- Internet and phone services
- Customer tenure
- Monthly and total charges
- Customer churn status

The target attribute is `Churn`, with two possible values: `Yes` and `No`.

## Data Preprocessing

The following preprocessing operations were performed in WEKA:

1. Loaded the telecom customer dataset.
2. Removed the `customerID` attribute because it is a unique identifier.
3. Identified missing values in `TotalCharges`.
4. Applied the `ReplaceMissingValues` filter.
5. Selected `Churn` as the target class.

After preprocessing, the dataset contained 7,043 instances and 20 attributes.

## Exploratory Data Analysis

WEKA visualizations were used to explore:

- Churn distribution.
- Contract type distribution.
- Customer tenure.
- Monthly charges.

The dataset contained 5,174 non-churn customers and 1,869 churn customers.

## Classification Algorithms

Three classification algorithms were implemented and evaluated:

**1. J48 Decision Tree**

A decision-tree algorithm that generates interpretable classification rules based on customer attributes.

**2. Naive Bayes**

A probabilistic classification algorithm based on Bayes' theorem and conditional independence assumptions.

**3. Random Forest**

An ensemble learning algorithm that combines multiple decision trees to improve classification performance.

## Model Performance

All three models were evaluated using 10-fold cross-validation.

| Evaluation Metric | J48 | Naive Bayes | Random Forest |
|---|---:|---:|---:|
| Accuracy | 77.99% | 72.63% | 78.69% |
| Churn Precision | 60.6% | 49.0% | 62.8% |
| Churn Recall | 49.0% | 80.1% | 48.4% |
| Churn F-Measure | 54.1% | 60.8% | 54.7% |
| ROC Area | 0.758 | 0.819 | 0.820 |

## Results and Observations

- Random Forest achieved the highest overall classification accuracy of **78.69%**.
- Naive Bayes achieved the highest churn recall of **80.1%**.
- J48 provides interpretable decision-tree rules.
- Naive Bayes is particularly useful when identifying as many potential churn customers as possible is the priority.

The results demonstrate that accuracy alone is not sufficient to evaluate a classification model. Different evaluation metrics are important depending on the business objective.

## Repository Structure

```text
Telecom-Customer-Churn-Prediction/
│
├── Dataset/
│   ├── Telecom-Customer-Churn.csv
│   └── Processed Dataset.arff
│
├── screenshots/
│   ├── 01-Screenshot 1.png
│   ├── 02-Screenshot 2.png
│   ├── 03-Screenshot 3.png
│   ├── 04-Screenshot 4.png
│   ├── 05-Screenshot 5.png
│   ├── 06-Screenshot 6.png
│   ├── 07-Screenshot 7.png
│   └── 08-Screenshot 8.png
│   └── 09-Screenshot 9.png
│   └── 10-Screenshot 10.png
│   └── 11-Screenshot 11.png
│   └── 12-Screenshot 12.png
│   └── 13-Screenshot 13.png
│
├── report/
│   ├── Project-Report.docx
│   └── Project-Report.pdf
│
├── README.md
└── .gitignore
```

## How to Reproduce the Project

1. Install WEKA 3.8.7.
2. Download or open the dataset from the `dataset` directory.
3. Load the dataset in WEKA Explorer.
4. Perform the preprocessing operations described above.
5. Set `Churn` as the class attribute.
6. Navigate to the Classify tab.
7. Select J48, Naive Bayes, or Random Forest.
8. Choose 10-fold cross-validation.
9. Run the classifier and examine the evaluation results.

## Conclusion

This project demonstrates how data mining and machine learning classification techniques can be used to analyze telecom customer churn.

Random Forest achieved the highest overall accuracy, while Naive Bayes performed best in identifying customers who actually churned. The comparison highlights the importance of selecting evaluation metrics according to the intended application.

## Future Scope

- Apply feature selection to identify the most influential attributes.
- Experiment with different classifier parameters.
- Address class imbalance using suitable techniques.
- Explore additional classification algorithms.
- Develop a simple interface for customer churn prediction.

## Author

**Vanshika Kalra**

Master of Computer Applications (MCA)

Data Mining and Warehousing Mini-Project

---

*This project was developed for academic purposes as part of the Data Mining and Warehousing course.*