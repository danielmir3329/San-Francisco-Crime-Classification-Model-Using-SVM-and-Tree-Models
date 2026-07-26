# San Francisco Crime Classification

## Project Overview

This project predicts one of 39 crime categories using temporal and spatial information from the San Francisco Police Department. The work was completed using the Kaggle Crime Classification dataset.

## Business Problem

Accurately classifying crime incidents helps law enforcement allocate resources, identify crime patterns, and improve public safety.

## Dataset

- Approximately 878,000 observations
- 39 crime categories
- Temporal and geographic features

## Feature Engineering

- Hour
- Month
- Day
- Weekend Indicator
- Police District Encoding
- Address Features
- Latitude / Longitude Cleaning
- Spatial Interaction Features
- Cyclical Time Encoding

## Models

- Decision Tree
- Extra Trees Classifier
- Support Vector Machine

## Results

| Model | Accuracy | Log Loss |
|--------|----------|----------|
| Decision Tree | 29.60% | 4.06 |
| **Extra Trees** | **29.84%** | **2.34** |
| SVM | 22.02% | 8.98 |

Extra Trees achieved the lowest multiclass log loss and the strongest overall predictive performance.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Skills Demonstrated

- Multiclass Classification
- Feature Engineering
- Ensemble Learning
- Geospatial Analysis
- Model Evaluation
- Probability Prediction

## Repository

```
San_Francisco_Crime_Classification.ipynb
```
