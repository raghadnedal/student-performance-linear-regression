# Student Performance Linear Regression From Scratch

## Project Overview

This project implements Multiple Linear Regression from scratch using Python and NumPy.

The goal is to predict the **Performance Index** of students based on several features such as study hours, previous scores, sleep hours, extracurricular activities, and the number of sample question papers practiced.

Instead of using `sklearn` directly, the model was built manually to understand how Linear Regression works internally.

---

## Dataset

The dataset used in this project is `Student_Performance.csv`.

It contains 10,000 rows and 6 columns.

### Features

- Hours Studied
- Previous Scores
- Extracurricular Activities
- Sleep Hours
- Sample Question Papers Practiced

### Target

- Performance Index

---

## Problem Type

This is a **Regression** problem because the target variable is a continuous numerical value.

---

## What I Built From Scratch

In this project, I implemented:

- Weights
- Bias
- Prediction function
- Mean Squared Error loss function
- Gradient Descent
- Learning rate
- Training loop
- Evaluation metrics

---

## Project Steps

1. Load the dataset
2. Understand the columns
3. Check missing values
4. Encode categorical data
5. Split the data into training and testing sets
6. Scale the features
7. Convert data to NumPy arrays
8. Initialize weights and bias
9. Train the model using Gradient Descent
10. Plot the loss curve
11. Make predictions
12. Evaluate the model
13. Compare train and test performance
14. Visualize residuals
15. Plot actual vs predicted values

---

## Model Formula

For Multiple Linear Regression:

```text
y_pred = w1*x1 + w2*x2 + w3*x3 + w4*x4 + w5*x5 + b
