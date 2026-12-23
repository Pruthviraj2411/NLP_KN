# 🤖 TY Machine Learning Practicals

Welcome to my **Third Year Machine Learning Practicals Repository!**

This repository contains practical implementations of various Machine Learning algorithms using Python and Jupyter Notebook.

The main objective is to understand supervised learning, unsupervised learning, dimensionality reduction, regression, classification, clustering, and reinforcement learning through hands-on experiments.

The practicals use real-world datasets to demonstrate how machine learning algorithms can solve different prediction and classification problems.

---

## 📚 Table of Contents

1. [Introduction](#-introduction)
2. [Technologies Used](#-technologies-used)
3. [List of Practicals](#-list-of-practicals)
4. [Practical Details](#-practical-details)
5. [Installation and Setup](#-installation-and-setup)
6. [How to Run](#-how-to-run)
7. [Datasets Used](#-datasets-used)
8. [Learning Outcomes](#-learning-outcomes)
9. [Repository Structure](#-repository-structure)
10. [Author](#-author)

---

## 📖 Introduction
Machine Learning is a branch of Artificial Intelligence that enables computers to learn patterns from data and make predictions or decisions without being explicitly programmed for every task.

This repository demonstrates different Machine Learning algorithms and their practical applications.

**Major concepts covered:**

- Data Preprocessing and Feature Scaling.
- Principal Component Analysis (PCA).
- Ridge and Lasso Regression.
- Random Forest Classification.
- Support Vector Machine (SVM).
- Logistic Regression.
- K-Means Clustering.
- K-Medoids Clustering.
- Gradient Boosting Regression.
- XGBoost Classification.
- Reinforcement Learning.
- Q-Learning Algorithm.

---

## 🛠 Technologies Used

Technology | Purpose

Python 3 | Programming language

Jupyter Notebook | Interactive coding environment

NumPy | Numerical computations

Pandas | Data manipulation and analysis

Matplotlib | Data visualization

Seaborn | Statistical visualization

Scikit-learn | Machine Learning algorithms

XGBoost | Gradient boosting implementation

Imbalanced-learn | Handling imbalanced datasets using SMOTE

Gymnasium | Reinforcement learning environments

---

## 📋 List of Practicals

Practical No. | Notebook | Experiment

01 | [ML_1.ipynb](ML_1.ipynb) | Principal Component Analysis (PCA)

02 | [ML_2.ipynb](ML_2.ipynb) | Ridge and Lasso Regression

03 | [ML_3.ipynb](ML_3.ipynb) | Random Forest Classification

04 | [ML_4.ipynb](ML_4.ipynb) | Support Vector Machine (SVM)

05 | [ML_5.ipynb](ML_5.ipynb) | Logistic Regression for Forest Cover Type Classification

06 | [ML 6 final.ipynb](ML%206%20final.ipynb) | K-Means Clustering

07 | [ML 7 final.ipynb](ML%207%20final.ipynb) | K-Medoids Clustering

08 | [ML 8 final.ipynb](ML%208%20final.ipynb) | Gradient Boosting Regression

09 | [ML 9 final.ipynb](ML%209%20final.ipynb) | XGBoost Classification

11 | [ML 11 final.ipynb](ML%2011%20final.ipynb) | Q-Learning using Taxi Environment

---

## 🔬 Practical Details

### Practical 01: Principal Component Analysis (PCA)
**Notebook:** [ML_1.ipynb](ML_1.ipynb)

**Objective:** To implement Principal Component Analysis for dimensionality reduction and visualize high-dimensional data in a lower-dimensional space.

**Dataset:** Wine Quality Dataset.

**Concepts Covered:**

- Data loading and exploration.
- Handling missing values.
- Feature selection.
- Data standardization using StandardScaler.
- Principal Component Analysis.
- Reducing dimensions into two principal components.
- Visualizing transformed data.
- Understanding explained variance.
**Output:** Displays a two-dimensional representation of the wine dataset using PCA.

### Practical 02: Ridge and Lasso Regression
**Notebook:** [ML_2.ipynb](ML_2.ipynb)

**Objective:** To implement Ridge and Lasso Regression and understand the effect of regularization on regression models.

**Dataset:** Bike Sharing Dataset.

**Concepts Covered:**

- Data preprocessing.
- Independent and dependent variables.
- Train-test splitting.
- Feature scaling.
- Ridge Regression (L2 Regularization).
- Lasso Regression (L1 Regularization).
- Model training and prediction.
- Mean Squared Error.
- R² Score.
**Output:** Compares Ridge and Lasso regression performance using regression evaluation metrics.

### Practical 03: Random Forest Classification
**Notebook:** [ML_3.ipynb](ML_3.ipynb)

**Objective:** To implement a Random Forest Classifier to predict wine quality using chemical properties of wine.

**Dataset:** Wine Quality Dataset.

**Concepts Covered:**

- Data preprocessing.
- Handling missing values.
- Categorical feature encoding.
- Train-test splitting.
- Feature scaling.
- Random Forest Classifier.
- SMOTE for handling class imbalance.
- Accuracy calculation.
- Confusion Matrix.
- Classification Report.
- Feature Importance.
**Output:** Predicts wine quality categories and evaluates the classification model.

### Practical 04: Support Vector Machine (SVM)
**Notebook:** [ML_4.ipynb](ML_4.ipynb)

**Objective:** To implement a Support Vector Machine classifier for breast cancer classification.

**Dataset:** Breast Cancer Wisconsin Dataset.

**Concepts Covered:**

- Dataset loading and exploration.
- Data cleaning.
- Handling unnecessary columns.
- Encoding target variables.
- Feature selection.
- Standardization.
- Support Vector Classifier (SVC).
- Model training and testing.
- Accuracy Score.
- Confusion Matrix.
- Classification Report.
**Output:** Classifies breast cancer cases into malignant and benign categories.

### Practical 05: Logistic Regression for Forest Cover Type Classification
**Notebook:** [ML_5.ipynb](ML_5.ipynb)

**Objective:** To implement Logistic Regression for predicting forest cover types based on geographical and environmental features.

**Dataset:** Forest Cover Type Dataset (covtype.csv).

**Concepts Covered:**

- Dataset loading and exploration.
- Handling missing values.
- Feature and target separation.
- Train-test splitting.
- Feature scaling using StandardScaler.
- Logistic Regression.
- Multi-class classification.
- Model training and prediction.
- Accuracy evaluation.
**Output:** Predicts the forest cover type using geographical and environmental information.

### Practical 06: K-Means Clustering
**Notebook:** [ML 6 final.ipynb](ML%206%20final.ipynb)

**Objective:** To implement K-Means Clustering for grouping customers based on their purchasing behaviour.

**Dataset:** Wholesale Customers Dataset.

**Concepts Covered:**

- Introduction to unsupervised learning.
- Data exploration and preprocessing.
- Feature scaling.
- K-Means clustering algorithm.
- Cluster formation.
- Centroid calculation.
- Elbow Method.
- Silhouette Score.
- Cluster visualization.
**Output:** Groups wholesale customers into different clusters based on their purchasing patterns.

### Practical 07: K-Medoids Clustering
**Notebook:** [ML 7 final.ipynb](ML%207%20final.ipynb)

**Objective:** To implement K-Medoids Clustering and group customers according to their purchasing behaviour.

**Dataset:** Wholesale Customers Dataset.

**Concepts Covered:**

- Unsupervised learning.
- Data preprocessing.
- Feature standardization.
- K-Medoids algorithm.
- Selection of medoids.
- Cluster assignment.
- Principal Component Analysis for visualization.
- Silhouette Score.
- Comparison with K-Means.
**Output:** Displays customer clusters using K-Medoids and evaluates clustering performance.

### Practical 08: Gradient Boosting Regression
**Notebook:** [ML 8 final.ipynb](ML%208%20final.ipynb)

**Objective:** To implement Gradient Boosting Regression for predicting wine quality using chemical properties.

**Dataset:** Wine Quality Dataset.

**Concepts Covered:**

- Data preprocessing.
- Feature selection.
- Train-test splitting.
- Feature scaling.
- Gradient Boosting Regressor.
- Ensemble learning.
- Sequential model training.
- Prediction and evaluation.
- Mean Absolute Error (MAE).
- Mean Squared Error (MSE).
- R² Score.
**Output:** Predicts wine quality scores and evaluates the regression model.

### Practical 09: XGBoost Classification
**Notebook:** [ML 9 final.ipynb](ML%209%20final.ipynb)

**Objective:** To implement an XGBoost Classifier for predicting whether a customer will purchase a travel product.

**Dataset:** Travel Dataset.

**Concepts Covered:**

- Dataset exploration.
- Data preprocessing.
- Handling missing values.
- Encoding categorical variables.
- Feature selection.
- Train-test splitting.
- XGBoost Classifier.
- SMOTE for class imbalance.
- Model training and prediction.
- ROC-AUC Score.
- F1 Score.
- Confusion Matrix.
- Classification Report.
**Output:** Predicts customer product purchase behaviour and evaluates the classification model.

### Practical 11: Q-Learning using Taxi Environment
**Notebook:** [ML 11 final.ipynb](ML%2011%20final.ipynb)

**Objective:** To implement the Q-Learning algorithm using the Taxi environment in Gymnasium and understand reinforcement learning.

**Environment:** Taxi-v4 (Gymnasium).

**Concepts Covered:**

- Introduction to Reinforcement Learning.
- Agent and Environment.
- States and Actions.
- Rewards and Penalties.
- Q-Table initialization.
- Learning Rate.
- Discount Factor.
- Epsilon-Greedy Strategy.
- Exploration and Exploitation.
- Q-Value Updates.
- Training over multiple episodes.
**Q-Learning Update Formula:**

Q(s,a) = Q(s,a) + α [r + γ max Q(s',a') − Q(s,a)]

Where:

- Q(s,a) = Current Q-value.
- α = Learning rate.
- r = Reward received.
- γ = Discount factor.
- s' = Next state.
**Output:** Trains an agent to learn an effective strategy for picking up and dropping off passengers in the Taxi environment.

---

## 💻 Installation and Setup
Follow these steps to run the practicals on your local machine.

### Step 1: Clone the Repository

```
git clone https://github.com/Pruthviraj2411/TY-ML.git
```

### Step 2: Navigate to the Repository

```
cd TY-ML
```

### Step 3: Install Required Libraries

```
pip install numpy pandas matplotlib seaborn scikit-learn jupyter scipy imbalanced-learn xgboost scikit-learn-extra gymnasium
```

### Step 4: Launch Jupyter Notebook

```
jupyter notebook
```
Open the required practical notebook and execute the cells sequentially.

---

## ▶️ How to Run

1. Clone or download the repository.
2. Install Python 3.
3. Install the required Python libraries.
4. Open the repository in Jupyter Notebook.
5. Select the practical notebook.
6. Make sure the required dataset is available.
7. Run all cells sequentially.
8. Observe the model predictions, graphs, and evaluation results.
**Important:** Some notebooks contain local file paths from the original development environment. Update those paths to match your local dataset locations before running them.

---

## 📊 Datasets Used
The repository uses the following datasets:

Dataset | Application

Wine Quality | PCA, Random Forest and Gradient Boosting

Bike Sharing | Ridge and Lasso Regression

Breast Cancer Wisconsin | SVM Classification

Forest Cover Type | Logistic Regression

Wholesale Customers | K-Means and K-Medoids

Travel Dataset | XGBoost Classification

Taxi Environment | Q-Learning
**Note:** The `covtype.csv` dataset is included in this repository. Other datasets may need to be obtained separately.

---

## 🎯 Learning Outcomes
After completing these practicals, students will be able to:

- Understand fundamental Machine Learning concepts.
- Differentiate between supervised and unsupervised learning.
- Perform data preprocessing and feature scaling.
- Apply dimensionality reduction using PCA.
- Implement regression algorithms.
- Implement classification algorithms.
- Understand ensemble learning techniques.
- Perform customer segmentation using clustering.
- Evaluate models using suitable performance metrics.
- Implement XGBoost for classification.
- Understand reinforcement learning concepts.
- Implement Q-Learning using Gymnasium.
- Apply machine learning algorithms to real-world datasets.

---

## 📁 Repository Structure

```
TY-ML/
│
├── ML_1.ipynb
├── ML_2.ipynb
├── ML_3.ipynb
├── ML_4.ipynb
├── ML_5.ipynb
│
├── ML 6 final.ipynb
├── ML 7 final.ipynb
├── ML 8 final.ipynb
├── ML 9 final.ipynb
├── ML 11 final.ipynb
│
├── covtype.csv
│
└── README.md
```

---

## 👨‍💻 Author
**Pruthviraj Deshmukh**

Third Year – Data Science

GitHub: [@Pruthviraj2411](https://github.com/Pruthviraj2411)

Repository: [TY-ML](https://github.com/Pruthviraj2411/TY-ML)

---

## ⭐ Support
If you find this repository helpful for learning Machine Learning and preparing for practical examinations, consider giving it a ⭐ on GitHub.

**Thank you for visiting this repository!**

Happy Learning and Happy Coding! 🚀
