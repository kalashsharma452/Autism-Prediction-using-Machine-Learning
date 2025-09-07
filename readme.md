# **Autism Prediction using Machine Learning**

## **Project Overview**

This project aims to build a machine learning model to predict whether an individual has Autism Spectrum Disorder (ASD) based on various behavioral and demographic features. The problem is approached as a binary classification task, and the solution follows a standard end-to-end machine learning pipeline, including data preprocessing, exploratory data analysis (EDA), feature engineering, and model evaluation.

## **Dataset**

The dataset used in this project is sourced from a public repository (link to be provided). It contains a mix of numerical and categorical features, including clinical scores (A1-A10), age, gender, and country of residence, along with a target variable indicating the presence of ASD.

## **Project Structure**

The repository is organized into the following files:

* autism\_prediction.ipynb: The main Jupyter Notebook containing all the code for data loading, analysis, model training, and evaluation.  
* train.csv: The dataset used for the project.  
* requirements.txt: A list of all Python libraries and their specific versions required to run the notebook.

## **Dependencies**

To run this project, you need to have Python and the following libraries installed:

* pandas  
* numpy  
* scikit-learn  
* matplotlib  
* seaborn  
* xgboost  
* imbalanced-learn

## **Key Analysis and Findings**

* **Data Imbalance:** The dataset was found to be highly imbalanced. This was addressed using the **Random Over-Sampler** method to balance the class distribution before training.  
* **Feature Engineering:** New features such as sum\_score (a sum of all clinical scores) and ageGroup were created, which proved to be highly predictive.  
* **Model Performance:** Several models were trained and evaluated using the **ROC AUC** score. Both **Logistic Regression** and **Support Vector Classifier (SVC)** showed strong performance on the validation data.

## **How to Run**

1. **Clone the repository**  
2. **Navigate to the project directory**  
3. **Install the dependencies**  
4. **Open the Jupyter Notebook**

## **Contribution and Feedback**

Feel free to open an issue or submit a pull request if you have suggestions for improvement or find a bug.