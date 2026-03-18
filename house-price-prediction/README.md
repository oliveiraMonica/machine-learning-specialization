![Python](https://img.shields.io/badge/Python-3.10-blue)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Computing-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-red)

# 🏠 House Price Prediction using Linear Regression

##  Objective

This project implements a simple **Linear Regression model from scratch** to predict house prices based on their size.

The goal is to understand the fundamentals of machine learning, including how models learn relationships between variables.

---

## 📊 Dataset

The dataset consists of two training examples:

| Size (1000 sqft) | Price (1000s USD) |
| ---------------- | ----------------- |
| 1.0              | 300               |
| 2.0              | 500               |

* Size is measured in **1000 square feet**
* Price is measured in **thousands of dollars**

---

## Problem Statement

The objective is to learn the relationship between house size and price, and use this relationship to predict prices for new houses.

---

## 🤖  Model

The linear regression model is defined as:

f(x) = w * x + b

Where:

* **w** → weight (slope of the line)
* **b** → bias (intercept)

---

## Approach

The project follows these steps:

1. Data preparation using NumPy
2. Data inspection and validation
3. Data visualization using Matplotlib
4. Model definition
5. Prediction computation
6. Model evaluation

---

##  Model Evaluation

Initial parameters (`w = 100`, `b = 100`) were used to understand model behavior.

The model did not fit the data well, indicating that parameter tuning is required to improve predictions.

---

## 📊 Visualization

The model predictions were compared against actual data using plots:

* 🔵 Blue line → Model predictions
* ❌ Red crosses → Actual data

This helps visually evaluate how well the model fits the data.

---

## Key Learnings

* Understanding of linear regression fundamentals
* Importance of parameter selection (w and b)
* How to visualize and evaluate model performance
* Building ML logic from scratch without libraries

---

## 📚 Source

This project is inspired by the [Machine Learning Specialization by Andrew Ng](https://www.coursera.org/specializations/machine-learning-introduction), with original implementation and improvements.

---
##  Next Steps

* Optimize parameters (w and b)
* Implement cost function
* Automate training process
* Expand dataset
* Deploy model as an API

---

## ‍👩🏼‍💻 Author

**Oliveira Mônica**

* 💻 Software Developer transitioning into AI/ML
* ☕ Passionate about code and coffee
