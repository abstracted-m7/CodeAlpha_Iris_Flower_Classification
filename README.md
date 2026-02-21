## Iris Flower Classification

This project focuses on classifying Iris flower species (setosa, versicolor, virginica) based on their physical measurements. It demonstrates a complete machine learning workflow, from data loading and exploration to model training, evaluation, and finally, deployment as an interactive web application.

### Problem Statement

The goal is to develop a machine learning model capable of accurately classifying Iris flower species given measurements such as sepal length, sepal width, petal length, and petal width. This is a classic multi-class classification problem in machine learning.

### Solution Approach

1.  **Data Loading and Preprocessing**: The Iris dataset is loaded, and initial data exploration is performed to check for missing values and understand data types. The categorical 'Species' column is encoded into numerical labels.
2.  **Feature Selection**: Features (`SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm`) are separated from the target variable (`Species`). The 'Id' column is dropped as it's not relevant for classification.
3.  **Data Splitting**: The dataset is divided into training and testing sets using `train_test_split` with `stratify=y` to ensure an even distribution of species classes in both sets.
4.  **Model Training and Evaluation**: Several classification algorithms are trained on the preprocessed data and evaluated using various metrics:
    *   **Naive Bayes (GaussianNB)**: A probabilistic classifier based on Bayes' theorem. It performed with an accuracy of 0.933.
    *   **K-Nearest Neighbors (KNeighborsClassifier)**: A non-parametric, lazy learning algorithm that classifies a point based on the majority class of its neighbors. It achieved an accuracy of 0.966.
    *   **Logistic Regression**: A linear model used for binary and multi-class classification. It also achieved an accuracy of 0.966.
    *   **Support Vector Machine (SVC)**: A powerful model that finds an optimal hyperplane to separate classes. It performed with an accuracy of 0.966.
    *   **Decision Tree Classifier**: A tree-like model where each internal node represents a feature, each branch represents a decision rule, and each leaf node represents the outcome. It achieved an accuracy of 0.90.
    *   **Random Forest Classifier**: An ensemble learning method that constructs multiple decision trees and outputs the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. It performed with an accuracy of 0.933.
5.  **Performance Analysis**: For each model, confusion matrices, classification reports (precision, recall, f1-score), and ROC curves are generated to provide a comprehensive understanding of their performance.

### Libraries Used

*   **`pandas`**: For data manipulation and analysis (loading CSV, creating DataFrames).
*   **`numpy`**: For numerical operations, especially with arrays.
*   **`matplotlib.pyplot`**: For creating static, interactive, and animated visualizations.
*   **`sklearn.preprocessing.LabelEncoder`**: To convert categorical labels into numerical format.
*   **`sklearn.model_selection.train_test_split`**: To split the dataset into training and testing subsets.
*   **`sklearn.naive_bayes.GaussianNB`**: Implementation of the Gaussian Naive Bayes algorithm.
*   **`sklearn.metrics`**: Contains various metrics for evaluating model performance, including `confusion_matrix`, `accuracy_score`, `classification_report`, `ConfusionMatrixDisplay`, and `roc_curve`.
*   **`sklearn.neighbors.KNeighborsClassifier`**: Implementation of the K-Nearest Neighbors algorithm.
*   **`sklearn.linear_model.LogisticRegression`**: Implementation of Logistic Regression.
*   **`sklearn.svm.SVC`**: Implementation of Support Vector Classifier.
*   **`sklearn.tree.DecisionTreeClassifier`**: Implementation of the Decision Tree algorithm.
*   **`sklearn.ensemble.RandomForestClassifier`**: Implementation of the Random Forest algorithm.

### Interactive Iris Classifier with Streamlit

The provided Streamlit code snippet demonstrates how to deploy a trained Iris classification model as a simple, interactive web application. This allows users to input flower measurements via sliders and get an instant prediction of the species.

**Problem (Streamlit context)**: To provide an accessible and interactive interface for users to test the trained Iris classification model without needing to run the full notebook or understand the underlying code.

**Solution (Streamlit context)**: A Streamlit application is built that:
*   Loads the Iris dataset and trains a `KNeighborsClassifier` model.
*   Presents interactive sliders for `sepal_length`, `sepal_width`, `petal_length`, and `petal_width`.
*   Takes user input from these sliders.
*   Uses the trained model to predict the Iris species based on the user's input.
*   Displays the predicted species in a user-friendly format.

**Libraries Used (Streamlit context)**:
*   **`streamlit as st`**: The main library for building interactive web applications in Python.
*   **`numpy as np`**: Used for creating numerical arrays from slider inputs, which are then passed to the model for prediction.
*   **`sklearn.datasets.load_iris`**: To easily load the well-known Iris dataset.
*   **`sklearn.neighbors.KNeighborsClassifier`**: The specific machine learning model chosen for this web application's classification task.