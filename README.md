# NovaGen – Health Risk Classification

## Project Overview

NovaGen is a Machine Learning classification project developed to classify individuals as **Healthy or Unhealthy** based on their health records and lifestyle indicators.

The project uses a dataset containing health records of 9,800 individuals, including physiological measurements, lifestyle factors, and medical history attributes.

Multiple classification algorithms are implemented and evaluated to compare their performance in predicting health outcomes.

## Problem Statement

A biomedical research institute aims to identify individuals with generally healthy profiles and those who may be at higher health risk.

This project develops a Machine Learning classification system to support:

- Selection of eligible participants for clinical trials and research studies.
- Classification of individuals based on their health profiles.
- Comparison of different Machine Learning classification algorithms.

## Dataset Description

The dataset consists of 9,800 individual health records with numerical and categorical features.

### Features

| Feature | Description |
|---|---|
| Age | Age of the individual |
| BMI | Body Mass Index |
| Blood_Pressure | Systolic blood pressure |
| Cholesterol | Cholesterol level |
| Glucose_Level | Blood glucose level |
| Heart_Rate | Resting heart rate |
| Sleep_Hours | Average daily sleep |
| Exercise_Hours | Average daily exercise |
| Water_Intake | Daily water consumption |
| Stress_Level | Stress level |
| Smoking | Smoking habit |
| Alcohol | Alcohol consumption |
| Diet | General diet category |
| MentalHealth | Mental health indicator |
| PhysicalActivity | Physical activity level |
| MedicalHistory | Previous medical conditions |
| Allergies | Known allergies |
| Diet_Type | One-hot encoded diet categories |
| Blood_Group | One-hot encoded blood groups |

**Target Variable:** `Target` – Represents the health outcome classification (Healthy/Unhealthy).

## Technologies Used

- Python
- Pandas
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Data Preprocessing

The following preprocessing steps are performed:

1. Loading the dataset using Pandas.
2. Converting Boolean columns into integer values (True = 1, False = 0).
3. Separating independent features (X) and the target variable (y).
4. Splitting the dataset into training and testing sets (80:20).
5. Applying StandardScaler for feature scaling in Logistic Regression and Support Vector Classifier.

## Machine Learning Algorithms

Seven classification algorithms are implemented:

1. **Logistic Regression:** A linear classification algorithm used to predict categorical outcomes.
2. **Decision Tree Classifier:** Uses decision-making rules to classify individuals.
3. **Support Vector Classifier (SVC):** Identifies an optimal decision boundary between different classes.
4. **Random Forest Classifier:** Combines multiple decision trees to improve classification performance.
5. **Bagging Classifier:** Uses multiple base estimators trained on different bootstrap samples.
6. **XGBoost Classifier:** Uses gradient boosting to build an ensemble of decision trees.
7. **Stacking Classifier:** Combines multiple base models using a final estimator to generate predictions.

## Model Evaluation

Each model is evaluated using:

- **Training Accuracy:** Measures the model's accuracy on the training dataset.
- **Testing Accuracy:** Measures the model's accuracy on unseen testing data.

Training and testing accuracy are compared to understand model performance and identify possible overfitting.

## Project Workflow

1. Load the health dataset.
2. Perform data preprocessing.
3. Separate independent and dependent variables.
4. Split the dataset into training and testing sets.
5. Apply feature scaling where required.
6. Train seven different classification algorithms.
7. Generate predictions on training and testing data.
8. Calculate and compare training and testing accuracy.

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/shreyafulwani17-ai/novagen-health-risk-classification.git
```

### 2. Navigate to the project directory

```bash
cd NovaGen-Health-Classification
```

### 3. Install dependencies

```bash
pip install pandas scikit-learn xgboost jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

**Note:** Keep the dataset in the appropriate location and update its file path in the notebook before execution.

## Future Scope

- Hyperparameter tuning to improve model performance.
- Implementing additional evaluation metrics.
- Feature importance analysis.
- Exploring further Machine Learning algorithms.

## Disclaimer

This project is developed for educational and research purposes. Its predictions are not intended to replace professional medical diagnosis or clinical evaluation.
