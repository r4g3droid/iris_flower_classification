# Iris Flower Species Classification

## Project Overview

This project uses the Iris flower dataset from MIT OpenCourseWare to classify flowers into three species: Setosa, Versicolor, and Virginica.

The goal is to use **K-Nearest Neighbors (KNN)** and investigate how different values of k influence classification decisions and predictive performance on unseen observations.

## Project Workflow

1. **Data Understanding:** Examine dataset structure, data types, missing values, and duplicates.
2. **Exploratory Data Analysis (EDA):** Explore feature distributions, relationships, correlations, and differences between species.
3. **Data Preprocessing:** Separate features and target, perform an 80:20 stratified train-test split, and standardize features using StandardScaler.
4. **Model Training:** Train KNN classifiers using different values of k, ranging from 3 to 19.
5. **Model Evaluation:** Compare training and testing performance using accuracy, precision, recall, and F1-score.
6. **Classification Analysis:** Use confusion matrices and accuracy plots to examine how changing k influences classification decisions and model performance.

## Evaluation Metrics

- **Accuracy:** Proportion of correctly classified observations.
- **Precision:** Proportion of positive predictions that are correct, calculated using macro averaging across species.
- **Recall:** Proportion of actual observations correctly identified, calculated using macro averaging.
- **F1-Score:** Harmonic mean of precision and recall, calculated using macro averaging.
- **Confusion Matrix:** Comparison of actual and predicted species to identify misclassifications.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

**Source:** MIT OpenCourseWare 

The dataset contains 150 observations of Iris flowers across three species: Setosa, Versicolor, and Virginica.

It includes four numerical features: sepal length, sepal width, petal length, and petal width.

The target variable is `Species`, representing the flower species.

## Project Documentation

- [Jupyter Notebook](iris_classify.ipynb)
- [Results and Model Comparison](RESULTS.md)
