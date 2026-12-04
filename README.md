# Diabetes Prediction Using Logistic Regression

## Project Overview

This project demonstrates a basic Machine Learning implementation for diabetes prediction using the Logistic Regression algorithm.

An existing Logistic Regression model was implemented using a diabetes dataset as part of college learning activities.

## Objective

To understand how Logistic Regression can be applied to a binary classification problem using patient-related numerical features and to evaluate its predictions.

## Dataset Information

- Dataset file: `diabetes.csv`
- Total records: 768
- Total columns: 9
- Input features: 8
- Target column: `Outcome`

### Input Features

1. Pregnancies
2. Glucose
3. BloodPressure
4. SkinThickness
5. Insulin
6. BMI
7. DiabetesPedigreeFunction
8. Age

The target column `Outcome` represents the two classes:
- 0 – No diabetes
- 1 – Diabetes

Dataset source: Add the original dataset source or attribution here.

## Machine Learning Model

**Algorithm:** Logistic Regression

The implementation uses Scikit-learn's LogisticRegression model for binary classification.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Implementation Steps

1. Imported the required Python libraries.
2. Loaded the diabetes dataset.
3. Explored the dataset and checked its dimensions.
4. Checked for missing values.
5. Examined the distribution of target classes.
6. Separated input features and target variable.
7. Split the data into training and testing sets (70:30).
8. Implemented and trained the Logistic Regression model.
9. Generated predictions on training and testing data.
10. Evaluated the model using classification metrics.
11. Visualized the confusion matrix and ROC curve.

## Results

The saved notebook reports the following test-set results:

This is an educational Machine Learning implementation. It is not a medical diagnostic tool and should not be used to diagnose diabetes or make healthcare decisions.# Diabetes-Prediction-Logistic-Regression
