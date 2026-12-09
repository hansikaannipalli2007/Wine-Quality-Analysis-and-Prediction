# Wine-Quality-Analysis-and-Prediction
A Data Mining and Machine Learning project focused on exploratory data analysis, data preprocessing, visualization, and wine quality prediction.

# Wine Quality Analysis and Prediction

### A Data Mining and Machine Learning Project

## Project Overview

This project explores the application of Data Mining and Machine Learning techniques to predict red wine quality categories using physicochemical properties.

The project uses the **UCI Red Wine Quality Dataset** and implements multiple classification algorithms to identify patterns associated with Low Quality and High Quality wine samples.

The workflow includes data exploration, preprocessing, visualization, classification, model comparison, hyperparameter tuning, and feature importance analysis.

## Problem Statement

To develop a supervised machine learning classification model that predicts whether a red wine sample belongs to the Low Quality or High Quality category based on its physicochemical characteristics.

The original numerical quality scores are converted into two categories:

- **Low Quality (0):** Quality score below 6.
- **High Quality (1):** Quality score of 6 or above.

These categories are defined specifically for this project.

## Dataset Description

- **Dataset:** Red Wine Quality Dataset
- **Source:** UCI Machine Learning Repository
- **Total Records:** 1,599
- **Original Columns:** 12
- **Input Features:** 11
- **Target Variable:** Binary Quality Category

The dataset contains physicochemical properties such as:

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

Dataset source: https://archive.ics.uci.edu/dataset/186/wine+quality

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Acquisition and Exploration

- Loaded the dataset using Pandas.
- Examined dataset dimensions, column names, data types, and summary statistics.
- Identified missing values and duplicate records.

### 2. Data Preprocessing

- Checked for missing values (none detected).
- Identified 240 duplicate records.
- Converted numerical quality scores into binary classification labels.
- Separated input features and target variables.
- Performed an 80:20 stratified train-test split.

### 3. Exploratory Data Analysis (EDA)

Performed exploratory analysis using:

- Quality class distribution visualization.
- Feature distribution histograms.
- Correlation heatmap.

### 4. Machine Learning Models

Implemented and compared five classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. Support Vector Machine (SVM)

Feature scaling was applied to Logistic Regression, KNN, and SVM.

### 5. Model Evaluation

The classification models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Random Forest achieved the best initial performance and was selected for further optimization.

### 6. Hyperparameter Tuning

Applied GridSearchCV to optimize the Random Forest classifier.

**Parameters explored:**
- `n_estimators`: [100, 200]
- `max_depth`: [None, 10, 20]
- `min_samples_split`: [2, 5]

The tuning process used five-fold cross-validation with F1-score as the evaluation metric.

**Best parameters:**
- `n_estimators = 200`
- `max_depth = None`
- `min_samples_split = 2`

Best cross-validation F1-score: **0.822**

### 7. Final Model Evaluation

The tuned Random Forest model was evaluated on the held-out test dataset.

| Metric | Initial Random Forest | Tuned Random Forest |
|---|---:|---:|
| Accuracy | 0.806 | 0.816 |
| Precision | 0.834 | 0.837 |
| Recall | 0.795 | 0.813 |
| F1-score | 0.814 | 0.825 |

**Final Test Accuracy: 81.6%**

**Final Test F1-score: 0.825**

### 8. Feature Importance Analysis

The tuned Random Forest model identified the following as its three most influential features:

1. Alcohol – 0.178138
2. Sulphates – 0.138765
3. Volatile Acidity – 0.113982

These values represent the model's impurity-based feature importance scores and do not establish causal relationships.

## Key Findings

- Random Forest achieved the best initial classification performance among the five implemented models.
- Hyperparameter tuning improved the test accuracy from 80.6% to 81.6%.
- The final model achieved an F1-score of 0.825.
- Alcohol, sulphates, and volatile acidity received the highest feature importance scores.

## Limitations

- Binary classification simplifies the original numerical quality scores.
- Duplicate records were identified but not automatically removed.
- The dataset is limited to red wine samples.
- The model does not achieve perfect classification.
- The hyperparameter search explored a limited set of parameter combinations.

## Conclusion

This project demonstrates a complete machine learning classification workflow, from data acquisition and exploratory analysis to model comparison, hyperparameter tuning, and final evaluation.

The results highlight the potential of machine learning techniques in analysing physicochemical properties and predicting wine quality categories.

The project also provided practical experience in Python-based data analysis, data preprocessing, classification algorithms, model evaluation, and machine learning optimization.

---

**Project Type:** Data Mining and Machine Learning

**Domain:** Data Science | Machine Learning | Predictive Analytics | Data Analysis

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

**Environment:** Google Colab
