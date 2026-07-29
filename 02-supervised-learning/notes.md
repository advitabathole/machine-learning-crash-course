# Supervised Learning

## What is Supervised Learning?
Supervised learning is a type of machine learning where the model learns from **labeled data** (data with the correct answers) to make predictions on new, unseen data.

Examples:
- Predicting house prices
- Spam email detection
- Weather forecasting
- Disease diagnosis

---

# Core Concepts

## 1. Data
Data is the information used to train a machine learning model.

Examples:
- Images
- Text
- Numbers
- Audio

A dataset consists of many **examples**.

---

## 2. Example
An example is one individual data point (similar to one row in a spreadsheet).

Example:

| Temperature | Humidity | Rainfall |
|------------|----------|----------|
| 80°F | 70% | Yes |

This single row is one example.

---

## 3. Features
Features are the input variables the model uses to make predictions.

Examples:
- Temperature
- Humidity
- Wind speed
- House size

Features = Inputs (X)

---

## 4. Label
The label is the correct answer the model is trying to predict.

Examples:
- House price
- Spam / Not Spam
- Rainfall amount

Label = Output (Y)

---

## 5. Labeled vs Unlabeled Data

### Labeled Data
Contains:
- Features
- Correct label

Used for training.

### Unlabeled Data
Contains:
- Features only

The trained model predicts the missing label.

---

# Good Dataset Characteristics

A good dataset should have:

- Large number of examples
- High diversity
- Relevant features

Large datasets alone are not enough if they lack diversity.

Example:

❌ 100 years of July weather only

✅ Multiple years covering every season

---

# Model

A model is the mathematical relationship learned from data.

Input Features → Model → Prediction

The model learns patterns during training.

---

# Training

Training is the process of teaching the model.

Steps:

1. Input labeled data
2. Model makes a prediction
3. Compare prediction to actual label
4. Calculate loss (error)
5. Update model parameters
6. Repeat many times

Goal:
Reduce prediction error.

---

# Loss

Loss measures how wrong the model's prediction is.

Smaller loss = Better predictions

Training aims to minimize loss.

---

# Feature Selection

Not every feature is useful.

Adding irrelevant features can reduce model performance.

Example:

Predicting house price:

Useful:
- Square footage
- Bedrooms
- Location

Less useful:
- Owner's favorite color

---

# Evaluation

After training, test the model on new labeled data.

Process:
1. Give only the features
2. Model predicts
3. Compare prediction to actual label

Purpose:
Measure how well the model generalizes.

---

# Inference

Inference is using a trained model to make predictions on new, unseen data.

Example:

Input:
- Temperature
- Humidity
- Pressure

Output:
- Rain tomorrow: Yes

---

# Key Terms

- Dataset
- Example
- Feature
- Label
- Model
- Training
- Loss
- Evaluation
- Inference

---

# Summary

Supervised learning trains a model using labeled data.

Workflow:

Dataset
→ Training
→ Model
→ Evaluation
→ Inference (real-world predictions)
