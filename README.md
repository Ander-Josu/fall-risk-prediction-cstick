# Fall Risk Prediction Using Wearable Sensor Data

## Overview

This project focuses on multi-class classification of fall risk in elderly patients using wearable sensor data (cStick dataset).

The objective is to classify patients into:

- No Fall Risk
- Imminent Fall Risk
- Fall

This work was developed as part of a Master's Degree in Artificial Intelligence in Healthcare.

---

## Methods

Models implemented:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)
- Keras Neural Network

Evaluation strategy:

- Stratified K-Fold Cross-Validation
- F1-score (macro)
- ROC-AUC (macro)
- Confusion Matrix

---

## Important Note

The dataset was generated using predefined classification thresholds, which makes it highly separable.  
As a result, the models achieve near-perfect performance.  
These results should not be interpreted as real-world clinical performance.

---

## Technologies

- Python
- Scikit-learn
- Keras / TensorFlow
- Pandas
- NumPy
