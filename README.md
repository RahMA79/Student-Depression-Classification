# Student Depression Prediction — Machine Learning Project

A supervised machine learning project that predicts student depression using academic, lifestyle, and personal attributes. The project compares multiple classification algorithms and evaluates their performance to identify the most effective model.

## Overview
Student mental health has become a critical global issue, with depression affecting academic performance, social relationships, and overall well-being. Identifying students at risk of depression at an early stage can help institutions provide timely support and preventive interventions.

This project aims to analyze various demographic, academic, and lifestyle-related factors to understand their relationship with depression and to build machine learning models capable of predicting depression risk among students.

Artificial Intelligence (AI) enables the analysis of large and complex datasets to uncover hidden patterns that may not be easily detected through traditional analysis. By leveraging machine learning algorithms, AI can:

Identify key factors contributing to student depression
Predict depression risk with high accuracy
Support early detection and data-driven decision making
Assist educators and healthcare professionals in targeted interventions
AI-driven models can serve as supportive tools rather than diagnostic systems, helping improve mental health awareness and prevention strategies.

## Dataset
Student Depression dataset containing demographic, academic, and behavioral features such as:

- Gender  
- Age  
- Academic Pressure  
- Study Satisfaction  
- Sleep Duration  
- Study Hours  
- Financial Stress  
- Dietary Habits  
- Family History of Mental Illness  
- Depression (Target Variable)

## Methodology

### Data Preprocessing
- Handling missing values  
- Encoding categorical variables  
- Feature scaling  
- Train-test split  

### Models Implemented
- Logistic Regression  
- Decision Tree  
- Random Forest  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  
- CatBoost  
- XGBoost  

### Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  

## Results
The models achieved accuracy ranging from **83% to 85%**, with ensemble-based models showing the best performance.

Best performing models:
- Logistic Regression 
- CatBoost  
- XGBoost  

## Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- CatBoost  
- XGBoost  

## Project Structure
Student-Depression-ML  
│  
├── Student_Depression.ipynb  
├── README.md  
└── dataset.csv  

## Key Highlights
- Implemented 7 classification algorithms  
- Compared model performance  
- Achieved up to 85% accuracy  
- End-to-end ML pipeline (EDA → preprocessing → modeling → evaluation)  
- Clean and reproducible workflow  
