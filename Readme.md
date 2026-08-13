# Diabetes Classification using Machine Learning

This project implements and compares multiple machine learning classification algorithms for predicting diabetes based on patient health-related features.

## Dataset Features

The dataset contains the following input features:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

Target variable:

* `Outcome`

  * `0` = Non-Diabetic
  * `1` = Diabetic

## Data Preprocessing

The following preprocessing steps were performed:

* Checked the dataset for missing and invalid values.
* Identified features where zero values are not medically meaningful.
* Replaced invalid zero values appropriately.
* Handled missing values using KNN Imputation.
* Split the dataset into training and testing sets.
* Applied feature scaling using MinMaxScaler.
* The scaler was fitted only on the training data and then applied to the testing data to avoid data leakage.

## Machine Learning Models

Three classification algorithms were implemented:

### 1. Logistic Regression

Used as a baseline binary classification model.

### 2. K-Nearest Neighbors (KNN)

Used to classify patients based on similarity with neighboring observations.

### 3. Gaussian Naive Bayes

Used as a probabilistic classification model.

## Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

A comparison DataFrame was created to compare the performance of all three models.

## Evaluation Consideration

For diabetes prediction, correctly detecting patients who actually have diabetes is particularly important.

A False Negative occurs when:

* The patient actually has diabetes.
* The model predicts that the patient does not have diabetes.

Therefore, Recall is an important evaluation metric for this classification problem.

## Current Project Status

Completed:

* Data preprocessing
* Missing-value handling
* KNN Imputation
* Train-test split
* Feature scaling
* Logistic Regression
* KNN Classification
* Gaussian Naive Bayes
* Predictions
* Confusion Matrix
* Accuracy
* Precision
* Recall
* F1 Score
* Model comparison table

## Planned Improvements

Future versions of this project may include:

* Comparison of TP, TN, FP and FN across models
* KNN hyperparameter tuning
* Cross-validation
* Additional classification algorithms
* Better model comparison and final model selection
* Model serialization
* FastAPI prediction endpoint
* Frontend application
* Docker containerization
* Deployment

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

## Purpose

The main objective of this project is to understand the complete machine learning classification workflow, including preprocessing, model training, prediction and evaluation using appropriate classification metrics.

This project will continue to be improved as additional machine learning, API, deployment and MLOps concepts are learned.
